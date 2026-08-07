# Versioning and Build Numbers
> Every app carries two numbers with two different jobs — a marketing version humans read, and a build number machines compare — and mixing up their rules is one of the most common ways to get an upload rejected before review even starts.

**Tier:** 4/10 - Version Keeper | **Lesson handle:** `versioning-and-build-numbers`

## Intuition

Think about how you'd label boxes if you were shipping the same product to a warehouse over and over. You'd want a friendly label for the loading dock worker — "Spring Batch," "v2.3" — and a strict, always-increasing serial number stamped on the side so the warehouse's inventory system never confuses an old box for a new one, even if two boxes happen to share the friendly label.

That's exactly the split mobile platforms force on you. The **marketing version** (also called the version name or `CFBundleShortVersionString` on iOS, `versionName` on Android) is the human-facing label — the thing you put in release notes, the thing users see in the App Store or Play Store listing, the thing that follows whatever numbering scheme your team likes (semantic versioning, date-based, or just vibes). It does not have to always go up in any mathematically strict sense from the store's point of view, though good practice keeps it monotonic too.

The **build number** (`CFBundleVersion` on iOS, `versionCode` on Android) is the strict one. It's an integer (or integer-like string) that the store's ingestion pipeline uses to answer one narrow question: "is this upload newer than the last one?" It must climb — every single upload, even an internal TestFlight build that never reaches a real user, even a build you immediately throw away, consumes a build number that can never be reused for that version (iOS) or ever again for that app (Android, per architecture/track scoping caveats below).

The bug this lesson exists to prevent: a developer bumps the marketing version for a new release ("2.4.0") but forgets to bump the build number, or resets it, or two team members cut builds off different branches with the same build number. The store's upload tool rejects the binary outright — not a review rejection, an ingestion rejection, often before a human ever looks at your app.

## What's actually happening

Both stores need a deterministic ordering of every binary you've ever uploaded for a given app, because they use it for real mechanical purposes:

- **Upload validation.** When you submit a build, the store checks whether its build number is strictly greater than every build number previously uploaded (scoped as described below). If not, the upload is rejected at the transport layer.
- **Update detection on device.** When a user's phone checks "is there a newer version of this app," it's comparing build numbers under the hood, not marketing strings. This is what lets two different marketing versions with sloppy naming still resolve correctly — the build number is the tiebreaker of record.
- **TestFlight and Play testing track ordering.** Every beta build, not just production releases, occupies a slot in this same monotonic sequence (iOS) or a scoped sequence per track (Android), so testers always get pointed at the newest thing.

**iOS specifics.** `CFBundleShortVersionString` is your marketing version — a dotted string, commonly three components (major.minor.patch), though Apple's tooling is lenient about format. `CFBundleVersion` is the build number and must be unique among all builds *ever uploaded for that marketing version* in App Store Connect — practically, teams treat it as globally monotonic for the whole app to avoid tracking per-version counters. It's typically an incrementing integer, though Apple technically allows a limited dotted format too. Xcode Cloud, Fastlane, and CI pipelines commonly auto-increment this from the latest build number already in App Store Connect, which is the safest source of truth because it accounts for builds uploaded from other machines or by teammates.

**Android specifics.** `versionName` is the free-form marketing string shown to users. `versionCode` is a positive integer that must be strictly greater than the versionCode of every APK/AAB previously published for that app — and critically, Google Play's rule is scoped per **package name**, and with the introduction of multiple APK support and Android App Bundles targeting different device configurations, the practical rule teams follow is "always increase versionCode, never reuse it, treat it as a single global counter for the app." Play Console will flat-out reject an upload whose versionCode isn't higher than what's already live or in any active track.

**Why "monotonic" is the whole lesson.** Both platforms are solving the same distributed-systems problem: many people (or many CI runners) may cut builds concurrently, testers and production users may be on a mix of versions, and the store needs a total order it can trust without re-deriving it from timestamps or trusting the marketing string. An integer that only ever goes up is the simplest mechanism that guarantees this, which is exactly why both platforms independently converged on it.

```mermaid
flowchart TD
    A["New build produced"] --> B{"Build number strictly greater\nthan every prior upload\nfor this app?"}
    B -- "No" --> C["Upload rejected at ingestion\n(before human review)"]
    B -- "Yes" --> D{"Marketing version format valid\nfor this platform?"}
    D -- "No" --> C
    D -- "Yes" --> E["Upload accepted,\nenters TestFlight / Play track\nor review queue"]
```
**Takeaway: build-number ordering is checked before anything else — a bad build number never even reaches human review.**

> **Common misconception:** "I can just reset my build number to 1 when I start a new marketing version, like `2.3.0` build `1`, `2.4.0` build `1`." iOS actually does scope build-number uniqueness to a given marketing version string in principle, but nearly every real-world CI setup and Google Play unconditionally do not allow this — Play requires versionCode to be strictly greater than *anything ever shipped for that app*, full stop, no resets. Treating build number as a single ever-increasing counter for the whole app's lifetime, across every marketing version, is the only strategy that works safely on both stores at once.

## The workflow (copy this)

1. **Pick a marketing-version scheme once, up front.** Semantic versioning (`MAJOR.MINOR.PATCH`) is the common default — bump patch for bug fixes, minor for backward-compatible features, major for breaking changes or big relaunches. Write the rule down somewhere your team will actually see it (README, CI config comment) so nobody freelances.
2. **Make the build number derive from something automatic, not memory.** Common sources: a CI run counter, the count of commits on the release branch, or — safest — a query against the store's own record of the last build number uploaded for this app, incremented by one. Never hand-type it for a real release.
3. **Bump build number on every single upload**, including internal test builds, TestFlight builds nobody will see, and re-uploads after a rejected build. Every attempt burns a number; that's fine, numbers are free.
4. **Bump marketing version only when you mean to communicate a new release** to users/testers — it's the label in release notes, changelogs, and the store listing, so treat it as a communication decision, not a build-plumbing decision.
5. **Keep both numbers in one place your build tooling reads from** — a single config file, an environment variable set by CI, or a plist/gradle property — never hardcode them separately in multiple project files where they can drift out of sync.
6. **Validate before upload.** Have your CI step fail loudly (not silently fall through to the store's own rejection) if the computed build number isn't greater than the last known one — catching this locally is faster than waiting on an upload round-trip.
7. **Coordinate across branches/teammates.** If two people can cut release builds independently, the "query the store for the last build number" approach in step 2 is what prevents collisions; a static counter in a checked-in file will eventually collide when two branches diverge.

## Produce the artifact

Sketch your own versioning policy as a short doc your team could actually use. Fill in:

- **Marketing version scheme:** (e.g., semver `MAJOR.MINOR.PATCH`) — what triggers each bump?
- **Build number source of truth:** where does the next build number come from — CI counter, commit count, queried from the store, something else?
- **Where both live in the repo:** one file/variable, or duplicated across iOS and Android project config? If duplicated, how do you keep them in sync?
- **What happens on a rejected upload:** do you re-use the failed build number (no — it's burned) or increment past it?
- **What happens with two people cutting release branches simultaneously:** does your build-number source handle that without a collision?

A five-line version of this, committed next to your CI config, is enough — the point is forcing yourself to name the source of truth instead of leaving it as "whatever Xcode/Gradle happened to have last time."

## Pitfalls

- **Resetting the build number for a new marketing version.** Works occasionally on iOS in isolation, breaks on Android every time, and breaks on iOS too if App Store Connect's history for the app conflates versions in your workflow. Just never reset it.
- **Hand-editing build numbers before a rush release.** The classic way two people upload builds with the same number from different machines within the same hour.
- **Confusing the two numbers in release notes or support conversations.** Users and support staff should generally only ever see the marketing version; the build number is an internal/ops concept. Surfacing it to users (e.g., in an "About" screen) is fine, but don't let it leak into version-bump *decisions* meant for users.
- **Treating marketing version as machine-comparable.** Don't write logic (e.g., a forced-update check) that parses and compares marketing version strings if you can instead compare build numbers or a dedicated server-side minimum-version flag — marketing strings are for humans and their format isn't as rigidly enforced as build numbers.
- **Forgetting that TestFlight/testing-track builds consume the same counter.** Teams sometimes budget build numbers as if only production releases count, then get a same-day surprise when a test build already claimed the number they planned to ship with.
- **Android App Bundle multi-artifact confusion.** When a single upload produces multiple APKs for different device configs, all of them share one versionCode from the AAB — but if your build system generates multiple separate outputs, make sure they're not silently assigning divergent versionCodes.
- **Assuming version bump alone triggers a store update prompt.** What actually drives "update available" UI on a user's device is the build number comparison described above, not the marketing string — if you only bump marketing version and leave build number unchanged, the store will reject the upload before this even becomes a live concern, but it's worth internalizing which number is doing the real work.

## Terms used

- **Marketing version** — human-facing version label (iOS: `CFBundleShortVersionString`; Android: `versionName`); free-form, meant for release notes and store listings.
- **Build number** — machine-facing integer used for strict ordering of uploads (iOS: `CFBundleVersion`; Android: `versionCode`); must always increase, never reused.
- **Semantic versioning (semver)** — a `MAJOR.MINOR.PATCH` convention where each segment signals a category of change; one common (not mandatory) choice for marketing version.
- **Monotonic** — a sequence that only ever increases (or only ever decreases); build numbers must be monotonically increasing across all uploads for an app.
- **Ingestion rejection** — a store rejecting an uploaded binary at the transport/validation layer (e.g., bad build number, malformed bundle) before any human or automated content review occurs — distinct from a review rejection covered in Lesson 5.
- **Android App Bundle (AAB)** — Google Play's publishing format that can generate multiple device-specific APKs from one upload, sharing a single versionCode.

## Going deeper

- Apple's App Store Connect / Xcode documentation on `CFBundleShortVersionString` and `CFBundleVersion` describes the exact formatting rules and uniqueness scoping for build numbers within a version.
- Google's Android developer documentation on app versioning (`versionCode` / `versionName` in the app's build configuration) covers the versionCode integer constraints and how it interacts with App Bundles and multiple APK support.
- Fastlane's version-bumping actions (`increment_build_number`, `increment_version_number` and Android equivalents) are worth skimming even if you don't adopt Fastlane — they encode the "query the store for the last build number" pattern that avoids collisions across machines and teammates, which is the safest general approach.

## Check yourself

1. What are the two numbers every app upload carries, and which one does the store actually use to decide whether an upload is "newer"?
2. Why does resetting the build number back to 1 when starting a new marketing version cause problems, especially on Android?
3. If two teammates independently cut release builds from different branches on the same day, what's the safest way to guarantee their build numbers don't collide?
4. Does a TestFlight-only build that no external tester ever installs still consume a build number? Why does that matter for planning a release?
5. Why is it risky to write forced-update logic that compares marketing version strings instead of build numbers?

<details><summary>Answers</summary>

1. Marketing version (human-facing label, e.g. semver string) and build number (machine-facing integer). The store compares **build numbers** to determine upload recency — not marketing version strings.
2. Google Play requires each app's versionCode to be strictly greater than every versionCode ever published for that app, with no per-marketing-version reset allowed — so resetting to 1 for a new marketing version will be rejected outright on Android, and is unsafe practice on iOS too.
3. Derive the next build number by querying the store (or a shared CI service) for the highest build number already uploaded for the app and incrementing from there, rather than relying on a static counter checked into the repo that both branches could independently increment to the same value.
4. Yes — every upload, including internal/TestFlight-only builds, consumes a build number from the same monotonic sequence. Teams that don't account for test-build consumption can be surprised when a planned production build number turns out to already be taken.
5. Marketing version strings are free-form and not as strictly validated or ordered by the platform, so parsing/comparing them yourself is fragile (inconsistent formats, non-numeric segments); build numbers are the platform-enforced, strictly ordered value, making them (or a dedicated server-side minimum-version flag) the more reliable basis for comparison logic.

</details>

## TL;DR

- Marketing version = human label (semver-style, free-form); build number = machine-ordered integer — they serve different purposes and different audiences.
- Build number must be strictly greater than every prior upload for the app, on both iOS and Android — treat it as one ever-increasing counter for the app's whole lifetime, never per-version.
- Every upload burns a build number, including internal/TestFlight/test-track builds that no real user ever sees.
- Bad build numbers get rejected at ingestion, before any human or automated review — this is a distinct failure mode from Lesson 5's review rejections.
- Derive build numbers from an automatic, shared source of truth (CI counter querying the store, or commit count) rather than hand-typing or a static repo counter, to avoid collisions across teammates/branches.
- Don't use marketing version strings for machine comparisons (e.g., forced-update checks) — use build numbers or a dedicated version-gate value instead.
