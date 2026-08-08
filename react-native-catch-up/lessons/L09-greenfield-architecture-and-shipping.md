# Greenfield Architecture and Shipping in 2026

> Rungs 1–8 gave you the vocabulary. This rung makes you write the document a Senior React Native Engineer actually produces on day one of a greenfield app.

**Tier:** Expert  ·  **Lesson handle:** can-write-the-opening-architecture-doc-for-a-greenfield-rn-app-plus-sdk-and-defend-every-decision-including-the-ones-he-would-revisit

---

## Intuition

Picture the difference between renovating a kitchen and building a house on an empty lot. When you renovate, most of your decisions are already made for you — the plumbing is where it is, the load-bearing walls are load-bearing, you're negotiating with what exists. That's most React Native jobs: you join a five-year-old codebase and work within its architecture.

A greenfield app is the empty lot. Nobody has poured a foundation. And FIXD isn't asking you to build a house — they're asking you to build a house *and* a specialized workshop bolted to the side of it (the SDK, with native modules that talk to BLE scanning hardware), and they want the plans for both before the first stud goes up.

In 2018, the empty-lot decision tree was short: `react-native init`, Redux or nothing, CocoaPods, and pray. In 2026 the tree is wider but the terrain is more settled — several forks that used to be genuine forks (bridge vs. no bridge, Expo vs. "real" React Native) have closed into a single road. Your job on day one isn't to explore every path; it's to know which forks are closed, walk those without ceremony, and spend your real judgment on the ones still open — because a CTO reading your architecture doc is grading you on whether you know the difference.

## What's actually happening

### The forks that are closed now (you don't get to relitigate these)

**New Architecture is not a choice.** In 2018 there was one architecture: the bridge. By 2024, React Native 0.76 made the New Architecture (Fabric + TurboModules + JSI, see [L03](./L03-why-the-bridge-died.md)) the default for new projects, with the legacy bridge still available as an opt-out. That optionality drained away fast: RN 0.81 and Expo SDK 54 were the last releases offering a legacy interop layer for apps that hadn't migrated. RN 0.82 removed the old bridge outright — setting `newArchEnabled=false` became a no-op. By RN 0.85 (April 2026) the legacy bridge code was deleted from the codebase entirely, and RN 0.86 (June 2026) ships every new project fully bridgeless by default. **Verify the exact current release against the [React Native releases page](https://reactnative.dev/versions) before you quote a number in an interview** — this lesson is accurate as of mid-2026, but the train keeps moving. The point that won't go stale: for a greenfield app started today, there is no "should we adopt the New Architecture" conversation. It's the only architecture. Your ADR doesn't debate it — it states it as a given and moves on, which is itself a signal you're current.

**Flipper is dead, not deprecated-but-usable.** You shipped Hera OnSite in the pre-Flipper era (Flipper launched in 2019, right around when you left DWM), so this one may not even feel like a loss to you — but say it correctly anyway. Flipper was deprecated as React Native's default debugger starting with 0.73, dropped from the default templates in 0.74, and the `facebook/flipper` repository itself was archived (read-only) on September 26, 2025. It is not "the old option you can still reach for on a legacy app" — for a New Architecture app there's nothing left to reach for. **React Native DevTools** is what replaced it, shipping as the default, zero-config debugger starting with RN 0.76. It's built directly on the Chrome DevTools Protocol against the Hermes engine — you get the familiar Chrome DevTools panels (Sources, Network, Console) plus the React DevTools Elements/Profiler tabs, natively, with no separate app to install and no `flipper://` URL scheme to babysit. If you're debugging a New Architecture app in 2026 and someone suggests Flipper, that's the tell they haven't touched RN since before you did the gap-closing work in this guide.

**Expo vs. "bare" React Native is a solved false binary — see [L05](./L05-the-expo-renaissance.md) for the full argument.** The one-sentence recap you need for this rung: Expo with prebuild (Continuous Native Generation) gives you Expo's tooling and module ecosystem *and* full native code access, because `npx expo prebuild` regenerates `ios/` and `android/` from your config on demand — you're never locked out of a Podfile or a Kotlin file. For FIXD specifically: you're not choosing Expo *or* custom native BLE code, you're choosing Expo *with* custom native BLE code, config-plugin-wrapped so the native project stays reproducible instead of hand-edited and drifting.

### The forks that are genuinely still open (this is where your judgment lives)

**1. Module authoring API.** [L07](./L07-owning-the-sdk-turbomodules-and-codegen.md) already walked you through the TurboModule spec-to-Codegen-to-Swift/Kotlin pipeline and the newer alternatives competing for the same job (Nitro Modules and friends). On day one of the ADR, you pick one and say why — for an SDK you're going to version and hand to other teams, weigh compile-time type safety and community maturity against raw ergonomics. This is a real decision with real tradeoffs, not a formality.

**2. The SDK/app boundary.** This is the part that didn't exist in your 2018 job at all — Hera OnSite was one app, full stop. AppraisalPRO is described as an app *plus* an SDK that other things consume (their own app today, potentially dealer-integration surfaces tomorrow). That means you're not just deciding component structure, you're deciding a public API surface with a version number:
- What ships in the SDK package vs. what stays app-only? (Rule of thumb: the BLE connection lifecycle, the native scanning bridge, and the data model for a scan result belong in the SDK; screens, navigation, and business-specific UI don't.)
- How is the SDK versioned and consumed — a private npm package in a monorepo, or a fully separate published package with semver? For a company at FIXD's stage (single app team, ~10 engineers), a monorepo workspace package is almost certainly right; a separately published package is the kind of premature abstraction that costs you a release-coordination tax you don't need yet. Say that in the doc — naming the simpler choice and *why* you didn't over-engineer it is a senior signal, not a hedge.
- What's the contract for breaking changes to the native module surface, given that a native module change means an app can't just `npm install` and go — it needs a native rebuild?

**3. Monorepo shape.** Given an app + an SDK + (per the posting) a Rails backend, the realistic options are a single monorepo with workspace tooling (Yarn/npm/pnpm workspaces, possibly Nx or Turborepo for task orchestration) holding the RN app and the SDK package, with Rails as its own repo consumed over the network — not folded into the same JS workspace. Don't invent a polyrepo-for-everything story or a monorepo-for-everything story without naming the tradeoff: monorepo buys you atomic commits across app+SDK and easy local linking during early development; it costs you CI complexity you'll want to solve early rather than let compound.

**4. TypeScript strictness.** In 2018 you didn't have this decision — Hera OnSite predates RN's official TypeScript template (that shipped in 2019) and predates Hooks entirely (see [L02](./L02-hooks-and-typescript-component-layer.md)). On a 2026 greenfield app, `strict: true` in `tsconfig.json` from commit one is close to a non-decision — the cost of retrofitting strict mode onto a codebase later is far higher than the small daily friction of writing it strict from the start, and it matters more here than usual because your Codegen specs for TurboModules are themselves TypeScript that generates the native glue (per L07) — loose types there don't just risk a runtime bug, they risk generating the wrong native interface. Where real judgment remains: how aggressively you type the BLE layer's async/error states (Result types vs. thrown exceptions vs. discriminated unions) — that's a genuine style decision worth a paragraph in the doc, not a settled default.

### The debugging and shipping delta — from your 2018 toolkit to now

You shipped Hera OnSite with Jenkins doing the CI heavy lifting and, per your resume, manual builds into IIS-adjacent infrastructure — mobile app store shipping wasn't Jenkins's problem in the same way, it was Xcode/Archive and Android Studio's `assembleRelease`, done by hand, on someone's machine, when it was time to ship. That workflow still technically works in 2026, but nobody building a production RN app does it that way anymore, and a CTO will notice if you describe it as your plan.

The replacement is **EAS Build and EAS Submit** — Expo's cloud build and store-submission service, which works on Expo-managed *and* bare projects alike (this isn't an Expo-lock-in argument, it's infrastructure you can adopt regardless of how far into "custom native code" you go). EAS Build compiles your iOS and Android binaries in the cloud, handles your signing credentials for you if you want it to, and integrates directly with EAS Submit to push the resulting binary to App Store Connect and Google Play. The mental delta from Jenkins: you're not maintaining build agents or Xcode-version compatibility on your own hardware anymore — that's the vendor's job — and the build pipeline itself becomes declarative config (`eas.json` build profiles) rather than a shell script someone wrote in 2018 and everyone's afraid to touch.

**This lesson does not re-teach store shipping mechanics — signing, staged rollout, App Store/Play review.** That's owned end-to-end by [Mobile Release & App Store](../../mobile-release-and-app-store/_index.md) and by [React Native L09 (debugging, profiling, production observability)](../../react-native/lessons/L09-debugging-profiling-and-production-observability.md) and [L10 (build/release pipeline and app architecture ownership)](../../react-native/lessons/L10-build-release-pipeline-and-app-architecture-ownership.md). Go there for the full mechanics. What belongs here is naming the delta from what you actually did in 2018, and one 2026-specific wrinkle worth knowing cold: **over-the-air (OTA) JS updates.** You didn't have this at DWM — CodePush existed but wasn't part of your world there. In 2026, the OTA landscape itself just went through a shakeup worth being able to speak to: Microsoft retired App Center and CodePush on March 31, 2025, and open-sourced a standalone CodePush server before shutting the hosted service down. Teams that depended on CodePush had to move — the two live options now are **EAS Update** (Expo's own OTA service, working over `expo-updates`, with real 2026 investment: Hermes bytecode diffing, staged rollouts, and one-click republish/rollback) or third-party CodePush-compatible replacements. For a greenfield app in 2026, defaulting to EAS Update rather than resurrecting CodePush is the current-knowledge answer — but this is exactly the kind of fact that will keep shifting, so treat "which OTA vendor" as a decision you verify fresh at build time, not one you memorize now.

### Using AI coding tools honestly, on unfamiliar-but-fast-moving ground

FIXD's posting lists "comfortable using AI coding tools to work efficiently" as a real skill, and this whole guide is itself evidence you can do that well — but there's a specific failure mode worth naming explicitly, because it's the one this guide exists to prevent you from walking into blind. An LLM's training data has a cutoff, and React Native's New Architecture, its debugging tools, its OTA landscape, and its default library layer (see [L06](./L06-the-library-layer-reset.md)) have all changed multiple times *since* any given model's cutoff. Ask an AI coding assistant "what's the default RN debugger" and depending on its training cutoff you may get "Flipper" — confidently, fluently, wrong. The senior move isn't avoiding AI tools; it's knowing which category of fact needs verification before it goes in a PR or comes out of your mouth in an interview: **version numbers, API names, "current default" claims, and anything framed as "as of today."** Verify those against the current docs (`reactnative.dev`, `docs.expo.dev`) the way this lesson's writer verified every number in it against a live web search rather than memory — the same discipline you'll use on the job when Claude Code or Copilot hands you a plausible-looking `useNativeModule()` call that doesn't exist. Treat a fluent AI answer about a fast-moving ecosystem as a *draft to verify*, not a fact to ship.

## The workflow (copy this)

When you sit down to write a real greenfield architecture doc — for FIXD, for this artifact, or for any future job — work it in this order:

1. **State the closed forks first, tersely.** New Architecture: yes, not a debate. Expo-with-prebuild: yes, with the native escape hatch named explicitly. React Native DevTools: the debugger, Flipper is not mentioned except to say why it isn't. This section should be short — three or four sentences — because closed forks don't earn a debate, and a reviewer skims this part fast to confirm you know it's closed.
2. **Write one ADR per open fork**, in the standard shape: Context → Decision → Consequences → Alternatives considered. Cover at minimum: module authoring API, SDK/app boundary and versioning, monorepo shape, TypeScript strictness policy.
3. **Name the SDK contract explicitly.** What's in the package. What's app-only. What a "breaking change" means for a native module and how you'd communicate it to a consuming team.
4. **Address the build/release pipeline as one paragraph, not a rewrite of L09/L10.** Say EAS Build + EAS Submit, say which OTA approach and why, then point at the dedicated guides for the mechanics rather than reproducing them.
5. **Add a half-page "things I'd revisit" section.** This is the tell that separates a real architect from someone reciting a template — name at least one decision you're least confident in and what evidence would change your mind.

## Produce the artifact

Write a real, short greenfield Architecture Decision Record set — 4 to 6 ADRs plus the closed-forks preamble — for a hypothetical "AppraisalPRO-style" app: a React Native app plus a versioned SDK with native modules bridging to BLE scanning hardware on iOS and Android, backed by a Rails API. Use the standard ADR format (Context / Decision / Consequences / Alternatives considered) for each. Minimum required ADRs:

- ADR-000: Preamble naming the closed forks (New Architecture, Expo+prebuild, React Native DevTools) in three sentences total.
- ADR-001: Native module authoring API (TurboModules via Codegen vs. an alternative you name from L07) and why.
- ADR-002: SDK/app boundary — what ships in the package, what doesn't, and the versioning scheme.
- ADR-003: Monorepo shape — what's in the JS workspace, what's out (Rails), and what tool orchestrates it.
- ADR-004: TypeScript strictness policy, including how it interacts with your Codegen specs.
- ADR-005: Build/release pipeline in one paragraph (EAS Build/Submit + your OTA choice), with an explicit pointer to [Mobile Release & App Store](../../mobile-release-and-app-store/_index.md) instead of restating its content.
- A closing "Decisions I'd revisit" section, 3–5 sentences, naming your actual least-confident call.

Save it somewhere you can pull up cold in an interview — this is the artifact you'd screen-share if FIXD asked you to talk through how you'd start.

## Pitfalls

- **Relitigating a closed fork as if it were live.** Spending your ADR's word count debating "should we use the New Architecture" in 2026 reads as dated, not thorough — it's the equivalent of a 2026 web candidate debating whether to use jQuery.
- **Citing a version number you didn't verify this week.** This ecosystem's cadence means anything you memorized six months ago about "the default since 0.76" may have shifted again by the time you're in the interview. Verify before you assert, every time, the way this lesson's author had to.
- **Treating Expo and "real native work" as opposites in the doc.** If you write anything implying Expo prevents custom BLE native modules, you've just told FIXD you haven't done the L05 reading — prebuild's entire point is that this tension no longer exists.
- **Skipping the "what I'd revisit" section.** A doc with zero acknowledged uncertainty reads as either inexperienced or performing confidence rather than having it. Naming your real uncertainty is what makes the rest of the doc credible.
- **Over-scoping the SDK boundary on day one.** Publishing a fully separate, semver'd npm package before there's a second consumer is solving a problem FIXD doesn't have yet — a monorepo workspace package is the right-sized answer at their stage, and saying so (with the "not yet" reasoning) is stronger than defaulting to the more "enterprise-looking" answer.
- **Reproducing L09/L10's or the release guide's content instead of linking it.** The architecture doc should show you know where the boundary of *this* document is — a bloated ADR that re-teaches App Store review timelines is a doc that doesn't respect the reader's time.

## Common misconception

> "A greenfield architecture doc is where you get to show off every decision you know how to make."

No — it's where you show which decisions are *still decisions*. In 2018 nearly everything was open (bridge vs. not wasn't even a question yet, but Redux-vs-not, class-vs-functional-adjacent-patterns, CocoaPods-vs-manual-linking all were). In 2026, several of those forks have closed into defaults everyone in the industry has already converged on. A doc that spends equal weight on "we chose the New Architecture" and "we chose our SDK's versioning scheme" signals you can't tell settled infrastructure from a live tradeoff — and that distinction, not raw decision-making, is what a CTO is actually screening for on day one.

## Terms used

- **ADR (Architecture Decision Record):** A short, standard-shaped document — Context, Decision, Consequences, Alternatives — capturing one architectural choice and the reasoning behind it, written so a future engineer (including future-you) can understand why without re-litigating it.
- **Continuous Native Generation (CNG):** Expo's model where `ios/` and `android/` are generated on demand from your Expo config via `npx expo prebuild`, rather than committed and hand-maintained — covered fully in [L05](./L05-the-expo-renaissance.md).
- **React Native DevTools:** The Chrome-DevTools-Protocol-based debugger that shipped as RN's default, zero-config debugging experience starting with 0.76, replacing Flipper.
- **EAS Build / EAS Submit:** Expo's cloud build and app-store-submission services; work on both Expo-managed and bare RN projects, replacing local/Jenkins-driven build-and-upload workflows.
- **EAS Update:** Expo's OTA (over-the-air) JS update service, the live-and-actively-developed successor to the now-retired CodePush for shipping non-native-code fixes without an app store review cycle.
- **Codegen:** The build-time tool that reads your TurboModule TypeScript spec and generates the native glue code for Swift/Kotlin, covered in depth in [L07](./L07-owning-the-sdk-turbomodules-and-codegen.md).

## Going deeper

- [React Native releases](https://reactnative.dev/versions) — verify current version and New Architecture status before quoting a number.
- [React Native DevTools docs](https://reactnative.dev/docs/react-native-devtools) — the debugger's actual feature set.
- [Expo EAS Build docs](https://docs.expo.dev/build/introduction/) and [EAS Submit docs](https://docs.expo.dev/submit/introduction/).
- [Expo EAS Update](https://expo.dev/solutions/eas-ota-updates) — current OTA update mechanics and rollback story.
- [React Native L09 — Debugging, Profiling, and Production Observability](../../react-native/lessons/L09-debugging-profiling-and-production-observability.md) and [L10 — Build/Release Pipeline and App Architecture Ownership](../../react-native/lessons/L10-build-release-pipeline-and-app-architecture-ownership.md) — the full mechanics this lesson deliberately doesn't repeat.
- [Mobile Release & App Store guide](../../mobile-release-and-app-store/_index.md) — signing, staged rollout, store review, owned end-to-end there.

## Check yourself

<details>
<summary>Which fork is closed and which is still genuinely open: "New Architecture vs. legacy bridge" or "TurboModules via Codegen vs. an alternative authoring API"?</summary>

New Architecture vs. legacy bridge is closed — for a greenfield app in 2026 there's no legacy bridge to opt into anymore (removed outright by RN 0.85). Module authoring API is still open — Codegen-based TurboModules and newer alternatives are both live options with real tradeoffs, and your ADR should pick one and defend it, not just assert "New Architecture" and stop.
</details>

<details>
<summary>What replaced Flipper, and when did it become the default?</summary>

React Native DevTools — built on the Chrome DevTools Protocol, targeting Hermes, zero-config — became the default debugging experience starting with React Native 0.76. Flipper itself was deprecated as the default starting 0.73, dropped from templates in 0.74, and its GitHub repo was archived (read-only) on September 26, 2025.
</details>

<details>
<summary>Why is a monorepo workspace package usually the right call for the AppraisalPRO SDK, rather than a separately published npm package, at FIXD's current stage?</summary>

A separately published, semver'd package buys you consumer isolation and formal versioning — but it costs a release-coordination tax (publish, bump, re-install across consumers) that only pays off once there's a second real consumer. At FIXD's size (one app team, SDK not yet consumed elsewhere), that's solving a problem they don't have yet; a monorepo workspace package gets the same code-sharing benefit with far less process overhead, and can graduate to a published package later if a second consumer actually appears.
</details>

<details>
<summary>What happened to CodePush, and what's the 2026 default OTA answer for a greenfield RN app?</summary>

Microsoft retired App Center and the hosted CodePush service on March 31, 2025 (open-sourcing a standalone CodePush server first). For a 2026 greenfield app, EAS Update is the actively-developed default OTA path — but this fact should be re-verified at build time rather than memorized, since the OTA vendor landscape is exactly the kind of thing that keeps shifting.
</details>

## TL;DR

The 2018-you never had to make most of these decisions — Hera OnSite was one app, on the bridge, shipped by hand. The 2026 version of "start a greenfield RN app" means: treat New Architecture, Expo-with-prebuild, and React Native DevTools as *closed* forks you state and move past, then spend your real architectural judgment on the *open* ones — module authoring API, the SDK/app boundary and its versioning, monorepo shape, and TypeScript strictness. Build and release through EAS Build/Submit rather than a hand-rolled Jenkins pipeline (mechanics owned by the dedicated release guide, not repeated here), pick your OTA update path deliberately given CodePush's 2025 retirement, and use AI coding tools as fast drafting help you verify against current docs — not as a source of truth for a fact this fast-moving. Write the ADR set. Know which decisions you'd revisit. That combination — current on the settled stuff, opinionated on the live stuff, honest about your uncertainty — is what "own the architecture" actually looks like on day one.
