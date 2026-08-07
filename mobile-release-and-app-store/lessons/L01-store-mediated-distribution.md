# Shipping Through a Gatekeeper
> Mobile release means submitting a signed build to a store that reviews it and users pull through — you never push a mobile release straight to a live audience the way you push to the web.

**Tier:** 1/10 - Store Submitter | **Lesson handle:** `store-mediated-distribution`

## Intuition

If you've shipped a web app, your mental model of "release" is probably: merge, deploy, done. The moment your server restarts with new code, every visitor gets it on their next request. You are in complete control of the timeline, and there is no third party standing between your commit and your user.

Mobile release breaks that model in a way that has to be internalized before anything else in this guide makes sense. When you "ship" a mobile app, you are not deploying to users. You are submitting a package to a store — the Apple App Store or Google Play Store — and that store's operator decides whether, when, and to whom it becomes available. Only after the store approves it can a user go get it, and even then the user has to actively pull it (open the store, tap update, or have auto-update enabled) rather than have it pushed to them the instant you're ready.

This is the single fact that explains almost everything else in mobile release engineering: why builds must be cryptographically signed, why there are staged rollouts instead of instant global flips, why "hotfix" means something different and more limited than it does on the web, why versioning has extra rigor, and why a whole discipline of "release health" monitoring exists to answer the question "is my release actually out there yet, and is it safe?"

Think of it less like publishing a blog post and more like submitting a manuscript to a publisher who typesets it, reviews it for compliance with their catalog rules, and only then puts it on shelves — shelves you don't own, in stores you don't control, that can pull your book off the shelf entirely if they later decide it violates a rule.

## What's actually happening

There are two dominant storefronts, and understanding the actors in each is the foundation for the rest of this ladder.

**Apple App Store.** iOS (and iPadOS, and other Apple platform) apps are distributed almost exclusively through the App Store for consumer devices.\* Apple operates App Review — a mix of automated scanning and human reviewers — that evaluates every submitted build against the App Store Review Guidelines before it can appear publicly. Apple also controls the code-signing chain: your build must be signed with a certificate Apple issued to your developer account, tied to a provisioning profile, before Apple's tooling or a user's device will even run it.

\* There are narrow exceptions (enterprise internal distribution, and EU alternative marketplaces under recent regulatory changes) that this guide treats as edge cases, not the default path.

**Google Play Store.** Android's openness means, in principle, you *can* distribute an APK/AAB outside the store ("sideloading") — but the overwhelming majority of real-world Android distribution, and everything this guide focuses on, goes through Google Play. Play Console is Google's counterpart to App Store Connect: you upload a signed app bundle, Google runs its own review (also automated-plus-human, with its own policy set — the Play Console policies), and only approved apps become publicly listed.

Both stores share the same basic shape even though their specific rules diverge (later lessons cover where they diverge — in-app purchase policy, privacy declarations, review triggers). That shared shape is the important thing to learn first:

1. **You build and sign** — the artifact must carry cryptographic proof of who made it.
2. **You submit to a review queue** — a gatekeeper you don't control inspects the artifact and its metadata (screenshots, description, privacy declarations, permissions requested).
3. **The gatekeeper approves, rejects, or asks for changes** — you cannot force approval; rejection sends you back to step 1 or step 2 with fixes.
4. **The store publishes an availability window** — the store, not you, controls who can see and download the approved build, and it can gate that rollout (see Lesson 8) or pull the app entirely at any time even after approval.
5. **Users pull the update** — nothing is pushed to a device automatically the instant it's approved; the user's device has to check the store and fetch it (App Store and Play both support optional auto-update, but it's still the device polling the store, not the store pushing to the device on your command).

Compare this to a typical web deploy pipeline, where there is no external reviewer, no signing authority outside your own CI, and no "pull" step — the server simply serves new code to the next request.

```mermaid
sequenceDiagram
    participant Dev as You (developer)
    participant Store as App Store / Play Store
    participant User as End user's device

    Dev->>Dev: Build + sign the app
    Dev->>Store: Submit build + metadata
    Store->>Store: Automated + human review
    alt Rejected
        Store-->>Dev: Rejection + reason
        Dev->>Dev: Fix and resubmit
    else Approved
        Store->>Store: Publish (possibly staged)
        User->>Store: Check for updates / open store
        Store-->>User: Deliver approved build
    end
```
**A release only reaches users after it clears a gatekeeper you don't control and the user actively pulls it — there is no direct developer-to-device push.**

Two consequences of this fall out immediately and recur through the whole guide:

- **You do not control your own release timeline.** A web deploy takes minutes and is entirely yours. A mobile release depends on a queue and a set of rules enforced by someone else, and Apple and Google do not publish, and this guide will not fabricate, specific review-time numbers — treat review duration as variable and outside your control, and plan submission timing accordingly (never submit your only build the day before a hard launch date).
- **"Deployed" and "available to all users" are different moments, and possibly different for weeks.** Because users pull updates rather than receive a push, and because stores support staged rollouts, an approved build can sit at 1% adoption for days while old versions are still what most users are running. This is why mobile teams need both release channels for pre-production testing (Lesson 3) and staged rollout tooling for production (Lesson 8) — the web's all-at-once deploy model doesn't map onto a pull-based, gatekept distribution channel.

> **Common misconception:** "I approved/merged the release, so it's live." On mobile, approval by the store is necessary but not sufficient — the build then has to propagate through the store's own distribution (often staged, see Lesson 8) and then be pulled by each individual device. A build can be "approved" and simultaneously invisible to 95% of your users for real, deliberate reasons.

## The workflow (copy this)

This is the skeleton every later lesson fills in with mechanics (signing internals in Lesson 2, test channels in Lesson 3, and so on). At this rung, just internalize the loop shape.

1. **Build** a release artifact from your source (an `.ipa` for iOS, an `.aab`/APK for Android).
2. **Sign** it with your team's trusted identity (certificate/profile for iOS, keystore for Android) so the store and the OS can verify authorship.
3. **Attach metadata** — version/build number, screenshots, description, privacy declarations, age rating, what's-new notes — through App Store Connect or Play Console.
4. **Submit for review.** This is a deliberate, discrete action, not a side effect of building.
5. **Wait in the queue.** You cannot expedite this at will (Apple does offer a limited, exception-based expedite request; Google's automated-first process behaves differently) — do not assume any guaranteed turnaround.
6. **Handle the outcome.** Approved → proceed to publish/rollout. Rejected → read the reason, fix, resubmit (this loop can repeat multiple times; budget for it).
7. **Publish**, optionally staged rather than to 100% of users at once.
8. **Users pull the update** on their own schedule, unless you enforce a minimum version (Lesson 9) to force the issue.

```mermaid
flowchart TD
    A[Build signed artifact] --> B[Attach store metadata]
    B --> C[Submit for review]
    C --> D{Review outcome}
    D -->|Rejected| E[Fix issue]
    E --> C
    D -->|Approved| F[Publish release]
    F --> G[Users pull update from store]
```
**Every mobile release is a loop that can bounce back to "fix and resubmit" before it ever reaches a single user.**

## Produce the artifact

Do this now, without writing any code, to make the gatekeeper model concrete:

Pick a real app you use daily (something with a store listing, not an internal tool). Open its App Store or Play Store listing page on a phone or via the web version of the store. Find and write down, in your own notes:

1. The **current version number** shown (e.g., "4.32.1").
2. The **"what's new" / release notes** for the latest update — this is exactly the metadata a developer had to submit alongside the binary.
3. Whether the listing shows any signal of a **staged or partial rollout** in progress (some apps show this; most don't surface it publicly, so "no visible signal" is a valid, common answer — don't force a finding).
4. One **permission or capability disclosure** on the listing page (Play shows a data-safety section; App Store shows a privacy "nutrition label" section) that you did not know the app collected or requested.

Then write two sentences: (a) what would have to happen for this developer to get *this specific version* in front of you, starting from "they finished coding it," and (b) one thing about that path that would be impossible or nonsensical for a website to have.

This exercise makes the review-and-pull model tangible before Lesson 2 hands you the cryptographic mechanics behind step 1 (signing) and Lesson 3 hands you the pre-production channels that exist precisely because you can't just push a change and see it live in five minutes.

## Pitfalls

- **Assuming "submitted" means "live."** Submission starts a review; it doesn't publish anything. Communicating a ship date to stakeholders as if submission were the finish line is a recurring source of missed launch dates.
- **Assuming rejection is rare or the queue is fast.** Treat every submission as capable of bouncing back with required changes, and never schedule a launch with zero buffer between "planned submission" and "hard deadline." Do not treat any specific number of days as a guarantee — the stores do not commit to fixed turnaround times, and this guide will not invent one.
- **Confusing "approved" with "everyone has it."** Especially once staged rollouts (Lesson 8) are involved, approval and full availability are different events, sometimes separated by a long window you control.
- **Forgetting that users must act (or have auto-update on) to receive the release.** Even with 100% rollout live, a meaningful fraction of your install base can sit on old versions for a long time simply because their device hasn't checked the store yet, or auto-update is off. This is exactly why forced-update gating exists as a tool (Lesson 9) — you cannot assume a "shipped" security fix has actually reached the field.
- **Treating the two stores as interchangeable.** Apple and Google both gatekeep, but their review emphasis, policy language, and tooling differ enough that later lessons dedicate distinct explanations to each — don't assume a workflow, a rule, or a signing concept transfers directly from one store to the other without checking.

## Terms used

- **App Store Review Guidelines** — Apple's published rulebook that human and automated reviewers check submissions against.
- **App Store Connect** — Apple's portal for uploading builds, entering metadata, and managing submissions.
- **Play Console** — Google's counterpart portal for Android app management, uploads, and metadata.
- **Signed build** — an app package cryptographically signed to prove which developer/organization produced it (mechanics covered in Lesson 2).
- **Staged rollout / phased release** — publishing an approved build to a growing percentage of users over time rather than to everyone at once (covered fully in Lesson 8).
- **Sideloading** — installing an app outside the official store (APK install on Android, or narrow enterprise/alternative-marketplace paths on iOS); the exception, not this guide's focus.
- **Pull-based distribution** — the model where the client device checks for and fetches updates, versus a server pushing changes to clients unprompted.

## Going deeper

- Apple's App Review process and guidelines: developer.apple.com — App Review section of the Apple Developer site.
- Google Play's app review and policy center: Play Console Help / Google Play Developer Policy Center.
- Skim one real developer-facing changelog or "what's new" history for an app you know well and notice how version numbers and release cadence look from the outside — this previews Lesson 4 (versioning) and Lesson 5 (review/rejection) with a concrete example already in hand.

## Check yourself

1. Name the two things that must both happen before a mobile release reaches even one user's device, beyond the store approving it.
2. Why can't a mobile developer simply "deploy" a fix the way a web team pushes a hotfix to a server?
3. Is "approved by the store" the same event as "available to 100% of users"? Why or why not?
4. What's wrong with promising a stakeholder a hard ship date with zero buffer after the planned submission date?

<details><summary>Answers</summary>

1. The store has to actually publish/propagate the approved build (which may be staged), and the individual user's device has to pull the update (or have auto-update enabled) — approval alone doesn't put it on any device.
2. Because there's a gatekeeper (the store's review process) between "code is ready" and "code reaches a device," and because distribution itself is pull-based (the device fetches from the store) rather than push-based from the developer's infrastructure. There is no equivalent of restarting your own server and having every client see it instantly.
3. No. Approval lets the store begin making the build available, but staged rollout can limit exposure to a fraction of users for a period, and even at 100% availability, individual users still have to pull the update themselves.
4. Review outcomes aren't guaranteed or scheduled by the developer — a rejection requires a fix-and-resubmit loop that consumes unknown time, so a zero-buffer plan has no slack to absorb even one rejection cycle.

</details>

## TL;DR

- Mobile release = submit a signed build to a store; the store reviews and gatekeeps; users pull the result. It is not a developer-controlled push like a web deploy.
- The two dominant gatekeepers are Apple's App Store (App Review, App Store Connect) and Google Play (Play Console, its own policy review) — similar shape, different specific rules covered in later lessons.
- The core loop: build → sign → attach metadata → submit → review → (rejected: fix and resubmit) → approved → publish (possibly staged) → users pull.
- "Approved" is not "available to everyone" — staged rollouts and pull-based device updates both create real gaps between approval and full reach.
- Never assume a fixed review turnaround time; always build buffer into launch plans for at least one rejection cycle.
- Sideloading/alternative distribution exists but is the exception this guide sets aside in favor of the dominant store-mediated path.
