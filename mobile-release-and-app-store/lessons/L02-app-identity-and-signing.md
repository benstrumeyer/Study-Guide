# App Identity and Code Signing
> Bundle IDs give an app permanent identity and code signing proves authorship — iOS certificates/profiles and Android keystores/Play App Signing are how a build earns the store's trust.

**Tier:** 2/10 - Key Keeper | **Lesson handle:** `app-identity-and-signing`

## Intuition

Think about how a passport works. The passport number is your permanent identity — it doesn't change when you renew the document. But the passport itself is only trustworthy because a government notarized it: an official seal, a signature, a chain back to an authority everyone recognizes. Anyone could print a document that *says* "passport," but only the sealed, signed one gets you through customs.

Mobile apps work the same way. The **bundle ID** (iOS) or **package name** (Android) is the passport number — a permanent string like `com.yourcompany.yourapp` that identifies "this app" across every version you'll ever ship, forever. The **code signature** is the notary seal — cryptographic proof that a specific, unmodified build came from whoever holds the private key associated with that identity.

Without this system, anyone could take your app, tweak it, and republish it as an "update" that your users' devices would happily install, believing it came from you. Signing is what makes "update" mean something. It's also, less obviously, the mechanism the *stores themselves* lean on to know that the account submitting build #47 is the same entity that submitted builds #1 through #46 — identity continuity is a security property, not just bookkeeping.

The catch: unlike a passport office, if you lose your signing key, there is no renewal process that preserves your update history. Apple and Google can't restore a private key they never had. Lose it, and — depending on the platform and program — you may be publishing a brand-new app with zero downloads, zero reviews, and no path for existing users to update.

## What's actually happening

There are three separable concepts that beginners routinely conflate: **identity**, **authorization to build**, and **authorship proof**. Keep them apart.

**1. Identity — the bundle ID / package name**

This is a reverse-DNS-style string (`com.yourcompany.appname`) declared once, early, and then treated as immutable for the app's lifetime. Both stores use it as the primary key for "which app is this." It's how the store links build 1.0 to build 4.2 as the *same product* rather than a new listing. Change it and you haven't updated your app — you've created a different one, starting from zero installs and zero review history.

This ID also has technical reach beyond the store listing: on iOS it scopes push notification entitlements, keychain access groups, and App Groups (shared storage between an app and its extensions). On Android the package name is baked into intent filters and is part of how the OS enforces that only your signed app can claim certain permissions or handle certain deep links.

**2. Authorization to build a trusted binary — certificates and profiles (iOS) / keystores (Android)**

This is where the two platforms diverge sharply in *mechanism*, even though the underlying goal — "prove this build came from an authorized party" — is identical.

*iOS* uses a three-part chain:
- A **certificate** (issued by Apple, tied to your Apple Developer account) proves *you* are a known, Apple-vetted developer. Certificates come in flavors — development vs. distribution — matching where the build is headed.
- A **provisioning profile** bundles that certificate together with the app's bundle ID, any entitlements the app uses, and (for development/ad-hoc builds) a list of specific device UDIDs allowed to run it. The profile is what gets embedded in the actual `.ipa`.
- The **App ID** ties the bundle ID to enabled capabilities (push notifications, HealthKit, etc.) at the Apple Developer account level, upstream of the profile.

This is genuinely fiddly — mismatched certificate/profile/entitlement combinations are one of the most common sources of Xcode build failures, which is exactly why Apple built Xcode's "automatic signing" to paper over most of it.

*Android* is comparatively blunt: you generate a **keystore** file containing a private key, and you sign the APK/AAB with it directly. No third-party certificate authority, no device allow-list baked into the signing artifact, no separate profile object. The keystore itself, plus its password and key alias, *is* the whole authorization mechanism.

**3. Where the two philosophies really diverge — key custody**

Historically, both platforms made the developer the sole custodian of the signing key, with brutal consequences for loss. Apple still works this way in spirit, though Apple manages certificate issuance and revocation tightly through your Developer account, so a compromised certificate can be revoked and reissued — painful, but recoverable, because Apple mediates the trust relationship.

Android's original model was starker: Google had no visibility into your keystore at all. Lose the keystore, lose the ability to publish updates to that package name, permanently — Google could not help you, because Google never held the key. This is why **Play App Signing** exists: Google now offers to generate and hold the *app signing key* on your behalf. You keep a separate, lower-stakes **upload key** to authenticate yourself to Google Play Console; Google re-signs your upload with the real app signing key before distributing to devices. If your upload key is ever lost or compromised, Google can help you reset it — because Google, not you alone, holds the key that actually matters to end-user devices. This is a meaningfully different trust model from iOS, where Apple never generates or stores your private key for you; Apple only issues the certificate that vouches for a key pair you generate.

> **Common misconception:** "Code signing encrypts my app so it can't be reverse-engineered." No — signing has nothing to do with confidentiality. It's an integrity and authorship guarantee: a cryptographic signature over the build's contents, checked against a public key/certificate, so the OS and store can detect *if the build was altered or came from someone else* after signing. Your code is just as readable inside a signed IPA or APK as an unsigned one.

```mermaid
flowchart TD
    A["Bundle ID / Package Name\n(permanent identity, e.g. com.acme.app)"] --> B{Platform}
    B -->|iOS| C["Apple Developer Certificate\n(proves you're a known developer)"]
    C --> D["Provisioning Profile\n(binds cert + Bundle ID + entitlements\n+ device list for dev/ad-hoc)"]
    D --> E["Signed .ipa\ntrusted by device/App Store"]
    B -->|Android| F["Keystore\n(private key you generate)"]
    F --> G{Play App Signing enrolled?}
    G -->|Yes| H["Upload key signs AAB you send to Google;\nGoogle re-signs with the app signing key it holds"]
    G -->|No, legacy| I["Your keystore directly signs\nthe APK/AAB distributed to devices"]
    H --> J["Signed build on Play Store"]
    I --> J
```
**Both platforms chain identity plus a private key into a trusted binary, but iOS routes trust through Apple-issued certificates while Android's trust lives in a keystore you generate — one Google can optionally co-custody.**

## The workflow (copy this)

A pragmatic, first-time setup sequence for a new app on both platforms:

1. **Pick the bundle ID / package name before you write a line of platform code.** Use reverse-DNS matching a domain you control (`com.yourcompany.appname`). Treat it as permanent — changing it later means starting the store listing over.
2. **iOS: enroll in the Apple Developer Program**, then in Xcode (or your CI signing tool) either let automatic signing generate a development certificate and provisioning profile for you, or manually create: an App ID matching your bundle ID with the capabilities you need enabled, a distribution certificate, and a distribution (App Store) provisioning profile.
3. **Android: generate a keystore** (a `.jks` or `.keystore` file) with a strong password, and record the key alias and both passwords (keystore password and key password) somewhere durable — a password manager or secrets vault, not a sticky note or a file that only lives on one laptop.
4. **Android: enroll in Play App Signing** when you create the app in Play Console (it's the default path for new apps). Upload your first release using an upload key; let Google generate and hold the app signing key.
5. **Store both platforms' signing material in a shared, backed-up location the whole team (or your CI system) can reach** — not solely on one developer's laptop. For iOS this typically means the certificates/profiles are either regenerated per-machine via Xcode's account-based signing or shared via a secure store (many teams use tools like Fastlane's `match`, which keeps signing assets in an encrypted repo). For Android it means the keystore file plus its passwords, escrowed somewhere durable.
6. **Verify the chain end to end before your first submission**: build a release/distribution configuration, confirm the signing identity Xcode or Gradle reports matches what you expect, and do a TestFlight/internal-track upload as a signing smoke test before treating it as a real release.
7. **Document key custody**: who can access the Apple Developer account, who holds the Android keystore, and what the recovery plan is if a laptop with local copies is lost. This is unglamorous and skipped constantly — see Pitfalls.

## Produce the artifact

Write a one-page **signing custody sheet** for a hypothetical (or real) app you're releasing. Include:

- The bundle ID / package name you've chosen, and one sentence on why it's safe to commit to permanently.
- For iOS: which Apple Developer account (personal, or an Organization account) owns the certificates, and where the distribution certificate + provisioning profile are stored/backed up.
- For Android: whether you're enrolled in Play App Signing, where the upload keystore lives, and who holds its password.
- A one-line "if this person's laptop is destroyed tomorrow, here's how we recover signing access" answer for each platform.

This isn't busywork — teams that skip writing this down are exactly the ones who discover, months later during an offboarding or a hardware failure, that the only copy of the Android keystore lived on a former employee's machine.

## Pitfalls

- **Losing the Android upload/app signing keystore with no Play App Signing enrollment.** On legacy (non-Play-App-Signing) apps, Google has no way to help you recover — you cannot publish an update to that package name ever again. This is the single most catastrophic, avoidable mistake in Android release engineering.
- **Treating signing certificates as something to generate fresh per-developer without sharing.** If every engineer generates their own Apple distribution certificate, or worse their own keystore, you end up with builds signed inconsistently, or a bus-factor of one on whoever set it up first.
- **Changing the bundle ID / package name after launch.** This isn't a rename — it's a new app for store purposes. Existing users have no update path to it. Only ever change it pre-launch.
- **Confusing development/debug signing with distribution/release signing.** A build signed with a development certificate or debug keystore will not be accepted for store submission, and debug keystores are often auto-generated and world-readable defaults that should never sign a production release.
- **Mismatched entitlements between the App ID, the provisioning profile, and the actual app capabilities used in code.** This produces confusing Xcode build errors that read like signing problems but are really "you enabled Push Notifications in code without enabling the capability at the App ID level."
- **Assuming the private key itself can be recovered from the certificate or the store.** Apple and (pre-Play-App-Signing) Google only ever see the public artifact you send them. If the private key is gone, it's gone — no support ticket fixes this.
- **Storing signing secrets in plaintext in a source repo without encryption.** Anyone with repo access could then sign builds impersonating you. Use an encrypted secrets store or a tool designed for this (many teams encrypt the keystore/certificates and check in only the encrypted blob, decrypting in CI with a separately-held key).

## Terms used

- **Bundle ID (iOS) / Package name (Android):** the permanent, reverse-DNS-style string identifying an app to its store, forever.
- **Code signing:** cryptographically attaching a signature to a build so the OS/store can verify it came from a specific key holder and hasn't been altered since signing.
- **Certificate (iOS):** a credential issued by Apple binding a public key to your identity as a known developer; comes in development and distribution variants.
- **Provisioning profile (iOS):** a file combining a certificate, the app's bundle ID, its entitlements, and (for non-App-Store builds) an allowed device list, embedded in the built app.
- **Entitlements:** specific capabilities (push notifications, App Groups, HealthKit, etc.) an app is authorized to use, granted at the App ID level and referenced in the provisioning profile.
- **Keystore (Android):** a file holding one or more private keys (and their certificates) used to sign Android builds.
- **Key alias:** the named entry within a keystore file identifying which key pair to use for signing.
- **Upload key (Android):** under Play App Signing, the key you use to sign the build you send to Google; distinct from the app signing key that actually reaches devices.
- **App signing key (Android):** under Play App Signing, the key Google holds and uses to re-sign your upload before it's distributed to end-user devices.
- **Play App Signing:** Google Play's managed key-custody service where Google generates/holds the app signing key, insulating you from total loss if your upload key is compromised or lost.

## Going deeper

- Apple's Developer documentation on code signing and provisioning covers the certificate/profile/entitlement relationship in more mechanical depth than fits here, including how automatic signing in Xcode resolves it for you.
- Google's Play Console documentation on app signing explains the Play App Signing enrollment flow, key upgrade options, and how to handle a lost or compromised upload key.
- Fastlane's `match` tool (and similar CI-signing tools) is worth knowing about even if you don't adopt it — it demonstrates the standard pattern for sharing iOS signing assets across a team and CI without each machine generating its own certificates.
- The concept of a "certificate authority chain" underlying iOS signing (Apple as root of trust) is the same cryptographic pattern used in TLS/HTTPS — if you understand one, the other clicks faster.

## Check yourself

<details>
<summary>1. Why is changing an app's bundle ID after launch effectively the same as launching a brand-new app?</summary>

The bundle ID (or package name) is the store's primary identifier linking every build to the same product listing, install base, and review history. Change it and the store has no way to associate the new build with the old app — existing users get no update path, and you start from zero installs, zero ratings, and zero review history.
</details>

<details>
<summary>2. What's the difference between what a certificate proves and what a provisioning profile proves on iOS?</summary>

A certificate proves you are a known, Apple-vetted developer (a public key tied to your account). A provisioning profile is a separate object that bundles that certificate together with a specific app's bundle ID, its enabled entitlements, and — for development/ad-hoc builds — a list of authorized device UDIDs. The certificate answers "who is this developer"; the profile answers "is this specific build, for this specific app, with these capabilities, allowed to run here."
</details>

<details>
<summary>3. Why does losing an Android keystore matter more under the legacy (non-Play-App-Signing) model than it does today?</summary>

Under the legacy model, the developer's keystore directly signed the build that reached devices, and Google had no copy of that private key at all — so a lost keystore meant permanently losing the ability to publish updates to that package name. Under Play App Signing, Google holds the actual app signing key; the developer's upload key is a lower-stakes credential that Google can help reset if lost or compromised, because Google — not the developer alone — controls the key that matters to end-user devices.
</details>

<details>
<summary>4. True or false: code signing prevents your app's source code or logic from being reverse-engineered.</summary>

False. Signing is an integrity/authorship guarantee, not encryption or obfuscation — it lets the OS and store verify a build's contents weren't altered after signing and came from a specific key holder. The code inside a signed build is exactly as inspectable as unsigned code.
</details>

<details>
<summary>5. Why should a team document signing key custody rather than let it live on one developer's laptop?</summary>

Because signing keys (an Android keystore, or shared iOS certificates/profiles) are often the single point of failure for a team's ability to ship updates at all. If the one machine holding the only copy is lost, stolen, or its owner leaves without handoff, the team can be locked out of publishing updates — permanently, in the worst legacy-Android case. Documented, backed-up, shared custody turns a catastrophic single point of failure into a routine recovery process.
</details>

## TL;DR

- Bundle ID (iOS) / package name (Android) is the app's permanent identity — pick it once, before launch, and never change it.
- Code signing proves authorship and integrity, not confidentiality — it doesn't hide or encrypt your code.
- iOS trust chain: certificate (proves you're a known developer) plus provisioning profile (binds cert + bundle ID + entitlements + device list) equals a signed build the OS/App Store trusts.
- Android trust mechanism: a keystore holding a private key signs the build directly — simpler than iOS's chain, but historically far less forgiving of loss.
- Play App Signing changes Android's custody model: Google holds the real app signing key; you hold a lower-stakes upload key that can be reset if compromised.
- Legacy (non-Play-App-Signing) keystore loss is unrecoverable — no update path ever again for that package name.
- Entitlement mismatches between App ID, provisioning profile, and code are a top source of confusing iOS build failures.
- Never let signing secrets live on exactly one machine with no backup or team access plan.
- Document key custody and recovery as a standing artifact, not an afterthought discovered during an incident.
