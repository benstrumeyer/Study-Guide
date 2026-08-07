# Feature Flags & Entitlements: Debugging at Staff Level
> When a switch lies, the bug is almost never in your `if` — it's in the layer between the config and the context. This is how you find which one.

Debugging in this domain has a signature difficulty: **the failing state is often not in your code and not in your deploy.** A flag is mutable production state that changes without shipping, an entitlement lives in a different system than the code that gates on it, and an experiment's "bug" might be a statistics artifact rather than a defect at all. So your normal reflexes — read the diff, check the last deploy, reproduce locally — routinely point at the wrong place. The staff skill here is knowing *which of several disconnected systems* to interrogate, and in what order, so you don't spend an hour reading application code when the answer was a rule ordering, a stale cache, or a context that arrived null.

Everything below assumes the [three lookalikes](./lessons/L03-three-lookalikes.md) distinction. The very first branch in any flag investigation is: *am I holding a flag, an entitlement, or an experiment?* Because they fail differently and live in different homes, mis-classifying the symptom sends you to the wrong system before you've done anything else.

## How this layer fails

The characteristic failure modes of feature flags and entitlements — not generic bugs, the ones specific to this stack:

- **Stale evaluation context.** The rule is correct; the input isn't. The app passed `plan: null` because it hadn't loaded, or bucketed on the wrong identity, or sent a differently-cased attribute than the rule expects. The most common flag bug by volume, and the one people least suspect because the *rule* looks right.
- **Rule shadowing / ordering.** A broad rule sitting above a narrow one. Most systems are first-match-wins top-down, so an "on for everyone" rule silently eats the targeted rule below it. The config "contains" the right rule; it just never reaches it.
- **Cache/propagation lag.** The dashboard says one thing; the SDK's local snapshot says another because it hasn't polled/streamed the update yet. "I flipped it and nothing happened" is usually "it will happen in one TTL." This also *is* your real kill-switch latency.
- **Fail-open / fail-closed surprise.** The flag service became unreachable and the SDK fell back to a default — fleet-wide, silently, with no audit entry. Everyone flips at once and nothing in your change history explains it.
- **Entitlement sync drift.** Billing is right, the app's cached view is wrong. A webhook failed, a sync job lagged, a TTL is too long. "They upgraded but still can't use it" is nearly always here, not in a flag.
- **Bucketing instability.** The hash isn't stable across percentage changes or differs per service, so users flicker between old and new behavior, and rollout cohorts get reshuffled — contaminating both experience and data.
- **Sample ratio mismatch / assignment≠exposure.** An [experiment](./lessons/L08-experiments-and-measurement.md) whose split isn't the configured ratio, or that logs exposure eagerly at page load instead of at use. The metric graph looks fine; the results are void.
- **Dead-branch / stale-flag hazard.** A flag everyone forgot is still wired into prod. Its "off" branch has silently rotted, or someone flips a supposedly-dead flag and resurrects code that no longer works. The false safety of [flag debt](./lessons/L09-flag-debt-and-cleanup.md).
- **Flag-as-entitlement conflation.** Someone modeled a paid feature as a flag, so now business-critical access is a toggle with no audit, no billing link, and a default that can silently grant or revoke a paid capability.

## The triage sequence

The first fifteen minutes, in order, and why the order:

1. **Classify: flag, entitlement, or experiment?** Thirty seconds, but it changes everything downstream. "Paid feature not working" → entitlement, go to billing. "Wrong UI for some users" → flag, go to evaluation. "Metric moved unexpectedly" → experiment, go to exposure logs. Do this first because each class has a *different first system*, and starting in the wrong one is the biggest time sink in the domain.
2. **Ask the SDK what it actually returned, and why.** For a real failing context, pull the evaluation value *and its reason*. You look here second because the reason instantly tells you which layer to open next: `default`/`not found` means the call never reached your rule; a matched-wrong-rule reason means context or ordering. This one lookup collapses the search space more than any other single move.
3. **Inspect the resolved context.** Third, because once the reason says "didn't match," the odds-on cause is the input, not the rule. Diff what the app *sent* against what the rule *expects* — nulls, casing, wrong bucketing identity. Most targeting bugs die right here.
4. **Only then open the dashboard config,** and read it for *ordering* and effective state, not just "is the toggle on." You come here fourth deliberately: the config is the thing people check first and it's the thing that's usually innocent. Reading it before you know the evaluation reason wastes the reading.
5. **Check the audit log against the incident start time.** If nothing in steps 2-4 explains it and "it worked yesterday," a human or API changed config without a deploy — this is the only place that shows it.

The spine of this order is: **cheapest, most-collapsing question first; the innocent-looking config last.** You are fighting the instinct to start at the dashboard, which feels authoritative but shows configuration rather than what any user actually experienced.

```mermaid
flowchart TD
    A[Symptom] --> B{Flag, entitlement,<br/>or experiment?}
    B -- entitlement --> E[Billing truth -> sync -> cache -> context]
    B -- experiment --> X[Exposure log: SRM? assignment vs exposure?]
    B -- flag --> C[SDK value + reason]
    C --> D{Reason?}
    D -- default / not found --> F[Key, init, or missing context]
    D -- matched a rule --> G[Inspect resolved context vs rule]
    G --> H[Then dashboard: rule ORDER + effective state]
    H --> I{Explained?}
    I -- no, worked yesterday --> J[Audit log vs incident start]
```

## Localizing the fault

The domain gives you a clean truth gradient to bisect along:

**billing/source → sync job → app-side cache → evaluation context → targeting rule → returned value → observed behavior.**

Every flag/entitlement bug lives in a *gap* between two adjacent stages. So you localize by finding the first stage where the answer diverges from the truth upstream of it. Walk it, don't guess:

- **Halve by config vs delivery.** Ask one question: does the *dashboard* config, read correctly (including rule order), predict the wrong behavior? If yes, the bug is upstream in configuration — stop looking at code. If the config predicts the *right* behavior but the user got the wrong one, the bug is downstream in delivery — context, cache, or bucketing. This single cut eliminates half the stack in one step.
- **Halve entitlement bugs by the billing checkpoint.** Is the answer correct *in billing*? If no, it's a purchasing/provisioning problem — leave the app alone. If yes, the divergence is somewhere in sync→cache→context, and you bisect that shorter chain.
- **Halve "some users" bugs by segment.** If it fails for a definable slice (one plan, one region, one cohort) and not others, the fault is in whatever distinguishes them — a targeting attribute, a segment definition, a bucketing key. If it fails *randomly* across users, suspect flicker/bucketing instability or a fail-open/closed event, not targeting.
- **Halve experiment bugs by plumbing vs statistics.** Before arguing about the metric, validate the split (sample ratio) and the exposure definition. A broken split means the bug is upstream of every number on the dashboard; a valid split means the surprise is real and you move to the statistics.
- **Use "worked yesterday" as a time bisector.** Flag config, rollout schedules, and entitlement expiries all change on their own clocks with no deploy. Overlay flag-change and rollout timestamps on the incident window to bisect *when* rather than *where*.

## The hard bugs

The classic nightmares of this domain and how a staff engineer corners each:

- **The silent fleet-wide fail-open.** The flag service blipped, every SDK fell to its default, and thousands of users flipped behavior at once — with *no audit entry*, because no human changed anything. Terrifying because your entire change-history reflex comes up empty. **Corner it** by alerting on the *distribution shape* of flag evaluations (a flag that should be ~10% treatment suddenly at 100% or 0%), and by logging every fallback-to-default event. You catch this by watching the effect, since the cause leaves no config fingerprint.
- **The flicker heisenbug.** A user reports the feature "keeps changing" or "half-loads wrong"; you try to reproduce and get a clean, consistent result every time. Cause: bucketing on a per-request or inconsistent identity, so the same user lands in different buckets across requests — and *your* reproduction happens to be stable. **Corner it** by logging the exact bucketing identity per evaluation and diffing it across the user's requests; the identity will be moving. Never trust "I couldn't reproduce it" against a flicker report — the intermittency *is* the symptom.
- **The stale-flag resurrection.** Someone flips a flag believed dead — to clean up, to test, by fat-finger — and resurrects a code branch that rotted months ago against a schema or API that has since changed. Prod breaks in a way that maps to *no recent code*. **Corner it** with the audit log (a flag changed) cross-referenced against the flag inventory (this flag was marked stale/unowned). The fix is upstream: [cleanup discipline](./lessons/L09-flag-debt-and-cleanup.md) so dead flags don't sit loaded like a chambered round.
- **The entitlement that lags the upgrade.** Customer pays, billing is instantly correct, app still says "free" for minutes or hours. A failed webhook or a long cache TTL. Nightmarish because billing looks perfect, so the natural conclusion "billing is fine, must be a flag" sends you to the wrong system. **Corner it** by reconciling app-side entitlement against billing directly and finding the sync stage where they diverge — and by having a reconciliation alert so you learn it from a metric, not a tenth support ticket.
- **The sample-ratio-mismatch mirage.** An experiment shows a strong, exciting result; someone's about to ship it. The split logged 53/47 against a configured 50/50 — meaning assignment itself is biased and *every* comparison is confounded. **Corner it** by making an SRM check a mandatory gate *before* anyone reads the metric. The bug isn't in the metric; it's that the two groups were never comparable, and no amount of statistical sophistication rescues a broken assignment.

## False trails

Symptoms in this domain that reliably send people at the wrong cause:

- **"The dashboard shows it's on, so it's on."** The dashboard shows *configuration*. The SDK may hold a stale snapshot, the context may not match the rule, or a rule above it may shadow it. On means "configured on," not "delivered on."
- **"It worked yesterday, so it must be the last deploy."** Flag config, rollout ramps, and entitlement expiries change with no deploy at all. The last deploy is frequently a red herring; the audit log and rollout schedule are the real history.
- **"I couldn't reproduce it, so it's fixed / not real."** For flicker and bucketing bugs, non-reproduction is expected and is itself evidence of an identity-stability problem, not evidence of health.
- **"They can't access the paid feature — must be a flag/permissions bug."** Usually entitlement sync drift. Chasing it as a flag or an [authorization](../billing-and-subscriptions/_index.md) bug skips the actual fault in the billing→app sync.
- **"The experiment metric moved, the feature works."** If the split is mismatched or exposure is logged eagerly, the metric is measuring a broken setup. A moving number is not a valid result until the plumbing is validated.
- **"A 10% rollout means ~10% of requests."** No — it's ~10% of the *bucketed identity* (users/accounts), deliberately, so experience stays consistent. Reasoning about it per-request leads you to misdiagnose normal behavior as a bug (see [Lesson 6](./lessons/L06-rollout-and-kill-switch.md)).

## When to stop debugging

The staff judgment here is that **flags exist precisely so you can mitigate without root-causing**, and it's often correct to use that lever *before* you understand the bug. If a flagged feature is actively hurting users or the system, you kill it first and investigate after — the kill switch is a mitigation you already built, and refusing to use it because you "don't understand it yet" is inverting the whole point of the mechanism.

Concretely, stop root-causing and stabilize when:

- **The blast radius is growing and you have a kill switch.** Flip it. A [kill switch](./lessons/L06-rollout-and-kill-switch.md) turns an open-ended investigation into a bounded one you can do calmly afterward. Time-to-mitigate and time-to-root-cause are different clocks; only the first one is bleeding.
- **You're mid-ramp and unsure.** Roll back to the last known-good percentage rather than debugging live at elevated exposure. Ramping down is cheap and reversible; a wrong live fix under pressure is neither.
- **It's an entitlement wrongly denying paid access at scale.** Restore access via the reconciliation/override path and fix the sync afterward — a paying customer locked out is an active harm, not a puzzle to savor.

But mitigate *without destroying the evidence*, because a flag flip changes the exact production state you'd need to diagnose:

- **Snapshot before you flip.** Copy the current rule set, rollout percentage, and rule ordering; capture the failing evaluation context and reason from logs. The instant you change config, the causing state is gone and the audit log alone won't reconstruct rule ordering or the live context.
- **Note the exact time you mitigated,** so you can bisect metrics around both the incident start and your intervention.
- **Prefer the kill switch / rollback over editing rules** when stabilizing — a clean "off" is far easier to reason about after the fact than a hand-edited rule you made at 3am, and it leaves a cleaner audit trail.
- **Write the flag onto the incident timeline** the same way you'd write a deploy, so the post-incident review can see the config change lined up against the metrics.

The tell that you should have stopped sooner: you're reading application code while users are still being harmed and a kill switch sits one click away. Mitigate, preserve, *then* understand.

## See also

- [Feature Flags & Entitlements: Tools](./tools.md) — the instruments this playbook drives.
- [The route up (concepts)](./concepts.md) — the 10-rung ladder behind every failure mode here.
- [Incident Response](../incident-response/_index.md) — the broader mitigate-first discipline this plugs into.
- [Billing & Subscriptions](../billing-and-subscriptions/_index.md) — where entitlement truth lives and drifts.
- [Release Management](../release-management/_index.md) — rollout, ramp, and deploy-vs-release context.
