# Staged Rollout and Release Health
> Production release is a valve you open gradually while watching crash-free and ANR metrics — you can halt the spread but never recall an update already installed, so recovery is roll-forward.

**Tier:** 8/10 - Rollout Pilot | **Lesson handle:** `staged-rollout-and-release-health`

## Intuition

Passing review doesn't mean your build is safe. Review checks whether an app follows the rules — it does not run your app on the thousand different device models, OS versions, network conditions, and account states your real users have. A build that reviewed cleanly can still crash on launch for 2% of users because of a device-specific null pointer, a locale your test matrix never covered, or a backend flag that only flips in production.

Web engineers manage this risk with feature flags and instant rollback. Mobile engineers don't get instant rollback — once a user's device has downloaded and installed a binary, you cannot reach into that phone and un-install it. Both stores instead give you a dial, not a switch: you release a version to a percentage of eligible users, watch what happens, and turn the dial up or down. Turning it to zero stops *new* installs of that version. It does nothing to the people who already have it. If the build is genuinely broken, your only lever is to ship a *new* version, faster, that fixes it — and get the same staged dial to spread it. This is why the discipline is called "release health": you are not deploying and forgetting, you are opening a valve and instrumenting the pipe.

## What's actually happening

**The staged/phased rollout mechanism.** Both platforms let you publish a production release that is initially visible to only a fraction of the eligible install base, then widen that fraction over time — either by you manually bumping a percentage, or by an automated schedule.

- **Google Play** calls this a *staged rollout*. In Play Console you set a release to a percentage of users (Google's docs describe this as a configurable target percentage that you increase over time), and Play also offers an *automatic* option that walks the percentage upward if health signals stay clean, pausing automatically if they don't.
- **Apple's App Store Connect** calls it *phased release for automatic updates*. It only affects users who have automatic app updates turned on — everyone else who visits the App Store page can still manually update to 100% availability immediately. Apple's phased release runs on a fixed multi-day schedule that ramps a small percentage on day one and increases across roughly a week, and you can pause it if you see problems.

The key structural difference: Apple's phased rollout only throttles *automatic* updaters — it leaks around manual downloads from the store page — while Google's staged rollout gates *all* installs of that release to the chosen percentage, manual or automatic. Treat Apple's phased release as a soft brake, not a hard gate.

**Halting, not recalling.** On both stores you can pause or halt a staged/phased release. This stops the percentage from climbing and (ideally) stops new users from receiving the bad build. But every device that already installed it keeps running it. There is no remote uninstall, no kill switch that reaches into an already-updated phone. The only way those users get relief is a subsequent release — a roll-forward fix — reaching their device, or (rarely, and store-dependent, and slow) reverting to serve a previous binary to new installers, which does not touch existing installs either.

> **Common misconception:** "I can halt the rollout to undo the release." Halting stops the spread going *forward*. It does not roll back a single device that already has the update installed. If the bug is bad enough to matter, you need a new, fixed build moving through the pipeline immediately — halting buys you time, it doesn't buy you an undo.

**Release health signals.** The two metrics that matter most in the first hours/days of a rollout:

- **Crash-free rate** (crash-free users and/or crash-free sessions) — the percentage of users/sessions that did not experience a native crash. This applies on both iOS and Android.
- **ANR rate (Android only)** — "Application Not Responding": Android's watchdog fires when the main thread is blocked too long (frozen UI, unresponsive to input). iOS has an analogous concept of hangs/watchdog terminations surfaced through its own tooling, but "ANR" as a named, store-visible metric is an Android/Play Console term.

Google Play Console explicitly surfaces vitals like crash rate and ANR rate against Android's own quality thresholds, and can factor sufficiently bad vitals into how your app is treated (e.g., visibility of warnings, and thresholds that Google documents separately) — treat exact threshold numbers as something to check in Play Console for the current policy rather than something to memorize, since Google revises them. Apple does not publish an equivalent numeric bad-behavior threshold in the same way, but App Store Connect exposes crash and analytics data, and third-party crash reporting (crash SDKs) is how most teams actually watch this in practice, on both platforms, in near-real time rather than waiting on store dashboards which can lag.

**Where the signal comes from.** You generally have two sources, and mature teams use both:
1. **Store-native analytics** — Play Console's Android vitals, App Store Connect's analytics/crash reports. Free, built-in, but often less real-time and less rich (e.g., you may not get full stack traces or breadcrumbs as fast as a dedicated crash reporter).
2. **Third-party crash/monitoring SDKs** — tools that capture crashes, ANRs/hangs, and non-fatal errors client-side and ship them to a dashboard, often within minutes, with symbolicated stack traces, breadcrumbs, and the ability to segment by app version, device, OS version, or release stage. This is where "watching a canary" in practice happens — you filter to just the new build's version number and watch its crash-free rate against the previous version's baseline, in near real time, before you decide to widen the rollout.

**The rollout decision loop.** The practical operating pattern is a loop, not a one-time gate:

1. Ship to a small percentage.
2. Wait long enough for a representative sample of real usage (this is a judgment call — enough sessions across enough device/OS/locale diversity to trust the number, not a fixed clock).
3. Compare crash-free rate / ANR rate for the new version against your baseline (previous stable version, or your own internal quality bar).
4. If healthy: widen the percentage. If degraded: halt, then decide between (a) waiting to see if it's noise, or (b) killing the rollout and roof-forwarding a fix.
5. Repeat until 100%.

Because you cannot recall installed binaries, the entire value of this loop is *containment* — catching a bad build while it has only reached a small, bounded slice of users, instead of everyone at once.

```mermaid
flowchart TD
    A["Build passes review, released to production"] --> B["Rollout at small % (e.g. Play staged / Apple phased)"]
    B --> C["Monitor crash-free rate + ANR rate\n(store analytics + crash SDK)"]
    C --> D{"Health vs. baseline\nacceptable?"}
    D -- "Yes" --> E["Widen rollout percentage"]
    E --> F{"At 100%?"}
    F -- "No" --> C
    F -- "Yes" --> G["Fully released — monitoring continues"]
    D -- "No" --> H["Halt / pause rollout\n(stops NEW installs only)"]
    H --> I["Existing installs still have the bad build —\nno recall possible"]
    I --> J["Ship a new, fixed build\nthrough the same pipeline (roll-forward)"]
    J --> B
```
**Halting stops the spread; it never undoes an install — the only way out of a bad build already on devices is a new build.**

## The workflow (copy this)

A repeatable staged-rollout runbook:

1. **Set a baseline before you ship.** Know your current crash-free rate and ANR rate for the *previous* stable release. Without a baseline, "is this bad?" is a guess.
2. **Pick a starting percentage.** Small enough that a bad build only touches a limited, recoverable slice of users (exact starting numbers are configured in each console — check current defaults/options there rather than assuming a fixed value that may have changed).
3. **Release the staged/phased build.** Confirm in the store console that it actually shows as rolling out at the intended percentage — don't assume the click took.
4. **Watch the version-scoped dashboard**, not your app's all-time crash rate. Filter your crash SDK and/or store vitals to *this build's version/build number specifically*. All-time numbers hide a new regression inside old, larger, healthy traffic.
5. **Set a minimum observation window** based on traffic volume, not a fixed number of minutes — you need enough sessions across enough device diversity for the crash-free number to be statistically meaningful, especially for lower-traffic apps.
6. **Decide: widen, hold, or halt.** Widen if healthy. Hold (repeat step 4) if data is still thin. Halt immediately if crash-free rate or ANR rate clearly degrades versus baseline — don't wait for certainty once the signal is unambiguous.
7. **If halted, triage fast.** Reproduce from crash reports (stack trace, device/OS breakdown, breadcrumbs). Fix, rebuild, re-sign, resubmit through review, and re-stage from a small percentage again — a hotfix build is still a new build and generally still goes through the same review gate (see Lesson 5), unless the fix is something an OTA update layer can legitimately cover (see Lesson 9's boundary on what OTA can and cannot patch).
8. **Widen to 100% deliberately**, then keep watching for a period after full rollout — some regressions only surface once you hit certain device populations that a partial rollout hadn't reached yet.
9. **Record what you learned** — what threshold you halted at, what the root cause was — so the next rollout's baseline and judgment calls improve.

## Produce the artifact

Write a one-page **Release Health Runbook** for a hypothetical app team, covering:

- **Starting rollout percentage** you'd choose for a routine feature release vs. a release you're less confident in, and why they differ.
- **The two metrics** you'd watch first (crash-free rate, ANR rate) and where each one comes from (store console vs. crash SDK).
- **A concrete halt threshold** — state it as a comparison to baseline (e.g., "crash-free rate drops more than X relative to the previous version's crash-free rate over a comparable session count"), not a bare number pulled from nowhere.
- **The roll-forward plan** — what happens in the hour after you halt: who's paged, where the crash data is pulled from, what "fixed" needs to look like before you re-stage.
- **One sentence** stating explicitly that halting does not recall installed copies, so a teammate reading this runbook cold can't miss it.

Keep it to one page. The goal is a document a teammate could follow at 2am without you in the room.

## Pitfalls

- **Treating "halt" as "undo."** The single most dangerous misunderstanding on this rung — see the misconception callout above. Halting is forward-looking only.
- **Watching all-time crash rate instead of version-scoped crash rate.** A new build's regression is invisible if it's averaged in with a much larger population running the healthy previous version.
- **Assuming Apple's phased release is a hard gate.** It only throttles automatic updaters. A user who manually checks the App Store page can pull the full new build immediately, regardless of your phase percentage — so a phased release on iOS caps your *blast radius reduction*, it doesn't guarantee it.
- **Widening too fast on thin data.** A 1% rollout with a handful of sessions can look perfectly healthy by luck. Widen based on a sample size you actually trust, not a clock.
- **No pre-set baseline.** If you don't know what "normal" crash-free rate looks like for your app, you can't tell a real regression from ordinary noise during rollout.
- **Forgetting ANR is not "crashes."** An app that never crashes but frequently blocks the main thread can still get flagged and can still be a terrible user experience — don't rely on crash-free rate alone on Android.
- **Racing the rollout dial against a slow crash-reporting pipeline.** If your crash SDK or store console has ingestion/reporting lag, widening the percentage before that lag catches up means you're flying blind on the most recent slice of users.
- **No documented halt authority.** If it's unclear who is allowed to pull the halt trigger at 2am, the team hesitates exactly when speed matters most.

## Terms used

- **Staged rollout (Google Play)** — Play's mechanism for releasing a production build to a configurable percentage of eligible users, expandable over time, manually or automatically.
- **Phased release (Apple)** — App Store Connect's mechanism for ramping automatic-update delivery of a new version over a fixed multi-day schedule; does not affect manual downloads.
- **Crash-free rate** — the percentage of users or sessions that experienced no native crash, used as a primary release-health signal on both platforms.
- **ANR (Application Not Responding)** — Android's designation for a main-thread block long enough that the OS considers the app frozen/unresponsive; a Play-side release-health signal alongside crash rate.
- **Baseline** — the crash-free/ANR numbers for your previously shipped stable version, used as the comparison point for judging whether a new rollout is healthy.
- **Roll-forward** — the recovery strategy of shipping a new, fixed build rather than attempting to undo an already-installed one, since store updates cannot be remotely recalled.
- **Halt/pause rollout** — stopping further percentage increase and new installs of the current staged/phased release; does not affect devices that already installed it.
- **Crash/monitoring SDK** — a third-party client library that captures crashes, ANRs/hangs, and errors and reports them to a dashboard, typically faster and richer than store-native analytics.

## Going deeper

- Apple's App Store Connect documentation on phased release for automatic updates describes the exact ramp schedule and pause behavior — check it directly since Apple can adjust the schedule.
- Google's Play Console help documentation on staged rollouts and Android vitals (crash rate, ANR rate) describes current thresholds and automatic-rollout behavior — check it directly since Google revises these periodically.
- Crash-reporting/monitoring SDK vendors publish their own documentation on symbolication, release-health dashboards, and how they compute crash-free rate — worth comparing a couple, since exact calculation methodology (session-based vs. user-based) differs between vendors and can produce different-looking numbers for the same underlying incidents.
- Lesson 5 (App Review and Why Apps Get Rejected) covers what happens when your roll-forward fix has to go back through review.
- Lesson 9 (Over-the-Air and Forced Updates) covers the narrower, faster recovery lever available when the bug lives in JS/asset layer code an OTA update system can reach, and where that lever legitimately stops.

## Check yourself

1. You halt a staged rollout on Android after seeing a crash spike. Twenty minutes later, users are still reporting the crash. Why didn't halting fix it for them?
2. Why is comparing a new build's crash-free rate against your app's *all-time* crash-free rate a bad idea?
3. A user says they got the buggy update on iOS even though your phased release was only at 20%. What's the likely explanation?
4. What's the difference between a crash and an ANR, and why does it matter that you track both on Android?
5. Your rollout is at 5% with only a few hundred sessions and the crash-free rate looks great. Should you jump straight to 100%? Why or why not?

<details>
<summary>Answers</summary>

1. Halting only stops the release from spreading to *new* installers — it doesn't touch devices that already downloaded and installed the build. Those users are still running the crashing binary until a new, fixed build reaches them.
2. All-time crash-free rate blends the new build's (possibly bad) numbers into a much larger pool of sessions running the previous, healthy version, diluting the regression until it's invisible or delayed in detection. You need the metric filtered to just the new version/build number.
3. Apple's phased release only throttles automatic updates. The user likely checked the App Store page manually and downloaded the new version directly, which is available at full availability from day one regardless of the phase percentage.
4. A crash is the app terminating unexpectedly (typically a native-level fault). An ANR is the app staying alive but freezing — the main thread is blocked long enough that Android's watchdog flags it as unresponsive. Tracking only crashes misses apps that are technically "up" but unusable, so Android's release-health surfaces both.
5. No — a few hundred sessions may not represent the device/OS/locale diversity of your full user base; a low sample size can look healthy by chance. Widen based on a sample size and diversity you actually trust, not on an early good-looking number.

</details>

## TL;DR

- Staged (Play) and phased (Apple) rollout let you release a production build to a percentage of users first, then widen it as health data comes in.
- Apple's phased release only throttles *automatic* updaters — manual App Store downloads bypass the percentage entirely; Google's staged rollout gates all installs.
- The two headline release-health signals are crash-free rate (both platforms) and ANR rate (Android-named); watch them scoped to the *new version specifically*, not blended into all-time numbers.
- Pull signal from both store-native analytics (Play Console vitals, App Store Connect analytics) and a third-party crash/monitoring SDK, which is usually faster and more detailed.
- Halting a rollout stops new installs of that build — it does nothing for devices that already installed it. There is no remote recall.
- Recovery from a bad release is always roll-forward: ship a new, fixed build through the pipeline (and usually back through review) and re-stage it.
- Set a baseline from your previous stable release before shipping, so "is this a regression" is a comparison, not a guess.
- Don't widen the rollout on a sample size too small to trust, and don't treat a low starting percentage as guaranteed containment on iOS.
