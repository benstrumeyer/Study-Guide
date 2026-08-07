
# Rollout & Kill Switch
> Progressive percentage rollouts ramp a feature up safely while a kill switch shuts it off instantly with no deploy.

**Tier:** 6/10 - Rollout & Kill Switch | **Lesson handle:** `rollout-and-kill-switch`

## Intuition

You don't turn a firehose on by cracking the valve all the way. You open it a little, watch the pressure, open it more. A progressive rollout is that valve applied to software: instead of flipping a flag from 0% to 100% for every user at once, you ramp the percentage of traffic that sees the new behavior — 1%, then 5%, then 25%, then 100% — pausing at each step to watch for damage.

A kill switch is the opposite motion: the emergency shutoff. It doesn't ramp down gracefully. It goes to zero, now, for everyone, because something is actively hurting users or the system and every second it stays on makes things worse.

Both are the same underlying mechanism — a flag evaluated at runtime — pointed at two different problems. Rollout answers "how do I find out if this is safe before everyone is exposed?" Kill switch answers "how do I stop the bleeding the instant I know it isn't?" You need both, and conflating them is a common design mistake: a rollout percentage control and a kill switch are not the same UI, and treating them as one leads to systems where nobody can act fast enough during an incident.

## What's actually happening

A progressive rollout is bucketing plus a schedule. Every evaluation context (usually a user ID) gets deterministically hashed into a bucket from 0-99. The flag has a rollout percentage, say 10. If your bucket number is less than 10, you're in; otherwise you're out. The hash must be stable — the same user has to land in the same bucket every time they're evaluated, or they'll flicker between old and new behavior on every request, which is confusing and breaks anything stateful (a half-migrated session, a UI that redraws differently per page load).

Ramping means increasing that percentage over time: 1% for an hour, 10% for a day, 50% for a few days, 100% once you're confident. Two things make this a rollout rather than just "a flag with a number on it":

1. **Consistent bucketing** — going from 10% to 25% should keep everyone who was already in the 10% cohort still in. You're adding new users to the exposed group, not reshuffling who's in it. This is what makes the ramp meaningful: you're not just sampling a new random 25% each time, you're growing the existing cohort. Most flag systems achieve this with a stable hash of (flag key + user ID) mapped to a fixed bucket space.
2. **A human or automated gate between steps** — someone (or some alerting threshold) has to decide it's safe to go from 10% to 25%. Otherwise you've just written a slow, deploy-shaped rollout that happens to move at a timer instead of a `git push`. The value of a rollout is the checkpoint, not the percentage math.

A kill switch is architecturally simpler: it's a flag, usually boolean, evaluated on a hot path, with the property that **turning it off has to work even when the rest of the system is degraded.** That last part is the entire design challenge. If your feature flag service is down, or the service serving the flagged feature is the thing on fire, can you still flip the switch? A kill switch that depends on the same infrastructure it's meant to protect against is not a kill switch — it's a hope.

The practical consequences:

- **Kill switches need a fast, independent evaluation path.** Many teams cache flag state locally (in-process, or in a fast local store) with a short poll or streaming update, specifically so that a kill switch flip propagates in seconds without every request doing a synchronous call to a flag service that might itself be unhealthy.
- **Kill switches should default to the safe state on failure.** If the flag service is unreachable, what does the SDK do? For an ops kill switch protecting a risky feature, the safe default is usually "feature off" — fail closed. For a feature the business depends on being on, fail open. This has to be a deliberate per-flag decision, not an accident of whatever the SDK ships with.
- **Rollouts and kill switches often live on the same flag but are different controls.** A single ops/release flag might have a rollout percentage (how much traffic is exposed) and also function as a kill switch (set percentage to 0, or flip a separate boolean, to stop everything immediately). What matters is that the person on call during an incident has a control that is one click, well-labeled, and doesn't require understanding bucket math under pressure.

> **Common misconception:** "A 10% rollout means roughly 10% of *requests* see the new behavior." Usually false, and the difference matters. Rollouts bucket by a stable identity (user, account, device) precisely so a given user's experience doesn't flip-flop request to request. If you bucket by request instead of by user, you get a user who sees the redesigned checkout on one page load and the old one on the next — visibly broken, and it hides bugs that only show up with a consistent session. Bucket by the identity whose experience needs to be consistent.

Here's the decision flow a request goes through when it hits a flag with both a kill switch and a rollout percentage:

```mermaid
flowchart TD
    A[Request arrives, user context known] --> B{Kill switch engaged?}
    B -- yes --> C[Serve old / safe behavior]
    B -- no --> D{Flag service reachable?}
    D -- no --> E[Use cached/default state<br/>fail closed or fail open per flag policy]
    D -- yes --> F[Hash user ID into bucket 0-99]
    F --> G{Bucket < rollout percentage?}
    G -- yes --> H[Serve new behavior]
    G -- no --> C
```
**Takeaway: the kill switch is checked first and short-circuits everything else — it must win even when nothing else in the chain is healthy.**

## The workflow (copy this)

1. **Before rollout starts, define the kill condition in writing.** What metric, if it moves how much, triggers a rollback? "Error rate on checkout exceeds 2%" or "p95 latency doubles" — not "if it feels bad." Decide this before you're staring at a dashboard during an incident, when judgment is worst.
2. **Confirm the flag fails safe.** Kill the flag service (or block network access to it in a test environment) and verify the application falls back to the state you intend, not a crash and not silently "new behavior for everyone."
3. **Start at a small percentage with a real bucketing key.** 1-5% is typical for a first step. Use the identity that needs consistent behavior (user ID for anything session-like; account ID if the feature is account-scoped, e.g. billing).
4. **Watch for a fixed soak period before increasing.** Give it enough time to catch problems that don't show up instantly — a memory leak, a rare edge case, a batch job that only runs nightly. The soak length depends on the feature's blast radius, not a fixed number you copy from another team.
5. **Ramp in steps, not a straight line.** Something like 1% -> 10% -> 50% -> 100%, each step re-evaluated against the kill condition from step 1.
6. **Practice the kill switch before you need it.** Actually flip it off in a staging environment (or during a quiet production window) and time how long it takes to take effect. If it's a five-minute cache TTL, you don't have a kill switch, you have a kill switch with a five-minute fuse — know that going in.
7. **At 100%, don't stop — this is where flag debt starts (see Lesson 9).** Log the date, assign an owner, and schedule the flag's removal now, while the context is fresh.

## Produce the artifact

Write a **rollout plan** for one feature. Keep it to a page — this is meant to be filled out in minutes, not a design doc.

```
Feature: <name>
Flag key: <key>
Bucketing identity: <user_id | account_id | device_id>
Fail-safe default (flag service unreachable): <on | off> — why:

Kill condition (be specific, with a number):
  -

Rollout steps:
  Step 1: __% for __ (duration)  — proceed if: __
  Step 2: __% for __ (duration)  — proceed if: __
  Step 3: __% for __ (duration)  — proceed if: __
  Step 4: 100%

Kill switch owner (who can flip it, and how, at 3am):
Kill switch tested on: <date> — took effect in: <time>

Post-100% cleanup owner: <name>
Cleanup target date: <date>
```

Fill this out for a real or hypothetical feature (a new checkout flow, a new search backend, a rewritten pricing calculation — anything with actual blast radius). The exercise that matters most is writing the **kill condition** and the **fail-safe default** before you've convinced yourself the feature is fine — those are the two fields people skip, and they're the two that save you during an incident.

## Pitfalls

- **Bucketing by request instead of by identity.** Produces flicker — the same user gets different behavior on consecutive page loads. Always bucket on the identity whose experience needs continuity.
- **Rehashing on every percentage change.** If your bucketing isn't stable across percentage changes, going from 10% to 20% can *remove* some users who were previously in the rollout while adding others — nobody has a consistent experience and your "10% saw it for 3 days" data is contaminated.
- **A kill switch that depends on the thing it's meant to protect against.** If flipping the switch requires deploying, or calling the service that's currently on fire, it's not a kill switch. Test the failure path, not just the happy path.
- **No fail-safe default specified.** "What happens if the flag service is unreachable" is a question every flag needs an explicit answer to, not an emergent property of whatever the SDK does by default.
- **Ramping on a timer instead of on signal.** A rollout that auto-advances from 10% to 50% at midnight regardless of what the metrics say isn't a safety mechanism, it's a countdown. The gate between steps needs to check the kill condition, whether that check is human or automated.
- **No one owns the "proceed to next step" decision.** Progressive rollouts stall at 10% forever because advancing requires someone to actively decide it's safe, and if that's nobody's job, it just doesn't happen. Same failure mode feeds flag debt (Lesson 9).
- **Confusing "kill switch tested" with "kill switch exists."** A switch that's never been flipped in anger (or in a drill) is unverified. Cache layers, CDNs, client-side bundling — any of these can silently add minutes of latency between "I flipped it" and "it took effect."
- **Treating the rollout percentage as the kill switch.** Setting percentage to 0% is a way to disable a feature, but if your on-call playbook says "find the flag, edit the percentage field, save" as the kill procedure, that's slower and more error-prone under pressure than a single dedicated, obviously-labeled kill toggle.

## Terms used

- **Bucketing** — deterministically hashing an identity (user ID, account ID) into a fixed range (e.g. 0-99) so rollout inclusion is stable and reproducible.
- **Blast radius** — how much of the system or user base is affected if a feature misbehaves; determines how cautious a rollout needs to be.
- **Fail open / fail closed** — what a system does when it can't reach its normal source of truth. Fail open = default to the feature being *on*; fail closed = default to *off*. Which is "safe" depends on the flag.
- **Soak period** — the time a rollout stage is held at a given percentage before advancing, to give slow-to-surface problems time to appear.
- **Blast radius reduction** — the general goal of rollout mechanics: limit how many users are exposed to an unproven change at any given moment.
- **Hot path** — the code executed on every (or nearly every) request; kill switch evaluation on a hot path must be fast and resilient, since it runs constantly.

## Going deeper

- Compare how your flag SDK's client-side caching works (poll interval vs. streaming/push updates) — this number is your real kill switch latency, not zero.
- Look at whether your bucketing hash is documented as stable across percentage changes; some homegrown implementations get this wrong by re-randomizing on every evaluation.
- Ask, for each flag currently controlling a rollout in your systems: is there a person who owns "decide when to advance," and would they know it's their job during an incident?
- Kill switches for third-party dependencies (a flaky external API, a vendor outage) are a specific and common case — worth a dedicated look, since the "safe default" is almost always fail closed (stop calling the vendor) but the blast radius of *not* calling it also needs a fallback plan.

## Check yourself

<details>
<summary>1. Why must bucketing be stable across percentage increases, not re-randomized each time?</summary>
Because a rollout is meant to grow a cohort's exposure consistently — a user who was in the 10% group should stay in when it becomes 25%, not get shuffled out. Re-randomizing breaks both user experience (flicker across steps) and the validity of any data collected during the ramp.
</details>

<details>
<summary>2. What's the difference between a rollout percentage set to 0% and a dedicated kill switch?</summary>
Functionally both can disable a feature, but a kill switch is meant to be a single, obvious, fast-acting control designed for incident response — tested, fast to propagate, and simple to operate under pressure. A rollout percentage field is a gradual-ramp control that happens to also be able to reach zero; relying on it as your incident tool means your on-call playbook depends on someone correctly editing a percentage field at 3am.
</details>

<details>
<summary>3. What does "fail closed" mean for a flag, and when would you choose it over "fail open"?</summary>
Fail closed means if the flag's source of truth is unreachable, the system defaults to the feature being off. Choose it for flags protecting risky or unproven features — if you can't confirm what state you should be in, default to the safer, older behavior. Fail open (default to the feature being on) fits flags the business now depends on being enabled, where "off" would itself be the outage.
</details>

<details>
<summary>4. Why is "the kill switch was never actually tested" a real risk, even if the code path looks correct on review?</summary>
Because propagation delay lives in places code review doesn't see — cache TTLs, CDN edge caching, client bundle staleness, polling intervals. A switch that looks instant in the source can still take minutes to take effect in production. The only way to know your real kill switch latency is to flip it and time it.
</details>

<details>
<summary>5. What's the one field in a rollout plan people most often skip, and why does skipping it matter?</summary>
The kill condition — the specific, numeric trigger for rolling back. Skipped because it feels premature ("we'll know it if we see it"), but without it, the decision to roll back gets made under the worst possible conditions: mid-incident, under pressure, without a pre-agreed threshold, which biases toward waiting too long.
</details>

## TL;DR

- A progressive rollout ramps the *percentage of users exposed* to a change in gated steps, watching for problems between steps.
- Bucketing must be stable by identity (usually user ID) so a rollout grows a cohort rather than reshuffling it, and so users don't flicker between behaviors.
- A kill switch is a separate concern from rollout percentage: a fast, independently-resilient, single-purpose control for stopping a feature instantly during an incident.
- Every flag needs an explicit fail-safe default (fail open vs. fail closed) for when its source of truth is unreachable — don't let this be an SDK accident.
- Define the kill condition — a specific, numeric rollback trigger — before starting the rollout, not during the incident.
- Test the kill switch's real propagation latency (cache TTLs, polling, CDN layers) before you need it in anger.
- Ramping should advance on signal (a human or automated check against the kill condition), not blindly on a timer.
- Someone needs to own "decide when to advance to the next step" — an unowned decision is how rollouts stall at 10% forever.
- Reaching 100% is not the end of the task — assign a cleanup owner and target date immediately, or this becomes flag debt (Lesson 9).
