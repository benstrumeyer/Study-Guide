# Lesson 6 — Rollback, Kill-Switches, and Abort Criteria

> **Design the undo first**: Amateurs react to incidents. Professionals pre-decide the abort criteria before they ever push the button.

**Tier:** Intermediate  ·  **Lesson handle:** A rollback plan for one risky change, containing explicit numeric abort criteria, the fastest undo path (kill-switch vs code rollback), and every effect the undo cannot reverse — with a mitigation for each.

---

## Intuition

Picture a launch director sitting at a console at a space agency. In front of her is a large red button labeled ABORT. Her hand is never on it during the countdown — but her eyes are, constantly, on a paper checklist spread across the console. That checklist does not say "stop if something looks bad." It says things like: "If chamber pressure drops below 94% at T-minus 10, call ABORT." Each threshold was debated, calculated, and signed off by a dozen engineers during a calm review the week before. Nobody is arguing about numbers at T-minus 4.

When the anomaly actually happens — and anomalies do happen — the launch director does not need courage. She needs only to read the number on the gauge and compare it to the number on the paper. The decision was already made by the team, in calm, using good data, without users screaming in a Slack channel. She presses the button in under two seconds. The rocket survives.

Your release is the rocket. Your production traffic, your users, and your revenue are the crew. The abort criteria are the checklist. The kill-switch flag is the red button. If you skip the checklist — if you say "we'll know a problem when we see it" — you have handed the abort decision to whoever happens to be awake at 3 AM, under maximum stress, with incomplete data. That person will hesitate. They will argue. They will wait for one more data point. The rocket will be damaged before anyone presses anything.

This lesson is about making the abort mechanical instead of heroic.

---

## What's Actually Happening

### The two phases of rollback thinking

Most teams treat rollback as something they do *after* an incident starts. The conversation goes: "This is bad. Should we roll back? How do we roll back? Can we roll back?" All three questions are being asked under fire, with partial information, by people who have been awake for six hours.

Mature teams split rollback thinking into two distinct phases:

- **Before the rollout** (calm, collaborative, thorough): decide the thresholds, identify the mechanisms, enumerate the irreversible effects, assign the authority.
- **During the incident** (mechanical, fast, authoritative): execute the already-made decision.

The before-phase should feel slightly boring. You are writing down things like "if our checkout error rate exceeds 2% over any 5-minute window during the first 2 hours of rollout, we abort." That sentence sounds obvious. But if you have not written it, the in-incident conversation will be: "Is 1.8% bad enough? What about 2.3%? Let me check what baseline was last Tuesday." Meanwhile the clock runs.

### Abort criteria: the numeric pre-commitment

Abort criteria are the specific, numeric, time-bounded thresholds that trigger an abort decision. They are written before the rollout begins. They are agreed to by the team. They are not negotiated during the incident.

Good abort criteria have four properties:

**1. Numeric.** Not "error rate spikes" but "error rate exceeds 1.5% sustained over 5 minutes." Not "latency looks high" but "p99 latency exceeds 800ms for 3 consecutive minutes." Qualitative criteria sound descriptive but are actually subjective — two engineers will read "spikes" differently while users are suffering.

**2. Time-bounded.** A single bad request proves nothing. A sustained pattern proves something is wrong. The window matters. A 1-minute window catches fast-burning problems but generates false positives from normal variance. A 30-minute window avoids false positives but lets a real problem run for 30 minutes. Pick the window based on your actual traffic variability during calm planning, not during an incident.

**3. Pre-agreed.** The team lead, the on-call engineer, and the person who owns the feature all looked at these numbers ahead of time. Disagreements were resolved then. In the incident, the conversation is "the dashboard shows 1.9%, the threshold is 1.5%, we abort" — not "what do you think?"

**4. Measurable from existing instrumentation.** A threshold you cannot read from your dashboards in under 30 seconds is not a real threshold. If your monitoring does not expose checkout error rate as a time-series, your abort criterion based on it is fantasy. Part of rollback planning is confirming that the metric actually exists, is being recorded, and is visible to the on-call person.

#### What metrics to threshold

You generally want at least two layers: a technical guardrail and a business guardrail.

**Technical guardrails** — error rate, p99 latency, server-side exception count, memory usage if your change is memory-intensive, queue depth if your change affects a consumer. These tell you the system is misbehaving.

**Business guardrails** — checkout completion rate, login success rate, whatever KPI your feature directly touches. These tell you that users are actually harmed, not just that one internal service is unhappy. A feature flag experiment that doubles internal RPC calls but doesn't affect user-facing metrics may not need an abort.

Pick the metrics that your feature change can plausibly affect. If you are releasing a new payment-flow page, error rate on that page and checkout funnel drop-off are obvious choices. If you are releasing a backend change to how addresses are geocoded, geocoding error rate and address-save failure rate are the ones that matter.

#### Thresholds should be relative to your baseline

"Error rate exceeds 1%" means nothing without context. If your baseline error rate is 0.8%, a 1% threshold is essentially no margin. If your baseline is 0.05%, a 1% threshold is a 20x degradation before you abort. Before writing abort criteria, look at your actual production metrics for the relevant endpoints over the last week. Understand the normal range and the normal variance. Then set your threshold at a level that is: bad enough to be confident something is wrong, but not so tight that normal variance triggers false aborts.

A useful framing: set the abort threshold at the level where you would want to abort even if it meant rolling back a feature you were proud of. Not "this would be embarrassing to roll back at." The question is "is this bad for users."

### Two undo speeds: kill-switch vs code rollback

When abort criteria are breached and you need to act, you have two primary mechanisms. They differ by speed, by what they can undo, and by what they require.

#### The kill-switch flag (seconds to take effect)

A kill-switch is a special kind of feature flag — specifically an ops flag — whose entire purpose is to gate all of the new behavior so it can be disabled instantly without a deploy. When the flag is off, the system behaves exactly as it did before the release. Users with the new behavior are immediately reverted. The flag evaluation propagates to all running instances within seconds, because a well-configured flag management service pushes updates to connected SDK clients via streaming rather than waiting for a polling cycle.

This is the fastest undo available. No build, no CI pipeline, no deploy timeout, no coordinating a rollout across 40 instances of your service. One person opens the flag dashboard, finds the flag, and flips it to off. If you have done your flag setup correctly, the new behavior stops within seconds across your entire fleet.

The kill-switch connects directly back to what you learned about ops flags in rung 2. The critical discipline is: **the risky behavior must actually be gated by the flag, all the way down**. If your flag controls which UI component renders but the backend always calls the new API endpoint regardless of the flag, flipping the flag to off only fixes half the problem.

Kill-switches are appropriate for most application-layer behavior changes: new UI flows, new business logic, new integrations with external services, new algorithms, new API responses. Anything where the "new thing" and the "old thing" are both valid states the running code can be in.

#### The code rollback / redeploy (minutes to take effect)

A code rollback means deploying a previous build of your application to production. In a modern CD pipeline, this usually means triggering a deploy of the last known-good image tag or commit SHA. Depending on your deployment system, this might take 3 minutes for a simple service or 15–20 minutes for a large service with connection draining, health checks, and careful rolling updates.

Code rollback is slower than a flag flip, but it is the only mechanism that actually removes code from the running system. If your new behavior is unconditional — not gated by any flag — a code rollback is the only way to undo it without writing new code.

Code rollback is also appropriate when the flag-flip rollback would be incomplete. For example: if your new code path writes to a cache in a format the old code cannot read, and the flag gates which code path runs, then flipping the flag prevents new writes but does not clean up existing poisoned cache entries. A code rollback stops new poisoning but also doesn't clean up existing entries — you still have to invalidate the cache separately.

#### The decision tree

Before rollout, answer two questions:

1. Is all of the risky new behavior gated behind a flag?
2. If the flag is flipped to off, does the system fully revert to prior behavior, including all side effects of the new code path?

If both answers are yes, your fast path is the kill-switch. Stage it, confirm it works, and document who can flip it.

If the answer to either question is no, identify which behavior is ungated and plan a code rollback as the actual undo path for that behavior. The flag can still limit blast radius during the rollout; it just is not sufficient as the complete undo.

```mermaid
flowchart TD
    A["Is all risky new<br/>behavior gated by a flag?"] -->|no| D["Fast path: code rollback<br/>(minutes, removes ungated code)"]
    A -->|yes| B["Does flipping the flag<br/>fully revert all side effects?"]
    B -->|no| D
    B -->|yes| C["Fast path: kill-switch flag<br/>(seconds, no deploy)"]
```

*Both questions must be "yes" before you can trust a flag flip as the complete undo.*

### When flag-flip rollback does not work

This is the point that trips up teams who have correctly understood flags but have not yet thought through the full execution path of their code.

Flipping a feature flag does not rewind the state of the world. It only controls which branch of code runs on the *next* request. Everything that already happened, happened.

**Unconditional code paths.** If a code change lives outside the flag — in initialization logic, in a background worker, in a migration that ran on deploy, in a module-level import side effect — the flag does nothing to that code. Suppose your new deploy runs a database migration that adds a column and backfills data. The migration ran the moment your deploy health-checked. Flipping the flag to off does not un-run the migration. The column is still there, the backfilled data is still there, old code reading a schema it doesn't expect will either ignore the new column (fine, if it's additive) or fail (not fine, if the old code has no tolerance for unknown fields).

**Changed defaults.** If your code changed a default value — say, a function that previously defaulted a timeout to 30 seconds now defaults to 10 seconds, and that default is applied at the call site unconditionally before a flag check — then flipping the flag off does not restore the old default for the code that already evaluated it.

**Poisoned cache writes.** Your new code path writes a cache entry in a new serialization format. The old code reads that cache key and cannot parse the new format, so it either crashes or falls through to a slow database call. Flipping the flag off stops new writes in the new format, but every cache entry written by the new code since deploy is still there, being served to old-code readers. You need explicit cache invalidation as part of your rollback runbook, not just a flag flip.

**Queue messages already consumed.** If your new code consumed messages off a queue and processed them in a way that cannot be reversed (deleted a record, sent a notification, deducted balance), those messages are gone. Flipping the flag off stops *future* processing under the new behavior, but the already-processed messages do not come back.

In each of these cases, the flag-flip rollback is incomplete. It reduces ongoing harm, but it does not fully restore prior state. Your rollback plan needs to account for this.

### Rollback safety and in-flight state

Even a correct flag-flip rollback has a window of hazard: the requests that were in flight when you flipped the flag.

A request that entered the new code path a fraction of a second before you flipped the flag will complete under the new code path. Depending on how long that code path takes and what state it writes, you may have a brief tail of new-behavior effects even after the flag is off. For most stateless request-response handlers this is negligible — a few hundred milliseconds. For long-running requests (a bulk export, a report generation, a payment that involves a webhook round-trip), the tail can be meaningful.

The more serious concern is when the new code path writes state that the old code cannot read. Consider: your new code writes an enriched user record to the database with a `preferences` JSON blob in a format the old code does not know how to deserialize. After you flip the flag, old code handling subsequent requests for those users reads the record it cannot parse. Depending on how you handle deserialization errors, you might see crashes, silent data corruption, or users being logged out.

This is the class of rollback problem called **old code reading new-shaped data**. It is subtle and dangerous because it does not manifest immediately after the flag flip — it manifests on the next request that reads a record written by the new code. If your new code ran for 20 minutes before abort and wrote records for 1,000 users, those 1,000 users are still affected after rollback until you clean up the records.

The mitigations:
- Design new data writes to be backward-compatible (additive fields only, old code ignores unknown fields).
- If that is not possible, use the expand/contract pattern (rung 7) to add the new schema support to old code before the feature goes live.
- As part of rollback runbook, identify which tables/keys/cache namespaces might hold new-shaped data and include a cleanup step.

### Irreversible actions: the hard limit of rollback

Some actions cannot be reversed by any mechanism — no flag flip, no redeploy, no database update. These are the actions that interact with the world outside your system.

**Emails and notifications.** If your new release triggered a welcome email, a payment receipt, a promotional offer, or a push notification, those messages reached inboxes and devices. You cannot un-ring that bell. Sending a correction email is sometimes appropriate; it is never free.

**Payments and financial transactions.** A captured payment, a refund issued, a ledger entry — these interact with financial systems that have their own state. Reversing them is possible in some cases (chargebacks, compensating transactions) but complex and not guaranteed.

**Webhooks fired.** Your system fired an outbound webhook to a partner's endpoint. They received it, processed it, and possibly triggered downstream effects in their own system. You cannot recall the webhook.

**Messages consumed from a queue.** Once your consumer has acknowledged a message off a queue, it is gone from the queue. You cannot put it back. If processing was incorrect, a compensating event is the only path forward.

**Third-party API calls.** You created a resource in an external system, deleted a record, sent an SMS. Those effects are live in the external system.

The common pattern here: any action that crosses a system boundary is effectively irreversible from your side. Your rollback plan should not pretend otherwise. Instead:

**Enumerate them.** Before rollout, list every external interaction your new code performs. "Sends a confirmation email after step 3. Fires a webhook to the fulfillment partner on order create. Writes a charge to the payment processor."

**Assess the risk.** How bad is it if that action fires incorrectly for users who shouldn't have triggered it? A duplicate welcome email is annoying. A double charge is a crisis.

**Design around the irreversibility.** The techniques here are idempotency, the outbox pattern, and deferral.

- **Idempotency** means the action can be triggered multiple times safely — the second trigger does nothing if the first already succeeded. Build idempotency into your external calls so that even if a rollback creates a retry scenario, you don't duplicate effects. In practice this is usually a header carrying a caller-generated key that the receiving system deduplicates on:

```
POST /v1/charges
Idempotency-Key: order_48213_capture

{"amount": 4200, "currency": "usd", "customer": "cus_9F2k"}
```

  A retried request with the same key returns the original result instead of charging twice — which is exactly what you need if a rollback races with an in-flight retry.
- **The outbox pattern** means instead of calling the external system directly, your code writes a record to an outbox table in the same database transaction as the triggering business event. A separate process reads the outbox and makes the external call. During rollout, you can control whether the outbox processor is running, giving you a way to hold the external calls until you are confident the release is good.
- **Deferral** means you delay the irreversible action by a short window (5 minutes, 30 minutes) specifically to allow for abort. "The email will not be sent until the release has baked for 30 minutes" is a legitimate design decision for high-stakes notifications.

### Forward fix vs rollback: the decision

Rollback is not always the right call. Sometimes rolling forward — deploying a fix — is the safer option. Understanding when to go forward instead of back is part of rollback competency.

Roll forward when:
- A schema migration has already run and is not reversible without data loss or manual work. Rolling back the application code while the schema is forward-migrated may leave old code unable to read the new schema.
- The bug is small and well-understood — a one-line fix is ready, can be tested in minutes, and carries less risk than reverting a large complex changeset.
- Rolling back would reintroduce a different known problem that was fixed in the current deploy.
- The state written by the new code is already in production at scale and cleaning it up as part of rollback would be risky.

Roll back when:
- The cause of the problem is not understood and the rollout is still early (low blast radius so far).
- The fast undo path is a flag flip — it's free and reversible, with no deploy risk.
- The fix is unknown or would take more time to build and test than users can wait.
- The change is purely application logic with no data-shape implications.

Neither direction is automatically right. The rollback plan should document which direction the team expects to take and why, including the trigger that would make them switch to the other.

### Pre-staging the kill-switch

One failure mode that makes kill-switches useless: the flag exists in your flag management service but the on-call engineer has never touched the dashboard, doesn't know which flag to find, and spends 8 minutes searching for it while the incident burns. The kill-switch has to be findable in under 30 seconds by someone who is not the feature's author.

Before rollout:
- Give the flag a clear, searchable name that includes the feature name and the word "killswitch" or "kill" (e.g., `checkout_v2_killswitch`).
- Bookmark the flag in your flag management dashboard and include the direct URL in the rollback runbook.
- Confirm that the on-call person has permissions to flip it. In some systems, flag modifications require a specific role that not all engineers have.
- Do a dry-run flip in staging or a pre-prod environment to confirm the flag actually does what you think it does. A kill-switch you have never tested is a kill-switch you do not know works.

### Assigning the abort owner

In an incident, authority ambiguity kills reaction time. "Should we roll back?" becomes a committee discussion if nobody has been pre-designated to make that call.

Before rollout, assign:
- **The abort owner**: the person authorized to decide "we abort now." This might be the feature engineer, the on-call lead, or an SRE. What matters is that everyone on the team knows who it is.
- **The executor**: the person who actually flips the switch or initiates the code rollback. Often the same as the abort owner, but if the abort owner is a product manager who doesn't have flag-dashboard access, you need to name an executor separately.
- **The backup**: who covers if the abort owner is unreachable at 3 AM.

This is not bureaucracy. It is the difference between "I'll rollback if you agree, what do you think?" and "Error rate is 2.1%, threshold is 1.5%, I'm aborting — flipping the flag now, notifying the team."

---

## The Workflow (copy this)

Use this workflow for any change you assess as risky — a new payment flow, a revised background job, a changed API contract, anything that could hurt users if it misbehaves.

**Step 1 — Characterize the change.**
Write one paragraph: what does the new code actually do differently? What user-facing behavior changes? What external systems does it touch? What state does it write that the old code would not have written?

**Step 2 — Identify the guardrail metrics.**
List the metrics that this specific change could plausibly worsen. Find them in your monitoring system. Confirm they exist, are being recorded, and are accessible on a dashboard. Write down their current baseline values (last 7-day average, p99 latency, normal error rate range).

**Step 3 — Write the abort criteria table.**
For each metric, write: "Abort if [metric] exceeds [threshold] for [duration]." Set thresholds above the baseline noise but below the level of user harm. Require at least two metrics — a technical one and a business one — to avoid aborting on a single irrelevant signal.

**Step 4 — Identify the fastest undo path.**
Ask: is all risky behavior gated by a flag? Test the flag in staging — flip it off, confirm behavior reverts. If yes, the fast path is the kill-switch. If no, identify which behavior is ungated and plan a code rollback for that behavior. Document the precise command or dashboard action needed for each path.

**Step 5 — Enumerate irreversible effects.**
List every action the new code takes that crosses a system boundary: emails, payments, webhooks, queue acknowledgments, third-party API calls. For each, write a mitigation (outbox, deferral, idempotency key) or an explicit acceptance ("this effect is acceptable to fire incorrectly at low volume and cannot be mitigated; compensate manually if it happens").

**Step 6 — Identify state rollback hazards.**
Does the new code write data in a shape old code cannot read? List the tables, cache namespaces, or queue messages that might need cleanup after rollback. Write the cleanup steps as part of the runbook.

**Step 7 — Pre-stage and validate the kill-switch.**
Bookmark the flag URL. Confirm the flag name is findable. Do a dry-run flip in a non-production environment. Confirm the on-call person has permission to flip it.

**Step 8 — Assign the abort owner and backup.**
Name the abort owner, the executor, and the 3 AM backup. Put their names in the rollback plan document.

**Step 9 — Share the plan before rollout.**
The rollback plan is not a private document. Share it in the team channel before the deploy starts. The abort decision cannot be made mechanically if only one person has seen the abort criteria.

**Step 10 — Monitor against the abort criteria during rollout.**
Keep the dashboard open. Watch the metrics against the thresholds. If any threshold is breached and sustained, execute the abort — no debate, just the pre-agreed decision.

---

## Produce the Artifact

Copy this template and fill it in for your next risky change.

```markdown
# Rollback Plan — [Feature / Change Name]

**Author:** [Name]
**Planned rollout date:** [Date]
**Abort owner:** [Name]
**Executor (if different):** [Name]
**3 AM backup:** [Name]

---

## 1. Change Summary

[One paragraph: what does the new code do differently? What user-facing behavior changes?
What external systems does it touch? What state does it write that old code would not?]

---

## 2. Abort Criteria

Thresholds were set against baseline on [date]. Baselines observed:

| Metric                        | Baseline (7-day avg) | Abort threshold          | Window   |
|-------------------------------|----------------------|--------------------------|----------|
| [e.g. checkout error rate]    | [e.g. 0.3%]          | [e.g. > 1.5%]            | [5 min]  |
| [e.g. checkout p99 latency]   | [e.g. 310ms]         | [e.g. > 700ms sustained] | [3 min]  |
| [e.g. checkout completion %]  | [e.g. 81%]           | [e.g. < 75%]             | [10 min] |

**Dashboard link:** [URL to the monitoring view showing these metrics]

---

## 3. Fastest Undo Path

**Is all risky behavior gated by a flag?** [Yes / No — explain if No]

### Fast path: Kill-switch flag
- **Flag name:** [e.g. `checkout_v2_killswitch`]
- **Flag dashboard URL:** [Direct link to this flag]
- **Expected behavior when flipped OFF:** [Describe exactly — "users see old checkout flow, new API endpoint is not called"]
- **Dry-run test confirmed?** [Yes/No, environment used]

### Fallback path: Code rollback
- **Last known-good build / image tag / commit SHA:** [Fill in before deploy starts]
- **Rollback command or CI trigger:** [e.g. "Re-run deploy job with IMAGE_TAG=<sha>"]
- **Estimated time to full rollback:** [e.g. 8 minutes for rolling redeploy of 12 instances]
- **Required for:** [List which behaviors the flag-flip does NOT cover, if any]

---

## 4. Irreversible Effects

| Effect                                 | Risk if fires incorrectly  | Mitigation                              |
|----------------------------------------|----------------------------|-----------------------------------------|
| [e.g. Sends order confirmation email]  | [Duplicate email to user]  | [Outbox: held 30 min before dispatch]   |
| [e.g. Fires webhook to partner API]    | [Partner processes duplicate] | [Idempotency key = order_id + event_type] |
| [e.g. Charges payment method]          | [Double charge]            | [Idempotency key on payment processor call] |
| [None identified]                      | —                          | —                                       |

---

## 5. State Rollback Hazards

| Data written by new code               | Old-code compatibility     | Cleanup step on rollback                |
|----------------------------------------|----------------------------|-----------------------------------------|
| [e.g. users.preferences JSON blob]     | [Old code ignores field — safe] | [None needed]                      |
| [e.g. cache key format changed]        | [Old code fails to parse]  | [Flush cache namespace X on rollback]   |
| [e.g. DB migration adds column]        | [Old code ignores column]  | [Do not reverse migration; roll forward if needed] |
| [None identified]                      | —                          | —                                       |

---

## 6. Forward-Fix Decision

**Default plan:** Roll back (kill-switch fast path)

**Switch to forward-fix if:**
[e.g. "Migration has run and rolling back application code would break reads on the new schema.
In that case, deploy hotfix forward rather than reverting."]

---

## Notes / Open Questions

[Anything the team should know before rollout that didn't fit the above.]
```

---

## Pitfalls

**Pitfall 1: "We'll know it when we see it" — no numeric criteria**

The tell: the rollback plan says "monitor for errors" or "watch the dashboards for anything unusual." Nobody has written down a number.

Fix: Before rollout, sit down with your monitoring system and your baseline metrics. Write the actual number. "If checkout error rate exceeds 1.5% for 5 consecutive minutes, we abort." It takes 10 minutes and it is the most valuable 10 minutes of the entire release process. If you cannot agree on the number during calm planning, that disagreement needs to surface and resolve now, not mid-incident.

---

**Pitfall 2: Kill-switch that doesn't actually gate the bad code**

The tell: the flag exists and you're confident it's a kill-switch, but you've never traced the execution path to confirm the risky behavior actually checks the flag before executing. Or the flag gates the UI but the backend logic runs unconditionally.

Fix: Before rollout, trace the code path end-to-end. Find every place the new behavior executes and confirm a flag check appears before it. In staging, flip the flag to off and test that the behavior is fully absent — not just the UI, but any observable side effects. If you find any uncovered branches, either gate them or move them to the code-rollback plan.

---

**Pitfall 3: Rolling back application code while a migration already changed the schema**

The tell: the deploy included a migration that ran automatically on startup. The team decides to roll back the application, but nobody checks whether the old application code can work with the migrated schema. Users start seeing crashes or corrupt data after rollback.

Fix: Always check whether the deploy included a schema migration. If it did, the migration is almost certainly a one-way door at the time of the rollback. The rollback plan should document this and note that a forward-fix may be necessary. Design your migrations using expand/contract (covered in rung 7) so that the old application code can tolerate the new schema, which makes the rollback safe even if the migration has run.

---

**Pitfall 4: Unsendable side effects fire before the abort**

The tell: the new code sends emails, fires webhooks, or charges payment methods, and these happen early in the code path — before the guardrail metrics have time to breach and trigger an abort. By the time the team decides to roll back, hundreds of incorrect external actions have already fired.

Fix: Identify irreversible effects during rollback planning and apply deferral or the outbox pattern so external calls do not fire immediately. Alternatively, start rollouts with a very small ring (1% or less) and a mandatory bake window before expanding, so the blast radius is small if a problem surfaces. Treat a high-risk side effect as a reason to slow the rollout, not just a note in the plan.

---

**Pitfall 5: Nobody authorized to pull the switch at 3 AM**

The tell: an incident happens outside business hours. The engineer on call knows the abort criteria are breached. They go to flip the kill-switch and discover they don't have permission on the flag management dashboard. Or they page the abort owner who is unavailable. Or they're unsure if they're authorized to make the call without approval. The incident runs for 45 extra minutes.

Fix: Before rollout, explicitly confirm that the on-call engineer (whoever that may be) has the dashboard permissions to flip the kill-switch. Name the abort owner and a backup who will be reachable. Document in the rollback plan that the on-call engineer is authorized to abort unilaterally if criteria are breached, without waiting for approval. Permission given in advance, in calm, is the only kind that arrives in time.

---

**Pitfall 6: Cache not invalidated on rollback, so users still see bad data**

The tell: the team executes a clean code rollback or flag-flip rollback. Error rates come down. But a significant percentage of users continue to see bad behavior — stale incorrect data, wrong prices, corrupted state. Investigation reveals that the new code had written bad values to the cache, and old code is now serving those cached values.

Fix: During rollback planning, identify every cache key or namespace that the new code writes to. Note whether the new code uses a different format or value shape than the old code expects. Add a cache flush or key invalidation step to the rollback runbook — explicitly, not as an afterthought. If the cache covers millions of keys, consider whether you can scope the invalidation to a pattern (a cache prefix specific to the new feature) rather than a full flush.

---

## Terms Used

- **Abort criteria** — Specific, numeric, time-bounded thresholds that, when breached and sustained during a rollout, trigger an abort decision. Decided before the rollout begins, not during the incident.

- **Kill-switch** — An ops-type feature flag whose sole purpose is to gate all new behavior so it can be disabled in seconds without a deploy. The fastest rollback mechanism available when the flag covers all risky behavior.

- **Flag-flip rollback** — Aborting a release by turning a feature flag off, causing all flag-gated new behavior to revert to old behavior immediately without a deploy or redeploy.

- **Code rollback (redeploy old build)** — Aborting a release by deploying a previous known-good build of the application. Takes minutes instead of seconds but is necessary when behavior is not fully gated by a flag or when new code has made unconditional changes.

- **Forward fix (roll forward)** — Aborting an incorrect release by deploying a new version with a targeted fix, rather than reverting to the old version. Preferred when schema changes make reverting the application code unsafe.

- **Irreversible action / side effect** — An action that crosses a system boundary and cannot be undone by the originating system: emails sent, payments captured, webhooks fired, queue messages consumed. Rollback does not undo these.

- **Idempotency** — The property of an operation that can be applied multiple times without changing the result beyond the first application. An idempotent payment call with the same idempotency key charges the user once regardless of how many times the call is made.

- **Outbox pattern** — A design pattern where business logic writes outbound actions (emails, webhooks, API calls) to an outbox table in the same database transaction, then a separate process delivers them asynchronously. Allows deferred external calls and gives a window to abort before irreversible effects fire.

- **In-flight requests** — Requests that entered the new code path before a flag flip or rollback took effect and are still executing. They may complete with new-behavior effects even after rollback is initiated.

- **Cache invalidation on rollback** — The explicit step of flushing or expiring cache entries written by new code, so that old code after rollback does not read and misinterpret new-format cached data.

- **Guardrail metric** — A pre-agreed metric monitored during a rollout to detect harm. Technical guardrails (error rate, latency) detect system misbehavior. Business guardrails (conversion rate, checkout completion) detect user-facing harm.

- **Error rate** — The fraction of requests that return an error response or throw an uncaught exception, expressed as a percentage of total requests over a time window.

- **Latency percentile (p99)** — The response time below which 99% of requests fall in a given window. A useful guardrail because it captures tail behavior that averages obscure.

- **Bake time** — A deliberate waiting period after a ring expansion before expanding further, allowing guardrail metrics to stabilize and surface any latent problems.

- **Rollback** — The act of reverting a release or deploy to a prior known-good state, via flag flip, code redeploy, or some combination.

- **Blast radius** — The scope of users or systems affected by a problem if it occurs. Smaller blast radius (small ring, low percentage) means fewer users harmed before an abort.

- **Ops flag / kill-switch flag** — A feature flag type specifically for operational control — gating risky behavior, enabling circuit-breaker-style disable without a deploy. Distinguished from release toggles (graduated rollout) and experiment flags (A/B tests).

- **Progressive delivery** — A release approach that fuses deployment with staged feature exposure: deploy the code to all servers but release the behavior incrementally via flags and rings, watching metrics at each stage.

---

## Going Deeper

**Read:**
- The rollback techniques in this lesson apply cleanly to application-layer behavior, but they hit a wall at the database layer. Schema migrations run unconditionally on deploy and are difficult or impossible to reverse once data has been written against the new schema. Rung 7 picks up exactly here: *Database Migrations Under Continuous Deployment* teaches the expand/contract pattern, the discipline of writing migrations in multiple separate deploys so that old and new application code can coexist safely at every stage. The kill-switch is fast. The schema is slow. That asymmetry is the bridge.

**Practice:**
- Take a recent deploy at your company — something that felt risky. Reconstruct the rollback plan it should have had: identify the guardrail metrics, set numeric thresholds against the actual baseline, decide whether a flag-flip or code rollback would have been the fast path, and enumerate any irreversible effects the deploy carried. Compare what you write to what was actually in place. The gap is your team's rollback debt.

- Review the last two production incidents at your company. For each: was there a numeric abort threshold? How long did the team debate before deciding to roll back? What slowed the decision down? What would a pre-agreed abort criterion have changed about the timeline?

**Bridge to Rung 7:**
The one class of side effect that a kill-switch cannot undo — and that code rollback handles badly — is the schema migration: the DDL statement that adds, renames, drops, or reshapes a column. Once your application has written data into a new schema, rolling back the application binary but leaving the schema forward means old code is reading data shaped for new code. Rung 7 solves this with expand/contract: a multi-deploy protocol that keeps old and new application code both valid at every stage of a schema change. After this lesson you understand *why* that discipline exists; rung 7 teaches you *how* to execute it.
