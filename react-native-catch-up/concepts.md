---
title: React Native Catch-Up — From the 2018 Bridge to the 2026 New Architecture — CONCEPTS Ladder
tags: [react-native, mobile, new-architecture, catch-up, concepts, ladder]
---

# React Native Catch-Up — From the 2018 Bridge to the 2026 New Architecture — CONCEPTS Ladder

You shipped production React Native once, on Hera OnSite at DWM, from February 2018 to June 2019. Then you spent
seven years doing web and desktop work, and the entire mobile platform underneath you was rebuilt. Hooks landed in
RN 0.59 in March 2019 — three months before you left. Hermes was announced in July 2019 — one month after you left.
Everything else (Fabric, TurboModules, Codegen, bridgeless, the Expo/EAS renaissance, Reanimated worklets, the death
of Flipper) happened entirely in your absence, and as of RN 0.82 in October 2025 the bridge you actually built
against cannot be turned back on at all. This guide is not a React Native course — the general ladder already
exists at [React Native](../react-native/_index.md) and the shipping ladder at
[Mobile Release & App Store](../mobile-release-and-app-store/_index.md). This is the DELTA only: exactly what
changed, what you must relearn, what your Swift and Kotlin actually buy you when the job is bridging to native BLE
scanning code, and — at Rung 10 — how to say all of it out loud to a CTO honestly, including the part where you
have not shipped production React Native since 2019.

This is a **delta ladder**. Every rung below names something that changed, or didn't exist yet, between June 2019
and July 2026. It deliberately does not re-teach React Native fundamentals, TypeScript, React, navigation, state
management, or app-store shipping mechanics from scratch — those live in the general ladders this guide cross-links
throughout. If a rung feels thin on "how do I actually build a screen," that's intentional: go read the general
[React Native](../react-native/_index.md) ladder for that, and come back here for what's specifically different
from what you knew.

---

## 1. [Beginner] The Seven-Year Gap — Mapping What Actually Changed

**Cluster:** Orientation

You cannot decide what to relearn until you can see, precisely, where your knowledge stops. This rung builds a
verified timeline of every architectural release between the day you left DWM and today, so the rest of the guide
has a spine to hang off of. Hooks shipped in RN 0.59 (March 2019), three months before you left — you may have
brushed against them but almost certainly shipped Hera OnSite in classes. Hermes was announced in July 2019, one
month after you left — Hera OnSite ran on JavaScriptCore, full stop. From there the New Architecture rolled out in
stages over years: Hermes became the default engine in 0.70 (September 2022); 0.74 (April 22, 2024) made bridgeless
mode the default **when the New Architecture was enabled** — which was still opt-in, so a stock app was *still on
the bridge*; 0.76 (October 23, 2024) is the release that actually flipped the world, enabling the New Architecture
by default and declaring it production-ready; 0.80 (June 12, 2025) froze the Legacy Architecture — no more bugfixes
or features land on it, and the framework starts warning you off it; 0.82 (October 8, 2025, "A New Era") made the
New Architecture the *only* architecture — setting `newArchEnabled=false` on Android or `RCT_NEW_ARCH_ENABLED=0` on
iOS is now simply ignored. Note the precision here, because it's the kind of thing an interviewer corrects you on:
0.82 **disabled** the escape hatch but did **not** delete the legacy code — the release post is explicit that no
Legacy Architecture APIs were removed in 0.82 and that removal would only *begin* in the next version, with the
interop layers staying "for the foreseeable future." 0.84 (February 11, 2026) made Hermes V1 the default engine on
both platforms and removed the Legacy Architecture's remaining scaffolding entirely, shipping precompiled iOS
binaries; 0.86 (June 11, 2026) is current as of this writing, focused on stability (Android 15+ edge-to-edge
support, DevTools light/dark emulation) and notably marks the React Native repository's move from the `facebook`
GitHub org to the new independent `react` org under the React Foundation. Treat every version number in this guide
as perishable — re-verify against reactnative.dev/blog before repeating any of it in an interview, because this
ecosystem does not sit still.

The framing that matters more than any single date: your muscle memory doesn't just predate a few features, it
targets a runtime that no longer exists and literally cannot be re-enabled. There is no flag, no downgrade path,
no "well actually the old way still works if you." The bridge is gone. That's a stronger and cleaner story than
"I'm a little rusty" — it's "I built on a bridge that was deliberately and completely deleted, here is exactly
what happened between then and now."

**Produce the artifact:** build a self-inventory table with one row per item above (Hooks, Hermes, Fabric,
TurboModules, Codegen, bridgeless, Expo/EAS renaissance, Reanimated worklets, the New Architecture becoming
mandatory) and mark each row honestly: "shipped it," "read about it," or "never touched it." For anything about
Hera OnSite itself you cannot verify — did it ship to the App Store or Play Store, how many contractors used it,
whether it had custom native modules, whether it worked offline — write an explicit `[Ben: confirm the real ...]`
placeholder rather than guessing. Cross-link [React Native](../react-native/_index.md) as the place to fill any
genuine fundamentals gap this inventory surfaces; that ladder is not duplicated here.

**Handle:** can-draw-the-2019-to-2026-delta-timeline-from-memory-and-locate-his-own-knowledge-boundary-on-it

---

## 2. [Beginner] Hooks and TypeScript — The Component Layer He Missed by Three Months

**Cluster:** Language & Component Layer

You left DWM in June 2019, right as Hooks (RN 0.59, March 2019) landed but well before they became the industry
default — so your production instinct is almost certainly classes: `componentDidMount`, `componentWillReceiveProps`,
`setState` callbacks, PropTypes for runtime type checks. The delta this rung closes isn't syntax, it's a mental
model swap. Class lifecycle methods think in scheduled moments — "when this component mounts, do X; when this prop
changes, do Y" — like a factory with shift bells that ring at fixed times regardless of what's actually true on the
floor. Hooks, specifically `useEffect`, think in continuous synchronization — "keep this side effect in sync with
these values, whatever they currently are" — like a thermostat that doesn't care when it last ran, only whether the
room currently matches the setpoint. Treating `useEffect` as a renamed `componentDidMount` is *the* classic
returning-developer bug: forgetting the dependency array, missing cleanup, or effects re-running because a value
changed identity are all symptoms of thinking in lifecycle-moments instead of synchronization. Learn the rules of
hooks (top-level calls only, consistent order), `useCallback`/`useMemo`/`useRef` as tools for controlling identity
and mutable escape hatches, and custom hooks as the reuse primitive that displaced higher-order components and
render props entirely — if you remember HOCs as the answer to "how do I share logic," that answer is stale.

TypeScript underwent a parallel shift: in 2018 it was optional and often skipped under deadline pressure; by the
mid-2020s it is the default in the RN template, and the ecosystem has been moving further — toward Codegen
generating types directly from a typed native-module spec (the framework's "Strict TypeScript API" direction)
rather than hand-maintained `.d.ts` files that drift from the code they describe. Verify the current template's
TypeScript posture before asserting specifics; it has kept moving.

**Produce the artifact:** take a screen genuinely shaped like something you built at DWM — reconstruct it from
Hera OnSite's job-tracking or billing flow if you can recall its shape, marking anything you're not sure of with
`[Ben: confirm the real ...]` — and port it from a 2018-style class component to a typed function component with
hooks. Do this for real code, not a toy counter example.

This rung does not re-teach TypeScript or React generally — cross-link [TypeScript](../typescript/_index.md)
and [React](../react/_index.md) for anything beyond the hooks-specific delta.

**Handle:** can-rewrite-a-2018-era-class-component-with-lifecycle-methods-into-a-typed-hooks-function-component-and-explain-why-the-mental-model-changed

---

## 3. [Novice] Why the Bridge Died — JSI, Fabric, TurboModules, and Codegen

**Cluster:** The New Architecture

This is the conceptual centerpiece of the whole guide, and the rung most likely to get probed directly in a FIXD
interview, because you literally built on the thing that got deleted. Start from what you actually lived through:
the 2018 bridge was asynchronous, batched, and JSON-serialized — every call crossing between JS and native was a
message, serialized to a string, pushed onto a queue, and processed in a separate hop, both directions. That's why
scroll-driven interactions stuttered and why any gesture-linked animation had to be faked with `useNativeDriver`
workarounds rather than actually running in sync with touch. You didn't read about that problem, you fought it.

The replacement, piece by piece: JSI (JavaScript Interface) is a lightweight C++ interface that lets JavaScript
hold a direct reference to a native C++ object and call it synchronously, in-process — no serialization, no queue,
no round trip. Fabric is the rewritten UI renderer built on that same shared C++ core, with a shadow tree designed
to be compatible with concurrent React (interruptible, priority-aware rendering) rather than bolted onto a
synchronous-only model. TurboModules are native modules that load lazily (only when first used, not all at app
boot) and are statically typed against a spec instead of resolved by string lookup at runtime. Codegen is the tool
that reads a typed JS/TS module spec and generates the matching C++/Objective-C/Java glue on both sides, so the JS
contract and the native implementation cannot silently drift apart — the exact failure mode of hand-written bridging
code, where a typo'd method name just silently did nothing at runtime.

There was an interop layer that let legacy (old-architecture-style) modules keep working during the migration
window — that escape hatch is now gone; as of 0.82, the opt-out flags that used to re-enable the old bridge are
simply ignored.

> **Common misconception:** "The New Architecture is basically a performance optimization for the old app." It
> isn't. It's a different threading and ownership model — native objects can now be held and called from the JS
> thread directly, rendering can be interrupted and reprioritized, and modules resolve lazily instead of all
> loading at startup. Performance is a downstream *effect* of that change, not the change itself.

Do not re-teach this from first principles here — [React Native L08](../react-native/lessons/L08-native-modules-and-the-new-architecture.md)
already does that job thoroughly. This rung's job is narrower and more valuable: turning "I built on the bridge"
into a precise, credible narrative — you felt the exact pain JSI, Fabric, TurboModules, and Codegen were each built
to solve, which is a genuine asset almost no candidate under thirty-five has.

**Produce the artifact:** write the two-minute version of this story you'd actually say out loud to a CTO — the
bridge's specific failure mode you personally hit, named precisely (serialization cost, async round trips, no
synchronous native calls), followed by which New Architecture piece answers each one.

**Handle:** can-explain-to-a-cto-what-was-wrong-with-the-2018-bridge-and-what-jsi-replaced-it-with-without-reciting-marketing-copy

---

## 4. [Novice] The Runtime Underneath — Hermes, Bridgeless, and a New Performance Model

**Cluster:** The New Architecture

Hermes was announced in July 2019 — one month after you left DWM — so Hera OnSite ran on JavaScriptCore, and every
performance instinct you formed was shaped by an engine React Native has since moved away from entirely. Hermes is
a mobile-first JS engine that compiles to bytecode ahead of time (at build), instead of parsing and compiling
JavaScript source on every app launch — which is most of why startup time (TTI) improved and memory use dropped
versus JSC. It runs its own concurrent garbage collector (Hades) tuned to avoid the long pause-the-world GC stalls
that used to show up as dropped frames. Hermes became the default engine in 0.70 (2022), and in 0.84
(February 11, 2026) "Hermes V1" — a rewritten compiler and bytecode format with an improved JIT — became the
default over the original Hermes, reportedly delivering roughly 10–15% TTI improvements on complex views; verify
Hermes V1's exact current status and any remaining JSC support before asserting specifics, since this keeps moving.

Bridgeless mode is the second half of the runtime delta: it became the default in 0.74 *for apps with the New
Architecture enabled*, became the real-world default in 0.76 when the New Architecture itself went default, and as
of 0.82 it's the only mode — the opt-out flags are ignored. Say "disabled," not "deleted": 0.82 explicitly kept the
Legacy Architecture APIs in the codebase and scheduled their removal to *start* in the following version.

The payoff of learning this precisely: your 2018 debugging heuristics are not just outdated, they're actively
wrong now. "Reduce bridge traffic" and "batch your native calls" were the correct, load-bearing advice in a world
where every native call was a serialized message on a queue. In a bridgeless app with synchronous JSI calls, that
advice is close to meaningless — the actual costs shifted to things like JS thread work, Fabric's layout/commit
cost, and bundle size/startup compilation, not message-passing overhead. Walking into 2026 still optimizing for
"fewer bridge calls" is a tell that you haven't updated the model, not that you're being careful.

**Produce the artifact:** a written two-column table, "my 2018 perf heuristic" vs. "what's actually true in a
2026 bridgeless/Hermes-V1 app," with each row justified in a sentence — not just asserted.

Cross-link [React Native L05](../react-native/lessons/L05-lists-and-rendering-performance.md) for list-specific
performance work rather than re-teaching it here.

**Handle:** can-reason-about-startup-time-and-frame-drops-using-the-2026-runtime-model-rather-than-2018-bridge-heuristics

---

## 5. [Intermediate] The Expo Renaissance — Prebuild, Config Plugins, EAS, and the Death of a False Binary

**Cluster:** Toolchain & Greenfield

In 2018, "Expo vs. bare React Native" was a real and painful fork: Expo meant a managed sandbox with no room for
custom native code, and the moment your app needed something Expo's managed runtime didn't expose — which any
BLE-scanning app needs immediately — you "ejected" into bare RN and gave up the managed tooling for good. That
binary decision no longer exists, and the instinct to say "we need native modules, so Expo is out" is arguably the
single most dated opinion you could voice in a FIXD interview, given that FIXD's whole SDK is native BLE modules.

What replaced it is continuous native generation. `prebuild` regenerates the `ios/` and `android/` native project
directories from your app config on demand, instead of you hand-maintaining checked-in native projects forever.
Config plugins are small, composable functions that programmatically modify the generated native project (add a
permission string, register a native module, tweak an Info.plist key) so that regeneration doesn't wipe out
customizations. Development builds — a custom build of your own app with the Expo dev-client baked in — replace
Expo Go for any app that needs custom native code, which is now the normal path, not a fallback. EAS Build, Submit,
and Update are Expo's managed cloud CI for building, store submission, and over-the-air JS updates.

Verify current specifics before repeating them, as this moves fast: SDK 54 was the last release supporting the
Legacy Architecture; SDK 55 removed the `newArchEnabled` config option entirely (there's nothing left to opt out
of); SDK 56 shipped inline native modules (write Swift/Kotlin files directly inside your project, with TypeScript
interfaces generated for you, no separate module package needed), a stable Expo UI (SwiftUI/Jetpack Compose native
primitives available from JS), and forked the pieces of React Navigation that `expo-router` depends on (see
Rung 6); SDK 57 tracks RN 0.86 — re-check expo.dev/changelog before quoting any of this as current.

**Produce the artifact:** a written toolchain ADR for a hypothetical AppraisalPRO-shaped app that must own custom
BLE native code end to end — take an actual position (Expo with prebuild + dev builds + inline or standalone
native modules, vs. bare RN) and defend the real tradeoffs, not a hedge.

Cross-link [React Native L06](../react-native/lessons/L06-platform-differences-and-the-expo-vs-bare-decision.md)
and [Design Docs & ADRs](../design-docs-adrs/_index.md).

**Handle:** can-make-and-defend-a-greenfield-toolchain-decision-for-an-app-that-must-ship-custom-native-ble-code

---

## 6. [Intermediate] The Library Layer Reset — Navigation, Server State, Animation, and Lists

**Cluster:** Toolchain & Greenfield

Nearly every library you reached for reflexively in 2018 has been displaced by something built on the New
Architecture's capabilities, and naming a dead default out loud is an instant, avoidable credibility leak in a
senior interview. Four resets to know cold.

**Navigation:** React Navigation is still central, but a significant 2026 development is that Expo Router — the
file-based router most new Expo apps use — forked the internal pieces of React Navigation it depends on, and
`expo-router` no longer lists `@react-navigation/*` as a dependency at all. That means `@react-navigation/*` imports
do not simply coexist with a modern Expo Router app without migration; Expo ships a codemod that rewrites those
imports to `expo-router/react-navigation`, and the runtime API (`<Stack>`, `<Tabs>`, file-based routing) is
unchanged. Verify current majors and the exact fork boundary before asserting specifics in an interview.

**Server state:** the 2018 reflex — hand-rolled Redux with thunks or sagas manually tracking loading/error/data
flags for every request — has been broadly displaced by TanStack Query, which treats server data as a cache with
its own lifecycle (staleness, refetch, invalidation) rather than state you manually synchronize. Client-only state
(UI toggles, ephemeral form state) shrank correspondingly to something lightweight like Zustand instead of a global
Redux store.

**Animation:** Reanimated 2 introduced worklets — functions that run on the UI thread instead of the JS thread —
which is precisely the mechanism that finally solved the bridge-era jank you fought directly. Reanimated 4 is the
first stable release of that next generation; the worklets runtime was split out into its own
`react-native-worklets` package (a dependency of Reanimated 4, requiring its own Babel plugin entry), and Reanimated
4 added a declarative, CSS-compatible animation API alongside the imperative worklet API. RN 0.82 also shipped a
newer animation backend under the hood — verify the current major and interaction before asserting details. Also
note, so you never misname it in conversation: on the web side, `framer-motion` became the independent `motion`
package in November 2024 (import from `motion/react` now) — not directly relevant to RN, but the kind of stale
name that outs a candidate as behind.

**Lists:** FlashList v2 is a ground-up, New-Architecture-only rewrite (it will not run on the old architecture at
all) that measures items synchronously via the New Architecture's layout capabilities and no longer requires you to
estimate item sizes — a real pain point in FlashList v1 and in `FlatList` before it.

**Produce the artifact:** a "my 2018 default → the 2026 default → why it changed" table covering all four areas
above, each row defensible in one or two sentences, not just a name-drop.

Cross-link [React Native L03](../react-native/lessons/L03-navigation-and-multi-screen-architecture.md),
[L04](../react-native/lessons/L04-state-data-fetching-and-async.md), and
[L07](../react-native/lessons/L07-gestures-and-animation-with-reanimated.md).

**Handle:** can-name-the-2026-default-library-for-each-major-concern-and-explain-what-it-displaced-and-why

---

## 7. [Advanced] Owning the SDK — TurboModules, Codegen, and Bridging to Swift and Kotlin

**Cluster:** Native SDK Ownership

This rung maps almost exactly onto the job FIXD is actually hiring for — "build and maintain our React Native SDK,
including the native modules that bridge to our iOS and Android scanning code" — and it's where you have a real,
underappreciated edge: your resume lists Swift + SwiftUI and Kotlin + Compose. The native side of this job is not
foreign to you. Only the binding layer between JS and that native code has changed shape.

The authoring loop, concretely: write a TypeScript spec describing the module's methods, types, and events; run
Codegen against it to produce the native interface stubs (Objective-C/Swift protocol conformance on iOS, a Java/
Kotlin interface on Android); implement the actual logic in Swift and Kotlin against those generated interfaces;
wire the module up for autolinking. Because the JS spec and the native signatures are generated from the same
source, they cannot silently drift the way your 2018 bridging code could — contrast that directly with what you
actually did at DWM: `RCT_EXPORT_METHOD` macros, hand-written bridging headers, manual type marshaling between JS
and Objective-C, and a typo'd method or argument name failing silently at runtime instead of at compile time.

There's a real three-way architectural choice to make and defend here, not just one "correct" answer. TurboModules
are the framework-native, dependency-free primitive — no extra package, maximum long-term stability, more
boilerplate. The Expo Modules API trades some of that raw control for real ergonomic wins — noticeably less
boilerplate in the Swift/Kotlin implementation, tighter integration with Expo's config-plugin and prebuild model.
Nitro Modules (from the `react-native-nitro-modules` package) target near-zero-overhead JSI bindings generated by
its "Nitrogen" codegen from TypeScript interfaces, aimed at performance-critical native surfaces; treat its
benchmark claims as vendor-reported rather than settled fact, and note it is still pre-1.0 as of mid-2026 —
actively developed, not yet a boring, universally battle-tested default the way TurboModules is. For an SDK meant
to bridge to real-time BLE sensor streaming, the performance ceiling argument for Nitro is plausible; the maturity
argument against it (pre-1.0, smaller ecosystem, fewer battle scars) is equally real, and a senior engineer should
be able to hold both at once rather than picking the trendy answer.

**Produce the artifact:** a real spec-to-implementation module, however small (even a single method that returns a
device's Bluetooth-adapter state), taken all the way from TypeScript spec through Codegen through a working Swift
and Kotlin implementation — plus a short written recommendation for which of the three authoring APIs a scanning
SDK like AppraisalPRO's should use, and why, including what you'd revisit if the ecosystem answer changes.

This rung does not re-teach New Architecture theory from scratch — that's Rung 3 and
[React Native L08](../react-native/lessons/L08-native-modules-and-the-new-architecture.md).

**Handle:** can-author-a-typed-native-module-from-spec-to-generated-glue-to-swift-and-kotlin-implementation-and-choose-defensibly-among-the-competing-authoring-apis

---

## 8. [Advanced] The Hard Part Nobody Warns You About — BLE, Permissions, and the Background Lifecycle

**Cluster:** Native SDK Ownership

FIXD's product is an OBD-II sensor talking to a phone over Bluetooth Low Energy, so BLE is the actual domain of
the job — and BLE is where mobile engineers genuinely bleed, because the hard problems here are not JavaScript
problems at all. Learn the real mechanics rather than a JS-library's abstraction of them: the GATT model
(peripherals expose services, which expose characteristics; you read a characteristic's value, subscribe to
notifications on it, or write to it); why scanning and connecting are inherently asynchronous, order-sensitive, and
prone to silent, ambiguous failure (a scan that finds nothing might mean "no device nearby" or "permission denied"
or "Bluetooth radio off" — and distinguishing those matters).

The platform stories diverge sharply and both need real, current research rather than memory — verify against
current platform docs before asserting anything specific. iOS Core Bluetooth has its own state-restoration model
for reconnecting after the OS kills a backgrounded app, and specific background modes that must be declared to keep
a BLE connection alive off-screen. Android's runtime permission model for Bluetooth has a genuinely painful history:
older Android versions required location permission just to scan for BLE devices at all (because BLE scan results
can reveal physical location), and newer Android (12+) introduced the dedicated `BLUETOOTH_SCAN` and
`BLUETOOTH_CONNECT` runtime permissions, with a `neverForLocation` manifest flag an app can declare on
`BLUETOOTH_SCAN` to assert it never derives location from scan results and skip the location-permission requirement
entirely — a real improvement, but only if you know to ask for it correctly.

The reason this is a native-module problem and not something a JS library can fully paper over: the connection's
actual lifecycle outlives the JS context entirely (a backgrounded or killed JS runtime doesn't tear down an active
BLE connection the OS is still managing), backgrounding rules are enforced at the OS level below anything RN
controls, and streaming sensor data wants an event-emitter surface pushing data into JS, not a request/response
call JS initiates. Survey the ecosystem (`react-native-ble-plx` and peers) but frame the real design question as
what belongs *behind* the SDK boundary, invisible to app code, versus what the SDK should actually expose to JS.

Frame it vividly, because it's true: BLE is not a phone call. It's shouting across a crowded, noisy room at someone
who may have already left, may not have heard you, or may answer a full second later after you've moved on.

**Produce the artifact:** a written connection-lifecycle state machine — scanning → connecting → discovering
services/characteristics → subscribed → degraded → reconnecting — with explicit transitions for permission denial,
timeout, and unexpected disconnect on both platforms.

Be explicit with yourself here: you have no verified BLE production history. This rung builds real, defensible
understanding of the domain — it does not certify that you've shipped it, and Rung 10 will require you to say so.

**Handle:** can-design-a-ble-connection-lifecycle-that-survives-permissions-backgrounding-reconnection-and-partial-failure-on-both-platforms

---

## 9. [Expert] Greenfield Architecture and Shipping in 2026

**Cluster:** Native SDK Ownership

FIXD's posting says "own the architecture of a greenfield mobile app, and help set our technical direction" — this
rung assembles Rungs 1–8 into the actual artifact that job produces on day one: an architecture doc, not a
lecture. Cover the decisions that simply didn't exist as decisions in 2018. New Architecture vs. old is no longer
a choice — 0.82 settled it by removing the alternative. Expo-with-prebuild vs. bare RN is a real, live decision
(Rung 5). Which module-authoring API the SDK is built on is a real, live decision (Rung 7). Newer still: where the
SDK/app boundary actually sits and how the SDK is versioned and consumed as its own package by the app (and
potentially by other FIXD surfaces); monorepo shape; and how strict the TypeScript configuration should be from
day one, given Codegen's move toward generating types from source.

Cover the debugging and shipping delta honestly too, since your 2018 toolkit here is genuinely dead: Flipper's
first-party integration was deprecated starting in RN 0.73, removed from the default template in 0.74, and the
Flipper repository itself was archived (read-only) on September 26, 2025. React Native DevTools — a Chrome
DevTools Protocol-based experience built specifically for Hermes — has been the default debugging experience since
0.76 (October 23, 2024) and has kept gaining features since (0.86 added light/dark theme emulation inside the
DevTools panel itself). Then EAS Build/Submit and OTA update mechanics, covered here only as the delta from the
2018 experience you actually had — Jenkins pipelines and manual App Store Connect / Play Console uploads — not as
a shipping tutorial; store signing, staged rollout, and review process live at
[Mobile Release & App Store](../mobile-release-and-app-store/_index.md) and
[React Native L09](../react-native/lessons/L09-debugging-profiling-and-production-observability.md)/
[L10](../react-native/lessons/L10-build-release-pipeline-and-app-architecture-ownership.md).

FIXD also explicitly lists "comfortable using AI coding tools to work efficiently" as a skill. Include an honest
note on what that actually looks like in a fast-moving ecosystem where a model's training data goes stale on
exactly this kind of version-specific fact: use AI tools for scaffolding, boilerplate, and known patterns, but treat
any AI-generated version number, API name, or "this is the current default" claim as a hypothesis to verify against
current docs — never trust it silently, which is the same discipline this whole guide has tried to model.

**Produce the artifact:** a real greenfield architecture ADR set for an AppraisalPRO-shaped SDK + app — New
Architecture (a given), toolchain choice, module-authoring API, SDK/app boundary, TypeScript strictness — each
decision with a one-paragraph rationale and an explicit "what would make me revisit this."

**Handle:** can-write-the-opening-architecture-doc-for-a-greenfield-rn-app-plus-sdk-and-defend-every-decision-including-the-ones-he-would-revisit

---

## 10. [Expert] The Honest Narrative — Speaking About a Seven-Year Gap Without Inflating It

**Cluster:** The Interview Artifact

This rung follows the [securing-ai-systems L10](../securing-ai-systems/lessons/L10-leading-the-assessment-and-the-narrative.md)
convention exactly, and produces the actual interview artifact in three parts, with hard anti-inflation rails
throughout.

**Part one — the real Hera OnSite story**, in first person, spoken register, in the agency-spine shape "I saw → I
chose → I did → the team executed → I owned the outcome." Grounded *only* in verified facts: Software Engineer at
DWM Comprehensive Facility Solutions, Albany NY, February 2018 – June 2019; one of two engineers responsible for
all B2B projects company-wide, owning architecture, design, and system reliability; designed and developed Hera
OnSite, a React Native app that tracks and bills jobs for contractors, alongside a broader stack of React, C#
.NET/ASP.NET MVC, SQL Server, Jenkins, IIS, and Twilio. Every unknown gets an explicit `[Ben: confirm the real ...]`
placeholder rather than an invented detail — whether it shipped to the App Store or Play Store, how many
contractors actually used it, whether it had any custom native modules, whether it worked offline. Do not fill any
of those gaps with a plausible-sounding guess; an unverified specific stated as fact is worse than no detail at all.

**Part two — the unhedged boundary paragraph**, standing completely alone, with no "however I do have..." rescue
clause tacked onto the end of it. Say plainly: you have not shipped production React Native since June 2019; your
subsequent roles — Ghostery (2019–2021), Hook (2022), Doxy.me (2023–2025) — were web and desktop work, not mobile;
Snowboarding Insights is a video-analysis coaching platform, not a React Native app; you have never shipped Fabric,
TurboModules, or Codegen in production, only studied and built with them outside of a shipped product; you have
roughly 1.5 years of production React Native experience against FIXD's stated 5+ year bar, and that gap is real —
say the number, don't let the interviewer discover it by cross-examination. The reason to volunteer this rather
than let it surface under questioning: an unprobed gap reads as something being hidden, while a named gap makes
everything on the other side of the line — the architecture instinct, the Swift/Kotlin, the felt memory of exactly
what was wrong with the 2018 bridge — read as credible instead of inflated. This is the same logic as the
pilot-with-forty-honest-hours framing: bounded, named experience that's true beats unbounded experience that
isn't, every time it gets tested.

**Part three — the live reflex**, a short silent checklist to run the moment a CTO starts describing the
AppraisalPRO SDK out loud, improvised in the room from Rungs 7–8 rather than recited from a script: where does
native state outlive the JS context (a live BLE connection, a background scan)? What crosses the JS/native
boundary, in which direction, and how often — a single connect call, or a continuous stream of sensor events? What
does the type contract at that boundary actually look like, and who owns keeping it honest — a hand-written type,
or something Codegen generates from a spec?

**Rails:** never let this rung drift into coaching him to imply currency he doesn't have. "I've read about Fabric"
must never soften into "I've worked with Fabric" mid-conversation. State the genuine asymmetric edges plainly and
only the ones that are real: real Swift and Kotlin on the resume, having actually felt the old bridge's specific
pain rather than only reading about it, and real B2B architecture ownership at DWM — not inflated ones.

Cross-link Interview Stories (the DWM/Hera OnSite story lives in the S1–S12
bank), Interview Tact, and [Rubric](./rubric.md).

**Handle:** can-tell-the-real-hera-onsite-story-state-the-gap-unhedged-and-architect-their-sdk-live-without-a-single-inflated-claim
