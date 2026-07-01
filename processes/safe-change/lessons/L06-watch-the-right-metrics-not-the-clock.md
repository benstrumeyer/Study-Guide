# Watch the Right Metrics, Not the Clock

> A rollout is only as safe as the signal you watch — detecting the silent failure before it becomes a silent outage.

**Tier:** Intermediate · **Lesson handle:** A health-signals list for one integration — the 3–5 signals that prove it works and where each is observed

---

## Intuition

Picture a panel operations sync job that runs every hour. It pulls participant records from the CRM, pushes updates to the incentives platform, and writes a log line that says `sync completed: 200 OK`. At 2 AM the OAuth token quietly loses its write scope — a vendor silently downgraded permissions when you rotated credentials. The sync still runs. It still returns 200. It still writes that log line. But for the next six days, zero records move. The incentives queue drains to nothing. Research teams start seeing stale enrollment data. Participants stop getting paid on time. By the time someone connects the dots, the blast radius is a week wide and the fix requires a manual reconciliation across three systems.

That is the silent failure. It does not throw errors. It does not page anyone. It simply stops doing the thing it was supposed to do, and no one notices until the damage is done.

The clock is not a health signal. "The deploy finished" is not a health signal. "No errors in the log" is not a health signal. These are vanity signals — they tell you the machinery is running, not that the machinery is doing useful work. The only signals that matter are the ones that prove data is flowing, correct, acknowledged, and moving in the right direction. When you wire a rollout to the clock ("wait 30 minutes, then proceed") you are betting that 30 minutes of silence means success. It does not. It might just mean the failure is quiet.

---

## What's actually happening

### Vanity signals vs. true health signals

A vanity signal is one that a broken system can still emit. HTTP 200 is a vanity signal — any endpoint can return 200 while writing nothing. "Deploy succeeded" is a vanity signal — the container started, but it might be processing zero records. "No errors in the last hour" is a vanity signal in a world where the failure mode is silent omission rather than noisy exception.

A true health signal is one a broken system cannot fake without also being fixed. For a participant sync, that looks like:

- **Record count delta** — did the expected number of participants actually move across systems?
- **Webhook ACK rate** — are the receiving endpoints confirming receipt, not just receiving?
- **Queue depth** — is the incentives queue actually draining, not just accepting messages?
- **Consent field integrity** — does a sample of pushed records have the consent flags they should?
- **Downstream data freshness** — is the behavior/profile system seeing updated timestamps?

These signals require instrumentation. You cannot watch them by refreshing the deploy dashboard. You have to build the observation layer, or the silent failure wins.

### The baseline problem

You cannot detect abnormal if you do not know normal. If the sync typically moves 400 participant records per run and today it moved 12, that is a signal — but only if you know 400 is the baseline. Without a baseline, 12 looks like a slow day. With a baseline, 12 is a four-alarm fire.

This is why baselines are not optional. They are the zero-line on the chart that makes every other reading meaningful. For a glue-stack integration, baselines are usually simple counts and rates: records per run, webhook ACKs per hour, queue depth at drain time, p95 latency for a key API call. You do not need a sophisticated monitoring platform to track these. A timestamped log entry with a record count is a baseline. A Slack bot that posts queue depth every morning is a baseline. The measurement is not the point; the comparison is.

### Detection time IS blast radius

This is the reframe that changes how you think about monitoring. The width of a bug's damage is not determined solely by which systems it touches — it is also a function of how long it goes undetected. A bug that corrupts consent flags in one system but is caught in 5 minutes touches dozens of records. The same bug, undetected for a week, touches every record that moved in that week and every downstream decision those records fed.

Detection time is a multiplier on blast radius. Halving your time-to-detect roughly halves your recovery cost. This means investing in fast detection is not a nice-to-have — it is the most direct lever you have on the size of any given outage. Every hour your monitoring can shave off the detection window is an hour less of corrupted or missing data to reconcile.

For a PII-holding research panel like GEG, this calculus is especially sharp. A week of un-detected broken consent syncs is not just an operational problem — it is a potential COPPA exposure. The blast radius is not measured in records; it is measured in regulatory risk.

### Synthetic checks: the canary participant

The most reliable way to catch a silent failure is to inject a known signal and verify it comes out the other side. A canary participant is a synthetic record — a fake participant with a known identity, known attributes, and a known consent state — that flows through your entire integration estate every N minutes. Every system in the chain is instrumented to expect this record, update it in a predictable way, and confirm the update downstream.

When the canary stalls — it does not arrive in the incentives platform on schedule, or it arrives but with the wrong attributes — your monitoring fires immediately. No real participant data is at risk. No research team has to notice something feels off. The synthetic signal caught the failure before it touched anything real.

The canary pattern is especially powerful for OAuth scope regressions, which are among the quietest failures in a SaaS integration estate. The sync still authenticates. The token is still valid. But a scope was removed, so writes silently fail. The canary does not care about the authentication ceremony — it only cares whether the record appeared downstream. If the scope dropped, the canary stalls, and the alert fires within minutes of the next scheduled run.

Think of the canary as a smoke detector for your integration stack. You test a smoke detector by pushing the button — you do not wait until there is a fire to find out whether it works. The canary is the button you push continuously, every few minutes, to prove the stack is alive and honest.

### What to watch and where

For any integration in a glue-stack, the health-signals list has a specific shape. For each signal you track:

1. **What it measures** — a concrete, countable or rate-able thing, not a vibe
2. **Where it is observed** — the specific log, dashboard, table, or alert that surfaces it
3. **What normal looks like** — the baseline: a range, a threshold, or a comparison to yesterday
4. **What broken looks like** — the specific value or pattern that triggers investigation

This structure forces precision. "Check that the sync is working" is not a signal. "Verify that `participant_sync_log.records_written` matches `participant_sync_log.records_attempted` within 5% for each run" is a signal. The first is a hope. The second is a check.

---

## The workflow (copy this)

Use this when you are deploying a change to any integration and need to define what you will watch during the rollout window.

**Step 1 — Name the integration and its purpose in one sentence.**
What does it move, from where to where, and why does it matter? Example: "The CRM-to-incentives sync pushes eligibility and payout status for GEG participants so they are compensated correctly after completing research tasks."

**Step 2 — List every downstream effect the integration causes.**
Not what it does internally — what changes in the world as a result. Records updated, emails triggered, queue messages enqueued, consent flags set. This is the blast surface.

**Step 3 — For each downstream effect, identify the observable signal that confirms it happened.**
If the effect is "participant payout status is updated," the signal is "payout platform shows updated status for participants processed in this run." Pair each effect with a specific place you can look.

**Step 4 — Establish baselines before the change goes in.**
Run the integration in its current state at least once, record the key metrics (record counts, ACK rates, latencies, queue depths). These numbers are your before-state. Do not skip this even if you think you know the normal range.

**Step 5 — Define your rollout watch window and the signals you will check at each interval.**
Example: T+5 minutes: canary record in incentives platform? T+15 minutes: record count within 10% of baseline? T+60 minutes: queue depth returned to zero?

**Step 6 — Define what "not good enough" looks like and what action it triggers.**
Not "I'll look at it if something seems wrong" — specific thresholds. If record count is below 80% of baseline at T+15, rollback is initiated. If canary stalls for 2 consecutive runs, page on-call.

**Step 7 — Write the health-signals list as a document, not a mental checklist.**
This is the artifact. It lives alongside the change ticket. The next person deploying to this integration picks it up and knows exactly what to watch.

---

## Produce the artifact

Pick one integration from the glue stack you know best — or use the CRM-to-incentives sync as a stand-in. Produce a health-signals list in this format:

**Integration:** [Name and one-sentence purpose]

**Baseline (observed before change):**
- [Metric]: [Value/range]
- [Metric]: [Value/range]

**Signal 1 — [Name]**
- What it measures: [concrete description]
- Where observed: [specific log, table, dashboard, or alert]
- Normal: [baseline value or range]
- Broken looks like: [specific threshold or pattern]
- Action if broken: [rollback / investigate / escalate]

Repeat for 3–5 signals. At least one must be a synthetic/canary check. At least one must be a downstream data-integrity check (not just an HTTP status). At least one must be observable without logging into the sending system.

---

## Pitfalls

**Watching the sender, not the receiver.** The sending system's logs will tell you the message was dispatched. They will not tell you the receiving system accepted and processed it. Always have at least one signal anchored in the destination.

**Setting alerts with no baseline.** An alert that fires when record count drops below 100 is useless if normal is 50. Calibrate thresholds against observed behavior, not intuition. The first time you deploy to a new integration, your only job in the watch window is to establish the baseline — you cannot write useful alerts until you know normal.

**Trusting the aggregate.** Average record count per day can hide a run that moved zero records if other runs compensated. Watch per-run metrics, not daily totals. The silent failure often lives inside a single run.

**Conflating latency with failure.** A webhook that ACKs in 30 seconds instead of the usual 3 is a signal worth investigating, not dismissing. Early signs of degradation look like latency before they look like errors. Build latency into your baselines.

**Letting the watch window expire by the clock.** "We watched it for 30 minutes and it looked fine" is not a conclusion — it is a starting point. If your rollout window closes before the next full integration cycle runs, you have not actually tested the change under real load. Time the window to the integration's natural cadence, not your meeting schedule.

**No synthetic check for OAuth scope.** Token rotation is one of the most common causes of silent failure in a SaaS estate. After any credential rotation, the canary is not optional — it is the only reliable way to confirm scopes survived the rotation intact.

---

## Terms used

**Vanity signal** — A metric a broken system can still emit; confirms the machinery is running but not that it is doing useful work. HTTP 200, "deploy succeeded," and "no errors" are classic examples.

**True health signal** — A metric that a broken system cannot fake without being fixed. Record counts, webhook ACK rates, and downstream data freshness are examples.

**Baseline** — The observed normal value or range for a metric before any change. Meaningful anomaly detection requires a baseline to compare against.

**Silent failure** — A failure mode in which a system continues to operate and emit success signals while doing no useful work or writing corrupt data. The canonical glue-stack silent failure: a sync that returns 200 but writes nothing.

**Canary participant** — A synthetic record injected into an integration on a regular schedule to verify end-to-end data flow without involving real participant PII.

**Detection time** — The elapsed time between when a failure begins and when it is confirmed and understood. Detection time is a multiplier on blast radius.

**Webhook ACK** — An HTTP acknowledgment from the receiving endpoint confirming it received and accepted a webhook payload. An ACK is a stronger signal than a successful send.

**Queue depth** — The number of messages waiting to be processed in an async queue. A queue that is not draining is a signal that the consumer is broken, even if the producer is running fine.

**OAuth scope regression** — A failure mode in which a valid OAuth token loses one or more permissions (typically after rotation or vendor-side change), causing write or read operations to silently fail while authentication still succeeds.

---

## Going deeper

The canonical framing for distinguishing vanity from real health metrics comes from SRE practice, specifically the concept of Service Level Indicators (SLIs). An SLI is a carefully chosen metric that reflects whether the service is doing its job for its users — not whether the service is running. For an integration that moves participant data, the user's job-to-be-done is "correct data arrives in the right place on time." Every SLI should trace back to that sentence. If a metric doesn't answer "is correct data arriving in the right place on time," it is a candidate vanity signal.

The synthetic monitoring pattern — canaries, synthetic transactions, end-to-end probes — is standard practice in large-scale web systems but underused in glue-stack integrations precisely because glue stacks often lack a dedicated ops culture. The integration was built quickly, often by an AI coding assistant, and the monitoring was never added. The lesson from those systems: the absence of alarms is not proof of health; it is proof that no one is looking.

Detection time as a blast-radius multiplier is a concept borrowed from incident response, where mean time to detect (MTTD) is tracked alongside mean time to recover (MTTR). Reducing MTTD is usually a higher-leverage investment than reducing MTTR, because a faster detection catches failures before they compound. For a PII-holding panel, compounding is especially costly: a broken consent sync does not just affect the records it processes today — it affects every downstream decision (eligibility, communication, payment) made on the basis of those records until the error is corrected.

Finally: the health-signals list you produce in this lesson is not a one-time artifact. It should live with the integration and be updated every time the integration changes. The signal that proves the incentives webhook is healthy today may not be the right signal after a vendor API version upgrade. Treat the health-signals list as a living document, revisited with every change, not a checkbox that gets ticked once at deployment.
