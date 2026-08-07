# Two-Store Release Architecture
> One pipeline, two gatekeepers, and the assumption that every rule you rely on will eventually change.

**Tier:** 10/10 - Release Architect | **Lesson handle:** `two-store-release-architecture`

## Intuition

You've spent nine lessons learning the pieces one at a time: what a store review is, how signing proves identity, how test tracks graduate a build, how version numbers climb, why review rejects things, how purchases route through the platform's billing, how privacy labels get filled in, how rollouts get staged and halted, and how OTA patches the JS layer between store trips. Each piece was taught as if it were the only thing happening.

It isn't. In a real team, all of it runs at once, continuously, for two stores that don't agree with each other and don't hold still. Apple changes a review guideline. Google changes a Play Console requirement. A keystore lives on one engineer's laptop and that engineer leaves. A rollout gets halted at 2 AM and nobody remembers the runbook. The privacy label drifts out of sync with a new analytics SDK a contractor added six months ago.

This lesson is not a new fact about app stores. It's the wiring diagram — how the pieces from lessons 2 through 9 compose into a system, and where that system breaks when nobody is deliberately holding it together. The design principle underneath all of it: **assume every rule has already changed and you haven't heard yet.** Don't build a pipeline that is correct for today's rules. Build one that fails safely when a rule moves under it.

## What's actually happening

A mobile release pipeline has four concerns that are easy to build separately and dangerous to leave separate:

**1. Key custody.** Code signing (Lesson 2) is the root of trust for everything downstream — a build the store won't trust never reaches a single user, and a key that walks out the door with a departing employee is a permanent liability, not a one-time incident. Key custody is an organizational policy question as much as a technical one: who can sign, where the private material lives, what happens when someone leaves, and how you rotate without bricking your ability to update the app for users who already installed it (Android in particular ties app updates to the original signing key's identity — see Lesson 2 on Play App Signing as the mechanism that decouples the upload key from the identity key precisely so rotation is survivable).

**2. Automated build, sign, and submit.** The path from "engineer merges a PR" to "binary sitting in App Store Connect or the Play Console" should be a pipeline, not a person with a laptop and a checklist. This is where versioning (Lesson 4) becomes a machine concern, not a human one — build numbers that must monotonically increase are exactly the kind of detail a CI system tracks reliably and a tired human forgets. Automation also converts "submit to review" from an occasional nerve-wracking ritual into a boring, frequent, low-stakes action, which matters because low-stakes frequent releases are how you actually get fast fixes out — everything you learned about the review gate in Lesson 5 assumes you can resubmit without friction.

**3. Staged-rollout and forced-update policy.** Lesson 8 taught staged rollout and halting as a mechanic. At the architecture level it becomes a *policy*: what percentage do we start at, what crash-free threshold auto-pauses a rollout, who is paged, and — combined with Lesson 9's forced-update gate — what's the escalation path when a released version turns out to be dangerous enough that letting it linger in the wild (even at 1% or 100%) is worse than forcing users onto a newer build. This is the concern that turns "we shipped a bug" from a postmortem into a contained, recoverable event.

**4. Privacy governance.** Lesson 7's privacy labels and data-safety forms are not a one-time form you fill in at first submission. Every SDK added, every new analytics event, every third-party library upgrade is a potential drift between what you declared and what the app actually does. Left ungoverned, this drift is invisible until a store audit or an angry rejection surfaces it — governance means someone (or some automated check) owns keeping the declaration honest as the codebase changes.

The throughline across all four: **each concern from earlier lessons, done well in isolation, still fails if nobody owns it as an ongoing process.** Architecture is the act of assigning ownership and building the pipeline so the boring, correct answer is also the *default* answer — not something a human has to remember under pressure.

```mermaid
flowchart TD
    A[Engineer merges to main] --> B[CI: build + bump build number]
    B --> C{Sign}
    C -->|iOS: cert + profile from custody vault| D[Signed .ipa]
    C -->|Android: Play App Signing upload key| E[Signed .aab]
    D --> F[Auto-submit: App Store Connect]
    E --> G[Auto-submit: Play Console]
    F --> H{Apple review}
    G --> I{Google review}
    H -->|Rejected| B
    I -->|Rejected| B
    H -->|Approved| J[Staged rollout: iOS phased release]
    I -->|Approved| K[Staged rollout: Play % rollout]
    J --> L{Crash-free / ANR healthy?}
    K --> L
    L -->|No| M[Halt rollout, roll forward with fix or force-update gate]
    L -->|Yes| N[100% rollout]
    M --> B
```
**One merge fans out into two independent, review-gated, individually-haltable rollouts that both loop back to the same fix-and-resubmit pipeline.**

> **Common misconception:** "We have CI/CD for mobile, so we're covered like a web app." Web CI/CD ends at deploy. Mobile CI/CD ends at *submission* — a human-plus-automated reviewer you don't control sits between your pipeline and your users, and your rollout, halt, and forced-update mechanisms exist specifically to compensate for the fact that you can't push a hotfix straight to everyone the way you would on the web.

Key custody deserves its own model, because it's the one piece where a mistake is often unrecoverable rather than merely embarrassing.

```mermaid
stateDiagram-v2
    [*] --> KeyGenerated
    KeyGenerated --> InVault: Stored in secrets manager / CI secret store
    InVault --> UsedInCI: CI pulls key at build/sign time, never persisted to disk long-term
    UsedInCI --> InVault
    InVault --> RotationNeeded: Suspected compromise, offboarding, or policy cycle
    RotationNeeded --> RotatedIOS: New cert/profile issued (old apps still trust old cert until it expires)
    RotationNeeded --> RotatedAndroid: New upload key registered with Play App Signing (identity key unchanged)
    RotatedIOS --> InVault
    RotatedAndroid --> InVault
    InVault --> Lost: No backup, sole holder unavailable
    Lost --> [*]: iOS — new bundle ID required, users must reinstall
```
**iOS signing-key loss without a backup can force a new bundle ID and a fresh app listing; Android's Play App Signing exists specifically to make key rotation survivable — losing the *upload* key doesn't strand your identity.**

## The workflow (copy this)

A minimal, defensible release architecture, in the order you'd stand it up:

1. **Centralize key custody first, before any automation.** Certificates, provisioning profiles, and the Android upload keystore go into a secrets manager or your CI platform's encrypted secret store — never on an individual's machine as the sole copy. Document who can request a rotation and what the rotation procedure is, before you need it under pressure.
2. **Wire CI to own version and build numbers.** The pipeline reads the current marketing version from your source of truth (a config file, a tag) and derives/increments the build number automatically on every build headed to a store-facing track. No human hand-edits these for a release build.
3. **Automate build → sign → upload for every store-facing track**, including TestFlight/internal testing tracks, not just production. The same pipeline that ships betas should ship production — divergent pipelines are where "it worked in beta" surprises come from.
4. **Gate production submission on a checklist that includes privacy accuracy**, not just "tests pass." Before a build goes to production review, something — CI step, PR template, manual sign-off — checks whether new SDKs or data flows were added since the last confirmed-accurate privacy label / data-safety form update.
5. **Define staged-rollout defaults and auto-halt thresholds in policy, not in the moment.** Decide in advance: starting percentage, the crash-free-rate or ANR-rate threshold that pauses further rollout, and who gets paged. Writing this down before an incident is the entire point — under pressure, teams default to whatever's written down or whatever's fastest, and you want those to be the same thing.
6. **Define the forced-update escalation path.** If a released version is bad enough that staged-rollout halting isn't sufficient (the version is already on many devices), what's the trigger for flipping a minimum-supported-version flag server-side, and who's authorized to pull that lever?
7. **Review the whole pipeline against "assume the rules changed."** Periodically re-check: are the review guidelines this pipeline was built for still current? Did a store add a new required disclosure? Did a policy change alter what counts as acceptable IAP routing? This is a recurring calendar item, not a one-time build step.

## Produce the artifact

Write a one-page **Release Architecture Doc** for a hypothetical (or real) app, covering:

- **Key custody:** where the iOS cert/profile and Android keystore live, who can access them, and the rotation procedure.
- **Pipeline diagram or description:** the path from merge to store submission for both platforms, including where version/build numbers get set.
- **Rollout policy:** starting percentage, halt threshold, who's paged, and what "roll forward" looks like for this app.
- **Forced-update policy:** what condition justifies forcing an update, and the mechanism (server-side flag, minimum-version check) you'd use.
- **Privacy governance owner:** who (role, not name) is responsible for keeping the data-safety form and privacy label accurate as the app changes, and what triggers a review of it.

Keep every line qualitative and specific to your hypothetical app — no invented SLAs, no fabricated percentages presented as industry standard. If you cite a number (e.g., "start rollout at 5%"), label it as your team's policy choice, not a store requirement.

## Pitfalls

- **Treating store submission like a web deploy.** Automating up to "push to store" and stopping there ignores that review can reject, and rollout/halt mechanics exist because you can't instantly update everyone even after approval.
- **One person as sole key holder.** If that person is unreachable during a rotation need, you may be stuck — especially on iOS, where losing certain signing material can mean a new bundle ID and users reinstalling from scratch.
- **Divergent beta vs. production pipelines.** If TestFlight/internal builds go out through a different process than production, you lose the value of testing — you're not actually testing what ships.
- **Privacy labels as a launch-day task.** Filled in once at first submission and never revisited, they silently drift from reality as SDKs and features are added, which surfaces as a rejection or a compliance problem much later, disconnected from the change that caused it.
- **No written rollout-halt threshold.** Without a predefined number, "should we halt this rollout" becomes a debate during an incident, which is the worst time to have it.
- **Confusing "halt the rollout" with "fix the problem for installed users."** Halting stops new installs/updates from getting the bad version; it does nothing for users who already have it. Recovery for them requires a roll-forward release (or a forced update), never a recall.
- **Assuming today's rules are permanent.** A pipeline hardcoded to current review guidelines, current commission carve-outs, or current data-safety categories will need manual firefighting the moment a store changes policy, if nobody scheduled a periodic re-check.

## Terms used

- **Key custody** — the policy and mechanics of who holds signing keys/certificates, where, and how they're rotated.
- **Play App Signing** — Google's system where Google holds the app-signing (identity) key and developers hold a separate upload key, making upload-key rotation survivable (Lesson 2).
- **Build/sign/submit pipeline** — the automated CI path from source merge to a signed binary sitting in a store's review queue.
- **Staged rollout / phased release** — releasing a production update to a growing percentage of users over time rather than all at once (Lesson 8).
- **Crash-free rate / ANR rate** — release-health metrics used as automated or human triggers to pause a rollout (Lesson 8).
- **Roll-forward** — releasing a new, fixed version to recover from a bad release, since installed updates can't be recalled (Lesson 8).
- **Forced update** — a client-side or server-side gate that blocks app usage below a minimum supported version (Lesson 9).
- **Privacy governance** — the ongoing ownership of keeping declared data practices (privacy labels, data-safety form) matched to actual app and SDK behavior (Lesson 7).
- **Bundle ID / package name persistence** — the reason losing certain iOS signing material can force a new app identity rather than an update to the existing one (Lesson 2).

## Going deeper

- Read Apple's App Store Connect and Xcode documentation on certificate/profile management and Google's documentation on Play App Signing directly — the specific mechanics of key rotation are exactly the kind of detail that shifts between platform versions and shouldn't be memorized from a lesson.
- Look at how CI platforms commonly used for mobile (Fastlane is the long-standing convention-heavy tool in this space) model the build-sign-submit pipeline — Fastlane's own documentation is a good primer on what "automated submission" concretely involves for both stores.
- Read Google Play's and Apple's release-health / staged-rollout documentation for the specific mechanics (not numbers) of how each store exposes rollout percentage control and halting.
- If your organization has more than a couple of engineers who can trigger a release, this lesson's "key custody" and "who's paged" questions are worth turning into an actual written runbook — not just a mental model.

## Check yourself

1. Why does automating "build, sign, submit" reduce risk around version/build numbers specifically, more than it reduces risk elsewhere in the pipeline?
2. What's the difference between halting a staged rollout and fixing a bug for users who already installed the bad version? Why can't halting alone recover them?
3. Why is Play App Signing's separation of an "upload key" from an "identity key" specifically relevant to key custody policy?
4. Give a concrete reason privacy labels/data-safety forms need ongoing governance rather than a one-time fill-in at launch.
5. What does "assume every rule has already changed" mean as a design principle for this pipeline, and give one concrete pipeline decision it would change.

<details><summary>Answers</summary>

1. Build/version numbers must climb monotonically and are exactly the kind of small, mechanical, easy-to-forget detail that a tired human handling a release under time pressure is prone to fumble — automation removes it from the human's attention entirely, whereas other pipeline steps (like review response) still need human judgment.
2. Halting a staged rollout stops the bad version from reaching *new* installs/updates; it does nothing for devices that already received it. There's no recall mechanism for an installed update — recovery for those users requires shipping a new, fixed version (roll-forward) or, in severe cases, forcing them off the bad version via a forced-update gate.
3. Because Google holds the identity-signing key while the developer holds a rotatable upload key, losing or needing to rotate the upload key doesn't strand the app's identity the way losing an iOS signing certificate/profile can — so Android's key-custody risk profile is meaningfully lower for that specific failure mode, which should shape how much redundancy you build around each platform's key material.
4. SDKs and features change after launch (e.g., adding a new analytics or ad SDK) and can introduce new data collection the original privacy label never accounted for; without an ongoing owner and trigger for review, the declared label silently drifts from actual runtime behavior until a rejection or audit surfaces the mismatch.
5. It means building the pipeline to fail safely and require minimal rework when a store guideline, commission rule, or required disclosure changes, rather than hardcoding today's rules as permanent facts. Concretely, it argues for a recurring scheduled review of the pipeline's assumptions (rollout policy, privacy declarations, IAP routing) rather than treating the pipeline as "done" once built.

</details>

## TL;DR

- A real release pipeline runs four concerns continuously and in parallel, not once: key custody, automated build/sign/submit, staged-rollout + forced-update policy, and privacy governance.
- Centralize signing keys in a secrets manager with a documented rotation procedure before you automate anything else — key loss is often unrecoverable, not just inconvenient.
- Automate version/build-number handling in CI; it's exactly the detail humans forget under release pressure.
- Use the same pipeline for beta and production tracks — divergent pipelines mean you're not really testing what ships.
- Write rollout-halt thresholds and forced-update escalation triggers down *before* an incident, not during one.
- Halting a rollout stops new exposure; it can't undo installs already out there — recovery is always roll-forward, never recall.
- Privacy labels and data-safety forms need an ongoing owner, because SDK and feature changes silently drift them out of accuracy.
- Design the whole pipeline assuming today's store rules will change — schedule periodic re-checks rather than treating the architecture as finished.
