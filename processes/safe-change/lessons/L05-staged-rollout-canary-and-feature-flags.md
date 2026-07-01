# Staged Rollout: Canary, Percentages, and Feature Flags

> Shrink blast radius in time and population — expose a change to 1% first, watch the numbers, then advance to 10/50/100 only when the metrics say go, with a feature flag as the instant kill-switch decoupled from any redeploy.

**Tier:** Intermediate · **Lesson handle:** A staged-rollout plan with named stages and the specific metric + threshold that halts each gate.

---

## Intuition

Picture a new drug going through clinical trials. Researchers do not give it to every patient on day one. They start with a handful of volunteers, watch for adverse effects, look at the numbers, and only expand the cohort when the data — not the schedule, not the funding pressure, not the fact that the trial is running long — says it is safe to do so. A staged rollout is the same idea applied to software changes. You are not being timid. You are being a scientist.

Now bring that into Interpret's GEG world. Suppose the team has wired a new incentive-payment webhook to the survey-completion event. When a verified panel participant finishes a screener, the webhook fires, the payments platform processes a payout, and the participant's profile gets a status flag updated. That is three systems touched, real money moved, and PII written. If the mapping is wrong — say the webhook payload sends the wrong participant ID — you could pay the wrong person, corrupt profile data for someone else, and leave the correct participant unflagged and uncompensated. Every one of those outcomes is worse if you rolled out to all 50,000 active participants at once versus rolling out to one internal test account, then 1%, then watching. The canary catches the bad mapping on a population of one or a handful. The blast radius stays small. The rollback is trivial. The audit log has two entries, not fifty thousand.

Staged rollout is not a hedge against your own competence. It is a structural acknowledgment that integration glue — the REST calls, the webhook dispatchers, the ETL jobs that sync behavioral data between tools — behaves differently in production than it did in staging. Real payloads have edge cases that synthetic test data never produces. The canary is how you find them before they find everyone.

---

## What's actually happening

**The canary stage.** In coal mining, a canary in a cage was taken underground before the miners. If the canary died, the air was bad. In software, the "canary" is the first recipient of a new code path — usually an internal account, a test participant identity you control, or a named beta group. The canary sees the new behavior. You watch. If the canary's metrics are clean, the air is breathable.

After the canary, the rollout moves through percentage gates: 1%, 10%, 50%, 100%. Each percentage refers to the fraction of the target population that receives the new behavior. In the GEG context, "population" might be active panel participants, or survey-completion events, or webhook-eligible accounts — whatever the change touches. The key insight is that blast radius scales with the percentage: at 1% you have exposed perhaps 500 participants out of 50,000. At 10%, 5,000. At 100%, everyone. The damage from a latent bug scales with those same numbers.

**Feature flags.** A feature flag is a runtime switch — a value stored in a config table, an environment variable, a dedicated flag-management service — that the running code checks before executing the new path. `if flags.is_enabled("new-payment-webhook", participant_id)` takes the new path; otherwise the old path runs. The critical property is that flipping the flag requires no redeploy, no Lovable rebuild, no Cursor session, no waiting for a CI pipeline. You change a value in a database row or a dashboard toggle, and within seconds — or whatever the flag-cache TTL is — the population seeing the new behavior collapses back to zero. This decoupling from deploy is the whole point. Without a feature flag, "rolling back" means reverting code, pushing, waiting for a build, waiting for a deploy. With a flag, rollback is a click.

**Halt-gates.** Each stage transition is gated, not timed. "Wait 24 hours, then advance" is not a gate — it is a prayer. A real gate looks like: "Webhook error rate in the canary population must stay below 0.5% for 30 minutes before we advance to 1%." Or: "Participant status-flag mismatch count must be zero." Or: "P95 latency on the payment-platform API call must stay under 800ms." You define these thresholds before you start. You instrument for them before you flip the flag. If the numbers move wrong at any stage, the rule is simple: flip the flag off, roll back, and investigate. You do not push to the next stage to finish before the end of the day.

**The flag is the exit at every stage.** One of the quieter benefits of a feature flag is that you always have the same rollback mechanism, regardless of how far into the rollout you are. At 1%, flip the flag. At 50%, flip the flag. At 100%, flip the flag. The mechanism does not change. This is important under stress: when something is breaking and people are anxious, the last thing you want is a novel procedure. The flag is always the same lever.

---

## The workflow (copy this)

```
staged-rollout-plan/
  change:        "New incentive-payment webhook on survey-completion"
  target-pop:    Active GEG participants with payment-eligible status (~50,000)
  flag-key:      "payment-webhook-v2"
  flag-owner:    [your name]
  rollback-SLA:  Flag flip within 2 minutes of halt-gate breach

  stages:
    0-canary:
      population:  1 internal test account (ID: test-participant-001)
      duration:    30 minutes of observed activity
      halt-gate:   Any webhook error OR status-flag mismatch → halt
      advance-on:  Zero errors, status flag correct in Supabase

    1-one-pct:
      population:  1% of payment-eligible participants (~500)
      duration:    Minimum 1 hour after first webhook fires
      halt-gate:   Webhook error rate > 0.5% OR payment-amount mismatch > 0
      advance-on:  Error rate < 0.5%, zero payment mismatches, P95 latency < 800ms

    2-ten-pct:
      population:  10% (~5,000)
      duration:    Minimum 4 hours
      halt-gate:   Same as 1%, plus participant complaint volume > baseline+2σ
      advance-on:  All 1% gates green, complaint volume within baseline

    3-fifty-pct:
      population:  50% (~25,000)
      duration:    Minimum 24 hours
      halt-gate:   Same as 10%, plus CRM support-ticket volume > baseline+2σ
      advance-on:  All prior gates green, no anomalies in payments-platform dashboard

    4-full:
      population:  100%
      flag-action: Flag remains on; schedule removal from codebase in next sprint
```

```mermaid
flowchart TD
    A["Canary\n(1 internal test account)"] --> G1{"metrics within\nthreshold?"}
    G1 -- "yes" --> B["1%\n(~500 participants)"]
    G1 -- "no" --> Z["flip flag OFF\nroll back + investigate"]
    B --> G2{"metrics within\nthreshold?"}
    G2 -- "yes" --> C["10%\n(~5,000 participants)"]
    G2 -- "no" --> Z
    C --> G3{"metrics within\nthreshold?"}
    G3 -- "yes" --> D["50%\n(~25,000 participants)"]
    G3 -- "no" --> Z
    D --> G4{"metrics within\nthreshold?"}
    G4 -- "yes" --> E["100%\n(full rollout)"]
    G4 -- "no" --> Z
    Z --> F["audit log entry\npost-mortem scheduled"]
```

*Each forward arrow is gated on metrics, not a timer or a meeting deadline. The flag is the same exit at every stage.*

---

## Produce the artifact

Write a staged-rollout plan for one real (or realistic) change in the Interpret/GEG integration stack. The plan must include:

1. **Change description** — one sentence, naming the systems touched and the data at risk.
2. **Target population** — who or what the change affects, and the approximate total count.
3. **Flag key and owner** — what the flag is called, who owns it.
4. **Rollback SLA** — how quickly the flag will be flipped if a gate breaches.
5. **Four or five named stages** — Canary, 1%, 10%, 50%, 100% (or a subset appropriate to the change).
6. **For each stage:** population definition, minimum observation window, specific halt-gate metric with threshold, and the advance-on condition.

The halt-gates must be concrete numbers or formulas ("error rate > 0.5%", "mismatch count > 0", "P95 latency > 800ms"), not vague language ("if things look wrong").

---

## Pitfalls

**Advancing on a timer, not a signal.** "It's been an hour, let's push to 10%" is the single most common failure mode. An hour is long enough to observe a low-traffic edge case exactly zero times. Define the halt-gate in terms of observed events — a minimum number of webhook fires, a minimum number of completed surveys, whatever makes the sample meaningful — not elapsed time alone.

**Never pushing to the next stage to end a meeting.** This deserves its own line because it happens constantly. The 1% gate is showing slightly elevated error rates, but the stand-up is almost over and the PM wants to advance. The right answer is: the gate is the answer, not the meeting. Document the breach, halt, investigate. If the breach is a known fluke (a test account triggering an expected error), document that reasoning explicitly before advancing — don't wave it off verbally.

**Forgetting the flag TTL.** Feature flag values are often cached. If the cache TTL is five minutes, "flipping the flag" does not mean instant rollback — it means rollback within five minutes. Know your TTL before you rely on the flag as a two-minute SLA. Adjust the SLA to match reality, or reduce the TTL.

**Leaving dead flags in the code forever.** A flag that never gets removed becomes invisible complexity. Every `if flags.is_enabled("payment-webhook-v2")` that lives in the codebase a year later is a branch that a new developer does not understand, and a surface area that the AI-generated glue code may misread. Schedule flag removal the moment you hit 100%.

**Not testing the flag-off path.** Before you start the rollout, verify that flipping the flag off actually restores the old behavior end-to-end. It sounds obvious. It is regularly skipped. The rollback path is a code path; it must be tested.

**Canary population too narrow to find real edge cases.** If your canary is one internal account that never actually triggers the payment webhook because the test account has no real survey completions, the canary stage is theater. The canary must generate real (or realistically simulated) traffic through the new code path.

**Honest tradeoff — when staged rollout is overkill.** Staged rollout adds plumbing: flag infrastructure, observability on the new path, a documented plan, someone watching dashboards. For a one-row config fix — say, correcting a typo in a field label that no integration reads — this is more ceremony than the risk warrants. The rule of thumb: if the change touches participant PII, moves money, fires webhooks to external systems, or runs on the full participant population in a batch job, staged rollout is warranted. If it is a display-layer cosmetic fix on an internal tool used by three researchers, deploy and watch for five minutes. Calibrate the friction to the actual blast radius.

---

## Terms used

**Canary** — the first, smallest recipient of a new behavior; named for the coal-mine practice of using a canary bird to detect toxic air before exposing miners.

**Feature flag** — a runtime boolean (or multi-variant value) that controls whether a code path executes, stored outside the deployed binary so it can be changed without a redeploy.

**Flag TTL (time-to-live)** — the duration for which a cached flag value is considered fresh; determines the actual latency between "flag flipped" and "behavior changed in production."

**Halt-gate** — a quantitative threshold that must not be crossed before a rollout advances to the next stage; when crossed, the rollout stops and the flag is flipped off.

**Population** — the set of users, accounts, events, or records that a given rollout stage exposes to the new behavior.

**Blast radius** — the scope of impact if the change is wrong; in a staged rollout, blast radius is bounded by the current stage's population fraction.

**Rollback SLA** — a committed maximum time between detecting a halt-gate breach and flipping the flag off; makes the rollback commitment concrete and auditable.

**Percentage gate** — a rollout stage defined by the fraction of the target population receiving the new behavior (1%, 10%, 50%, 100%).

**Dead flag** — a feature flag whose rollout is complete (or abandoned) but whose code has not been cleaned up; accumulates silently as maintenance debt.

**Advance-on condition** — the positive signal required to move from one stage to the next; the complement of the halt-gate.

---

## Going deeper

The staged-rollout pattern is most powerful when it is boring — when the team runs it the same way every time, when the halt-gate thresholds are written down before anyone touches the deploy button, and when the flag-off procedure is practiced often enough that it takes under two minutes under stress.

In the Interpret context, the observability side of this pattern (what metrics to watch, how to detect silent failures) is covered in L06. The human-approval gate that sits upstream of even starting a staged rollout — the PanelOps approval workflow before any participant-facing or money-moving change is allowed to proceed — is covered in L09. Staged rollout does not replace those controls; it layers on top of them. The approval gate asks "should we make this change at all?" The staged rollout asks "how do we make it as safely as possible, given that we have decided to?"

One practical note for a glue stack built on AI-generated code (Lovable, Base44, Claude Code, Cursor): the feature flag must live outside the generated artifacts. A flag value baked into a Lovable-generated frontend or a Cursor-written webhook handler is not a feature flag — it is a hardcoded branch. The flag store must be an external system (a Supabase row, a LaunchDarkly-style config service, an environment variable that the deployment platform controls) so that flipping it does not require regenerating or redeploying anything. This is the architecture constraint that makes the "no redeploy to undo" property real.

Finally, the staged-rollout plan is itself an artifact that belongs in the audit log. When something goes wrong at the 10% stage three months from now, the investigator — internal or external — should be able to pull up the plan, see what the halt-gates were, see at what timestamp the breach was detected, see who flipped the flag and when, and trace the entire decision sequence. That is not bureaucracy. That is the difference between a near-miss you learn from and a near-miss you repeat.
