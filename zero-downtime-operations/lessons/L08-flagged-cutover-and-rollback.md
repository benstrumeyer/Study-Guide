# Flagged Cutover and the Rollback Plan
> The switch that flips read and write traffic from old to new isn't a deploy — it's a decision, and it needs to be reversible in seconds, not minutes.

**Tier:** 8/10 - Flagged Cutover & Rollback | **Lesson handle:** `flagged-cutover-and-rollback`

## Intuition

Every migration you've built so far in this ladder — expand, backfill, dual-write, dual-read — has been about making the new path *exist* and *prove itself* safely, all while the old path stays authoritative. Nothing has actually changed yet. Every real user request has still been served, start to finish, by the same code that served it last month.

Cutover is the moment that changes. It's the switch from "the new path is being validated in the shadows" to "the new path is what actually answers the phone." And the whole discipline of this lesson comes from one observation: **that switch is a decision, not a deployment.**

Deployments are gradual, staged, and forgiving — they roll out over minutes, they can be paused mid-rollout, and reverting means shipping another build. Decisions about which system is authoritative need to be different: instant, cheap to reverse, and disconnected from your CI/CD pipeline entirely. If flipping from old to new requires a code deploy, and flipping back also requires a code deploy, you've built a cutover that takes 15-30 minutes to undo at 2am while customers are seeing wrong data. That's not a rollback plan, that's a second incident.

The fix is old and boring: put the decision behind a feature flag. A flag flip is a config change, not a deploy — it propagates in seconds, and reverting it is the identical action as applying it. Everything else in this lesson — abort criteria, the point of no return, staged rollout percentages — exists to make that one flag flip a decision you can make calmly, with a plan, instead of a decision you're forced into during an outage.

## What's actually happening

By the time you reach cutover, you've already done the hard, slow work: the schema (or API, or event) has been expanded, the backfill has caught the data up, and — if you followed the dual-write/dual-read lesson — you've been shadow-writing to the new shape and diffing shadow-reads against the old ones for some observation window. You have evidence the new path produces the same answers as the old one.

Cutover asks a narrower question than "does the new path work?" It asks: **who is authoritative, right now, for this read (or this write)?** That's it. Everything about *how* the new path behaves was decided earlier. Cutover is purely a routing decision, and routing decisions should be the cheapest, fastest, most reversible action in your entire system.

That's why it belongs behind a flag rather than a deploy flag baked into a binary. A flag read from a config service or flag-management system can be flipped by a human or an automated rollback trigger, and every server in your fleet picks up the new value within your flag system's propagation window — typically seconds, not the minutes a rolling deploy takes. Compare that to encoding "use new path" as a compile-time constant or an environment variable baked into the container image: reverting means a new build, a new deploy, and living with the old behavior for the full rollout duration while it happens.

There's a second thing happening at cutover that's easy to under-think: **the flag doesn't have to be all-or-nothing.** You can gate by percentage of traffic, by user cohort, by tenant, by region — anything your flagging system supports as a targeting rule. This is what turns cutover from a single terrifying leap into a staged rollout with the same reversibility guarantee at every stage. 1% of traffic on the new path for an hour, then 10%, then 50%, then 100% — each step is a flag change, each step is instantly revertible, and each step gives you a wider or narrower blast radius to watch.

The other half of this lesson is the part teams skip because it's uncomfortable to write down in advance: **what makes you flip it back, and where does flipping back stop being an option?**

### Abort criteria have to be pre-agreed, not improvised

The single most common cutover failure isn't a bad flag system — it's a team standing in an incident channel at 2am arguing about whether the error-rate bump they're seeing is "real" or "just noise" while customers wait. That argument needs to happen *before* cutover, on a whiteboard, with cold blood, not during the cutover with warm data streaming in and everyone's judgment compressed by adrenaline.

Pre-agreed abort criteria are numeric, specific, and boring on purpose:
- Error rate on the affected endpoint exceeds baseline + X% for Y minutes.
- p99 latency exceeds a fixed threshold.
- A specific downstream consumer reports elevated failure rates.
- The shadow-diff mismatch rate (if you're still running dual-read verification during rollout) exceeds a tolerance you set in the dual-write/dual-read lesson.
- A support/on-call escalation tagged to this migration crosses a count threshold.

The criteria should be dull enough that a bored on-call engineer at hour 40 of a rollout can look at a dashboard and know, without deliberation, whether to flip the flag back. If your abort criteria require judgment calls, they're not abort criteria — they're vibes, and vibes don't hold up during an incident.

### The point of no return is a real thing, and you have to know where it is

Here's the part of this lesson that trips people up: **not every cutover stays reversible forever.** The flag flip itself is always cheap. What can stop being cheap is everything downstream of the flip that starts depending on the new state being true.

Concretely: once you cut writes over to the new path, every write since that moment exists *only* in the new shape (unless you're still dual-writing — see below). If you then flip the flag back to "read from old," those new-shape-only writes are invisible to old-path readers. You haven't reverted, you've silently started dropping data from view. The point of no return isn't the flag flip — it's the moment you stop dual-writing to the old shape, because that's the moment the old shape stops being a complete, current record of the truth.

This gives you a concrete ordering rule: **keep dual-writing to the old shape for longer than you keep reading from the new shape as unproven.** Read cutover — flipping which shape serves reads — is cheap and instantly reversible as long as writes are still landing in both places. Write cutover — stopping writes to the old shape — is the actual point of no return, and it should happen later, only after read cutover has been at 100% long enough that you trust the new shape completely.

Put another way, there are two flags, not one, and they don't flip at the same time:

1. **Read flag**: which shape do queries consult? Flip early, flip often, flip back freely — no data loss risk because both shapes are still being kept in sync.
2. **Write flag** (really: "stop dual-writing to old"): when do you stop maintaining the old shape? Flip once, flip last, and only after you've built enough confidence that the new shape is trustworthy that you're comfortable never being able to cheaply revert past this point.

If you only track one flag, you'll conflate "swap what serves reads" (cheap) with "stop maintaining the old shape" (expensive to undo), and you'll end up either aborting a rollback plan you thought you had, or holding onto expensive dual-write infrastructure forever because you're scared to flip a flag whose blast radius you never separated out.

```mermaid
stateDiagram-v2
    [*] --> DualWriteOldOnlyRead: after backfill completes
    DualWriteOldOnlyRead --> DualWriteCanaryRead: flip read flag, 1-10%
    DualWriteCanaryRead --> DualWriteOldOnlyRead: abort criteria hit\n(cheap, instant)
    DualWriteCanaryRead --> DualWriteFullRead: confidence builds, ramp to 100%
    DualWriteFullRead --> DualWriteOldOnlyRead: abort criteria hit\n(still cheap)
    DualWriteFullRead --> StopOldWrites: read flag stable at 100%\nfor the agreed soak period
    StopOldWrites --> [*]: point of no return crossed\nold shape now stale
```

**The read flag is a light switch you can flip all rollback long; the write flag is a one-way door you only walk through once reads have proven themselves.**

### Staged rollout is what buys you the confidence to walk through that door

Between "flip to 1%" and "flip to 100%" there's a rollout curve, and how fast you climb it should be proportional to how much you trust your own evidence. If your dual-read shadow diffs came back clean over a long observation window, you can move through 1% → 10% → 50% → 100% quickly — hours, maybe a day. If your evidence is thinner, or the blast radius of being wrong is large (billing, medical records, anything with legal exposure), slow down and hold each stage longer.

The stages aren't just about limiting blast radius while ramping — they're also your last, cheapest opportunity to catch problems your synthetic shadow-diffing missed. Real production traffic, real edge-case inputs, real concurrent-load patterns will surface things a diff job comparing sampled reads never will. Treat each percentage bump as a fresh hypothesis test, not a rubber stamp.

```mermaid
flowchart TD
    A[Backfill complete,\ndual-write running,\ndual-read shadow diffs clean] --> B{Flip read flag to 1%}
    B --> C[Watch abort criteria\nfor soak period]
    C -->|breach| Z[Flip back to 0%\ninstant, no data loss]
    C -->|clean| D{Ramp to 10% -> 50% -> 100%}
    D -->|breach at any stage| Z
    D -->|clean at 100%,\nheld for soak period| E[Stop dual-write to old shape]
    E --> F[Old shape now frozen/stale\nno cheap way back]
```

**Every stage before the final one is cheaply reversible; only stopping the old-shape writes crosses the point of no return.**

> **Common misconception:** "We have a feature flag, so we can roll back anytime." A flag only makes *routing* reversible. If the thing on the other side of the flag has already diverged from the thing you'd be routing back to — because you stopped dual-writing, or because the old shape's data is now stale relative to the new shape's writes — flipping the flag back doesn't restore correctness, it just serves stale or incomplete data with confidence. Reversibility is a property of your data state, not just your flag state.

## The workflow (copy this)

1. **Confirm prerequisites are actually done.** Backfill complete and verified, dual-write live and healthy, dual-read shadow-diffs clean over an agreed observation window. Cutover is not the place to discover the backfill missed a batch.
2. **Write the abort criteria down before touching the flag.** Numeric thresholds, named owners, and where the dashboard lives. Get sign-off from whoever owns the on-call rotation that will be watching it.
3. **Separate your read flag from your write ("stop dual-write") decision explicitly.** Name them differently in your flag system so nobody conflates flipping one with flipping the other.
4. **Ramp the read flag in stages** (e.g., 1% → 10% → 50% → 100%), holding each stage for a pre-agreed soak period, watching abort criteria continuously — not just at the end of each stage.
5. **At any breach, flip the read flag back immediately.** No approval chain, no "let's just watch it a bit longer." The whole point of pre-agreed criteria is that hitting them ends the debate.
6. **Once 100% read traffic has soaked clean for the agreed period, hold a deliberate go/no-go check** before touching the write flag — this is the last moment rollback is cheap.
7. **Stop dual-writing to the old shape.** This is the point of no return. Log the exact time it happened; it's the boundary after which the old shape is no longer a reliable fallback.
8. **Only after the write flag is flipped and stable, schedule the old shape's removal** — that's the contract-cleanup step from the expand-migrate-contract shape (Rung 2), and it happens in a later, separate deploy, not as part of cutover itself.

## Produce the artifact

Write a **cutover runbook** for a concrete change — reuse the column-rename scenario this whole guide builds toward (e.g., `users.email` being renamed to `users.email_address` via a new column, with dual-write/dual-read already running). Include:

- **The two flags**, named exactly as they'd appear in your flag system (e.g., `read-email-address-column` and `stop-dual-write-email-column`), and one sentence each on what flipping them does and what flipping them back does.
- **A rollout stage table**: percentage, soak duration, who's watching, and which dashboard/query proves health at that stage.
- **Abort criteria as a bulleted list of numeric thresholds** — not "seems off," actual numbers (error rate delta, latency delta, diff-mismatch rate) with the source of truth for each.
- **A one-paragraph statement of where the point of no return is**, named explicitly, and what becomes true once you cross it that wasn't true before.
- **A rollback statement for every stage before the point of no return** — literally "if X happens at this stage, flip flag Y back to Z, expected recovery time: N seconds."

This runbook is the artifact a teammate should be able to execute during an incident without having to phone you first.

## Pitfalls

- **Baking the cutover decision into a code deploy instead of a flag.** If reverting requires a new build, you've built a slow rollback into a fast-moving incident.
- **One flag doing two jobs.** Conflating "which shape serves reads" with "are we still writing to the old shape" means you can't cheaply revert the read decision once you've made the write decision, because you never separated them.
- **No pre-agreed abort criteria**, leaving the abort decision to be improvised under pressure by whoever's on call, with judgment degraded by stress and incomplete information.
- **Treating 100% rollout as the finish line** and immediately tearing down the old write path in the same change — collapsing the soak period that's supposed to catch slow-burning issues (nightly batch jobs, month-end billing runs, quarterly reports) that don't show up in the first hour.
- **Forgetting the flag system itself is a dependency.** If your flag service is unreachable, what does your code do — default to old, default to new, or fail the request? Decide this explicitly; a flag client that fails open into "use the unvalidated new path" during a flag-service outage is its own incident.
- **Not logging exactly when the point of no return was crossed.** Six weeks later, someone needs to know whether the old shape is trustworthy, and "sometime last month" isn't an answer.
- **Skipping the go/no-go check between "100% soaked clean" and "stop dual-write."** These should never be the automatic next step in the same script — a human should deliberately decide to walk through the one-way door.

## Terms used

- **Feature flag** — a runtime-configurable switch, decoupled from deployment, that changes system behavior without a code release.
- **Read flag / write flag** — this lesson's working split: the read flag controls which shape serves queries (cheap, reversible); the write flag controls whether the old shape still receives writes (the point of no return once flipped off).
- **Abort criteria** — pre-agreed, numeric thresholds that trigger an automatic or mandated rollback, decided before rollout begins so the decision isn't made under incident pressure.
- **Soak period** — the duration a rollout stage is held, under real traffic, before advancing to the next stage, giving slow-to-surface issues time to appear.
- **Point of no return** — the step in a migration after which reverting is no longer cheap or complete, typically the moment you stop maintaining the old data shape.
- **Blast radius** — how much of your system or user base is exposed to a change at a given rollout stage; percentage-based flag rollout is the primary tool for controlling it.
- **Fail open / fail closed** — what a system does when a dependency (like a flag service) is unreachable: fail open defaults to the more permissive or newer behavior, fail closed defaults to the safer, older, known-good behavior.

## Going deeper

- Compare this lesson's read/write flag split against your flag-management tool's own targeting-rule documentation (percentage rollout, user/cohort targeting, kill switches) to see which of these primitives it gives you natively versus which you'd build yourself.
- Look into how your incident-response tooling can wire abort-criteria dashboards directly to automated flag flips, so a breach doesn't require a human to notice a graph and remember which flag to flip.
- If you use a managed feature-flag platform, read its documentation on flag-evaluation availability guarantees — what happens to flag reads during that platform's own outages is exactly the "fail open vs fail closed" decision this lesson flags as a pitfall.

## Check yourself

1. Why does a feature flag make a better cutover mechanism than a code deploy, specifically for the *rollback* half of the equation?
2. What's the difference between the read flag and the write flag in this lesson's model, and why do they need to be separate flags rather than one?
3. Where exactly is the point of no return in a typical cutover, and why isn't it the initial flag flip itself?
4. Why do abort criteria need to be written down and numeric *before* rollout starts, rather than judged in the moment?
5. A team ramps read traffic to 100%, sees it stay clean for an hour, and immediately stops dual-writing to the old shape that same afternoon. What's the risk in that sequence?

<details><summary>Answers</summary>

1. A deploy takes minutes to propagate and minutes to revert, because it goes through your build/release pipeline; a flag flip is a config change that propagates in seconds and reverting it is the identical, equally fast action as applying it. During an incident, that speed difference is the entire value.
2. The read flag controls which shape serves queries and is cheaply, instantly reversible as long as both shapes are still being kept in sync by dual-writing. The write flag controls whether the old shape keeps receiving writes at all; once it's off, the old shape starts going stale and reverting the read flag no longer gives you correct, current data. They must be separate because one is reversible and one isn't — conflating them means you lose the ability to cheaply revert the moment you commit to the irreversible one.
3. The point of no return is when you stop dual-writing to the old shape (the write flag flip), not when you first route reads to the new shape (the read flag flip). Reads can be flipped back freely as long as both shapes are current; once the old shape stops receiving writes, it's no longer a complete record, so flipping reads back would serve incomplete data rather than actually reverting anything.
4. Because in-the-moment judgment under incident pressure is unreliable — people underestimate severity, argue about whether a spike is "real," or wait too long hoping it resolves itself. Numeric, pre-agreed thresholds turn "should we abort" from a debate into a lookup, which is what lets a bored, stressed, or junior on-call engineer act correctly without needing to reach the original decision-makers.
5. Stopping the soak period at one hour and immediately crossing the point of no return the same afternoon skips the chance for slow-burning issues to surface — nightly jobs, end-of-day reconciliation, weekly or monthly batch processes that only touch this data on a longer cycle. If any of those reveal a problem after dual-write has already stopped, there's no cheap way back to the old shape, because it's now stale.

</details>

## TL;DR

- Cutover is a routing *decision*, not a deploy — it belongs behind a feature flag so flipping it back is as fast as flipping it forward.
- Split the decision into two flags: a **read flag** (cheap, reversible, controls which shape serves queries) and a **write flag** (the point of no return, controls whether the old shape keeps getting writes).
- Ramp the read flag in percentage stages (1% → 10% → 50% → 100%), holding each stage for a soak period, watching abort criteria continuously.
- **Abort criteria must be numeric and pre-agreed before rollout starts** — not judged live during an incident.
- The point of no return is the moment you stop dual-writing to the old shape, not the moment you first route reads to the new one.
- Reversibility is a property of your *data state*, not just your flag state — a flag flip can't restore correctness once the old shape has gone stale.
- Never let "100% rolled out" and "stop dual-write" be the same automatic step — insert a deliberate go/no-go check between them.
- Old-shape teardown (the contract phase) happens in a later, separate deploy, after the write flag has proven stable — not as part of cutover.
