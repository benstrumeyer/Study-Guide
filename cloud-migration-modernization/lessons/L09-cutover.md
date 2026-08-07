# Cutover

> The night the migration actually happens — a numbered, timed, owned runbook; a rehearsal run until timings stop moving; a rollback trigger written down before anyone is tired enough to argue with it; and a definition of "done" that doesn't arrive until the first quarter-end after go-live.

**Tier:** Expert
**Lesson handle:** L09-cutover

## TL;DR

- A cutover plan is a runbook, not a memo: every step numbered, timed, and owned, with a verification attached to each one. If a step reads "migrate the database," it isn't a step yet — it's a placeholder for the ten steps you haven't written.
- You do not know the real timing until you've rehearsed against production-scale data at least twice. The first rehearsal finds the plan's lies; the second confirms the fix. Rewrite the plan around the measured numbers, not the estimates.
- The rollback trigger is an observable condition plus a clock — "if the control total does not reconcile by 04:00, we roll back" — decided in the calm of a Tuesday planning session, not in the fog of a Saturday 3 a.m. when everyone has four hours of sunk cost and none of them are objective anymore.
- Go/no-go criteria are written before the meeting. If they get written during the meeting, the meeting becomes a negotiation over what "ready" means, held by the people least equipped to negotiate it under pressure.
- Zero-downtime patterns are real for some workloads and theater for others. Say which is which — a regulated firm's clearing job that must not overlap two data stores is not a candidate for blue-green, and pretending otherwise is how you get an incident with a name.
- The cutover isn't over at go-live. It's over after the first full cycle of every batch process the app touches — nightly, weekly, month-end, quarter-end — because that's the diet of inputs that finds the bugs your test data never fed the system.
- Composure is a technical skill. The plan's job is to make the night boring; if the room is calm, the plan worked.

## Intuition

Think of cutover like moving a hospital patient off one ventilator and onto another, mid-surgery, without a heartbeat gap. Nobody does that improvisationally. There's a checklist, a second person reading it aloud, a third person watching the monitor, and everyone already agrees — before the first tube is touched — what "this isn't working" looks like and what happens the instant it's observed. Nobody debates it in the moment, because in the moment everyone in the room has a reason to keep going ("we're so close," "it'll probably settle," "switching back is scarier than pushing through"). That reasoning is available at 2 a.m. whether or not it's true. The whole discipline of cutover planning exists to take decisions away from 2-a.m.-you and hand them to Tuesday-afternoon-you, who is rested, has time, and isn't emotionally invested in "just fifteen more minutes."

A wealth management firm's overnight batch is the ventilator. Positions, NAV calculations, custodial feeds, compliance reports — none of it can silently skip a night. The cutover plan is the checklist taped to the machine.

## What's actually happening

A cutover is the moment the system of record changes — the point after which reads and writes go to the new platform and the old one is either off, read-only, or kept warm as an escape hatch. Everything before that moment (discovery, the 6 R's decision, database migration tooling, application porting, identity plumbing, the strangler fig, dual-run reconciliation) exists to make this moment survivable. Everything the covered lessons built — LRS or MI link keeping a target database in sync, the dual-write/dual-read discipline, the reconciliation pack — gets *exercised*, not designed, during cutover. If you're inventing verification logic during the cutover window, something upstream was skipped.

Three properties define a good cutover plan, and each one is a discipline, not a document format:

**It's decomposed past the point of comfort.** "Migrate the database" is not a step. It's a chapter heading hiding a dozen real steps: stop the app's write path, confirm zero in-flight transactions via a query against the source, kick off (or finish) log replay to the target, validate the target's LSN/log-sequence position matches source, run the control-total query, get a named person to eyeball the diff, flip the connection string, smoke-test three specific transactions, watch the error rate for a fixed window. Each of those has an owner, an expected duration, and a pass/fail check that isn't "looks fine." The reason to decompose this far isn't paperwork — it's that a step without a verification is a step where failure is silent, and a step without an owner is a step where the fix waits for someone to notice nobody's doing it.

**It's calibrated by rehearsal, not estimation.** Your first draft's timings are guesses dressed as a schedule. "Final sync: 20 minutes" is a number someone typed because it sounded plausible. Run it for real — against a copy of production-scale data, on hardware/network paths as close to cutover-night reality as you can get — and the guesses will be wrong, usually in one direction: too optimistic. A log-replay catch-up that takes 4 minutes against a 2 GB test database can take 90 minutes against a 400 GB production one, because the bottleneck was never the tool, it was network throughput or transaction-log volume that your sample data didn't have enough of to expose. Rehearse until timings *stop moving between runs* — that's the signal you've found the real bottleneck rather than a fluctuation. Then rewrite the runbook around what you measured. A runbook whose times came from imagination will fail exactly where imagination was worst: the part nobody had done before.

**It has a decision already made for every branch, including the bad ones.** The plan everyone writes covers the happy path. The plan that survives contact covers: what if step 6 takes three times as long as budgeted; what if the control totals don't reconcile; what if we're two hours into a four-hour window and forty percent behind. Pre-committing those decisions is the entire point — not because you can predict every failure, but because deciding under pressure with a clock running produces worse judgment than deciding on a whiteboard two weeks earlier with no clock at all.

### The cutover sequence

The shape is the same across almost every migration, because the physics is the same: you cannot have two systems both being the live system of record for the same data, so there is always a moment of exclusivity, however short.

```mermaid
sequenceDiagram
    participant Users
    participant App as App (old→new)
    participant Old as Source DB
    participant New as Target DB
    participant Team as Cutover Team

    Team->>Users: T-72h: comms sent, maintenance window announced
    Team->>App: T-24h: DNS TTL already lowered (was T-5 days)
    Team->>Old: T-0: Quiesce — block new writes, drain in-flight work
    Old-->>Team: Confirms zero in-flight transactions
    Team->>New: Final sync — last log batch / delta applied
    New-->>Team: Sync confirmed caught up (LSN match)
    Team->>Team: Verify — control totals, checksums, smoke tests
    alt Verification passes
        Team->>App: Flip — connection strings / DNS / traffic weight
        Team->>Users: Open — traffic resumes on New
        Team->>Users: Post-cutover comms: "live on new platform"
    else Verification fails past trigger time
        Team->>Old: Rollback — revert flip, re-open on Old
        Team->>Users: Rollback comms sent
    end
```
*The five-beat sequence — quiesce, final sync, flip, verify, open — with the rollback branch as a first-class output, not an afterthought.*

Notice verification sits **before** the flip in the happy path, not after — you check the target is trustworthy before you send users to it, then you check again once real traffic hits it. Two verification gates, not one.

### The decision tree for "behind schedule, window closing"

This is the artifact almost nobody pre-writes, and the one that matters most, because it's the only step exercised exclusively under stress.

```mermaid
flowchart TD
    A["2 hrs into a 4-hr window.<br/>Where are we vs. plan?"] --> B{Which step are we stuck on?}
    B -->|Final sync still running| C{Will it finish by trigger time<br/>at current observed rate?}
    C -->|Yes, with margin| D[Continue. Re-check at next checkpoint.]
    C -->|No / uncertain| E[Invoke rollback trigger.<br/>No further debate — that was the point of writing it down.]
    B -->|Sync done, control totals don't match| F{Is the diff on the<br/>pre-approved expected-difference list?}
    F -->|Yes| D
    F -->|No| E
    B -->|Flip done, smoke tests failing| G{Is failure isolated to<br/>one non-critical path?}
    G -->|Yes, and owner signs off live| H[Proceed with the failing path<br/>flagged for immediate hotfix.]
    G -->|No, or touches money/positions/compliance| E
```
*Every branch resolves to an action decided in advance. The only judgment call left on the night is "which branch am I in" — never "what should we do."*

## The workflow (copy this)

This is the shape of a real cutover engagement, in the order you actually run it. Timescales assume a mid-size application with an Azure SQL Managed Instance target and an App Service (Windows Containers or Linux, per L05) front end; adjust magnitudes, not the sequence.

**T-minus 4 to 6 weeks — negotiate the change freeze and book the window.**
Every app the migrating system touches (upstream feeds, downstream consumers, the reporting job that reads its database directly at 6 a.m.) needs its owning team to agree to a freeze around the cutover date. This is a negotiation, not an announcement — the trading desk that "can't possibly" go dark on a Friday close will tell you that loudly and early if you ask early enough to route around it. Get the freeze window in writing, with named approvers, because "we discussed it in a hallway" evaporates the first time someone wants to ship a hotfix into the frozen window.

**T-minus 3 to 4 weeks — first rehearsal, against a production-scale copy.**
Restore a real backup (or run the equivalent data-volume synthetic set) into a scratch environment and run the entire runbook, start to finish, timing every step with a stopwatch, not a guess. This rehearsal's job is to find out what's wrong with the plan. Expect it to be wrong. Common surprises: a step assumed serial that's actually blocked on a manual approval from a team in a different time zone; a "5-minute" schema validation that's 40 minutes because nobody accounted for index rebuild; a script that works against a laptop-sized database and chokes on production volume. Write down every deviation from the plan as you hit it — don't fix and move on, log it, because the log becomes tomorrow's revised runbook.

**T-minus 1 to 2 weeks — revise the runbook around measured reality, then rehearse again.**
Rewrite the plan using the actual observed durations, not the original estimates, and add buffer based on the *variance* you saw, not a flat percentage guess. Run the whole thing again. If timings are still moving significantly between runs, you haven't found the real bottleneck yet — keep rehearsing. If they've settled, you're ready to schedule the real thing and set the trigger times against real data.

**T-minus 5 to 7 days — lower DNS TTLs.**
If the cutover flips DNS (custom domain repointing, Traffic Manager/Front Door profile change) rather than purely a connection-string swap, drop the TTL on the relevant records days ahead, not hours ahead. A record cached at a 24-hour TTL means some fraction of users are still hitting the old endpoint a full day after you flipped, which turns "cutover" into "cutover, mostly, eventually" and makes your verification window meaningless for anyone behind a stale cache.

**T-minus 3 to 5 days — go/no-go meeting.**
Attendees: the technical cutover lead, the application owner, the DBA or platform engineer who ran the rehearsals, a business stakeholder who can speak to whether this week is actually safe from a business-calendar standpoint (not month-end week, not the week of a board report), and whoever owns the rollback decision if it isn't the technical lead. Criteria for "go" are read aloud from a document written before the meeting: rehearsal timings within tolerance, freeze window confirmed with all dependent teams, rollback plan tested (not just written), comms drafted and approved, on-call coverage confirmed for the cutover window and the following business day. If a criterion isn't met, the meeting's only job is to say "no-go, reconvene when it is" — not to argue the criterion down in the room. That argument, if it happens, is the single clearest sign the criteria were written too late.

**T-minus 1 to 3 days — comms go out.**
Internal: exact window, exact escalation path, exact rollback criteria restated for anyone who wasn't in the go/no-go meeting. Client-facing: plain language, no infrastructure jargon, a stated window with margin built in ("service may be briefly unavailable between 11 p.m. and 3 a.m. Saturday" when your real budget is 90 minutes), and — this part gets skipped constantly — an explicit statement of what does *not* change for the client (their login, their data, their reports) so the message doesn't read as bigger news than it is.

**Cutover night — quiesce, final sync, flip, verify, open.**
Run the runbook. Every step's owner confirms completion in the shared channel/doc as they finish it — not a chat message, a checked box against a timestamp, because the record of what happened and when is itself a deliverable (regulators and postmortems both want it). The rollback trigger's clock is visible to everyone, on a shared screen if you're doing this as a room, because the whole design intent is that nobody has to *remember* to check the time under stress.

**T-plus 0 to 24 hours — hypercare.**
Elevated on-call, tighter monitoring thresholds, a named person watching error rates and business control totals continuously rather than on alert-only. This is not the same as "cutover is still happening" — the flip already happened — it's active attention during the highest-uncertainty period.

**T-plus 1 day to 1 full business cycle — the real acceptance window.**
Don't declare victory at go-live. Declare it after the first run of every batch process the app owns has completed and been checked: the nightly job, the week-end job, the month-end close, the quarterly report, the integration that only fires on the 15th. Each of these is a distinct rehearsal you cannot do in advance except synthetically, because each one exercises a code path and a data shape that daytime traffic never touches. Keep a checklist of every periodic job with its next scheduled run date, and don't mark the migration complete until each has run clean at least once on the new platform.

## Produce the artifact

Build the actual runbook skeleton you'd hand to a cutover room. A usable version has, per row: step number, description ending in a verifiable outcome (not an activity), owner, budgeted duration (from rehearsal, not estimate), verification method, and rollback implication if it fails.

```markdown
| # | Step | Owner | Budget (rehearsed) | Verification | If it fails |
|---|------|-------|--------------------|---------------|-------------|
| 1 | Freeze confirmed: no deploys/schema changes to source since T-1hr | Release mgr | 5 min | Deploy log shows last change > T-1hr | Hold; do not proceed |
| 2 | Quiesce app: disable write endpoints, drain job queue | App owner | 10 min | Queue depth = 0, 0 active writes in source DB (`sys.dm_tran_active_transactions`) | Retry drain; escalate if queue not draining |
| 3 | Confirm zero in-flight transactions on source | DBA | 5 min | Query returns 0 rows for >2 min sustained | Extend quiesce; do not proceed to sync |
| 4 | Final log sync to target (LRS or MI link catch-up) | DBA | 35 min (rehearsed p90) | Target LSN == source LSN; replication lag = 0 | If lag not closing after 20 min, invoke rollback-watch |
| 5 | Run control-total query set (positions, open orders, market value) | DBA + business owner | 10 min | Diff within pre-approved tolerance list (see L08) | Any out-of-tolerance diff → escalate to go/no-go lead immediately |
| 6 | Flip connection string / traffic weight to target | Platform eng | 5 min | App config reload confirmed, health check green | Revert flip |
| 7 | Smoke test: 3 named critical transactions | QA + app owner | 15 min | All 3 pass end-to-end incl. downstream feed | Any fail on a money/compliance path → rollback |
| 8 | Open to full traffic | Platform eng | 5 min | Error rate < baseline +1% over 15 min window | Elevated errors sustained 15 min → rollback |
| 9 | Send "live" comms (internal + client) | Comms owner | 10 min | Sent, ack'd by stakeholder | n/a |
```

Pair it with the rollback trigger, written as a standalone line the whole room can see:

> **Rollback trigger:** If the control-total diff (Step 5) is outside the pre-approved tolerance list at any check after **04:00**, OR if replication lag has not reached zero by **03:30**, we roll back. This decision is pre-made. No vote is taken at the time.

And the T-plus batch-cycle checklist:

```markdown
| Batch job | Frequency | Next due after go-live | Checked clean? |
|---|---|---|---|
| Nightly position feed | Daily | T+1 | ☐ |
| Weekly reconciliation report | Weekly | T+5 | ☐ |
| Month-end NAV close | Monthly | T+22 | ☐ |
| Quarterly compliance report | Quarterly | T+80 | ☐ |
| 15th-of-month custodial file | Monthly | T+10 | ☐ |
```
The migration isn't "done" until every row is checked, not just the ones inside the first week.

## Pitfalls

- **A one-line step hiding ten real ones.** "Migrate the database" or "deploy the app" surviving into the final runbook is the tell that decomposition stopped too early. Ask "what does the person doing this actually type/click/run, and how do they know it worked?" of every line until the answer is a single action with a single check.
- **Rehearsing against toy data.** A rehearsal against a 500 MB sample when production is 300 GB tells you the mechanism works, not how long it takes or where it breaks. The tell: rehearsal timings that feel suspiciously smooth and fast. Real production-scale data surfaces the bottleneck that toy data can't — usually I/O, log volume, or index rebuild time.
- **Trusting the first rehearsal's numbers.** One clean run isn't calibration, it's luck or a warm cache. Run it again. If the second run's timings match the first, you've found something real; if they moved by 30%, you haven't found the bottleneck yet, you found variance.
- **Writing go/no-go criteria in the meeting itself.** The tell is a go/no-go meeting that runs long. If people are debating what "ready" means during the meeting, the criteria weren't written down beforehand — which means whoever argues best wins, not whoever is right.
- **DNS TTL dropped the same day as cutover.** The tell: users still hitting the old endpoint hours after the flip, with no clear reason why, until someone remembers the TTL was still 24 hours at flip time. Drop it days ahead, always.
- **A rollback trigger defined as a feeling instead of a number and a clock.** "We'll roll back if it feels too risky" is not a trigger, it's a permission slip for whoever's most tired to keep pushing forward at 3 a.m. because rolling back feels like admitting failure. Write the number and the time before the night starts.
- **Treating go-live as the finish line.** The tell: the team stands down hypercare and reassigns engineers the morning after cutover, then the month-end job breaks three weeks later and nobody remembers which runbook step touched the reporting pipeline. Keep the batch-cycle checklist open until every periodic job has run clean.
- **Promising zero-downtime where the workload structurally can't have it.** A workload with a single write path and a compliance requirement that no transaction be processed twice is not a blue-green candidate — there is a real moment of exclusivity somewhere, and the honest move is to shrink that window with tools like LRS/MI link, not to sell a stakeholder on "zero downtime" you can't deliver and then improvise around the gap on the night.
- **No one owns "am I behind schedule" as a standing question during the window.** Without a pre-agreed check cadence (e.g., "reassess against the plan every 30 minutes"), a team can be quietly 90 minutes behind and not register it until the window is nearly closed and the decision tree has to be improvised instead of consulted.

## Common misconception

> "We'll figure out the rollback decision if we need it — the team on the call is smart, they'll make the right call in the moment."

The team on the call at 3 a.m. is the same smart team, running on four hours of adrenaline and eight hours awake, with real sunk cost in every completed step behind them. That is precisely the condition under which good engineers make bad calls — not because they're less capable, but because "we're so close" and "surely it'll settle" are true-feeling thoughts regardless of whether they're true. The fix isn't a smarter room at 3 a.m., it's a decision made by a calmer room weeks earlier and handed to the 3-a.m. room as a fact, not a choice.

> "Zero-downtime is always achievable with the right pattern — if we're taking an outage, we didn't try hard enough."

Some workloads genuinely support it (stateless web tier behind a load balancer, blue-green with a fully synced read replica). Some don't — a workload with a single authoritative write path, strict ordering requirements, and a regulator who cares about "was any transaction processed against two systems simultaneously" has a real, physical moment where old and new cannot both be live. Selling "zero downtime" into that shape doesn't remove the exclusivity window, it just hides it from the plan, which means it surfaces uncontrolled during the cutover instead of controlled and small.

> "The migration is done when the app is live on the new platform."
The app is live. The migration proved nothing yet about the systems that only run once a month or once a quarter. Those are still untested in production until they've actually run.

## Check yourself

<details><summary>Why is "migrate the database" not an acceptable runbook step, even though it's technically true?</summary>
Because it has no owner action and no verification attached — it's a chapter heading, not an instruction. A real step is something one person does (or one script executes) with a single defined check for success. "Migrate the database" hides at minimum: quiesce, confirm zero in-flight transactions, final sync, verify LSN match, run control totals — each with its own timing and failure mode. If the runbook has a step like this, decompose it before the cutover, not during.
</details>

<details><summary>Why must the rollback trigger be defined as an observable condition plus a clock, rather than left to judgment on the night?</summary>
Because judgment on the night is systematically biased toward continuing — everyone in the room has invested hours and has a plausible-sounding reason to push fifteen more minutes ("it's probably just catching up"). A trigger with a specific measurable condition ("control total mismatch") and a specific time ("04:00") removes the decision from that biased moment and hands it to whoever wrote it down earlier, when they weren't tired and had no sunk cost.
</details>

<details><summary>Why run the rehearsal against production-scale data rather than a representative sample, and why run it more than once?</summary>
Bottlenecks in cutover steps are usually volume-driven — log replay catch-up time, index rebuild time, network transfer time — and a small sample hides them because the bottleneck simply hasn't appeared yet at that scale. One rehearsal establishes that the mechanism works; it doesn't establish the timing, because a single run could be an unusually fast or slow outlier. Run it until timings stop moving between runs — that convergence is the actual signal that you've found the real bottleneck rather than measured noise.
</details>

<details><summary>Why lower DNS TTLs days ahead instead of hours ahead?</summary>
DNS resolvers and clients cache records for up to the TTL duration. If the TTL is still 24 hours when you flip, a meaningful fraction of traffic keeps resolving to the old endpoint for up to a day after cutover — which means your post-flip verification window doesn't actually represent all your users, and "cutover" quietly becomes a multi-day partial state instead of a clean, verifiable moment.
</details>

<details><summary>Why isn't go-live the end of the migration for a wealth management application specifically?</summary>
Because daily traffic doesn't exercise every code path the app has — the systems that compute NAV at month-end, generate the quarterly compliance report, or push a custodial file on the 15th run on their own calendar and touch data volumes, aggregations, and integration points that nightly traffic never does. Those code paths are still functionally unverified in production until they've actually executed there. Calling the migration complete before that first full cycle means shipping untested behavior into the one part of the system a regulated firm can least afford to have silently wrong.
</details>

<details><summary>Give one honest example of where "zero-downtime cutover" is a real pattern, and one where claiming it would be dishonest.</summary>
Real: a stateless web/API tier behind a load balancer or Front Door, cutting over via weighted traffic shifting while both old and new can correctly serve independent, idempotent reads/writes — genuine blue-green is achievable because there's no single authoritative write path being torn in two. Dishonest: a workload with one write-of-record for financial transactions (e.g., position updates) where old and new both being live simultaneously risks double-processing or ordering violations that a regulator cares about — there, a real (even if short) exclusivity window exists, and the honest move is to minimize it with mechanisms like Log Replay Service or the MI link, not to claim it away.
</details>

## Terms used

- Cutover, quiesce, control total, rollback trigger — see [../dictionary.md](../dictionary.md)
- Log Replay Service (LRS), Managed Instance link (MI link) — see [../dictionary.md](../dictionary.md)
- DNS TTL, hypercare, go/no-go — see [../dictionary.md](../dictionary.md)
- Blue-green deployment, strangler fig — see [../dictionary.md](../dictionary.md)

## Going deeper

- [L04-migrating-the-database.md](./L04-migrating-the-database.md) — the LRS/MI link mechanics this lesson's "final sync" step relies on.
- [L07-strangler-fig-incremental.md](./L07-strangler-fig-incremental.md) — when cutover is one seam in a longer incremental program rather than a single big-bang night.
- [L08-dual-run-and-reconciliation.md](./L08-dual-run-and-reconciliation.md) — where the control-total queries and tolerance list used in Step 5 come from; read this one first if you haven't.
- [L10-program-level-judgment.md](./L10-program-level-judgment.md) — sequencing cutovers across a portfolio of applications rather than one at a time.
- [../../release-management/_index.md](../../release-management/_index.md) — runbook discipline, change windows, and rollback planning in the general (non-migration) case.
- [../../incident-response/_index.md](../../incident-response/_index.md) — the muscle memory a cutover borrows: comms cadence, named roles, decisions pre-made under a clock.
- [../../sre-reliability-engineering/_index.md](../../sre-reliability-engineering/_index.md) — error budgets and hypercare monitoring thresholds for the post-cutover window.
