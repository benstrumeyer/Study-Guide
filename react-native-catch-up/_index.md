---
title: "React Native Catch-Up — From the 2018 Bridge to the 2026 New Architecture"
tags: [react-native, mobile, new-architecture, catch-up, ladder, index]
---

# React Native Catch-Up — From the 2018 Bridge to the 2026 New Architecture

You shipped production React Native once, on Hera OnSite at DWM, from February 2018 to June 2019. Then you spent seven years doing web and desktop work, and the entire mobile platform underneath you was rebuilt. Hooks landed in RN 0.59 in March 2019 — three months before you left. Hermes was announced in July 2019 — one month after you left. Everything else (Fabric, TurboModules, Codegen, bridgeless, the Expo/EAS renaissance, Reanimated worklets, the death of Flipper) happened entirely in your absence, and as of RN 0.82 in October 2025 the bridge you actually built against cannot be turned back on at all. This guide is not a React Native course — the general ladder already exists at [React Native](../react-native/_index.md) and the shipping ladder at [Mobile Release & App Store](../mobile-release-and-app-store/_index.md). This is the DELTA only: exactly what changed, what you must relearn, what your Swift and Kotlin actually buy you when the job is bridging to native BLE scanning code, and — at Rung 10 — how to say all of it out loud to a CTO honestly, including the part where you have not shipped production React Native since 2019.

**Who this is for:** an engineer who shipped production React Native on the **old bridge** (2018–19) and stopped —
and now needs to own a greenfield RN app and a native-module SDK. This guide is the **delta**, not a React Native
course. It assumes you already know React and TypeScript well.

**What this guide deliberately does NOT do:**
- Teach React Native from scratch → that's [React Native](../react-native/_index.md) (its
  [L08](../react-native/lessons/L08-native-modules-and-the-new-architecture.md) teaches JSI/TurboModules/Fabric ground-up).
- Teach store shipping → that's [Mobile Release & the App Store](../mobile-release-and-app-store/_index.md).
- Teach TypeScript or React → [TypeScript](../typescript/_index.md), [React](../react/_index.md).

## Start here

| | |
|---|---|
| [Rubric](./rubric.md) | Rate yourself 1–10 — honestly. How much of the delta have you actually closed? |
| [Concepts](./concepts.md) | The route up — the 10 rungs and why each one changed. |
| [Dictionary](./dictionary.md) | Every term, marked **[Legacy]** / **[Current]** so you never say a dead word out loud. |
| [High-level lesson](./high-level-lesson.md) | The whole guide as one file — paste into mobile Claude for voice Q&A. |

## The ladder

| Rung | Tier | Lesson | Handle |
|---|---|---|---|
| 1 | Beginner | [The Seven-Year Gap — Mapping What Actually Changed](./lessons/L01-the-seven-year-gap.md) | can-draw-the-2019-to-2026-delta-timeline-from-memory-and-locate-his-own-knowledge-boundary-on-it |
| 2 | Beginner | [Hooks and TypeScript — The Component Layer He Missed by Three Months](./lessons/L02-hooks-and-typescript-component-layer.md) | can-rewrite-a-2018-era-class-component-with-lifecycle-methods-into-a-typed-hooks-function-component-and-explain-why-the-mental-model-changed |
| 3 | Novice | [Why the Bridge Died — JSI, Fabric, TurboModules, and Codegen](./lessons/L03-why-the-bridge-died.md) | can-explain-to-a-cto-what-was-wrong-with-the-2018-bridge-and-what-jsi-replaced-it-with-without-reciting-marketing-copy |
| 4 | Novice | [The Runtime Underneath — Hermes, Bridgeless, and a New Performance Model](./lessons/L04-hermes-bridgeless-and-the-new-performance-model.md) | can-reason-about-startup-time-and-frame-drops-using-the-2026-runtime-model-rather-than-2018-bridge-heuristics |
| 5 | Intermediate | [The Expo Renaissance — Prebuild, Config Plugins, EAS, and the Death of a False Binary](./lessons/L05-the-expo-renaissance.md) | can-make-and-defend-a-greenfield-toolchain-decision-for-an-app-that-must-ship-custom-native-ble-code |
| 6 | Intermediate | [The Library Layer Reset — Navigation, Server State, Animation, and Lists](./lessons/L06-the-library-layer-reset.md) | can-name-the-2026-default-library-for-each-major-concern-and-explain-what-it-displaced-and-why |
| 7 | Advanced | [Owning the SDK — TurboModules, Codegen, and Bridging to Swift and Kotlin](./lessons/L07-owning-the-sdk-turbomodules-and-codegen.md) | can-author-a-typed-native-module-from-spec-to-generated-glue-to-swift-and-kotlin-implementation-and-choose-defensibly-among-the-competing-authoring-apis |
| 8 | Advanced | [The Hard Part Nobody Warns You About — BLE, Permissions, and the Background Lifecycle](./lessons/L08-ble-permissions-and-the-background-lifecycle.md) | can-design-a-ble-connection-lifecycle-that-survives-permissions-backgrounding-reconnection-and-partial-failure-on-both-platforms |
| 9 | Expert | [Greenfield Architecture and Shipping in 2026](./lessons/L09-greenfield-architecture-and-shipping.md) | can-write-the-opening-architecture-doc-for-a-greenfield-rn-app-plus-sdk-and-defend-every-decision-including-the-ones-he-would-revisit |
| 10 | Expert | [The Honest Narrative — Speaking About a Seven-Year Gap Without Inflating It](./lessons/L10-the-honest-narrative.md) | can-tell-the-real-hera-onsite-story-state-the-gap-unhedged-and-architect-their-sdk-live-without-a-single-inflated-claim |

## Related

- [React Native](../react-native/_index.md) — the general ladder this one refuses to duplicate
- [Mobile Release & the App Store](../mobile-release-and-app-store/_index.md) — signing, review, OTA, staged rollout
- Interview Stories — the story bank (DWM / Hera OnSite lives there)
- Interview Questions — one document per interviewer
- Interviewing Mastery — the agency spine, tells, running the room
