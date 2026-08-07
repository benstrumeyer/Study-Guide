# Mobile Release & App Store — Dictionary

**age rating** — A required declaration (App Store: age rating questionnaire; Google Play: content rating via IARC questionnaire) categorizing the app's suitable audience based on content like violence, gambling, or mature themes.

**account deletion requirement** — Apple and Google policy that if your app lets users create an account, it must also offer a way to delete that account and associated data from within the app, not just by contacting support.

**Android App Bundle (AAB)** — The publishing format Google Play requires for new Android apps. Instead of one APK with everything, you upload an AAB and Google Play generates optimized APKs for each device configuration at download time.

**Android vitals** — A set of core quality metrics (crash rate, ANR rate, battery/wakelock issues, render performance) that Google Play Console tracks for your app and uses to affect store visibility if they're poor.

**ANR rate** — "Application Not Responding" rate: the percentage of users who hit a frozen/unresponsive-UI dialog on Android, usually from work blocking the main thread. Tracked as a release-health metric.

**APK** — Android Package: the installable file format for Android apps. Used for direct installs, sideloading, and as the actual format devices run (AABs get turned into device-specific APKs by Google Play).

**App Store Connect** — Apple's web portal for managing iOS/macOS apps: uploading builds, filling out metadata, managing TestFlight, submitting for review, and viewing sales/analytics.

**App Store Review Guidelines** — Apple's rulebook that every iOS app submission is checked against (safety, performance, business, design, legal). Violations cause rejection.

**App Tracking Transparency (ATT)** — Apple's framework requiring apps to show a system prompt asking permission before tracking a user's activity across other companies' apps/websites (e.g., for ad targeting).

**application ID** — Android's unique identifier for an app (e.g., `com.company.app`), set in the build config; it's what Google Play uses to identify the app and must stay constant across updates.

**app signing key** — Under Google Play App Signing, the key Google itself holds and uses to sign the final app for distribution to users; kept separate from and more protected than the developer's upload key, so a lost upload key doesn't lose control of the app.

**auto-renewing subscription** — An in-app purchase type that bills the user repeatedly on a recurring interval until canceled, handled through StoreKit or Google Play Billing rather than custom payment code.

**beta review** — Apple's lightweight review step for TestFlight builds shared with external (non-internal) testers, separate from and faster than full App Store review.

**build number** — A version identifier that must increase with every single build/upload you submit, even if the user-facing marketing version doesn't change. Distinguishes uploads that share the same marketing version.

**bundle identifier** — Apple's unique string identifying an app (e.g., `com.company.app`), used across Xcode, App Store Connect, provisioning profiles, and code signing to tie everything to one app record.

**CFBundleShortVersionString** — The iOS Info.plist key holding the user-facing marketing version (e.g., "2.3.1"), shown on the App Store and in Settings.

**CFBundleVersion** — The iOS Info.plist key holding the build number, which must be unique/incrementing across submitted builds even when CFBundleShortVersionString stays the same.

**CodePush** — Microsoft's (now deprecated/App Center) over-the-air update service for React Native and Cordova apps, letting JS/asset changes ship directly to users without an app store review.

**closed testing track** — A Google Play testing track where you distribute to a specific list of testers (via email list or Google Group) before any public release.

**code signing** — Cryptographically signing an app binary with a certificate/key so the OS and store can verify who built it and that it hasn't been tampered with since. Required by both Apple and Google before install or publish.

**consumable** — An in-app purchase that's used up and can be bought again (e.g., in-game currency), as opposed to a one-time permanent unlock.

**crash-free users** — A release-health metric: the percentage of active users who did not experience a crash in a given period. A primary signal for whether a rollout is safe to continue.

**Crashlytics** — Firebase's crash reporting SDK/service that collects crash logs from production apps and surfaces them for triage, commonly used to monitor release health after a rollout.

**data safety form** — Google Play's required disclosure (in Play Console) describing what user data your app collects, how it's used, and whether it's shared — shown to users on the store listing.

**distribution certificate** — Apple's certificate (tied to your developer account) used to sign an app for distribution (App Store or Ad Hoc), as opposed to a development certificate used for local testing.

**EAS Update** — Expo's over-the-air update service for React Native apps, letting you push JS/asset changes to users without a full app store review cycle.

**entitlements** — A property list of specific capabilities an iOS app is granted (push notifications, Sign in with Apple, App Groups, etc.), declared in the app and matched against the provisioning profile.

**expedited review** — A request Apple allows developers to make to fast-track App Store review outside the normal queue, typically reserved for critical bug fixes or time-sensitive releases, and not guaranteed.

**export compliance** — Apple's (and to a lesser extent Google's) requirement that you declare whether your app uses encryption, since exporting encryption-capable software is regulated by U.S. law; answered during submission.

**external-link entitlement** — An Apple entitlement (part of recent App Store changes, notably for reader apps and some regions) permitting an app to link out to an external website for purchases instead of using in-app purchase exclusively.

**fastlane** — An open-source command-line toolset that automates common mobile release tasks: code signing, screenshots, build uploads, and submission to App Store Connect / Google Play Console.

**forced update** — A mechanism where the app blocks usage and requires the user to update to a newer version before continuing, usually triggered by a minimum-supported-version check against a remote config value.

**Google Play Billing** — Google's required payment API for selling digital goods/subscriptions inside Android apps distributed via Google Play.

**Google Play Console** — Google's web portal for managing Android apps: uploading AABs/APKs, managing testing tracks, staged rollouts, store listing, and policy compliance.

**Google Play policy** — Google Play's set of rules (content, privacy, permissions, monetization, etc.) that submitted apps must comply with; violations can cause rejection or removal.

**halt rollout** — The action of pausing a staged/phased rollout on either store so no further users receive the new version, typically done in response to crash spikes or bad metrics.

**in-app purchase** — A purchase made from within a mobile app for digital content or services, routed through the platform's payment system (StoreKit on iOS, Google Play Billing on Android) per store policy.

**internal testing track** — A Google Play testing track for a small, fast-iterating group of internal testers (e.g., your team), with minimal review delay, used before wider testing tracks.

**IPA** — iOS App Store Package: the compiled, signed binary format for iOS apps, analogous to Android's APK, uploaded to App Store Connect for TestFlight or release.

**keystore** — A file (Java KeyStore/PKCS12) holding the cryptographic key(s) used to sign an Android app; historically the developer's own upload key and/or the app signing key were stored here.

**kill switch** — A remote-config-driven mechanism to disable a specific feature (or the whole app) in production without shipping a new build, used to contain a bad release quickly.

**marketing version** — The human-readable version number shown to users (e.g., "3.2.0"), as opposed to the internal build number used to distinguish individual uploads.

**metadata rejection** — An App Store rejection based on the listing content (screenshots, description, keywords, age rating, etc.) rather than the binary itself, often faster to fix and resubmit than a binary rejection.

**minimum supported version** — The oldest app version the backend/service will still allow to function; clients below it are typically shown a forced update prompt.

**non-consumable** — An in-app purchase that's bought once and unlocks something permanently (e.g., remove ads), as opposed to a consumable that's used up and repurchased.

**open testing track** — A Google Play testing track open to anyone who opts in via a public link, used for broader beta testing before general availability.

**over-the-air update** — Pushing updated app code/assets to users' devices without going through the app store's binary review process, typically limited to JS/asset changes in frameworks like React Native (see CodePush, EAS Update).

**permission purpose string** — A user-facing explanation string (e.g., iOS `NSCameraUsageDescription`) required alongside a runtime permission request, telling the user why the app needs that permission.

**phased release** — Apple's term for gradually rolling out an App Store update to a percentage of users over about a week, automatically increasing exposure if no issues arise.

**Play App Signing** — Google's service where Google holds and manages the actual app signing key for your app, while you sign uploads with a separate upload key; protects against key loss and lets Google re-sign optimized APKs.

**platform commission** — The percentage cut (historically up to 30%, often 15% for smaller developers/subscriptions) that Apple or Google takes from in-app purchase revenue.

**privacy nutrition label** — Apple's App Store Connect data-collection disclosure shown on an app's store page, summarizing what data types are collected and how they're used/linked to the user.

**privacy policy** — A required, publicly accessible document describing how an app collects, uses, and shares user data; both Apple and Google require a link to one for most apps.

**provisioning profile** — An Apple file that ties together a bundle identifier, a signing certificate, and allowed entitlements/devices, authorizing a specific app build to run on specific devices or be distributed.

**reader app exception** — Apple's carve-out allowing certain content-consumption apps (e.g., streaming media, news) to let users access previously purchased content/subscriptions bought outside the app, without requiring in-app purchase for that content.

**receipt validation** — The process of confirming an in-app purchase or subscription receipt is genuine and unexpired, either locally or by checking it against Apple's/Google's servers, before granting entitlements.

**release health** — An umbrella term for the post-release monitoring metrics (crash-free users, ANR rate, adoption, etc.) used to judge whether a shipped version is stable enough to continue rolling out.

**remote config** — A service that lets you change app behavior/values (feature flags, kill switches, minimum version) from a server without shipping a new build.

**restore purchases** — A required feature letting users recover previously bought non-consumable items or active subscriptions on a new device or after reinstalling, without paying again.

**roll forward** — Continuing/completing a staged or phased rollout to 100% of users after confirming the new version is healthy, the opposite action of halting it.

**Sign in with Apple** — Apple's privacy-focused authentication option; apps that offer third-party sign-in options (Google, Facebook, etc.) are generally required by App Store review to also offer Sign in with Apple.

**staged rollout** — Google Play's term (equivalent to Apple's phased release) for releasing an update to a percentage of users first, then expanding, so problems can be caught before reaching everyone.

**StoreKit** — Apple's framework for implementing in-app purchases and subscriptions on iOS.

**tester group** — A named list of testers assigned to a testing track (internal, closed, or open) on Google Play, or a TestFlight group on Apple, used to control who receives beta builds.

**TestFlight** — Apple's beta distribution service for sharing pre-release iOS builds with internal or external testers before public App Store release.

**tracking prompt** — The system-level dialog shown to the user under App Tracking Transparency, asking them to allow or deny cross-app/website tracking.

**upload key** — Under Google Play App Signing, the key you use to sign your app before uploading it; Google verifies it and re-signs the app with the separate app signing key it holds.

**versionCode** — The Android manifest field (an integer) that must increase with every release uploaded to Google Play; used internally to determine update ordering, not shown to users.

**versionName** — The Android manifest field holding the user-facing marketing version string (e.g., "1.4.2"), analogous to iOS's CFBundleShortVersionString.
