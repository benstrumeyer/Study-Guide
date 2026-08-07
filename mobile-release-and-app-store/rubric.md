---
title: "Mobile Release & App Store — Rate Yourself 1-10"
tags: [mobile, app-store, google-play, release, rubric, self-assessment]
---

# Mobile Release & App Store — Rate Yourself 1-10

Be honest. Place yourself at the highest level where *every* descriptor is true without looking anything up. This guide covers operating a mobile app through the two app stores — signing, test channels, review, money rules, privacy declarations, staged rollout, and over-the-air updates — not building the app itself. Mobile release is judged when a bad build is already in users' hands and you can't take it back, so rate the capability you'd actually have under that pressure, not the term you've heard.

---

## Level 1 — Store Submitter
- You can explain that shipping a mobile app means submitting a signed build to a store that reviews it, not pushing code straight to users.
- You know the three things a release needs: a signed binary (an iOS IPA or an Android App Bundle), a store listing with metadata, and a developer account in good standing.
- You understand you can't instantly push a fix or yank a bad native build the way you can with a website — a review gate and installed devices sit in between.

## Level 2 — Key Keeper
- You can explain what a bundle identifier / application ID is and why it is the app's permanent identity.
- You understand code signing as proof of authorship and a tamper-seal, and can describe iOS certificates + provisioning profiles versus an Android keystore at a high level.
- You know what Play App Signing is (upload key versus app-signing key) and why losing or leaking a signing key is a serious, sometimes unrecoverable, incident.

## Level 3 — Beta Wrangler
- You can get a build onto real testers' devices via TestFlight and/or Google Play testing tracks.
- You know the difference between internal testers (fast, no review) and external or open testers (a beta review and wider exposure).
- You can name the Play testing tracks (internal, closed, open) and describe promoting a build from testing toward production.

## Level 4 — Version Keeper
- You can explain the two-number system: a human-facing marketing version and a machine-facing build number that must increase monotonically.
- You know the platform field names (`CFBundleShortVersionString` / `CFBundleVersion`; `versionName` / `versionCode`) and that the build number must strictly increase on every upload.
- You understand why the store rejects a duplicate or lower build number, and that it orders builds by build number, not by the marketing version.

## Level 5 — Review Candidate
- You can prepare a submission — the binary plus complete, honest metadata and screenshots — and submit it for review.
- You can name several common rejection causes (crashes or broken features, misleading or thin metadata, missing privacy policy, Sign in with Apple parity, placeholder content) and run the fix-and-resubmit loop.
- You understand review is a human + automated gate whose timing varies, and you don't promise stakeholders an exact approval date.

## Level 6 — Toll Collector
- You know that digital goods and subscriptions generally must transact through StoreKit / Google Play Billing and that the platform takes a commission.
- You can implement the required subscription behaviors — clear terms, restore purchases, a manage/cancel path — and validate purchases server-side.
- You understand that routing digital-goods payments around the store's billing is a high-risk policy area, and that specific carve-outs (reader apps, external-link entitlements) shift and must be checked against current rules.

## Level 7 — Label Maker
- You can complete Apple's privacy nutrition label and Google Play's Data safety form and make them match what the app actually collects.
- You know that a third-party SDK's data collection counts as yours to declare, and that App Tracking Transparency governs the tracking prompt on iOS.
- You understand the consequences of a mismatch between declared and actual data behavior (rejection, removal, loss of trust), and that a privacy policy is required.

## Level 8 — Rollout Pilot
- You can run a phased or staged rollout to production (iOS phased release, Google Play percentage staged rollout) and pause or halt it.
- You understand you cannot recall an update already installed — you can only stop the spread and roll a fix forward.
- You monitor release health tied to the version — crash-free users and sessions, ANR rate, Android vitals — and know roughly what thresholds should trigger a halt.

## Level 9 — Hotfix Slinger
- You can push an over-the-air JavaScript/asset update (CodePush / EAS Update-shaped) and explain precisely what OTA can and cannot change (interpreted code and assets, never native binary code).
- You know store policy limits OTA to changes that don't materially alter app behavior or circumvent review, and can decide when a full store submission is mandatory instead.
- You can implement a forced-update / kill-switch strategy: a minimum-supported-version gate with soft versus hard update prompts driven by remote config.

## Level 10 — Release Architect
- You design the end-to-end two-store pipeline: signing-key custody and rotation, automated build/sign/submit (fastlane / EAS-shaped), and coordinated cross-platform versioning and cadence.
- You codify release policy — staged-rollout percentages and numeric abort criteria, the OTA hotfix lane, the forced-update floor, and privacy-declaration governance as SDKs change — so the safe path is the default.
- You account for the surrounding compliance surface (export compliance, age ratings, account-deletion requirements) and treat every store rule and OTA limit as subject to change, verifying current docs before betting a launch.

---

> **Note on specifics:** App Store and Google Play review times, commission rates, monetization carve-outs, privacy-form fields, and OTA policy lines change frequently. This rubric stays qualitative on purpose — it names the patterns and obligations, not exact numbers or current exceptions. When a decision hinges on a precise figure or a specific policy clause, treat this guide as the map and the official Apple / Google docs as the territory, and verify before you rely on it.
