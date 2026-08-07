# Test Channels: TestFlight and Play Tracks
> Before a build faces the public, it climbs rings of testers — TestFlight internal/external on iOS, and internal/closed/open tracks on Play.

**Tier:** 3/10 - Beta Wrangler | **Lesson handle:** `test-channels-and-beta`

## Intuition

Think of a new build like a new hire. You don't hand a brand-new employee the keys to the building on day one — you give them a badge that opens a few doors, watch how they do, then widen access as trust builds. Mobile release channels work the same way. A signed build doesn't go from your laptop straight to a hundred million phones. It goes to a small, trusted circle first (usually you and your teammates), then to a wider ring of people who opted in to try new things (beta testers), and only after that does it get submitted for the store's own review and released to everyone.

Both Apple and Google formalized this as a ladder with named rungs, because the alternative — shipping straight to production and finding out about a crash from one-star reviews — is expensive in ways that are hard to undo. You can't un-ship a bad update once it's on someone's phone (that's Lesson 8's territory), so the entire purpose of a test channel is to catch problems while the blast radius is still small and the audience already expects rough edges.

The two platforms solve this with different shaped tools. Apple's answer is a single app called **TestFlight** with two modes: internal (your team) and external (invited public testers, up to a cap, routed through a lightweight app-review pass). Google's answer is **testing tracks** inside Play Console: internal testing, closed testing, and open testing, each a progressively wider and slower-to-set-up ring, with production as the final track. Same job, different vocabulary, different mechanics — and if you build for both platforms you have to hold both mental models at once without letting them blur together.

## What's actually happening

A build is a single signed artifact — an `.ipa` for iOS, an `.aab` (Android App Bundle) for Android — produced once from your source and then distributed to different audiences without being rebuilt. What changes between "internal testers see this" and "everyone in the world sees this" isn't the binary, it's the **distribution channel** the store uses to hand that binary to a device, plus what gating that channel does before letting testers in.

**On iOS**, every build you want testers to install must first be uploaded to App Store Connect. From there:

- **Internal testing** is capped at people who are members of your Apple Developer account team (App Store Connect users with the right role), up to a modest headcount. Builds go out to internal testers immediately after processing — no App Review step. This is the fastest loop: build, upload, install, iterate.
- **External testing** is for anyone else — beta users, stakeholders, early customers — up to a much larger cap, organized into testing groups so you can send different builds to different cohorts. The catch: the *first* build you send to external testers goes through a **Beta App Review**, a lighter-weight pass than full App Store review but still a real human/automated check that the app doesn't crash on launch and isn't obviously violating guidelines. Subsequent builds to the same external group generally don't need review again unless you change something Apple flags as significant, but Apple's own docs are the authority on exactly when review triggers — don't hardcode an assumption here.
- Testers install via the **TestFlight app**, using an email invite or a public link. Builds expire automatically after a fixed number of days from upload, which forces a cadence: you can't leave a stale beta running forever without refreshing it.

**On Android**, every build lives in Play Console as an `.aab`, and you assign it to a **track**:

- **Internal testing** is the fast lane — up to a capped list of testers (email list, no review gate) who can install within roughly minutes of a rollout. This is Google's equivalent of iOS internal TestFlight: your team, immediate feedback loop.
- **Closed testing** is for a defined, larger audience — testers you add by email list or Google Group — and importantly, running a closed test is one of the ways Google lets newer developer accounts satisfy testing requirements before their app is allowed into full production distribution. Builds on this track do pass through Play's standard app review pipeline (the same review machinery production builds use), just gated to a smaller audience.
- **Open testing** widens further: anyone with the opt-in link can join, and — distinctively — the app can show up in the Play Store's own beta listing, meaning open testing is partially *public-facing* in a way iOS's TestFlight is not (TestFlight builds never appear in App Store search).
- Each track can hold **multiple releases** and testers install through the regular **Play Store app**, not a separate beta app — they just see a "join the beta" prompt on the store listing after opting in via a link.

**The shape that both platforms share**, despite the different names, is a strictly increasing trust radius: team-only, fast, no real review → wider invited group, some review → widest opt-in group, full review pipeline → everyone. What differs is *where the store's own review sits* in that ladder. Apple pushes a lightweight review to the front of external testing. Google pushes its full review earlier, into closed testing, and treats open testing as functionally adjacent to production review-wise. Neither platform's beta review is a substitute for the real submission review your build will face when you promote it to production (Lesson 5) — beta review is a much shallower "does this even function" check.

```mermaid
flowchart TD
    A[Signed build: .ipa / .aab] --> B{Platform}
    B -->|iOS| C[Upload to App Store Connect]
    B -->|Android| D[Upload to Play Console]

    C --> E["Internal Testing<br/>team only, no review, fast"]
    E --> F["External Testing<br/>invited public, Beta App Review on first build"]
    F --> G[Submit for App Review]

    D --> H["Internal Testing<br/>team only, no review, fast"]
    H --> I["Closed Testing<br/>invited groups, goes through Play review"]
    I --> J["Open Testing<br/>public opt-in link, listed as beta"]
    J --> K[Promote to Production]

    G --> L[App Store: Production]
    K --> L2[Play Store: Production]
```

**Both stores widen the testing radius in stages, but iOS defers its review gate to external testing while Android's review gate sits earlier, at closed testing.**

> **Common misconception:** "TestFlight and Play's beta tracks skip App Review entirely, so I can use them to get around review restrictions." False on both platforms. iOS external testing triggers Beta App Review before the first build reaches outside testers, and Android closed/open tracks run through Play's standard review pipeline. Beta channels shorten the *audience*, not the *rulebook* — an app that would be rejected in production review is very likely to be rejected or pulled from a beta track too, and both stores explicitly prohibit using test tracks to distribute a finished product that circumvents normal review and monetization rules.

## The workflow (copy this)

A reasonable end-to-end loop for getting a build in front of testers on both platforms, assuming you already have signing sorted out (Lesson 2) and a build number that's higher than your last upload (Lesson 4):

1. **Build and sign** the release artifact for each platform (`.ipa` via Xcode/EAS/Fastlane, `.aab` via Gradle/EAS).
2. **Upload to the store's build pipeline** — App Store Connect (via Xcode Organizer, Transporter, or CI) for iOS; Play Console (via web upload or the Google Play Developer API / Fastlane `supply`) for Android.
3. **Wait for build processing.** iOS builds get a brief automated processing pass (virus scan, binary validation) before they're selectable for a testing group. Android builds are similarly processed before they can be assigned to a track.
4. **Assign to internal testing first.** Add your team as internal testers on both platforms. Install and smoke-test immediately — this is the cheapest place to catch a broken build before anyone outside the company sees it.
5. **Promote to the next ring** once internal testing looks clean:
   - iOS: add the build to an external testing group. If it's the first external build (or triggers Apple's review criteria), submit for Beta App Review and wait for it to clear.
   - Android: move the release to closed testing, which enters Play's review queue.
6. **Distribute the invite** — TestFlight public link or email invites; Play Console opt-in URL for closed/open testing.
7. **Collect feedback and crash data** from the beta ring (TestFlight has built-in feedback screenshots; Play testers can report via the Play Store beta feedback channel, and your own crash reporting SDK should be capturing everything regardless — see Lesson 8).
8. **Iterate**: fix, bump the build number, re-upload, re-test the same testers on the same track. You do **not** need to re-invite testers for every build — they auto-update within the track/group they already joined.
9. **Widen further if you use it**: move to Android open testing if you want a public-facing beta, or add more external TestFlight groups.
10. **Only once the beta ring is stable** do you submit the build for full production review and promote it (Lesson 5 territory) — testing tracks feed into production, they don't replace the production submission.

## Produce the artifact

Build a **two-column channel map** for your own app (or a hypothetical one) that documents, for each platform, every rung of the testing ladder with four fields: **who can join**, **how they install**, **what review gate (if any) applies**, and **how long a build stays valid there**. This is the artifact a mobile release engineer actually keeps pinned somewhere, because "which track do I put this build on" is a question that comes up every release and the answer is never memorized correctly under deadline pressure.

Minimum viable version:

| Platform | Channel | Who can join | Install method | Review gate | Notes |
|---|---|---|---|---|---|
| iOS | Internal (TestFlight) | Team members on the dev account | TestFlight app, auto-invited | None | Fast loop, use for every build first |
| iOS | External (TestFlight) | Invited/public link testers, capped | TestFlight app | Beta App Review on first build to a group | Builds expire after a fixed number of days |
| Android | Internal testing | Email list, capped | Play Store app | None | Fast loop, use for every build first |
| Android | Closed testing | Email list / Google Group | Play Store app, opt-in link | Play review pipeline | Can satisfy new-account production-access requirements |
| Android | Open testing | Anyone with opt-in link | Play Store app, opt-in link | Play review pipeline | Publicly listed as a beta on the store page |

Extend this with your own app's actual tester group names, cadence (how often you cut a beta build), and who owns promoting a build from one rung to the next. That ownership question matters more than it sounds — on a real team it's easy for a build to sit in internal testing for weeks because nobody decided it was "external-ready."

## Pitfalls

- **Confusing beta review with production review.** Clearing Beta App Review or Play's closed-testing review does not mean the same build will clear full production review — production review is a deeper pass (Lesson 5), and some issues (metadata, IAP configuration, guideline edge cases) only get caught there.
- **Assuming testers auto-update on every channel.** TestFlight testers do get automatic updates within a build's validity window, but if a build expires (iOS enforces an expiration) testers silently lose access and you may not notice until someone asks why the app disappeared.
- **Forgetting the internal ring exists.** Some teams push straight to external/closed testing to "save time," skipping the team-only smoke test — which means the first people to catch an obvious crash are unpaid beta testers instead of the person who wrote the bug.
- **Using open testing (or a public TestFlight link) as a soft-launch marketing stunt without a plan to graduate it.** An open beta that runs indefinitely with no path to production starts to look, to the platform and to users, like an abandoned or shadow app.
- **Mixing up "closed" and "internal" on Android.** They sound similar but are structurally different: internal has no review gate and a small cap; closed does go through review and can be much larger. Assuming closed testing is review-free (because it "feels" like internal) leads to surprise delays.
- **Not tracking which build number is on which track.** With build numbers bumping across internal, external, closed, and open simultaneously, it's easy to lose track of which artifact a given tester is actually running, especially when debugging a bug report that mentions a version that's not the one you think shipped.
- **Treating beta tester feedback as representative of the general public.** Beta testers self-select for tolerance of bugs and often skew toward power users — a smooth beta is a good sign, not a guarantee.

## Terms used

- **TestFlight** — Apple's dedicated app and service for distributing pre-release builds to internal and external testers.
- **Internal testing (iOS)** — TestFlight tier limited to members of your Apple Developer account team; no Beta App Review required.
- **External testing (iOS)** — TestFlight tier for invited or link-based public testers, organized into groups, gated by Beta App Review on the first build to a group.
- **Beta App Review** — Apple's lighter-weight review pass that a build must clear before it reaches external TestFlight testers.
- **Testing track (Android)** — Play Console's mechanism for assigning a build to internal, closed, open, or production distribution.
- **Internal testing (Android)** — Play track for a capped list of testers, fastest to roll out, no review gate.
- **Closed testing (Android)** — Play track for invited groups, larger cap than internal, gated by Play's standard review pipeline.
- **Open testing (Android)** — Play track anyone with the opt-in link can join; publicly listed as a beta on the Play Store page.
- **App Store Connect** — Apple's web portal for managing builds, TestFlight, and App Store submissions.
- **Play Console** — Google's web portal for managing builds, testing tracks, and Play Store submissions.
- **.ipa / .aab** — the signed build artifact formats for iOS and Android respectively.
- **Opt-in link** — a URL that lets a tester join a Play testing track (closed or open) without being individually added by email.

## Going deeper

- Apple's App Store Connect Help documentation on TestFlight (testflight sections covering internal vs external testing, Beta App Review, and build expiration) is the authoritative source for current caps and expiration windows — these numbers are the kind of detail Apple changes over time, so check current docs rather than trusting a fixed figure.
- Google's Play Console Help documentation on "Set up your app for testing" covers the internal/closed/open track distinctions, including the specific requirement that newer developer accounts run a closed test with a minimum tester count before gaining full production access — a policy detail worth reading directly rather than paraphrasing from memory.
- Both platforms' docs are the ground truth for exact tester caps, build expiration windows, and review-trigger conditions; those specifics shift, so treat anything you read here as directional and verify against current Apple/Google documentation before relying on a number in a real release plan.

## Check yourself

1. Why does neither platform let a build skip straight from your machine to production without passing through at least an internal testing ring?
2. What's the key structural difference between iOS's TestFlight (internal/external) and Android's tracks (internal/closed/open) in terms of *how many* rungs there are and *where* the review gate sits?
3. A teammate says "we don't need App Review for our closed Android beta since it's not production." Is that accurate? Why or why not?
4. Why might an unpaid Android open beta or a public TestFlight link that runs for months with no path to production be a problem, even if it doesn't crash?
5. Your external TestFlight testers report the app "disappeared" after a few weeks. What's the most likely explanation?

<details><summary>Answers</summary>

1. Because a store's own review process and your own visibility into bugs both work better on a small audience first — internal testing catches obvious breakage before it reaches invited testers or the public, and neither store lets you bypass the store's build-upload/processing pipeline even for the earliest tester.
2. iOS has two rungs (internal, external) with the review gate (Beta App Review) sitting at the start of external. Android has three rungs (internal, closed, open) with the review gate sitting earlier, at the start of closed — meaning Android's "middle" tier already carries real review weight where iOS's middle tier does not.
3. Not accurate. Play's closed testing track does go through Play's standard review pipeline — only internal testing skips review. "Not production" doesn't mean "not reviewed" on Android.
4. Both stores expect test channels to be a step toward production release, not a permanent distribution channel — an indefinitely running public beta can look like an abandoned or shadow app, and it sidesteps the scrutiny and commitments (like proper store listing, pricing, and IAP review) that come with an actual production release.
5. TestFlight builds expire automatically after a fixed number of days from upload; if no newer build was pushed to that group before expiration, testers lose access to the app until a fresh build is uploaded.

</details>

## TL;DR

- A signed build doesn't go straight to production — it climbs a widening ring of testers first: team-only, then invited, then (optionally) public opt-in.
- iOS: TestFlight has two tiers — **internal** (team, no review, fast) and **external** (invited/public, gated by **Beta App Review** on the first build to a group).
- Android: Play Console has three tracks — **internal** (no review), **closed** (goes through Play's review pipeline, can satisfy new-account requirements), and **open** (public opt-in, listed as a beta on the store page).
- Beta review on either platform is a shallower check than full production review — clearing it is not a guarantee of clearing submission review later.
- TestFlight builds expire after a fixed window; Play track releases don't have that same hard expiration but still need active promotion.
- Always run internal testing first on both platforms — it's free, fast, and catches the obvious breakage before outside testers do.
- Track which build number lives on which channel; it's the detail that causes the most confused bug reports.
- Test channels feed into production submission — they are a step in the pipeline, not a substitute for it.
