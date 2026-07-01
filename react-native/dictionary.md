---
title: React Native — Cross-Platform Mobile Dictionary
tags: [react-native, mobile, dictionary, reference]
---

# React Native — Cross-Platform Mobile Dictionary

Exhaustive, alphabetically sorted glossary of React Native and cross-platform mobile terms. Every entry is written plainly with a brief example where it helps clarity. Version-specific limits and pricing are kept qualitative — always verify against current official docs.

---

## A

**Accessibility (a11y).** The practice of making apps usable by people with disabilities. React Native exposes `accessible`, `accessibilityLabel`, `accessibilityRole`, and related props that map to native VoiceOver (iOS) and TalkBack (Android) APIs.

**Activity Indicator.** The built-in `<ActivityIndicator>` component that renders a platform-native loading spinner. Accepts a `color` prop and an `animating` boolean to show or hide it.

**Android Emulator.** A software emulator bundled with Android Studio that runs a virtual Android device on your development machine. Used for testing without a physical device; slower than iOS Simulator for certain workloads.

**animation.** The process of interpolating UI values over time to create motion. React Native ships with the `Animated` API (JS-driven) and is commonly augmented with Reanimated for worklet-based, UI-thread animations.

**Animated API.** The built-in animation system (`import { Animated } from 'react-native'`) that drives animations from the JS thread and communicates frame-by-frame to the native layer via the bridge. Works well for simple cases; Reanimated is preferred for jank-free, gesture-linked motion.

**Animated.Value.** A mutable container whose numeric value can be animated over time. Example: `const opacity = useRef(new Animated.Value(0)).current;` — then driven with `Animated.timing(opacity, { toValue: 1, ... })`.

**app bundle.** On Android, an `.aab` file (Android App Bundle) that contains all compiled code and resources but defers APK generation to the Play Store, enabling smaller per-device downloads. On iOS, the equivalent is the `.ipa` archive submitted to App Store Connect.

**App Store Connect.** Apple's web portal for managing iOS/macOS app submissions, TestFlight builds, metadata, pricing, and release management. Required for distributing on the Apple App Store.

**AppRegistry.** The entry point that registers the root React Native component with the native runtime. Called once in `index.js` via `AppRegistry.registerComponent('AppName', () => App)`.

**AppState.** A React Native API that reports whether the app is in the foreground (`active`), background, or inactive state. Useful for pausing timers or refreshing data when the user returns to the app.

**AsyncStorage.** A simple, unencrypted, key-value persistence API for storing string data on the device. Asynchronous and promise-based; suitable for lightweight preferences but not for sensitive data (use secure storage for that). Now maintained as `@react-native-async-storage/async-storage` outside the core library.

**auto-linking.** A mechanism introduced in React Native that automatically links native library code when you install an npm package, eliminating most manual `react-native link` steps. Triggered during `pod install` on iOS and the Gradle build on Android.

---

## B

**bare workflow.** An Expo project configuration where you have full access to the native `android/` and `ios/` directories. You manage native code directly but can still use most Expo libraries and EAS services. Contrast with managed workflow.

**bridge.** The original asynchronous communication channel between the JavaScript thread and the native (UI) thread. All data is serialized to JSON and passed in batches, introducing latency. The new architecture (Fabric + TurboModules + JSI) replaces the bridge with synchronous calls.

**build profile.** In EAS Build, a named configuration (e.g., `development`, `preview`, `production`) defined in `eas.json` that specifies environment variables, credentials, distribution type, and other build-time settings.

**bundle identifier.** The unique reverse-DNS string that identifies an iOS app (e.g., `com.company.appname`). Must match across Xcode, provisioning profiles, and App Store Connect. The Android equivalent is the application ID in `build.gradle`.

**bundler.** See Metro bundler.

---

## C

**callback ref.** A ref pattern where you pass a function instead of a `ref` object; the function receives the DOM/native node when it mounts and `null` when it unmounts.

**CI/CD (Continuous Integration / Continuous Delivery).** Automated pipelines that build, test, and deploy your app on every code change. Common setups use GitHub Actions, Bitrise, or EAS Build/Submit as the build step and run unit + E2E tests before releasing.

**codegen.** In the new architecture, a compile-time step that reads TypeScript/Flow type annotations for TurboModules and Fabric components and generates strongly-typed C++ or Objective-C/Kotlin glue code. This eliminates a category of runtime type errors and avoids dynamic bridge lookups.

**code signing.** The process of cryptographically signing an app binary so the OS and distribution stores can verify its origin and integrity. On iOS it requires a certificate and provisioning profile; on Android it uses a keystore file.

**config plugin.** An Expo concept — a JavaScript function that modifies native project files (`AndroidManifest.xml`, `Info.plist`, Gradle files, etc.) during `expo prebuild`. Allows libraries to configure native requirements without you manually editing native code.

**context (React Context).** A mechanism to pass data through the component tree without prop-drilling. `React.createContext` creates a context; `Provider` supplies the value; `useContext` consumes it. Useful for themes, auth state, and locale.

**crash reporting.** A service (e.g., Sentry, Firebase Crashlytics) that captures unhandled exceptions and native crashes, symbolicated against source maps or dSYMs, and sends reports to a dashboard for triage.

---

## D

**deep linking.** The ability to open a specific screen inside an app via a URI scheme (`myapp://profile/42`) or a Universal Link / App Link (`https://myapp.com/profile/42`). React Navigation and Expo Router both support deep link configuration.

**density-independent pixel (dp / dip).** A virtual unit of measurement that scales with screen pixel density so that UI elements appear the same physical size across devices. On Android this is `dp`; React Native uses a similar abstraction internally and exposes `PixelRatio` to convert to real pixels when needed.

**Dimensions API.** `import { Dimensions } from 'react-native'` — exposes the screen width and height in density-independent pixels. For responsive layouts, prefer `useWindowDimensions()` which re-renders on rotation automatically.

**dSYM.** A debug symbol file produced by Xcode that maps minified/compiled iOS binary addresses back to human-readable function names and line numbers. Upload to your crash-reporting service alongside each release so crashes are symbolicated.

---

## E

**EAS (Expo Application Services).** Expo's cloud platform for building (`eas build`), submitting (`eas submit`), and sending over-the-air updates (`eas update`). Works with both managed and bare workflows. Pricing tiers vary — check the Expo docs for current plans.

**EAS Build.** The cloud build service within EAS that compiles iOS and Android binaries without requiring Xcode or Android Studio locally. Configured via `eas.json` build profiles.

**EAS Submit.** An EAS command that automates uploading a finished binary to App Store Connect or Google Play Console, handling authentication and metadata.

**EAS Update.** The over-the-air update delivery service in the EAS platform. Sends JavaScript bundle and asset updates to devices running a compatible native shell.

**entry point.** The file (`index.js` or the `main` field in `package.json`) where `AppRegistry.registerComponent` is called. Metro starts its dependency graph traversal from this file.

**Expo.** An open-source framework and platform built on top of React Native that provides a curated set of libraries, a managed build service (EAS), a development client, and tooling to simplify cross-platform mobile development.

**Expo Go.** A free companion app installable from the App Store and Play Store that lets you run an Expo managed-workflow project on a physical device by scanning a QR code, without building a full native binary. Limited to APIs included in the Expo Go binary.

**Expo Router.** A file-system-based routing library for Expo apps (analogous to Next.js routing) where your directory structure under `app/` maps to your navigation tree. Built on React Navigation internally.

---

## F

**Fabric.** The new React Native rendering system (part of the new architecture) that moves layout and rendering work off the JS thread and into C++, enabling synchronous communication with the host platform and better concurrency. Replaces the old UIManager-based renderer.

**FlatList.** A performant, scrollable list component optimized for long, homogeneous datasets. Renders only items currently visible on screen (virtualization). Requires a `data` array, a `renderItem` function, and a `keyExtractor`. Example: `<FlatList data={items} renderItem={({ item }) => <Row item={item} />} keyExtractor={i => i.id} />`.

**Flexbox.** The layout system used by React Native, closely mirroring CSS Flexbox but with a few differences (e.g., `flexDirection` defaults to `'column'` rather than `'row'`). All layout in React Native is Flexbox-based; there is no CSS grid.

**flexDirection.** A Flexbox property that sets the main axis: `'row'` (horizontal) or `'column'` (vertical, the default in React Native). Children are placed along the main axis.

**forward ref.** A React pattern using `React.forwardRef` that allows a parent to attach a ref to a child component's underlying native node rather than the component wrapper.

**functional component.** A React component written as a plain JavaScript function that receives props and returns JSX. Hooks (`useState`, `useEffect`, etc.) are only available in functional components.

---

## G

**Gesture Handler (react-native-gesture-handler).** A library that moves gesture recognition to the native UI thread, preventing janky interactions caused by JS thread congestion. Works with Reanimated to build smooth drag, swipe, pinch, and pan interactions. Replaces the built-in `PanResponder` for most use cases.

**getItemLayout.** An optional `FlatList` prop that lets you pre-calculate the height (and offset) of each item without measuring them. Providing it enables `scrollToIndex` to work accurately and improves scroll performance for fixed-height items.

**Google Play Console.** Google's web portal for managing Android app submissions, releases, in-app products, ratings, and staged rollouts on the Play Store.

---

## H

**Hermes.** A JavaScript engine built by Meta, optimized for React Native. It pre-compiles JavaScript to bytecode at build time, reducing startup latency and memory usage compared to JavaScriptCore. Enabled by default in recent React Native versions on both Android and iOS.

**hook.** A React function (prefixed `use`) that lets functional components tap into React features like state (`useState`), side effects (`useEffect`), context (`useContext`), refs (`useRef`), and more. Custom hooks encapsulate reusable stateful logic.

**hot reloading / Fast Refresh.** Metro's developer feature that re-evaluates only the changed module and preserves existing component state across edits, giving near-instant feedback without a full reload.

---

## I

**Image.** A core React Native component for displaying raster images from local assets (`require('./logo.png')`) or remote URIs (`{ uri: 'https://...' }`). Supports `resizeMode` options (`cover`, `contain`, `stretch`, etc.).

**inline require.** An optimization where `require()` calls are deferred to first use rather than evaluated at startup, reducing time-to-first-render. Enabled by Metro's `experimentalImportSupport` setting and used by the Hermes startup optimizer.

**InteractionManager.** A React Native API that lets you schedule work to run after animations and interactions complete, preventing heavy tasks from degrading animation frame rate. `InteractionManager.runAfterInteractions(() => { /* heavy work */ })`.

**iOS Simulator.** The virtual iOS device included with Xcode for testing React Native apps on macOS without a physical iPhone or iPad. Faster than a physical device for iteration but cannot simulate all hardware features (camera, NFC, etc.).

---

## J

**JavaScriptCore (JSC).** The JS engine historically used by React Native (and still the default on some configurations). It is the same engine that powers Safari. Hermes has largely superseded JSC in React Native projects for its startup performance advantages.

**JSI (JavaScript Interface).** A C++ layer in the new architecture that lets JavaScript code call native functions synchronously, holding direct references to native host objects without serialization through the bridge. The foundation that TurboModules and Fabric are built on.

**JSX.** A syntax extension to JavaScript that lets you write HTML-like markup inside JS files. React Native JSX compiles to `React.createElement` calls. Example: `<Text style={styles.title}>Hello</Text>` is sugar for creating a Text element with those props.

---

## K

**keyExtractor.** A prop on `FlatList` and `SectionList` that returns a unique string key for each item. React uses keys to efficiently reconcile list updates without re-rendering unchanged items. Example: `keyExtractor={(item) => item.id.toString()}`.

**keyboardAvoidingView.** A component that automatically shifts or resizes its content when the software keyboard appears, preventing form inputs from being obscured.

---

## L

**layout animation.** A React Native API (`LayoutAnimation`) that animates view position and size changes that happen in the next render cycle with a single call before `setState`. Simpler than Animated but less controllable; Reanimated's layout animations are the modern alternative.

**lazy loading.** Deferring the loading of a module or component until it is actually needed. In React this is done with `React.lazy` + `Suspense`; in navigation, lazy-loading screens reduces startup bundle size.

**Linking API.** `import { Linking } from 'react-native'` — lets you open external URLs (`Linking.openURL`), handle incoming deep links, and query whether a URL scheme is installed on the device.

---

## M

**managed workflow.** An Expo project setup where Expo manages the native `android/` and `ios/` directories for you. You configure native behaviour through `app.json`/`app.config.js` and config plugins, and Expo generates native projects during prebuild or in the cloud. Contrast with bare workflow.

**memoization.** Caching the result of a computation so it is not repeated unnecessarily. In React Native: `React.memo` wraps a component to skip re-renders when props haven't changed; `useMemo` memoizes computed values; `useCallback` memoizes function references. Critical for keeping list `renderItem` functions stable.

**Metro bundler.** React Native's default JavaScript bundler (developed by Meta). It resolves modules, transforms JSX and modern JS, and serves bundles to the device or emulator during development. Produces the production bundle when you run `react-native bundle`.

**Modal.** A built-in component that presents content in a full-screen overlay on top of the current view, with props to control visibility (`visible`), animation style, and transparency.

---

## N

**native module.** A piece of native code (Objective-C/Swift on iOS, Java/Kotlin on Android) exposed to JavaScript through the bridge or JSI so JS can call platform APIs that React Native doesn't expose by default — for example, Bluetooth or biometric authentication.

**native stack navigator.** A React Navigation stack that uses native platform navigation primitives (UINavigationController on iOS, Fragment transactions on Android) instead of re-implementing them in JS. Produces smoother transitions and native gestures at the cost of less JS-level customization.

**new architecture.** The collective name for the set of React Native improvements including Fabric (rendering), TurboModules (native modules), JSI (direct JS↔native calls), and codegen (type-safe bindings). It replaces the asynchronous bridge and enables concurrent rendering.

**navigator.** A container component (from React Navigation or Expo Router) that manages a group of screens and handles transitions between them. Common variants: stack, tab, drawer.

---

## O

**optimistic update.** A UI technique where the interface is updated immediately as if a network request succeeded, and rolled back only if the server returns an error. Improves perceived performance. Common in React Query / TanStack Query with `onMutate` callbacks.

**over-the-air update (OTA).** Delivering a new JavaScript bundle (and assets) directly to installed apps without going through the App Store or Play Store review process. Only updates the JS layer; native code changes still require a full store release. See EAS Update, Expo Updates.

---

## P

**Platform.** A React Native object (`import { Platform } from 'react-native'`) that exposes the current OS (`Platform.OS === 'ios' | 'android' | 'web'`) and other platform metadata.

**Platform.select.** A method on the `Platform` object that returns the value for the current platform from a map. Example: `Platform.select({ ios: 'San Francisco', android: 'Roboto', default: 'System' })` — cleaner than a chain of `if` statements for per-platform values.

**platform-specific file.** A file named with a platform suffix (e.g., `Button.ios.tsx`, `Button.android.tsx`) that Metro automatically picks based on the target platform, allowing you to ship different implementations without any conditional logic.

**Pressable.** A modern, flexible touchable component that exposes fine-grained press state (hover, pressed, focused) through a render-prop child function. Supersedes `TouchableOpacity`, `TouchableHighlight`, and `TouchableNativeFeedback` for most use cases.

**prebuild.** An Expo CLI command (`expo prebuild`) that generates the native `android/` and `ios/` directories from your `app.json` and config plugins. Must be re-run whenever a config plugin changes a native project file.

**profiling.** Measuring app performance to identify bottlenecks. React Native provides the JS Performance Monitor, Systrace, and the React DevTools Profiler. Flipper and Android Studio's profiler expose native-side CPU and memory data.

**props.** Short for "properties" — the immutable inputs passed from a parent component to a child. A child component reads props but cannot mutate them directly. Example: `<Button label="Save" onPress={handleSave} />` passes `label` and `onPress` as props.

**provisioning profile.** An Apple-signed file that ties together an App ID, a code-signing certificate, and a set of device UDIDs (for development) or a distribution method (for TestFlight/App Store). Required to install or distribute an iOS app.

---

## Q

**query invalidation.** In server-state libraries like TanStack Query, the act of marking a cached query as stale so it re-fetches on next use. Commonly triggered after a mutation succeeds to keep the UI consistent with the server.

---

## R

**React Navigation.** The dominant third-party navigation library for React Native. Provides stack, tab, drawer, and material navigators with a JS-based implementation and hooks-first API. Relies on Gesture Handler and Reanimated for smooth transitions.

**Reanimated (react-native-reanimated).** A library that runs animation logic entirely on the UI thread using worklets, avoiding the JS-thread-to-native-thread round-trip of the built-in Animated API. Enables 60/120 fps animations even when the JS thread is busy.

**ref.** A mutable container created with `useRef` that persists across renders without causing re-renders when changed. In React Native, refs are used to call methods on native components (e.g., `textInputRef.current.focus()`) or to measure layout.

**renderer.** The part of React that turns the virtual DOM tree into platform-specific views. React Native ships its own renderer (now Fabric in the new architecture) separate from ReactDOM (for web).

**route.** A named destination in a navigation graph. Each route typically maps to one screen component. Route names are used to navigate programmatically: `navigation.navigate('Profile', { userId: 42 })`.

**route params.** Data passed alongside a navigation action to a destination screen. Accessed in the target screen via `route.params`. Example: navigating with `navigation.navigate('Detail', { id: 5 })` — the Detail screen reads `route.params.id`.

---

## S

**SafeAreaView.** A component (now maintained as `react-native-safe-area-context`) that insets its children to avoid overlapping the device's notch, status bar, home indicator, or rounded corners. Essential for full-screen layouts on modern iOS and Android devices.

**ScrollView.** A scrollable container that renders all its children at once. Fine for short, bounded content; for long lists use `FlatList` or `SectionList` instead, as ScrollView holds all content in memory simultaneously.

**SectionList.** Like `FlatList` but for grouped/sectioned data (e.g., contacts sorted by letter). Accepts a `sections` array of `{ title, data }` objects and a `renderSectionHeader` prop.

**secure storage.** Encrypted, device-level key-value storage backed by the iOS Keychain or Android Keystore. Used for tokens, passwords, and other sensitive data. Common libraries: `expo-secure-store`, `react-native-keychain`.

**server cache.** In the context of data-fetching libraries (React Query, SWR), the in-memory store that holds fetched server responses keyed by query identity. The library manages staleness, background refetching, and garbage collection automatically.

**server-side rendering (SSR).** Rendering React component trees to HTML on a server before sending to the client. Not directly applicable to mobile apps but relevant for React Native for Web or universal apps built with Expo.

**shadow node.** An internal representation of a layout node used by Yoga (the layout engine) to compute sizes and positions off the main thread before committing to the native view hierarchy.

**shared value.** A Reanimated concept — a value (created with `useSharedValue`) that lives on the UI thread and can be read and written synchronously by both worklets and the JS thread. Acts as the Reanimated equivalent of `Animated.Value`.

**source map.** A file that maps minified/transformed production code back to the original source. Essential for making crash reports and error stack traces human-readable. Generated alongside the production bundle.

**stack navigator.** A navigation pattern where screens are pushed onto and popped off a stack, with the top screen visible. Provides the back-button / swipe-back gesture behavior familiar from native apps. See also: native stack navigator.

**staged rollout.** A release strategy (supported by Google Play and, to a lesser extent, App Store Connect) where a new app version is gradually delivered to an increasing percentage of users, allowing early detection of critical bugs before full deployment.

**state.** Data that a component owns and can change over time, causing the component to re-render. Managed locally with `useState`, or lifted/shared via Context, Redux, Zustand, Jotai, etc.

**StyleSheet.** A React Native API (`StyleSheet.create({ ... })`) for defining styles. Using it over plain objects gives slight performance benefits (styles are validated in development and IDs are sent across the bridge instead of full objects in the old architecture).

**StyleSheet.flatten.** A utility that merges an array of style objects or IDs into a single plain style object. Useful for inspecting the resolved styles of a component.

---

## T

**tab navigator.** A navigation pattern that displays a persistent tab bar (bottom or top) letting users switch between sibling screens without losing their individual navigation history. Common implementations: `@react-navigation/bottom-tabs`, `@react-navigation/material-top-tabs`.

**Text.** The only component in React Native that can render string content. All text must be wrapped in `<Text>` — raw strings outside of a `Text` component cause an error.

**TextInput.** A core component for accepting keyboard input. Key props include `value`, `onChangeText`, `placeholder`, `secureTextEntry` (for passwords), `keyboardType`, and `multiline`.

**TouchableOpacity.** A legacy wrapper that fades its child when pressed. Still widely used but `Pressable` is the current recommendation for new code.

**TurboModule.** A native module implementation in the new architecture that uses JSI and codegen to expose native APIs to JS synchronously and with type safety, replacing the old asynchronous bridge-based `NativeModules` system.

---

## U

**UI thread.** The native main thread responsible for rendering views and processing touch events. In the old architecture, all JS logic ran on a separate JS thread and communicated asynchronously. Reanimated worklets and the new architecture's JSI enable code to run directly on the UI thread.

**Universal Link (iOS) / App Link (Android).** A mechanism to associate a web domain with an app so that tapping an `https://` URL opens the app (at the correct screen) if installed, or falls back to the browser. More reliable than custom URI schemes for deep linking.

**useCallback.** A React hook that memoizes a function reference, returning the same function instance between renders as long as its dependencies haven't changed. Critical for passing stable callbacks to memoized child components or list `renderItem` props.

**useEffect.** A React hook for running side effects (data fetching, subscriptions, timers) after render. The optional cleanup return function and dependency array control when the effect runs and is torn down.

**useMemo.** A React hook that memoizes the result of a computation, recalculating only when specified dependencies change. Avoids repeating expensive derivations on every render.

**useRef.** A React hook that returns a mutable object (`{ current: ... }`) persisting for the component's lifetime. Does not trigger re-renders when `current` changes. Used for DOM/native node references and for storing mutable values.

**useState.** The fundamental React hook for local component state. Returns a state value and a setter: `const [count, setCount] = useState(0)`. Calling the setter causes the component to re-render with the new value.

**useWindowDimensions.** A React Native hook that returns the current window `{ width, height }` and re-renders the component when orientation or window size changes, making it the preferred way to build responsive layouts.

---

## V

**View.** The fundamental layout container component in React Native, analogous to a `<div>` in HTML. Accepts Flexbox layout props and style. Nearly every visible UI element is composed of Views.

**VirtualizedList.** The low-level list component underlying `FlatList` and `SectionList`. Use it directly when you need complete control over data windowing or are working with non-array data structures.

**virtualization.** The technique of rendering only the items currently visible in a scrollable list (plus a small buffer), recycling native views as the user scrolls. This keeps memory usage and render time proportional to the viewport, not the total dataset size. FlatList and SectionList implement this automatically.

---

## W

**worklet.** A JavaScript function annotated with `'worklet'` (using Reanimated's Babel plugin) that is serialized and executed directly on the UI thread rather than the JS thread. Worklets can read and write shared values synchronously without crossing a thread boundary, enabling truly smooth animations.

**worktree.** A git concept (not React Native-specific) allowing multiple checked-out branches simultaneously. Useful in mobile CI where you need to build different branches in parallel without cloning the repository multiple times.

---

## X

**Xcode.** Apple's IDE and toolchain required to build, sign, and archive iOS apps. Even when developing primarily in VS Code, Xcode is needed on macOS to compile the native iOS layer and manage provisioning profiles.

---

## Y

**Yoga.** The open-source cross-platform layout engine (written in C++) that React Native uses to compute Flexbox layout. It runs off the JS thread and produces a layout tree that is then rendered by the native layer.

---

## Z

**z-index (zIndex).** A style prop that controls the stacking order of sibling views. Higher `zIndex` values appear on top. Unlike CSS, React Native's zIndex only applies within a stacking context defined by a parent view.

---

*Verify all version-specific behaviour, API signatures, and pricing against the official React Native docs (reactnative.dev) and Expo docs (docs.expo.dev) — these evolve across releases.*
