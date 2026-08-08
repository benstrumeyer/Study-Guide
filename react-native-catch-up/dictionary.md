---
title: React Native Catch-Up — Dictionary
tags: [react-native, mobile, new-architecture, catch-up, dictionary]
---

# React Native Catch-Up — From the 2018 Bridge to the 2026 New Architecture — DICTIONARY

> Every term Ben needs, defined in plain English, with a status marker so he never says a dead 2018-era term out
> loud in an interview. When a term was replaced, the entry says explicitly what replaced it and roughly when.

**How to read the markers:**
- **[Legacy — 2018 era]** — this is what Hera OnSite used. Real, historically accurate, but dead now. Fine to
  reference as "that's what I shipped with in 2018," never fine to imply it's current.
- **[Current]** — this is what a 2026 greenfield app uses today. Say this out loud.
- **[Legacy → Current]** — a direct replacement pair. The entry names both halves and roughly when the handoff
  happened, so Ben can hear either term and instantly know which era it belongs to.

Full spine: [L01](./lessons/L01-the-seven-year-gap.md) · [L02](./lessons/L02-hooks-and-typescript-component-layer.md) ·
[L03](./lessons/L03-why-the-bridge-died.md) · [L04](./lessons/L04-hermes-bridgeless-and-the-new-performance-model.md) ·
[L05](./lessons/L05-the-expo-renaissance.md) · [L06](./lessons/L06-the-library-layer-reset.md) ·
[L07](./lessons/L07-owning-the-sdk-turbomodules-and-codegen.md) ·
[L08](./lessons/L08-ble-permissions-and-the-background-lifecycle.md) ·
[L09](./lessons/L09-greenfield-architecture-and-shipping.md) · [L10](./lessons/L10-the-honest-narrative.md)

---

## Group 1 — The Architecture (bridge → JSI/Fabric/TurboModules)

**Bridge** — **[Legacy → Current: replaced by JSI, default cutover RN 0.76 (Oct 2024), old code fully deleted RN
0.85 (Apr 2026)]** — The original React Native communication layer. JS and native (Java/Kotlin, Obj-C/Swift) ran
in separate worlds and could never call each other directly; every call — a button tap, a native module method, a
UI update — was serialized to JSON, queued, and sent across an asynchronous "bridge" to the other side, then
deserialized. This is what Hera OnSite ran on in 2018-19. It caused real, felt lag: a noticeable delay between a
gesture and the native response, because everything paid a serialization tax. You'd have said "the bridge" in
2018; today the bridge doesn't exist in the codebase at all — RN 0.85 (April 2026) deleted it, so there's no
fallback, no compatibility shim, nothing to opt back into.

**Bridgeless mode** — **[Current]** — The end state where the app never instantiates the old bridge at all, not
even for legacy interop. As of RN 0.86 (June 2026), every new project starts fully bridgeless by default. It's the
practical proof that JSI's synchronous native calls have fully replaced the bridge's async message-passing.

**JSI (JavaScript Interface)** — **[Current — introduced ~2021, became the default foundation with RN 0.76]** —
A C++ layer that lets the JavaScript engine (Hermes) hold direct references to native C++/Java/Swift objects and
call their methods synchronously, in-process — no serialization, no queue, no async round-trip. JSI is the thing
that killed the bridge: everything else (Fabric, TurboModules) is built on top of it. Think of the bridge as
mailing letters between two buildings, and JSI as knocking down the wall between them.

**Fabric** — **[Current — default with RN 0.76]** — The new UI renderer, a from-scratch rewrite of how React
Native turns your component tree into actual native views. It implements React's reconciler natively in C++ so
layout and rendering can happen synchronously and support concurrent rendering (the same model modern React uses
on the web). It replaced the old, bridge-dependent UIManager rendering pipeline. You'd have said "the UI thread
was blocked by the bridge" in 2018; today you'd say "Fabric renders synchronously via JSI."

**TurboModules** — **[Legacy → Current: replaces NativeModules, default with RN 0.76]** — The new system for
writing native modules (the pieces of native code your JS calls into — camera access, Bluetooth, etc.). Unlike the
old NativeModules system, which eagerly loaded every registered native module at app startup (a real cost as an
app's native surface grew), TurboModules load lazily — only the first time JS actually calls into them — which
directly improves startup time. They're also strongly typed via Codegen instead of hand-written bridging glue.
This is the mechanism the FIXD job means when it says "native modules that bridge to our iOS and Android scanning
code."

**Codegen** — **[Current]** — A build-time tool that reads TypeScript (or Flow) type definitions for your native
module's interface and auto-generates the native-language glue code (C++/Java/Obj-C boilerplate) needed to wire a
TurboModule or Fabric component together. It replaces hand-written, error-prone bridging boilerplate with
generated, type-checked code — you write one TS interface, Codegen produces matching native scaffolding on both
platforms.

**Interop layer** — **[Legacy, now fully removed as of RN 0.85 (April 2026)]** — A temporary compatibility shim
that let old-style NativeModules and non-Fabric UI components keep working during the multi-year New Architecture
migration, even after Fabric/TurboModules became the default. It existed specifically so the ecosystem's huge
backlog of third-party libraries had time to migrate. As of RN 0.85, this shim is gone entirely — a library that
hasn't migrated to the New Architecture simply does not run.

**Shadow tree** — **[Current — Fabric concept]** — Fabric's internal, off-main-thread representation of your UI
layout tree, computed by Yoga, that gets diffed and committed to the real native view hierarchy. It's the
mechanism that lets layout calculation happen on a background thread without blocking the UI.

**Yoga** — **[Current, existed since ~2016 but its role changed]** — Meta's cross-platform C++ layout engine that
implements Flexbox for React Native (and other frameworks). It computes where every box goes given your
`style={{flex: ...}}` props. It predates the New Architecture but is now invoked from within Fabric's shadow tree
computation rather than across the bridge.

**Strict TypeScript API** — **[Current — RN 0.86, June 2026]** — RN's newest core API surface where types are
generated directly from source via Codegen rather than hand-maintained `.d.ts` files, eliminating drift between
the actual native implementation and its TypeScript types.

---

## Group 2 — The JS Engine and Debugging

**Hermes** — **[Current — became the default engine with RN 0.70, ~2022]** — Meta's own JavaScript engine, built
specifically for React Native, replacing JavaScriptCore as the default. Its headline feature is bytecode
precompilation: JS source is compiled to bytecode at build time instead of parsed and JIT-compiled on the device at
launch, which measurably improves cold-start Time to Interactive, especially on lower-end Android hardware.

**Hermes V1** — **[Current terminology, RN 0.76+]** — A later iteration of Hermes tuned specifically for the New
Architecture's bridgeless, JSI-driven execution model.

**Hades GC** — **[Current]** — Hermes's garbage collector, designed to do most of its work concurrently on a
background thread so garbage collection pauses don't cause dropped frames or visible jank on the JS thread.

**JavaScriptCore (JSC)** — **[Legacy — 2018 era default, replaced as RN's default by Hermes starting RN 0.70]** —
Apple's JS engine (also used in Safari), which was React Native's original default engine on both platforms. It
JIT-compiles JS at runtime rather than shipping precompiled bytecode, which is part of why Hermes overtook it for
mobile-specific startup performance. This is what Hera OnSite ran on. You'd have said "JSC" in 2018; today the
default is Hermes.

**Bytecode precompilation** — **[Current — a Hermes feature]** — Compiling JavaScript into a lower-level bytecode
format as part of the build step, so the device only has to load and execute bytecode at launch instead of
parsing and compiling raw JS source. This is Hermes's main lever on startup time.

**Time to Interactive (TTI)** — **[Current — a metric, framing shifted]** — How long from process start until the
app is actually usable (JS bundle loaded, first meaningful screen rendered, touch handlers live). In the 2018
bridge era this was reasoned about mostly in terms of bridge/JSON overhead; today it's reasoned about in terms of
Hermes bytecode load time, bridgeless startup, and Fabric's initial render.

**Metro** — **[Current, existed since ~2016 — role largely unchanged]** — React Native's JavaScript bundler and
dev server. Still the default bundler; the term itself didn't change, but its plugin surface (Expo's Metro config,
tree-shaking support) evolved alongside the rest of the toolchain.

**React Native DevTools** — **[Current — first stable in RN 0.76]** — The built-in debugger that replaced Flipper.
It connects Chrome or Edge DevTools directly to the Hermes engine inside the running app (opened by pressing `j`
in the Metro terminal) — no separate app to install, no plugin ecosystem to maintain. Gives you the familiar
Elements/Console/Network/Sources panels against your actual RN app.

**Flipper** — **[Legacy — 2018-ish era tool, deprecated starting RN 0.73 (~2023), removed from new templates RN
0.74, effectively dead by 2026]** — Meta's standalone desktop debugging app for React Native (and native
Android/iOS) that gave you a plugin-based inspector for network calls, layout, logs, and native module calls. It
required its own install and suffered chronic reliability problems. You'd have said "open Flipper" in 2018-2020;
today you'd say "open React Native DevTools."

**Chrome DevTools Protocol** — **[Current]** — The underlying protocol Chrome/Edge use to talk to a debuggable
JS runtime; React Native DevTools uses it to attach directly to Hermes, which is what makes the "just press j, no
install" experience possible.

---

## Group 3 — The Component Layer (class components → hooks/TS)

**Hooks** — **[Legacy → Current: introduced React 16.8, March 2019 — literally three months after Hera OnSite
shipped]** — Functions (`useState`, `useEffect`, etc.) that let function components hold state and side effects
without ever writing a class. This is the single biggest mental-model shift Ben missed by timing alone — see
[L02](./lessons/L02-hooks-and-typescript-component-layer.md) for the full rewrite exercise.

**useEffect** — **[Current]** — The hook for side effects (subscriptions, timers, native event listeners,
fetching) tied to a function component's render/dependency cycle, replacing the trio of `componentDidMount` /
`componentDidUpdate` / `componentWillUnmount`.

**useMemo / useCallback** — **[Current]** — Hooks that memoize a computed value (`useMemo`) or a function
reference (`useCallback`) across renders so children wrapped in `React.memo` don't re-render unnecessarily. There
was no function-component equivalent of this before hooks — class components leaned on `shouldComponentUpdate` or
`PureComponent` instead.

**Custom hooks** — **[Current]** — Your own function, named `useSomething`, that composes built-in hooks to share
stateful logic between components. Replaced the two older sharing patterns below.

**Higher-Order Component (HOC)** — **[Legacy — 2018-era pattern, still occasionally seen but displaced by custom
hooks]** — A function that takes a component and returns a new, wrapped component with extra props/behavior
injected (`withSomething(MyComponent)`). Was the standard way to share logic across components before hooks
existed. You'd have written a HOC in 2018 to share, say, authentication state; today you'd write a custom hook.

**Render props** — **[Legacy — 2018-era pattern, displaced by custom hooks]** — A pattern where a component takes
a function as a prop (often named `children` or `render`) and calls it to determine what to render, as a way of
sharing stateful logic without a HOC's wrapper-component overhead. Also displaced by custom hooks.

**PropTypes** — **[Legacy → Current: replaced by TypeScript]** — A runtime prop-validation library
(`Component.propTypes = {...}`) used to catch wrong-typed props during development, since 2018-era RN projects
were typically plain JavaScript. Modern greenfield RN apps use TypeScript instead, which catches the same class of
error at compile time (and far more) instead of at runtime.

**Class component lifecycle** — **[Legacy — 2018 era, displaced by hooks]** — The named lifecycle methods
(`componentDidMount`, `componentDidUpdate`, `componentWillUnmount`, `shouldComponentUpdate`) that class components
used to hook into mount/update/unmount. This is exactly what Hera OnSite's components were built with. Today's
function components use `useEffect` and friends to cover the same moments.

---

## Group 4 — Toolchain and Greenfield (bare RN vs. Expo)

**Expo Go** — **[Current — but scoped down over time]** — A pre-built, generic sandbox app you install from the
App Store/Play Store that can load and run pure-JS Expo projects instantly, no native build required. Great for
quick prototyping; cannot run a project with any custom native code (like a BLE SDK), because it ships a fixed
native binary you don't control.

**Development build** — **[Current]** — A custom version of the "Expo Go"-style dev client, built specifically
for your project, that includes your project's actual native modules (e.g., custom BLE code). This is what a
real Expo-based app with native code uses instead of Expo Go once it needs anything beyond the generic sandbox.

**Prebuild / Continuous Native Generation (CNG)** — **[Current]** — Expo's model where the `ios/` and `android/`
native project folders are treated as generated build artifacts, not hand-edited source — `npx expo prebuild`
(re)generates them from your `app.json`/`app.config` plus config plugins. This is the mechanism that replaced the
old all-or-nothing "eject" decision (see below) — you get native customization without permanently forking the
native folders.

**Config plugin** — **[Current]** — A small JS function that, at prebuild time, programmatically modifies the
generated native project (adds an entitlement, edits an Info.plist key, injects a Gradle dependency) so custom
native behavior survives being regenerated. This is how modern Expo projects add native capabilities without
manually hand-editing native files that CNG would otherwise overwrite.

**Inline native modules** — **[Current — an Expo Modules API term]** — Writing a small piece of native module code
directly inside an Expo project (versus publishing it as a separate package), using the Expo Modules API's
simplified authoring pattern.

**Ejecting (obsolete)** — **[Legacy — 2018-19 era Expo term, made obsolete by prebuild/CNG]** — The old, one-way
Expo escape hatch: running `expo eject` converted a managed Expo project into a bare RN project by generating
`ios/`/`android/` folders that you then owned and hand-maintained forever — there was no going back, and you lost
Expo's managed-workflow benefits. Prebuild replaced this with a repeatable, reversible regeneration process. You'd
have said "we ejected" in 2018-19; today you'd say "we ran prebuild" or simply "we use a development build."

**EAS Build** — **[Current]** — Expo Application Services' cloud build system: it produces signed iOS/Android
binaries (including ones with custom native code) without you needing a local Xcode/Android Studio toolchain or a
Mac for iOS builds. Recent EAS Build also supports build caching that can cut rebuild time substantially.

**EAS Submit** — **[Current]** — The EAS command that uploads a built binary directly to App Store Connect / Google
Play, automating what used to be a manual Xcode/Play Console upload step.

**EAS Update** — **[Current]** — Expo's over-the-air update service: ships JS-and-asset-only changes directly to
installed apps between store releases, without a new store review cycle. Cannot ship native code changes — those
still require a full build/submit/review cycle. See
[mobile-release-and-app-store](../mobile-release-and-app-store/_index.md) for the full OTA and store-review
picture.

**Expo Router** — **[Current]** — Expo's file-based routing system (folder structure = navigation structure,
Next.js-style) for universal (iOS/Android/web) navigation. As of Expo SDK 56 (May 2026), Expo Router moved to its
own native navigation implementation and dropped its dependency on React Navigation.

**Expo Modules API** — **[Current]** — Expo's own, higher-level authoring API for native modules, built on top of
JSI/TurboModules but with less boilerplate than hand-rolled Codegen + native glue. One of several competing ways to
author a native module in 2026, alongside raw TurboModules and Nitro Modules (see below) —
[L07](./lessons/L07-owning-the-sdk-turbomodules-and-codegen.md) covers the tradeoffs Ben needs to be able to
defend.

**Expo UI** — **[Current — production-ready as of Expo SDK 56, May 2026]** — Expo's library of native SwiftUI/
Jetpack Compose-backed UI components exposed to React Native, for teams that want truly native-rendered UI pieces
rather than JS-rendered-via-Fabric views.

---

## Group 5 — Navigation, Animation, Lists, and State

**React Navigation** — **[Current — v7 stable as of 2026, v8 in early development]** — The long-standing,
most widely used navigation library for React Native (stack/tab/drawer navigators). Still current and still the
default outside of Expo Router-only projects; Expo Router itself moved off it as an internal dependency in SDK 56,
but React Navigation remains a live, independently used library.

**Nitro Modules** — **[Current — an alternative to TurboModules, by Margelo]** — A third-party native-module
authoring framework built directly on JSI (bypassing Codegen's more general but slower path) that statically
generates C++/Swift/Kotlin bindings from a TypeScript interface via a tool called "Nitrogen." Benchmarked
significantly faster than both Expo Modules and TurboModules for performance-critical native code. Worth knowing
by name for a role like FIXD's, where the SDK's native bridging performance matters — it's a real competing choice
to plain TurboModules, not just Expo's abstraction.

**RCT_EXPORT_METHOD** — **[Legacy — 2018-era Obj-C macro for exposing a native method to the old bridge]** — The
macro used to mark an Objective-C method as callable from JS across the old bridge. Still exists in
interop-era codebases but is not how you expose methods in a Fabric/TurboModule-authored native module today,
where Codegen generates the equivalent typed glue from your TS spec.

**Bridging header** — **[Current, but scoped differently]** — The Objective-C header (`YourProject-Bridging-
Header.h`) that lets Swift code in an iOS project see Objective-C APIs (and vice versa). Still a real iOS/Swift
concept, unrelated to the "bridge" that JSI replaced — same word, different meaning, worth not conflating in an
interview.

**NativeEventEmitter** — **[Current]** — The RN API a native module uses to emit events (e.g., "device connected,"
"characteristic changed") up to JS listeners. Still current in the New Architecture, though TurboModules can also
expose typed event emitters via Codegen.

**Reanimated** — **[Current — major version 4, requires the New Architecture]** — The dominant animation library
for React Native. Reanimated 4 runs animation logic on the UI thread via worklets so it isn't blocked by JS-thread
work, and it now requires the New Architecture (no legacy-bridge fallback).

**Worklet** — **[Current]** — A small JS function marked to run on a separate thread (typically the UI thread)
instead of the main JS thread, so animations and gesture handling stay smooth even if the JS thread is busy. This
is Reanimated's core primitive.

**react-native-worklets** — **[Current — actively developed through mid-2026]** — The standalone package that now
provides the worklet runtime Reanimated depends on; recent releases add experimental Hermes bytecode worklets and
a stabilized "Bundle Mode" as the recommended way to author worklets.

**Gesture Handler** — **[Current]** — `react-native-gesture-handler`, the companion library that provides native-
driven (not JS-thread) gesture recognition (pan, pinch, tap, swipe), commonly paired with Reanimated for
gesture-driven animations.

**FlashList** — **[Current — v2 requires the New Architecture]** — Shopify's high-performance list component, a
drop-in-ish replacement for FlatList that recycles views instead of mounting/unmounting them, giving large lists a
big performance win. FlashList v2 is a ground-up rewrite that auto-sizes items and only runs on the New
Architecture.

**FlatList** — **[Current, still the RN-core default]** — React Native's built-in virtualized list component. Not
legacy — still fine and still current for lists under a few hundred items — but for large/complex lists FlashList
is the 2026 recommendation.

**TanStack Query** — **[Current — the modern default for server state]** — (Formerly React Query.) A library for
fetching, caching, and syncing server data, handling loading/error/refetch/cache-invalidation concerns that used
to be hand-rolled with `useEffect` + manual state, or stuffed into Redux.

**Redux Thunk / Saga** — **[Legacy — 2018-era default for async state, mostly displaced]** — The standard 2018-era
approach to handling async logic (API calls) inside Redux, via middleware (Thunk = plain async functions
dispatched as actions; Saga = generator-function-based side-effect management). Displaced for most server-state
use cases by TanStack Query, and for general client state by lighter tools like Zustand.

**Zustand** — **[Current — a common lightweight-state default]** — A minimal, hook-based global state library that
displaced a lot of Redux boilerplate for pure client-side (non-server) state, without Redux's action/reducer/
middleware ceremony.

**Motion (formerly Framer Motion)** — **[Legacy → Current: renamed mid-2025]** — A popular animation library;
Framer Motion became an independent project and was renamed Motion in 2025, with the package renamed from
`framer-motion` to `motion` and imports moving to `motion/react`. Primarily a web/React library — worth knowing the
naming history so Ben doesn't say the old name in an interview, but Reanimated (not Motion) is the RN-native
animation default.

---

## Group 6 — Bluetooth Low Energy (BLE) and OBD-II — core to the FIXD role

**BLE (Bluetooth Low Energy)** — **[Current — the wire protocol FIXD's OBD-II scanner almost certainly uses]** —
A low-power Bluetooth variant designed for small, battery-constrained peripherals (sensors, wearables, and — in
FIXD's case — a car-plugged OBD-II scanner) that send small amounts of data intermittently rather than streaming
continuously like classic Bluetooth (e.g. audio).

**GATT (Generic Attribute Profile)** — **[Current]** — The standard structure BLE devices use to organize the
data they expose: a hierarchy of Services (a functional grouping) containing Characteristics (individual readable/
writable/notifiable data points). This is the vocabulary you'd use to describe how you'd read scan data off an
OBD-II BLE peripheral.

**Peripheral / Central** — **[Current]** — BLE's two roles: the Peripheral advertises itself and holds data (the
OBD-II dongle); the Central scans for and connects to peripherals (the phone running the RN app). Standard
terminology on both iOS (Core Bluetooth) and Android.

**Characteristic** — **[Current]** — A single named data value within a GATT Service — e.g., one characteristic
might hold the current diagnostic trouble code, another the connection status.

**Notify (subscription)** — **[Current]** — A BLE mode where the Central subscribes to a Characteristic and the
Peripheral proactively pushes updates when the value changes, rather than the Central having to repeatedly poll by
reading. This is the typical pattern for a live sensor feed.

**Core Bluetooth** — **[Current — iOS-specific]** — Apple's native BLE framework on iOS; a native module bridging
BLE on iOS ultimately wraps Core Bluetooth APIs in Swift/Obj-C.

**State restoration** — **[Current — iOS-specific BLE concept]** — Core Bluetooth's mechanism for letting iOS
relaunch your app in the background and hand back an active BLE connection/scan state after the OS has killed and
restarted the process (e.g., after a long backgrounding period) — central to designing a BLE connection that
survives backgrounding, which [L08](./lessons/L08-ble-permissions-and-the-background-lifecycle.md) covers in
depth.

**BLUETOOTH_SCAN / BLUETOOTH_CONNECT** — **[Current — Android 12+ runtime permissions]** — The two Android
runtime permissions introduced in Android 12 that replaced the older blanket requirement of location permission
for any BLE scanning. `BLUETOOTH_SCAN` covers discovering nearby devices; `BLUETOOTH_CONNECT` covers connecting to
and communicating with an already-paired/bonded device. Both must be explicitly requested from the user at
runtime, same as any other dangerous Android permission.

**neverForLocation** — **[Current — Android 12+ manifest flag]** — A manifest flag (`android:usesPermissionFlags
="neverForLocation"`) an app can declare alongside `BLUETOOTH_SCAN` to assert it never derives physical location
from BLE scan results — which lets the app scan for BLE devices (like an OBD-II dongle) without also having to
request Android's location permission, as older Android versions required.

**OBD-II** — **[Current — automotive standard, not RN-specific, but core context for the FIXD role]** — The
On-Board Diagnostics standard mandated on cars for reading engine/emissions diagnostic data and trouble codes. This
is what FIXD's hardware scanner plugs into and what AppraisalPRO's whole product is built around — the app's job
is to turn a BLE-delivered OBD-II read into a dealer-facing repair-cost estimate.

---

## Group 7 — Shipping and the Interview Artifact

**Over-the-air (OTA) update** — **[Current]** — Pushing a JS/asset-only update directly to installed apps without
going through app-store review (via EAS Update or similar), as distinct from a full native binary release. See
[mobile-release-and-app-store](../mobile-release-and-app-store/_index.md) for the full mechanics, staged
rollout, and its real limits (no native code changes).

**Architecture Decision Record (ADR)** — **[Current, general engineering practice]** — A short, dated written
record of a significant technical decision, the alternatives considered, and why one was chosen — the artifact
format [L09](./lessons/L09-greenfield-architecture-and-shipping.md) has Ben produce for the greenfield SDK
architecture exercise.

**Agency spine** — **[General interview-narrative term, not RN-specific]** — The through-line of a STAR story that
foregrounds what *you* decided and did, not just what happened around you — see
interview-stories for the full story-bank technique.

**STAR narrative** — **[General interview-narrative term, not RN-specific]** — Situation / Task / Action / Result —
the standard structure for behavioral interview answers. [L10](./lessons/L10-the-honest-narrative.md) is where
Ben builds the honest, unhedged version of the Hera OnSite story plus the "here's the gap and here's how I closed
it" narrative using this structure.

---

## TL;DR — the fast lookup

| Say this in 2026 | Not this (2018-era) |
|---|---|
| JSI, Fabric, TurboModules | "the bridge" |
| Hermes | JavaScriptCore / JSC |
| React Native DevTools | Flipper |
| hooks + TypeScript | class lifecycle methods + PropTypes |
| prebuild / development build | "ejecting" |
| Codegen-generated glue | hand-written `RCT_EXPORT_METHOD` bridging |
| Reanimated + worklets | Animated API on the JS thread (unqualified) |
| FlashList (for big lists) | FlatList (for everything, unquestioned) |
| React Navigation v7 / Expo Router | React Navigation v3-5 era patterns |
| Motion | Framer Motion |
| BLUETOOTH_SCAN / BLUETOOTH_CONNECT + neverForLocation | blanket ACCESS_FINE_LOCATION for BLE |

Sources consulted while verifying this dictionary (July 2026):
- [About the New Architecture — reactnative.dev](https://reactnative.dev/architecture/landing-page)
- [React Native 0.85: What the Bridge Removal Means — Ninetwothree](https://www.ninetwothree.co/blog/react-native-0-85-bridge-removal)
- [Expo Changelog — expo.dev](https://expo.dev/changelog)
- [Expo SDK 54 changelog — expo.dev](https://expo.dev/changelog/sdk-54)
- [react-native-reanimated releases — GitHub](https://github.com/software-mansion/react-native-reanimated/releases)
- [react-native-worklets changelog — Software Mansion](https://swmansion.com/changelog/react-native-worklets/)
- [React Navigation 8.0 progress report](https://reactnavigation.org/blog/2026/03/10/react-navigation-8.0-march-progress/)
- [Nitro Modules — nitro.margelo.com](https://nitro.margelo.com/)
- [React Native DevTools — reactnative.dev](https://reactnative.dev/docs/react-native-devtools)
- [Long Live Flipper, All Hail The New Debugger — Aswin S](https://aswin-s.com/blogs/long-live-flipper)
- [FlashList — Shopify GitHub](https://github.com/shopify/flash-list)
- [Framer Motion is now independent, introducing Motion — motion.dev](https://motion.dev/blog/framer-motion-is-now-independent-introducing-motion)
- [Bluetooth permissions — Android Developers](https://developer.android.com/develop/connectivity/bluetooth/bt-permissions)
