---
title: "React Native — Cross-Platform Mobile: CONCEPTS Ladder"
tags: [react-native, mobile, concepts, ladder]
---

# React Native — Cross-Platform Mobile: CONCEPTS Ladder

React Native lets you write JavaScript and React components that compile to genuine native widgets on iOS and Android — not a WebView, not a thin wrapper, but the same controls the platform's own apps use. The learning curve is steeper than web React because you must think in two runtimes simultaneously: a JavaScript engine running your product logic, and a native layer rendering real UI. Each rung below addresses a distinct conceptual shift you must internalize before the next one will make sense. Work through them in order and verify each handle before moving on.

---

## 1. [Beginner] Core Components and the Render Model

**Cluster:** View / Text / Image / ScrollView, JSX as a description of native views, props vs state, the function-component render loop, why there is no DOM and why every visible thing must live inside a component tree of real native widgets.

React Native ships a small set of cross-platform primitives — `View`, `Text`, `Image`, `ScrollView`, and a handful of others — that map to the platform's own layout containers, labels, image views, and scrollable containers at build time. There is no HTML, no CSS, and no browser: JSX here is not a description of DOM nodes but a specification that the React Native renderer translates into native widget trees before anything appears on screen. Props flow down from parent to child and drive the initial render; state lives inside a component and triggers a re-render of only the subtree that owns it. Grasping this mapping — JSX element → native widget, not JSX element → HTML tag — is the foundational mental model everything else builds on.

**Handle:** Build a single static profile screen from scratch using only core components — an avatar `Image`, a name `Text`, a scrollable bio in a `ScrollView` — and explain out loud why `<div>` / `<p>` / `<img>` don't exist and what each component renders to on iOS and Android.

---

## 2. [Novice] Flexbox Layout and Styling

**Cluster:** StyleSheet, the density-independent unit model, RN's Flexbox defaults (column main-axis, flex shorthand), justify / align, absolute positioning, SafeAreaView, and designing layouts that adapt to many screen sizes and notches rather than hardcoding pixels.

React Native uses a subset of CSS Flexbox for all layout, but with different defaults from the web: the main axis is vertical (column) by default, and all units are density-independent points rather than pixels, so `width: 100` looks the same physical size on a low-density and a high-density device. `StyleSheet.create` is the idiomatic way to define styles — it validates property names at development time and can optimize the style objects. `SafeAreaView` is essential from the first screen you build: it insets your content away from notches, home indicators, and status bars so nothing is obscured on modern hardware. Hardcoding pixel heights for flexible regions is the single most common beginner mistake and always breaks on some device in your test matrix.

**Handle:** Reproduce a given app screen (header, scrolling content, pinned bottom bar) pixel-faithfully on both a small phone and a tablet using only Flexbox and `SafeAreaView` — no fixed heights for the flexible regions.

---

## 3. [Novice] Navigation and Multi-Screen Architecture

**Cluster:** Stack, tab, and drawer navigators; the navigation tree and route params; deep linking and URL mapping; headers and screen options; the difference between JS-driven navigation libraries and native screen primitives.

React Native has no built-in router; the ecosystem standard is React Navigation, which composes navigators into a tree that mirrors your app's UX hierarchy. A stack navigator manages a push/pop history, a tab navigator renders sibling screens behind persistent tabs, and they nest: a tab bar whose first tab contains its own stack is the most common shell for a production app. Route params pass typed data between screens without lifting it into global state; deep links map external URLs to specific screens in the navigator tree so the OS can route a tap on a notification or a URL directly to the right place. Understanding that navigation state is itself React state — and that the navigator tree must be declared up front, not built imperatively — prevents a lot of architectural confusion later.

```mermaid
flowchart TD
    Root["Tab Navigator"] --> Tab1["Tab: List"]
    Root --> Tab2["Tab 2"]
    Root --> Tab3["Tab 3"]
    Tab1 --> S1["Stack: List screen"]
    S1 --> S2["Stack: Detail screen"]
    S2 --> S3["Stack: Edit screen"]
```

*A tab's first screen can itself be a stack, so pushes and pops happen inside that one tab.*

**Handle:** Wire a three-tab app where one tab is a stack (list → detail → edit), pass an item id through route params, and make a deep link open the detail screen directly from a cold start.

---

## 4. [Intermediate] State, Data Fetching, and Async

**Cluster:** Local component state vs shared app state, lifting state, async data fetching with loading / error / success states, a server-cache library for queries and mutations, optimistic updates, and local persistence (key-value and secure storage) for offline-friendly behavior.

Most React Native apps need two distinct state layers: UI state that lives close to the component that uses it, and server state — remote data that must be fetched, cached, and kept fresh — which benefits from a dedicated library (React Query / TanStack Query is the current ecosystem standard) rather than hand-rolled `useEffect` chains. Every data-fetching surface needs explicit loading, empty, and error states; skipping any of them produces a screen that silently shows nothing or crashes when the network is slow. Optimistic updates — immediately reflecting a mutation in the UI and rolling back if the server rejects it — require careful coordination between your cache and your component state. For persistence across app restarts, AsyncStorage handles plain key-value data and a secure-storage library wraps the platform's encrypted credential store for sensitive values.

```mermaid
sequenceDiagram
    participant UI as Component
    participant Cache as Query Cache
    participant Server

    UI->>Cache: Apply optimistic update
    Cache-->>UI: Re-render with new value
    UI->>Server: Send mutation
    alt Success
        Server-->>Cache: Confirm
        Cache-->>UI: Reconcile with server data
    else Failure
        Server-->>Cache: Reject
        Cache-->>UI: Roll back to previous value
    end
```

*The UI shows the change immediately and only reverts if the server later rejects it.*

**Handle:** Build a screen that fetches a remote list with proper loading / empty / error UI, persists the user's last filter across app restarts, and performs one mutation with an optimistic update that rolls back on failure.

---

## 5. [Intermediate] Lists and Rendering Performance

**Cluster:** FlatList / SectionList virtualization, keyExtractor and stable keys, item memoization, getItemLayout, windowing knobs, avoiding inline functions / objects in render, measuring re-renders, and choosing a higher-performance list when scale demands it.

`FlatList` is React Native's virtualized list: it renders only the items currently near the viewport, recycling off-screen cells to keep memory bounded. The two most common performance killers are unstable keys (forcing full item remounts on every render) and inline arrow functions or object literals passed as props (creating new references on every parent render and defeating memoization). `React.memo` on the item component, combined with a stable `keyExtractor`, is the baseline fix; `getItemLayout` eliminates scroll-position estimation overhead when all items have a known fixed height. For very long lists with complex items, the community `FlashList` library offers a more aggressive recycling strategy worth benchmarking. Always measure before optimizing — the React DevTools profiler and `why-did-you-render` will show you exactly which components are re-rendering and why.

**Handle:** Take a janky list of thousands of items with images and make it scroll smoothly — diagnose the wasted re-renders, add memoization and stable keys, and demonstrate the before/after with a frame-rate or render-count measurement.

---

## 6. [Advanced] Platform Differences and the Expo-vs-Bare Decision

**Cluster:** Platform.select and platform-specific files, per-platform UI / permission / back-button conventions, the managed (Expo) vs bare workflow tradeoff, config plugins and prebuild, and choosing the runtime/tooling that fits a project's native-dependency needs.

iOS and Android diverge in ways that go beyond styling: the back gesture, permission dialogs, keyboard behavior, haptic APIs, and share sheets all work differently, and your app needs to respect each platform's conventions to feel native rather than ported. React Native provides `Platform.OS`, `Platform.select`, and the `.ios.js` / `.android.js` file-suffix convention for handling these splits at the code level. The Expo managed workflow handles native build tooling for you and is the fastest path to a working app, but it constrains which native libraries you can add; the bare workflow gives you full Xcode and Android Studio access at the cost of managing the native projects yourself. Config plugins and `expo prebuild` bridge that gap — they let you extend the managed workflow with native code without fully ejecting — and understanding what they do (and don't) cover is what makes the managed-vs-bare decision defensible rather than a guess.

```mermaid
flowchart TD
    Q1{"Does the app need native code<br/>beyond what a config plugin covers?"}
    Q1 -->|No| Managed["Managed workflow<br/>(Expo handles native tooling)"]
    Q1 -->|Yes| Q2{"Can a config plugin<br/>add that native code?"}
    Q2 -->|Yes| Prebuild["Managed + expo prebuild<br/>(config plugin extends it)"]
    Q2 -->|No| Bare["Bare workflow<br/>(full Xcode / Android Studio access)"]
```

*Config plugins push the managed workflow's reach further, but past a point the tradeoff is full native control.*

**Handle:** Write up a one-page decision record for a hypothetical app choosing managed vs bare — list the native capabilities it needs, map each to whether it's supported out of the box — then implement one screen that legitimately diverges in behavior between iOS and Android.

---

## 7. [Advanced] Gestures and Animation with Reanimated

**Cluster:** The UI-thread vs JS-thread distinction, Reanimated shared values and worklets, the Gesture Handler API, driving animations off the UI thread for 60 fps, interpolation, and composing gestures (pan, pinch, tap) into interactive transitions.

React Native's default `Animated` API drives animations from the JavaScript thread, which means a busy JS thread — one handling a data fetch or a state update — can drop animation frames. Reanimated 2+ solves this by compiling "worklet" functions to run entirely on the UI thread, keeping gesture tracking and interpolation smooth regardless of JS load. A shared value is the atomic unit: it lives on the UI thread, updates synchronously with finger position, and drives derived animated styles through `useAnimatedStyle`. Gesture Handler replaces the platform's default touch system with a more composable model that resolves conflicts between nested gestures (pan inside a scroll, for example) in a predictable way. The conceptual shift here is accepting that some code must be written to run in a restricted worklet environment — no arbitrary JS APIs, no closures over mutable state — rather than as ordinary React component code.

**Handle:** Build a swipe-to-dismiss card or a draggable bottom sheet that tracks the finger in real time and springs to a resting position — and prove it stays smooth even while the JS thread is artificially busy.

---

## 8. [Expert] Native Modules and the New Architecture

**Cluster:** The legacy bridge and its serialization cost, the new architecture (Fabric renderer, TurboModules, JSI, codegen), writing or binding a native module to reach platform APIs, and reasoning about where the JS/native boundary helps or hurts.

The original React Native bridge serialized all JS-to-native communication to JSON strings and passed them asynchronously across a thread boundary — convenient but expensive for high-frequency calls. The new architecture replaces this with JSI (JavaScript Interface), a C++ layer that lets JS hold direct references to native objects and call native methods synchronously without serialization. TurboModules use JSI to load native modules lazily and call them with near-zero overhead; Fabric is the new renderer that integrates with JSI so layout and mounting happen synchronously when needed. Codegen takes TypeScript or Flow type annotations as the source of truth and generates the native-side boilerplate, reducing the surface area for type mismatches between JS and native.

```mermaid
sequenceDiagram
    participant JS as JS Thread
    participant Bridge as Bridge (JSON)
    participant Native as Native Thread

    Note over JS,Native: Legacy bridge
    JS->>Bridge: Serialize call to JSON
    Bridge->>Native: Async message
    Native-->>Bridge: Serialize result to JSON
    Bridge-->>JS: Async message

    Note over JS,Native: New architecture (JSI)
    JS->>Native: Direct synchronous call via JSI
```

*JSI lets JS hold a direct reference to a native object, skipping the JSON round trip entirely.*

Writing your own TurboModule — or wrapping a third-party native SDK — forces you to understand where the boundary sits, what it costs, and how to keep it thin.

**Handle:** Expose one piece of native functionality (for example, a device sensor or a third-party SDK) to JS through a TurboModule-style interface, and explain in plain English what JSI changed versus the old asynchronous bridge.

---

## 9. [Expert] Debugging, Profiling, and Production Observability

**Cluster:** Modern debugging tooling and the JS debugger, profiling the JS and UI threads, native crash inspection, source-mapped crash and error reporting in production, performance monitoring, and structured logging across both platforms.

Development-time debugging in React Native has historically been friction-heavy; the new architecture and Expo's tooling have improved this, but you still need to know which debugger attaches to the JS runtime (Hermes Inspector, Chrome DevTools via the new debugger protocol) and how to use it. Profiling requires thinking in two tracks: JS thread flamecharts reveal slow renders and expensive computations; UI thread traces (visible in Xcode Instruments or Android GPU profiler) reveal layout and draw passes that miss frame budget. In production, symbolicated crash reports require uploading source maps and dSYMs as part of your build pipeline — without them, native crash stacks are unreadable. A crash-reporting service (Sentry is the most common choice) combined with structured logging gives you the visibility to diagnose issues from real devices without being able to attach a debugger. Always verify the source-map upload is working on your first production build, not after your first production crash.

**Handle:** Diagnose a real performance or crash issue end to end — reproduce it, profile to find the cause, fix it — then wire up source-mapped crash reporting so the same class of bug surfaces with a readable stack trace from real users' devices.

---

## 10. [Master] Build, Release Pipeline, and App Architecture Ownership

**Cluster:** Signing and credentials for both stores, build profiles and CI/CD for app binaries, store submission and review realities, staged rollouts and versioning, over-the-air JS updates and their boundaries, and owning the end-to-end architecture and release cadence of a production app.

Shipping a React Native app is not one action but a pipeline: code signing (provisioning profiles and certificates for iOS, keystore for Android), build configuration (debug, staging, production profiles), CI/CD that produces signed binaries reproducibly, and store submission with metadata, screenshots, and compliance answers that vary by category and region. Both stores impose review timelines you cannot control, which makes staged rollouts and over-the-air update strategies important: OTA updates (via Expo Updates or a similar service) let you ship JS-only fixes without a store review cycle, but they are bounded by the store guidelines — you cannot change core functionality or add new native code this way. Owning this layer means you can answer: what is the minimum version of the native binary in the wild, what JS bundle are those users running, and what is the safe update path? Producing a written, repeatable release runbook — not just doing it once — is what separates an architect from someone who got lucky on the first ship.

**Handle:** Produce a written, reproducible release runbook that takes a commit to both stores — environments / secrets, signing, automated build, submission, staged rollout, and an OTA update path for JS-only fixes — and dry-run it through at least one full build-and-submit cycle.

---

> **A note on specifics:** React Native, Expo, React Navigation, Reanimated, and the surrounding ecosystem move quickly. Version numbers, API signatures, and default behaviors mentioned in documentation can change between minor releases. Always cross-reference the current official docs for the library version your project uses rather than relying on any secondary source — including this guide — for precise syntax or configuration values.
