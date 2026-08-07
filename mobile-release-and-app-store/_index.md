# Mobile Release & App Store

> Shipping and operating mobile apps.

A 10-rung ladder from beginner to mastery.

- [Rate yourself](./rubric.md)
- [The route up (concepts)](./concepts.md)
- [Dictionary](./dictionary.md)
- [High-level lesson (mobile mini-course)](./high-level-lesson.md)

## Lessons

| # | Lesson | What you get |
|---|--------|--------------|
| 1 | [Shipping Through a Gatekeeper](./lessons/L01-store-mediated-distribution.md) | Mobile release means submitting a signed build to a store that reviews it and users pull through — not deploying straight to users like the web. |
| 2 | [App Identity and Code Signing](./lessons/L02-app-identity-and-signing.md) | Bundle IDs give an app permanent identity and code signing proves authorship; iOS certificates/profiles and Android keystores/Play App Signing make a build the store will trust. |
| 3 | [Test Channels: TestFlight and Play Tracks](./lessons/L03-test-channels-and-beta.md) | Graduate a build through rings of testers — TestFlight internal vs external, and Play internal/closed/open tracks — before it faces production. |
| 4 | [Versioning and Build Numbers](./lessons/L04-versioning-and-build-numbers.md) | Every app tracks a human-facing marketing version and a machine-facing build number that must climb monotonically, and confusing them breaks uploads. |
| 5 | [App Review and Why Apps Get Rejected](./lessons/L05-app-review-and-rejections.md) | Review is a human-plus-automated gate against a long rulebook; the fastest rejections are crashes, broken features, and misleading metadata, and rejection is a fix-and-resubmit loop. |
| 6 | [In-App Purchases and Subscriptions](./lessons/L06-iap-and-subscriptions.md) | Digital goods generally must transact through StoreKit/Play Billing at a commission, with required subscription behaviors and shifting carve-outs that are a top rejection surface. |
| 7 | [Privacy Labels and Data-Safety Forms](./lessons/L07-privacy-labels-and-data-safety.md) | Both stores require self-declared data labels that must match actual runtime behavior including third-party SDKs, plus App Tracking Transparency on iOS. |
| 8 | [Staged Rollout and Release Health](./lessons/L08-staged-rollout-and-release-health.md) | Production release is a valve you open gradually while watching crash-free and ANR metrics; you can halt the spread but never recall an update already installed, so recovery is roll-forward. |
| 9 | [Over-the-Air and Forced Updates](./lessons/L09-ota-updates-and-forced-updates.md) | OTA can re-paint the JS/asset layer without a store round-trip but never native code and never to circumvent review; forced-update gates block dangerous old versions. |
| 10 | [Two-Store Release Architecture](./lessons/L10-two-store-release-architecture.md) | Design one pipeline that safely feeds two moving gatekeepers — key custody, automated build/sign/submit, staged-rollout and forced-update policy, privacy governance — assuming every rule has already changed. |
