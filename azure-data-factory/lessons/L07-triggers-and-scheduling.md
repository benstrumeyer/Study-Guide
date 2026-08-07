# Triggers, Windows, and the Nightly Batch Cycle

> Schedule triggers fire and walk away; tumbling window triggers stay married to the job until every window is loaded, retried, or explicitly forgiven — and in a wealth management shop, that difference is the whole game.

**Tier:** Advanced
**Lesson handle:** You can look at a nightly batch requirement — "custodian files land at 11pm, reports go out at 6am, source system must be untouched after 5am" — and translate it into a specific trigger choice, a concurrency policy, and a written answer for "what happens if last night's run is still going when tonight's window opens."

## TL;DR

- ADF currently ships three trigger categories: **schedule** (wall-clock recurrence — "every day at 2am"), **tumbling window** (fixed-size, non-overlapping, contiguous time slices that ADF tracks state for), and **event-based** (a blob created/deleted in storage via Event Grid, or a custom event).
- A schedule trigger is fire-and-forget: it kicks off a pipeline run and has no idea whether last night's run succeeded, is still running, or never ran at all. A tumbling window trigger *owns* a window of time — it knows the window's status, retries it per a configured policy, and can backfill automatically from a past start date.
- Tumbling window triggers can depend on up to five other triggers, **including themselves** — a self-dependency chain ("the 2:00 window doesn't start until the 1:00 window succeeds") gives you a dependency graph across time without building one giant pipeline.
- In a regulated financial shop the nightly batch window is not a technical parameter, it's a business commitment with named actors on both ends: custodian files landing at a fixed time, a report deadline the business will hear about if missed, and an OLTP system that must be left alone before the trading day resumes. Every "can we make it faster" question is actually "do we have enough time and enough concurrency headroom before 5am."
- Overrun handling — pipeline concurrency limits, activity timeouts, and what happens when a trigger fires again before the last run finished — is a policy decision, not a default you can leave alone. The default is rarely what the business wants, and an overlapping run producing a double-load is a reconciliation break, which in this world is a Monday-morning phone call.
- This lesson is the scheduling layer; the idempotency that makes a *rerun* of a window safe is covered in [L06](./L06-incremental-loading.md) and the failure-visibility layer that tells you a window broke is covered in [L09](./L09-monitoring-and-operations.md). Read those two alongside this one — triggers, idempotent loads, and monitoring are three legs of the same stool.

## Intuition

Think of a schedule trigger as an alarm clock and a tumbling window trigger as a shift supervisor.

The alarm clock rings at 2am. It doesn't know or care whether you got up yesterday, whether you're still asleep from a late night, or whether the thing you were supposed to do at 2am yesterday actually got done. It just rings, on schedule, forever. If you want to know what happened after it rang, you have to go check yourself — the alarm clock keeps no state about outcomes.

The shift supervisor is different. She owns the 1am-to-2am shift as a *thing*, not a moment. She knows whether that shift's work got done, half-done, or not attempted. If the 1am shift didn't finish, she can hold the 2am shift back until it does (self-dependency). If yesterday's Tuesday-night shift got skipped because the building was closed, she can go back and run it later without disturbing tonight's shift (backfill). And when you ask "did the load for 1am-2am on August 3rd complete," she has a direct, specific answer — a status for that exact window — rather than "well, the alarm rang, so presumably."

Event-based triggers are a third animal entirely: a doorbell, not an alarm clock or a supervisor. Something external happens — a file lands in a storage container — and Event Grid rings the bell. No clock involved at all.

The nightly batch window itself is the shift the supervisor is managing: a fixed span of hours between "the raw material shows up" (custodian files at 11pm) and "the output is due" (reports at 6am), bounded on the far end by "don't touch the live system after this hour" (5am cutoff before markets/OLTP resume). Every ADF trigger and concurrency decision in this lesson exists to protect that shift.

## What's actually happening

### The three trigger types, mechanically

**Schedule trigger.** A recurrence definition — frequency (minute, hour, day, week, month), an interval, a start time, optional end time, and optional advanced scheduling (specific days of week, specific hours/minutes). When the wall clock hits a matching time, ADF starts a run of every pipeline attached to that trigger. That's the entire contract. The trigger does not inspect whether the previous run finished, whether it succeeded, or whether there's a backlog. It is stateless with respect to outcomes — it only tracks "did I fire at this timestamp," which is why you'll see it used for the ordinary case: "run this ingestion pipeline every day at 6am" where a missed or overlapping run is tolerable or handled elsewhere.

**Tumbling window trigger.** This is a genuinely different object, not a fancier schedule. You configure a fixed window size (say, one hour) and a start date. ADF then owns a contiguous, non-overlapping sequence of windows from that start date forward — 00:00–01:00, 01:00–02:00, 02:00–03:00, and so on, forever, with no gaps and no overlaps. Each window is a first-class entity with its own status (waiting, running, succeeded, failed) that you can see and act on individually in the monitoring UI. Two consequences fall out of this:

- **Backfill is automatic, not a special procedure.** If you set the trigger's start date to a date in the past, ADF walks forward from that date generating and running every window between then and now (subject to a configurable concurrency limit on how many it runs at once). You don't write a separate "backfill script" — you set a start date and the trigger does the historical catch-up as ordinary window execution.
- **Rerunning one specific window is a first-class, supported action.** Because "the 2am–3am window on August 3rd" is a distinct, addressable object with its own run history, rerunning just that one window — because a source file arrived late, or a downstream fix needs replaying — is a normal monitoring-pane action, not a bespoke parameter-passing exercise you have to engineer yourself. Contrast this with a schedule trigger, where "rerun just Tuesday's 2am load" means you manually re-trigger the pipeline and manually supply whatever parameters recreate that time slice.

Tumbling window triggers pass the window's own boundaries into the pipeline as system variables — the pipeline can read its own window start and end and use them to bound a query (e.g., pull rows where the timestamp falls inside this specific window). That's what makes "the window is the unit of work" real rather than cosmetic.

**Tumbling window dependency.** A tumbling window trigger can declare dependencies on up to five other triggers, and critically, one of those five can be *itself*. A self-dependency means window N will not start until window N-1 (of the same trigger) has succeeded. Chain that with cross-trigger dependencies — "the aggregation trigger's window depends on the corresponding window of the raw-load trigger" — and you get a directed graph of time-bounded work without writing one pipeline that does everything in sequence. This is the closest thing ADF has to "a DAG scheduler," except the graph nodes are windows-in-time rather than tasks, which is a subtly different and, for batch-cycle work, more natural fit than a monolithic pipeline with fifteen sequential Execute Pipeline activities.

**Event-based trigger.** Backed by Azure Event Grid, this fires a pipeline run when a blob is created or deleted in a specified storage account/container/path pattern, or when a custom event is published to an Event Grid topic. There's no clock involved — the trigger reacts to something happening in storage. This is the natural fit for "the custodian's SFTP drop lands a file whenever it lands, and I want to start processing the instant it arrives" rather than guessing a time and polling for it.

### Why the distinction actually matters, not just as trivia

The interview-relevant reason a candidate needs to *feel* this distinction, not just recite it: a schedule trigger answers "when do I start," and nothing else. A tumbling window trigger answers "when do I start, did I finish, what do I do if I didn't, and what happened to every window before this one." In a shop where a missed load has to be explained to a controller doing daily reconciliation, that second set of questions is the actual job. Using a schedule trigger for the core nightly ingestion pipeline in that kind of shop is a common junior mistake — it "works" in the demo and in the first month, then someone asks "what ran on the night the file arrived late" and there's no clean answer because the schedule trigger never modeled "the night" as a thing with a status.

That said, tumbling window triggers are not free of cost: they carry more configuration (window size, dependency chains, retry policy, delay), they're a specific commitment to "batch cycle" thinking, and for pipelines that genuinely don't care about historical windows — a metadata refresh, a small lookup-table sync — a schedule trigger is simpler and the added state-tracking is pure overhead. Choose the tumbling window when the *unit of time* is meaningful to the business (a reconciliation period, a reporting cycle); choose schedule when only the *cadence* matters.

### The nightly batch window as a business commitment

This is the part of the lesson that has nothing to do with ADF's UI and everything to do with why the UI's settings exist. In a wealth management shop, a typical night looks like this:

- **~11:00 pm** — custodian files land (positions, transactions, prices) via SFTP or a landing storage account. This time is set by the custodian, not by you; you don't control it and often can't even move it much.
- **~11:00 pm – ~4:00/5:00 am** — the actual batch: ingest, validate against expected file counts/row counts, transform, reconcile against prior-day balances, load into the reporting/warehouse layer.
- **~5:00 am** — the hard stop. Whatever runs against the source OLTP system (if the pipeline touches operational systems at all, e.g., pulling reference data or writing back confirmations) must be finished, because the trading day's operational processing resumes and every cycle of contention with a nightly batch is a production incident waiting to happen.
- **~6:00 am** — reports must be in front of relationship managers, compliance, or clients. This deadline is frequently contractual or regulatory in spirit even when not literally in a contract — a wealth management client checking their statement and finding yesterday's numbers is a trust problem, not just a technical delay.

Once you frame it this way, every ADF tuning question stops being abstract and becomes a capacity question against that fixed six-hour window:

- "Should we add more Data Integration Units to this Copy activity?" becomes "does the source server have spare I/O to give us in that window, or are we just moving the bottleneck?" (This is the same point from [L03](./L03-copy-activity.md) about DIUs not being free throughput — it resurfaces here as a scheduling constraint, not just a cost one.)
- "Should the ForEach over fifty tables run in parallel?" becomes "how many of those fifty compete for the same on-prem SQL Server connection pool the self-hosted IR is funneling through, and does that leave headroom for the reconciliation step that has to run after all fifty finish?" ([L04](./L04-control-flow-metadata-driven.md) covers the parallelism trap in general; here it's specifically about whether the parallel load finishes early enough to leave room for what comes after it in the same window.)
- "Can we push the transform into a Mapping Data Flow instead of a stored procedure?" becomes "can we afford the Spark cluster warm-up time inside a six-hour window that's already tight," which is a scheduling argument for the stored-procedure pattern in [L05](./L05-transformation-options.md), not just a cost argument.

The nightly window turns architecture debates into scheduling debates. That reframing — being able to say "that's not a code-quality question, that's a capacity-planning question against an 11pm-to-6am window" — is what separates a candidate who's built demo pipelines from one who's run a real batch shop.

### Overrun handling: concurrency limits and timeouts

The unglamorous but load-bearing settings:

- **Pipeline concurrency.** Every pipeline has a concurrency setting controlling how many instances of it can run at the same time. Left at a permissive default, a trigger that fires again before the prior run finished will happily start a second, overlapping instance. For a nightly load pipeline, two instances of the same load running concurrently against the same target tables is exactly the double-load scenario that breaks reconciliation — the same rows get counted twice, or a MERGE from one run collides with an in-flight MERGE from another, and the positions file no longer ties out to the custodian's numbers. The fix is deliberate: set concurrency to 1 on pipelines where a second concurrent run is never valid, and decide explicitly what should happen to the trigger's next scheduled fire when that limit is hit (skip it, queue it, or alert someone — this is a choice you make, not a thing ADF decides for you by default).
- **Activity timeouts.** Every activity has a timeout setting. Leaving this at whatever the default is means a single hung Copy activity — a stalled network connection to a custodian's SFTP server, a query that's waiting on a lock on the source — can sit there consuming the batch window until some very long default elapses, at which point you've burned hours you didn't have and blown the 6am deadline anyway. Setting timeouts deliberately, per activity, based on "how long should this realistically ever take," turns a silent multi-hour hang into a fast, loud failure that a retry policy or an on-call alert can act on while there's still time left in the window.
- **Retry policy.** Retries on an activity are for genuinely transient failures — a self-hosted IR node's network blip, a brief lock timeout on the source. A small number of retries with a short interval buys resilience against noise. Retrying a *logical* failure (bad data, a schema mismatch) just delays the loud failure you actually need, at the cost of window time you can't get back. This is a design decision made per activity with a stated reason, covered further in [L09](./L09-monitoring-and-operations.md#retries).

The throughline: ADF's defaults are permissive because the product doesn't know your business commitment. "Rarely the policy the business wants" is the honest framing — the tool will let a run overlap, let an activity hang, and let a retry mask a real problem unless you go configure it not to, and in a shop with a hard 6am deadline and an auditor asking "how do you know last night's numbers are right," leaving those at default is a gap you'll be asked about.

### Diagram: the overnight cycle

```mermaid
flowchart LR
    A["11:00pm<br/>Custodian files land<br/>(event trigger fires)"] --> B["Ingest & validate<br/>(row/file counts)"]
    B --> C["Transform & reconcile<br/>against prior-day balances"]
    C --> D["Load to reporting layer"]
    D --> E["5:00am cutoff<br/>OLTP resumes — no more writes"]
    D --> F["6:00am<br/>Reports delivered"]

    G["Tumbling window trigger<br/>(hourly windows, self-dependency)"] -.owns state for.-> B
    G -.owns state for.-> C
    G -.owns state for.-> D

    H["Concurrency limit = 1<br/>+ activity timeouts"] -.guards.-> B
    H -.guards.-> C
    H -.guards.-> D

    style A fill:#2b6cb0,color:#fff
    style E fill:#c53030,color:#fff
    style F fill:#c53030,color:#fff
```
*The batch window is bounded by two hard deadlines (5am cutoff, 6am delivery); the tumbling window trigger and concurrency guards exist to protect the middle from overrun.*

## The workflow (copy this)

1. **Classify the trigger need before opening the ADF UI.** Ask: does this pipeline need to know about a specific span of time as a first-class thing (a reconciliation period, a reporting cycle)? If yes, tumbling window. Does it just need to run on a cadence with no meaningful concept of "which window," and overlap/miss is tolerable or handled elsewhere? Schedule trigger. Does it need to react to a file arriving with no fixed clock time? Event-based trigger via Event Grid.
2. **For the core nightly load, create a tumbling window trigger.** Set window size to match the natural unit of the business cycle (often one day, sometimes finer if you're processing intraday custodian drops). Set the start date to when historical backfill should begin — set it in the past deliberately if you need ADF to walk forward and populate history, or set it to "now" if backfill isn't wanted.
3. **Configure the retry policy on the trigger itself** — number of retries and interval for a window that fails, separate from any activity-level retry inside the pipeline.
4. **Wire dependencies.** If a downstream aggregation pipeline's window must wait for the raw-load window to succeed, add that as a tumbling window dependency (up to five, including self). Add the self-dependency on the raw-load trigger if window N truly must not start before window N-1 succeeded — decide this deliberately; not every nightly pipeline needs strict window-to-window ordering, and forcing it where it isn't needed just serializes work that could safely run in parallel.
5. **Set pipeline concurrency explicitly** on every pipeline invoked by a nightly trigger — usually 1 for the core load pipeline — rather than accepting whatever the default is.
6. **Set activity timeouts deliberately** on the Copy/Lookup/Stored Procedure activities in the critical path, sized to "how long should this realistically take," not left at whatever default ships.
7. **Publish and test with a real backfill run** against a short historical range before trusting it against production data — confirm the concurrency limit on backfill windows won't itself blow past the batch window if run during business hours.
8. **Document, next to the trigger, the three business timestamps it exists to serve** — file-arrival time, source-system cutoff, report-delivery deadline — so the next engineer (or the next you, at 2am on an incident call) doesn't have to reverse-engineer why the window is sized the way it is.

## Produce the artifact

Build a two-trigger mini pipeline that demonstrates the schedule-versus-tumbling-window distinction concretely:

1. A **schedule trigger** on a trivial pipeline (e.g., a Lookup + a Set Variable) firing every 5 minutes, purely to observe that it has no memory of prior runs in the trigger monitoring pane beyond "fired at time T."
2. A **tumbling window trigger** with a 15-minute window size, self-dependency enabled (window N waits on window N-1), and a start date 2 hours in the past — so on publish you can watch ADF backfill eight historical windows in sequence, respecting the self-dependency, and observe each window's individual status in the monitor.
3. Deliberately fail one historical window (point it at a bad parameter or a Lookup that errors), watch the self-dependency hold up every subsequent window behind it, then use the monitoring pane's rerun-this-window action to fix and replay just that one window, and confirm the windows behind it then proceed.
4. Write up, in your own words, the one paragraph you'd say in an interview: "here's a screenshot of a tumbling window trigger's per-window status list, here's what happened when I broke one window on purpose, and here's how the self-dependency and rerun-one-window feature are what a schedule trigger cannot give you." That paragraph, backed by the screenshot, is the artifact — it's the difference between "I read about tumbling windows" and "I made one fail and fixed it."

## Pitfalls

- **Using a schedule trigger for the core nightly load "because it's simpler," then discovering there's no clean way to answer "did last Tuesday's load succeed."** The tell: someone asks for a status report on a specific past night and the answer requires digging through raw pipeline-run history by timestamp instead of looking at one window's status.
- **Leaving pipeline concurrency at its permissive default on the nightly load pipeline.** The tell: a run that's still executing at 11:05pm because a custodian file arrived late, colliding with the same trigger firing again — or firing a manual rerun on top of a still-running scheduled run — and producing a double-load that a downstream reconciliation catches (or worse, doesn't catch) the next morning.
- **Building a strict self-dependency chain across every single window when only some windows actually depend on their predecessor.** The tell: a pipeline that used to run in parallel batches now takes six hours instead of ninety minutes because every window is needlessly waiting on the one before it, and nobody remembers why the chain was set up that strict.
- **Treating backfill as something you engineer by hand (a script that loops over dates and re-triggers manually) instead of setting the trigger's start date in the past and letting the tumbling window mechanism do it.** The tell: a homegrown "replay the last 30 days" script exists next to a tumbling window trigger that was fully capable of doing that natively.
- **Confusing "the trigger retried and eventually succeeded" with "the data is correct."** A retry on a transient network blip is fine; a retry that happens to succeed on attempt 3 because a race condition resolved itself is not a success you should trust without also checking the actual row counts. This is where [L09](./L09-monitoring-and-operations.md)'s reconciliation-surface discipline picks up.
- **Sizing activity timeouts by copying a default from a tutorial rather than from the actual expected duration of the step.** The tell: a stalled SFTP connection to the custodian eats two hours of a six-hour window before anything alerts anyone, because the timeout was left generous "to be safe."
- **Forgetting that event-based triggers fire on the Event Grid event, not on "the file is fully written."** A large file landing via multi-part upload can, depending on the storage client and settings, generate a blob-created event before the write is complete, triggering a Copy that reads a partial file. The tell: intermittent, unexplainable row-count shortfalls that correlate with file size, not with any pipeline logic.

## Common misconception

> "A tumbling window trigger is just a schedule trigger with a fancier name — same recurrence idea, no real functional difference."

This misses the entire point. A schedule trigger has no concept of a "window" as a status-bearing object — it fires and forgets. A tumbling window trigger tracks the success/failure state of every window it has ever owned, supports rerunning one specific historical window as a first-class monitoring action, and can backfill automatically from a past start date without any custom scripting. Those are structural capabilities a schedule trigger simply does not have, not a naming preference.

> "Retries are always a safety net — more retries is always safer."

More retries on a genuinely transient fault (a network blip) is safer. More retries on a deterministic logical failure (bad data shape, a broken stored procedure) just burns batch-window time before you get the loud failure you needed forty minutes ago, and can mask a real problem behind an eventual accidental "success."

> "The nightly batch window is an engineering constraint we can push back on if we need more processing time."

In a regulated financial shop it is frequently the reverse: the window's edges (custodian delivery time, OLTP resumption time, report deadline) are set by parties outside engineering — the custodian, the trading desk, the client-facing business — and engineering's job is to fit the work inside those edges, not negotiate them away. Treating the window as a soft target is a fast way to lose credibility with an operations owner who has already had that conversation with the business once.

## Check yourself

<details><summary>1. A trigger fires every night at 2am regardless of whether last night's run succeeded. What kind of trigger is this, and what's the one thing it fundamentally cannot tell you?</summary>

A schedule trigger. It cannot tell you the status of any specific past run/window — it has no per-window state, only "did it fire at this timestamp." You'd have to go inspect raw pipeline-run history to reconstruct what happened on any given night.
</details>

<details><summary>2. What does it mean for a tumbling window trigger to depend on itself, and why would you configure that?</summary>

Self-dependency means window N will not start until the same trigger's window N-1 has succeeded — a chain across time. You'd configure it when the business logic genuinely requires strict in-order processing (e.g., a running balance that must be computed on top of the previous period's confirmed balance), not just because it sounds safer by default.
</details>

<details><summary>3. A tumbling window trigger's start date is set two weeks in the past. What happens on publish, and what's this called?</summary>

ADF walks forward generating and executing every window from that start date to now, subject to a configurable concurrency limit on how many windows run at once — this automatic historical catch-up is the trigger's backfill behavior, not a separate feature you build.
</details>

<details><summary>4. Why is "let's add more parallelism to the ForEach loading fifty tables" a scheduling question as much as a performance question in this context?</summary>

Because the ceiling isn't just throughput, it's whether the extra concurrent load against a shared on-prem SQL Server (through a self-hosted IR) finishes early enough to leave room for whatever runs after it — reconciliation, report generation — before the 5am OLTP cutoff and 6am report deadline. Parallelism that saturates the source can extend total wall-clock time rather than shrink it, which directly threatens the window.
</details>

<details><summary>5. What's the concrete business consequence of leaving pipeline concurrency at a permissive default on the core nightly load pipeline?</summary>

If the trigger fires again (or is manually rerun) while a prior run is still executing, two instances can run concurrently against the same target tables — a double-load. In a shop that reconciles daily positions/balances against a custodian, that surfaces as a reconciliation break, which is treated as a serious operational incident, not a shrug-and-rerun.
</details>

<details><summary>6. Name the three trigger categories and, for each, the situation where it's the natural fit.</summary>

Schedule (plain cadence, no meaningful concept of "which window," overlap/miss tolerable); tumbling window (the unit of time itself is business-meaningful — a reconciliation period or reporting cycle — and you need per-window status, dependency chains, and backfill); event-based (there's no fixed clock time at all, and processing should start the instant an external event, like a file landing in storage, occurs).
</details>

## Terms used

- Schedule trigger — see [../dictionary.md](../dictionary.md)
- Tumbling window trigger — see [../dictionary.md](../dictionary.md)
- Event-based trigger / Event Grid — see [../dictionary.md](../dictionary.md)
- Self-hosted integration runtime (SHIR) — see [../dictionary.md](../dictionary.md)
- Data Integration Units (DIUs) — see [../dictionary.md](../dictionary.md)
- Backfill — see [../dictionary.md](../dictionary.md)
- Pipeline concurrency — see [../dictionary.md](../dictionary.md)

## Going deeper

- [L04-control-flow-metadata-driven.md](./L04-control-flow-metadata-driven.md) — the ForEach parallelism trap this lesson's capacity-question framing builds on.
- [L05-transformation-options.md](./L05-transformation-options.md) — why Mapping Data Flow warm-up time is a scheduling cost, not just a billing one, inside a fixed batch window.
- [L06-incremental-loading.md](./L06-incremental-loading.md) — the idempotency that makes rerunning one tumbling window safe in the first place.
- [L09-monitoring-and-operations.md](./L09-monitoring-and-operations.md) — how you find out a window actually broke, retry policy with a stated reason, and building a reconciliation surface an operations owner trusts at 2am.
- [L10-architecture-and-judgment.md](./L10-architecture-and-judgment.md) — designing the whole batch cycle for a regulated wealth management firm, including tie-out to the custodian file as a pipeline-failing test.
- [../../data-engineering-warehousing/_index.md](../../data-engineering-warehousing/_index.md) — the conceptual companion guide; this lesson intentionally does not re-teach general batch-vs-streaming theory.
- [../../time-clocks-timezones/_index.md](../../time-clocks-timezones/_index.md) — wall-clock recurrence, daylight-saving edge cases, and timezone handling that a schedule trigger's recurrence settings depend on.
- [../../resilience-failure-handling/_index.md](../../resilience-failure-handling/_index.md) — general retry/timeout/backoff judgment that this lesson applies specifically to trigger and activity configuration.
