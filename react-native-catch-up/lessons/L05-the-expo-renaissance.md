# The Expo Renaissance — Prebuild, Config Plugins, EAS, and the Death of a False Binary
> In 2018 "Expo vs. bare" was a real, painful fork — Expo meant a sandbox you ejected from the moment you needed native code. That fork is gone. If Ben walks into FIXD saying "we need BLE, so Expo is out," he'll sound exactly as rusty as his résumé gap suggests.

**Tier:** Intermediate  ·  **Lesson handle:** can-make-and-defend-a-greenfield-toolchain-decision-for-an-app-that-must-ship-custom-native-ble-code

---

## Intuition

In 2018, choosing Expo was like renting a furnished apartment with a lease that said "no drilling into the walls, ever." It was fantastic while your needs matched the furniture: you moved in fast, camera and location and push notifications just worked, and you never touched a wrench. But the moment you needed something the landlord hadn't provided — say, a custom shelf bolted into a load-bearing wall, which is exactly what a Bluetooth-scanning OBD-II dongle integration is — you had exactly one option: **eject**. `expo eject` tore up the lease, dumped you into a bare apartment you now owned outright, and there was no going back. Once you'd drilled that hole, you couldn't un-drill it and return to the furnished unit. So in 2018, any team that knew on day one it would need custom native code (BLE, a proprietary SDK, a weird camera pipeline) had to make an irreversible, unglamorous choice up front: rent (Expo, but stay boxed in forever) or own (bare RN, but do your own plumbing from hour one).

That's the model Ben shipped Hera OnSite under — and it's the model most engineers who haven't touched RN since 2019 are still carrying around in their heads. It's also completely obsolete, and here's the twist that makes it worth a whole lesson: the *fix* wasn't "make Expo more powerful within its box." The fix was to stop treating "the box" as a fixed structure at all. Modern Expo isn't a furnished apartment anymore — it's a landlord who hands you a **3D printer that regenerates the entire building from a blueprint file every time you run it.** You keep the blueprint (`app.json` / `app.config.ts` plus your JS/TS/Swift/Kotlin source) under version control. You never hand-edit the printed building (`ios/` and `android/`) because it isn't the source of truth — it's disposable output, printed fresh from the blueprint on demand. Need a load-bearing shelf for BLE? You add a page to the blueprint (a config plugin, or as of 2026, inline native module files sitting right next to your TypeScript), reprint the building, and the shelf is there — properly integrated, not bolted on as an afterthought. Nothing was "ejected." Nothing is irreversible. You can print the building a thousand times and never diverge from the blueprint.

That's the paradigm shift this lesson exists to install: **continuous native generation** replaced **one-way ejection**. The managed/bare binary that made "Expo vs. bare React Native" a real fork in 2018 has collapsed into a single continuum, and the tool that collapsed it is called `prebuild`.

---

## What's actually happening

### First, name the 2018 thing precisely

When Ben shipped Hera OnSite (Feb 2018 – June 2019), `create-react-native-app` and early Expo SDKs offered a "managed workflow": you wrote JS, Expo's SDK gave you a curated set of native modules, and you tested in the Expo Go client app on your phone. If your app's needs stayed inside that curated set, this was genuinely great — fast iteration, no Xcode/Android Studio required day to day. But the SDK's native surface was fixed by Expo's release schedule. If you needed a native module Expo hadn't shipped — which any BLE hardware-scanning app needs immediately, since Expo has never shipped a first-party general BLE module — your only path forward was `expo eject`. Ejecting generated `ios/` and `android/` directories *once*, handed you ownership of them, and from that point on you were maintaining native project files by hand, same as plain React Native CLI. It was a one-time, one-directional door. Nobody "re-ejected" cleanly; the generated projects drifted from what a fresh Expo project would produce the moment you touched them, and re-syncing later was a manual, error-prone diff exercise.

This is why "Expo vs. bare" was taught, correctly, as an early, weighty architectural decision in 2018-2019 material — including in the general React Native guide's own [treatment of this exact question](../../react-native/lessons/L06-platform-differences-and-the-expo-vs-bare-decision.md), which still frames the modern picture accurately; this lesson goes one level deeper into *why* the tradeoff structure changed underneath it.

### What actually replaced it: continuous native generation

The mental model swap is this: **`ios/` and `android/` stopped being source code you own and started being build output you regenerate.**

**Prebuild** (`npx expo prebuild`) reads your app config (`app.json` or the more expressive `app.config.ts`) plus the native config of every installed library, and *generates* the `ios/` and `android/` directories from scratch — the way `tsc` generates `.js` from `.ts`, or Terraform generates infrastructure from a `.tf` file. Crucially, prebuild is idempotent and re-runnable: delete `ios/` and `android/` entirely, run `npx expo prebuild` again, and you get the same native projects back, because they were never the thing you were supposed to be editing. This directly kills the "ejection is one-way" problem: there is no ejection anymore, just generation, and generation is repeatable by construction.

**Config plugins** are the mechanism that makes prebuild expressive enough to replace hand-editing native files. A config plugin is a small JavaScript/TypeScript function that receives the in-memory representation of your native project during prebuild and modifies it programmatically — add an `Info.plist` entry, register a Gradle dependency, insert an Android permission, wire up a push-notification capability. Most third-party native libraries ship their own config plugin now; you list the library in `app.json`'s `plugins` array and its native requirements get applied automatically on every prebuild. When no plugin exists for something you need, you write your own — this is a real, teachable skill (see [Going deeper](#going-deeper)), not an escape hatch back to 2018-style manual editing. SDK 56 (verified: shipped 2026, current as of writing) pushed this further with **type-safe config plugins** — the plugin API surface gained proper TypeScript types, so a plugin that tries to set a non-existent `Info.plist` key or malforms an Android manifest edit is now a compile-time error in your plugin code rather than a runtime prebuild failure you debug by staring at generated XML.

**Development builds** replaced Expo Go as the day-to-day dev loop for any app with custom native code. Expo Go is a pre-built generic client app Expo ships on the App Store/Play Store — it's genuinely still useful, but only for apps whose entire native surface is covered by Expo's own SDK modules, because Expo Go can't contain code it wasn't compiled with. The moment your app needs a native module Expo Go doesn't ship — `react-native-ble-plx`, or (as of SDK 56) an inline module you wrote yourself — you build your *own* dev client via `expo-dev-client`: a custom build of your app, with your native code baked in, that still gives you Expo Go's fast-refresh JS iteration loop on top. You build it once (or whenever native dependencies change), then iterate on JS/TS all day without rebuilding native. This is the piece that most cleanly replaces what "ejecting to get custom native code" used to force you into — you get the custom native code *and* keep a fast iteration loop, which was never possible under the 2018 binary.

**EAS (Expo Application Services)** is the managed cloud infrastructure wrapping all of this: **EAS Build** compiles your native project (iOS and Android) on Expo's cloud runners — Android on Linux, iOS on Expo's macOS runners — so nobody on the team needs a local Xcode/Android Studio install just to produce a signed binary. **EAS Submit** takes a successful build and uploads it to the App Store / Play Store programmatically. **EAS Update** ships JavaScript-only changes (bug fixes, copy changes, anything that doesn't touch native code) over the air, bypassing store review entirely, delivered to already-installed app binaries within minutes. None of these are "the managed workflow" reborn under a new name — they're infrastructure that works identically whether your `ios/`/`android/` directories are prebuild-generated-and-gitignored or hand-owned-and-committed. That's the real death of the binary: EAS doesn't care which side of the old fork you're on.

### What's genuinely new vs. what's the same idea renamed — say this part out loud in the interview

- **Genuinely new, structural:** prebuild's idempotent regeneration model. In 2018 there was no way to regenerate `ios/`/`android/` from config without losing hand-edits — the native directories *were* the only source of truth once you ejected. Now the config is the source of truth and the native directories are derived, disposable artifacts. This is a real paradigm shift, not a rename.
- **Genuinely new (2026, experimental):** inline native modules, shipped in SDK 56. You write a Swift or Kotlin file directly inside your Expo project — no separate native module package, no manual Xcode/Gradle wiring — and prebuild autolinks it into the build. A companion tool, `expo-type-information`, parses your Swift/Kotlin module and generates the matching TypeScript interface for you, including a watch mode that regenerates types as you edit the native file. Expo has stated they're working to upstream this into React Native itself. Verify the maturity level before leaning on it in an interview claim — it shipped as *experimental* in SDK 56 (May 2026), not stabilized.
- **Same idea, new name (mostly):** config plugins are conceptually a cleaner, programmatic, composable version of what manual `Info.plist`/`AndroidManifest.xml` editing always was — they don't do anything a bare-workflow engineer in 2018 couldn't do by hand, they just make it declarative, shareable as an npm package, and (as of SDK 56) type-checked.
- **Same idea, new name:** "managed vs. bare" as *concepts* didn't disappear — every RN project still has native iOS/Android projects that get compiled somewhere. What disappeared is the requirement to *choose once, permanently, on day one*. You can run prebuild, inspect the generated native output, even hand-patch it temporarily for a spike, and run prebuild again later to reset to clean-generated — as long as you route your customizations back into config plugins rather than leaving permanent hand-edits in the generated folders. Committing `ios/`/`android/` to git (rather than gitignoring them) is now a *spectrum choice about workflow*, not a structural fork in what tooling is available to you.

### Current SDK state (verify this before the interview — it moves fast)

As of writing (mid-2026), confirmed via Expo's own changelog:
- **SDK 54** was the last release where the Legacy Architecture (the old bridge) could still be opted into via `newArchEnabled: false`.
- **SDK 55** (shipped February 2026, React Native 0.83) removed the `newArchEnabled` config option entirely — the New Architecture is unconditionally on, full stop. This lines up with what you'll cover mechanically in [L03](./L03-why-the-bridge-died.md) and [L04](./L04-hermes-bridgeless-and-the-new-performance-model.md); this lesson doesn't re-teach *why* the bridge died, only that by SDK 55 there's no toggle left to disable its replacement.
- **SDK 56** (shipped May 21, 2026, React Native 0.85, React 19.2) is the release that matters most for this lesson: type-safe config plugins, experimental inline native modules with generated TypeScript interfaces, and Expo UI (a native-UI-component layer, out of scope here).
- **SDK 57** (shipped June 30, 2026, React Native 0.86, React unchanged at 19.2) was described by Expo as a small, focused release — mostly Android edge-to-edge fixes, DevTools light/dark emulation, and rendering/animation fixes, no breaking changes from 0.85.

Given the pace here, treat every version number above as **perishable** — re-check `expo.dev/changelog` the week before the interview, and say so out loud if asked ("as of SDK 56/57 this spring — I'd verify against the current changelog before we commit to it" is a *senior* answer, not a hedge).

---

## The workflow (copy this)

This is the toolchain-decision process to run at the start of any greenfield RN project — the same shape as an ADR you'd write for FIXD's AppraisalPRO-style app:

1. **Inventory every native capability the app needs, today and on the near-term roadmap.** For a BLE-scanning dealer tool: Bluetooth LE central-role scanning and characteristic read/write, background BLE reconnection, push notifications, possibly biometric auth for dealer login, camera (VIN photo capture?), secure token storage.
2. **For each capability, check whether it's covered by an Expo SDK module, a third-party library with a maintained config plugin, or neither.** BLE has no first-party Expo module; `react-native-ble-plx` is the standard third-party library and ships a config plugin as of recent versions — verify current plugin coverage before committing.
3. **Decide whether any capability needs code that has no plugin and no library at all — i.e., you're writing a TurboModule from scratch.** If yes (this is true for FIXD-shaped work: bridging to proprietary iOS/Android scanning SDKs), that's not a reason to reject the modern Expo toolchain — TurboModules and inline native modules are first-class inside prebuild-based projects. It's a reason to plan for `expo-dev-client` from day one, since Expo Go can never contain custom native code.
4. **Default to starting the project with `npx create-expo-app` and prebuild-generated (gitignored) native directories**, not committed/hand-owned ones — this is the default because it keeps EAS Build, config plugins, and future Expo SDK upgrades frictionless. Only commit `ios/`/`android/` to version control if you have a specific, current reason to hand-patch native files outside the config-plugin system long-term (rare, and worth writing down explicitly if you do it).
5. **Set up `expo-dev-client` and build your first development build via EAS Build** before writing any BLE integration code — this is your actual day-to-day iteration loop, not Expo Go.
6. **Write the ADR** (below) capturing this decision, its tradeoffs, and what would make you revisit it.
7. **Wire EAS Build, EAS Submit, and EAS Update into CI early**, not as an afterthought before the first store submission — see [Mobile Release & App Store](../../mobile-release-and-app-store/_index.md) for the shipping mechanics this feeds into.

---

## Produce the artifact

Write a toolchain ADR — one page, in the [Design Docs & ADRs](../../design-docs-adrs/_index.md) house format — for a hypothetical AppraisalPRO-shaped app: a greenfield React Native mobile app that must own custom BLE native code bridging to a proprietary iOS/Android OBD-II scanning SDK, backed by a Rails API. Do this on your own machine this week; you don't need FIXD's actual native SDK to write an honest, defensible ADR — you need the real capability inventory and a real position.

---

**ADR-002: React Native Toolchain for a Greenfield BLE-Scanning Dealer App**
**Date:** (fill in)
**Status:** Decided

**Context:**
The app must scan a vehicle via a Bluetooth LE OBD-II dongle, retrieve diagnostic codes through a proprietary native scanning SDK (iOS/Android), and surface repair-cost estimates from a Ruby on Rails backend. It ships to dealers (B2B), so onboarding friction for the *engineering team*, not end users, is a real cost to weigh — a small team needs to move fast without owning unnecessary native-build complexity.

| Capability | Coverage | Notes |
|---|---|---|
| BLE central scanning + characteristic I/O | No first-party Expo module | `react-native-ble-plx` (config plugin available) or a custom TurboModule if the proprietary SDK's BLE handling can't go through a generic library |
| Proprietary scanning SDK integration (iOS/Android) | No Expo/community module — inherently custom | Requires an authored native module (TurboModule or, if maturity allows, an inline module) bridging to vendor Swift/Kotlin SDKs |
| Push notifications (scan-complete, estimate-ready) | `expo-notifications`, fully supported | Out of the box |
| Secure token storage (dealer auth) | `expo-secure-store`, fully supported | Out of the box |
| Camera (VIN capture, optional) | `expo-camera`, fully supported | Out of the box |
| OTA bug-fix delivery to already-installed dealer devices | EAS Update | Native-code changes still require a new store build/EAS Build; JS-only fixes go over the air |

**Decision:**
Start with `npx create-expo-app`, prebuild-generated (gitignored) `ios/`/`android/`, and `expo-dev-client` from day one. This is **not** the 2018 "start bare because BLE forces it" call — the modern toolchain supports arbitrary native code, including a hand-authored TurboModule bridging to the vendor SDK, without ever leaving the prebuild/config-plugin model. Use EAS Build for CI compiles, EAS Submit for store delivery, EAS Update for JS-only hotfixes between binary releases.

**Consequences:**
- Native directories are never hand-committed or hand-patched outside config plugins; any customization goes through a plugin, so `prebuild` stays a clean, repeatable operation and upgrades (SDK 56 → 57 → …) stay tractable.
- The proprietary-SDK bridge is authored as a real TurboModule (see [L07](./L07-owning-the-sdk-turbomodules-and-codegen.md)) — Expo's toolchain doesn't remove this work, it just removes the "must go bare to do it" tax around it.
- Engineers need `expo-dev-client` builds (via EAS Build) whenever native dependencies change; day-to-day JS/TS iteration stays fast between those builds.
- We accept a dependency on Expo's tooling and release cadence (SDK versions, EAS uptime) in exchange for not hand-maintaining native project files.

**Alternatives considered:**
- **Plain React Native CLI, no Expo at all.** Rejected: gains nothing over the prebuild model for this app's needs, loses EAS Build/Submit/Update's managed infrastructure and the config-plugin ecosystem, for no BLE-specific advantage — BLE was never actually blocked by Expo's tooling, only by the old ejection model.
- **Committing `ios/`/`android/` to the repo from day one ("modern bare").** Rejected for now: nothing in this app's roadmap requires hand-patching native files outside what config plugins and an authored TurboModule already cover. Revisit if that changes.

---

## Pitfalls

**Pitfall 1: Saying "Expo is out because we need native modules" in the interview.**
This is the single most dated opinion available to say out loud at FIXD. It was true through 2019; it has been false since prebuild matured. The correct 2026 framing is "does the *specific* native need require going outside config plugins and authored TurboModules" — and for almost any BLE integration, the answer is "no, prebuild handles it," not "yes, therefore bare/no-Expo."
**Fix:** Practice saying the ADR's actual reasoning out loud, not the 2018 shorthand.

---

**Pitfall 2: Hand-editing generated `ios/`/`android/` files and expecting them to survive the next prebuild.**
If you gitignore the native directories (the modern default) and hand-patch `Info.plist` or `build.gradle` directly, the next `npx expo prebuild` silently regenerates over your edit and it's gone. This is the single most common "prebuild ate my change" bug report.
**Fix:** Any customization that needs to persist belongs in a config plugin, not a direct edit. If you're spiking something quickly, know you're on borrowed time until the next prebuild.

---

**Pitfall 3: Trying to use Expo Go for an app with custom native code.**
Expo Go is a fixed, pre-compiled client — it cannot load a native module it wasn't built with, full stop. Trying to test BLE or a custom TurboModule inside Expo Go just fails silently or errors confusingly.
**Fix:** The instant a project needs any native code outside Expo's own SDK, switch the dev loop to `expo-dev-client` via EAS Build. Don't debug "why doesn't Expo Go see my module" — it structurally can't.

---

**Pitfall 4: Treating `newArchEnabled: false` as a still-valid escape hatch.**
Tutorials and Stack Overflow answers from 2024-2025 still reference disabling the New Architecture. As of SDK 55, that option doesn't exist. If you find advice mentioning it, treat the advice's freshness as suspect for everything else it says too.
**Fix:** Confirm the SDK version any advice was written against before trusting version-sensitive claims.

---

**Pitfall 5: Confusing EAS Update with a way to ship native code changes.**
EAS Update ships JavaScript/asset bundle changes over the air. It cannot deliver a new TurboModule, a new native dependency, or any change to the compiled binary — those require a new build and a new store submission (or at minimum a new EAS Build even for internal distribution).
**Fix:** Draw the line explicitly on the team: "JS logic bug → EAS Update; anything touching native code or dependencies → new build, new store review cycle." See [Mobile Release & App Store L09](../../mobile-release-and-app-store/lessons/L09-ota-updates-and-forced-updates.md) for how this interacts with store review policy.

---

**Pitfall 6: Assuming inline native modules (SDK 56) are production-stable today.**
They shipped labeled experimental in SDK 56 (May 2026). Building FIXD's proprietary-SDK bridge on an experimental, still-being-upstreamed feature is a real risk to flag in the ADR, not to gloss over.
**Fix:** Default to a conventional authored TurboModule package (stable, well-understood) for anything load-bearing; treat inline modules as something to watch, and verify their maturity level again before adopting for anything shipping to production.

---

## Common misconception

> **Common misconception:** "Managed workflow" still means "you can't touch native code" and "bare workflow" still means "you own hand-edited native files forever." Neither is true anymore. Every prebuild-based project — regardless of whether you gitignore or commit `ios/`/`android/` — can contain arbitrary native code via config plugins and authored TurboModules/inline modules. The only thing "committing the native directories" changes is whether you're editing generated output by hand alongside the config-plugin system, which is a workflow preference now, not a capability ceiling.

---

## Terms used

**Prebuild** — `npx expo prebuild`, the command that generates `ios/` and `android/` from your app config and installed libraries' native requirements. Idempotent and re-runnable; the mechanism that replaced one-way ejection.

**Config plugin** — A JS/TS function that programmatically modifies the native project during prebuild (an `Info.plist` entry, a Gradle dependency, a manifest permission). Third-party libraries ship their own; you can author custom ones for anything unsupported.

**Type-safe config plugins** — SDK 56's addition of proper TypeScript types to the config plugin API, catching malformed native-project edits at compile time rather than at prebuild runtime.

**Development build** — A custom build of your app (built via EAS Build, run via `expo-dev-client`) that includes your app's actual native code, replacing Expo Go as the dev-loop client the moment you have any native module Expo Go doesn't ship.

**Expo Go** — Expo's generic, pre-compiled client app for quickly running Expo-SDK-only projects without a custom build. Cannot load any native code it wasn't compiled with.

**Inline native module** — SDK 56's experimental feature letting you write Expo modules (Swift/Kotlin) directly inside your project, with `expo-type-information` generating matching TypeScript interfaces; prebuild autolinks them automatically.

**EAS Build** — Expo's cloud build service; compiles iOS (on Expo's macOS runners) and Android (on Linux runners) binaries without requiring local Xcode/Android Studio.

**EAS Submit** — Programmatic upload of an EAS Build output to the App Store or Google Play.

**EAS Update** — Over-the-air delivery of JavaScript/asset-bundle changes to already-installed app binaries, bypassing store review; cannot deliver native code changes.

**New Architecture** — React Native's JSI/Fabric/TurboModule stack (covered fully in [L03](./L03-why-the-bridge-died.md)); unconditionally on as of Expo SDK 55, with no toggle to disable it.

---

## Going deeper

This lesson is the toolchain decision; the native-code authoring itself — the actual TurboModule you'd write to bridge to FIXD's proprietary scanning SDK — is [L07: Owning the SDK — TurboModules, Codegen, and Bridging to Swift and Kotlin](./L07-owning-the-sdk-turbomodules-and-codegen.md). The BLE-specific lifecycle problems (permissions, backgrounding, reconnection) that sit on top of whatever toolchain you pick are [L08: The Hard Part Nobody Warns You About](./L08-ble-permissions-and-the-background-lifecycle.md).

For the general cross-platform and Expo-vs-bare grounding this lesson assumes and extends, see [React Native L06: Platform Differences and the Expo-vs-Bare Decision](../../react-native/lessons/L06-platform-differences-and-the-expo-vs-bare-decision.md) — its capability-audit table and ADR template are the pattern this lesson's artifact reuses, updated for the 2026 toolchain. For how to structure and defend the ADR itself as a document, see [Design Docs & ADRs](../../design-docs-adrs/_index.md). For what happens after the build — signing, store submission, staged rollout, and OTA policy — see [Mobile Release & App Store](../../mobile-release-and-app-store/_index.md).

**To go deeper on this rung specifically:**
- **`expo.dev/changelog`** — the authoritative, actively maintained source for SDK version facts; re-check every claim in this lesson here before repeating it in an interview, since this ecosystem ships a new SDK roughly every 1-2 months.
- **Expo's "Adopting Prebuild" guide** — walks through migrating an existing bare or CLI-only project onto prebuild, useful context for understanding what teams that *didn't* start greenfield have to do.
- **Expo's config plugins guide** — covers writing a custom plugin from scratch, including the `withInfoPlist`/`withAndroidManifest` mod helpers, for the day a third-party library doesn't ship one.
- **The `expo-type-information` package docs** — if inline native modules mature past experimental by the time you're evaluating them for FIXD, this is where the type-generation CLI (`module-interface`, `inline-modules-interface`) is documented.

## Check yourself

<details>
<summary>1. In one sentence, what changed between 2018's Expo and 2026's Expo that killed the "managed vs. bare, choose once" decision?</summary>

Prebuild made `ios/`/`android/` a regenerable build artifact derived from config (via config plugins and authored native modules) instead of a one-way-ejected, hand-owned set of files — so the decision became reversible and continuous rather than a permanent fork made on day one.
</details>

<details>
<summary>2. Your team needs a native module for a BLE library with no config plugin available. Is "we can't use Expo's toolchain" a correct conclusion?</summary>

No. You write a custom config plugin (or an authored TurboModule / inline module) for the missing piece and keep using prebuild, EAS Build, and the rest of the toolchain. The absence of a pre-built plugin for one library was never a reason to reject the whole toolchain — it's a reason to author the missing piece, the same work a bare-workflow team would have to do anyway.
</details>

<details>
<summary>3. Why can't Expo Go be used to test an app with a custom TurboModule?</summary>

Expo Go is a fixed, pre-compiled client binary distributed on the App Store/Play Store — it only contains the native code Expo built it with. It has no mechanism to load native code it wasn't compiled with, so any custom native module (a TurboModule, an inline module, a third-party library without Expo Go support) simply isn't present at runtime. A development build (`expo-dev-client`, built via EAS Build) is required instead.
</details>

<details>
<summary>4. What's the difference between what EAS Update can and can't ship?</summary>

EAS Update ships JavaScript/TypeScript logic and asset-bundle changes over the air to already-installed binaries, bypassing store review — but it cannot deliver any change to compiled native code (a new native dependency, a new TurboModule, a native config change). Those require a new EAS Build and a new store submission cycle.
</details>

<details>
<summary>5. As of SDK 55, is `newArchEnabled: false` still a way to opt back into the old bridge?</summary>

No. SDK 55 removed the `newArchEnabled` config option entirely — the New Architecture is unconditionally enabled with no toggle to disable it. SDK 54 was the last release where opting out was possible.
</details>

## TL;DR

- The 2018 "Expo vs. bare, choose once" binary is dead — it was replaced by **prebuild**, which regenerates `ios/`/`android/` from config instead of ejecting them once, permanently.
- **Config plugins** are how native project modifications happen declaratively during prebuild; most libraries ship their own, and you can author custom ones.
- **Development builds** (via `expo-dev-client`, built with EAS Build) replaced Expo Go the moment an app has any custom native code — Expo Go structurally can't load code it wasn't compiled with.
- **EAS Build / Submit / Update** are managed cloud infrastructure that work identically regardless of whether native directories are prebuild-generated-and-gitignored or hand-committed.
- **SDK 55** (Feb 2026) removed the option to disable the New Architecture entirely. **SDK 56** (May 2026) added type-safe config plugins and experimental inline native modules with generated TypeScript interfaces. **SDK 57** (June 2026) was a small, low-risk release on RN 0.86. Re-verify these against `expo.dev/changelog` before repeating them — this moves fast.
- Needing custom BLE native code is **not** a reason to reject Expo's modern toolchain — it's a reason to author a TurboModule ([L07](./L07-owning-the-sdk-turbomodules-and-codegen.md)) and set up a development build from day one.
- Saying "we need native modules, so Expo is out" is the most dated opinion Ben could voice in this interview — replace it with the actual, current reasoning captured in this lesson's ADR.
