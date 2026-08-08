# Build, Release Pipeline, and App Architecture Ownership
> **You own the whole machine now**: turning a working React Native app into a repeatable, two-store release operation — signing, CI builds, store submission, staged rollouts, OTA hot-fixes, and the architecture decisions that hold it all together.

**Tier:** Master · **Lesson handle:** Produce a written, reproducible release runbook that takes a commit to both stores — environments/secrets, signing, automated build, submission, staged rollout, and an OTA update path for JS-only fixes — and dry-run it through at least one full build-and-submit cycle.

---

## Intuition

Think of a commercial airline flight. The passengers only see the cabin — the app your users download and tap. But behind that experience is an enormous ground operation: maintenance crews certifying the aircraft (signing), a tower coordinating take-off slots (the stores), a dispatcher routing fuel and crew (CI/CD), and a procedure for returning to the gate with minimal disruption when something goes wrong (OTA updates and staged rollouts).

A solo developer who "just ships from their laptop" is the equivalent of a pilot who also fuels the jet, files the flight plan by hand, and fixes the engine themselves the morning of departure. That works exactly once. As the app grows — second developer, second platform, second store, second geography — the informal process breaks in ways that are both embarrassing and expensive.

This rung is about building the ground operation so the aircraft can fly reliably without any single person in the loop. By the end you will have a written, executable runbook: a living document that any engineer on your team can follow to produce a signed binary, submit it to both stores, roll it out incrementally, and hot-fix a JS bug without waiting for the next store review cycle.

---

## What's Actually Happening

### The two-track release model

React Native apps have two release tracks that behave completely differently:

**Native binary track** — compiled iOS `.ipa` and Android `.aab`/`.apk` files, signed with platform credentials, submitted through App Store Connect and Google Play Console, reviewed by store teams, and distributed to users over hours to days. You cannot change native code, assets bundled at build time, or permissions without going through this track.

**JavaScript bundle track (OTA)** — the JS bundle that runs inside the already-installed native shell. Because the native shell is already on the user's device, you can push a new JS bundle directly, and the app loads it on next launch. No store review. Updates can reach users within minutes. The boundary of what is allowed is set by store policy (which you must verify against current docs), but the general rule is: JS-only logic, UI changes, and non-native-module fixes are fair game; adding new native permissions or native code requires a binary release.

Both tracks require distinct tooling, credentials, and mental models. Confusing them is the single most common architectural mistake at this level.

```mermaid
flowchart TD
    A["Code change"] --> B{"Does it touch native code,<br/>native modules, or permissions?"}
    B -->|Yes| C["Native binary track<br/>build, sign, submit to stores"]
    B -->|"No, JS-only"| D["JavaScript bundle track<br/>OTA push"]
    C --> E["Store review, hours to days"]
    D --> F["Live within minutes"]
```
*The same bug fix takes a completely different path depending on whether it crosses the native boundary.*

### Signing: what it is and why it cannot be skipped

Every binary that runs on iOS or Android must be cryptographically signed. The signature tells the OS and the store that the binary came from a known author and has not been tampered with since signing. The credentials involved are:

**iOS:**
- **Apple Developer Program membership** — a paid annual subscription; verify current pricing on developer.apple.com.
- **Certificates** — a `.p12` file (private key + certificate pair) that proves you are the signing identity. There are two kinds: development (for running on real devices during development) and distribution (for TestFlight and App Store).
- **Provisioning profiles** — XML files that bind a certificate to a bundle ID and, for development profiles, a specific set of device UDIDs. Distribution profiles are broader. Profiles expire and must be rotated.
- **App Store Connect API key** — a JSON or `.p8` file that lets automation (Fastlane, EAS, Xcode Cloud) authenticate to App Store Connect without a human Apple ID login.

**Android:**
- **Keystore file** — a Java KeyStore (`.jks` or `.keystore`) containing your signing key. This is generated once and must be kept forever. If you lose it, you cannot update your app on Google Play — you would have to publish a new app with a new package name and lose all your existing users.
- **Key alias, store password, key password** — three strings that unlock the keystore; all three must be in your secrets store.
- **Google Play Service Account JSON** — a service account with the right IAM permissions to upload APKs/AABs and manage releases via the Play Developer API.

Treat all of the above like passwords. They go in a secrets manager (GitHub Actions Secrets, Doppler, AWS Secrets Manager, 1Password Secrets Automation — pick one), never in source control.

### Build profiles and environments

Most apps need at least three environments: development, staging/preview, and production. Each environment needs its own:

- API base URL
- Feature flag configuration
- Analytics/crash reporting keys (so you don't pollute production dashboards with test data)
- Sometimes: a separate bundle ID or package name (so you can install staging and production side-by-side on the same device)

Expo's `app.config.js` (dynamic config), EAS Build's `eas.json` build profiles, and environment-variable injection at build time are the standard mechanism for this in the managed and bare workflows. In a bare project you can also use a combination of `.env` files and a tool like `react-native-config` or `expo-constants`. The key insight is that these values must be baked into the binary at build time for anything the native layer needs (like bundle ID, deep link schemes, or native SDK keys). JS-layer values can be swapped via OTA if needed.

### The CI/CD pipeline as the single source of truth for builds

Once a project has more than one developer, local machine builds are a liability:
- "Works on my machine" signing failures.
- Inconsistent Node, Java, or Ruby versions producing subtly different binaries.
- Secrets stored on developer laptops rather than in a controlled vault.

The answer is to make CI the only place that produces release artifacts. Local builds are fine for development, but the binary that goes to the store is always produced by CI on a clean environment, from a tagged commit, with credentials pulled from a secrets manager at build time.

Popular CI options for React Native:
- **EAS Build** (Expo Application Services) — managed build infrastructure that handles simulators, real device builds, and signing in the cloud. Works with both Expo managed and bare projects. Verify current pricing and limits at expo.dev.
- **GitHub Actions + Fastlane** — self-orchestrated but extremely flexible. You write the pipeline YAML; Fastlane lanes handle signing (via `match` for iOS) and Play Store upload.
- **Bitrise, CircleCI, or Codemagic** — hosted CI platforms with React Native templates. Codemagic in particular has strong React Native / Expo support built in.

The choice between managed (EAS) and self-hosted CI is the same Expo-vs-bare decision you made on rung 6, now applied to the build layer.

### Versioning: the two-number system

Every release involves two version numbers that serve different audiences:

- **User-visible version** (`version` in `app.json`, `CFBundleShortVersionString` on iOS, `versionName` on Android): the human-readable string shown in the stores and in Settings. Convention is semantic versioning: `1.4.2`.
- **Build number** (`buildNumber` on iOS, `versionCode` on Android): a monotonically increasing integer. The stores reject any upload whose build number is not strictly greater than the last accepted upload. This number is invisible to users but must never go backward.

A common automation pattern: store the build number in your CI environment, auto-increment it on every build, and commit it back (or store it in EAS's remote build numbering service). Never manage this by hand across two developers — collisions cause rejected uploads.

### Store submission mechanics

**iOS / App Store:**
1. Archive and export a signed `.ipa` via Xcode or EAS Build.
2. Upload to App Store Connect via Transporter, `xcrun altool`, or the App Store Connect API (the latter is preferred for automation).
3. The build appears in App Store Connect after processing (minutes to an hour).
4. Submit for review. Apple's review process is qualitative — timelines vary. Checking the current typical review time at developer.apple.com before planning a release is wise.
5. After approval, choose manual or phased release. Phased release rolls the build out to a percentage of users over roughly a week; you can pause or halt it if a critical bug surfaces.

**Android / Google Play:**
1. Build a signed `.aab` (Android App Bundle — Google's preferred format over `.apk` because it enables per-device optimization).
2. Upload to Google Play Console, or automate via the Play Developer API (Fastlane's `supply` lane or the `google-play` GitHub Action).
3. Assign to a track: internal testing (fast, no review), closed testing (alpha), open testing (beta), or production.
4. Production releases can use a staged rollout: start at a small percentage, monitor crash rate and ANR rate in Play Console's Android Vitals, then increase or halt.

### OTA updates: the fast lane

The dominant OTA solution in the React Native ecosystem is **Expo Updates** (formerly delivered via the `expo-updates` library), which can point at either Expo's EAS Update service or a self-hosted updates server. The alternative for non-Expo projects is **CodePush** (App Center), though you should verify the current support status of CodePush before committing to it, as Microsoft's roadmap has shifted.

OTA works like this:
1. You run `eas update --branch production` (or equivalent).
2. EAS bundles the JS and assets, signs the bundle manifest, and stores it on its CDN.
3. On next launch, the app's native `expo-updates` module checks the update endpoint.
4. If a compatible update is available (same runtime version / native binary version), it downloads and applies it on the following launch.
5. If the update crashes on launch, `expo-updates` automatically rolls back to the previous bundle.

The "runtime version" (or `runtimeVersion` in Expo, `binaryVersion` in CodePush) is the linchpin. It ties a JS bundle to the native binary it was built against. You must increment the runtime version whenever you ship a native change. Mismatching — sending a bundle that expects a native module that is not present — causes crashes.

```mermaid
sequenceDiagram
    participant Dev
    participant EAS as EAS Update
    participant App as expo-updates (device)
    Dev->>EAS: eas update --branch production
    EAS->>EAS: bundle JS/assets, sign manifest, store on CDN
    App->>EAS: check update endpoint on launch
    EAS-->>App: compatible update available
    App->>App: download update
    App->>App: apply on next launch
    App->>App: if crash on launch, roll back automatically
```
*The store never sees this exchange — it happens entirely between the device and EAS's CDN.*

**What OTA can fix:** JS logic bugs, UI layout problems, text copy, feature flags, non-native-module library updates.

**What OTA cannot fix (verify with current store policies):** changes that require new native permissions, new native modules, changes to the splash screen or icon baked into the native binary, anything the stores classify as delivering materially new functionality outside review.

---

## The Workflow (Copy This)

This is your release runbook skeleton. Adapt it to your stack (EAS + GitHub Actions shown as the reference implementation), then commit it to your repo as `docs/release-runbook.md`.

### Phase 0: Pre-requisites (one-time setup, not per-release)

**0.1 — Apple credentials**
```
1. Enroll in Apple Developer Program (developer.apple.com). Verify current annual cost.
2. Create an App Identifier (bundle ID) in the Apple Developer portal.
3. Generate a distribution certificate via Xcode or the portal; export as .p12 with a strong passphrase.
4. Create an App Store distribution provisioning profile bound to that certificate.
5. Create an App Store Connect API key (Users & Access → Integrations → App Store Connect API).
   Download the .p8 file — it can only be downloaded once.
6. Store in your secrets manager:
   - APPLE_P12_BASE64          (base64-encoded .p12)
   - APPLE_P12_PASSWORD
   - APPLE_PROVISIONING_PROFILE_BASE64
   - APP_STORE_CONNECT_API_KEY_ID
   - APP_STORE_CONNECT_API_KEY_ISSUER_ID
   - APP_STORE_CONNECT_API_KEY_BASE64  (base64-encoded .p8)
```

**0.2 — Android credentials**
```
1. Create a keystore (do this once, back it up immediately):
   keytool -genkey -v \
     -keystore release.keystore \
     -alias myapp \
     -keyalg RSA \
     -keysize 2048 \
     -validity 10000
2. Back up release.keystore to at least two secure offline locations.
3. Enroll in Google Play Developer program. Verify current one-time fee.
4. Create a Google Cloud service account with the Play Developer API enabled;
   grant it "Release manager" permissions in Play Console.
   Download the service account JSON.
5. Store in your secrets manager:
   - ANDROID_KEYSTORE_BASE64       (base64-encoded .keystore)
   - ANDROID_KEY_ALIAS
   - ANDROID_STORE_PASSWORD
   - ANDROID_KEY_PASSWORD
   - GOOGLE_PLAY_SERVICE_ACCOUNT_JSON
```

**0.3 — EAS project setup (if using EAS)**
```bash
npx eas-cli login
npx eas-cli init          # links repo to EAS project, writes project ID to app.json
npx eas-cli credentials   # interactive wizard to upload/generate credentials
```

**0.4 — eas.json build profiles**

```json
{
  "cli": {
    "version": ">= <check current minimum at expo.dev>"
  },
  "build": {
    "development": {
      "developmentClient": true,
      "distribution": "internal"
    },
    "preview": {
      "distribution": "internal",
      "env": {
        "APP_ENV": "staging",
        "API_BASE_URL": "https://staging-api.yourapp.com"
      }
    },
    "production": {
      "env": {
        "APP_ENV": "production",
        "API_BASE_URL": "https://api.yourapp.com"
      },
      "autoIncrement": true
    }
  },
  "submit": {
    "production": {
      "ios": {
        "appleId": "you@example.com",
        "ascAppId": "1234567890",
        "appleTeamId": "XXXXXXXXXX"
      },
      "android": {
        "serviceAccountKeyPath": "./google-play-service-account.json",
        "track": "internal"
      }
    }
  }
}
```

### Phase 1: Pre-release checklist (every release)

```
[ ] All feature work merged to main (or release branch) and passing CI.
[ ] Version string bumped in app.json / package.json.
[ ] CHANGELOG entry written.
[ ] QA sign-off on staging build (EAS preview build or internal TestFlight/closed track).
[ ] No open P0/P1 bugs.
[ ] Store listing assets up to date (screenshots, description) if this release changes visible features.
[ ] OTA runtime version reviewed — does this release add any native changes? If yes, runtimeVersion must increment.
```

### Phase 2: Tag the release

```bash
git checkout main
git pull origin main
git tag -a v1.4.2 -m "Release 1.4.2 — adds dark mode, fixes notification crash"
git push origin v1.4.2
```

Tagging triggers your CI pipeline (see Phase 3). The tag name becomes the human-readable release identifier everywhere in your dashboards.

### Phase 3: CI build pipeline (GitHub Actions example)

Create `.github/workflows/release.yml`:

```yaml
name: Release

on:
  push:
    tags:
      - 'v*'

jobs:
  build-ios:
    runs-on: ubuntu-latest   # EAS builds run on Expo's macOS fleet; the trigger can be linux
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'

      - run: npm ci

      - uses: expo/expo-github-action@v8
        with:
          eas-version: latest
          token: ${{ secrets.EXPO_TOKEN }}

      - name: Build iOS (production)
        run: eas build --platform ios --profile production --non-interactive
        env:
          EXPO_TOKEN: ${{ secrets.EXPO_TOKEN }}

  build-android:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'

      - run: npm ci

      - uses: expo/expo-github-action@v8
        with:
          eas-version: latest
          token: ${{ secrets.EXPO_TOKEN }}

      - name: Build Android (production)
        run: eas build --platform android --profile production --non-interactive
        env:
          EXPO_TOKEN: ${{ secrets.EXPO_TOKEN }}

  submit:
    needs: [build-ios, build-android]
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: expo/expo-github-action@v8
        with:
          eas-version: latest
          token: ${{ secrets.EXPO_TOKEN }}

      - name: Submit to stores
        run: eas submit --platform all --latest --non-interactive
        env:
          EXPO_TOKEN: ${{ secrets.EXPO_TOKEN }}
```

**Key design decisions in this pipeline:**
- `--non-interactive` is mandatory for CI. Any interactive prompt breaks the run.
- `--latest` in `eas submit` picks up the most recent successful build for the project — no artifact path juggling.
- Build and submit are separate jobs so a build failure doesn't run a partial submit.
- Secrets are injected from GitHub Actions Secrets, never hardcoded.

### Phase 4: Staged rollout

**iOS phased release:**
- In App Store Connect, after approval, choose "Phased Release" before clicking "Release This Version."
- The store automatically increases the rollout percentage daily over about a week.
- You can pause phased release at any time if crash rates spike.
- Once you select "Release to All Users," it is irreversible for that build.

**Android staged rollout:**
- In Play Console, under the production track, choose "Create new release" and set a rollout percentage (e.g., 10%).
- Monitor Android Vitals: crash rate, ANR rate, rating changes.
- Increase rollout manually via the console or via the Play Developer API.
- You can halt a rollout; users who already received the update keep it, but no new users get it.

```mermaid
stateDiagram-v2
    [*] --> InitialRollout: submit at low percent
    InitialRollout --> Monitoring
    Monitoring --> IncreasedRollout: metrics healthy
    Monitoring --> Halted: crash rate spikes
    IncreasedRollout --> Monitoring
    IncreasedRollout --> FullRollout: reach 100%
    Halted --> [*]
    FullRollout --> [*]
```
*A rollout is a single build in exactly one state at a time — you cannot be both "increasing" and "halted."*

**Target metrics before full rollout:**
- Crash-free sessions above your baseline (typically > 99.5% for stable apps; adjust for your category).
- No new crash signatures in the top-10 crashes report.
- No regression in key funnels (login, purchase, onboarding) in your analytics.

### Phase 5: OTA update (JS-only hot-fix path)

Use this when a bug is confirmed to be JS-only and does not require a new native binary.

```bash
# Fix the bug on a hot-fix branch
git checkout -b hotfix/1.4.3-notification-crash
# ... make the fix ...
git commit -m "fix: notification crash on Android 14 when badge count is null"
git push origin hotfix/1.4.3-notification-crash

# Push an OTA update to the production branch
eas update --branch production --message "fix: notification crash Android 14"
```

The update is live within minutes. Users get it on their next app launch (or on a background fetch, depending on your `expo-updates` configuration — see `UpdatesMode` in the Expo docs for options like checking on launch vs. in the background).

**Confirm the update is healthy:**
```bash
eas update:list --branch production
```

Check your error reporting dashboard (Sentry, Bugsnag — set up on rung 9) for crash rate after the rollout. If crashes increase, roll back:

```bash
# Roll back by re-publishing a known-good bundle
# EAS Update currently does not have a single "rollback" command —
# you re-publish the previous good update or push a new fix.
# Verify current rollback mechanics in EAS docs.
eas update --branch production --message "rollback: revert to 1.4.2 bundle"
```

---

## Produce the Artifact

Commit the following file to your repository. This is your living release runbook — update it as your tooling evolves.

**`docs/release-runbook.md`** (skeleton — fill in your specifics):

```markdown
# Release Runbook — <AppName>

Last updated: <date>
Maintained by: <team/owner>

## Stack
- Framework: React Native <version> / Expo SDK <version>
- Build: EAS Build / GitHub Actions / <other>
- OTA: EAS Update / CodePush / none
- Error tracking: Sentry (project: <dsn>)
- Analytics: <tool>

## Environments
| Environment | Bundle ID / Package | API URL | Branch |
|-------------|--------------------|---------|----|
| development | com.acme.app.dev   | http://localhost:3000 | feature/* |
| staging     | com.acme.app.staging | https://staging-api.acme.com | main |
| production  | com.acme.app       | https://api.acme.com | main (tagged) |

## Credentials location
- iOS certificate: 1Password vault "Engineering" → "iOS Distribution Cert"
- Android keystore: 1Password vault "Engineering" → "Android Release Keystore"
- EAS token: GitHub Actions Secret `EXPO_TOKEN`
- Play service account: GitHub Actions Secret `GOOGLE_PLAY_SERVICE_ACCOUNT_JSON`

## Release checklist
### Native binary release
- [ ] Merge all features, pass CI
- [ ] Bump version in app.json
- [ ] Write CHANGELOG entry
- [ ] QA on staging build
- [ ] Tag: `git tag -a vX.Y.Z -m "..."` + `git push origin vX.Y.Z`
- [ ] CI pipeline triggers automatically — monitor at github.com/acme/app/actions
- [ ] EAS Build completes — check at expo.dev/accounts/acme/projects/app/builds
- [ ] EAS Submit uploads to both stores — confirm in App Store Connect and Play Console
- [ ] iOS: set phased release if > minor release
- [ ] Android: start at X% rollout, increase after 24h monitoring
- [ ] Monitor crash-free rate for 48h before full rollout

### OTA (JS-only) hot-fix
- [ ] Confirm bug is JS-only (no native module, no permission change, no new asset)
- [ ] Fix on hotfix branch, code review
- [ ] `eas update --branch production --message "fix: <description>"`
- [ ] Confirm update appears in `eas update:list --branch production`
- [ ] Monitor error tracking for 30 minutes

## Rollback procedures
### Binary rollback (App Store)
- iOS: In App Store Connect, release a previous approved build (must re-submit if no prior approved version).
- Android: In Play Console, halt rollout; promote a previous release on the production track.

### OTA rollback
- Push a new OTA update with the previous known-good JS bundle or a fix.

## Contacts
- App Store Connect login: <team Apple ID or API key owner>
- Google Play Console: <team email>
- On-call for releases: <name / PagerDuty policy>

## History
| Version | Date | Type | Notes |
|---------|------|------|-------|
| 1.0.0   | ... | binary | Initial launch |
```

---

## Pitfalls

### Pitfall 1: Losing the Android keystore

**Symptom:** You regenerate or overwrite the keystore because the original was on someone's old laptop. You upload a new build to Google Play. It is rejected because the signing certificate does not match the existing app.

**Fix:** You cannot recover. Google Play will not accept a differently-signed APK for an existing package name. You must publish a new app. Prevention is the only option: back up the `.keystore` file and its passwords to at least two separate secure locations before the first production upload. Treat it like the master key to your company's data, because that is effectively what it is.

---

### Pitfall 2: OTA update crosses the native boundary

**Symptom:** You push an OTA update that uses a new native module you added in the last binary release. Users who did not yet receive the binary update (because you are mid-rollout) get the OTA and crash on launch.

**Fix:** Always complete the binary rollout to 100% before pushing an OTA update that depends on any native change. Alternatively, use the `runtimeVersion` field to ensure bundles are only delivered to compatible native shells — this is the architectural guardrail, not just a convention.

---

### Pitfall 3: Build numbers collide

**Symptom:** Two developers build locally and both submit build number 42. App Store Connect or Play Console rejects one of them.

**Fix:** Never build release artifacts locally. Use CI as the single source of builds. Use `autoIncrement: true` in `eas.json` (EAS tracks the highest-known build number server-side) or derive build numbers from a CI run counter that is guaranteed to be unique.

---

### Pitfall 4: Secrets in source control

**Symptom:** The `.p12` file, keystore, or service account JSON gets committed to the repo. A developer's fork, a public CI log, or a git history search exposes it.

**Fix:** Add `*.p12`, `*.keystore`, `*.jks`, `google-play*.json`, and `.env` to `.gitignore` immediately at project creation. Use `git secrets` or a pre-commit hook to scan for high-entropy strings. Rotate any credential that has touched a commit, even briefly.

---

### Pitfall 5: Skipping staged rollout

**Symptom:** You release to 100% of users immediately. A crash introduced by a race condition under specific device conditions — only reproduced under production load — affects everyone at once. Your Sentry dashboard lights up.

**Fix:** Default to phased release on both platforms for every non-trivial release. The cost of waiting an extra day to reach 100% is almost always lower than the cost of a bad experience for your full user base. If you are shipping a critical hotfix that you have already validated, a full rollout is appropriate — but that should be a conscious decision, not the default.

---

### Pitfall 6: No CHANGELOG or release notes

**Symptom:** A regression appears. You try to bisect the release history but have no record of what changed between versions. You also have App Store review notes that are empty or copy-pasted from last time, which can attract reviewer scrutiny.

**Fix:** Make CHANGELOG entries part of the pull request template, not an afterthought. Keep `CHANGELOG.md` in standard format (e.g., Keep a Changelog: keepachangelog.com). Feed it into your store release notes — the stores surface this to users, and reviewers read it.

---

### Pitfall 7: Treating environment config as deployment config

**Symptom:** The staging build calls the production API because someone forgot to swap an environment variable. Or, worse, the production build calls staging.

**Fix:** Use build profiles with environment variables baked in at build time (`eas.json` `env` block, or your CI's environment injection). Never rely on a developer remembering to set a variable. The CI configuration is the contract, not a person's memory.

---

### Pitfall 8: Not testing the full pipeline before the first real release

**Symptom:** Your first release attempt reveals that your provisioning profile is expired, or that your Play service account does not have the right permissions, or that your CI runner does not have Java installed at the right version. You discover these on the day you want to launch.

**Fix:** Do a dry-run release to the internal testing track (Apple TestFlight internal group, Google Play internal testing track) at least two weeks before your intended launch. This runs the entire pipeline — signing, building, submitting — but with an audience of one (you). It surfaces credential, configuration, and pipeline issues in a low-stakes window.

---

## Terms Used

**`.aab` (Android App Bundle)** — Google's preferred upload format. Google Play processes it server-side to produce optimized APKs per device configuration.

**`.ipa`** — iOS App Archive; the signed binary submitted to App Store Connect.

**`.p12`** — A PKCS#12 file containing an iOS signing certificate and its private key, password-protected.

**`.p8`** — A PEM-format private key file used to authenticate to App Store Connect APIs. Cannot be re-downloaded after initial creation.

**App Store Connect API key** — A service account credential for automating App Store submissions without a human Apple ID.

**Build number / versionCode** — A monotonically increasing integer that the stores use to distinguish successive uploads. Never reuse or decrease.

**CodePush** — Microsoft App Center's OTA update service for React Native. Verify current support status before adopting.

**Distribution certificate** — The iOS cryptographic credential used to sign binaries for TestFlight and App Store distribution.

**EAS Build** — Expo's hosted build infrastructure for producing signed iOS and Android binaries.

**EAS Submit** — Expo's CLI tool for uploading completed builds to App Store Connect and Google Play.

**EAS Update** — Expo's OTA update service; pushes new JS bundles to installed apps without going through the stores.

**Fastlane** — An open-source Ruby automation tool for iOS and Android release pipelines; commonly paired with GitHub Actions or other CI runners.

**Google Play Service Account** — A GCP IAM service account that authenticates CI tools to the Play Developer API.

**Keystore** — An Android signing credential file (`*.jks` / `*.keystore`) containing your signing key. Must be retained forever for the life of the app.

**OTA (Over-the-Air) update** — A mechanism for delivering a new JS bundle to an already-installed app without a store binary release.

**Phased release** — A store-level feature that delivers a new binary to a growing percentage of your user base over time, allowing you to catch regressions early.

**Provisioning profile** — An Apple-issued file that binds a bundle ID, a signing certificate, and (for development) specific device UDIDs. Required for all iOS builds.

**Runtime version** — A field (`runtimeVersion` in Expo) that ties an OTA JS bundle to a specific compatible native binary. Prevents mismatched updates from being applied.

**Staged rollout** — A release strategy that starts delivery at a low percentage of users and increases over time based on quality signals. Available on both App Store (phased release) and Google Play.

**versionCode** — Android's integer build identifier; must increment with every upload to the Play Store.

---

## Going Deeper

You have now closed the loop on the full React Native stack — from the rendering model on rung 1 to the release machine on rung 10. The natural next directions are:

**Deepen the pipeline:**
- Read the EAS Build documentation end-to-end, especially the sections on custom build images and `eas.json` schema — the defaults are sensible but production configs often need overrides.
- Study Fastlane's `match` action, which solves iOS certificate management for teams by storing credentials encrypted in a private git repository. It is an alternative to EAS Credentials for teams not on Expo.
- Read the Google Play Developer API documentation if you want programmatic control over track promotion, rollout percentages, and release notes in CI.

**Deepen observability (bridges back to rung 9):**
- Wire your staged rollout monitoring to automated alerts: if crash-free rate drops below threshold, auto-halt the rollout via the Play Developer API and page the on-call engineer. This is the mature version of the manual monitoring described here.

**Architecture at scale:**
- As the team grows, read about monorepo strategies for React Native (Nx, Turborepo) — they change how CI is scoped (per-app vs. per-package affected builds) without changing the release fundamentals you learned here.
- Study App Clips (iOS) and Instant Apps (Android) if your product needs zero-install entry points — they require separate provisioning and build targets layered on top of everything you built in this lesson.

**The bridge:** You have now built the full release machine. From here, the work is not learning new rungs — it is operating at scale, iterating on the feedback loops from production, and making the architectural calls that let the machine run without you in the room. That is what senior mobile engineering looks like.

---

*This lesson is part of the React Native — Cross-Platform Mobile curriculum. Rung 10 of 10.*
