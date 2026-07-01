# Detection: Making Silent Failures Loud

> Silent failures produce silence, so you alert on the absence of expected good — data-freshness, job-success heartbeats, and reconciliation checks — to shrink time-to-detect from days to minutes.

**Tier:** Intermediate · **Lesson handle:** A detection inventory: one freshness alert, one heartbeat alert, and one reconciliation check written out for a real integration in your stack, with thresholds and escalation owners named.

---

## Intuition

Think about a water pipe that springs a leak inside a wall. The pipe is not screaming. The water pressure gauge at the street reads normal because the flow is still happening — it's just going to the wrong place. The first symptom you notice is a soft spot in the drywall three weeks later, and by then the damage is deep.

Silent integration failures work exactly the same way. A sync job between your CRM and your incentives platform stops running. No crash. No stack trace. No email from a vendor. The job simply ceases. Meanwhile, research coordinators are looking at participant records that are three days stale, and the first signal is a panicked call from a coordinator who tried to send an incentive to a participant who had already been disqualified — a disqualification that never propagated because the sync died.

The gap between when the failure started and when a human noticed — the time-to-detect — is the single most controllable variable in an incident. Rung 7 will teach you to reconstruct that gap forensically. This lesson teaches you how to shrink it before the incident starts. The lever is not better error messages. It is actively alerting on the absence of the things that should be happening, rather than passively waiting for something to yell at you.

---

## What's actually happening

### The three categories of silent failure detection

There are three distinct instruments in the detection toolkit, and you need all three because each catches a different failure mode.

**Data-freshness alerts** ask: when did this dataset last change, and is that too long ago? Every dataset in a glue stack has a natural update cadence. A participant profile table in Supabase that is fed by a nightly sync job from the CRM should have rows with `updated_at` timestamps that are never more than 26 hours old (nightly + a buffer). If the maximum `updated_at` across the table hasn't moved in 27 hours, something upstream is wrong — the sync job may have stopped, the CRM's outbound webhook may have silently started dropping events, or a schema change broke the ingest. The freshness alert doesn't tell you which one. But it tells you in hour 27 instead of day 4.

Freshness alerts are most natural for datasets that update on a known schedule. They are less useful for event-driven data that genuinely might not arrive for days (for example, a table that records rare admin override events). Apply them where the cadence is predictable.

**Job-success heartbeat alerts** ask: did this job run successfully in the window I expected? This is conceptually different from a freshness alert. A freshness alert watches the data. A heartbeat alert watches the process. Both can fail independently: a job can run successfully but write stale data (if the upstream source is itself stale), and data can be fresh even if a job failed (if another path wrote it). You need both.

The critical design point for heartbeats is that you alert on the absence of a success signal, not on the presence of an error signal. A job that silently stops running never emits an error. If your alerting is "fire when the job logs an error," a job that simply ceases to execute will never trigger it. The correct instrument is a dead-man's switch: the job, upon successful completion, writes a heartbeat record (a timestamp, a row count, a status flag) to a monitoring table. A separate watchdog query runs every hour and checks: "Was there a successful heartbeat for job X in the last 25 hours?" If not, alert. The job's silence is the signal.

**Reconciliation checks** ask: do the counts and totals on both sides of an integration agree? This is the deepest and most powerful check, and also the most expensive to build and tune. The idea is simple. If your CRM says there are 4,302 active GEG participants, and your incentives platform says there are 4,287 participant records, that 15-record gap is either expected (because there's a known sync lag) or it is data drift — records that exist on one side but not the other due to a bug, a failed write, a race condition, or a partial sync. If payments issued in the incentives system don't sum to within a rounding tolerance of the payment records in your financial ledger, money is either doubled or missing.

Reconciliation checks are what catch corruption that freshness alerts and heartbeats miss entirely. A job can run successfully, on schedule, and still write wrong data. The sync job completed. The heartbeat fired. The data is fresh. But a mapping error in the transformation layer means that participant IDs are being assigned to the wrong incentive tiers. Only a reconciliation check that compares participant-tier assignments across both systems catches this. In a panel that includes minors with COPPA exposure, a misassignment of consent flags across systems is exactly the kind of silent corruption that becomes a legal problem months later.

### The unifying principle

All three instruments share a single logic: **alert on the absence of expected good, not only on the presence of error.** Error-only alerting leaves you blind to the entire class of failures where nothing explicitly goes wrong — the process just stops, or the data quietly diverges. Expected-good alerting inverts the assumption: "By now, something should have happened. Did it?"

This is not a new idea. It is the same logic behind a watchdog timer in embedded systems: if the processor doesn't kick the watchdog within N milliseconds, something is wrong and the system resets. You are building the same pattern, in SQL and cron jobs, for your glue stack.

### The time-to-detect problem

Rung 3 established that severity is sized by blast radius, impact, and trend. Rung 7 will show you that when you reconstruct a timeline, the time-to-detect gap almost always dominates — not because mitigation is fast, but because detection is slow. In a typical silent failure, the failure starts on day 1, a human notices on day 4, and by the time you've understood and mitigated it, you're on day 5. Four of those five days were the detection gap. If a freshness alert had fired in hour 27 of day 1, the total incident might be four hours.

The detection layer is therefore not a nice-to-have monitoring feature. It is the primary investment for reducing mean-time-to-detect (MTTD) in an integration estate where errors are rare but silent divergences are common.

---

## The workflow (copy this)

This is the process for instrumenting one integration end-to-end with all three detection layers.

**Step 1 — Map the integration's expected behavior.**
Write down, in plain English: What data should flow? How often? From where to where? What does "successful" look like? For a GEG participant sync: "Every night at 02:00, a sync job pulls active participant records from the CRM and upserts them into Supabase. A successful run touches N rows and completes within 30 minutes. Participant `updated_at` fields in Supabase should never be more than 26 hours old."

**Step 2 — Build the freshness alert.**
Write a query against the destination dataset: `SELECT MAX(updated_at) FROM participants`. Schedule this query to run every hour. If `MAX(updated_at) < NOW() - INTERVAL '26 hours'`, fire an alert to the on-call channel. Use `26 hours` rather than `24` to absorb minor schedule drift without producing noise.

**Step 3 — Build the heartbeat table and dead-man's switch.**
Add a `job_heartbeats` table (or equivalent) with columns: `job_name`, `ran_at`, `status`, `rows_affected`. At the end of your sync job, insert a row on success. Then write a watchdog query that runs hourly: `SELECT MAX(ran_at) FROM job_heartbeats WHERE job_name = 'crm_participant_sync' AND status = 'success'`. If the result is older than 25 hours, alert.

**Step 4 — Write the reconciliation check.**
Identify the count or total that must agree across both systems. For the participant sync: `SELECT COUNT(*) FROM crm_participants WHERE active = true` vs. `SELECT COUNT(*) FROM supabase_participants WHERE active = true`. Define an acceptable drift tolerance (often zero for identity records; perhaps 0.5% for near-real-time event streams where lag is expected). Schedule the check to run after each sync window closes. Alert if drift exceeds tolerance.

**Step 5 — Route alerts to the right humans.**
A freshness or heartbeat alert at 02:30 that goes to a shared inbox nobody reads at 02:30 is not detection — it is the illusion of detection. Route alerts to a channel with a named on-call owner. For an operations estate, this often means a dedicated Slack channel or an email alias monitored by whoever owns the vendor relationship. For PII-adjacent systems, the operations owner — the person who owns the data and the vendor account — should be in the alert path, not just the engineer who built the sync.

**Step 6 — Calibrate, don't maximize.**
Run your thresholds in "observe" mode for one full cycle before treating them as actionable. Count false positives. If the freshness alert fires every Tuesday because a vendor maintenance window delays the upstream update, adjust the Tuesday threshold or suppress it for the known window. The goal is a signal-to-noise ratio high enough that when the alert fires at 02:30, the on-call person acts immediately rather than assuming it's another false positive.

---

## Produce the artifact

Write a detection inventory for one integration in your stack (real or illustrative). It must contain:

1. **Freshness alert** — the query, the threshold, the cadence, and the alert destination.
2. **Heartbeat alert** — the heartbeat record format, the watchdog query, the threshold, and the alert destination.
3. **Reconciliation check** — the two counts or totals being compared, the tolerance, the schedule, and the alert destination.
4. **Calibration note** — one known source of false positives and how you'd handle it.

One paragraph per item. Name the humans (by role, not by person) who are in the alert path.

---

## Pitfalls

**Alerting only on errors.** If your monitoring dashboard is built entirely from error logs, you are blind to the failure class this lesson is about. Add expected-good checks as a parallel layer, not a replacement.

**Thresholds that are too tight.** A freshness alert set to 23 hours on a nightly job that sometimes runs at 23:45 will fire on normal nights. Noisy alerts train responders to ignore them. Every ignored alert is a detection gap waiting to happen.

**Thresholds that are too loose.** A freshness alert set to 72 hours on a nightly job means you find out on day 4. The threshold should be: expected cadence + reasonable jitter buffer + one cycle. For a nightly job, that's roughly 24 + 2 = 26 hours.

**Heartbeats that fire even on partial success.** If your sync job considers itself "successful" after processing 10 rows when it should process 4,000, the heartbeat fires and the dead-man's switch is satisfied — but 3,990 records are stale. Pair the heartbeat with a row-count assertion: heartbeat is only written if `rows_affected >= expected_minimum`.

**Reconciliation checks without a baseline.** If you've never measured the expected count difference between your CRM and your incentives platform, you don't know if a gap of 15 is normal or alarming. Before you set a tolerance, run the reconciliation check in observe mode for a few cycles and measure natural drift. Set your alert threshold above the observed normal range.

**Routing alerts to the wrong audience.** An alert that goes only to the engineer who built the sync is an alert that goes to nobody when that engineer is on vacation. Route to a role-based channel with a defined backup, and make sure the operations owner who manages the vendor relationship is in the path for PII-adjacent systems.

**Alert fatigue as a second-order silent failure.** If you build 40 freshness alerts and 20 of them fire regularly due to miscalibration, the team learns to dismiss the alert channel. This is a second-order silent failure: the detection system itself becomes unreliable. Fewer, well-calibrated alerts are worth more than comprehensive noisy coverage.

---

## Terms used

**Data-freshness alert** — An alert that fires when a dataset's most recent update timestamp is older than a defined threshold, indicating that expected upstream writes have stopped arriving.

**Dead-man's switch (heartbeat pattern)** — A monitoring pattern where a process is required to emit a success signal within a defined window; the absence of that signal triggers an alert. Named after the train safety device that requires an operator to actively hold a handle — releasing it stops the train.

**Heartbeat record** — A log entry written by a job upon successful completion, used by a watchdog check to confirm the job ran on schedule.

**Mean time to detect (MTTD)** — The average elapsed time between when a failure starts and when someone with the ability to act knows about it. The detection layer's primary purpose is to minimize this.

**Reconciliation check** — A query or automated comparison that verifies counts, totals, or key fields agree between two systems that are supposed to stay in sync.

**Signal-to-noise ratio (in alerting)** — The proportion of alerts that are actionable (signal) versus spurious (noise). Low signal-to-noise leads to alert fatigue, which degrades detection reliability.

**Tolerance (reconciliation)** — The acceptable difference between two sides of a reconciliation check before an alert fires. Often zero for identity records; may be a small percentage for high-volume event streams with acknowledged lag.

**Watchdog query** — A scheduled query that checks whether a heartbeat was written within the expected window and fires an alert if not.

---

## Going deeper

**Connect to Rung 3.** Severity sizing uses blast radius, impact, and trend. The detection layer is what gives you accurate trend information: you cannot know whether a failure is accelerating or stabilizing if you don't know when it started. A freshness alert that fires at hour 27 gives you a start bound for the timeline you'll reconstruct in Rung 7.

**Connect to Rung 7.** When you reconstruct the timeline of a past incident, the most common finding is that the detection gap was the largest single component. "The sync died at 02:14 Tuesday. The freshness alert would have fired at 04:00 Tuesday if it had existed. Instead, a coordinator noticed on Thursday afternoon." That 60-hour gap is what a detection investment eliminates. The lesson from Rung 7 feeds directly back into the design of your detection layer: the categories of failures you find in postmortems tell you which detection instruments to build next.

**The operations owner's view.** The non-technical operations leader who owns the vendor relationships and the PII estate does not need to understand SQL. She needs to know: "If the participant data stops updating, you will find out within two hours, and you will be in the loop before the research team is." That is the sentence this detection layer lets you say honestly. Detection is not a technical feature — it is an operational promise.

**False positives are a first-class concern.** The detection literature from SRE practice is clear: noisy alerts are nearly as bad as no alerts. PagerDuty's State of Digital Operations research consistently finds that alert fatigue is among the top causes of missed incidents. When you build freshness and reconciliation checks for a panel like GEG, the calibration work — observing natural variation, adjusting thresholds, suppressing known maintenance windows — is not optional polish. It is what makes the alert credible when it fires at 02:30 and needs someone to act immediately.

**Extending to webhooks.** Freshness alerts and heartbeats work naturally for batch sync jobs. For webhook-driven integrations (where the upstream system pushes events to your endpoint), the equivalent check is an event-rate alert: "This endpoint normally receives N events per hour. If it receives zero events for two consecutive hours during business hours, alert." The same logic — expected good, not just absence of error — applies.

**Tooling options.** The patterns here are tool-agnostic. The heartbeat table can be a Supabase table queried by a scheduled Edge Function, a row in a monitoring database queried by a cron job, or a record in a dedicated observability platform. The reconciliation check can be a dbt test, a Metabase alert, or a hand-written SQL file run by pgcron. What matters is the pattern, not the platform. Pick the simplest implementation your stack supports and instrument one integration end-to-end before reaching for a dedicated observability tool.
