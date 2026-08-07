# Over-the-Air and Forced Updates
> OTA can re-paint the JS/asset layer without a store round-trip, but it can never touch native code and must never be used to dodge review — and a forced-update gate is the seatbelt for when a version in the wild becomes dangerous.

**Tier:** 9/10 - Hotfix Slinger | **Lesson handle:** `ota-updates-and-forced-updates`

## Intuition

Picture your app as two layers stacked on top of each other. The bottom layer is the native shell — compiled binary code, linked libraries, anything that touches the OS directly (camera APIs, background execution, native modules). The top layer is everything that runs inside a JS engine or gets loaded as data — your React Native or Expo JS bundle, images, fonts, config, copy strings, feature-flag values, remote-rendered UI trees.

The store review gate sits between you and users, but it only inspects what gets *submitted as a build*. Once a user has installed a build, the top layer — if your framework is built to allow it — can keep changing underneath them without another trip through review, because the store never re-inspects data that streams in after install. That's OTA (over-the-air) updates. It's the same trick a website uses when it changes content without you reinstalling a browser: the shell (the browser, the native binary) stays fixed, the content (the page, the JS bundle) is fetched fresh.

The natural next question is "then why release through the store at all — just OTA everything?" Because the shell is genuinely fixed. You cannot OTA a new native module, a new permission, a new SDK version, a new app icon, a new entry in Info.plist or AndroidManifest.xml. And critically, you must not use OTA to sneak in behavior that review would have rejected had it been in the original submission — both Apple and Google's guidelines treat that as a trust violation, not a technicality.

The other half of this lesson is the inverse problem. Sometimes you ship a bad *native* build — one with a broken login flow, a security hole, an API contract that no longer matches your backend. You can't OTA-patch that. What you *can* do is force old, dangerous versions to stop working: gate the app so that below some minimum build number, it refuses to proceed until the user updates. That's the forced-update gate, and it's the tool of last resort when staged rollout and OTA aren't enough.

## What's actually happening

**Why OTA works at all.** Frameworks like React Native (via CodePush-style services) and Expo (via EAS Update) ship a JS engine and a native runtime inside the compiled app. The native runtime's job includes "go fetch the latest JS bundle from a URL and execute it." So long as the *shape* of what's fetched stays within what the native runtime already knows how to interpret — same native modules, same bridge surface, same permissions — the content of the JS logic, screens, styling, and copy can change freely after install. The store approved the *capability* to fetch and run updated JS; it did not, and cannot, re-approve every future payload that capability fetches.

This is precisely why store policies draw a hard line at *purpose*, not just *mechanism*. Apple's guidelines allow interpreted/scripted code for things like configuration, features, and content, as long as it doesn't change the primary purpose of the app by providing features or functionality inconsistent with what was submitted for review — and it must not download or execute code that introduces new features or capabilities not described at submission. Google's Play policy is similarly purpose-based: updates delivered outside Play must not modify the app in ways that materially change its core functionality or user experience in a way that circumvents review, and certain executable code delivered this way is restricted. Neither store publishes a crisp bright line ("this many pixels of layout change is fine, this isn't") — the standard is closer to "did this update turn the app into a materially different app than the one we reviewed," and enforcement is a human judgment call during later reviews, complaint investigation, or automated scanning, not a real-time gate on your OTA server.

**What's actually off-limits, concretely:**
- New native modules or native code paths — anything requiring a compiled binary change.
- New or expanded permissions (camera, location, contacts) that weren't declared and reviewed.
- Unlocking a paywalled/gated feature set that fundamentally changes what the app *is*, especially if it looks like it's dodging in-app purchase rules (see Lesson 6) — e.g., OTA-flipping a "free" app into a full paid app's feature set is a textbook rejection/removal risk.
- Anything that changes the app's primary purpose or introduces a new app-within-an-app.

**What's routinely fine:**
- Bug fixes to JS logic, UI tweaks, copy changes, A/B test variants, remote config values, non-code assets like images.
- Feature flags toggling functionality that was already reviewed and present in the shipped binary (dormant-but-approved code, turned on remotely).

**The forced-update side.** This has nothing to do with OTA delivery — it's a server-side (or remote-config-driven) check the app performs on launch: "what's the minimum acceptable build number right now, and what build am I?" If the running build is below the floor, the app shows a blocking screen — "please update to continue" — with a link to the store listing, and refuses normal use until the user complies. This is your only lever against a *native* bug in a version already installed on thousands of devices, because you cannot revoke or remotely disable an already-installed binary the way a website operator can just change server-side code. The store review round-trip is unavoidable to fix native code; forced update just buys you control over *when* users are compelled to go get the fix, rather than hoping they update voluntarily.

Forced update is a blunt, adversarial-feeling tool from the user's perspective — it interrupts their use of the app mid-flow — so it's reserved for genuine floor-raising: security vulnerabilities, backend API contract breaks (old build literally cannot talk to current backend), data corruption bugs, legal/compliance deadlines. It is not for "we'd like everyone on the latest version" — that's what gentle in-app nudges and staged rollout are for.

**How the two tools compose.** OTA absorbs the JS-layer half of "things go wrong after release": copy typos, a broken screen due to a JS logic bug, a remote-config value that needs adjusting, a feature that needs a quick kill switch. Forced update absorbs the native-layer half: a bug that can only be fixed by shipping new compiled code, where the old code must stop running. Staged rollout (Lesson 8) is upstream of both — it limits how many people ever encounter a bad build in the first place, whether native or JS. Together they form a layered defense: rollout controls blast radius, OTA fixes what it can without a store trip, forced update stops what it can't fix any other way.

```mermaid
flowchart TD
    A["Bug discovered in production"] --> B{"Is the bug in the\nJS/asset layer only?"}
    B -- "Yes, and fix stays within\nreviewed capabilities" --> C["Ship OTA update\n(no store review)"]
    B -- "No — native code,\npermissions, or SDK change" --> D{"Is the installed\nversion dangerous to keep running?\n(security, data loss, broken backend contract)"}
    D -- "No, just suboptimal" --> E["Fix in next normal release\n+ staged rollout"]
    D -- "Yes" --> F["Raise forced-update floor\nto block old build"]
    F --> G["Submit fixed native build\nthrough store review"]
    C --> H["Monitor crash-free /\nANR metrics (Lesson 8)"]
    G --> H
```
**Takeaway: the fix's location (JS vs native) picks the tool; the fix's urgency decides whether you also need to force it.**

> **Common misconception:** "OTA update" means "I can patch anything without review, as long as I'm fast about it." In reality OTA is scoped to what the native shell already knows how to run — you cannot OTA your way out of a native crash, a missing permission, or a rejected feature. Treating OTA as a general review-bypass is exactly the behavior both stores' guidelines call out and can act on, up to app removal.

> **Common misconception:** Forced update is the same lever as a staged-rollout halt. Halting a rollout (Lesson 8) stops a bad build from reaching *more* new installers — it does nothing for the users who already have it. Forced update reaches back into devices that already installed the bad build and compels them off it. They solve different problems and are often used together: halt the rollout so it stops spreading, then raise the forced-update floor so existing installs get pushed off it too.

## The workflow (copy this)

**For an OTA-eligible fix (JS/asset-layer bug):**
1. Confirm the fix is entirely within the JS/asset layer — no new native module, no new permission, no change to what the app fundamentally does. If in doubt, treat it as native-only and go through the store.
2. Build and sign the updated JS bundle with your OTA tooling (CodePush-style service or EAS Update).
3. Target the release narrowly — by app version, by platform, by a canary percentage of users — never blast 100% of all historical versions at once.
4. Publish the OTA update to a staging/preview channel first if your tooling supports it; verify on a real device or simulator running the actual shipped native binary, not just a dev client.
5. Roll out to production users in stages, watching crash-free rate and relevant business metrics (same discipline as Lesson 8, just on a faster cadence since there's no store gate).
6. Keep a rollback bundle ready — OTA rollback is just publishing the previous good bundle as the new "latest," so keep bundle history and be able to redeploy the last known-good one quickly.

**For a forced-update gate (native-layer danger):**
1. Define the minimum safe build number per platform, and where that floor is enforced — a remote-config value or a dedicated version-check endpoint your app calls on launch.
2. Ship the app-side gate logic *ahead of time*, in a normal release, so it's already present and dormant in the field before you ever need to trigger it (you cannot add the gate itself via a forced update to a version that doesn't have the gate code).
3. When the danger is confirmed, raise the floor server-side. The app on next launch compares its own build number to the floor and, if below it, shows the blocking "update required" screen with a direct store link.
4. Simultaneously halt any in-progress staged rollout of the dangerous version (Lesson 8) so it stops reaching new installers.
5. Submit the fixed build through normal store review as fast as the review process allows; do not promise or assume a specific turnaround time.
6. Monitor the proportion of sessions still hitting the gate (i.e., users who haven't updated) to gauge how much friction you're causing and whether you need supplementary comms (push notification, email) to drive people to the store.

## Produce the artifact

Write a one-page **"OTA vs Forced-Update decision record"** for a hypothetical bug: *"Users on build 214 see a crash when opening the settings screen due to a null pointer in a native Bluetooth module."*

Your record should answer, in your own words:
1. Is this fixable via OTA? Why or why not — name the specific layer the bug lives in.
2. If not OTA-able, does it meet the bar for a forced-update floor, or is a normal staged release enough? Justify using the severity criteria from this lesson (security, data loss, backend contract break) — a crash alone doesn't automatically mean "force update," so argue it either way.
3. Sketch the sequence of actions you'd take, in order, referencing the workflow above.
4. Name one thing you would NOT do (e.g., "I would not try to OTA a JS-side workaround that hides the settings screen entry point, because the underlying native crash risk remains for anyone who reaches it another way, and disguising rather than fixing a known crash risk is the wrong instinct").

Keep it to bullet points. This is a decision-making exercise, not a coding exercise — the goal is to internalize the two-axis judgment call (layer + severity), not to write actual gate code.

## Pitfalls

- **Using OTA to route around a rejection.** If review rejected a feature and you ship it anyway via OTA once the "clean" build is approved, you're not being clever — you're violating the exact policy language both stores use, and the consequence escalates from single-build rejection to account-level enforcement risk.
- **OTA-ing a change that quietly expands what the app does.** Adding a whole new in-app purchase flow, a new content category, or a new user-facing capability via OTA — even if no native code changed — can still trip the "primary purpose" test, because store policy cares about user-facing functionality, not just the technical mechanism.
- **Treating forced update as a routine nudge tool.** If every release forces an update, users lose trust and the gate loses meaning right when you need it for a genuine emergency. Reserve it; use soft in-app prompts ("a new version is available") for the rest.
- **Shipping the forced-update gate logic itself via OTA to old versions.** You cannot retroactively install the gate-checking code into builds that predate it. The gate must already be present in a version before you can ever use it to block that version's *older* peers — plan for this by including gate-check logic early and treating it as permanent infrastructure, not a per-incident bolt-on.
- **Forgetting platform asymmetry.** Apple's review of what's allowed as "interpreted code" and Google's policy on updates delivered outside Play are worded differently and enforced by different teams; don't assume a mechanism cleared on one store is automatically fine on the other. When in doubt, treat the more conservative stance as your baseline for both.
- **No rollback plan for a bad OTA bundle.** Because OTA skips store review, it also skips the store's built-in "old version stays installed until user updates" safety net for native builds — a bad OTA bundle can auto-apply to everyone in your rollout percentage immediately. Keep previous bundles addressable and practice a fast revert.
- **Confusing "halt the rollout" with "protect existing installs."** Halting stops new spread; it does not touch users who already got the bad version through OTA or a store install. If those installs are actively harmful, you need forced update (native) or a corrective OTA push (JS), not just a halt.

## Terms used

- **OTA (over-the-air) update** — Delivering updated JS/asset content to an already-installed app without a new store submission, via a framework-provided update mechanism.
- **Native layer / shell** — Compiled binary code and anything requiring OS-level linking (native modules, permissions, entry points); can only change via a new store-reviewed build.
- **JS/asset layer** — Interpreted JS bundle, images, config, copy, feature flags — the portion an OTA mechanism can replace post-install.
- **Forced-update gate** — App-side logic that compares the running build number to a server-controlled minimum and blocks use below that floor.
- **Version floor** — The minimum build number the forced-update gate currently treats as acceptable.
- **Circumventing review** — Using post-install update mechanisms to deliver functionality that would not have passed the review the shipped binary actually underwent; the behavior both stores' policies explicitly prohibit.
- **CodePush-shaped / EAS Update-shaped tooling** — The general category of framework-level services that push JS bundle updates to installed React Native/Expo apps; named generically here since specific products and their terms change.
- **Canary / staged OTA rollout** — Applying the same percentage-based caution to OTA pushes as to store staged rollouts (Lesson 8), rather than pushing to 100% of eligible users at once.
- **Rollback bundle** — A previously published, known-good OTA bundle kept ready to re-publish as "latest" if a new push misbehaves.

## Going deeper

- Read Apple's App Store Review Guidelines section on software requirements, specifically the language around interpreted code, to see exactly how "primary purpose" and "not introducing new features" are framed in Apple's own words.
- Read Google Play's policy on updates and executable code delivered outside Google Play's own update mechanism to see the analogous framing and how it differs in emphasis from Apple's.
- Look at how your chosen OTA framework (CodePush-style or EAS Update) documents its own compliance guidance — reputable providers publish their own "what not to OTA" guidance because their business depends on staying inside store policy.
- Compare this lesson's forced-update mechanism to how backend API versioning deprecation is typically handled outside mobile (e.g., sunsetting an old API version) — the mobile case is harder because you can't just turn off the old client's server calls without giving users a path forward, hence the in-app blocking screen with a store link rather than a silent failure.

## Check yourself

1. Why can't OTA ever patch a native crash, even a one-line native code fix?
2. A team wants to OTA-unlock a premium feature set for users who already paid outside the app, to avoid Apple's commission. What's wrong with this, specifically in policy terms?
3. What does a forced-update gate actually stop, and what does it *not* stop (compare to halting a staged rollout)?
4. Why must the forced-update gate's own checking logic be shipped in advance, rather than added reactively when an incident happens?
5. Give an example of a bug severe enough to justify forced update, and one that's better handled with a normal staged release — what's the distinguishing factor?

<details><summary>Answers</summary>

1. Native code is compiled and linked into the binary that the OS runs directly; the OTA mechanism only has the ability to replace the JS bundle and assets that the native runtime interprets. Nothing in the OTA path can alter compiled native instructions — even a "one-line" native fix requires a recompiled binary and a new store submission.
2. This is exactly the "circumventing review to change the app's functionality/commission model" problem — the shipped, reviewed binary didn't have that feature unlocked, and using OTA to flip it on post-review is treated by store policy as changing the app's purpose/functionality outside review, not as a harmless config change. It's a top-tier rejection/removal risk, closely tied to the in-app purchase rules from Lesson 6.
3. A forced-update gate stops *already-installed* devices below the version floor from continuing to use the app until they update — it reaches backward to existing installs. Halting a staged rollout only stops the bad build from reaching *new* installers going forward; it does nothing for people who already have it. They're complementary, not substitutes.
4. Because the gate-check logic itself lives in the native/JS code of the app — you can only enforce a floor on builds that already contain the code to check for one. A build shipped without that logic has no way to receive or obey a forced-update instruction, so the checking mechanism has to be baked in during normal releases, long before any specific incident.
5. Justifies forced update: a security vulnerability letting attackers read other users' data, or a backend API contract change that makes the old build actively corrupt data. Better as a normal staged release: a cosmetic bug, a non-critical crash on a rarely used screen, a performance regression that doesn't break core function. The distinguishing factor is whether continued use of the old version causes real harm (security, data integrity, legal exposure) versus just being suboptimal.

</details>

## TL;DR

- OTA updates re-paint the JS/asset layer of an already-installed app without a new store submission; they cannot touch native code, permissions, or anything that changes the app's reviewed primary purpose.
- Using OTA to deliver functionality that would have failed review if submitted directly is a policy violation on both Apple and Google, not a gray area — enforcement can escalate to account-level action.
- Forced-update gates block devices running below a minimum build number from using the app until they update — the only lever for pulling users off a dangerous *native* build already in the wild.
- Forced update reaches backward into existing installs; halting a staged rollout only stops new installs — use both together when a bad native build needs to stop spreading AND stop running.
- The gate-checking logic must ship in a normal release before you need it; you cannot retroactively add forced-update capability to versions that predate the check.
- Reserve forced update for genuine severity (security, data loss, broken backend contracts) — overusing it for routine nudges burns user trust and dulls the tool for real emergencies.
- Roll out OTA pushes in stages and watch crash-free metrics just as you would a store release, and keep prior bundles ready for fast rollback.
- The layer the bug lives in (JS vs native) decides whether OTA is even possible; the severity of leaving it unfixed decides whether you also need to force the update.
