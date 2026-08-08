React Native. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/react-native/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/react-native/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/react-native/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/react-native/high-level-lesson.md)
5. [Core Components And The Render Model](https://github.com/benstrumeyer/Study-Guide/blob/main/react-native/lessons/L01-core-components-and-the-render-model.md)
6. [Flexbox Layout And Styling](https://github.com/benstrumeyer/Study-Guide/blob/main/react-native/lessons/L02-flexbox-layout-and-styling.md)
7. [Navigation And Multi Screen Architecture](https://github.com/benstrumeyer/Study-Guide/blob/main/react-native/lessons/L03-navigation-and-multi-screen-architecture.md)
8. [State Data Fetching And Async](https://github.com/benstrumeyer/Study-Guide/blob/main/react-native/lessons/L04-state-data-fetching-and-async.md)
9. [Lists And Rendering Performance](https://github.com/benstrumeyer/Study-Guide/blob/main/react-native/lessons/L05-lists-and-rendering-performance.md)
10. [Platform Differences And The Expo Vs Bare Decision](https://github.com/benstrumeyer/Study-Guide/blob/main/react-native/lessons/L06-platform-differences-and-the-expo-vs-bare-decision.md)
11. [Gestures And Animation With Reanimated](https://github.com/benstrumeyer/Study-Guide/blob/main/react-native/lessons/L07-gestures-and-animation-with-reanimated.md)
12. [Native Modules And The New Architecture](https://github.com/benstrumeyer/Study-Guide/blob/main/react-native/lessons/L08-native-modules-and-the-new-architecture.md)
13. [Debugging Profiling And Production Observability](https://github.com/benstrumeyer/Study-Guide/blob/main/react-native/lessons/L09-debugging-profiling-and-production-observability.md)
14. [Build Release Pipeline And App Architecture Ownership](https://github.com/benstrumeyer/Study-Guide/blob/main/react-native/lessons/L10-build-release-pipeline-and-app-architecture-ownership.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/react-native/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/react-native/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/react-native/dictionary.md)


Part 1. Index.

React Native, Cross Platform Mobile.
From "I built a screen" to "I architect and ship production mobile apps to both stores."

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: core components and the render model
L02: flexbox layout and styling
L03: navigation and multi screen architecture
L04: state data fetching and async
L05: lists and rendering performance
L06: platform differences and the expo vs bare decision
L07: gestures and animation with reanimated
L08: native modules and the new architecture
L09: debugging profiling and production observability
L10: build release pipeline and app architecture ownership


Part 2. Rubric.

React Native, Cross Platform Mobile: 1, 10 Self Assessment Rubric.

React Native is a deceptively broad discipline. The surface area looks like "write JavaScript, get a mobile app," but the real depth spans native rendering models, platform conventions, animation threading, build pipelines, and production operations across two completely separate ecosystems. This rubric is designed to help you locate yourself honestly, not where you want to be, but where your current reps and mental models actually sit. Each rung names a concrete capability anchor: if you cannot do that thing comfortably and explain why it works, you belong at or below that level.
A note on specifics: Version numbers, exact API names, and third party library details shift faster than any rubric can track. Where this document references a library or tool by name, treat it as a directional pointer and verify against current documentation before relying on it.

Rubric.

Verify all library names, API shapes, and tooling options against current official documentation before applying them, the React Native ecosystem moves quickly and specifics in any static document will eventually drift.


Part 3. Concepts.

React Native, Cross Platform Mobile: CONCEPTS Ladder.

React Native lets you write JavaScript and React components that compile to genuine native widgets on iOS and Android, not a WebView, not a thin wrapper, but the same controls the platform's own apps use. The learning curve is steeper than web React because you must think in two runtimes simultaneously: a JavaScript engine running your product logic, and a native layer rendering real UI. Each rung below addresses a distinct conceptual shift you must internalize before the next one will make sense. Work through them in order and verify each handle before moving on.
Beginner Core Components and the Render Model.

Cluster: View / Text / Image / ScrollView, JSX as a description of native views, props vs state, the function component render loop, why there is no DOM and why every visible thing must live inside a component tree of real native widgets.

React Native ships a small set of cross platform primitives, View, Text, Image, ScrollView, and a handful of others, that map to the platform's own layout containers, labels, image views, and scrollable containers at build time. There is no HTML, no CSS, and no browser: JSX here is not a description of DOM nodes but a specification that the React Native renderer translates into native widget trees before anything appears on screen. Props flow down from parent to child and drive the initial render; state lives inside a component and triggers a re render of only the subtree that owns it. Grasping this mapping, JSX element becomes native widget, not JSX element becomes HTML tag, is the foundational mental model everything else builds on.

Handle: Build a single static profile screen from scratch using only core components, an avatar Image, a name Text, a scrollable bio in a ScrollView, and explain out loud why / / don't exist and what each component renders to on iOS and Android.
Novice Flexbox Layout and Styling.

Cluster: StyleSheet, the density independent unit model, RN's Flexbox defaults (column main axis, flex shorthand), justify / align, absolute positioning, SafeAreaView, and designing layouts that adapt to many screen sizes and notches rather than hardcoding pixels.

React Native uses a subset of CSS Flexbox for all layout, but with different defaults from the web: the main axis is vertical (column) by default, and all units are density independent points rather than pixels, so looks the same physical size on a low density and a high density device. StyleSheet.create is the idiomatic way to define styles, it validates property names at development time and can optimize the style objects. SafeAreaView is essential from the first screen you build: it insets your content away from notches, home indicators, and status bars so nothing is obscured on modern hardware. Hardcoding pixel heights for flexible regions is the single most common beginner mistake and always breaks on some device in your test matrix.

Handle: Reproduce a given app screen (header, scrolling content, pinned bottom bar) pixel faithfully on both a small phone and a tablet using only Flexbox and SafeAreaView, no fixed heights for the flexible regions.
Novice Navigation and Multi Screen Architecture.

Cluster: Stack, tab, and drawer navigators; the navigation tree and route params; deep linking and URL mapping; headers and screen options; the difference between JS driven navigation libraries and native screen primitives.

React Native has no built in router; the ecosystem standard is React Navigation, which composes navigators into a tree that mirrors your app's UX hierarchy. A stack navigator manages a push/pop history, a tab navigator renders sibling screens behind persistent tabs, and they nest: a tab bar whose first tab contains its own stack is the most common shell for a production app. Route params pass typed data between screens without lifting it into global state; deep links map external URLs to specific screens in the navigator tree so the OS can route a tap on a notification or a URL directly to the right place. Understanding that navigation state is itself React state, and that the navigator tree must be declared up front, not built imperatively, prevents a lot of architectural confusion later.

A tab's first screen can itself be a stack, so pushes and pops happen inside that one tab.

Handle: Wire a three tab app where one tab is a stack (list becomes detail becomes edit), pass an item id through route params, and make a deep link open the detail screen directly from a cold start.
Intermediate State, Data Fetching, and Async.

Cluster: Local component state vs shared app state, lifting state, async data fetching with loading / error / success states, a server cache library for queries and mutations, optimistic updates, and local persistence (key value and secure storage) for offline friendly behavior.

Most React Native apps need two distinct state layers: UI state that lives close to the component that uses it, and server state, remote data that must be fetched, cached, and kept fresh, which benefits from a dedicated library (React Query / TanStack Query is the current ecosystem standard) rather than hand rolled useEffect chains. Every data fetching surface needs explicit loading, empty, and error states; skipping any of them produces a screen that silently shows nothing or crashes when the network is slow. Optimistic updates, immediately reflecting a mutation in the UI and rolling back if the server rejects it, require careful coordination between your cache and your component state. For persistence across app restarts, AsyncStorage handles plain key value data and a secure storage library wraps the platform's encrypted credential store for sensitive values.

The UI shows the change immediately and only reverts if the server later rejects it.

Handle: Build a screen that fetches a remote list with proper loading / empty / error UI, persists the user's last filter across app restarts, and performs one mutation with an optimistic update that rolls back on failure.
Intermediate Lists and Rendering Performance.

Cluster: FlatList / SectionList virtualization, keyExtractor and stable keys, item memoization, getItemLayout, windowing knobs, avoiding inline functions / objects in render, measuring re renders, and choosing a higher performance list when scale demands it.

FlatList is React Native's virtualized list: it renders only the items currently near the viewport, recycling off screen cells to keep memory bounded. The two most common performance killers are unstable keys (forcing full item remounts on every render) and inline arrow functions or object literals passed as props (creating new references on every parent render and defeating memoization). React.memo on the item component, combined with a stable keyExtractor, is the baseline fix; getItemLayout eliminates scroll position estimation overhead when all items have a known fixed height. For very long lists with complex items, the community FlashList library offers a more aggressive recycling strategy worth benchmarking. Always measure before optimizing, the React DevTools profiler and will show you exactly which components are re rendering and why.

Handle: Take a janky list of thousands of items with images and make it scroll smoothly, diagnose the wasted re renders, add memoization and stable keys, and demonstrate the before/after with a frame rate or render count measurement.
Advanced Platform Differences and the Expo vs Bare Decision.

Cluster: Platform.select and platform specific files, per platform UI / permission / back button conventions, the managed (Expo) vs bare workflow tradeoff, config plugins and prebuild, and choosing the runtime/tooling that fits a project's native dependency needs.

iOS and Android diverge in ways that go beyond styling: the back gesture, permission dialogs, keyboard behavior, haptic APIs, and share sheets all work differently, and your app needs to respect each platform's conventions to feel native rather than ported. React Native provides Platform.OS, Platform.select, and the / file suffix convention for handling these splits at the code level. The Expo managed workflow handles native build tooling for you and is the fastest path to a working app, but it constrains which native libraries you can add; the bare workflow gives you full Xcode and Android Studio access at the cost of managing the native projects yourself. Config plugins and bridge that gap, they let you extend the managed workflow with native code without fully ejecting, and understanding what they do (and don't) cover is what makes the managed vs bare decision defensible rather than a guess.

Config plugins push the managed workflow's reach further, but past a point the tradeoff is full native control.

Handle: Write up a one page decision record for a hypothetical app choosing managed vs bare, list the native capabilities it needs, map each to whether it's supported out of the box, then implement one screen that legitimately diverges in behavior between iOS and Android.
Advanced Gestures and Animation with Reanimated.

Cluster: The UI thread vs JS thread distinction, Reanimated shared values and worklets, the Gesture Handler API, driving animations off the UI thread for 60 fps, interpolation, and composing gestures (pan, pinch, tap) into interactive transitions.

React Native's default Animated API drives animations from the JavaScript thread, which means a busy JS thread, one handling a data fetch or a state update, can drop animation frames. Reanimated 2+ solves this by compiling "worklet" functions to run entirely on the UI thread, keeping gesture tracking and interpolation smooth regardless of JS load. A shared value is the atomic unit: it lives on the UI thread, updates synchronously with finger position, and drives derived animated styles through useAnimatedStyle. Gesture Handler replaces the platform's default touch system with a more composable model that resolves conflicts between nested gestures (pan inside a scroll, for example) in a predictable way. The conceptual shift here is accepting that some code must be written to run in a restricted worklet environment, no arbitrary JS APIs, no closures over mutable state, rather than as ordinary React component code.

Handle: Build a swipe to dismiss card or a draggable bottom sheet that tracks the finger in real time and springs to a resting position, and prove it stays smooth even while the JS thread is artificially busy.
Expert Native Modules and the New Architecture.

Cluster: The legacy bridge and its serialization cost, the new architecture (Fabric renderer, TurboModules, JSI, codegen), writing or binding a native module to reach platform APIs, and reasoning about where the JS/native boundary helps or hurts.

The original React Native bridge serialized all JS to native communication to JSON strings and passed them asynchronously across a thread boundary, convenient but expensive for high frequency calls. The new architecture replaces this with JSI (JavaScript Interface), a C++ layer that lets JS hold direct references to native objects and call native methods synchronously without serialization. TurboModules use JSI to load native modules lazily and call them with near zero overhead; Fabric is the new renderer that integrates with JSI so layout and mounting happen synchronously when needed. Codegen takes TypeScript or Flow type annotations as the source of truth and generates the native side boilerplate, reducing the surface area for type mismatches between JS and native.

JSI lets JS hold a direct reference to a native object, skipping the JSON round trip entirely.

Writing your own TurboModule, or wrapping a third party native SDK, forces you to understand where the boundary sits, what it costs, and how to keep it thin.

Handle: Expose one piece of native functionality (for example, a device sensor or a third party SDK) to JS through a TurboModule style interface, and explain in plain English what JSI changed versus the old asynchronous bridge.
Expert Debugging, Profiling, and Production Observability.

Cluster: Modern debugging tooling and the JS debugger, profiling the JS and UI threads, native crash inspection, source mapped crash and error reporting in production, performance monitoring, and structured logging across both platforms.

Development time debugging in React Native has historically been friction heavy; the new architecture and Expo's tooling have improved this, but you still need to know which debugger attaches to the JS runtime (Hermes Inspector, Chrome DevTools via the new debugger protocol) and how to use it. Profiling requires thinking in two tracks: JS thread flamecharts reveal slow renders and expensive computations; UI thread traces (visible in Xcode Instruments or Android GPU profiler) reveal layout and draw passes that miss frame budget. In production, symbolicated crash reports require uploading source maps and dSYMs as part of your build pipeline, without them, native crash stacks are unreadable. A crash reporting service (Sentry is the most common choice) combined with structured logging gives you the visibility to diagnose issues from real devices without being able to attach a debugger. Always verify the source map upload is working on your first production build, not after your first production crash.

Handle: Diagnose a real performance or crash issue end to end, reproduce it, profile to find the cause, fix it, then wire up source mapped crash reporting so the same class of bug surfaces with a readable stack trace from real users' devices.
Master Build, Release Pipeline, and App Architecture Ownership.

Cluster: Signing and credentials for both stores, build profiles and CI/CD for app binaries, store submission and review realities, staged rollouts and versioning, over the air JS updates and their boundaries, and owning the end to end architecture and release cadence of a production app.

Shipping a React Native app is not one action but a pipeline: code signing (provisioning profiles and certificates for iOS, keystore for Android), build configuration (debug, staging, production profiles), CI/CD that produces signed binaries reproducibly, and store submission with metadata, screenshots, and compliance answers that vary by category and region. Both stores impose review timelines you cannot control, which makes staged rollouts and over the air update strategies important: OTA updates (via Expo Updates or a similar service) let you ship JS only fixes without a store review cycle, but they are bounded by the store guidelines, you cannot change core functionality or add new native code this way. Owning this layer means you can answer: what is the minimum version of the native binary in the wild, what JS bundle are those users running, and what is the safe update path? Producing a written, repeatable release runbook, not just doing it once, is what separates an architect from someone who got lucky on the first ship.

Handle: Produce a written, reproducible release runbook that takes a commit to both stores, environments / secrets, signing, automated build, submission, staged rollout, and an OTA update path for JS only fixes, and dry run it through at least one full build and submit cycle.
A note on specifics: React Native, Expo, React Navigation, Reanimated, and the surrounding ecosystem move quickly. Version numbers, API signatures, and default behaviors mentioned in documentation can change between minor releases. Always cross reference the current official docs for the library version your project uses rather than relying on any secondary source, including this guide, for precise syntax or configuration values.


Part 4. High Level Lesson.

React Native, Cross Platform Mobile: The Complete Mini Course.

React Native lets you write JavaScript/TypeScript and React components that compile to genuine native widgets on iOS and Android, not a WebView, not a wrapper, but the same controls the platform's own apps use. That's the whole promise and the whole difficulty: you must think in two runtimes simultaneously, a JS engine running your product logic, and a native layer rendering real UI, and understand how they talk to each other, where that conversation is cheap and where it's expensive.

By the end of this lesson you will be able to: build real screens with the correct native primitives; lay them out with Flexbox that survives every screen size; wire multi screen navigation with deep linking; manage server data correctly (loading/error/optimistic updates); make long lists fast; branch cleanly between iOS and Android and make the Expo vs bare call with eyes open; build silky gesture driven animations that survive a busy JS thread; understand what's actually happening at the JS/native boundary (and extend it yourself); diagnose real bugs with real tools instead of guessing; and own a full build and release pipeline to both app stores, including hot fixing JS bugs without a store review.

The ten levels build on each other in a strict dependency chain: you can't reason about navigation headers (L3) without knowing what a fixed height layout region is (L2); you can't reason about list performance (L5) without knowing what state is (L4's ephemeral vs server split matters directly); you can't understand Reanimated (L7) without knowing there are two threads (introduced properly in L7, deepened in L8); and you can't debug production (L9) without understanding the JS/native boundary you just learned to build (L8). Work through them in order.

A note on specifics, repeated because it matters: React Native, Expo, React Navigation, Reanimated, and the whole ecosystem move fast. Version numbers, exact API shapes, default values, and library names in this lesson can drift. Where you're about to ship real code, verify against current official docs (reactnative.dev, docs.expo.dev, reactnavigation.org) rather than trusting any static document, including this one, for precise syntax.

How to use this lesson.

Read it top to bottom once for the mental models, then come back to specific levels when you're actually building. Ask me to go deeper on any concept, quiz you, or work through a concrete example, I have room to do that because this file was written to leave most of the conversation free. When you hit a real project and need exact current API syntax, say so and I'll flag it rather than guess.

The 10 Level Map.

Level 1, Core Components and the Render Model.

Capability: Scaffold a project, write function components in JSX, and render View, Text, Image, ScrollView in a working app. Understand that JSX compiles to descriptions of native widgets, not HTML, and that there is no DOM. Distinguish props from state.

Cluster: View/Text/Image/ScrollView, JSX as a description of native views, props vs state, the function component render loop, why there is no DOM.

Teaching.

Think of yourself as an architect: your JSX is a blueprint, and the React Native runtime is the contractor that builds real rooms from it, UILabel/UIImageView on iOS, TextView/ImageView on Android. You never touch those native widgets directly. There is no in React Native because a is an HTML element living in a browser's DOM, and React Native has no browser, no DOM, no HTML parser, no CSS engine, it has a JS runtime, a native rendering layer, and a bridge (or newer JSI mechanism) between them. When you write, you're describing a native container widget, full stop.

The render sequence: (1) your JS executes and function components produce a virtual tree description; (2) React diffs the new tree against the previous one; (3) the list of changes is carried to the native side (via the bridge historically, JSI in the New Architecture, L8 covers this fully); (4) the native side creates/updates/destroys real native view objects, exactly what a Swift or Kotlin dev would create by hand; (5) the OS composites those views into pixels. The user cannot tell the difference from a "real" native app because there is no difference at this layer.

The render loop itself is a contract. Every time props change (parent re renders, passes new values) or state changes (useState setter called), your function re runs, producing a new description that gets diffed and patched. Describe becomes diff becomes patch becomes repeat. You never manually mutate a view; you update state and the framework figures out what changes in the native tree. And crucially: if a view isn't currently described by a component in your tree, it doesn't exist. There's no document.getElementById escape hatch. The component tree is the single source of truth for everything visible.

The core catalog, each mapping directly to a native widget: View (universal container, no intrinsic appearance, maps to UIView/ViewGroup, your substitute for ), Text (the only way to render text, a bare string inside a View throws a runtime error; maps to UILabel/TextView), Image (renders local or remote bitmaps; maps to UIImageView/ImageView; unlike, requires explicit width/height for remote URIs or it renders as an invisible zero size box, because RN has no way to know remote image dimensions until download completes, this trips up nearly everyone from HTML), ScrollView (scrolls its children, but renders all of them immediately regardless of visibility, fine for short bounded content like a bio, wrong for long dynamic lists, which is FlatList's job in L5), TextInput, Pressable (modern touch wrapper, supersedes TouchableOpacity), SafeAreaView (insets content from notches/status bars, essential from your very first screen), and StatusBar.

Props vs state, the two inputs to any component: props are read only inputs from a parent, like function arguments the caller decides, and flow down the tree; events flow back up via callback props. State is data a component owns and manages itself, created with useState, and changing it (via the setter, never by direct mutation) schedules a re render. A purely display driven screen is mostly props; state enters when something is genuinely interactive.

Pitfalls worth internalizing now.

Reaching for // out of muscle memory (map mentally: div becomes View, p/span becomes Text, img becomes Image, button becomes Pressable+Text). Rendering bare text outside. Forgetting explicit dimensions on Image with a remote URI (zero size, invisible). Using ScrollView for large dynamic lists (fine to 100 items, breaks or feels broken past that). Mutating state directly  instead of calling the setter, React never finds out, so it never re renders.

Prove it: Build a single static profile screen from scratch using only core components, an avatar Image, a name Text, a scrollable bio in a ScrollView, wrapped in SafeAreaView, and explain out loud why // don't exist and what each component actually renders to on iOS and Android.

Level 2, Flexbox Layout and Styling.

Capability: Build adaptive layouts with StyleSheet, understand that all dimensions are density independent units (not pixels), apply RN's Flexbox defaults correctly (column main axis, flex shorthand) without cargo culting web CSS, and produce layouts that survive a range of screen sizes.

Cluster: StyleSheet, density independent unit model, RN's Flexbox defaults, justify/align, absolute positioning, SafeAreaView, designing for many screen sizes and notches.

Teaching.

Picture packing a moving truck: you stack boxes from the top toward the back by default (RN's main axis is column, not row like web CSS, the single biggest source of beginner layout confusion). is the instruction "give this box whatever room is left", the refrigerator that fills remaining space. And some trucks have awkward wheel wells or a raised roof beam, those are notches, home indicators, and status bars; SafeAreaView is the tape on the floor that says don't stack past this line. Column first stacking, flex grow shorthand, and safe insets are 80% of RN layout.

StyleSheet.create doesn't parse CSS strings, every style is a plain JS object. It gives you two real things: dev time validation (typos like fontWieght get flagged) and, historically, ID based referencing so style objects don't need to be recopied across the bridge every render. Inline styles work fine too; StyleSheet.create is a good habit, not a hard requirement.

Density independent units: RN layout numbers are logical pixels/points, converted to real screen pixels by the device's pixel ratio, is 200 physical pixels on a 2 no screen, 300 on a 3 no screen. You never write px. gives you the multiplier if you ever need a true 1 physical pixel line (StyleSheet.hairlineWidth is the pre built constant for this). For screen size queries, prefer the reactive useWindowDimensions hook over the one time snapshot, the latter won't re render your component on rotation.

Flexbox differences from web CSS (via Yoga, RN's C++ layout engine): flexDirection defaults to column not row; alignContent defaults to not stretch; flexShrink defaults to not; position defaults to relative not static. The flex shorthand is also different, in RN it's a single number, not CSS's three value grow/shrink/basis: a positive integer means "take this share of remaining space," means "take only what your content needs." You'll write constantly to mean "fill available space." The classic layout skeleton is: root container becomes fixed height header becomes scrollable middle becomes fixed height footer. justifyContent distributes along the main axis (vertical by default); alignItems aligns along the cross axis (horizontal by default), memorize /center/// for justify, and /center//stretch (the default) for align.

Absolute positioning: pulls a view out of flex flow entirely; it's then positioned relative to its nearest ancestor with (the default, so usually the direct parent), via top/bottom/left/right. It overlays siblings rather than displacing them, correct for badges, floating buttons, overlays.

SafeAreaView and safe area insets: modern devices have notches, Dynamic Islands, rounded corners, and home indicators that intrude into the display rectangle. The community standard package is (not RN core's built in version, which has weak Android support), it exposes SafeAreaProvider (wrap your app root once), SafeAreaView, and the useSafeAreaInsets hook for applying insets selectively (e.g., only bottom, because a nav header already handles top).

Adapting to screen size: there are no media queries in RN. You branch programmatically, useWindowDimensions for reactive width/height, or width thresholds like as a tablet heuristic (verify against your actual design targets; community packages like offer isTablet).

Pitfalls worth internalizing now.

Forgetting on the root View, a View shrinks to wrap its content, and if content hasn't rendered yet (or is a ScrollView) the container collapses to zero height, making the whole screen look blank. Hardcoding heights for regions meant to adapt (works on your simulator, breaks on every other size, only intentionally fixed elements like headers/buttons get hardcoded heights). Confusing ScrollView's style prop (outer container) with contentContainerStyle (the actual scrollable content area), padding/background set on the wrong one silently does nothing useful. Importing SafeAreaView from RN core instead of (insets return zero, especially on Android). Double applying bottom inset to both padding and a fixed height (bar ends up twice as tall as intended). Reading once at mount instead of useWindowDimensions (layout doesn't respond to rotation). Setting only iOS shadow properties (shadowColor/shadowOffset/shadowOpacity/shadowRadius) and shipping flat, shadow less cards to Android, which needs the separate elevation integer property, you must set both.

Prove it: Reproduce a given app screen (header, scrolling content, pinned bottom bar) pixel faithfully on both a small phone and a tablet using only Flexbox and SafeAreaView, no fixed heights for the flexible regions.

Level 3, Navigation and Multi Screen Architecture.

Capability: Wire up stack, tab, and drawer navigators; structure the navigation tree; pass typed route params without prop drilling; configure headers; set up deep linking so an external URL opens the correct screen, even cold start.

Cluster: Stack/tab/drawer navigators, navigation tree and route params, deep linking and URL mapping, headers and screen options, JS driven vs native screen primitives.

Teaching.

Picture a building: a lobby with a floor plan (the tab navigator, always visible, knows how to get you anywhere), one wing with an elevator maintaining a push/pop history (the stack navigator, push goes up a floor, back pops you down), and other wings that are flat, teleport only (standalone screens with no sub navigator needed). Deep linking is the fire escape map on the outside wall: "if URL arrives, go directly to the Detail floor of the Items wing with item 42 loaded, even from a cold start." React Navigation is the community standard library that draws this whole diagram; it composes navigators into a tree mirroring your app's UX hierarchy.

Navigators come in three flavors and nest freely: a stack navigator maintains an ordered array of screens, push adds to the top, back pops it, and each platform gets its native transition feel. A tab navigator renders a persistent tab bar and swaps which child is visible without pushing to any stack; each tab retains its own independent state (and can host its own sub navigator, a tab whose first screen is itself a stack is the single most common production shell). A drawer navigator hides sections behind a slide in panel. The parent navigator owns outer chrome (tab bar, drawer toggle); nested children own their own inner chrome (back button, stack header), and you must explicitly turn off the parent's default header ( on the Tab.Navigator) or you get a double header bug.

NavigationContainer sits once at your app's root: it holds the full serializable navigation state, provides the navigation context that useNavigation/useRoute trace back to, and is the integration point for deep links (via its linking prop) and state persistence.

Screen components automatically receive navigation (methods: navigate, push, goBack, setOptions, event listeners) and route (name + params) props. Non screen components use the equivalent useNavigation/useRoute hooks. Route params are plain serializable values only, never functions or class instances, they won't survive serialization, passed like and read via route.params.itemId. For a Detail screen to communicate back to a List screen, prefer shared state (Zustand/Context/the server cache from L4) over callback params, which break deep link serialization.

Typed params are a real discipline win: declare a param list type per navigator, pass it as a generic to the navigator factory, and TypeScript now catches wrong or missing params at every call site.

navigate vs push matters: navigate goes to an existing instance of a screen already in the stack if one exists; push always adds a fresh entry regardless. Use push when each visit should be independent (drilling into nested categories); relying on navigate when you wanted a fresh screen is a classic source of stale params bugs.

JS driven vs native stack: the original renders header, animation, and gesture handling entirely in JS, flexible, costs a frame of overhead. The newer delegates to the platform's actual navigation primitives (UINavigationController on iOS, Fragment transactions on Android), smoother, matches native back gesture feel exactly, less JS customizable. Prefer native stack for new apps unless you need heavy header/tab customization.

Deep linking: you map URL paths to screens via the linking prop's config.screens object, mirroring your nested navigator structure. On cold start or warm start, React Navigation walks the config, extracts params (always strings from URL segments, coerce yourself: ), and constructs the correct stack underneath so the back button still works sensibly. iOS needs a URL scheme (or Universal Links over HTTPS for the hardened production version); Android needs an intent filter (or App Links). Expo handles the wiring via and the scheme field in app.json.

Pitfalls worth internalizing now.

Double header on a tab that hosts a stack (fix: on the Tab.Navigator, let the nested stack own its header). Navigating to a screen nested in a sibling tab without the nested navigation syntax (, a flat call from outside the nesting throws or silently no ops). Treating deep link params as numbers when they always arrive as strings (always coerce). Android hardware back exiting the app instead of popping one screen (usually means there's only one screen on the stack, check your linking config nests Detail correctly under List). useNavigation without a typed generic losing autocomplete and type safety. Stale params after navigate back then forward because navigate collapsed to an existing instance instead of pushing fresh (use push when you want a guaranteed fresh screen). Calling setOptions for dynamic headers outside a proper useEffect dependency array.

Prove it: Wire a three tab app where one tab is a stack (list becomes detail becomes edit), pass an item id through route params, and make a deep link open the detail screen directly from a cold start.

Level 4, State, Data Fetching, and Async.

Capability: Manage local state, lift shared state appropriately, recognize when a dedicated solution beats plain useState, fetch with proper loading/error/success states via a server cache library, apply optimistic updates, and persist user data with the right storage tier.

Cluster: Local vs shared state, lifting state, async fetching with loading/empty/error states, a server cache library for queries/mutations, optimistic updates, local persistence (key value and secure storage).

Teaching.

Picture a library: you deciding which shelf to walk to is ephemeral UI state, exists only in your head, resets if you leave and come back. The catalog of what books exist and who has them checked out lives on the library's server, server state, your app didn't create that data, it just requested a copy that might already be stale. The mental shift this level demands: stop thinking of fetching as "get data, put it in state" and start thinking "subscribe to a slot in a shared cache that knows freshness on its own."

Ephemeral UI state, active tab, modal open/closed, in progress search text, accordion state, belongs in useState/useReducer. Fast, local, zero overhead; don't reach for a global library here. Server/cached state has a genuinely different lifecycle: fetched async, can go stale, often needed by multiple screens at once, needs rollback on failed mutations. React's built in hooks have no concept of staleness, dedup, background refetch, or rollback, hand rolling this in useEffect is the well known trap that produces four bugs at once: no cleanup (response arrives after unmount), no deduplication, missing error handling, loading state that resets even after unmount.

A server cache library (TanStack/React Query is the dominant choice; SWR is lighter) maintains an in memory key/value cache keyed by tuples like. Any component subscribing to a key gets: an immediate cache hit if fresh, a background fetch if stale/absent, automatic re render of every subscriber when new data lands, deduplication (ten subscribers to the same key = one network request), and structured isLoading/isFetching/isError/data/error state for free. staleTime is the critical tuning knob: how long cached data is trusted before a background refetch triggers on next mount, tune per resource based on how often it actually changes.

useMutation separates "sending a write" from "reading cached data" and gives you the full optimistic update lifecycle in three callbacks, all three of which every optimistic mutation should implement: onMutate, first cancel in flight queries for that key (critical: an in flight background refetch can land after your optimistic write and silently overwrite it with stale data), snapshot the current cache value for rollback, then write the optimistic value immediately. onError, restore the snapshot. onSettled (not onSuccess, settled fires on both outcomes), always invalidate the query so the cache re syncs with whatever the server actually committed, since the optimistic guess might not exactly match (e.g., a server set timestamp you didn't populate).

Local persistence: cached server state lives in memory and dies with the process. For preferences, filter selections, auth tokens, onboarding flags, you need real persistence. AsyncStorage  is simple, unencrypted, string key becomes value, async, right for non sensitive prefs. SecureStore (or bare workflow equivalents) is encrypted via the device keychain/keystore, right for tokens and secrets, but has per value size limits and is meaningfully slower, so never stash a large JSON blob there "to be safe." Both are promise based, so read once at startup, hydrate a hydrated boolean flag alongside your state, and gate rendering (and especially gate starting any network request) on that flag, otherwise you fire a fetch with the default filter, then immediately re fetch with the stored value, producing a flicker and a wasted request.

The event loop and useEffect: RN's JS thread is a single threaded event loop identical in model to the browser's. await yields control back to the loop so a fetch never blocks the UI, but the resulting state update and re render happen asynchronously with no interaction relative timing guarantee. useEffect runs after paint and is the right place to start a fetch only when you're not using a server cache library, with TanStack Query, useEffect for data fetching largely disappears; legitimate remaining uses are native event subscriptions, timers, and syncing to storage.

Pitfalls worth internalizing now.

Fetching in useEffect with raw useState (four bugs at once, described above, use useQuery instead, or at minimum an AbortController and a cleanup flag). Forgetting the hydrated guard on persisted state (double fetch and a flash of wrong content). Missing as the very first line of onMutate (a stale background refetch silently clobbers your optimistic value, making the mutation look like it never happened). Skipping invalidateQueries in onSettled (optimistic value can permanently diverge from what the server actually committed). Using SecureStore for large non sensitive data (slow, size limited, belongs in the query cache or a dedicated SQLite/MMKV layer instead). Conflating isLoading (true only on the very first load with no cached data) with isFetching (true on any in flight request including silent background refreshes), showing a full screen spinner on isFetching makes your list disappear and reappear on every background refresh. Forgetting a React error boundary around data screens, a render time throw (bad data shape, undefined access) crashes to a white screen with zero recovery path, and RN has no browser devtools equivalent to explain what happened to the user.

Prove it: Build a screen that fetches a remote list with proper loading/empty/error UI, persists the user's last filter across app restarts, and performs one mutation with an optimistic update that rolls back on failure.

Level 5, Lists and Rendering Performance.

Capability: Reach for FlatList/SectionList instead of mapping over ScrollView for non trivial data; supply a stable keyExtractor; memoize items; provide getItemLayout; understand and tune windowing; avoid inline function/object props in list paths; measure before optimizing.

Cluster: FlatList/SectionList virtualization, keyExtractor and stable keys, item memoization, getItemLayout, windowing knobs, avoiding inline functions/objects in render, measuring re renders, choosing a higher performance list when scale demands it.

Teaching.

Picture a library with ten thousand books: a naive librarian pulls every book onto the floor before a visitor can see anything, slow and a mess. A smart librarian keeps almost everything shelved and only pulls the dozen near the patron's current position, returning passed books and fetching upcoming ones as the patron walks. That's exactly virtualization, FlatList keeps only a window of rendered items alive, recycling as the user scrolls, so memory and render work stay proportional to viewport, not dataset size.

The second half of the intuition is re renders: every parent re render re invokes every function it contains. An inline arrow function passed as renderItem is a brand new function object every render; React sees a new reference and re renders the child even if the underlying data is byte identical. Multiply by hundreds of items and you drop frames before the user scrolls a single pixel. Render economy means being miserly about two separate things: how many items exist in the view hierarchy at once (virtualization), and how often each existing item updates when nothing actually changed (memoization).

FlatList mechanics: it wraps VirtualizedList, which wraps ScrollView with windowing. Key knobs: initialNumToRender (items rendered before first paint), windowSize (a viewport height multiplier, default around 21, verify current docs, defining the total render window centered on scroll position), maxToRenderPerBatch (items added per scroll triggered batch). Items scrolling out of the window are unmounted (native views destroyed, though RN doesn't reuse view instances the way Android's RecyclerView does, React element creation is still much cheaper than the initial native view creation, so it wins anyway).

Keys and reconciliation: React's reconciler matches elements between renders via key. A stable, unique key (a real ID) lets React reconcile with a simple map lookup. An unstable key, array index on reorderable/filterable data, or, forces React to treat every render as though all items are brand new, destroying and recreating views for no reason. Index keys are only safe for genuinely static, never reordered lists.

Memoization: short circuits a re render when all props are shallowly equal to their previous values. This only pays off if the props it's checking actually are stable, which means for handlers (so renderItem/onPress keep the same reference across parent renders) and StyleSheet.create (not inline style object literals, which allocate a new object every render) for styles. React.memo does shallow equality, if a parent recreates a data object inline on every render (e.g., from an ad hoc transform), each item prop is a "new" reference every time regardless of whether the values changed, and memoization silently does nothing. Fix by keeping the data array itself a stable reference (from a query cache, or wrapped in useMemo).

getItemLayout: normally VirtualizedList measures each item's height by rendering it off screen before it can accurately place the scroll indicator or support scrollToIndex. If every item has a fixed (or formulaically predictable) height, getItemLayout supplies offset and height directly from the index, without measuring, this unlocks instant, accurate scrollToIndex and removes measurement overhead. If heights genuinely vary, don't fake this, let the list measure, or your scroll indicators and scrollToIndex will land wrong.

The measurement first workflow: add a render counter (useRef incremented on every render, displayed in DEV ) to your item component and scroll, if items at the top re render while you scroll the middle, that's a prop stability problem, not a virtualization problem, and needs fixing first. Use the in app Perf Monitor (shake device / Cmd+D) for a rough JS FPS / UI FPS read, and the React DevTools Profiler for precise per component render timing. Only then apply fixes in order: switch ScrollView+ to FlatList if you haven't; stabilize keyExtractor; wrap items in React.memo; stabilize renderItem and callbacks with useCallback; move styles into StyleSheet.create; add getItemLayout for fixed heights; tune windowing knobs only if measurement showed a specific bottleneck; handle images correctly (explicit dimensions always, a caching image library like or FastImage instead of core Image for lists of hundreds+, avoid in tight cells since it triggers more layout recalculation than cover/stretch with fixed dimensions); re measure.

FlashList  is the community answer when full FlatList optimization still doesn't hit your frame rate target, it reuses component instances rather than mounting fresh ones on recycle, which is a fundamentally different and more aggressive model. It requires estimatedItemSize (or getItemLayout) and strict discipline: item components must be purely data driven with zero instance level side effects (timers, subscriptions), because the same component instance gets handed new data as it recycles.

Pitfalls worth internalizing now.

Array index as key on reorderable/filterable data (items appear in wrong positions or animate wrong after a filter). Nesting FlatList inside ScrollView (explicit console warning; breaks Android scroll behavior; if you need a header, use ListHeaderComponent, not a wrapping ScrollView). Expecting React.memo to help when the data objects themselves are recreated every render (fix the data source's stability, not the memo). Wrong or incomplete getItemLayout math that ignores separators or section headers (scroll indicators jump, items overlap). Enabling removeClippedSubviews on iOS without testing, it's an Android targeted GPU optimization that can cause disappearing/blank items on iOS; gate it with. Calling scrollToIndex on a large list with no getItemLayout (explicit warning, wrong landing position). Over optimizing before measuring, memoization's comparison overhead is not free, and wrapping a single cheap Text element in React.memo can cost more than it saves. Switching to FlashList without reading its recycling constraints (instance level state/timers break silently on recycle).

Prove it: Take a janky list of thousands of items with images and make it scroll smoothly, diagnose the wasted re renders, add memoization and stable keys, and demonstrate the before/after with a frame rate or render count measurement.

Level 6, Platform Differences and the Expo vs Bare Decision.

Capability: Use Platform.select and platform specific file suffixes deliberately, respect per platform UX conventions, and make a defensible, informed decision between the Expo managed workflow and the bare workflow for a given project.

Cluster: Platform.select and platform specific files, per platform UI/permission/back button conventions, managed vs bare tradeoff, config plugins and prebuild, choosing runtime/tooling for a project's native dependency needs.

Teaching.

Think of RN's cross platform promise like a good bilingual translator: not identical sentences in both languages, but sentences that mean the same thing expressed in each language's own idiom. "Cross platform" means your intent travels the boundary, not that pixels are byte identical. iOS and Android are genuinely different systems with users who've internalized years of platform convention, ignore that and you get an app that feels subtly foreign on both.

Three branching primitives, different granularity: Platform.OS is a plain string (//) for boolean logic. is a dictionary lookup that works for any value type, numbers, style objects, even component references, cleaner than an if chain for single values. Platform specific file extensions (Component.ios.tsx / Component.android.tsx) are the right tool when divergence is large enough that a single file gets unreadable, Metro resolves the correct one automatically at import time, with zero runtime branching, and each platform only bundles what it needs. Rule of thumb: single value differs becomes Platform.select; a logic block differs becomes Platform.OS conditional; the whole component/screen differs becomes platform files; shared logic with different UI becomes a shared hook plus platform specific view files.

Where the platforms genuinely diverge, not just cosmetically: navigation, Android has a system back gesture/hardware button requiring explicit BackHandler listeners on screens where default behavior is wrong (with mandatory cleanup in the effect's teardown, or listeners stack across remounts); iOS's swipe back is handled by the navigator and has no BackHandler equivalent at all. Safe areas, inset values differ per device/platform even though abstracts the API; never hardcode a pixel offset, always query at runtime. Permissions, iOS permissions are one shot: deny once and you cannot re prompt in app, you must send the user to Settings; Android has a "don't ask again" state but permits re requesting before that point. Code handling only the happy path works on Android and silently breaks on iOS, every permission gated feature needs explicit denied and permanently denied handling. Typography, iOS defaults to San Francisco, Android to Roboto, and font weight ladders don't map 1:1 between them. Shadows, iOS uses shadowColor/shadowOffset/shadowOpacity/shadowRadius; Android uses the single elevation integer; each platform silently ignores the other's properties, so you set both or ship flat cards on one platform. Keyboard behavior, KeyboardAvoidingView's behavior prop wants on iOS, usually on Android. Status bar, Android lets you set background color and icon style; iOS only lets you control icon style (the bar itself is transparent).

The Expo managed workflow is renting a furnished apartment: puts Expo in charge of the native layer, you write JS/TS, EAS Build compiles the native project on Expo's servers, you never open Xcode or Android Studio. The value is the curated Expo SDK (camera, location, sensors, secure storage, etc., pre integrated into Expo Go and managed builds), as long as your native needs are covered, you ship faster and avoid a whole class of native config bugs. Config plugins are JS functions that transform app.json/app.config.js into real native project modifications during, letting managed apps configure native behavior (most third party libraries ship their own plugin) without touching native files. Prebuild  is the command that actually generates / from your config, run it, and if you then commit and start editing those directories yourself, you've entered the bare workflow, one way.

The bare workflow is owning a house: / are committed and yours to maintain, Gradle tweaks, signing yourself, in exchange for being able to use any native library including ones with no config plugin. Critically, bare doesn't mean no Expo, Expo SDK packages and EAS Build both still work fine in bare projects; you only lose the "Expo fully owns the native layer" guarantee. Plain React Native CLI (Expo not involved at all) is the extreme end, trading away EAS Build and the curated SDK for the smallest possible abstraction.

Making the call is a capability audit, not a taste preference: list every native capability the app needs today and on the roadmap, check Expo SDK docs for each (supported out of the box / via config plugin / not supported, bare required), and if anything in that third bucket is on the critical path, start bare; otherwise start managed and revisit at the first real wall. Write a one page decision record (an ADR: context, decision, consequences, alternatives considered) so future teammates understand why. Doing this audit before the first line of app code beats discovering the wall three screens in.

Pitfalls worth internalizing now.

Piling Platform.OS conditionals inside a single shared component past two or three branches instead of splitting into platform files (extract shared logic to a hook, split the UI). Hardcoding status bar height or safe area insets as magic numbers (always useSafeAreaInsets). Forgetting BackHandler listener cleanup on unmount (handlers stack, fire multiple times per back press after remount). Starting managed and hitting a native dependency wall mid project, forcing a disruptive mid project prebuild/eject that suddenly requires Xcode/Android Studio for every developer (do the capability audit first). Applying only iOS shadow properties and shipping flat Android cards. Treating (a legacy command) as the current path to bare, it's now; any doc mentioning eject is a signal it may be outdated. Testing only in simulators/emulators, which don't accurately model home indicator behavior, some safe area insets, camera, biometrics, or real permission dialogs, gate permission and layout sensitive features on a real device test. Assuming bare means losing Expo libraries entirely (it doesn't, default to Expo SDK packages for anything they cover, even in bare).

Prove it: Write up a one page decision record for a hypothetical app choosing managed vs bare, list the native capabilities it needs, map each to whether it's supported out of the box, then implement one screen that legitimately diverges in behavior between iOS and Android.

Level 7, Gestures and Animation with Reanimated.

Capability: Understand the JS thread/UI thread split and why it causes jank; write Reanimated worklets that run entirely on the UI thread; compose gestures with Gesture Handler; interpolate shared values into smooth animated styles; diagnose and fix dropped frames.

Cluster: UI thread vs JS thread distinction, Reanimated shared values and worklets, the Gesture Handler API, driving animations off the JS thread for 60fps, interpolation, composing gestures.

Teaching.

Imagine painting a portrait while someone keeps interrupting with questions, every interruption stops your brush, and if they talk fast enough the painting visibly stutters. That's exactly what happens when you drive animation with setState: the JS thread is your painter, and every render cycle, network callback, or event handler is an interruption competing for a 16ms frame budget that JS routinely blows. Now imagine hiring a second painter who works in a silent room next door: you describe the animation once, "start here, end there, spring constant X", and that painter runs uninterrupted no matter how loud your room gets. That second painter is the UI thread; the description is a worklet; the variable both painters share to coordinate is a shared value.

Two threads, historically one bridge: JS executes on a background JS thread; native UI draws on the main/UI thread. In the old architecture these talked over an asynchronous, serializing bridge, every animation frame driven from JS paid a serialization round trip cost even in the best case, and dropped frames under bridge congestion in the worst. Reanimated solves this by compiling small annotated JS functions called worklets to run directly on the UI thread, never crossing the bridge during the animation loop. Gesture Handler solves the touch input half: it replaces RN's default JS routed touch system with native recognizers (UIGestureRecognizer on iOS, GestureDetector on Android) that report gesture state directly to worklets, again, no bridge round trip.

Shared values are the JS and UI synchronization primitive: creates one; reading/writing from JS looks synchronous but is really a shared slot both sides can access, a gesture handler updates it on the UI thread while Reanimated reads it, with zero round tripping. wraps a worklet that re runs on the UI thread every time a referenced shared value changes, applying the resulting style directly to the native view with zero JS involvement mid animation. Animation functions (withSpring, withTiming, withDecay, withSequence, withRepeat) are assigned to a shared value's, doesn't set the value to zero immediately, it tells the UI thread runtime to animate toward zero using spring physics, consumed frame by frame on that thread. interpolate maps an input range to an output range, e.g. derive fading opacity from the same translation driving a card's horizontal position, so both stay perfectly synchronized without explicit coordination. Extrapolation.CLAMP prevents the interpolated value from overshooting when the input exceeds the defined range.

Gesture Handler's composable API, callbacks are automatically treated as worklets. Compose with Gesture.Race, Gesture.Simultaneous, Gesture.Exclusive for conflict resolution between nested recognizers (a pan gesture inside a ScrollView is the classic case, requiring to make both cooperate). Wrap the target with, and the whole tree must sit inside a root level, forgetting this is the single most common setup mistake: taps still work, but Pan/Pinch are silently swallowed.

runOnJS is the deliberate escape hatch: you cannot call a JS thread function (a setState call, a navigation action, a Redux dispatch) directly from inside a worklet, wrap it as, which schedules an asynchronous call back to the JS event loop. This is also how you bridge a completed animation (e.g., a dismiss gesture crossing its threshold) back into a React state update. The conceptual leap this level demands: accept that worklet code runs in a restricted environment, no arbitrary JS APIs, no closing over ordinary mutable JS thread state, rather than as ordinary component code.

Setup requirements: the Reanimated Babel plugin ( in babel.config.js, must come after preset transforms) transforms annotated functions so the runtime can serialize and relocate them to the UI thread, skip it and you get a cryptic runtime error, or worse, silent JS thread execution that only reveals itself as stutter under load. Import Animated from, never from, Reanimated's own Animated.View/Animated.Text are the only things that accept useAnimatedStyle output.

Pitfalls worth internalizing now.

Forgetting the Babel plugin (cryptic worklet errors, or an animation that silently drives from JS and stutters under load, the giveaway is that it works on an idle simulator). Missing GestureHandlerRootView (Pan/Pinch swallowed, taps still fine). Calling a JS function directly from inside a worklet instead of wrapping with runOnJS (TypeError or silent no op). Reading directly inside JSX to drive conditional rendering, shared values are not reactive to React's render system, so this gives a stale snapshot at render time, not a live subscription; use useDerivedValue/useAnimatedReaction + runOnJS to bridge back to real React state instead. Importing Animated from core instead of Reanimated (styles silently fail to apply, no error thrown). The naive PanResponder + approach, tracks fine on an idle simulator, stutters badly on a real device under any JS load, which is the entire reason Reanimated exists. Misunderstanding withSpring's config, it's physics parameters (damping, stiffness, mass), not a duration; higher damping = less oscillation, lower stiffness = slower, typical "snappy" values are damping 15, 25 / stiffness 150, 300. Composing conflicting gestures (pan inside a ScrollView) without explicit Gesture.Simultaneous or, one or the other silently stops working.

Prove it: Build a swipe to dismiss card or a draggable bottom sheet that tracks the finger in real time and springs to a resting position, and prove it stays smooth even while the JS thread is artificially busy (e.g., a setInterval that burns 100ms of JS thread time every 200ms).

Level 8, Native Modules and the New Architecture.

Capability: Understand the legacy bridge's limitations, understand what JSI/Fabric/TurboModules/Codegen replace it with, write or bind a native module on both platforms, and reason about where crossing the JS/native boundary helps vs hurts.

Cluster: The legacy bridge and its serialization cost, the New Architecture (Fabric, TurboModules, JSI, Codegen), writing/binding a native module, reasoning about the JS/native boundary as feature vs liability.

Teaching.

Picture a diplomatic embassy in a foreign city: the JS engine speaks only its own language and can't touch the city directly. An embassy official needing something writes a request, hands it to a courier, who carries it to city hall, waits in line, and returns with a reply, meanwhile the official just waits. That's the legacy bridge: every JS to native call serialized to JSON, queued, shipped across an asynchronous boundary, deserialized, executed, and returned the same way. The New Architecture tears down the embassy walls and installs a direct intercom, JSI, letting JS hold a real C++ reference to a native object and call its methods synchronously, no paper, no courier, no queue. That shift, from serialized messages to direct object references, is the single most important thing to understand here; Fabric, TurboModules, and Codegen are what becomes possible once that intercom exists.

The legacy bridge's hard constraints (not bugs, fundamental consequences of the design): no synchronous calls (a value like a view's measured width had to be requested, yielded on, and picked up in a callback next turn, doing it synchronously would deadlock); no shared memory (every value had to survive as a JSON compatible primitive, no passing a pointer to a native object); one serialization bottleneck (a burst of touch events, scroll offsets, and layout changes all competed for the same queue, and under load, exactly when you needed it least, the bridge became the frame rate ceiling); startup cost (every native module registered itself eagerly at startup whether or not the app ever used it, so large apps paid initialization cost for dozens of unused modules before the first line of JS even ran).

JSI is a lightweight C++ abstraction over any JS engine (V8, Hermes, JSC) letting native code create JS visible objects with real methods, and letting native call into JS synchronously too. The critical property: JSI objects are not serialized, a JSI HostObject reference held in JS is a real C++ pointer the JS engine can inspect and call directly. This enables two previously impossible things: synchronous native calls returning a value in the same call frame (no callback or Promise required, though you still use Promises for genuinely async work), and shared ownership, native objects passed by reference across the boundary, which is how Fabric lets the JS reconciler directly manipulate C++ shadow nodes without a separate shadow thread sync cycle.

TurboModules are native modules built on JSI, differing from the old NativeModules pattern in three ways: lazy initialization (instantiated only on first JS request, an app with fifty native modules stops paying for all fifty at startup); a typed interface enforced by Codegen (you write a Flow/TypeScript spec file, Codegen generates the C++/ObjC/Java glue, catching JS/native mismatches at build time instead of blowing up at runtime on a specific code path); and direct JSI binding (the generated class implements, so JS holds a direct reference with no queuing).

Fabric is the new rendering system replacing the old UIManager based renderer: instead of batched JSON commands over the bridge, the React reconciler (now a C++ shadow tree computation) interacts with native view descriptors directly via JSI. Practical effects: synchronous layout measurement (measure can return immediately instead of via callback), concurrent rendering compatibility (React's useTransition and friends work because the renderer can pause/interrupt/resume without a serialization lock), and event dispatch from any thread without the old main thread bottleneck.

Codegen is the build time step making all of this safe: you write a typed spec, Codegen produces a C++ abstract base class, type checked native signatures, and any needed marshaling helpers. The spec file is the contract, a mismatched native implementation fails the build rather than crashing a user's device on a code path nobody tested.

Writing a TurboModule (workflow sketch): write a JS spec (, exported via, the enforcing variant throws a clear error at startup if no matching native module registers, rather than a silent null); register Codegen in package.json's codegenConfig; implement the iOS side in Objective C/Swift (a class conforming to the generated spec protocol, instantiating the generated C++ class); implement the Android side in Kotlin/Java (a class extending the generated spec, registered via a ReactPackage); then call it from JS, synchronously, no await, if it's a sync method. Where the underlying work is genuinely async, both the spec and native implementation return a Promise instead.

Reasoning about the boundary as feature vs liability: JSI makes crossing cheap, not free, every cross boundary call still invokes a real C++ dispatch. Calling a native method 60 times per second inside an animation worklet (reasoning "it's synchronous now, so it's fast") is a common New Architecture era mistake; the fix is to fetch once, cache on the JS side, and only re fetch when something genuinely changes. The boundary helps when it offloads real work (heavy computation, platform SDK access) and hurts when it's crossed reflexively in a hot path.

Pitfalls worth internalizing now.

Mismatched module names across the JS spec string, the Android NAME constant, and the class iOS's RCT EXPORT MODULE resolves to, a single character mismatch silently fails to bind with a cryptic "module not found" error (define the name once, copy it exactly everywhere). Calling native APIs that require the main/UI thread from a background thread, JSI does not automatically marshal calls to the right thread; you still need on iOS or on Android. Forgetting to rebuild natively after a spec change, Codegen output is a build artifact, and a stale native build can compile fine against an outdated interface while your JS spec has already moved on. Using the old pattern in a New Architecture project, it still works via a bridge emulation compatibility layer, but you lose synchronous calling and the performance benefit you think you're getting. Over crossing the boundary in hot paths (render functions, list item renders, animation worklets) just because it's now synchronous, synchronous isn't free; profile before assuming. Ignoring backward compatibility if you're authoring a library for others who may not be on the New Architecture yet (the community pattern is a small adapter shim detecting which architecture is active). Assuming every third party native dependency already supports the New Architecture, audit before enabling it in an existing app; unsupported libraries need the bridge interop layer, which has limitations and may be deprecated later.

Prove it: Expose one piece of native functionality (a device sensor or a third party SDK) to JS through a TurboModule style interface, and explain in plain English what JSI changed versus the old asynchronous bridge.

Level 9, Debugging, Profiling, and Production Observability.

Capability: Use the modern JS debugger, profile the JS and UI threads separately and distinguish which is at fault, inspect native crashes, wire up source mapped production error reporting, and triage a regression from real users' devices you can't touch.

Cluster: Modern debugging tooling, profiling JS and UI threads, native crash inspection, source mapped crash/error reporting in production, performance monitoring, structured logging.

Teaching.

Picture a patient walking into a doctor's office and saying only "I feel awful", no symptoms, no vitals. A good doctor doesn't guess; they measure temperature, blood pressure, pulse, form a hypothesis, confirm it, then treat. "It's slow" and "it crashes sometimes" are symptoms a user hands you, not diagnoses, your job is converting them into a reading on an instrument, locating the actual cause in code, and fixing that rather than the problem you imagined. RN gives you three distinct instrument panels answering three different questions, and conflating them causes misdiagnosis: the debugger answers "what is the program doing right now?"; the profiler answers "where is the time actually going?"; production observability answers "what happened on a device I can't reproduce locally?"

The two thread model, reprised for debugging: JS thread jank means your JavaScript is doing too much between frames (heavy computation, unnecessary re renders, synchronous I/O) while the UI thread idles waiting for instructions. UI thread jank means the native rendering pipeline itself can't keep up (complex compositing, expensive shadow calculations, off screen rendering) even though JS finished its work. These require different tools, a JS profiler tells you nothing about UI thread stalls, and tracing the native pipeline won't reveal a runaway useEffect. Check the Perf Monitor's JS FPS / UI FPS split first, before opening any profiler, to know which instrument to reach for.

Source maps and symbolication: in dev, Metro serves an unminified bundle with source maps mapping bundle lines back to your real TypeScript/JSX. In production, the bundle is minified and its source maps are kept separately, uploaded to your crash reporting service rather than shipped in the app. This is the whole mechanism of production observability: the app sends a minified stack trace, the reporting service re symbolizes it against the uploaded map for that exact release, and you see real file/line info instead of.

Two fundamentally different failure classes: JS exceptions, unhandled Promise rejections, errors past a React error boundary, calling a method on undefined, happen in JS land, catchable with Sentry/Bugsnag/Datadog, symbolicated via bundle source maps. Native crashes, segfaults, ObjC/Kotlin exceptions including third party native module bugs, terminate the process immediately; iOS collects crash logs, Android collects vitals crash logs, and crash SDKs install signal handlers before the crash to capture and upload on next launch. These are symbolicated differently, dSYM files on iOS, ProGuard/R8 mapping files on Android. The distinction matters because the fix path differs completely: a JS error is a TypeScript code change; a native crash usually means a bug in a native module or a misused native API needing a workaround or upgrade.

The modern debugger story: historically RN debugging ran through Chrome DevTools over a remote WebSocket, which switched the JS runtime to V8 during debugging, a mismatch from the production Hermes runtime that caused debug only visible or production only visible bugs. The modern approach connects the debugger directly to the actual Hermes engine running in the app, so you're debugging the real production runtime, not a surrogate. React DevTools connects separately to inspect the component tree, props, state, hooks, and can trigger re renders. Flipper adds an optional plugin architecture on top (network inspection, layout inspection, crash log viewing).

The end to end diagnostic procedure: reproduce the report in dev without profiling yet; classify (crash vs stutter/hang; if crash, JS red screen vs silent native termination), classification dictates the next tool; add temporary console.log/console.time/console.timeEnd logging (cheap, remove before shipping); open the dev menu and attach React DevTools and/or set a breakpoint (remove before committing); wrap major screen subtrees in an Error Boundary (getDerivedStateFromError + componentDidCatch) so one component's crash doesn't take the whole UI down and you get a recovery path plus a reporting hook; enable the Perf Monitor to see which thread (JS vs UI) is actually suffering; if JS, use the Hermes profiler (via dev menu "Start Profiling," loadable in Chrome DevTools or Flipper) to find functions with large self time (doing expensive work themselves) vs large total time small self time (calling expensive children) vs unexpectedly repeated calls (over rendering); if UI, switch to Xcode Instruments (Time Profiler, Core Animation) or Android Studio Profiler, these show native stack traces and rendering timelines, revealing things like excessive layers or expensive iOS shadow properties.

Wiring production observability: install a crash SDK (Sentry is the ecosystem default, with first class Expo support and CLI managed source map upload); initialize it before any other app code runs so its crash handlers install first; make source map upload part of the automated build pipeline, not a manual step, tagged to a unique release identifier (version + build number) per build so a crash from build 47 fetches build 47's map; add user context, tags, and breadcrumbs (structured trail entries for user actions/screen transitions/API responses) so a crash report reads as "TypeError in checkout, 847 users on iOS 17.4, after tapping Place Order with an empty cart" instead of a bare stack trace; build a structured logger that mirrors console.log/warn/error in dev but forwards breadcrumbs/exceptions to the crash service always; and verify the entire pipeline end to end by triggering a deliberate test exception and confirming it arrives symbolicated in your dashboard, before, not after, your first real production crash.

Pitfalls worth internalizing now.

Profiling in development mode, dev bundles include prop types validation, strict mode double invocation, and unminified code, all measurably slower than production; "it's fast in the simulator" is meaningless since simulators use your Mac's CPU with no thermal throttling. Always profile a release build on a physical device. Forgetting source map uploads (a build ships, a crash occurs, the dashboard shows minified garbage, and you cannot retroactively symbolicate a build whose maps you never kept, make upload part of the automated pipeline, treat an un uploaded build as a broken build). Catching errors silently in a bare with an empty or comment only catch block (an observability black hole, always log even swallowed errors through your structured logger). Over sampling in production ( on a high traffic app burns your event quota with noise, not signal, start at 0.1, 0.2 for traces, keep error capture at 1.0). Confusing JS thread stalls with UI thread stalls (if JS FPS is healthy and UI FPS is low, more memoization does literally nothing, always check the Perf Monitor split first). Missing error context (a bare stack trace tells you what broke, not what the user was doing or what state the app held, use breadcrumbs systematically). Shipping statements (dead weight at best, unexpected pauses if tooling happens to be attached, lint it as an error via ESLint's rule).

Prove it: Diagnose a real performance or crash issue end to end, reproduce it, profile to find the cause, fix it, then wire up source mapped crash reporting so the same class of bug surfaces with a readable stack trace from real users' devices.

Level 10, Build, Release Pipeline, and App Architecture Ownership.

Capability: Own signing and credentials for both stores, author CI/CD build profiles that produce signed binaries reproducibly, understand store submission and review realities, manage staged rollouts and versioning, and know the boundary between what OTA JS updates can and cannot fix.

Cluster: Signing and credentials for both stores, build profiles and CI/CD, store submission and review realities, staged rollouts and versioning, OTA JS updates and their boundaries, owning end to end architecture and release cadence.

Teaching.

Picture a commercial flight: passengers only see the cabin (the app users download), but behind it is maintenance crews certifying the aircraft (signing), a tower coordinating takeoff slots (the stores), a dispatcher routing fuel and crew (CI/CD), and a procedure for returning to the gate with minimal disruption when something's wrong (OTA updates and staged rollouts). A solo dev "just shipping from their laptop" is the pilot who also fuels the jet and files the flight plan by hand, that works exactly once. As a team and platform count grows, the informal process breaks in embarrassing, expensive ways. This level builds the ground operation: a written, executable runbook any engineer can follow to produce a signed binary, submit to both stores, roll it out incrementally, and hot fix a JS bug without waiting for the next store review.

The two track release model, and confusing them is the single most common architectural mistake at this level: the native binary track, compiled / files, signed with platform credentials, submitted through App Store Connect/Google Play Console, reviewed by store teams, distributed over hours to days; you cannot change native code, build time assets, or permissions outside this track. The JavaScript bundle track (OTA), because the native shell is already installed, you push a new JS bundle directly and the app loads it on next launch, no store review, minutes not days. The boundary (verify against current store policy) is roughly: JS only logic, UI changes, and non native module fixes are fair game via OTA; new native permissions or native code require a binary release.

Signing is non negotiable cryptographic proof of authorship. iOS needs: an Apple Developer Program membership; a distribution certificate (, private key + cert pair); a provisioning profile (binds the certificate to a bundle ID, broader for distribution than development); and an App Store Connect API key (, lets automation authenticate without a human login, downloadable only once, so store it immediately). Android needs: a keystore file (/) generated once and kept forever, losing it means you cannot update your existing app on Google Play at all; you'd have to ship a new app under a new package name and lose every existing user, which is why it gets backed up to at least two secure offline locations before the first production upload; plus the key alias, store password, and key password; plus a Google Play service account JSON for API driven uploads. All of this belongs in a real secrets manager, never in source control.

Build profiles and environments: most apps need at least development/staging/production, each with its own API base URL, feature flags, and analytics/crash reporting keys (so test data doesn't pollute production dashboards), sometimes even a separate bundle ID so staging and production coexist on one device. Native layer values (bundle ID, deep link scheme, native SDK keys) must be baked in at build time; JS layer values can still be swapped via OTA later.

CI as the single source of truth for release builds: past one developer, local machine builds become a liability, "works on my machine" signing failures, inconsistent toolchain versions producing subtly different binaries, secrets scattered across laptops instead of a controlled vault. The fix: CI, on a clean environment, from a tagged commit, pulling credentials from a secrets manager at build time, is the only place that produces release artifacts. EAS Build (Expo's hosted infra, works with both managed and bare) is one path; GitHub Actions + Fastlane (self orchestrated, match for iOS cert management) is another; Bitrise/CircleCI/Codemagic are hosted alternatives. This is the same managed vs self hosted tradeoff from L6, now applied to the build layer.

Two version numbers, different audiences: the user visible version (semantic, shown in stores and Settings) versus the invisible build number (a monotonically increasing integer the stores use to distinguish uploads, never reused, never decreased, and colliding across two developers building locally causes a rejected upload). Automate this, in eas.json or a CI run counter, never manage it by hand across a team.

Store submission mechanics, briefly: iOS, archive/export a signed, upload to App Store Connect (Transporter or the App Store Connect API for automation), it processes then goes to review (timelines vary, check current typical times), then either manual or phased release (rolls out to a growing percentage over roughly a week, pausable). Android, build a signed (Google's preferred format, enabling per device optimization over ), upload via Play Console or the Play Developer API, assign to a track (internal/closed/open/production), and for production use a staged rollout monitored via Android Vitals (crash rate, ANR rate) before increasing percentage.

OTA updates, the fast lane: Expo Updates (pointing at EAS Update or a self hosted server) is the dominant solution; CodePush is the non Expo alternative (verify its current support status, Microsoft's roadmap has shifted). Mechanically: you push a bundle, it's signed and stored on a CDN, the installed app's update module checks on next launch, downloads if a compatible update exists, applies it the launch after that, and auto rolls back if the new bundle crashes on launch. The linchpin is runtime version, a field tying a JS bundle to the specific native binary it was built against; you must increment it whenever you ship a native change, and mismatching (sending a bundle expecting a native module that isn't present) causes crashes. OTA can fix JS logic bugs, layout problems, copy, feature flags, non native module library bumps; it cannot (per current store policy, verify) add native permissions, new native modules, or change binary baked assets like the icon or splash screen.

The release runbook you're building toward as this level's artifact should capture, per app: the stack and environments table; where every credential physically lives; a native binary release checklist (merge becomes bump version becomes changelog becomes QA on staging becomes tag becomes CI triggers becomes EAS build completes becomes EAS submit uploads becomes phased/staged rollout becomes monitor crash free rate for 48h before 100%); a parallel OTA hot fix checklist (confirm JS only becomes fix on a hotfix branch becomes becomes confirm in becomes monitor error tracking for 30 minutes); and rollback procedures for both tracks.

Pitfalls worth internalizing now.

Losing the Android keystore (unrecoverable, Google Play will not accept a re signed APK for an existing package; you'd have to ship a brand new app and lose every existing user, the only defense is backing it up before the first production upload, treating it like the master key to your company's data). Pushing an OTA update that depends on a native change to users who haven't yet received the corresponding binary update mid rollout (crash on launch for anyone still on the old native shell, always finish the binary rollout to 100% first, or let runtimeVersion act as the architectural guardrail that refuses incompatible bundles). Build number collisions from two developers building locally (never build release artifacts locally, CI only, with autoIncrement or a guaranteed unique CI counter). Secrets committed to source control (, keystore, service account JSON, gitignore them from day one, scan for high entropy strings in pre commit, rotate anything that ever touched a commit even briefly). Skipping staged rollout and shipping to 100% immediately (a race condition crash only reproducible under production load hits your entire user base at once instead of a small percentage, default to phased release for every non trivial change). No CHANGELOG (you can't bisect a regression against a release history you didn't record, and empty release notes attract reviewer scrutiny). Treating environment config as an afterthought a developer has to remember to set correctly (staging hitting the production API, or vice versa, bake env vars into build profiles, not human memory). Not dry running the full pipeline (expired provisioning profile, missing Play service account permission, wrong CI runner Java version) until launch day, do a dry run release to an internal testing track at least two weeks before your real launch.

Prove it: Produce a written, reproducible release runbook that takes a commit to both stores, environments/secrets, signing, automated build, submission, staged rollout, and an OTA update path for JS only fixes, and dry run it through at least one full build and submit cycle.

Glossary.

Accessibility (a11y), Making apps usable by people with disabilities via accessible, accessibilityLabel, accessibilityRole, mapping to native VoiceOver/TalkBack.

ActivityIndicator, Built in platform native loading spinner component.

Animated API, RN core's built in JS thread driven animation system; works for simple cases, superseded by Reanimated for jank free gesture linked motion.

AppRegistry, The entry point registering the root component with the native runtime (AppRegistry.registerComponent).

AppState, Reports whether the app is foreground/background/inactive.

AsyncStorage, Unencrypted async key value string persistence; not for sensitive data.

auto linking, Automatic native library linking on package install, eliminating manual link steps.

bare workflow, Expo config where you own / directly but can still use Expo libraries and EAS.

bridge (legacy), The original async, JSON serialized JS and native communication channel; replaced by JSI in the New Architecture.

build profile, A named EAS/CI configuration (dev/preview/production) specifying env vars, credentials, distribution type.

bundle identifier, The reverse DNS iOS app ID; Android's equivalent is the application ID.

codegen, Build time step generating typed native glue code from TypeScript/Flow specs for TurboModules/Fabric.

code signing, Cryptographically signing a binary so OS/stores can verify origin and integrity.

config plugin, A JS function that modifies native project files during.

crash reporting, A service (Sentry, Crashlytics) capturing and symbolicating unhandled exceptions/native crashes.

deep linking, Opening a specific screen via a custom scheme or Universal/App Link URL.

density independent pixel (dp/point), A unit scaling with screen density so UI appears the same physical size across devices.

dSYM, iOS debug symbol file mapping compiled binary addresses back to source; required for crash symbolication.

EAS (Expo Application Services), Expo's cloud platform for building, submitting, and OTA updating.

Expo Go, A companion app running managed workflow projects via QR code without a full native build.

Expo Router, File system based routing for Expo apps, built on React Navigation internally.

Fabric, The new rendering system using JSI to manage layout/mounting synchronously, replacing UIManager.

FlatList, RN's virtualized list component; renders only near viewport items.

FlashList, Shopify's more aggressive drop in FlatList replacement that reuses component instances on recycle.

Flexbox, RN's layout system, a Flexbox subset with column as the default main axis.

functional component, A plain function React component; the only kind that can use hooks.

Gesture Handler, Native UI thread gesture recognition library, pairs with Reanimated.

getItemLayout, A FlatList prop pre computing item height/offset for fixed height lists, without measuring.

Hermes, Meta's RN optimized JS engine; pre compiles to bytecode for fast startup.

hook, A use prefixed function giving function components access to state/effects/context/refs.

JSI (JavaScript Interface), The C++ layer letting JS hold direct native object references and call methods synchronously; foundation of the New Architecture.

JSX, Syntax extension compiling to React.createElement; in RN describes native widgets, not HTML.

keyExtractor, A FlatList/SectionList prop returning a unique stable key per item, for reconciliation.

managed workflow, The Expo mode where Expo owns the native directories entirely.

memoization, Caching computed results/component output to skip unnecessary work (React.memo, useMemo, useCallback).

Metro, RN's default bundler; resolves modules, transforms JSX/TS, generates source maps.

native module, Native code exposed to JS to reach platform APIs RN doesn't expose by default.

native stack navigator, A React Navigation stack backed by real native navigation primitives.

new architecture, The collective name for Fabric + TurboModules + JSI + codegen, replacing the async bridge.

optimistic update, Updating UI immediately as if a mutation succeeded, rolling back on server error.

over the air (OTA) update, Delivering a new JS bundle directly to installed apps, bypassing store review.

Platform.select, A dictionary style utility returning the current platform's value from a map.

prebuild; generates native / directories from Expo config.

Pressable, The modern flexible touchable component, superseding TouchableOpacity/Highlight/NativeFeedback.

provisioning profile, An Apple file binding a cert to an App ID and device set / distribution method.

query invalidation, Marking a cached query stale so it refetches on next use (TanStack Query).

React Navigation, The dominant third party navigation library, providing stack/tab/drawer navigators.

Reanimated, Runs animation logic on the UI thread via worklets, avoiding JS thread round trips.

renderer, The part of React translating the virtual tree into platform views (Fabric, for RN).

route params, Serializable data passed to a destination screen at navigation time.

SafeAreaView, Insets content to avoid notches, status bars, home indicators (best from ).

secure storage, Encrypted keychain/keystore backed key value storage for sensitive values.

server cache, The in memory store a data fetching library (TanStack Query, SWR) manages for fetched responses.

shadow node, Yoga's internal layout node representation, computed off the main thread.

shared value, A Reanimated value readable/writable synchronously from both JS and UI threads.

source map, Maps minified production code back to original source, for readable crash traces.

stack navigator, A push/pop screen history navigation pattern with native back gesture behavior.

staged rollout, Gradually delivering a new version to an increasing percentage of users.

StyleSheet, RN's style definition API (StyleSheet.create), validated at dev time.

tab navigator, A persistent tab bar navigation pattern with independent per tab state.

Text, The only RN component that can render string content.

TurboModule, A JSI backed native module: lazy, typed via codegen, capable of synchronous calls.

UI thread, The native main thread responsible for drawing frames and handling touch.

Universal Link / App Link, HTTPS based deep linking, more reliable than a custom URI scheme.

useWindowDimensions, A reactive hook for current window size, re rendering on rotation.

View, The universal RN layout container, the substitute for.

VirtualizedList, The low level list component underlying FlatList/SectionList.

virtualization, Rendering only currently visible list items, recycling as the user scrolls.

worklet, A JS function compiled to run directly on the UI thread via Reanimated's Babel plugin.

Yoga, The C++ Flexbox layout engine RN uses internally.

This lesson consolidates the React Native, Cross Platform Mobile 10 level ladder (concepts.md, rubric.md, dictionary.md, and all ten lesson files) into one standalone teaching document. As with all fast moving frameworks: verify exact current syntax, defaults, and library names against official docs (reactnative.dev, docs.expo.dev, reactnavigation.org) before shipping real code from anything above.


Part 5. Core Components And The Render Model.

Core Components and the Render Model.
The fundamental shift: JSX in React Native doesn't describe a web page, it describes a tree of real native widgets, and understanding that gap is the entire job of this lesson.

Tier: Beginner Lesson handle: Build a single static profile screen from scratch using only core components, avatar Image, name Text, a scrollable bio in a ScrollView, and explain out loud why, and don't exist and what each component renders to on iOS and Android.

Intuition.

Imagine you are an architect. When you design a building, you draw blueprints: rectangles labeled "bedroom", "kitchen", "bathroom". The blueprint is not the building, it is a precise description of what to build. A contractor reads those blueprints and constructs the real rooms using real materials: lumber, drywall, tile.

React Native works the same way. Your JSX is the blueprint. The "contractor" is the React Native runtime. The real rooms it constructs are native UI widgets: UILabel and UIImageView on iOS, TextView and ImageView on Android. You never touch those widgets directly. You write blueprints, and the framework builds the house.

This is why doesn't exist in React Native. A is an HTML element, it lives in a browser's Document Object Model (DOM), which is a tree of web content rendered by a browser engine. React Native has no browser, no DOM, no HTML parser, and no CSS engine. It has a JavaScript runtime, a native rendering layer, and a thin bridge between them. When you write, you are not writing a with different spelling, you are describing a native container widget that will be instantiated as a UIView on iOS and a ViewGroup on Android.

Once you internalize this, everything else follows logically. The primitive catalog is small because native platforms only have so many widget types. The styling system is its own thing because CSS was designed for documents, not native UI. The layout engine (Flexbox) is built in because native layouts have always needed one. None of this is arbitrary, it is what a thin layer over real native views looks like.

What's Actually Happening.

The component tree becomes a native view tree.

When your React Native app renders, a few things happen in sequence:
Your JavaScript executes. Your function components run, JSX is evaluated, and React builds a virtual representation of your UI, a tree of component descriptions in memory.
React diffing happens. React compares the new tree to the previous one and computes what changed. This is the same reconciliation algorithm React uses on the web.
The bridge (or JSI) carries instructions to the native side. The list of changes, "create a view here, set this text there, update this image", is serialized and sent from the JavaScript thread to the native thread.
The native side builds real widgets. The native renderer reads the instructions and creates, updates, or destroys real native view objects. On iOS this means UIKit views. On Android this means Android View objects. These are exactly the same objects a Swift or Kotlin developer would create by hand.
The platform draws the screen. The OS composites those native views into pixels just as it would for any other app.

The result: a React Native app is, at the OS level, a real native app. Its scrolling is native scrolling. Its text rendering is native text rendering. Its images are decoded and displayed by the platform's own image pipeline. The user cannot tell the difference because there is no difference, they are looking at the same UIKit and Android widgets used in every other app on their device.

Only the diff crosses the bridge, the native side never re derives the whole tree from scratch.

The render loop.

A React Native component is a function that maps props and state to a description of UI. That is the entire contract:

Every time props change (parent re renders and passes new values) or state changes (you call setState or a useState setter), React re runs your function and produces a new description. React diffs the new description against the old one and sends only the changes to the native side.

This is called the render loop: describe becomes diff becomes patch becomes repeat. You never manually update a view. You update state, and the framework figures out what needs to change in the native view tree.

The loop has no exit, every state change re enters at "Describe."

Why every visible thing must live in the component tree.

On the web, you can theoretically manipulate the DOM directly with document.getElementById. In React Native, there is no equivalent escape hatch for most purposes, the native view tree is owned and managed by the framework. If a view isn't described by a component in your tree, it doesn't exist. If you stop describing it (by conditionally omitting it), it gets destroyed. The component tree is the single source of truth for everything the user can see.

There is no third state, a view is either described and present, or gone.

The core component catalog.

React Native ships a small, deliberate set of primitive components. These are the ones you will use constantly:

View, The universal container. Maps to UIView (iOS) and View (Android). It has no intrinsic visual appearance: no background, no border by default. It is a layout box. Use it for grouping, positioning, and applying styles. Everything you would reach for a for on the web, you use View for here.

Text, The only way to render text. Maps to UILabel (iOS) and TextView (Android). Text must always live inside a component. If you write a string outside of a tag (e.g., directly inside a ), you will get an error at runtime. There is no implicit text rendering the way browsers render plain text nodes.

Image, Renders a bitmap image from a local file, a bundled asset, or a remote URL. Maps to UIImageView (iOS) and ImageView (Android). Unlike in HTML, Image requires explicit dimensions, it will not infer its size from the source by default.

ScrollView, A container that can scroll its children. Maps to UIScrollView (iOS) and ScrollView (Android). Critically: ScrollView renders all of its children at once, even those off screen. It is appropriate for content of known, bounded length (a short bio, a settings panel). For long lists of dynamic data, you will use FlatList or SectionList instead, but that is Rung 5's domain.

TextInput, An editable text field. Maps to UITextField/UITextView (iOS) and EditText (Android).

Pressable (and the older TouchableOpacity), Makes any view respond to taps. Maps to native gesture recognizers.

SafeAreaView, A View that automatically insets its content to avoid the device's notch, status bar, and home indicator. Essential for screens that extend edge to edge.

StatusBar, Controls the appearance of the system status bar (light/dark content, background color on Android).

That is most of what you need to build real screens. The catalog is small by design: each primitive maps cleanly to a native counterpart. When you need a component that doesn't exist (a date picker, a map, a camera), you reach for a library that wraps native code, and that library's API still looks like a component in your tree.

Props vs state: the two inputs to a component.

A React Native component has two sources of data:

Props are inputs passed by the parent. They are read only inside the component. If a parent passes, the child renders that name and cannot change it. Props flow down the tree; events flow up through callback props.

State is data the component owns and manages itself. When state changes, the component re renders. State is created with the useState hook and updated with the setter it returns.

The mental model: props are like arguments to a function, the caller decides them. State is like a local variable the function manages between calls.

For a static profile screen (which is what you are building in this lesson), you will mostly use props to pass data into components and state only if you need a dynamic element like a toggle. A profile screen that just displays data is mostly stateless, it receives data as props and renders it.

The Workflow (Copy This).

Here is the exact sequence to follow when building a new screen from scratch in React Native.

1. Set up your environment.

If you have not already, initialize a project with Expo (the fastest path for beginners):

Scan the QR code with Expo Go on your phone, or press i for iOS simulator / a for Android emulator. You should see the default Expo screen.

2. Create the screen file.

Create a new file at (or if using TypeScript). Start with the minimal skeleton:

3. Import your screen in App.js and render it.

Save and confirm the simulator shows "Hello". You now have a working feedback loop.

4. Add the avatar image.

Replace the with an Image component. For this lesson, use a placeholder URL:

Note: Image with a remote URI always requires explicit width and height. Without them, nothing renders, the component exists in the tree but has zero size, so it is invisible. This trips up nearly everyone coming from HTML.

5. Add the name and tagline with Text components.

6. Add a scrollable bio with ScrollView.

Wrap the bio text in a ScrollView so it scrolls if the content overflows the screen:

7. Wrap the whole screen in SafeAreaView.

Import SafeAreaView and use it as the outermost container so content doesn't hide under the notch or status bar:

8. Verify on both platforms.

If you have access to both an iOS simulator and an Android emulator, check both. Confirm the avatar is round, the name is readable, the bio scrolls, and the content doesn't hide under the status bar.

Produce the Artifact.

Below is the complete, working ProfileScreen.js. Copy this, get it running, then modify it, swap in your own name, write your own bio, change the colors. The goal is to own the feedback loop: change something, see it update.

Walk through this component and narrate it to yourself, out loud or in writing:
"This SafeAreaView will become a UIView subclass on iOS that knows about safe area insets. On Android it maps to a container that respects the status bar."
"This Image with will call the platform's native image loading pipeline. On iOS that's SDWebImage under the hood in older Expo versions, or the platform's built in loader. On Android it goes through Fresco or Glide."
"This ScrollView is a UIScrollView on iOS with momentum scrolling, rubber banding at the edges, and all the platform behavior I expect, for free."

That narration is the mental model this lesson is building. You want to see native widgets, not browser elements, when you read your JSX.

Pitfalls.
Reaching for, or.

Mistake: Typing web HTML tags out of muscle memory.

What happens: A runtime error. React Native does not know what means. There is no HTML parser.

Fix: becomes. and becomes. becomes. becomes wrapping a.

Keep this mapping on a sticky note until it is automatic.
Rendering text outside a component.

Mistake:

What happens: A runtime error: Unlike browsers, which will happily display orphaned text nodes, React Native enforces that all visible text lives in a.

Fix:
Forgetting dimensions on Image with a URI source.

Mistake:

What happens: The image exists in the component tree but renders as a zero size box. You see nothing.

Why: When you use a local bundled asset, React Native can read the image dimensions at build time and use them as defaults. For remote URIs, it has no way to know the dimensions until the image is downloaded, so it defaults to zero.

Fix: Always provide explicit width and height in the style for URI sources. If you want the image to be responsive, use a percentage or calculate from screen dimensions, but always provide something.
Using ScrollView for long lists of dynamic data.

Mistake: Wrapping fifty list items in a ScrollView because scrolling works.

What happens: ScrollView renders all children immediately, regardless of whether they are visible. With fifty items this is fine. With five hundred it is slow. With five thousand it will crash or make the app feel broken.

Why it matters now: The habit forms early. Even if your first screen has only a short bio, recognize that ScrollView is appropriate for short, bounded content. When you have data that comes from an API and might be long, you want FlatList, but that is Rung 5.

Fix for now: ScrollView is correct here for a bio section. Just know its limitation and remember "short bounded content = ScrollView, long dynamic lists = FlatList."
Forgetting SafeAreaView and wondering why content hides under the notch.

Mistake: Using View as the root element and noticing that on newer iPhones the status bar overlaps your content.

Why: Modern iPhones (and some Android devices) have notches, dynamic islands, or curved corners. The OS will draw your views behind these elements unless you tell it not to. SafeAreaView handles this automatically.

Fix: Use SafeAreaView as the root of every screen. If you need more control, the useSafeAreaInsets hook from the library gives you exact inset values you can apply manually.
Mutating state directly instead of using the setter.

Mistake:

What happens: The variable updates but React doesn't know it changed, so the component doesn't re render. The screen stays stale.

Fix: Always use the setter:

Or with a function updater for safety:

React schedules a re render when the setter is called, diffing the new output and patching the native view tree.
Treating StyleSheet.create as mandatory.

Mistake (misunderstanding): Assuming inline styles are always wrong, or that StyleSheet.create does meaningful optimization.

Reality: StyleSheet.create validates your style objects in development (catching typos like fontWieght) and can improve performance slightly by sending style IDs over the bridge rather than full objects. But inline styles work fine for learning and for one off styles. Don't let this be a source of confusion, start with StyleSheet.create as a habit because the validation is useful, but don't think inline styles are broken.

Terms Used.

Component, A function that takes props (and optionally manages state) and returns a description of UI. The fundamental unit of composition in React Native.

JSX, A syntax extension that lets you write what looks like HTML inside JavaScript. It compiles to calls. In React Native, JSX describes native widgets, not HTML elements.

Props, Read only inputs passed from a parent component to a child. They customize the child's appearance or behavior. Changing props in the parent causes the child to re render.

State, Data owned and managed by a component. Changing state via the setter triggers a re render. Created with the useState hook.

Re render, When React re runs your function component because props or state changed, producing a new UI description to diff against the previous one.

Reconciliation, React's diffing process: comparing the previous UI description tree to the new one and computing the minimal set of changes to apply to the native view tree.

Native view tree, The tree of actual native UI objects (UIKit views on iOS, Android Views on Android) that the OS renders to the screen. React Native manages this tree on your behalf.

Bridge / JSI, The communication layer between the JavaScript thread and the native thread. The bridge serializes messages; JSI (JavaScript Interface) is the newer, lower latency mechanism that lets JS hold direct references to native objects. You don't need to interact with either directly at this level, but knowing it exists explains why cross thread communication has a cost.

View, The core container component. Maps to UIView (iOS) and ViewGroup (Android). The substitute for.

Text, The only way to render text content. Maps to UILabel/UITextView (iOS) and TextView (Android).

Image, Renders a bitmap from a local asset or remote URI. Maps to UIImageView (iOS) and ImageView (Android).

ScrollView, A scrollable container that renders all its children at once. Appropriate for short, bounded content.

SafeAreaView, A container that automatically insets its content to avoid device notches, status bars, and home indicators.

StyleSheet.create, A helper that validates style objects in development and returns an optimized reference. Not strictly required, but a useful convention., A Flexbox shorthand meaning "take all available space in the main axis." On a root container, it means "fill the screen."

Fiber, React's internal reconciliation engine (used under the hood). You will not use this term directly, but it explains why React can schedule and interrupt renders efficiently.

Going Deeper.

You have built a static screen and internalized why JSX in React Native describes native widgets, not HTML. Every visible thing is a component in the tree; there is no DOM escape hatch. The render loop, describe, diff, patch, repeat, is the only mechanism React uses to communicate with the native side.

What to study next:
StyleSheet properties in full: React Native's style system covers a subset of CSS (no cascade, no inheritance except inside Text, no pseudo selectors). The Flexbox defaults differ from the web: the default flexDirection is, not. This trips up every web developer. Consult the official React Native docs on Layout with Flexbox before proceeding to Rung 2.
The useState and useEffect hooks: This lesson kept state minimal. You will need useEffect the moment your screen fetches data, Rungs 3 and 4 depend on it.
Platform specific files: React Native lets you create MyComponent.ios.js and MyComponent.android.js, the bundler picks the right one at build time. You don't need this yet, but knowing it exists explains how libraries handle platform differences cleanly.

Bridge to Rung 2: The profile screen you just built has no layout beyond stacking elements vertically. Real screens have cards, rows, grids, and elements that need to align and space correctly across screen sizes. Rung 2, Flexbox Layout and Styling, takes the same mental model (no CSS cascade, everything is a box, you describe layout with style props) and gives you the full toolkit for arranging those boxes. The key surprise: RN's Flexbox defaults differ from the web, and mastering those defaults is the difference between a screen that works on one phone and a screen that works on all of them.


Part 6. Flexbox Layout And Styling.

Flexbox Layout and Styling.
Layout is the first wall: RN's Flexbox defaults differ from the web, there is no CSS cascade, and real devices have notches, master these three things and your screens survive every size.

Tier: Novice Lesson handle: Reproduce a given app screen (header, scrolling content, pinned bottom bar) pixel faithfully on both a small phone and a tablet using only Flexbox and SafeAreaView, no fixed heights for the flexible regions.

Intuition.

Imagine you are packing boxes inside a moving truck. The truck has a fixed height and width. You stack boxes from the top of the truck toward the back, that is the default in React Native. On the web you would line them up side by side from left to right first (row), but in RN the default main axis is column. That one difference is the source of most beginner layout confusion.

Now imagine the truck driver tells you: "I don't care how tall each individual box is, just make the refrigerator fill all the remaining space after the small boxes are loaded." That is, a box that says "give me whatever room is left."

Finally, imagine some trucks have awkward wheel wells at the bottom corners, and some have a raised roof beam at the top. Those are the notch, the home indicator, and the status bar on real devices. SafeAreaView is the piece of tape you put on the truck floor that says "don't stack boxes past this line."

Three ideas, column first stacking, flex grow shorthand, safe insets, and you have 80% of RN layout.

What's Actually Happening.

The StyleSheet object.

React Native does not parse CSS strings at runtime. Every style is a plain JavaScript object. is not strictly required, but it provides two concrete benefits:
Validation at dev time. Unknown keys are flagged immediately instead of silently doing nothing.
ID based referencing. Internally, StyleSheet.create can register styles by integer ID and send those IDs to the native layer rather than copying the full object on every render. This is an implementation detail that may vary by RN version, but the validation benefit is always real.

Styles are applied via the style prop, a single object, an array of objects (last one wins on conflict), or a conditional inline object. There is no class selector, no inheritance, and no cascade. Each component is styled in isolation.

Density independent units.

RN's layout numbers are logical pixels (also called density independent pixels, or "points" on iOS). The runtime converts them to real screen pixels using the device's pixel ratio. A on a 2 no screen becomes 200 physical pixels; on a 3 no screen it becomes 300. You never write px, the number alone is the logical unit.

Querying the screen dimensions:

is the visible area; includes system chrome. For safe area aware layouts, prefer the hooks from over raw Dimensions, because raw dimensions do not account for notches or the bottom home indicator.

returns the device multiplier (2, 3, etc.) if you ever need to specify something in exact physical pixels, for example, a 1 physical pixel border:

Flexbox in React Native vs. the web.

RN implements a subset of Flexbox (via the Yoga layout engine). The key differences from CSS:

The most important: flexDirection defaults to column. Children stack vertically unless you say otherwise.

flex shorthand. In CSS, flex is a three value shorthand. In RN, flex is a single number: a positive integer means "take this share of remaining space," means "take only as much as your content needs," and means "shrink below your declared size if needed." You almost always write to mean "fill all available space."

The fixed header and footer claim their own space; the scrollable middle gets whatever is left over.

justifyContent controls distribution along the main axis (vertical by default).
alignItems controls alignment along the cross axis (horizontal by default).

Absolute positioning.

Setting removes a view from the flex flow. It is then positioned relative to its nearest ancestor that has (which is the default, so typically the direct parent). Use top, bottom, left, right to place it.

An absolutely positioned sibling does not push other siblings around, it overlays them. This is the correct pattern for overlays, badges, floating buttons, and tooltips.

SafeAreaView and safe area insets.

Modern phones have hardware that intrudes into the display rectangle: status bars, notches (Dynamic Island on newer iPhones), rounded corners, and home indicators. If you paint a background edge to edge and place a button at the bottom of the screen, on some devices it will hide under the home indicator bar.

SafeAreaView from React Native core adds padding equal to the system insets on all four sides. However, the community package is now the standard:
It provides useSafeAreaInsets, a hook that gives you the exact pixel values per edge.
It provides SafeAreaView and SafeAreaProvider.
It works correctly when you need to apply insets selectively (e.g., only the bottom, not the top, because the top is already handled by a navigation header).

Wrap your entire app in once, at the root, and then consume useSafeAreaInsets anywhere in the tree.

Adapting to screen size.

Because there are no CSS media queries in RN, size adaptation is done programmatically:

For more robust adaptation, the community uses (provides isTablet) or builds breakpoints from Dimensions. For layouts that need to reflow when the window size changes (foldables, iPad split screen), listen to Dimensions change events or use the useWindowDimensions hook:

useWindowDimensions is reactive, the component re renders when the window size changes. is a one time snapshot.

The Workflow (copy this).

When you receive a design and need to build a layout:
Identify the structural regions. Every screen can be decomposed into: a fixed header, a scrollable middle, and a fixed footer. Some screens omit one or two of these; most real apps have all three.
Draw the box tree on paper. Before writing code, sketch which Views will exist and label each one: "this is fixed 56pt," "this flex: 1 fills the rest," "this is absolute at bottom right."
Start from the outermost container. Give the root View. This makes it fill the SafeAreaProvider managed space. Without on the root, children won't have space to grow into.
Use on the scrollable region, not a fixed height. The scrollable middle region should use so it occupies whatever space the header and footer don't claim. Never hardcode the height of a region that should adapt.
Add SafeAreaView (or insets) at the boundaries that touch the screen edges. If the header is flush with the top, it needs top inset padding. If the footer is flush with the bottom, it needs bottom inset padding.
Test on two simulators at once. Run the small phone (e.g., iPhone SE, a 4.7" form factor) and a tablet (e.g., iPad Pro) side by side. Any hardcoded pixel value that looks fine on one will usually break on the other.
Extract styles into StyleSheet.create. Inline styles are fine for prototyping. Before committing, move them into a StyleSheet at the bottom of the file for validation and readability.

Each step assumes the ones before it are already in place, skip the root's and everything downstream breaks.

Produce the Artifact.

Build the following screen: a fixed header with a title, a scrollable content area in the middle, and a pinned bottom action bar with a single button. The layout must work on both a small phone and a tablet, no hardcoded heights except for the header and button bar, which have intentional fixed heights.

What to verify after building:
On a small phone, the scroll area fills exactly the space between the blue header and the white bottom bar.
On a tablet, the same layout stretches proportionally; no element is cut off or overflows.
On an iPhone with a notch/Dynamic Island, the header title is not obscured by the status bar.
On an iPhone with a home indicator, the "Continue" button sits above the indicator, not behind it.
Rotate to landscape on the phone: the bottom bar adjusts because insets.bottom is reported correctly in landscape.

Tablet adaptation (optional extension): Center the content column on wide screens:

Pitfalls.
Forgetting on the root View.

Symptom: The screen appears blank or only the first child renders in a tiny sliver at the top.

Why it happens: Without, a View shrinks to wrap its content. If the content hasn't rendered yet (or is a ScrollView), the container collapses to zero height.

Fix: Every container that should fill available space needs. Start at the root and work inward.
Hardcoding heights for adaptive regions.

Symptom: The layout looks correct on the device you developed on but breaks on every other screen size.

Why it happens: You set for the content area based on what visually filled the screen on your simulator.

Fix: Never hardcode the height of a region that should adapt. Use instead. Only hardcode heights for intentionally fixed elements (headers, buttons) and document why.
Putting styles directly on ScrollView when you mean contentContainerStyle.

Symptom: Padding or background color set on ScrollView is not applied to the scrollable content; or the content background appears only in the visible viewport.

Why it happens: ScrollView has two style props: style (applied to the outer container) and contentContainerStyle (applied to the inner scrollable area).
Using SafeAreaView from the wrong package.

Symptom: Safe area insets are ignored or always return zero, especially on Android.

Why it happens: React Native's built in SafeAreaView has limited Android support and does not expose the inset values. The community standard is.

Fix: Always import from, and always wrap your app in.
Applying the bottom inset to both padding and height.

Symptom: The bottom bar is twice as tall as intended on phones with a home indicator.

Why it happens: The bar has a fixed height that already accounts for the indicator, and then is added on top.

Fix: Decide on one mechanism. The cleaner approach is: use a design height for the visible content (e.g., 48pt for the button), add to push the content up, and let the container's total height grow naturally.

Picking one mechanism, not both, for the inset is what keeps the bar's height correct.
Using without accounting for orientation changes.

Symptom: The layout is correct in portrait but snaps to wrong column counts in landscape because width was read at mount time.

Fix: Use useWindowDimensions (reactive) instead of (snapshot) whenever your layout should respond to rotation or window resizing.
Shadow styles that only appear on one platform.

Symptom: Card shadows appear on iOS but not Android, or vice versa.

Why it happens: iOS uses shadowColor, shadowOffset, shadowOpacity, and shadowRadius. Android uses elevation. You must set both to get shadows on both platforms.
gap availability.

Symptom: gap in StyleSheet throws a warning or has no effect.

Why it happens: gap support was added to Yoga (RN's layout engine) in a relatively recent version. Older RN versions do not support it.

Fix: Check the RN changelog for when gap was introduced. As a fallback, use marginBottom on each child item, it's more verbose but universally supported.

Terms Used.

StyleSheet.create
A React Native API that takes a plain object of named style rules and returns an optimized reference. Validates style keys in development.

Logical pixel (point)
The density independent unit RN uses for all layout numbers. The runtime multiplies by the device's pixel ratio to produce real screen pixels.

Pixel ratio
The number of physical pixels per logical pixel. Common values: 2 no (most iPhones and mid range Androids), 3 no (high end phones). Retrieve with.

Yoga
The open source C++ layout engine Facebook built and that React Native uses internally. It implements a subset of Flexbox.

Main axis
The axis along which flex children are stacked. In RN the default flexDirection is column, so the main axis runs top to bottom.

Cross axis
The axis perpendicular to the main axis. In column direction the cross axis runs left to right.

RN's shorthand meaning "this view should grow to fill all remaining space on the main axis, sharing proportionally with other flex siblings."

justifyContent
Controls distribution of children along the main axis (vertically in column mode).

alignItems
Controls alignment of children along the cross axis (horizontally in column mode).

Removes a view from the flex flow and positions it relative to its nearest ancestor (the default for all views).

Safe area insets
The per edge distances (top, bottom, left, right) by which device hardware (notch, home indicator, rounded corners) intrudes into the display rectangle.

SafeAreaView
A component (best sourced from ) that adds padding equal to the safe area insets on the edges you specify.

useSafeAreaInsets
A hook from that returns the four inset values. Use when you need to apply insets selectively or to non View elements.

SafeAreaProvider
A context provider from that measures the device's safe area and makes the values available to useSafeAreaInsets. Wrap the app root once.

contentContainerStyle
The style prop on ScrollView that applies to the scrollable content area, as opposed to style, which applies to the outer fixed container.

useWindowDimensions
A built in RN hook that returns the current width and height of the window and re renders when they change. Prefer over for reactive layouts.

elevation
The Android only shadow system. An integer value that maps to a material design shadow depth.

StyleSheet.hairlineWidth
A constant equal to the thinnest line the device can render (1 physical pixel). Useful for dividers and borders.

Going Deeper.

Percentage widths. works in RN and is calculated relative to the parent container's width, not the screen. Combine with Flexbox rather than replacing it.

flexWrap. By default, children that overflow the main axis are clipped. causes them to wrap to the next row/column, which is the starting point for grid like layouts without a FlatList.

alignSelf. Just like CSS, an individual child can override the parent's alignItems with its own alignSelf. Useful for one off alignment exceptions in an otherwise uniform row.

Platform specific shadows. iOS and Android shadow APIs are completely separate. Some teams abstract this into a utility style object that sets both; some use a library like for uniform cross platform shadows.

Reanimated layout animations. Once you need a layout to animate between sizes, a card that expands, a list that reorders, static Flexbox is no longer enough. That is the territory of Reanimated's layout animation API, covered in Lesson 7.

What comes next, Lesson 3 (Navigation and Multi Screen Architecture): A single screen with great layout is just a room. The next lesson connects rooms into a building: you will model navigation as a tree of navigators, pass typed params between screens, and handle the back button correctly on both platforms. The structural discipline you built in this lesson, knowing which container owns which space, transfers directly, because navigation headers and tab bars are just more fixed height layout regions that the navigator library manages for you.


Part 7. Navigation And Multi Screen Architecture.

Navigation and Multi Screen Architecture.
The navigation tree: Model your app as nested navigators, pass typed params through routes, and handle deep links from a cold start.

Tier: Novice Lesson handle: Wire a three tab app where one tab is a stack (list becomes detail becomes edit), pass an item id through route params, and make a deep link open the detail screen directly from a cold start.

Intuition.

Imagine a building with a lobby, three wings, and an elevator in one of those wings. The lobby holds the floor plan, it knows how to get you to any wing. Inside the elevator wing, the elevator maintains a stack: you go up to a higher floor, hit the back button, and you return to the floor below. The other two wings are flat, you can teleport in and out of them, but you can't drill deeper.

That building is your React Native app. The lobby is a tab navigator: always visible at the bottom of the screen, always showing which wing you're in. The elevator wing is a stack navigator: it holds a history of screens you've pushed, and the back arrow (or Android back gesture) pops the topmost one off the stack. The other two wings are simple standalone screens, they live inside the tab navigator but don't need their own sub navigators.

Deep linking is the fire escape map posted on the outside of the building. It says: "If you receive URL, go directly to Floor 2 (Detail) of Wing 1, with item 42 already loaded, even if the building is currently closed (cold start)."

The library that draws all of this is React Navigation. It is the community standard for navigation in React Native; it works in both Expo managed and bare workflows and has first class TypeScript support. Alternatives exist (react native navigation, expo router), but React Navigation is what you will encounter in most codebases and documentation. Verify its current version and API against the official docs at reactnavigation.org before building.

What's Actually Happening.

Navigation as a tree of navigators.

React Navigation models your app as a tree. Every navigator is a node in that tree. Navigators come in three main flavors:
Stack navigator, maintains an ordered array (the stack) of screens. Pushing a new screen adds it to the top. Going back pops it. On iOS, a push slides the new screen in from the right; the back arrow slides back left. Android mirrors this with its system back gesture.
Tab navigator, renders a persistent tab bar and shows one screen at a time. Switching tabs doesn't push onto a stack; it swaps which child is visible. Each tab retains its own state (and its own sub navigator) independently.
Drawer navigator, like tab navigation but the switcher lives behind a slide in panel, usually triggered by a hamburger icon. Common for dashboards with many sections.

You can nest these freely. A tab navigator can have a stack navigator as one of its tabs, and that stack navigator can contain a drawer navigator. The parent navigator owns the outer chrome (tab bar, drawer toggle); child navigators own their inner chrome (back button, stack header).

Each tab is a leaf until the Items tab, which nests its own stack of screens.

The NavigationContainer.

At the root of your app lives exactly one NavigationContainer. It:
Holds the navigation state, the full serializable snapshot of every navigator's current position. When you press the back button, the state is mutated and the tree re renders.
Provides the navigation context, the useNavigation hook and navigation prop trace back to this container to find the right navigator to dispatch actions to.
Is the integration point for deep links and state persistence, you pass a linking config and an optional initialState loader here.

Screen components and the navigation prop.

Every screen registered with a navigator receives two special props automatically: navigation and route.
navigation, an object with methods: navigate, push, goBack, setOptions, addListener, etc. Which methods are available depends on the parent navigator type (stack, tab, drawer).
route, an object containing name (the screen name string) and params (whatever you passed when navigating to this screen). The params are plain serializable values, strings, numbers, booleans, arrays, plain objects. Never pass functions or class instances as params; they won't survive serialization.

If a component is not a direct screen component, use the useNavigation and useRoute hooks to access these same objects from anywhere in the tree.

Route params and the params contract.

When you navigate to a screen and pass params:

The Detail screen receives. This is how screens communicate downward. If Detail needs to send data back to List, the idiomatic pattern is one of three approaches:
Shared state (Zustand, Context, React Query cache), the detail screen mutates the store, the list screen re renders from it.
navigation.navigate back with params, navigate back to the List route and pass updated params; List reads them from route.params.
A callback param, pass a function as a param. This works locally but breaks deep link serialization, so reserve it for modal flows you control.

For most real apps, shared server state (covered in L04) makes params as communication unnecessary beyond the initial id.

TypeScript and typed params.

React Navigation has a typed params system. You declare a param list type for each navigator:

You then pass these types to the navigator factory:

TypeScript will now tell you when you pass wrong params or forget required ones. This discipline pays dividends in large codebases where screens are navigated from many places.

JS driven vs. native screen primitives.

React Navigation's original stack  renders everything in JS, the header, the animation, the gesture handler are all JavaScript driven. This is flexible but costs a frame of overhead.

The native stack  uses the platform's own navigation primitives, UINavigationController on iOS, Fragment transactions on Android, delegated via a thin native module. Transitions are smoother (they happen on the UI thread), the header is a real native header, and the back gesture on iOS matches the system swipe to go back behavior exactly. For new apps, prefer native stack unless you need the customization flexibility of the JS driven one (custom header animations, fully custom tab bars with complex shared element transitions).

Deep linking.

Deep linking is the process of opening a specific screen from a URL, whether the app is already running or cold starting. On iOS this requires a URL scheme registered in Info.plist (and optionally Universal Links over HTTPS). On Android it requires an intent filter in AndroidManifest.xml. Expo managed workflow handles both with the package and the scheme field in app.json.

React Navigation's linking prop accepts a config object that maps URL paths to screen names:

When the URL arrives, React Navigation walks this config tree, extracts (always a string from the URL; coerce it to a number yourself), and navigates to the Detail screen inside the Items tab's stack, bypassing the List screen. This works identically on cold start and warm start.

List is still on the stack underneath Detail, so the back arrow works, but the user never sees List rendered.

The Workflow (copy this).

This procedure wires a three tab app. Tab 1 (Items) is a stack with three screens: List, Detail, Edit. Tabs 2 and 3 are single flat screens. A deep link opens Detail directly.

Prerequisites: A working Expo project (created in L01/L02), plus the React Navigation packages installed. Check reactnavigation.org for the current install command, it typically involves, and the peer dependencies and.

Step 1, Enable native screens

In your app entry point (typically App.tsx or index.ts), call enableScreens from before anything renders. This activates the native Screen and ScreenStack components that back the native stack navigator.

In Expo managed workflow, this may already be wired up. Verify against current Expo and React Navigation docs.

Step 2, Define your param list types

Create a file. Define every navigator's param list here. This is your single source of truth for what params each screen accepts.

Step 3, Build the Items stack navigator

Create. This component returns a fully configured stack navigator. The navigator renders the List screen by default (it's the first child).

removes the "Items" back label on iOS, which is almost always cleaner for apps. You can override this per screen with options on a specific Stack.Screen.

Step 4, Build the root tab navigator

Create. The Items tab hosts the entire ItemsStack component, a navigator inside a tab.

on the tab navigator prevents a double header: the stack navigator inside each tab renders its own header. Without this, you'd see a blank tab level header above the stack's header on the Items tab.

Step 5, Define the deep link config

Create. Map URL paths to screen names. Note the nested structure mirrors the nested navigator structure.

The segment is extracted and injected into route.params.itemId as a string. In your screen, coerce.

Step 6, Wire NavigationContainer in App.tsx

Step 7, Implement the screen trio

ListScreen, fetches a list and navigates to Detail on tap.

DetailScreen, reads params, shows item, offers Edit navigation.

EditScreen, reads params, shows a save button that goes back.

Step 8, Test the deep link

With the Expo Go app or a development build running, open a terminal and fire:

The app should open (or if already running, switch) directly to the Detail screen with itemId equal to. You do not pass through the List screen first, the navigator sets up the stack so the back button takes you to List, but you arrive at Detail directly.

Produce the Artifact.

By the end of this lesson you should have:

The artifact is a running app where:
The tab bar is always visible across all three tabs.
Tapping a list item pushes Detail onto the Items stack.
Tapping Edit in Detail pushes Edit onto the same stack.
The back arrow (or Android back gesture) pops correctly at each step.
A cold start URL lands on Detail with itemId 2.

Pitfalls.

1. Double header on the Items tab

Symptom: two header bars appear on the Items tab, one empty, one with the stack title.

Cause: The tab navigator's headerShown defaults to true and renders its own header in addition to the stack navigator's header.

Fix: Pass to the Tab.Navigator. Let the nested stack own its own headers.

2. Navigating to a nested screen from outside the nesting

Symptom: You try from ProfileScreen and it throws or does nothing.

Cause: Detail lives inside ItemsStack, which lives inside ItemsTab. From a sibling tab, the navigator doesn't know which stack the target belongs to without guidance.

Fix: Use the nested navigation syntax:

React Navigation resolves the path through the tree, switches to the Items tab, and pushes Detail onto its stack.

3. Route params are strings after a deep link

Symptom: itemId behaves as (a string) after arriving via deep link, but as (a number) when navigated programmatically. Comparisons like fail.

Cause: URL segments are always strings. React Navigation passes them into params without coercion.

Fix: Always coerce at the point of use. Better still, create a small helper.

4. Back button on Android pops out of the app instead of going back one screen

Symptom: From Detail, pressing the Android hardware back button exits the app instead of returning to List.

Cause: There is likely only one screen on the stack, the app navigated to Detail without List underneath it. This happens when a modal navigator is used improperly, or when the screen was opened via with a single route.

Fix: Make sure List is always the initial route. If you're deep linking into Detail, React Navigation's linking config automatically puts List underneath when it constructs the initial stack. Verify your linking.ts config nests Detail inside the correct navigator path.

5. useNavigation returns the wrong navigator type

Symptom: TypeScript complains that isn't on the type, or autocomplete doesn't show your routes.

Cause: useNavigation without a generic returns a generic navigation object that doesn't know about your specific param list.

Fix: Always provide the typed navigation prop. The second generic arg (the current screen name) is needed to narrow which navigate overload applies.

6. Stale params after navigating back then forward

Symptom: You edit an item, navigate back, then push to Detail again, but route.params in Detail shows the old item id.

Cause: React Navigation can cache the screen component and preserve its params. If you navigate with navigate to a screen already in the stack, it goes back to that screen instance rather than pushing a new one.

Fix: If you always want a fresh push, use instead of navigate. push always adds a new entry to the stack regardless of whether that screen is already present. navigate collapses to the existing instance.

navigate jumps back to the existing screen instance; push always stacks a fresh one.

7. Header options not applying

Symptom: You call inside a useEffect, but the header doesn't change.

Cause: Calling setOptions asynchronously after the screen has mounted is fine, but calling it during a stale closure (e.g., inside a then chain from a fetch without the right deps) may not trigger a re render.

Fix: For static options, pass them as the options prop to Stack.Screen. For dynamic options that depend on params or fetched data, use setOptions inside a useEffect with a proper dependency array. This is the idiomatic React Navigation pattern for data driven headers.

Terms Used.

NavigationContainer, The single root component that holds navigation state and provides navigation context to the entire tree. You render it once, at the app root.

Navigator, A component that manages a set of child screens and defines the transition model between them (stack, tabs, drawer, etc.).

Stack navigator, A navigator that maintains an ordered stack of screens. Navigating pushes; going back pops. The most recently pushed screen is on top and visible.

Tab navigator, A navigator that displays a persistent tab bar and renders one child screen (or sub navigator) at a time. Switching tabs does not push to a stack.

Drawer navigator, A navigator that hides a list of sections behind a slide in panel, typically accessed via a hamburger icon.

Screen, A component registered with a navigator via. It receives navigation and route props automatically.

navigation prop, The object injected into screen components (or obtained via useNavigation) that exposes methods like navigate, push, goBack, setOptions, and event listeners.

route prop, The object injected into screen components (or obtained via useRoute) that contains name and params for the current screen.

Params, Plain serializable values (strings, numbers, booleans, plain objects) passed from one screen to another at navigation time. Accessed via route.params.

Param list type, A TypeScript type that enumerates every screen in a navigator and the shape of its accepted params. Passed as a generic to the navigator factory for type safe navigation calls.

Deep link, A URL (using a custom scheme like or a universal HTTPS link) that instructs the app to open a specific screen, optionally with params, from either a cold start or while already running.

Linking config, The object passed to NavigationContainer's linking prop that maps URL patterns to screen names in the navigator tree.

Native stack, The variant that delegates animations and back gestures to the platform's native navigation primitives (UINavigationController on iOS, Fragment transactions on Android), resulting in smoother transitions.

JS driven stack, The variant where animations, headers, and gestures are implemented in JavaScript. More customizable, slightly more expensive.

navigate vs push, navigate goes to an existing screen instance if one is already in the stack; push always adds a new instance. Use push when each entry should be independent (e.g., drilling into nested categories).

goBack, Programmatically pops the top screen off the stack, equivalent to the user pressing the back arrow.

setOptions, Dynamically updates a screen's header options (title, right button, etc.) from within the screen's body, typically called from a useEffect.

enableScreens, A function from that activates native Screen components, reducing memory usage and enabling hardware accelerated transitions.

Going Deeper.

With navigation wired, the natural next question is: what happens inside those screens when the user is on a slow network, or when the app restarts and cached data is stale? The current screens use hardcoded data, L04 replaces that with real async data fetching, separating ephemeral UI state from cached server state, and handling the lifecycle of loading, error, and success correctly.

Before moving on, explore these areas:

Modal presentation, Screens can be presented modally (slide up from the bottom on iOS) by adding to screenOptions or individual options. Modals have their own close button instead of a back arrow. They're ideal for "create new item" or "confirmation" flows that don't belong in the main stack history.

Tab bar icons, Production apps always show icons in the tab bar. The tabBarIcon option in screenOptions accepts a function receiving, return an icon component. or supply the icon sets. Icon selection dramatically changes perceived quality of the app.

Linking with Universal Links / App Links, The scheme works but can be hijacked by other apps that register the same scheme. Apple's Universal Links (HTTPS with an file on your server) and Android's App Links (HTTPS with assetlinks.json) are the hardened alternative. They require server side setup but are the production standard for anything security sensitive.

Screen lifecycle events, Navigators fire events on screens: focus (screen became active) and blur (screen became inactive). These are accessible via or the useFocusEffect hook. Use focus to refresh data when returning to a list screen after an edit, a pattern you'll use constantly in L04.

Typed navigation utilities, As your navigator tree grows, threading the right param list type everywhere becomes tedious. React Navigation provides a CompositeNavigationProp utility for combining types across nested navigators. The community pattern of declaring a global RootStackParamList that all screens can reference is worth setting up early.

State persistence, NavigationContainer accepts an initialState prop and an onStateChange callback. Pairing these with AsyncStorage lets the app restore the exact screen the user was on when they last closed it, a small touch that meaningfully improves perceived quality.

The bridge to L04 is this: you now have a screen that opens with an itemId param. In L04, you'll use that id to fetch real data, handle the loading state, cache the result, and make the screen behave gracefully when the network is unavailable or slow.


Part 8. State Data Fetching And Async.

State, Data Fetching, and Async.
Two kinds of state, two different tools: Ephemeral UI state lives in useState; server derived state lives in a cache, confusing the two is the root of most async bugs in React Native.

Tier: Intermediate Lesson handle: Build a screen that fetches a remote list with proper loading/empty/error UI, persists the user's last filter across app restarts, and performs one mutation with an optimistic update that rolls back on failure.

Intuition.

Imagine you work at a library. Two very different things are happening in parallel:
You are deciding which shelf to walk to, whether to carry a basket, and how to sort the books you pick up. These decisions exist only in your head, the library doesn't care, and if you go home and come back tomorrow, you start fresh. That is ephemeral UI state.
The catalog, what books exist, which are checked out, what their ratings are, lives on the library's server. Your app didn't create that data, it just requested a copy. The copy might be stale; the source of truth is always the server. That is server state (also called remote state or cached server state).

Most beginners manage both with useState. That works fine until you open a second screen that needs the same list, or you background the app for ten minutes, or the network request fails halfway through an optimistic update. Then the cracks show up everywhere at once.

The mental shift: stop thinking about fetching as "get data and put it in state." Think about it as "subscribe to a slot in a shared cache that automatically knows when data is fresh, stale, or missing." The library catalog metaphor continues: you don't photocopy every page and manage your own filing system, you trust the card catalog and just ask for what you need.

What's actually happening.

The two buckets of state.

Ephemeral UI state is anything that only affects the current render and doesn't need to survive navigation or app restarts:
Which tab is active
Whether a modal is open
What the user has typed so far in a search field
Accordion open/closed

useState and useReducer are exactly right for these. They are fast, local, and zero overhead. Do not reach for a global state library for things in this bucket.

Server / cached state has a completely different lifecycle:
It was fetched asynchronously
It can go stale (the server has newer data)
It is often needed by multiple screens simultaneously
It should survive brief navigation events but eventually expire
Failed mutations need to be rolled back

React's built in hooks have no concept of staleness, background refetching, deduplication, or rollback. You end up implementing those yourself, badly, in useEffect. That is the well known "useEffect data fetching" trap.

What a server cache library actually does.

Libraries in this category (TanStack Query, formerly React Query, is the dominant choice; SWR is a lighter alternative) maintain an in memory key/value cache. Each key is usually a tuple that describes the data. When any component subscribes to a key, the library:
Checks the cache. If fresh data exists, returns it immediately, zero network round trip.
If data is absent or stale, fires a background fetch.
Re renders every subscriber when new data arrives.
Deduplicates, ten components subscribing to the same key trigger one request.
Automatically refetches on window focus and network reconnect (configurable).
Tracks isLoading, isFetching, isError, data, error, you get structured async state for free.

For mutations, the library gives you useMutation. This separates "I am sending a write to the server" from "I am reading cached data." The mutation hook handles optimistic updates with a standard pattern: snapshot the old cache, write the optimistic value immediately, fire the request, and on failure restore the snapshot.

A subscriber gets an instant answer from the cache, or a background fetch if the data is missing or stale.

Local persistence: AsyncStorage and SecureStore.

Cached server state lives in memory, it disappears when the app process is killed. For user preferences, filter selections, auth tokens, and onboarding flags, you need a persistent key/value store.

React Native ships without built in persistence (unlike the web's localStorage). Two options cover 95% of cases:
AsyncStorage (community package ): Simple string key becomes string value, async, not encrypted. Use for non sensitive preferences, filter selections, theme, onboarding flags. Verify the current community package name and installation steps in the official docs before installing.
Expo SecureStore (or the community equivalent for bare projects): Stores values in the device keychain/keystore, encrypted at rest. Use for auth tokens, refresh tokens, secrets. Values are per device and not backed up by default (configurable). Verify availability and API surface against current Expo docs.

Both APIs are promise based. Neither is fast enough to call synchronously on the critical render path, read from them once at startup, hydrate your state, then keep the in memory value as the source of truth, writing back to storage on change.

The JavaScript event loop and useEffect.

React Native's JS thread runs on a single threaded event loop (same model as the browser). Every await yields control back to the loop, so your fetch does not block the UI. What it does do is schedule a state update that will trigger a re render. That re render happens asynchronously, there is no guarantee about when, relative to user interaction.

useEffect runs after the component has painted. It is the right place to start a fetch only if you are not using a server cache library. If you are using TanStack Query, useEffect for data fetching disappears almost entirely, the query hook handles it. The only legitimate useEffect uses in a data fetching screen are: subscribing to a native event, starting a timer, or syncing something to storage.

The workflow (copy this).

Follow these steps to build the artifact described in this lesson.

1. Install dependencies

Always check the project's docs for the current installation command, Expo managed projects may need instead of so that compatible versions are selected.

2. Wrap the app in a QueryClient provider

In your root file (often App.tsx or the root layout in Expo Router):

staleTime is the most important tuning knob. Zero means "always refetch in the background on mount." Five minutes means "trust the cache for five minutes." Pick based on how frequently your data changes.

3. Build a query hook

Keep network logic out of components. One hook per resource:

Note how queryKey includes filter. Changing the filter automatically triggers a new fetch and caches results under a different key, so switching back to a previous filter is instant (cache hit).

4. Persist the filter with AsyncStorage

Rather than a raw useEffect scatter, encapsulate persistence in a hook:

The hydrated flag is essential. Without it, the component renders with defaultFilter first, starts a query, then immediately changes the filter to the stored value, causing a redundant fetch and a flash of wrong content.

5. Build a mutation hook

The three lifecycle callbacks, onMutate, onError, onSettled, are the full optimistic update pattern. Every optimistic mutation should have all three.

The UI updates before the server responds, then either keeps the optimistic value or rolls it back once the request settles.

6. Compose the screen

The screen renders exactly one of these branches at a time, in this order.

7. Test the async states deliberately

Do not just test the happy path. Exercise every branch before calling this done:
Kill the network in the iOS/Android simulator. Does the error state render? Does retry work?
Reduce network speed to "Slow 3G" (Xcode's Network Link Conditioner or Android Studio's emulator settings). Does the loading spinner appear long enough to be visible?
Tap "complete" on a task. Does it update instantly (optimistic)? Restore your mock API to return an error, does the task revert?
Close and reopen the app. Does the selected filter survive?
Change the filter before the previous fetch completes. Does the UI stay coherent (no stale data flashing)?

Produce the artifact.

Below is the complete file tree for this lesson's deliverable. The implementation above already covers the code; this section shows you what a clean module boundary looks like.

Acceptance criteria for your version:
Loading spinner appears while data is in flight
Error state shows message + retry button; retry triggers a refetch
Empty state shows when the filtered list is empty (not the error state)
Changing the filter while a fetch is in flight does not show stale results
Completing a task marks it done immediately (optimistic), before the server responds
Simulated server failure causes the task to revert to undone
After a mutation settles, the list re fetches silently in the background
Closing and reopening the app restores the last selected filter
No useEffect data fetching code exists outside of the persistence hook

Pitfalls.
Fetching in useEffect with useState.

Mistake:

This has at least four bugs: no cleanup (response can arrive after unmount), no deduplication, no error handling ( missing), and loading resets to false even if the component unmounted. You will rewrite this every time.

Fix: Use useQuery. The hook handles all of this. If you genuinely cannot use a library, at minimum return a cleanup flag from the effect and cancel the request with an AbortController.
Forgetting the hydrated guard on persisted state.

Mistake: Rendering the query, and especially starting the network request, before AsyncStorage has resolved means your component fires a fetch with (default), then immediately changes to (stored value). You get two requests, a flicker, and potentially wrong data displayed.

Fix: Return null (or a splash screen) until hydrated is true. The delay is a single async storage read, imperceptible to users, but it prevents the double fetch.
Mutable queryKey arrays.

Mistake:

Fix: TanStack Query serializes query keys deeply, so the above actually works, but avoid putting class instances, functions, or non serializable values in the key. Keep keys as arrays of primitives or plain objects.
Missing in onMutate.

Mistake: Starting the optimistic update without canceling in flight queries. A background refetch that was already in flight can arrive after you write the optimistic value and overwrite it with stale server data, making it look like the mutation never happened.

Fix: Always as the first line of onMutate. This is not optional.
Not invalidating after mutation settles.

Mistake: Relying entirely on the optimistic update and never re syncing with the server. The optimistic value might differ from what the server actually committed (e.g., server sets completedAt timestamp you didn't populate).

Fix: Always call queryClient.invalidateQueries in onSettled (not onSuccess, onSettled runs on both success and error, so you always get a clean sync).
Using SecureStore for large non sensitive data.

Mistake: Storing a large JSON blob (task list, user profile) in SecureStore because "it's safer."

Fix: SecureStore has strict size limits per value (check current docs, the limit has changed across Expo versions). It is also significantly slower than AsyncStorage because it calls into the native keychain. Use it only for secrets. Cache data belongs in TanStack Query's in memory cache plus, if offline support is needed, a dedicated SQLite or MMKV layer.
Treating isLoading and isFetching as the same thing.

isLoading is true only on the very first load when there is no cached data. isFetching is true any time a request is in flight, including background refetches where you already have data.

Showing a full screen spinner on isFetching causes the list to disappear and reappear every time TanStack Query does a background refresh. Show a full screen spinner only on isLoading; show a subtle inline indicator (a small spinner in the header, or a progress bar) on.
Forgetting error boundaries.

A thrown error in a render function crashes the entire screen to a white screen with no recovery path. TanStack Query catches fetch errors and surfaces them through isError, but if your component throws during render (bad data shape, undefined access), you need a React error boundary around the screen.

This is especially important in React Native because there is no browser dev tools equivalent telling a user what went wrong. A good error boundary shows a friendly message and a "Reload" button.

Terms used.

Ephemeral UI state, State that only matters for the current render session: modal visibility, input values, accordion positions. useState / useReducer are the right tools.

Server state (cached server state), Data that originated on a remote server, is asynchronously fetched, can go stale, and needs to be shared across multiple components. A server cache library like TanStack Query is the right tool.

QueryClient, The singleton object that owns the in memory cache. It is created once and provided to the component tree via QueryClientProvider.

queryKey, An array that uniquely identifies a cache slot. Changing any element of the key is equivalent to requesting different data.

staleTime, How long (in milliseconds) a cached value is considered fresh. During this window, no background refetch is triggered. After it expires, the next mount triggers a background refetch while still returning the stale value immediately.

useQuery, The TanStack Query hook for reading data. Returns.

useMutation, The TanStack Query hook for writing data. Returns and accepts onMutate, onError, onSuccess, onSettled callbacks.

Optimistic update, Writing the expected result to the cache immediately, before the server responds, so the UI feels instant. Rolled back if the server returns an error.

Rollback, Restoring the cache to its pre mutation snapshot when a mutation fails. Implemented in the onError callback by writing the snapshot back via queryClient.setQueryData.

invalidateQueries, Marks one or more cache keys as stale, triggering a background refetch the next time any subscriber is active.

AsyncStorage, Community key/value store for React Native. String keys, string values, async API, not encrypted. Suitable for non sensitive preferences.

SecureStore, Encrypted key/value storage backed by the device keychain (iOS) or keystore (Android). Suitable for secrets and tokens. Has per value size limits, verify in current docs.

hydrated, A boolean flag indicating that an async storage read has completed and in memory state reflects the persisted value. Render should be gated on this.

AbortController, Web API available in React Native's JS environment for canceling in flight fetch requests. Useful if you are doing manual fetching without a library.

isLoading vs isFetching, isLoading is true only on first load (no cached data). isFetching is true any time a request is in flight, including background refreshes.

Going deeper.

You now have a screen that is correct under the full range of real world conditions: slow networks, failures, app restarts, and concurrent mutations. The next pressure point is scale.

What to study next:
Infinite scroll and pagination, TanStack Query's useInfiniteQuery handles paginated APIs cleanly. This connects directly to the next lesson.
MMKV, A high performance key/value store (significantly faster than AsyncStorage) backed by C++ and available as a community package. Worth knowing for preference heavy apps or when AsyncStorage's async nature creates hydration jank.
Offline first with SQLite, For apps that must work fully offline and sync later, a SQLite layer (via or ) replaces the in memory cache as the persistence layer, with TanStack Query sitting in front of it.
Zustand or Jotai for shared ephemeral state, When ephemeral state genuinely needs to be shared across many screens (e.g., a multi step form, a global notification count that is not from the server), a lightweight atom based library adds less ceremony than Redux and less magic than Context.
React Query DevTools, Expo compatible flipper plugins and the package let you inspect the cache in real time. Learn this before you need to debug a subtle stale data bug in staging.

Bridge to the next rung: Now that your data layer is correct, the next performance trap is the list itself. A FlatList rendering hundreds of complex items chokes the JS thread, not because of the network, not because of state management, but because of how much work happens per frame during scroll. Lesson 5 teaches you to measure first, then fix, rather than reaching for memo and useCallback reflexively.


Part 9. Lists And Rendering Performance.

Lists and Rendering Performance.
Render economy: Long lists are the most common performance trap in mobile, fix them by measuring first, then applying virtualization and memoization rather than guessing.

Tier: Intermediate Lesson handle: Take a janky list of thousands of items with images and make it scroll smoothly, diagnose the wasted re renders, add memoization and stable keys, and demonstrate the before/after with a frame rate or render count measurement.

Intuition.

Imagine you are organizing a public library with ten thousand books. A naive librarian pulls every book off the shelf, reads the title, and lays them all out on the floor before a visitor can see anything. That takes forever and makes a mess. A smart librarian keeps almost all books shelved and only pulls the dozen that are near the patron's current location, then, as the patron walks forward, she returns the books just passed and fetches the ones just ahead.

That is exactly what React Native's FlatList does. The "shelf" is your full data array in memory. The "floor" is the rendered view hierarchy. The librarian is the virtualization engine. A well tuned list keeps only a window of rendered items alive at any moment, recycles them as the user scrolls, and never creates a view it does not immediately need.

The second half of the intuition is about re renders. Every time a parent component re renders, it re invokes every function it contains. If your renderItem is an inline arrow function, it is a brand new function object on every parent render. When React sees a new function reference, it considers the child "changed" and re renders it even if the actual item data is identical. Multiply that by hundreds of list items and you get dropped frames before the user has scrolled a single pixel.

Render economy means being miserly about two things: how many items exist in the view hierarchy at once, and how often each of those items updates when nothing about it actually changed.

What's actually happening.

The JavaScript thread and the UI thread.

React Native runs JavaScript on a dedicated JS thread. The UI is drawn on a separate native UI thread. Communication between them has historically gone through a serialized bridge (and increasingly through JSI/Fabric in the new architecture, covered in L08). The crucial implication: if you block the JS thread with heavy computation during a scroll gesture, the UI thread cannot receive new layout instructions in time, frames get dropped, and the scroll feels janky. Virtualization reduces JS thread work per scroll event by limiting how many items it needs to diff and commit.

A blocked JS thread starves the UI thread of layout updates, so frames drop mid scroll.

FlatList and its recycling window.

FlatList is a wrapper around VirtualizedList, which in turn wraps ScrollView with an internal windowing mechanism. It maintains:
render window: the items that currently exist as React elements and native views, typically the visible viewport plus a buffer above and below.
initial render count (initialNumToRender): how many items to render before the first paint.
window size (windowSize): expressed as a multiplier of the viewport height; the total render window is centered on the scroll position.
max render per batch (maxToRenderPerBatch): how many items are added to the render window per scroll batch update.

Items that scroll out of the render window are unmounted (their native views destroyed) and their slots become available for new items scrolling into view. This is the recycling, not view reuse in the Android RecyclerView sense (RN does not reuse native view instances), but React element creation is much cheaper than the initial native view creation, so it still wins.

The render window slides with scroll position, items exiting it are unmounted, items entering it are freshly mounted.

Keys and reconciliation.

React's reconciler uses key props to match elements between renders. When you scroll and new items come into the window, React must figure out which previously rendered elements correspond to which new data items. A stable, unique key (typically your item's database ID or a natural identifier) means React can reconcile with a simple map lookup. An unstable key (like array index when data can be reordered, or ) forces React to treat every new render as if all items are new, destroying and recreating views unnecessarily.

Memoization with React.memo and useCallback.

wraps a component so it only re renders when its props change by reference (shallow equality). Combined with stable prop references, this means a list item that received the same item object and the same onPress handler will skip its render pass entirely.

returns the same function reference across renders as long as deps have not changed. This is how you give renderItem a stable identity so memoized item components do not see a "new" handler on every parent render.

getItemLayout and layout measurement.

Normally, VirtualizedList must measure each item's height by rendering it off screen before it can accurately position the scroll indicator and scroll to index. If your items have a fixed (or predictable) height, you can provide getItemLayout, which tells the list the exact offset and height of any item given its index, without measuring. This unlocks accurate scroll indicators on long lists and makes scrollToIndex instant and reliable.

The inline function / inline object trap.

Every render pass creates new heap allocations for inline arrow functions and object literals. Consider:

The outer arrow function is new on every render. Inside it, the is also new on every item render. If ItemCard is wrapped in React.memo, it still re renders because onPress is a new reference every time.

A memoized component still re renders if a prop's reference changes, even when the underlying value didn't.

Every render creates a new object. Move styles to, that produces stable references (and also runs a validation pass once at startup, not every render).

The workflow (copy this).

Step 1, Measure before you touch anything.

Do not optimize blind. Start by counting re renders.

Add a render counter to your list item:

Scroll the list. If items at the top are re rendering while you scroll the middle, you have a prop stability problem, not a virtualization problem. Fix that first.

For frame rate, enable the Perf Monitor in the dev menu (shake device or in simulator). Watch the JS FPS and UI FPS. JS FPS dropping below 55 during scroll means your JS thread is overloaded. UI FPS dropping means you may have expensive native view operations or shadow tree work.

For more precise measurement, use the React DevTools Profiler (the Profiler tab in the standalone React DevTools). It shows exactly which components rendered, for how long, and why.

Step 2, Virtualize: switch to FlatList if you haven't already.

Never render a long list inside a plain ScrollView with. That creates all items upfront with no recycling. If you are doing this, that is your biggest win and the fix is straightforward:

Step 3, Stabilize keys.

Provide keyExtractor that returns a string unique to the item's identity, not its position:

Never use index as a key for data that can be reordered, filtered, or paginated. For static, immutable lists where order never changes, index keys are acceptable.

Step 4, Memoize the item component.

React.memo by default does a shallow equality check on all props. If item is the same object reference and onPress is the same function reference, the component skips rendering entirely.

Step 5, Stabilize renderItem and callbacks with useCallback.

In the parent screen:

Now renderItem is the same function reference across parent re renders (as long as handlePress is stable, which it is because navigation is stable from React Navigation).

Step 6, Eliminate inline styles.

StyleSheet.create IDs are registered once. The style object reference is stable across renders.

Step 7, Add getItemLayout for fixed height items.

If every item is the same height (e.g., 80dp), provide layout upfront:

This also makes scrollToIndex work instantly and accurately.

Step 8, Tune the windowing knobs if necessary.

Only do this if you have measured and identified specific bottlenecks:

removeClippedSubviews is an Android targeted optimization that detaches (but does not destroy) off screen views from the native view hierarchy, reducing GPU load. It can cause visual glitches on iOS in some cases, measure before enabling on both platforms.

windowSize defaults to around 21 (verify current default in docs). Lowering it reduces memory but increases blank frame flashes during fast scrolling. Raising it reduces blanks but increases memory. Most apps do not need to change this default.

Step 9, Handle images correctly.

Images are the second most common culprit after re renders. For a list of thousands of items with images:
Use FastImage (or in Expo) instead of the built in Image. These libraries implement proper disk caching and prevent re downloading images that have already been fetched.
Set explicit width and height on images. Without dimensions, RN must do an async size fetch before it can lay out the image, causing layout jank.
Avoid in tight list cells, it triggers more layout recalculation than cover or stretch with fixed dimensions.

Step 10, Re measure.

Return to the render counter and the Perf Monitor. Items at the top should no longer re render as you scroll. JS FPS should be stable near the device maximum. If it is not, profile with React DevTools Profiler to identify the remaining hot components.

Produce the artifact.

Here is a complete, production style list screen with all the optimizations applied. Read this as the target state, not a starting skeleton.

What to notice:
ProductCard is React.memo, it skips rendering if item and onPress are the same references.
handlePress and renderItem are both useCallback, their references are stable across parent re renders.
ITEM HEIGHT is a constant, getItemLayout uses it directly.
All styles are in StyleSheet.create.
The dev render badge lets you see memoization working in real time, as you scroll, only new items entering the window should show.

Pitfalls.

Pitfall 1, Using array index as key when data changes.

Symptom: After filtering or paginating, items appear in wrong positions or animate incorrectly.

Fix: Always use a stable, unique identifier from your data. If your data genuinely has no ID, derive one from the content that will not change (e.g., a slug or hash), or add IDs at the API layer. Index keys are only safe for truly static lists that are never reordered or filtered.

Pitfall 2, Wrapping FlatList in a ScrollView.

Symptom: Warning in the console: "VirtualizedLists should never be nested inside plain ScrollViews." List renders all items immediately. Scroll behavior is broken on Android.

Fix: Never put FlatList inside ScrollView. If you need a header above the list, use the ListHeaderComponent prop. If you need multiple sections, use SectionList. If you genuinely need nested scrolling, you need a library like or a custom approach with nestedScrollEnabled, but this is rare and warrants careful thought.

Pitfall 3, Expecting React.memo to help when item objects are recreated each render.

Symptom: Items still re render even though you added React.memo. The render counter keeps climbing.

Why: React.memo does shallow equality. If the parent creates a new object on every render (e.g., from an inline map), each item prop is a new reference even if the values are identical.

Fix: Ensure your data array and its items are stable references. Use libraries like TanStack Query (covered in L04), Redux Toolkit with normalized state, or useMemo to memoize the data array when it is derived. If you must transform data, do it outside the render function or inside useMemo with correct deps.

Pitfall 4, getItemLayout that is wrong or incomplete.

Symptom: After adding getItemLayout, scroll indicators jump, scrollToIndex lands in the wrong place, or items overlap.

Why: Your calculation does not account for separators, section headers, or items with variable heights.

Fix: If heights truly vary, do not use getItemLayout, let the list measure. If you have separators, include their height in the offset. If you use SectionList, the calculation must also account for section header heights. When in doubt, add a debug output that logs getItemLayout results and compares to actual measured positions.

Pitfall 5, Enabling removeClippedSubviews on iOS without testing.

Symptom: After enabling removeClippedSubviews, some off screen items disappear or render blank when scrolled back into view.

Why: On iOS, removeClippedSubviews can conflict with certain overflow based layouts (absolute positioned children that extend outside the item's bounds).

Fix: Test on physical iOS devices before shipping. If you see visual glitches, disable removeClippedSubviews on iOS using Platform.OS:

Pitfall 6, Calling scrollToIndex without getItemLayout on a large list.

Symptom: scrollToIndex fails with a warning: "scrollToIndex should be used in conjunction with getItemLayout." The list either scrolls to the wrong position or throws.

Fix: Provide getItemLayout (if heights are fixed) or provide onScrollToIndexFailed as a fallback that uses scrollToOffset after measuring.

Pitfall 7, Over optimizing before measuring.

Symptom: You spend hours adding useMemo, useCallback, and React.memo everywhere, and the list is still janky. Or worse, it is now slower because memoization's comparison overhead exceeds the cost of the renders it prevents.

Fix: Memoization is not free. The comparison function runs every render. For very cheap components (a single Text element), memoization can cost more than it saves. Measure first: if the Profiler shows a component taking less than 1ms to render and it renders infrequently, leave it alone. Spend optimization effort where the Profiler shows actual hotspots.

Pitfall 8, Images without explicit dimensions in list cells.

Symptom: List items have inconsistent heights, layout jank during initial scroll, and the list "jumps" as images load.

Fix: Always provide explicit width and height for images inside list items. Use a fixed aspect ratio or a fixed size. If images have unknown dimensions, reserve space with a placeholder view of the expected size before the image loads.

Pitfall 9, Using FlashList without understanding its constraints.

Symptom: You switched from FlatList to for its performance gains, but items render with incorrect sizes or the list misreports its scroll position.

Why: FlashList requires either estimatedItemSize (which it uses as a default and corrects after measurement) or getItemLayout. It is more aggressive about recycling than FlatList, which means components must be purely data driven, any internal state in an item component must be keyed to the item ID, not to the component instance.

Fix: Read FlashList's migration guide carefully. Ensure item components have no instance based side effects (timers, subscriptions) that break on recycling. Provide an accurate estimatedItemSize, it only needs to be close, not exact, but wildly wrong values cause layout flashes.

Terms used.

Virtualization
The technique of only creating native view instances for items near the current scroll position, rather than for all items in the dataset. Items outside the render window are unmounted. This keeps memory and render work proportional to the viewport, not the dataset size.

Render window
The range of list items that currently exist as React elements and native views, typically the visible viewport plus configurable buffers above and below.

keyExtractor
A FlatList prop that returns a unique string key for each item. Used by React's reconciler to match elements between renders. Must be stable (same item always produces same key) and unique across all items.

React.memo
A higher order component that wraps a function component and short circuits rendering when all props are shallowly equal to their previous values. The memoized component's render function is simply not called if no props changed.

useCallback
A React hook that returns a memoized version of a callback function. The function reference is stable across renders as long as the declared dependency array does not change.

getItemLayout
A FlatList/VirtualizedList prop that provides the height and scroll offset of any item given its index, without measuring. Enables instant scrollToIndex and accurate scroll indicators on lists with fixed item heights.

initialNumToRender
The number of items rendered in the first paint. High values improve perceived content availability but slow initial load. Low values show fewer items initially but allow faster first render.

maxToRenderPerBatch
How many items are added to the render window per asynchronous batch update during scrolling. Higher values add more items at once (smoother coverage, more JS work per frame). Lower values spread the work across more frames.

windowSize
Expressed as a viewport height multiplier. The total render window is centered on the current scroll position. Default is around 21 (verify in current docs). Lowering it reduces memory; raising it reduces blank area flashes during fast scrolls.

removeClippedSubviews
A native hint that detaches off screen views from the native view hierarchy (without destroying them) to reduce GPU compositing overhead. Most beneficial on Android. Can cause visual artifacts on iOS.

JS FPS / UI FPS
Two separate frame rate readings available in the RN dev Perf Monitor. JS FPS measures how often the JavaScript thread is producing layout updates. UI FPS measures how often the native UI thread is compositing frames. A smooth experience requires both to be near the device maximum ( 60 or 120 Hz depending on hardware).

Memoization
The general technique of caching a computed result and returning the cache instead of recomputing when inputs have not changed. In React Native performance, memoization is applied to both components (React.memo) and values/callbacks (useMemo/useCallback).

FlashList
A drop in replacement for FlatList from Shopify that achieves higher frame rates by reusing (rather than unmounting/remounting) item component instances as items scroll off screen. Requires components to be purely data driven with no instance level side effects.

Render economy
The discipline of minimizing both the number of React elements that exist at any moment and the frequency with which they update. The two levers are virtualization (limit existence) and memoization (limit updates).

Going deeper.

Measure with Flashlight (or Maestro + perfetto on Android): The in app Perf Monitor is a rough gauge. For production quality frame time analysis, tools like Flashlight (open source) can record a full performance trace against a real device and report per frame budgets, making it easier to identify whether jank is JS thread or UI thread.

FlashList deep dive: If FlatList with full memoization still does not hit your frame rate target, study. Its recycling model is fundamentally different (it reuses component instances rather than mounting fresh ones), which means both bigger performance gains and stricter component discipline requirements.

SectionList for grouped data: Everything in this lesson applies equally to SectionList, which adds section header and footer components. The getItemLayout calculation is more complex because it must account for headers, but the memoization and key discipline are identical.

Pagination and infinite scroll: Large datasets are rarely loaded all at once. Combine FlatList's onEndReached and onEndReachedThreshold props with a cursor based query (from L04's TanStack Query patterns) to load the next page as the user approaches the bottom. The key discipline here is ensuring that the data array grows by appending (not replacing) so existing item references remain stable and memoized items do not re render.

Bridge to L06, Platform Differences: Now that you can render large lists efficiently, the next challenge is that iOS and Android do not behave identically even for FlatList, removeClippedSubviews being the first example you saw here. L06 maps out where the platforms genuinely diverge and how to branch cleanly without forking your codebase.


Part 10. Platform Differences And The Expo Vs Bare Decision.

Platform Differences and the Expo vs Bare Decision.
Cross platform is not one size fits all: the reader learns where iOS and Android genuinely differ, how to branch cleanly without forking the codebase, and how to make the consequential early architecture call between managed and bare workflows with eyes open.

Tier: Advanced Lesson handle: Write up a one page decision record for a hypothetical app choosing managed vs bare, list the native capabilities it needs, map each to whether it's supported out of the box, then implement one screen that legitimately diverges in behavior between iOS and Android.

Intuition.

Think of React Native's cross platform promise the way you'd think of a bilingual translator. A good translator doesn't produce identical sentences in both languages, they produce sentences that mean the same thing, expressed in the idiom native to each language. "Cross platform" means your intent travels across the boundary, not that the pixels are byte for byte identical.

iOS and Android are genuinely different operating systems built by different companies for different hardware cultures, and users of each have absorbed years of platform conventions. Android users expect a hardware or gesture driven back button and a status bar that can change color at will. iOS users expect swipe from left edge navigation, a home indicator, and the notch/dynamic island eating into their screen real estate in places Android never worries about. If you write one codebase that ignores these differences, you get an app that feels subtly foreign on both platforms, the worst of both worlds.

The other major decision this lesson addresses is the toolchain you build on. Expo's managed workflow is like renting a fully furnished apartment: everything is set up, the landlord handles maintenance, but you can't knock down a wall. The bare workflow (and plain React Native CLI) is like owning a house: you control every nail, but you're responsible for the plumbing.

That decision isn't cosmetic. It shapes your entire build pipeline, your team's onboarding time, and which third party native libraries you can adopt. Making it uninformed costs weeks.

What's Actually Happening.

Platform branching primitives.

React Native ships three mechanisms for platform specific code, each at a different granularity:

Platform.OS is a string, or (also when running in Expo for Web). You can use it in any boolean expression:

Platform.select is a small utility that reads like a dictionary keyed by platform. It short circuits to the current platform's value and returns undefined for anything not listed. It works with any value, numbers, strings, style objects, component references:

Platform specific file extensions are the cleanest approach when divergence is large enough that a single file becomes unreadable. React Native's bundler (Metro) resolves files by extension priority. If you have:

then any resolves to the right file automatically, with no runtime branching. The two files can have completely different implementations, component trees, and dependencies. Each platform only bundles what it needs.

When to use which:

Where iOS and Android genuinely diverge.

Knowing where to branch is as important as knowing how. The meaningful differences fall into a few clusters:

Navigation conventions. Android has a system back gesture (swipe from screen edge or a hardware button on older devices). iOS has a swipe from left edge gesture handled by the navigator itself. React Navigation handles most of this, but you still need to register BackHandler listeners on Android for screens where the default behavior is wrong (e.g., an exit confirmation dialog on the app's root screen). On iOS you never touch BackHandler, it doesn't exist in any meaningful form.

Safe areas. iOS has the Dynamic Island or notch at the top and a home indicator at the bottom. Android has a status bar and, increasingly, a gesture navigation bar. wraps both, but the inset values differ per device and platform, so you query them at runtime rather than hardcoding.

Permissions model. On iOS, permissions are one shot: if the user denies a permission, you cannot re prompt. You must send them to Settings. On Android, permissions have a "don't ask again" state but can be re requested before that point. Code that handles only the happy path works on Android and silently breaks on iOS. Any feature gated by permissions needs explicit handling for both the denied and the permanently denied state.

iOS treats any denial as permanent; Android allows retries until the user picks "don't ask again."

Typography defaults. iOS defaults to San Francisco; Android defaults to Roboto. Font weights behave differently too: on Android, specifying on a system font may render identically to because Roboto's weight ladder doesn't map 1:1 to iOS's. If you're shipping a custom font, this matters less; if you're relying on system fonts for a "native feel," test on both.

Shadow / Elevation. iOS uses shadowColor, shadowOffset, shadowOpacity, and shadowRadius. Android uses elevation (a single integer that maps to Material Design's shadow system). You must set both groups; each platform ignores the other's properties. Platform.select is the natural tool here.

Keyboard behavior. KeyboardAvoidingView behaves differently on each platform. The behavior prop needs to be on iOS and usually on Android, or omitted entirely if you're using a library that handles it.

Status bar. On Android you can set the status bar background color and whether the icons are light or dark. On iOS, you can only control the icon style (light/dark), the bar itself is transparent and shows the content behind it. or the built in StatusBar component exposes these differences.

The Expo managed workflow.

When you bootstrap with, you start in the managed workflow. Expo owns the native layer. You write JavaScript and TypeScript; Expo's build service (EAS Build) compiles the native project on its servers. You never open Xcode or Android Studio during normal development.

What makes this powerful is the Expo SDK: a large, curated library of modules (camera, location, sensors, secure storage, file system, etc.) that are pre integrated into Expo Go and into the managed build. As long as your app's native needs are covered by the SDK, you ship faster, onboard new developers faster, and avoid an entire class of native configuration bugs.

Config plugins are how managed workflow apps configure native behavior without touching native code directly. A config plugin is a JavaScript function that transforms app.json / app.config.js into actual native project modifications during the step. Many third party libraries ship their own config plugin, so adding them is as simple as listing them in app.json's plugins array.

Prebuild is the step that generates the and directories from your config. You can run to produce them, inspect or modify them, and then build. If you commit those directories and manage them yourself going forward, you have effectively opted into the bare workflow.

The bare workflow.

The bare workflow means you have the and directories in your repo and you own them. You still use Expo libraries and tooling if you want, that's the key insight that many developers miss. Bare doesn't mean "no Expo." It means "Expo doesn't own the native layer anymore; you do."

You run to resolve iOS native dependencies. You open when a library needs a Gradle tweak. You set up signing yourself. In exchange, you can use any native library that exists, including ones that have no Expo config plugin and require manual Info.plist or AndroidManifest.xml changes.

React Native CLI (without Expo at all) is the extreme version of bare. You lose access to EAS Build by default and the Expo SDK, but you gain the smallest possible abstraction surface over the native platforms.

Choosing between them.

The decision is not "which is better", it's "what does this app need."

Questions that push toward managed:
Does the Expo SDK cover all the native capabilities you need today and the ones on your roadmap?
Do you want to avoid checking and into version control?
Is your team JS only with no native iOS/Android experience?
Do you want to use EAS Update (over the air JS updates)?

Questions that push toward bare:
Does any library you depend on require native code that has no Expo config plugin?
Do you need a custom native module that doesn't exist as a library?
Do you need to modify native build settings in ways config plugins don't expose?
Are you targeting platforms or build configurations EAS Build doesn't support out of the box?

The managed workflow's escape hatch is prebuild: you can start managed and eject when you hit the wall. But the moment you customize the generated native directories, you're in bare territory and you own those files. Plan for that transition: it's not painful, but it's one way.

Managed is the default; only a critical path gap in Expo SDK coverage forces bare from day one.

The Workflow (copy this).

Phase 1: Make the architecture call
List every native capability the app needs (camera, Bluetooth, background location, push notifications, biometrics, in app purchases, custom keyboard, etc.).
Check the Expo SDK docs for each one. Mark it as: Supported out of the box / Supported via config plugin / No Expo support, bare required.
If anything in the third column is on the critical path, start bare. Otherwise, start managed and revisit at the first wall.
Write a one page decision record (see the artifact below). Future teammates will ask why the choice was made.

Phase 2: Set up platform specific files
Create a shared hook or utility for the logic that's the same on both platforms.
Create ComponentName.ios.tsx and ComponentName.android.tsx for any component where the UI diverges meaningfully.
For small divergences inside a single file, use Platform.select for values and Platform.OS conditionals for logic blocks.

Phase 3: Handle the genuinely different behaviors
Wrap your root navigator (or the layout sensitive parts of screens) in SafeAreaProvider and use useSafeAreaInsets to query actual insets, never hardcode pixel offsets.
Register an Android BackHandler listener on any screen where the default back behavior is wrong. Always return true from the handler if you're overriding the behavior (tells RN you handled it).
For every permission gated feature, write explicit code for: not determined, granted, denied, and permanently denied states. Test the denied path on a real device.
Apply both the iOS shadow properties and Android elevation whenever you need shadows.

Phase 4: Verify on real devices
Run on a physical iOS device (or Simulator at minimum) and a physical Android device. The simulator/emulator misses safe area insets, some keyboard behaviors, and permission flows.
Use Platform.OS console logs during development to confirm which branch runs where.
Check font rendering on both platforms, especially weights.

Produce the Artifact.

Part A: Decision Record.

Below is the one page decision record template, filled in for a hypothetical "HealthTrack" app, a wellness app with step counting, sleep tracking, heart rate from wearables, push notifications, a camera for food logging, and Bluetooth for connecting a glucose monitor.

ADR 001: Expo Managed vs Bare Workflow
Date: (fill in)
Status: Decided

Context:
HealthTrack needs the following native capabilities:

Decision:
Start in the bare workflow because Bluetooth LE has no Expo native module and is on the critical path (the glucose monitor is a day one feature, not a stretch goal). Use Expo's tooling (EAS Build, EAS Update, expo notifications, expo camera, expo sensors) inside bare, they work fine there.

Consequences:
and directories are committed and owned by the team.
New engineers need Xcode and Android Studio installed.
runs after any native dependency change.
We gain full access to any native library without workarounds.

Alternatives considered:
Managed workflow with a custom dev client: viable but adds complexity around the dev client build cycle; not worth it given BLE is day one.
Starting managed and ejecting later: risky because BLE integration is the first thing QA will test.

Part B: Platform Divergent Screen.

This screen shows a "Notifications" settings panel. On iOS, tapping "Enable Notifications" sends the user to the app's Settings page (because iOS cannot re prompt after denial). On Android, it re triggers the runtime permission request.

Shared hook: useNotificationPermission.ts

Platform file: NotificationSettings.ios.tsx

Platform file: NotificationSettings.android.tsx

Consuming the component (platform transparent import):

Notice what the two files share: the same hook, the same useSafeAreaInsets call, the same overall layout concept. What diverges is real: the permission retry logic, the feedback mechanism (Alert dialog on iOS, ToastAndroid on Android), the visual style (iOS grouped table aesthetic vs Material card), the shadow approach ( vs elevation), and the BackHandler registration. The split is justified because the components are genuinely different, not just cosmetically.

The same hook call fans out to a different terminal state depending on which OS answered.

Pitfalls.

Pitfall 1: Using Platform.OS deep inside shared components instead of separating files.
When a single component file starts accumulating many Platform.OS conditionals, it becomes harder to read and test than two focused platform files. The rule of thumb: if you have more than two or three platform branches in a single file, split it.

Fix: Identify the shared logic, extract it to a hook or utility, then create platform files for the UI.

Pitfall 2: Hardcoding status bar height or safe area insets.
On iOS, the safe area top inset is not a fixed pixel value, it differs between device generations (notch, Dynamic Island, no notch). On Android, it varies by device, status bar presence, and whether the user has a translucent or opaque status bar.

Fix: Always use useSafeAreaInsets from. Never hardcode or any other magic number.

Pitfall 3: Forgetting BackHandler cleanup on Android.
If you register a BackHandler listener and don't remove it when the component unmounts, the listener stacks, multiple handlers fire on every back press after the screen is remounted.

Fix: Always return the result of BackHandler.addEventListener and call in the effect's cleanup function, exactly as shown in the example above.

Pitfall 4: Starting in managed workflow, then hitting a native dependency wall mid project.
Running and ejecting mid project is not catastrophic, but it is disruptive: the generated native directories appear for the first time, CI pipelines need updating, every developer needs Xcode and Android Studio, and you now own files that were previously managed for you.

Fix: Do the capability audit before writing the first line of app code, not after you've already built three screens. Write the decision record.

Pitfall 5: Applying only iOS shadow properties and shipping to Android with flat cards.
shadowColor, shadowOffset, shadowOpacity, and shadowRadius are silently ignored on Android. Your cards will look flat and lifeless on Android while looking perfectly polished on iOS.

Fix: Always pair iOS shadow properties with Android elevation. Use Platform.select in a shared style object if both platforms need the same logical "raised" appearance.

Pitfall 6: Treating as the way to go bare.
is a legacy command from an older Expo architecture. The current path to owning the native directories is. The resulting project structure is cleaner and plays nicely with EAS Build and config plugins.

Fix: If documentation or a Stack Overflow answer mentions, treat it as a signal that the content may be outdated. Check the current Expo docs for the prebuild workflow.

Pitfall 7: Testing only on simulators/emulators.
The iOS Simulator does not accurately model the home indicator, some safe area insets, camera, biometrics, or real permission dialogs. The Android emulator doesn't model some keyboard behaviors or real Bluetooth interactions. Bugs that only appear on real hardware regularly ship.

Fix: Gate every permission sensitive and layout sensitive feature on a physical device test before considering it done.

Pitfall 8: Conflating "bare workflow" with "no Expo."
Developers sometimes assume that once they go bare, they lose Expo libraries. This is wrong. Expo SDK packages (, etc.) work in bare projects. EAS Build works on bare projects. You lose only the "Expo manages the native layer" guarantee, the libraries remain available.

Fix: After choosing bare, still default to Expo SDK packages for anything they cover. Reach for non Expo native libraries only when the Expo version doesn't meet your needs.

Terms Used.

Platform.OS, A string exported from that evaluates to, or at runtime, used for conditional logic.

Platform.select, A utility that accepts an object keyed by platform names and returns the value for the current platform, similar to a switch statement for style values.

Platform file extensions, A Metro bundler convention where files named Component.ios.tsx and Component.android.tsx are resolved automatically by platform, with no runtime branching required.

Managed workflow, The Expo mode in which Expo owns the and directories; you never open Xcode or Android Studio during normal development, and native capabilities are configured via app.json and config plugins.

Bare workflow, The mode in which and directories are committed to the repo and owned by the development team, enabling arbitrary native code and library integration.

Config plugin, A JavaScript function that transforms app.json/app.config.js into native project modifications during, allowing managed workflow apps to configure native behavior without touching native files directly.

Prebuild, The command that generates the and directories from your Expo config. Running this command and committing the output is the modern path to entering the bare workflow.

BackHandler, A React Native API, Android only, for registering listeners that intercept the hardware back button or back gesture. Returning true signals that the event was handled; returning false lets the default behavior proceed.

useSafeAreaInsets, A hook from that returns the top, bottom, left, and right insets for the current device screen, accounting for notches, Dynamic Islands, home indicators, and navigation bars.

elevation, The Android only style prop (an integer) that maps to Material Design's shadow system. iOS ignores it; Android ignores shadowColor, shadowOffset, shadowOpacity, and shadowRadius.

EAS Build, Expo Application Services Build: a cloud build service that compiles iOS and Android apps from managed and bare Expo projects without requiring local Xcode or Android Studio installation.

ToastAndroid, An Android only React Native API for displaying brief, non blocking toast messages. Has no iOS equivalent; use Alert or a custom notification component for cross platform feedback.

ADR (Architecture Decision Record), A short document that captures the context, decision, and consequences of a significant architectural choice, making it readable by future team members who weren't present.

Going Deeper.

The next rung, Gestures and Animation with Reanimated, builds directly on the platform awareness you developed here. Reanimated's gesture system (via ) has iOS and Android specific behaviors: on Android, gesture handlers need to wrap your navigator at the root level to intercept touch events before the native system does. If you haven't internalized platform file splitting and Platform.OS branching, the gesture tuning work will feel opaque. Go into it knowing that some gesture handler configuration is legitimately platform specific and should be branched, not homogenized.

To go deeper on this rung specifically:
Expo docs on config plugins: the official guide walks through writing your own config plugin, a skill you'll need the moment a third party library doesn't ship one.
docs: covers SafeAreaProvider, SafeAreaView, and useSafeAreaInsets with edge cases for landscape orientation and custom status bar configurations.
Android BackHandler guide in the React Native docs: covers the event priority chain and interaction with React Navigation's own back handling.
EAS Build documentation: covers the configuration file (eas.json), build profiles, environment variables in builds, and how bare and managed workflows differ in CI setup.
"Should I use Expo?" on the React Native docs site: a maintained decision guide that the core team updates as the ecosystem evolves, more authoritative than any third party article.


Part 11. Gestures And Animation With Reanimated.

Gestures and Animation with Reanimated.
Off thread motion: Fluid, finger tracking interactions require running animations on the UI thread, worklets, not setState.

Tier: Advanced Lesson handle: Build a swipe to dismiss card or a draggable bottom sheet that tracks the finger in real time and springs to a resting position, and prove it stays smooth even while the JS thread is artificially busy.

Intuition.

Imagine you are painting a portrait while someone keeps asking you questions. Every time they interrupt you, your brush stops moving. If they talk fast enough, the painting appears to stutter, freezing, lurching, freezing again. That is exactly what happens when you drive animations with setState: the JavaScript thread is your painter, and every render cycle, network callback, and event handler is someone talking to it. The frame budget is roughly 16 ms. JS rarely finishes in time.

Now imagine you hire a second painter who works in complete silence in the next room. You describe the animation once, "start here, end there, spring constant X", and that painter runs without interruption no matter how loud the room next door gets. That is the Reanimated model. The second painter is the UI thread. The description you hand over is a worklet. The variable both painters share to coordinate is a shared value.

The practical upshot: a bottom sheet that tracks your finger at 60 fps (or 120 fps on ProMotion screens) even while the JavaScript thread is busy parsing a large JSON response, running a re render cascade, or doing anything else. The finger never feels disconnected from the element.

Gesture Handler is the companion library that captures touch events on the UI thread and feeds them directly to Reanimated without ever touching JavaScript. Together they form the modern RN animation stack.

What's Actually Happening.

Two threads, one app.

React Native runs JavaScript on a background thread (historically called the "JS thread" or "Shadow thread"). The native UI is drawn on the main thread (called the UI thread on Android, the main thread on iOS). In the old architecture, these communicated over an asynchronous bridge, a serialization bottleneck that meant every animation driven from JS had to serialize values, cross the bridge, and arrive on the UI thread, only to do it again next frame. Even at best, you paid the serialization cost. At worst, the bridge was congested and frames dropped.

React Native Reanimated (the library, often imported as ) solves this by letting you write small JavaScript functions called worklets that are compiled and executed directly on the UI thread. They never cross the bridge during the animation loop.

React Native Gesture Handler solves the other half: it replaces the default RN touch system (which routes through JS) with native recognizers on each platform (UIGestureRecognizer on iOS, GestureDetector on Android). These recognizers report gesture state directly to Reanimated worklets, again, no bridge.

The old loop round trips through JS every frame; the new one stays on the UI thread entirely.

Shared values.

A shared value is the synchronization primitive between the JS thread and the UI thread. You create one with. Reads and writes from JS look like. Inside a worklet, the same access is synchronous on the UI thread. Because both sides see the same underlying slot, a gesture handler can update the value on the UI thread and Reanimated can read it, all without round tripping through JS.

Animated styles.

You apply motion by creating an animated style with. The callback is a worklet. Every time a shared value it references changes, the callback re runs on the UI thread and the result is applied directly to the native view, zero JS involvement during the animation.

Animation functions.

Reanimated provides animation functions that you assign to shared values: withSpring, withTiming, withDecay, withSequence, withRepeat. When you write, you are not setting the value to zero immediately, you are telling the UI thread to animate toward zero using a spring physics model. The function returns a special descriptor; the runtime on the UI thread consumes it frame by frame.

Interpolation.

interpolate maps an input range to an output range. If your card's horizontal translation goes from 0 to 300, you can interpolate opacity from 1 to 0 over that same range. Both the translation and the opacity are derived from the same shared value, so they stay perfectly synchronized without any explicit coordination.

Gesture Handler's role.

The Gesture API (the newer, composable API) lets you declare gestures as objects and compose them:

You wrap your component with. The detector attaches the native recognizers. Callbacks are automatically treated as worklets, they run on the UI thread.

The runOnJS escape hatch.

Sometimes you need to call back into JavaScript from a worklet, for example, to call a React state setter when the user completes a dismiss gesture. You cannot call JS functions directly from a worklet. Instead, wrap the JS function with. This schedules a call back to the JS thread asynchronously.

The Workflow (copy this).
Install the libraries. You need and. With Expo managed workflow, both are included in the Expo SDK; check the Expo docs for the version bundled with your SDK. In a bare workflow, follow the native installation steps in each library's docs (Reanimated needs a Babel plugin; Gesture Handler needs a root level wrap and, on Android, a MainActivity change). Verify current docs, installation steps have changed between major versions.
Add the Reanimated Babel plugin to babel.config.js:

The plugin transforms functions annotated with (or functions called by the Gesture API) so the Reanimated runtime can serialize and move them to the UI thread. Without it, you get a cryptic error at runtime.
Wrap your app root with. Gesture Handler needs this boundary to set up its native event system. Forgetting it is the single most common setup mistake, taps work but complex gestures silently fail.
Create a shared value for each animatable dimension.
Write an animated style with useAnimatedStyle. Reference shared values inside; Reanimated tracks the dependencies automatically.
Declare the gesture with (or Tap, Pinch, Rotation, etc.). Set callbacks with and. Inside, decide the resting position and assign an animation function to the shared value.
Apply the style by using. Animated.View is from Reanimated, not from.
Wrap with GestureDetector.
Test on a real device or a high fidelity emulator. Simulator frame timing is not reliable for judging smoothness. The Flipper / Reanimated dev tools can show which thread a value is being driven from.
Artificially busy the JS thread to prove thread isolation works. Drop this snippet somewhere in your JS:

If the animation still tracks your finger smoothly, the worklet is running on the UI thread. If it stutters, something is being driven from JS.

Produce the Artifact.

Below is a complete swipe to dismiss card. Read every comment, the architecture is the lesson.

Extend it into a draggable bottom sheet by changing the axis: use translateY as the primary shared value, clamp upward travel, and snap to two resting positions (open / closed) in based on velocity (event.velocityY) rather than distance. The pattern is identical, only the threshold logic changes.

Distance past the threshold decides whether the card flings off screen or springs back to center.

Pitfalls.
Forgetting the Babel plugin.

Symptom: Runtime error like or the animation drives from JS instead of the UI thread (you can tell because it stutters when the JS thread is busy).

Fix: Add to babel.config.js and restart the bundler with the cache cleared ( or ). The plugin must come after any preset transforms.
Missing GestureHandlerRootView.

Symptom: Taps work, but Pan or Pinch gestures are silently swallowed, your callback never fires.

Fix: Wrap the outermost component in. It must be a true ancestor in the component tree, not a sibling.
Calling JS functions directly from a worklet.

Symptom: or the call silently does nothing.

Fix: Any JS thread function (setState, a navigation call, a Redux dispatch) must be wrapped with runOnJS. Example:

The worklet cannot call setDismissed directly, it has to schedule the call back onto the JS thread.
Reading.value inside JSX (not inside useAnimatedStyle).

Symptom: The component re renders correctly but you're getting stale values, or you're using to drive conditional rendering and it's always showing the initial state.

Fix: Shared values are not reactive to React's render system. Reading translateX.value in JSX gives you a snapshot at render time, not a live subscription. Live derived values for JSX belong in useDerivedValue + useAnimatedProps, or you bridge back to React state with useAnimatedReaction + runOnJS. Never read directly in JSX to drive rendering.
Using Animated from react native instead of react native reanimated.

Symptom: The style updates don't seem to apply; no errors thrown.

Fix: Reanimated exports its own Animated object. Import it explicitly:

The styles returned from useAnimatedStyle only work with Reanimated's Animated.View, Animated.Text, etc.
Driving animations with setState (the naive approach).

Symptom: You wired up a PanResponder and called. The card tracks the finger on an idle simulator but stutters badly on a real device under load.

Fix: This is the entire reason Reanimated exists. setState queues a React re render, which runs on the JS thread, which serializes, which crosses (at minimum) a conceptual bridge to the UI thread. Under any meaningful JS load you will drop frames. The migration path: replace useState for animation values with useSharedValue, replace PanResponder with the Gesture API, replace conditional style objects with useAnimatedStyle.
Misunderstanding withSpring's config.

Symptom: The spring overshoots wildly, or the animation feels sluggish and damp.

Fix: withSpring uses physics parameters, damping, stiffness, and mass, not duration. Higher damping = less oscillation. Lower stiffness = slower. Typical "snappy" UI values are in the range of damping 15, 25, stiffness 150, 300. There is no magic formula; try values in the Reanimated Playground (reanimated.dev has an interactive one) and transfer to code.
Composing conflicting gestures without simultaneousWithExternalGesture.

Symptom: Your swipeable card is inside a ScrollView. Vertical scrolling works or horizontal swipe works, but not both.

Fix: Gesture composition requires explicit declaration. Use Gesture.Simultaneous for recognizers that should both fire, or to tell Gesture Handler to cooperate with a ScrollView's native recognizer. This is one of the more nuanced parts of the library, read the official docs on gesture composition carefully.

Terms Used.

Worklet, A JavaScript function annotated (by the Babel plugin) for execution on the UI thread. Worklets cannot close over arbitrary JS thread state; they can only access other worklets and shared values.

Shared value, A synchronization primitive created with useSharedValue. Readable and writable from both the JS thread (via ) and the UI thread (inside worklets). The mechanism by which gesture callbacks and animated styles stay in sync without crossing the bridge per frame.

useAnimatedStyle, A hook that accepts a worklet returning a style object. Reanimated re runs the worklet on the UI thread whenever referenced shared values change, applying the result directly to the native view.

useSharedValue, The hook that creates a shared value. The initial argument sets the starting value.

withSpring / withTiming / withDecay, Animation descriptors. Assigned to a shared value's, they instruct the UI thread runtime to advance the value toward a target over time using physics (spring), a fixed curve (timing), or momentum (decay).

interpolate, Maps an input number (the shared value) through an input range to an output range. Used for derived properties like opacity, rotation, and scale that should move in sync with a primary translation.

Extrapolation.CLAMP, Tells interpolate not to extrapolate beyond the defined input range. Without it, a value that overshoots the range produces an extrapolated output (opacity could go negative, for example).

runOnJS, A Reanimated utility that wraps a JS thread function so it can be scheduled from a worklet. The call is asynchronous (it posts to the JS event loop).

GestureDetector, The Gesture Handler component that attaches native recognizers to its single child. Replaces the older PanGestureHandler / TapGestureHandler JSX components.

GestureHandlerRootView, A required root boundary component from Gesture Handler. Must wrap the entire app (or at least the subtree containing gestures).

Gesture.Pan / Gesture.Tap / Gesture.Pinch, Factory functions returning gesture configuration objects. Chainable with, and composition helpers.

Gesture.Simultaneous / Gesture.Race / Gesture.Exclusive, Composition primitives. Simultaneous fires all recognizers together; Race fires the first to activate and cancels the rest; Exclusive fires only the recognizer that activates first.

UI thread, The native main thread responsible for drawing frames. In Reanimated's model, worklets and gesture callbacks run here, isolated from JavaScript work.

JS thread, React Native's JavaScript execution context. React renders, state updates, network callbacks, and most application logic run here.

Bridge, The (now legacy) serialized communication channel between JS and native. The old animation approach used this per frame; Reanimated's worklet model bypasses it for the animation loop.

Velocity, The speed of a gesture at the moment it ends, exposed as event.velocityX / event.velocityY in. Used to implement fling to dismiss (if the user flicks fast enough, dismiss even if the threshold wasn't reached).

Going Deeper.

Compose more gestures. The pan dismiss card is one pattern. Practice building a pinch to zoom image viewer (combine Gesture.Pinch and Gesture.Pan with Gesture.Simultaneous) and a pull to refresh indicator (clamp vertical translation, drive a progress ring with interpolate). Each exercise reinforces the same model; the complexity grows only in the gesture logic.

Learn useDerivedValue and useAnimatedReaction. useDerivedValue creates a read only shared value derived from others, useful for complex transforms computed from multiple inputs. useAnimatedReaction watches a shared value and runs a worklet side effect, or bridges back to JS with runOnJS, useful for syncing animation progress into React state for conditional rendering.

Study the Reanimated layout animations. Entering/exiting animations (FadeIn, SlideInLeft, ZoomOut) and shared element transitions are built on the same worklet model but require only a prop on Animated.View. They are fast to add and cover many common cases without writing custom gesture logic.

Read the Gesture Handler docs on scroll view integration. The interaction between Gesture Handler and ScrollView is the most common production pain point. The docs explain simultaneousWithExternalGesture, waitFor, and blocksExternalGesture, all of which become necessary the moment your swipeable component lives inside a list.

Bridge to the next rung. L08 opens the black box below Reanimated itself: how JavaScript actually talks to native code via JSI, and why Fabric and TurboModules, the "New Architecture", make worklets possible without a bridge at all. Understanding L07 gives you the user facing intuition; L08 gives you the mechanism that makes it work.


Part 12. Native Modules And The New Architecture.

Native Modules and the New Architecture.
Opening the black box: How JS actually talks to native code, why the old bridge was a bottleneck, and what JSI, Fabric, and TurboModules change, so you can extend React Native beyond what libraries provide.

Tier: Expert Lesson handle: Expose one piece of native functionality (e.g., a device capability or a third party SDK) to JS through a TurboModule style interface, and explain in plain English what JSI changed versus the old asynchronous bridge.

Intuition.

Picture a diplomatic embassy in a foreign city. The JavaScript engine is the embassy: it speaks only its own language, operates on its own rules, and cannot directly touch the city around it. When an embassy official needs something from the city, say, a building permit, they hand a written request to a courier, who carries it to the city hall (native code), waits in line, and eventually returns with a reply. Until the reply comes back, the official just waits. Nothing else gets done.

That is the old React Native bridge in a nutshell. Every call from JavaScript to native had to be serialized into JSON (written on paper), handed to a courier (the bridge thread), deserialized on the other side (read at city hall), executed, re serialized as a result, and returned the same way. The round trip was asynchronous and batched, and every piece of data had to survive the round trip in JSON form, meaning large payloads and certain native types simply could not cross efficiently.

Every native call becomes a JSON round trip, and the JS thread waits idle until it returns.

The New Architecture tears down the embassy walls. Instead of a courier system, it installs a direct intercom, JSI (JavaScript Interface), that lets JavaScript hold a real C++ reference to a native object and call methods on it synchronously, without serialization. The embassy official can now pick up the phone and talk directly to the building department. No paper, no courier, no waiting in line.

No JSON, no queue, no round trip, JavaScript holds a real reference and calls straight through.

That shift, from serialized messages to direct object references, is the single most important thing to understand about the New Architecture. Everything else (Fabric, TurboModules, Codegen) is what you get to build once that intercom exists.

What's actually happening.

The legacy bridge.

React Native's original architecture had three threads:
JS thread, where your JavaScript (and the React reconciler) ran.
Native (main/UI) thread, where iOS UIKit or Android's view system lived.
Shadow thread, where Yoga computed the Flexbox layout.

The bridge serialized all cross thread communication to JSON. Every setState, every native event, every layout measurement was a JSON message that had to be queued, encoded, shipped across the bridge, and decoded on the other side. This created several hard constraints:
No synchronous calls. If JS needed a native value, say, the measured width of a view, it had to ask, yield control, and pick up the answer in a callback on the next turn. Trying to do this synchronously would have deadlocked.
No shared memory. The two sides could not share a pointer to a native object. Every value had to be a JSON compatible primitive.
One serialization bottleneck. All bridge traffic went through the same queue. A burst of touch events, scroll offsets, and layout changes all competed for the same pipe. Under load, exactly when you needed it least, the bridge became the limiting factor for frame rate.
Startup cost. Every native module had to be initialized eagerly at startup so it could register itself with the bridge, even if your app never used it. Large apps accumulated dozens of registered modules, all initialized before the first JS line ran.

These were not bugs; they were fundamental consequences of the architecture. They could be mitigated but not eliminated without redesigning the boundary.

JSI: the new boundary.

JSI (JavaScript Interface) is a lightweight C++ abstraction over any JavaScript engine (V8, Hermes, JavaScriptCore). It lets native C++ code create objects that look like ordinary JavaScript objects, with real methods, and hand them to the JS runtime. Conversely, it lets native code call into JavaScript synchronously.

The critical insight: JSI objects are not serialized. When you hold a JSI HostObject reference in JavaScript, you hold a real C++ pointer wrapped in something the JS engine can inspect and call. No JSON, no queuing, no round trip.

This enables two things that were impossible before:
Synchronous native calls. A TurboModule method can return a value directly to JavaScript in the same call frame, no callback, no Promise required (though you can still use Promises when the work is genuinely async).
Shared ownership. Native objects can be passed by reference across the boundary. The Fabric renderer uses this to let the JS reconciler directly manipulate shadow nodes in C++, eliminating the separate shadow thread communication cycle.

TurboModules.

A TurboModule is a native module built on top of JSI. The key differences from the old NativeModules API:
Lazy initialization. A TurboModule is instantiated only when JavaScript first requests it. An app with fifty native modules no longer pays the initialization cost of all fifty at startup.
Typed interface, enforced by Codegen. You write a Flow or TypeScript spec file describing the module's methods and their signatures. The Codegen tool generates the C++/ObjC/Java glue code from that spec, so mismatches between what JS expects and what native provides are caught at build time rather than at runtime.
Direct JSI binding. The generated C++ class implements a, so JavaScript holds a direct reference and calls methods without queuing.

Fabric.

Fabric is the new rendering system, replacing the old UIManager based renderer. Where the old renderer communicated with native views by sending batched JSON commands over the bridge, Fabric uses JSI to let the React reconciler (which now runs a C++ "shadow tree" computation) interact with native view descriptors directly.

The practical effects:
Synchronous layout measurement. measure and similar APIs can return immediately instead of using callbacks.
Concurrent rendering. Fabric's design is compatible with React's concurrent features (like useTransition) because the renderer can pause, interrupt, and resume work without the bridge serialization lock.
Event dispatching from any thread. Native can dispatch events to JS without going through the main thread bottleneck.

Codegen.

Codegen is the build time code generation step that makes the whole system safe. You write a typed JavaScript spec (using Flow types or TypeScript), run Codegen, and it produces:
A C++ abstract base class for the native module (iOS and Android both get their own generated stubs)
Type checked native function signatures
Serialization/deserialization helpers for any arguments that still need marshaling

The spec file is the contract. If your native implementation doesn't match the spec, the build fails. This eliminates an entire class of runtime crashes that plagued the old system, where a misnamed method or wrong argument type would only blow up when a user hit that code path.

Where the architecture stands today.

The New Architecture has been the default in new React Native projects for some time, though the exact version at which it became the default, and which pieces are fully stable, changes with releases. Always check the official React Native docs for the current status. Some ecosystems (Expo managed workflow) abstract these details and handle the migration for you; bare workflow projects may need to opt in explicitly. Third party libraries must also be updated to support the New Architecture, most popular libraries have done this, but verify before adopting a dependency.

The workflow (copy this).

This workflow walks you through writing a TurboModule that exposes a single piece of native functionality, using a simple "device info" example that returns the device model name. The same skeleton applies to any native capability.

Prerequisites: A bare React Native project (Expo bare or plain RN CLI). The New Architecture enabled (check your project settings against current docs).

The spec file drives everything downstream, Codegen output must exist before either platform implementation compiles.

Step 1, Write the JavaScript spec.

Create a file in your project (common convention is or similar):

This file is the contract. TurboModuleRegistry.getEnforcing will throw at runtime if no native module named is registered, giving you a clear error rather than a silent null.

Step 2, Run Codegen (or let the build do it).

In most setups, Codegen runs automatically as part of the native build when it detects spec files. Point it at your spec by registering it in package.json (check current RN docs for the exact key, as the config shape has evolved):

Then build the native project ( or ). Codegen will produce C++ headers and platform specific stubs in the build output. You should not commit this generated code; it is a build artifact.

Step 3, Implement on iOS (Objective C / Swift).

Create:

NativeDeviceInfoSpecJSI is generated by Codegen. You do not write it; you just instantiate it. Your job is only to implement getModelName.

Step 4, Implement on Android (Kotlin / Java).

Create:

Then register it in a ReactPackage:

And add the package to MainApplication:

Step 5, Use it in JavaScript.

Because this is a TurboModule backed by JSI, getModelName returns synchronously, no await, no callback. If the underlying work were genuinely asynchronous (network request, file I/O), you would return a from both the spec and the native implementation instead.

Step 6, Verify on both platforms.

Build and run on a real device or simulator for both iOS and Android. The module name must match exactly ( in the spec, in the Kotlin companion, and RCT EXPORT MODULE resolving to the class name on iOS). A mismatch produces a clear error at startup rather than a silent failure.

Produce the artifact.

Here is the complete skeleton of a TurboModule. Fill in YOUR MODULE NAME, YOUR METHOD, the return type, and the platform implementations.

JS spec:

iOS:

Android (YourModuleNameModule.kt):

Usage in JS:

Pitfalls.

Pitfall 1: Mismatched module names.

The string in, the NAME constant in Android, and the class name resolved by RCT EXPORT MODULE on iOS must all be identical. A single character difference and the module silently fails to bind, giving you a cryptic "module not found" error.

Fix: Define the canonical name in one place (the JS spec) and treat it as a constant you copy exactly to each platform. Automate a check in CI if your team is large.

Pitfall 2: Calling native methods on the wrong thread.

Even with JSI, some native APIs must be called on the main (UI) thread. If you call UIKit from a background thread, you get undefined behavior or a crash. JSI does not automatically marshal calls to the right thread.

Fix: Wrap platform specific calls in the appropriate thread dispatch. On iOS, use for UI work. On Android, use. If the operation is async, return a Promise from the spec and resolve it after the thread hop.

Pitfall 3: Forgetting to run Codegen after spec changes.

Codegen output is a build artifact. If you change the spec file but don't rebuild the native project, the generated headers are stale. Your native implementation may compile successfully against the old interface while your JS spec expects something different.

Fix: After changing a spec file, always do a clean native build, not just a JS bundle rebuild. A good habit: treat spec changes the same way you treat dependency version bumps; they require a native rebuild.

Pitfall 4: Using old architecture module patterns in new architecture projects.

The old pattern still works in many cases for backward compatibility, but it bypasses JSI and goes through the bridge emulation layer. You lose the synchronous calling capability and you are not getting the performance benefit you think you are.

Fix: Always use TurboModuleRegistry.getEnforcing (or get for optional modules) when targeting the New Architecture. If you are wrapping a third party library, verify it has published a New Architecture compatible version.

Pitfall 5: Over crossing the boundary.

JSI makes crossing the native boundary cheap, but it is not free. Developers sometimes react to the New Architecture by calling native methods in hot paths, inside render functions, list item renders, animation worklets, reasoning that "it's synchronous now, so it's fast."

Synchronous does not mean instant. Every cross boundary call still invokes a C++ dispatch. If you are calling a native method 60 times per second inside an animation, profile it. Usually the right answer is to call it once, cache the result, and pass it through state.

Fix: Treat the native boundary like a function call that has non trivial overhead. Fetch what you need, cache it on the JS side, and re fetch only when something genuinely changes.

Pitfall 6: Ignoring backward compatibility for library authors.

If you are writing a library (not just an in app module), some of your users may not yet be on the New Architecture. The community convention is to write a module that works in both modes, new architecture uses the TurboModule path; old architecture falls back to the bridge.

Fix: Check the React Native documentation and community guides for the "backward compatible native modules" pattern. It involves a small adapter shim that detects which architecture is active. The details evolve with releases, so consult current docs rather than copying patterns from old tutorials.

Pitfall 7: Assuming all popular libraries support the New Architecture.

Adopting the New Architecture is not just about your own code. Every native library in your dependency tree must be compatible. Libraries that have not been updated will require the "bridge interop" compatibility layer, which has limitations and may be deprecated in future releases.

Fix: Before enabling the New Architecture in an existing app, audit your native dependencies. Check each library's GitHub issues and README for New Architecture support status. Plan time for either migrating or replacing incompatible dependencies.

Terms used.

JSI (JavaScript Interface)
A C++ abstraction layer that sits between the JavaScript engine and native code. JSI lets native code create objects that JS can hold references to and call methods on directly, without serialization. It is the foundation of the entire New Architecture.

TurboModule
A native module built on top of JSI. TurboModules are lazy (initialized on first use), typed (via a Codegen spec), and capable of synchronous calls. They replace the old NativeModules registration pattern.

Fabric
The new React Native rendering system. Fabric uses JSI to manage the shadow tree (layout computation) and view mutation directly in C++, replacing the old bridge based UIManager approach.

Codegen
The build time code generation tool that reads your typed JS spec files and produces C++ headers, ObjC interfaces, and Java/Kotlin abstract classes. It enforces that the native implementation matches the JS visible interface at compile time.

Bridge (legacy)
The original React Native inter process communication mechanism. All calls were serialized as JSON, queued on a bridge thread, deserialized on the other side, executed, and the result returned the same way. Asynchronous and serialization bounded.

Shadow tree / Shadow thread
In the old architecture, a parallel tree of "shadow" (layout only) nodes computed by the Yoga layout engine on a dedicated thread, then synchronized to native views via the bridge. Fabric merges this computation into the C++ renderer, accessible via JSI.

Host Object
A is a C++ class that JSI wraps to make it look like a plain JavaScript object. When JS code calls a method on it, the call dispatches directly to the C++ implementation. TurboModules are backed by HostObjects.

TurboModuleRegistry
The JavaScript side registry for TurboModules. getEnforcing retrieves a module and throws if it is not found; get returns null instead. Both use JSI to bind to the native implementation.

Spec file
A TypeScript (or Flow) file that describes a TurboModule's interface, its name, methods, argument types, and return types. Codegen reads this file to generate native stubs. The spec is the single source of truth for the module's contract.

RCT EXPORT MODULE
An Objective C macro that registers a class as a native module with React Native's runtime. In the New Architecture, it works alongside the Codegen generated JSI binding.

Interop layer / backward compatibility mode
A shim in newer React Native versions that lets old style bridge modules work alongside the New Architecture without being fully rewritten. Useful during migration but not a long term target.

Hermes
Meta's JavaScript engine, optimized for React Native (fast startup, low memory, ahead of time bytecode compilation). JSI was designed to work with Hermes but is engine agnostic. Check current docs for the default engine on each platform.

Going deeper.

What to study next.

Fabric renderer internals. Once you are comfortable writing TurboModules, dig into how Fabric mounts views. The C++ ShadowNode model and commit phase explain why concurrent React features (Suspense, transitions) are now possible in RN when they were not before.

Custom Fabric components (native view modules). This lesson covered native modules (code), not native views. If you need a custom native UI component, say, a map tile layer or a custom camera preview, you will write a Fabric component spec instead of a TurboModule spec, but the Codegen workflow is similar.

JSI deep dive. Read the jsi.h header and the HostObject protocol directly. Understanding exactly what get, set, and call do in C++ demystifies what happens every time your JS calls a native method. Meta's RN architecture docs are the best starting point.

Reanimated worklets revisited. Lesson 7 introduced Reanimated. Now you know why it works: Reanimated uses JSI to install a second JS runtime on the UI thread, so worklets are real JS functions that run natively without bridge round trips. The concepts are the same as TurboModules applied to animation.

C++ shared modules. React Native supports writing native modules in C++ that compile for both iOS and Android simultaneously. This is the most portable approach for pure computation modules (encoding, cryptography, protocol parsing) that do not touch platform UI.

The official New Architecture migration guide. Meta maintains a step by step migration guide for existing apps. If you are moving an existing production app to the New Architecture, follow that guide rather than piecing together the steps from tutorials, the details change with minor releases.

Library authorship patterns. If you are packaging a TurboModule as a library for others (via npm), study the community conventions for backward compatible modules (sometimes called "the new module API with interop support"). The React Native community repository has template libraries you can fork.

Bridge to the next rung.

Now that you understand what happens at the JS/native boundary, rung 9 turns to what happens when things go wrong in production. Profiling, native crash inspection, and production observability assume you can read the stack traces that cross this boundary, and those traces look very different once you know what JSI, Fabric, and TurboModules are. The boundary you just learned to build is the same boundary you will learn to debug.


Part 13. Debugging Profiling And Production Observability.

Debugging, Profiling, and Production Observability.
The feedback loop that separates shipping from guessing: Build the instrumentation that turns "it's slow / it crashes" into a reproducible finding with a stack trace, a fix, and a guardrail.

Tier: Expert Lesson handle: Diagnose a real performance or crash issue end to end, reproduce it, profile to find the cause, fix it, then wire up source mapped crash reporting so the same class of bug surfaces with a readable stack trace from real users' devices.

Intuition.

Imagine you're a doctor. A patient walks in and says "I feel awful." No symptoms, no history, no vitals. You could guess, maybe prescribe something generic, but you'll probably miss. What you actually do is measure: temperature, blood pressure, pulse ox. You run targeted tests. You form a hypothesis, confirm it, then treat.

Mobile performance bugs and crashes work the same way. "It's slow" and "it crashes sometimes" are symptoms, not diagnoses. The vague report is the thing users give you; your job is to convert it into a reading on an instrument, locate the cause in code, and fix the actual problem rather than the symptom you imagined.

React Native gives you three distinct instrument panels:
The JS debugger, inspect component state, step through code, catch thrown errors in development.
The profiler, measure where wall clock time is actually going, on both the JS thread and the UI thread.
Production observability, crash reporting and error monitoring with source mapped stack traces from real devices you can't touch.

Each panel answers a different question. The debugger answers "what is the program doing right now?" The profiler answers "where is the time going?" Crash reporting answers "what happened on a device I can't reproduce locally?" Conflating them leads to misdiagnosis.

What's Actually Happening.

The two thread model (and why it matters for debugging).

React Native runs your JavaScript on a separate thread from the UI thread. The UI thread (also called the main thread) is what the OS uses to actually draw frames. The two threads communicate, historically over a serialized bridge, now increasingly via JSI (see Lesson 8). This architecture means a single performance problem can originate in two very different places:
JS thread jank: Your JavaScript is doing too much work between frames, heavy computations, unnecessary re renders, synchronous I/O. The UI thread is idle waiting for JS to hand it something to draw.
UI thread jank: The native rendering pipeline itself is slow, compositing complex views, too many shadow calculations, off screen rendering. JS is done; the UI thread can't keep up.

These require different tools to diagnose. A JS profiler won't tell you about UI thread stalls, and tracing the native render pipeline won't reveal a runaway useEffect. Knowing which thread is choking tells you which instrument to pick up.

The JS thread and the "Metro bundle".

When you run your app in development, Metro (the bundler) serves your JS as an unminified, unoptimized bundle. Source maps map each line of that bundle back to your original TypeScript or JSX files. The debugger uses those source maps to show you meaningful file names and line numbers rather than.

In production, the bundle is minified and the source maps are typically not shipped inside the app, they're kept separately and uploaded to your crash reporting service. This is the core of production observability: the app sends a minified stack trace, the reporting service re symbolizes it using the uploaded source map, and you see the original code location.

The bundle sent to the device and the source map sent to the reporting service travel separately, and are reunited by the release tag.

Native crash reporting vs. JS error reporting.

There are two fundamentally different kinds of failures:

JS exceptions, unhandled Promise rejections, thrown errors that bubble past React's error boundaries, or explicit crashes like calling a method on undefined. These happen in JavaScript land and are catchable with tools like Sentry, Bugsnag, or Datadog. The stack trace is a JS stack trace, re symbolized from the bundle's source map.

Native crashes, segfaults, memory access violations, exceptions in Objective C or Java/Kotlin code (including third party native modules). These terminate the process immediately. iOS collects crash logs ( files) and Google Play collects Android vitals crash logs. Crash reporting SDKs install signal handlers before the crash to capture and upload the report on the next launch. The stack traces here are native stack traces, symbolicated using dSYM files on iOS or ProGuard/R8 mapping files on Android.

This distinction matters because the fix path is completely different. A JS error means a code change in your TypeScript. A native crash often means a bug in a native module, a misuse of a native API, or a third party library bug that needs a workaround or an upgrade.

Flipper, Hermes, and the modern debugger story.

Historically, React Native debugging went through Chrome DevTools over a remote WebSocket. The JS runtime switched to the Chrome V8 engine when you opened the debugger, which introduced subtle differences from the production Hermes runtime. That mismatch caused bugs that only appeared in production.

The modern approach connects the debugger directly to the Hermes engine running in the app. Expo's tooling, the React Native CLI, and Flipper all provide ways to attach to Hermes directly. This means you're debugging the actual production runtime, not a surrogate. React DevTools can also connect to inspect the component tree, view props/state, and trigger re renders.

Flipper (Meta's desktop debugging tool) adds a plugin architecture on top, network inspection, layout inspection, crash log viewing, and database browsing. It's optional: you can debug productively without it, but it's worth knowing it exists.

The Workflow (copy this).

This is the end to end procedure for taking a vague bug report to a fixed, instrumented system.

Phase 1, Reproduce and isolate.

Step 1: Reproduce the report in development.
If it's a crash: follow the exact steps from the report or the crash log. If it's a performance issue: navigate to the screen, perform the action, and observe. Don't profile yet, just confirm you can see the problem.

Step 2: Classify the problem.
Ask: does the app crash (process termination) or stutter/hang (performance)? For crashes, ask: does it crash in JS (you see a red screen in dev) or natively (the app silently terminates)? Classification dictates your next tool.

Classification is the fork in the road: it decides which instrument you reach for next.

Step 3: Add temporary logging.
In JS, console.log output appears in the Metro terminal and in the connected debugger console. For events with timing, use /. Don't over log in production (it costs CPU and memory), but in development, logs are your cheapest instrument.

Phase 2, Debug JS errors.

Step 4: Open the in app dev menu.
On a simulator: (iOS) or (Android). On a physical device: shake it. Select "Open Debugger" (exact label varies by toolchain version, verify in your current docs).

Step 5: Attach React DevTools.
Run in a terminal. The standalone DevTools window connects to your running app and shows the component tree. You can inspect props, state, and hooks without modifying code.

Step 6: Set a breakpoint or use the debugger statement.
In your source file, add on the line before the suspected problem. When the JS engine hits it, execution pauses and you can inspect local variables, walk the call stack, and step through line by line. Remove all statements before committing.

Step 7: Catch unhandled errors with an Error Boundary.
Wrap major screen subtrees in an Error Boundary component. This prevents one component's crash from taking down the whole UI and gives you a recovery path:

Phase 3, Profile JS performance.

Step 8: Enable the Performance Monitor.
From the dev menu, enable "Show Perf Monitor." You'll see two numbers: JS FPS and UI FPS. A healthy app holds both near 60 (or the device's refresh rate). If JS FPS is low and UI FPS is high, the bottleneck is your JavaScript. If both are low, the native render pipeline is struggling.

Both numbers together tell you which thread to profile, a single low reading is ambiguous on its own.

Step 9: Profile with the JS thread sampler.
In the dev menu, select "Start Profiling" (Hermes profiler). Perform the slow action. Stop profiling. The resulting profile can be loaded in Chrome DevTools (navigate to and load the file) or in the Flipper Hermes Debugger plugin. Look for:
Functions with large "self time" (they're doing expensive work themselves)
Functions with large "total time" but small "self time" (they're calling expensive children)
Unexpected repeated calls (a component re rendering far more than expected)

Step 10: Check for unnecessary re renders.
In React DevTools, enable "Highlight updates when components render." Navigate the app normally. Components that flash on every interaction even when their props haven't changed are candidates for React.memo, useMemo, or useCallback. But measure first, premature memoization adds complexity for no gain.

Phase 4, Profile native / UI thread performance.

Step 11: Use the system profiler for UI thread issues.
When UI FPS is low even though JS FPS is healthy, the native side is the bottleneck. Use:
Xcode Instruments (Time Profiler, Core Animation) for iOS
Android Studio Profiler (CPU, GPU) for Android

These tools show native stack traces and rendering timelines. Common findings: too many View layers with triggering off screen rendering, expensive shadow properties on iOS, animated values driving layout calculations on the UI thread.

Step 12: Identify native crash symbols.
For an iOS crash, open Xcode becomes Organizer becomes Crashes, or find the file in. Symbolicate it by dragging it onto Xcode with the matching dSYM present. For Android, the crash log from or Android Studio shows a Java stack trace that doesn't need symbolication (unless using NDK code with ProGuard).

Phase 5, Wire up production observability.

Step 13: Choose and install a crash/error reporting SDK.
Sentry is the most common choice in the React Native ecosystem, it handles both JS exceptions and native crashes, has first class Expo support, and manages source map uploads via its CLI. Alternatives include Bugsnag and Datadog. Verify current installation instructions in the SDK's docs; the setup changes with major RN versions.

Step 14: Initialize the SDK at the top of your app.
The SDK must be initialized before any other code runs, before your root component renders, so it can install its crash handlers:

Step 15: Upload source maps as part of your build.
This is the step most people skip and then regret. Without uploaded source maps, your production crash reports show minified code: instead of. Configure your build process to upload maps automatically:

The key: every production build gets a unique release identifier (version + build number). Source maps are tagged to that release. When a crash comes in from build 47, Sentry fetches the source map for build 47 and re symbolizes the stack trace.

Step 16: Tag releases and add user context.
Rich context makes a crash report from "TypeError at line 1" into "TypeError in checkout flow, affecting 847 users on iOS 17.4, after they tap 'Place Order' with an empty cart":

Step 17: Set up structured logging.
console.log in production is silent, it goes nowhere. Use a structured logger that can be toggled by environment and optionally forwarded to your observability backend:

Phase 6, Verify the pipeline end to end.

Step 18: Trigger a test crash and confirm it arrives in your dashboard.
Most SDKs provide a test method. Don't deploy to production to find out your observability is broken:

Check your Sentry (or equivalent) dashboard. Confirm: the event arrives, the stack trace is symbolized (not minified), and the release tag matches your current build.

Produce the Artifact.

Wire up the complete observability skeleton for a new or existing React Native app. The deliverable is a working integration that you can verify before shipping.
The logger module.

Create (adapt the path to your project structure):
The root Error Boundary.

Create:
App entry point wiring.
Profiling checklist (run this before every release candidate).

Pitfalls.

Pitfall 1: Profiling in development mode.

Development bundles include extra runtime checks (prop types validation, React's strict mode double invocations, unminified code) that make everything measurably slower than production. Never use dev mode numbers to characterize production performance. Profile on a release build, on a physical device. "It's fast in the simulator" is meaningless; simulators use your Mac's CPU and have no thermal throttling.

The fix: build a release binary locally ( or equivalent), sideload it to a physical device, and profile that.

Pitfall 2: Forgetting source map uploads.

You ship, a crash occurs, you open the dashboard, and you see. The source maps weren't uploaded. Every build is a different minified bundle, and you can't retroactively symbolize crash reports from a build whose maps you discarded.

The fix: make source map upload part of your automated build pipeline, not a manual step. Add it to your EAS Build post build hook, your CI release job, or your Fastlane lane. Treat an un uploaded build as a broken build.

Pitfall 3: Catching errors silently.

A common anti pattern: wrapping every async call in a that swallows the error and renders nothing unusual:

This feels defensive but creates an observability black hole. Errors are silently discarded; you only find out something is wrong when a user complains about stale data.

The fix: always log errors you catch, even if you don't re throw them. Use your structured logger so they reach your crash reporting service:

Pitfall 4: Over sampling in production.

Setting in production sounds like "more data = better" but on a high traffic app it can overwhelm your event quota and create noise. More events doesn't mean more signal.

The fix: start at a low sample rate (0.1, 0.2) for performance traces, keep error capture at 1.0, and increase the trace rate only when you're actively investigating a problem. Configure this per environment.

Pitfall 5: Confusing JS thread stalls with UI thread stalls.

When the app drops frames, the instinct is to look at JavaScript, that's where your code is. But if your JS FPS is healthy (near 60) and your UI FPS is low, the JS thread isn't the problem. Memoizing components and reducing re renders will do nothing.

The fix: always check the Perf Monitor first and note which thread is suffering before opening a profiler. UI thread problems require Instruments (iOS) or Android Studio Profiler, not the Hermes JS profiler.

Pitfall 6: Missing error context in production reports.

A crash report with only a stack trace tells you what broke. It doesn't tell you what the user was doing, what data the app had loaded, or what sequence of actions led there. Without context, you're guessing.

The fix: use breadcrumbs systematically. Log meaningful user actions, screen transitions, and key API responses (not their full payloads, just enough to understand state) as breadcrumbs before they happen. When a crash comes in, you get a trail of the last N events that led to it.

Pitfall 7: Shipping debugger statements.

Leaving in production code doesn't cause a visible crash, but it can pause execution in unexpected ways when developer tools happen to be attached, or simply sits as dead weight in the bundle.

The fix: configure your linter to flag debugger statements. In an ESLint setup, the rule is usually included in recommended configs. Make it an error, not a warning.

Terms Used.

JS thread, The thread where your JavaScript and React rendering logic executes. Kept separate from the UI thread by the React Native architecture.

UI thread (main thread), The OS managed thread responsible for drawing frames to the screen. If it's blocked for more than 16ms (at 60fps), the app drops a frame.

Jank, Visible frame drops or stuttering caused by either thread failing to complete its work within the frame budget.

Frame budget, The time available to complete all work for one frame before the display refreshes. At 60fps, this is approximately 16ms.

Hermes, Meta's JavaScript engine, the production runtime for React Native apps. Optimized for mobile: fast startup, low memory, bytecode pre compilation.

Metro, The JavaScript bundler that serves your app's code during development. Transforms JSX/TypeScript, resolves imports, and generates source maps.

Source map, A file that maps positions in a minified/compiled output file back to lines and columns in the original source. Enables readable stack traces from minified production code.

Symbolication, The process of converting a stack trace with addresses or minified names into human readable function names and source locations, using a source map or debug symbols.

dSYM, "Debug Symbol" file produced by an iOS build. Contains the symbol table for native crash symbolication. Must be archived alongside each App Store submission.

ProGuard / R8, Android build tools that minify and obfuscate Java/Kotlin bytecode. The mapping file they produce is used for native crash symbolication on Android.

Crash reporting SDK, A library (Sentry, Bugsnag, Datadog, Firebase Crashlytics, etc.) that installs signal handlers and JS error listeners, captures crash reports, and uploads them (with context) to a cloud dashboard.

Error Boundary, A React class component that implements componentDidCatch and getDerivedStateFromError, acting as a try/catch for the render tree beneath it.

Breadcrumb, In crash reporting, a structured log entry recording a user action or system event that occurred before a crash. Breadcrumbs form a trail of context around the failure.

DSN (Data Source Name), The connection string provided by your crash reporting service that tells the SDK where to send events. Treat it as a semi secret: it's safe to ship in the app but don't publish it openly.

Perf Monitor, The in app overlay in development mode that shows real time JS FPS and UI FPS.

Hermes profiler, A CPU sampler built into the Hermes engine. Records which JS functions are running and for how long, exported as a file compatible with Chrome DevTools.

Release identifier, A combination of version number and build number (e.g., ) used to associate source maps and dSYMs with a specific binary. Every production build must have a unique one.

Sampling rate, In tracing/profiling, the fraction of events or transactions that are actually captured (0.0 to 1.0). Used to control data volume and cost in production.

Going Deeper.

Now that you can observe and diagnose your app in production, the capstone lesson builds on this foundation in both directions: Lesson 10 (Build, Release Pipeline, and App Architecture Ownership) walks through how your debug symbols, source maps, and release identifiers are produced during the build pipeline, how they're archived for symbolication, and how a release train (CI becomes TestFlight/Internal Track becomes staged rollout becomes production) preserves the ability to hot fix quickly when production observability surfaces a critical crash.

Dig deeper on the tools themselves:
Sentry React Native docs, Cover native crash integration, Expo EAS setup, and the source map upload workflow in detail. Start here for the most current integration guide.
React DevTools Profiler, The "Flamegraph" and "Ranked" tabs in the DevTools Profiler show component render timing; worth a focused study session separate from the Hermes profiler.
Xcode Instruments, Time Profiler and Core Animation, Apple's guides walk through reading flame charts and identifying Core Animation overdraw. The "Rendering" instrument is particularly useful for diagnosing UI thread jank on iOS.
Android Systrace / Perfetto, The Android profiling story has evolved toward Perfetto as the unified trace format. Android Studio's profiler surfaces it; the Perfetto web UI allows deep trace analysis.
"Reanimated Worklet Profiling", After Lesson 7's gesture/animation work, you may want to profile worklet execution specifically. The Reanimated docs describe how to measure worklet frame time.

The connective tissue to Lesson 10: every source map upload, every dSYM archive, and every release tag you've set up in this lesson feeds directly into the build pipeline. A release that isn't associated with its symbols isn't a release you can debug, which means the build pipeline and the observability pipeline must be designed together, not bolted on separately.


Part 14. Build Release Pipeline And App Architecture Ownership.

Build, Release Pipeline, and App Architecture Ownership.
You own the whole machine now: turning a working React Native app into a repeatable, two store release operation, signing, CI builds, store submission, staged rollouts, OTA hot fixes, and the architecture decisions that hold it all together.

Tier: Master Lesson handle: Produce a written, reproducible release runbook that takes a commit to both stores, environments/secrets, signing, automated build, submission, staged rollout, and an OTA update path for JS only fixes, and dry run it through at least one full build and submit cycle.

Intuition.

Think of a commercial airline flight. The passengers only see the cabin, the app your users download and tap. But behind that experience is an enormous ground operation: maintenance crews certifying the aircraft (signing), a tower coordinating take off slots (the stores), a dispatcher routing fuel and crew (CI/CD), and a procedure for returning to the gate with minimal disruption when something goes wrong (OTA updates and staged rollouts).

A solo developer who "just ships from their laptop" is the equivalent of a pilot who also fuels the jet, files the flight plan by hand, and fixes the engine themselves the morning of departure. That works exactly once. As the app grows, second developer, second platform, second store, second geography, the informal process breaks in ways that are both embarrassing and expensive.

This rung is about building the ground operation so the aircraft can fly reliably without any single person in the loop. By the end you will have a written, executable runbook: a living document that any engineer on your team can follow to produce a signed binary, submit it to both stores, roll it out incrementally, and hot fix a JS bug without waiting for the next store review cycle.

What's Actually Happening.

The two track release model.

React Native apps have two release tracks that behave completely differently:

Native binary track, compiled iOS and Android / files, signed with platform credentials, submitted through App Store Connect and Google Play Console, reviewed by store teams, and distributed to users over hours to days. You cannot change native code, assets bundled at build time, or permissions without going through this track.

JavaScript bundle track (OTA), the JS bundle that runs inside the already installed native shell. Because the native shell is already on the user's device, you can push a new JS bundle directly, and the app loads it on next launch. No store review. Updates can reach users within minutes. The boundary of what is allowed is set by store policy (which you must verify against current docs), but the general rule is: JS only logic, UI changes, and non native module fixes are fair game; adding new native permissions or native code requires a binary release.

Both tracks require distinct tooling, credentials, and mental models. Confusing them is the single most common architectural mistake at this level.

The same bug fix takes a completely different path depending on whether it crosses the native boundary.

Signing: what it is and why it cannot be skipped.

Every binary that runs on iOS or Android must be cryptographically signed. The signature tells the OS and the store that the binary came from a known author and has not been tampered with since signing. The credentials involved are:

iOS:
Apple Developer Program membership, a paid annual subscription; verify current pricing on developer.apple.com.
Certificates, a file (private key + certificate pair) that proves you are the signing identity. There are two kinds: development (for running on real devices during development) and distribution (for TestFlight and App Store).
Provisioning profiles, XML files that bind a certificate to a bundle ID and, for development profiles, a specific set of device UDIDs. Distribution profiles are broader. Profiles expire and must be rotated.
App Store Connect API key, a JSON or file that lets automation (Fastlane, EAS, Xcode Cloud) authenticate to App Store Connect without a human Apple ID login.

Android:
Keystore file, a Java KeyStore ( or ) containing your signing key. This is generated once and must be kept forever. If you lose it, you cannot update your app on Google Play, you would have to publish a new app with a new package name and lose all your existing users.
Key alias, store password, key password, three strings that unlock the keystore; all three must be in your secrets store.
Google Play Service Account JSON, a service account with the right IAM permissions to upload APKs/AABs and manage releases via the Play Developer API.

Treat all of the above like passwords. They go in a secrets manager (GitHub Actions Secrets, Doppler, AWS Secrets Manager, 1Password Secrets Automation, pick one), never in source control.

Build profiles and environments.

Most apps need at least three environments: development, staging/preview, and production. Each environment needs its own:
API base URL
Feature flag configuration
Analytics/crash reporting keys (so you don't pollute production dashboards with test data)
Sometimes: a separate bundle ID or package name (so you can install staging and production side by side on the same device)

Expo's app.config.js (dynamic config), EAS Build's eas.json build profiles, and environment variable injection at build time are the standard mechanism for this in the managed and bare workflows. In a bare project you can also use a combination of files and a tool like or. The key insight is that these values must be baked into the binary at build time for anything the native layer needs (like bundle ID, deep link schemes, or native SDK keys). JS layer values can be swapped via OTA if needed.

The CI/CD pipeline as the single source of truth for builds.

Once a project has more than one developer, local machine builds are a liability:
"Works on my machine" signing failures.
Inconsistent Node, Java, or Ruby versions producing subtly different binaries.
Secrets stored on developer laptops rather than in a controlled vault.

The answer is to make CI the only place that produces release artifacts. Local builds are fine for development, but the binary that goes to the store is always produced by CI on a clean environment, from a tagged commit, with credentials pulled from a secrets manager at build time.

Popular CI options for React Native:
EAS Build (Expo Application Services), managed build infrastructure that handles simulators, real device builds, and signing in the cloud. Works with both Expo managed and bare projects. Verify current pricing and limits at expo.dev.
GitHub Actions + Fastlane, self orchestrated but extremely flexible. You write the pipeline YAML; Fastlane lanes handle signing (via match for iOS) and Play Store upload.
Bitrise, CircleCI, or Codemagic, hosted CI platforms with React Native templates. Codemagic in particular has strong React Native / Expo support built in.

The choice between managed (EAS) and self hosted CI is the same Expo vs bare decision you made on rung 6, now applied to the build layer.

Versioning: the two number system.

Every release involves two version numbers that serve different audiences:
User visible version (version in app.json, CFBundleShortVersionString on iOS, versionName on Android): the human readable string shown in the stores and in Settings. Convention is semantic versioning.
Build number (buildNumber on iOS, versionCode on Android): a monotonically increasing integer. The stores reject any upload whose build number is not strictly greater than the last accepted upload. This number is invisible to users but must never go backward.

A common automation pattern: store the build number in your CI environment, auto increment it on every build, and commit it back (or store it in EAS's remote build numbering service). Never manage this by hand across two developers, collisions cause rejected uploads.

Store submission mechanics.

iOS / App Store:
Archive and export a signed via Xcode or EAS Build.
Upload to App Store Connect via Transporter, or the App Store Connect API (the latter is preferred for automation).
The build appears in App Store Connect after processing (minutes to an hour).
Submit for review. Apple's review process is qualitative, timelines vary. Checking the current typical review time at developer.apple.com before planning a release is wise.
After approval, choose manual or phased release. Phased release rolls the build out to a percentage of users over roughly a week; you can pause or halt it if a critical bug surfaces.

Android / Google Play:
Build a signed (Android App Bundle, Google's preferred format over because it enables per device optimization).
Upload to Google Play Console, or automate via the Play Developer API (Fastlane's supply lane or the GitHub Action).
Assign to a track: internal testing (fast, no review), closed testing (alpha), open testing (beta), or production.
Production releases can use a staged rollout: start at a small percentage, monitor crash rate and ANR rate in Play Console's Android Vitals, then increase or halt.

OTA updates: the fast lane.

The dominant OTA solution in the React Native ecosystem is Expo Updates (formerly delivered via the library), which can point at either Expo's EAS Update service or a self hosted updates server. The alternative for non Expo projects is CodePush (App Center), though you should verify the current support status of CodePush before committing to it, as Microsoft's roadmap has shifted.

OTA works like this:
You run (or equivalent).
EAS bundles the JS and assets, signs the bundle manifest, and stores it on its CDN.
On next launch, the app's native module checks the update endpoint.
If a compatible update is available (same runtime version / native binary version), it downloads and applies it on the following launch.
If the update crashes on launch, automatically rolls back to the previous bundle.

The "runtime version" (or runtimeVersion in Expo, binaryVersion in CodePush) is the linchpin. It ties a JS bundle to the native binary it was built against. You must increment the runtime version whenever you ship a native change. Mismatching, sending a bundle that expects a native module that is not present, causes crashes.

The store never sees this exchange, it happens entirely between the device and EAS's CDN.

What OTA can fix: JS logic bugs, UI layout problems, text copy, feature flags, non native module library updates.

What OTA cannot fix (verify with current store policies): changes that require new native permissions, new native modules, changes to the splash screen or icon baked into the native binary, anything the stores classify as delivering materially new functionality outside review.

The Workflow (Copy This).

This is your release runbook skeleton. Adapt it to your stack (EAS + GitHub Actions shown as the reference implementation), then commit it to your repo as.

Phase 0: Pre requisites (one time setup, not per release).

0.1, Apple credentials

0.2, Android credentials

0.3, EAS project setup (if using EAS)

0.4, eas.json build profiles

Phase 1: Pre release checklist (every release).

Phase 2: Tag the release.

Tagging triggers your CI pipeline (see Phase 3). The tag name becomes the human readable release identifier everywhere in your dashboards.

Phase 3: CI build pipeline (GitHub Actions example).

Create:

Key design decisions in this pipeline:
is mandatory for CI. Any interactive prompt breaks the run.
in picks up the most recent successful build for the project, no artifact path juggling.
Build and submit are separate jobs so a build failure doesn't run a partial submit.
Secrets are injected from GitHub Actions Secrets, never hardcoded.

Phase 4: Staged rollout.

iOS phased release:
In App Store Connect, after approval, choose "Phased Release" before clicking "Release This Version."
The store automatically increases the rollout percentage daily over about a week.
You can pause phased release at any time if crash rates spike.
Once you select "Release to All Users," it is irreversible for that build.

Android staged rollout:
In Play Console, under the production track, choose "Create new release" and set a rollout percentage (e.g., 10%).
Monitor Android Vitals: crash rate, ANR rate, rating changes.
Increase rollout manually via the console or via the Play Developer API.
You can halt a rollout; users who already received the update keep it, but no new users get it.

A rollout is a single build in exactly one state at a time, you cannot be both "increasing" and "halted."

Target metrics before full rollout:
Crash free sessions above your baseline (typically 99.5% for stable apps; adjust for your category).
No new crash signatures in the top 10 crashes report.
No regression in key funnels (login, purchase, onboarding) in your analytics.

Phase 5: OTA update (JS only hot fix path).

Use this when a bug is confirmed to be JS only and does not require a new native binary.

The update is live within minutes. Users get it on their next app launch (or on a background fetch, depending on your configuration, see UpdatesMode in the Expo docs for options like checking on launch vs. in the background).

Confirm the update is healthy:

Check your error reporting dashboard (Sentry, Bugsnag, set up on rung 9) for crash rate after the rollout. If crashes increase, roll back:

Produce the Artifact.

Commit the following file to your repository. This is your living release runbook, update it as your tooling evolves.

(skeleton, fill in your specifics):

Pitfalls.

Pitfall 1: Losing the Android keystore.

Symptom: You regenerate or overwrite the keystore because the original was on someone's old laptop. You upload a new build to Google Play. It is rejected because the signing certificate does not match the existing app.

Fix: You cannot recover. Google Play will not accept a differently signed APK for an existing package name. You must publish a new app. Prevention is the only option: back up the file and its passwords to at least two separate secure locations before the first production upload. Treat it like the master key to your company's data, because that is effectively what it is.

Pitfall 2: OTA update crosses the native boundary.

Symptom: You push an OTA update that uses a new native module you added in the last binary release. Users who did not yet receive the binary update (because you are mid rollout) get the OTA and crash on launch.

Fix: Always complete the binary rollout to 100% before pushing an OTA update that depends on any native change. Alternatively, use the runtimeVersion field to ensure bundles are only delivered to compatible native shells, this is the architectural guardrail, not just a convention.

Pitfall 3: Build numbers collide.

Symptom: Two developers build locally and both submit build number 42. App Store Connect or Play Console rejects one of them.

Fix: Never build release artifacts locally. Use CI as the single source of builds. Use in eas.json (EAS tracks the highest known build number server side) or derive build numbers from a CI run counter that is guaranteed to be unique.

Pitfall 4: Secrets in source control.

Symptom: The file, keystore, or service account JSON gets committed to the repo. A developer's fork, a public CI log, or a git history search exposes it.

Fix: Add, and to immediately at project creation. Use or a pre commit hook to scan for high entropy strings. Rotate any credential that has touched a commit, even briefly.

Pitfall 5: Skipping staged rollout.

Symptom: You release to 100% of users immediately. A crash introduced by a race condition under specific device conditions, only reproduced under production load, affects everyone at once. Your Sentry dashboard lights up.

Fix: Default to phased release on both platforms for every non trivial release. The cost of waiting an extra day to reach 100% is almost always lower than the cost of a bad experience for your full user base. If you are shipping a critical hotfix that you have already validated, a full rollout is appropriate, but that should be a conscious decision, not the default.

Pitfall 6: No CHANGELOG or release notes.

Symptom: A regression appears. You try to bisect the release history but have no record of what changed between versions. You also have App Store review notes that are empty or copy pasted from last time, which can attract reviewer scrutiny.

Fix: Make CHANGELOG entries part of the pull request template, not an afterthought. Keep CHANGELOG.md in standard format (e.g., Keep a Changelog: keepachangelog.com). Feed it into your store release notes, the stores surface this to users, and reviewers read it.

Pitfall 7: Treating environment config as deployment config.

Symptom: The staging build calls the production API because someone forgot to swap an environment variable. Or, worse, the production build calls staging.

Fix: Use build profiles with environment variables baked in at build time (eas.json env block, or your CI's environment injection). Never rely on a developer remembering to set a variable. The CI configuration is the contract, not a person's memory.

Pitfall 8: Not testing the full pipeline before the first real release.

Symptom: Your first release attempt reveals that your provisioning profile is expired, or that your Play service account does not have the right permissions, or that your CI runner does not have Java installed at the right version. You discover these on the day you want to launch.

Fix: Do a dry run release to the internal testing track (Apple TestFlight internal group, Google Play internal testing track) at least two weeks before your intended launch. This runs the entire pipeline, signing, building, submitting, but with an audience of one (you). It surfaces credential, configuration, and pipeline issues in a low stakes window.

Terms Used.

(Android App Bundle), Google's preferred upload format. Google Play processes it server side to produce optimized APKs per device configuration., iOS App Archive; the signed binary submitted to App Store Connect., A PKCSnumber 12 file containing an iOS signing certificate and its private key, password protected., A PEM format private key file used to authenticate to App Store Connect APIs. Cannot be re downloaded after initial creation.

App Store Connect API key, A service account credential for automating App Store submissions without a human Apple ID.

Build number / versionCode, A monotonically increasing integer that the stores use to distinguish successive uploads. Never reuse or decrease.

CodePush, Microsoft App Center's OTA update service for React Native. Verify current support status before adopting.

Distribution certificate, The iOS cryptographic credential used to sign binaries for TestFlight and App Store distribution.

EAS Build, Expo's hosted build infrastructure for producing signed iOS and Android binaries.

EAS Submit, Expo's CLI tool for uploading completed builds to App Store Connect and Google Play.

EAS Update, Expo's OTA update service; pushes new JS bundles to installed apps without going through the stores.

Fastlane, An open source Ruby automation tool for iOS and Android release pipelines; commonly paired with GitHub Actions or other CI runners.

Google Play Service Account, A GCP IAM service account that authenticates CI tools to the Play Developer API.

Keystore, An Android signing credential file ( / ) containing your signing key. Must be retained forever for the life of the app.

OTA (Over the Air) update, A mechanism for delivering a new JS bundle to an already installed app without a store binary release.

Phased release, A store level feature that delivers a new binary to a growing percentage of your user base over time, allowing you to catch regressions early.

Provisioning profile, An Apple issued file that binds a bundle ID, a signing certificate, and (for development) specific device UDIDs. Required for all iOS builds.

Runtime version, A field (runtimeVersion in Expo) that ties an OTA JS bundle to a specific compatible native binary. Prevents mismatched updates from being applied.

Staged rollout, A release strategy that starts delivery at a low percentage of users and increases over time based on quality signals. Available on both App Store (phased release) and Google Play.

versionCode, Android's integer build identifier; must increment with every upload to the Play Store.

Going Deeper.

You have now closed the loop on the full React Native stack, from the rendering model on rung 1 to the release machine on rung 10. The natural next directions are:

Deepen the pipeline:
Read the EAS Build documentation end to end, especially the sections on custom build images and eas.json schema, the defaults are sensible but production configs often need overrides.
Study Fastlane's match action, which solves iOS certificate management for teams by storing credentials encrypted in a private git repository. It is an alternative to EAS Credentials for teams not on Expo.
Read the Google Play Developer API documentation if you want programmatic control over track promotion, rollout percentages, and release notes in CI.

Deepen observability (bridges back to rung 9):
Wire your staged rollout monitoring to automated alerts: if crash free rate drops below threshold, auto halt the rollout via the Play Developer API and page the on call engineer. This is the mature version of the manual monitoring described here.

Architecture at scale:
As the team grows, read about monorepo strategies for React Native (Nx, Turborepo), they change how CI is scoped (per app vs. per package affected builds) without changing the release fundamentals you learned here.
Study App Clips (iOS) and Instant Apps (Android) if your product needs zero install entry points, they require separate provisioning and build targets layered on top of everything you built in this lesson.

The bridge: You have now built the full release machine. From here, the work is not learning new rungs, it is operating at scale, iterating on the feedback loops from production, and making the architectural calls that let the machine run without you in the room. That is what senior mobile engineering looks like.

This lesson is part of the React Native, Cross Platform Mobile curriculum. Rung 10 of 10.


Part 15. Debug.

React Native, Cross Platform Mobile: Debugging at Staff Level.
A playbook for a runtime that fails in two threads, two operating systems, and two build layers, how to localize the fault fast, corner the classic nightmares, and know when to stop root causing and stabilize.

Web debugging assumes one runtime you can inspect. React Native breaks that assumption three ways at once. Your bug lives on the JS thread or the UI thread, on iOS or Android or both, and in your JavaScript or the native layer beneath it, and the naive instinct is to debug all of that as if it were one thing. It isn't. Staff level debugging here is mostly the discipline of locating which boundary the fault sits on before spending a single minute inside it. Get the boundary wrong and every subsequent move is wasted: you will read a healthy JS flamechart while the UI thread burns, or hunt a "React bug" that is really a native crash your JS logs never reached.

How this layer fails.

The characteristic failure modes of React Native are not generic app bugs, they are artifacts of the platform's specific seams:
Thread boundary jank. The screen stutters not because any code is slow but because the wrong thread is doing the work, an animation driven from the JS thread that a data fetch then blocks, or an image decoding synchronously on the UI thread. The symptom (dropped frames) is on one thread; the cause is on the other.
Bridge / boundary cost failures. High frequency communication across the JS and native boundary, chatty native module calls, per frame updates routed through JS, produces death by a thousand crossings. On the legacy bridge this was serialization cost; even with JSI/TurboModules, a badly placed boundary still shows up as latency that no single function explains.
Platform divergence bugs. It works perfectly on iOS and is broken on Android (or vice versa) because a permission flow, keyboard behavior, back gesture, or default style differs by OS. The bug is real but only exists on one branch of Platform.select.
Native crashes below the JS floor. The app dies with no JS error because the crash happened in native code, a null in a native module, a missing native dependency, a bad main thread call. Your console.log never ran; the JS debugger has nothing to attach to.
Worklet context violations. Code meant to run in a Reanimated worklet closes over mutable JS state or calls an unavailable API, failing in ways that don't look like ordinary exceptions because they happen in the restricted UI thread runtime (rung 7).
List virtualization pathologies. Blank cells while scrolling fast, jumpy scroll position, or memory blowups, all from virtualization assumptions (unstable keys, unknown item heights, heavy items) rather than from any single broken line (rung 5).
Build layer lies. The code you're running isn't the code you edited: a stale Metro bundle, a cached transform, or an OTA update that shipped a JS bundle mismatched to the native binary in the field.
New Architecture interop faults. A third party library that hasn't adopted Fabric/TurboModules misbehaves under the new architecture in ways that present as inexplicable rendering or module errors (rung 8).

The triage sequence, the first fifteen minutes.

The order is not arbitrary. Each step is cheaper than the next and eliminates a whole class of cause, so doing them out of order means paying for expensive investigation of a cheap problem.
Establish which thread and which platform, first, before any deep tool. Ask two questions: does it happen on both iOS and Android, and is the symptom about smoothness (UI thread) or correctness/logic (usually JS thread)? A both platforms logic bug and an Android only jank bug are different investigations; you must not start tooling until you know which one you have. This single classification saves more time than any profiler.
Rule out the build layer. Before you believe the runtime, confirm you are running the code you think you are. A clean Metro start / cache reset costs a minute and eliminates the "impossible" bugs that are really a stale bundle. In production, confirm which JS bundle the affected users are actually running versus which native binary, an OTA mismatch masquerades as a code bug.
Read the right log for the layer. If it's a crash or blank screen, read the native log ( on Android, the device console / Instruments on iOS), because a native crash produces no JS error and your JS logs never ran. If it's a logic bug, go to the JS console and React Native DevTools. Reading the wrong log first is the most common wasted first move.
Reproduce with a lever you control. Find the smallest reliable trigger, then make it worse on purpose, a bigger list, a slower network, an artificially busy JS thread. Amplifying the symptom both confirms your hypothesis about the layer and makes the eventual measurement legible.
Only now, open the deep instrument for that layer, the React DevTools Profiler for re render jank, a native trace for animation/frame jank, Sentry for field only crashes. By this point you know which one, and you are measuring rather than guessing.

Localizing the fault, cutting the search space in half.

The whole game is bisection, but the axes you bisect on are React Native specific:
Bisect by thread. Deliberately load the JS thread (a busy loop) and watch whether the symptom changes. If jank worsens when JS is busy, the work is on the JS thread; if it stays smooth, the work is off thread (native/worklet). One experiment halves the search space between two runtimes.
Bisect by platform. Run both OSes side by side. A bug on exactly one is a platform divergence bug and immediately narrows the search to Platform specific code, native config, or an OS behavior, you can ignore all shared logic. A bug on both points at your cross platform JS or a library common to both.
Bisect by layer with the native log. Presence or absence of a JS error is itself a bisection: a native crash with no JS error puts you below the JS floor and eliminates your entire component tree as the direct cause.
Bisect the component tree by subtraction. For render/layout bugs, comment out or stub half the subtree and see if the symptom survives. Virtualized list bugs especially yield to this: replace the item component with a trivial fixed box; if jank vanishes, the cost is in the item, not the list.
Bisect by build. For "it broke and I didn't change anything," bisect across releases/bundles. Because OTA lets JS and native version independently, isolate whether the regression rode in on a JS bundle or a native binary, they have different fixes and different blast radii.
Bisect the boundary. For suspected bridge/native module cost, remove the crossing (mock the native call, batch it, or move it off the hot path) and measure. If latency collapses, the boundary was the cost.

The hard bugs.

The it's smooth on my machine animation drop (heisenbug across threads). A gesture animation is buttery in dev and janky for users. The trap is that the JS profiler shows nothing wrong. A staff engineer corners it by reproducing the load condition, not the animation: run a native UI thread trace while artificially pegging the JS thread. Either the animation stays smooth (proving the worklet is truly off thread and the jank is elsewhere) or it drops (proving animation work is leaking onto the JS thread and must be moved into a worklet, rung 7). The bug hides until you recreate the busy JS reality of a real device doing real work.

The production only native crash you can't reproduce. Crash free rate dips after a release; it never happens on your devices. You corner it in Sentry, not the simulator: group the crashes by tag and find the shared condition, one OS version, one locale, one low end device class. The native stack, if you set up symbolication in advance, names the frame. The nightmare version is when symbolication wasn't configured and the stack is unreadable, which is why the fix is upstream, in setup, not in debugging.

The stale bundle phantom (build layer heisenbug). Behavior contradicts the source; edits seem to have no effect or the reverse effect. Engineers burn hours debugging logic that is provably correct. The staff reflex is to distrust the bundle before the logic: clean Metro cache, rebuild, confirm the running bundle is current. In production the same bug wears an OTA mask, users on a JS bundle mismatched to their native binary, and is cornered by comparing bundle id to binary version in your crash tags.

The virtualized list re render storm. A FlatList scrolls fine at ten items and dies at ten thousand, or shows blank cells on fast flings. The cause is almost never a slow function; it's structural, unstable keyExtractor, inline closures/objects defeating React.memo, or unknown item heights forcing constant layout estimation. Corner it with the React DevTools Profiler (record one fling, look for items re rendering whose data didn't change) and confirm the referential culprit with. The fix is stable keys, memoized items, and known layout, not micro optimizing the render body (rung 5).

The worklet that fails silently (New Architecture / restricted context bug). A Reanimated worklet or a new architecture native interaction misbehaves without a normal exception because it runs in a restricted runtime that can't close over mutable JS state or call arbitrary APIs. A staff engineer corners it by shrinking the worklet to the minimum that reproduces, checking every value it captures for whether it legally crosses into the UI thread context, and consulting whether the third party library in play has actually adopted the new architecture (rung 8). The bug is a boundary contract violation, not a logic error.

False trails.

These are the symptoms that reliably send people at the wrong cause, know them cold:
"The JS profiler is clean, so performance is fine." False when the symptom is smoothness. A clean JS flamechart during animation jank means the cost is on the UI thread, which that tool can't see. The clean profile is not exoneration, it's a redirect to the native trace.
"There's no JS error, so my code is fine." A native crash produces no JS error. Absence of a red screen points people away from the real (native) cause. Read the native log before concluding the JS is innocent.
"It works in dev, so it'll work in prod." Dev runs a different bundle, sometimes a different JS engine host, with dev only checks and different timing. "Works in dev" predicts almost nothing about Hermes on device release behavior. Test against a release like Hermes build before trusting it.
"It's broken on Android, so it's an Android bug." Often it's your code making an iOS shaped assumption (a style default, a permission timing, a keyboard behavior). The platform difference is real; the fault is usually in your cross platform handling, not the OS.
"Memoization is there, so re renders are handled." A React.memo fed a fresh inline object every render does nothing. The presence of memo code lulls people into ruling out re renders, which is exactly where the list jank lives. Verify with the profiler; don't trust the code's intent.
"The crash spiked, so my last commit caused it." With OTA and staged rollouts, a spike can come from a JS bundle or a native binary rolling out on its own schedule, or from a device population that only just updated their OS. Correlate to the actual release axis before blaming your diff.

When to stop debugging.

Root causing is a luxury that a live incident does not always afford. The staff judgment is knowing when to switch from understand it to stop the bleeding, and how to do that without destroying the evidence you'll need afterward.

Mitigate/rollback first when: users are actively crashing or blocked and you have a faster path to safety than to understanding. The fastest lever in React Native is often the OTA JS rollback, reverting the JS bundle to the last known good without a store review cycle, which is precisely why rung 10 insists you know your safe update path before you need it. If the regression is in the native binary, a staged rollout can be halted so the blast radius stops growing while you investigate. In both cases you stabilize the population first and root cause on your own clock.

But preserve evidence while you stabilize. The failure mode is rolling back and losing all ability to diagnose. Before you revert: note the exact bundle id and binary version that were failing, capture the Sentry issue and its tag distribution (which OS/device/locale), and export or screenshot any trace you already have. Because your crash reporter tags every event by release, a rollback doesn't erase history, the failing release's events remain queryable, but only if you recorded which release it was before you moved on. A staff engineer treats the rollback and the evidence capture as a single move, never as "fix now, figure out later" with nothing written down.

Stop root causing entirely when the cost of continued investigation exceeds the cost of the bug: an intermittent, low severity issue on a tiny device population, already mitigated, where the next hour of debugging is worth less than the hour spent elsewhere. Log it, tag it, set a threshold that would reopen it, and move on. Knowing that line, and defending it, is itself the staff skill.

See also.
Tools, the instrument panel these moves depend on
Concepts ladder, the conceptual rungs (thread model, lists, Reanimated, new architecture) referenced throughout
L05: lists and rendering performance, the re render storm bug in depth
L09: debugging, profiling & production observability, the production side, fully worked
Sentry, production crash and error reporting
Debugging, the general debugging discipline behind these platform specific moves
Profiling & benchmarking, measuring rather than guessing


Part 16. Tools.

React Native, Cross Platform Mobile: Tools.
The staff engineer's instrument panel for a runtime split across two threads and two operating systems, what each instrument reads, when to reach for it, and what it will never show you.

The thing that makes React Native tooling hard is the same thing that makes the platform hard: you are always debugging two runtimes at once. A JavaScript engine (Hermes, usually) runs your product logic on the JS thread; a native layer renders real widgets on the UI thread; and both of those exist twice, once per OS. Almost every tool below lives on exactly one side of one of those boundaries. The staff move is not memorizing tools, it is knowing, for a given symptom, which boundary you are standing on, and picking the instrument that reads that side. Reach for a JS thread profiler to explain a dropped animation frame and you will stare at a flamechart that looks perfectly healthy while the app stutters, because the stutter lives on the UI thread where that instrument cannot see.

The toolbox at a glance.

Core tools, deeply.

React Native DevTools (the Hermes debugger).

What it is. The modern in app JS debugger that attaches to the Hermes runtime over the debugger protocol, breakpoints, the console, a component inspector, and stepping through your actual JavaScript as it runs on the device or simulator. It replaced the old "Debug JS Remotely" flow that used to run your JS inside desktop Chrome (a lie that changed timing and hid Hermes specific bugs).

How a staff engineer actually uses it. Not for console.log archaeology. The tutorial usage is "set a breakpoint, look at a value." The staff usage is interrogating state transitions you can't reason about statically: pausing on the exact commit where a navigator param arrives malformed, or watching a React Query cache entry mutate to confirm whether the stale render is a cache problem or a component problem. You use conditional breakpoints to catch the one render in a thousand that misbehaves, rather than stepping through the 999 healthy ones.

Power move. Attach the debugger to a release like build running Hermes, not just your dev build. Timing, inlining, and error behavior differ between the Chrome hosted JS of old and on device Hermes; debugging against the engine you actually ship kills an entire class of "works in dev, breaks in prod" ghosts before they reach users.

Blind spot. It sees only the JS thread. A janky animation driven by a Reanimated worklet runs on the UI thread and is invisible here, the JS call stack can be idle while the screen stutters. It also cannot show you native crashes that happen before or below the JS runtime.

React DevTools Profiler.

What it is. A flamechart of your React commit tree: which components rendered in a given interaction, how long each took, and (with the right settings) what triggered the render.

How a staff engineer actually uses it. You record a specific interaction, one scroll fling, one tab switch, not "the app." Then you read the chart for the shape that means wasted work: a whole subtree lighting up on every keystroke, or list items re rendering when only one item's data changed. The number you care about is not absolute render time but how many components rendered that had no business rendering. This is the primary instrument for rung 5 (lists and rendering performance): it turns "the list feels janky" into "the ListItem memo is broken because renderItem is a new closure every parent render."

Power move. Turn on "record why each component rendered" and correlate a suspicious re render directly to a prop that changed identity but not value. That single setting collapses hours of guessing into a pointed fix, and it is what makes often unnecessary.

Blind spot. It measures React's work, not the native render or the bridge. A screen can profile clean in React and still stutter because the native view hierarchy is too deep, or because an image is decoding on the UI thread. It also tells you that something re rendered, not whether that re render was actually cheap enough to ignore, you still need judgment about which waste matters.

What it is. A development only instrumentation library that patches React to log, at runtime, the exact reason a tracked component re rendered, naming the prop or state whose reference changed.

How a staff engineer actually uses it. Surgically and temporarily. You do not leave it on. You turn it on around one component you already suspect, watch it print "props.style changed: same value, different reference," and confirm the referential equality hypothesis before you touch code. It is a hypothesis confirmer, not an explorer.

Power move. Point it at a memoized list item component to prove whether your React.memo is doing nothing because a parent hands it a fresh inline object every render, the single most common reason a "memoized" list is still slow (rung 5).

Blind spot. It only explains re renders. It is silent on everything that isn't a React render: native performance, animation smoothness, async timing, network. And because it hooks render, leaving it enabled distorts the very timings you might be measuring.

Xcode Instruments (and Android Studio Profiler / Perfetto).

What it is. The native side profilers. Instruments (iOS) and Android Studio's profiler / Perfetto / the GPU rendering tools (Android) trace the UI thread and native runtime: CPU time, allocations, frame timing, layout and draw passes, and real native call stacks.

How a staff engineer actually uses it. This is where you go when the JS profiler says everything is fine but the app still misses frames, because the cost is on the native side. You capture a trace during the stutter and look for frames that blow the 16ms budget, then read what consumed them: an oversized image decoding synchronously, a shadow being rasterized, a native view tree too deep to lay out in budget. On rung 7 (Reanimated), this is the only instrument that can prove an animation is actually running on the UI thread and holding 60fps under JS load, because that smoothness is a property of a thread the JS tools can't see.

Power move. Run a UI thread trace while artificially loading the JS thread (a deliberate busy loop). If the animation stays smooth in the native trace while JS is pegged, you have proven your worklets are truly off thread, the exact evidence rung 7 asks for, and something no JS tool can give you.

Blind spot. These tools are largely blind to your JavaScript's meaning. They show you native stacks and time, but they won't tell you that the expensive re render originated from a bad React dependency array. And they are strictly per platform: an Instruments trace tells you nothing about the Android build.

Sentry (production crash + error + performance reporting).

What it is. A production observability service that captures JS errors, native crashes, and performance traces from real devices and, critically, symbolicates them against uploaded source maps (for JS) and dSYMs / mapping files (for native), turning an unreadable minified or native stack into a real one.

How a staff engineer actually uses it. As the primary sensor for everything you cannot reproduce, which in mobile is most things, a specific OS version, a device with an odd locale, a network that fails halfway. You triage by release, watching a new build's crash free session rate against the previous one, and you use the tags (OS, device, app version, JS bundle id) to find the shared condition behind a cluster. This is the backbone of rung 9's production observability.

Power move. Wire source map and dSYM upload into the build pipeline itself and verify it on the very first production build, before any crash, so that when the first real crash lands, it arrives already readable. The staff principle: the incident is not the time to discover your symbolication was never configured.

Blind spot. It reports what was instrumented and what got captured. A silent hang that never throws, a wrong but not crashing calculation, or a crash so early the SDK hasn't initialized will simply not appear. Absence of reports is not evidence of health.

Metro bundler.

What it is. React Native's JavaScript bundler and dev server, it resolves your module graph, transforms JSX/TypeScript, serves the bundle to the device, and drives fast refresh.

How a staff engineer actually uses it. You read the Metro console as a first class signal. A startup red screen, a "module not found," or a mysteriously stale behavior after a dependency change is usually a Metro resolution or cache story, not an app logic story. Staff engineers reach for a clean rebuild / cache reset early when symptoms smell like "the code I'm running isn't the code I edited," rather than debugging phantom logic.

Power move. When behavior contradicts the source, suspect a stale bundle before you suspect your logic, clearing Metro's cache and doing a clean start resolves a whole category of "impossible" bugs that are really the device running yesterday's bundle.

Blind spot. Metro is a build time actor. Once the bundle is on the device and running, Metro has nothing to say about runtime behavior, performance, or crashes.

Choosing under pressure.

"A screen scrolls/animates janky." Decide the thread first. If it's a list scrolling, start in the React DevTools Profiler, the cause is almost always wasted re renders (rung 5). If it's a gesture driven animation, go straight to a native trace (Instruments / Android profiler), because the question is whether the animation is on the UI thread at all (rung 7). Do not open the JS debugger for either, smoothness is not a breakpoint problem.

"White/blank screen on launch." This is below JS. Read the native log ( on Android, the device console / Instruments on iOS) and the Metro console before touching your components. A blank launch usually means a native crash or a bundle that never loaded, your JS console.logs never ran, so looking for them is a trap.

"It's broken for some users and I can't reproduce it." Sentry, filtered by release and grouped by tag. You are hunting for the shared condition (an OS version, a locale, a device class), not staring at your own working simulator. Reproduction comes after the field data tells you the condition to reproduce.

"State is wrong / the UI shows stale data." React Native DevTools plus the React DevTools Profiler. Pause on the transition, inspect whether the wrong value is in the source of truth (a cache/state problem) or only in what rendered (a render/memo problem). This is a JS thread question and belongs to the JS thread tools.

Setup that pays rent.

The staff move is that the instrument is already installed and verified before the incident. Configure these when the app is calm:
Source map + dSYM / mapping upload in the release pipeline, verified on the first prod build. This is the single highest leverage setup item. Symbolication you add after the first unreadable crash means that crash is lost. Confirm a deliberately triggered test error arrives in Sentry fully symbolicated before you ship (rung 9).
Release health and app version tagging in your crash reporter. Tag every event with app version, native binary version, JS bundle id, OS, and device so that when a spike appears you can immediately answer "which release, which platform, which JS bundle." Owning that mapping is a rung 10 responsibility (what native binary is in the wild, what JS are those users running).
Structured logging with breadcrumbs, on both platforms. Consistent, structured logs that flow into breadcrumbs turn a bare crash into a story of the last actions before it. Ad hoc console.log does not survive to production.
A profiling build profile you can hand a device. Keep a build configuration that runs Hermes and is release like but debuggable, so you can attach real profilers to something representative rather than only ever measuring the dev bundle (whose timing lies).
wired but off by default. Have it available behind a dev flag so that when a re render mystery appears you enable it in seconds, rather than adding instrumentation mid fire.
Device coverage that matches your crash tags. Keep at least one low end Android device and one older iOS device in the loop; a huge fraction of "prod only" jank and layout bugs are simply the classes of hardware your dev machine's simulator never represents.

See also.
Debugging playbook, how to use this panel when something is on fire
Concepts ladder, the conceptual rungs these tools serve
Dictionary, every term used above, defined
Sentry, the crash/error reporting service in depth
Profiling & benchmarking, the general discipline behind these traces
Mobile release & app store, the pipeline the build tooling feeds


Part 17. Dictionary.

React Native, Cross Platform Mobile Dictionary.

Exhaustive, alphabetically sorted glossary of React Native and cross platform mobile terms. Every entry is written plainly with a brief example where it helps clarity. Version specific limits and pricing are kept qualitative, always verify against current official docs.

A.

Accessibility (a11y). The practice of making apps usable by people with disabilities. React Native exposes accessible, accessibilityLabel, accessibilityRole, and related props that map to native VoiceOver (iOS) and TalkBack (Android) APIs.

Activity Indicator. The built in component that renders a platform native loading spinner. Accepts a color prop and an animating boolean to show or hide it.

Android Emulator. A software emulator bundled with Android Studio that runs a virtual Android device on your development machine. Used for testing without a physical device; slower than iOS Simulator for certain workloads.

animation. The process of interpolating UI values over time to create motion. React Native ships with the Animated API (JS driven) and is commonly augmented with Reanimated for worklet based, UI thread animations.

Animated API. The built in animation system  that drives animations from the JS thread and communicates frame by frame to the native layer via the bridge. Works well for simple cases; Reanimated is preferred for jank free, gesture linked motion.

Animated.Value. A mutable container whose numeric value can be animated over time. Example, then driven with.

app bundle. On Android, an file (Android App Bundle) that contains all compiled code and resources but defers APK generation to the Play Store, enabling smaller per device downloads. On iOS, the equivalent is the archive submitted to App Store Connect.

App Store Connect. Apple's web portal for managing iOS/macOS app submissions, TestFlight builds, metadata, pricing, and release management. Required for distributing on the Apple App Store.

AppRegistry. The entry point that registers the root React Native component with the native runtime. Called once in index.js via.

AppState. A React Native API that reports whether the app is in the foreground (active), background, or inactive state. Useful for pausing timers or refreshing data when the user returns to the app.

AsyncStorage. A simple, unencrypted, key value persistence API for storing string data on the device. Asynchronous and promise based; suitable for lightweight preferences but not for sensitive data (use secure storage for that). Now maintained as outside the core library.

auto linking. A mechanism introduced in React Native that automatically links native library code when you install an npm package, eliminating most manual steps. Triggered during on iOS and the Gradle build on Android.

B.

bare workflow. An Expo project configuration where you have full access to the native and directories. You manage native code directly but can still use most Expo libraries and EAS services. Contrast with managed workflow.

bridge. The original asynchronous communication channel between the JavaScript thread and the native (UI) thread. All data is serialized to JSON and passed in batches, introducing latency. The new architecture (Fabric + TurboModules + JSI) replaces the bridge with synchronous calls.

build profile. In EAS Build, a named configuration (e.g., development, preview, production) defined in eas.json that specifies environment variables, credentials, distribution type, and other build time settings.

bundle identifier. The unique reverse DNS string that identifies an iOS app (e.g., com.company.appname). Must match across Xcode, provisioning profiles, and App Store Connect. The Android equivalent is the application ID in build.gradle.

bundler. See Metro bundler.

C.

callback ref. A ref pattern where you pass a function instead of a ref object; the function receives the DOM/native node when it mounts and null when it unmounts.

CI/CD (Continuous Integration / Continuous Delivery). Automated pipelines that build, test, and deploy your app on every code change. Common setups use GitHub Actions, Bitrise, or EAS Build/Submit as the build step and run unit + E2E tests before releasing.

codegen. In the new architecture, a compile time step that reads TypeScript/Flow type annotations for TurboModules and Fabric components and generates strongly typed C++ or Objective C/Kotlin glue code. This eliminates a category of runtime type errors and avoids dynamic bridge lookups.

code signing. The process of cryptographically signing an app binary so the OS and distribution stores can verify its origin and integrity. On iOS it requires a certificate and provisioning profile; on Android it uses a keystore file.

config plugin. An Expo concept, a JavaScript function that modifies native project files (AndroidManifest.xml, Info.plist, Gradle files, etc.) during. Allows libraries to configure native requirements without you manually editing native code.

context (React Context). A mechanism to pass data through the component tree without prop drilling. React.createContext creates a context; Provider supplies the value; useContext consumes it. Useful for themes, auth state, and locale.

crash reporting. A service (e.g., Sentry, Firebase Crashlytics) that captures unhandled exceptions and native crashes, symbolicated against source maps or dSYMs, and sends reports to a dashboard for triage.

D.

deep linking. The ability to open a specific screen inside an app via a URI scheme  or a Universal Link / App Link. React Navigation and Expo Router both support deep link configuration.

density independent pixel (dp / dip). A virtual unit of measurement that scales with screen pixel density so that UI elements appear the same physical size across devices. On Android this is dp; React Native uses a similar abstraction internally and exposes PixelRatio to convert to real pixels when needed.

Dimensions API., exposes the screen width and height in density independent pixels. For responsive layouts, prefer useWindowDimensions which re renders on rotation automatically.

dSYM. A debug symbol file produced by Xcode that maps minified/compiled iOS binary addresses back to human readable function names and line numbers. Upload to your crash reporting service alongside each release so crashes are symbolicated.

E.

EAS (Expo Application Services). Expo's cloud platform for building, submitting, and sending over the air updates. Works with both managed and bare workflows. Pricing tiers vary, check the Expo docs for current plans.

EAS Build. The cloud build service within EAS that compiles iOS and Android binaries without requiring Xcode or Android Studio locally. Configured via eas.json build profiles.

EAS Submit. An EAS command that automates uploading a finished binary to App Store Connect or Google Play Console, handling authentication and metadata.

EAS Update. The over the air update delivery service in the EAS platform. Sends JavaScript bundle and asset updates to devices running a compatible native shell.

entry point. The file (index.js or the main field in package.json) where AppRegistry.registerComponent is called. Metro starts its dependency graph traversal from this file.

Expo. An open source framework and platform built on top of React Native that provides a curated set of libraries, a managed build service (EAS), a development client, and tooling to simplify cross platform mobile development.

Expo Go. A free companion app installable from the App Store and Play Store that lets you run an Expo managed workflow project on a physical device by scanning a QR code, without building a full native binary. Limited to APIs included in the Expo Go binary.

Expo Router. A file system based routing library for Expo apps (analogous to Next.js routing) where your directory structure under maps to your navigation tree. Built on React Navigation internally.

F.

Fabric. The new React Native rendering system (part of the new architecture) that moves layout and rendering work off the JS thread and into C++, enabling synchronous communication with the host platform and better concurrency. Replaces the old UIManager based renderer.

FlatList. A performant, scrollable list component optimized for long, homogeneous datasets. Renders only items currently visible on screen (virtualization). Requires a data array, a renderItem function, and a keyExtractor. Example.

Flexbox. The layout system used by React Native, closely mirroring CSS Flexbox but with a few differences (e.g., flexDirection defaults to rather than ). All layout in React Native is Flexbox based; there is no CSS grid.

flexDirection. A Flexbox property that sets the main axis: (horizontal) or (vertical, the default in React Native). Children are placed along the main axis.

forward ref. A React pattern using React.forwardRef that allows a parent to attach a ref to a child component's underlying native node rather than the component wrapper.

functional component. A React component written as a plain JavaScript function that receives props and returns JSX. Hooks (useState, useEffect, etc.) are only available in functional components.

G.

Gesture Handler (react native gesture handler). A library that moves gesture recognition to the native UI thread, preventing janky interactions caused by JS thread congestion. Works with Reanimated to build smooth drag, swipe, pinch, and pan interactions. Replaces the built in PanResponder for most use cases.

getItemLayout. An optional FlatList prop that lets you pre calculate the height (and offset) of each item without measuring them. Providing it enables scrollToIndex to work accurately and improves scroll performance for fixed height items.

Google Play Console. Google's web portal for managing Android app submissions, releases, in app products, ratings, and staged rollouts on the Play Store.

H.

Hermes. A JavaScript engine built by Meta, optimized for React Native. It pre compiles JavaScript to bytecode at build time, reducing startup latency and memory usage compared to JavaScriptCore. Enabled by default in recent React Native versions on both Android and iOS.

hook. A React function (prefixed use) that lets functional components tap into React features like state (useState), side effects (useEffect), context (useContext), refs (useRef), and more. Custom hooks encapsulate reusable stateful logic.

hot reloading / Fast Refresh. Metro's developer feature that re evaluates only the changed module and preserves existing component state across edits, giving near instant feedback without a full reload.

I.

Image. A core React Native component for displaying raster images from local assets  or remote URIs. Supports resizeMode options (cover, contain, stretch, etc.).

inline require. An optimization where require calls are deferred to first use rather than evaluated at startup, reducing time to first render. Enabled by Metro's experimentalImportSupport setting and used by the Hermes startup optimizer.

InteractionManager. A React Native API that lets you schedule work to run after animations and interactions complete, preventing heavy tasks from degrading animation frame rate.

iOS Simulator. The virtual iOS device included with Xcode for testing React Native apps on macOS without a physical iPhone or iPad. Faster than a physical device for iteration but cannot simulate all hardware features (camera, NFC, etc.).

J.

JavaScriptCore (JSC). The JS engine historically used by React Native (and still the default on some configurations). It is the same engine that powers Safari. Hermes has largely superseded JSC in React Native projects for its startup performance advantages.

JSI (JavaScript Interface). A C++ layer in the new architecture that lets JavaScript code call native functions synchronously, holding direct references to native host objects without serialization through the bridge. The foundation that TurboModules and Fabric are built on.

JSX. A syntax extension to JavaScript that lets you write HTML like markup inside JS files. React Native JSX compiles to React.createElement calls. Example: is sugar for creating a Text element with those props.

K.

keyExtractor. A prop on FlatList and SectionList that returns a unique string key for each item. React uses keys to efficiently reconcile list updates without re rendering unchanged items. Example.

keyboardAvoidingView. A component that automatically shifts or resizes its content when the software keyboard appears, preventing form inputs from being obscured.

L.

layout animation. A React Native API (LayoutAnimation) that animates view position and size changes that happen in the next render cycle with a single call before setState. Simpler than Animated but less controllable; Reanimated's layout animations are the modern alternative.

lazy loading. Deferring the loading of a module or component until it is actually needed. In React this is done with React.lazy + Suspense; in navigation, lazy loading screens reduces startup bundle size.

Linking API., lets you open external URLs (Linking.openURL), handle incoming deep links, and query whether a URL scheme is installed on the device.

M.

managed workflow. An Expo project setup where Expo manages the native and directories for you. You configure native behaviour through app.json/app.config.js and config plugins, and Expo generates native projects during prebuild or in the cloud. Contrast with bare workflow.

memoization. Caching the result of a computation so it is not repeated unnecessarily. In React Native: React.memo wraps a component to skip re renders when props haven't changed; useMemo memoizes computed values; useCallback memoizes function references. Critical for keeping list renderItem functions stable.

Metro bundler. React Native's default JavaScript bundler (developed by Meta). It resolves modules, transforms JSX and modern JS, and serves bundles to the device or emulator during development. Produces the production bundle when you run.

Modal. A built in component that presents content in a full screen overlay on top of the current view, with props to control visibility (visible), animation style, and transparency.

N.

native module. A piece of native code (Objective C/Swift on iOS, Java/Kotlin on Android) exposed to JavaScript through the bridge or JSI so JS can call platform APIs that React Native doesn't expose by default, for example, Bluetooth or biometric authentication.

native stack navigator. A React Navigation stack that uses native platform navigation primitives (UINavigationController on iOS, Fragment transactions on Android) instead of re implementing them in JS. Produces smoother transitions and native gestures at the cost of less JS level customization.

new architecture. The collective name for the set of React Native improvements including Fabric (rendering), TurboModules (native modules), JSI (direct JS and native calls), and codegen (type safe bindings). It replaces the asynchronous bridge and enables concurrent rendering.

navigator. A container component (from React Navigation or Expo Router) that manages a group of screens and handles transitions between them. Common variants: stack, tab, drawer.

O.

optimistic update. A UI technique where the interface is updated immediately as if a network request succeeded, and rolled back only if the server returns an error. Improves perceived performance. Common in React Query / TanStack Query with onMutate callbacks.

over the air update (OTA). Delivering a new JavaScript bundle (and assets) directly to installed apps without going through the App Store or Play Store review process. Only updates the JS layer; native code changes still require a full store release. See EAS Update, Expo Updates.

P.

Platform. A React Native object  that exposes the current OS  and other platform metadata.

Platform.select. A method on the Platform object that returns the value for the current platform from a map. Example, cleaner than a chain of if statements for per platform values.

platform specific file. A file named with a platform suffix (e.g., Button.ios.tsx, Button.android.tsx) that Metro automatically picks based on the target platform, allowing you to ship different implementations without any conditional logic.

Pressable. A modern, flexible touchable component that exposes fine grained press state (hover, pressed, focused) through a render prop child function. Supersedes TouchableOpacity, TouchableHighlight, and TouchableNativeFeedback for most use cases.

prebuild. An Expo CLI command  that generates the native and directories from your app.json and config plugins. Must be re run whenever a config plugin changes a native project file.

profiling. Measuring app performance to identify bottlenecks. React Native provides the JS Performance Monitor, Systrace, and the React DevTools Profiler. Flipper and Android Studio's profiler expose native side CPU and memory data.

props. Short for "properties", the immutable inputs passed from a parent component to a child. A child component reads props but cannot mutate them directly. Example: passes label and onPress as props.

provisioning profile. An Apple signed file that ties together an App ID, a code signing certificate, and a set of device UDIDs (for development) or a distribution method (for TestFlight/App Store). Required to install or distribute an iOS app.

Q.

query invalidation. In server state libraries like TanStack Query, the act of marking a cached query as stale so it re fetches on next use. Commonly triggered after a mutation succeeds to keep the UI consistent with the server.

R.

React Navigation. The dominant third party navigation library for React Native. Provides stack, tab, drawer, and material navigators with a JS based implementation and hooks first API. Relies on Gesture Handler and Reanimated for smooth transitions.

Reanimated (react native reanimated). A library that runs animation logic entirely on the UI thread using worklets, avoiding the JS thread to native thread round trip of the built in Animated API. Enables 60/120 fps animations even when the JS thread is busy.

ref. A mutable container created with useRef that persists across renders without causing re renders when changed. In React Native, refs are used to call methods on native components (e.g., ) or to measure layout.

renderer. The part of React that turns the virtual DOM tree into platform specific views. React Native ships its own renderer (now Fabric in the new architecture) separate from ReactDOM (for web).

route. A named destination in a navigation graph. Each route typically maps to one screen component. Route names are used to navigate programmatically.

route params. Data passed alongside a navigation action to a destination screen. Accessed in the target screen via route.params. Example: navigating with, the Detail screen reads route.params.id.

S.

SafeAreaView. A component (now maintained as ) that insets its children to avoid overlapping the device's notch, status bar, home indicator, or rounded corners. Essential for full screen layouts on modern iOS and Android devices.

ScrollView. A scrollable container that renders all its children at once. Fine for short, bounded content; for long lists use FlatList or SectionList instead, as ScrollView holds all content in memory simultaneously.

SectionList. Like FlatList but for grouped/sectioned data (e.g., contacts sorted by letter). Accepts a sections array of objects and a renderSectionHeader prop.

secure storage. Encrypted, device level key value storage backed by the iOS Keychain or Android Keystore. Used for tokens, passwords, and other sensitive data. Common libraries.

server cache. In the context of data fetching libraries (React Query, SWR), the in memory store that holds fetched server responses keyed by query identity. The library manages staleness, background refetching, and garbage collection automatically.

server side rendering (SSR). Rendering React component trees to HTML on a server before sending to the client. Not directly applicable to mobile apps but relevant for React Native for Web or universal apps built with Expo.

shadow node. An internal representation of a layout node used by Yoga (the layout engine) to compute sizes and positions off the main thread before committing to the native view hierarchy.

shared value. A Reanimated concept, a value (created with useSharedValue) that lives on the UI thread and can be read and written synchronously by both worklets and the JS thread. Acts as the Reanimated equivalent of Animated.Value.

source map. A file that maps minified/transformed production code back to the original source. Essential for making crash reports and error stack traces human readable. Generated alongside the production bundle.

stack navigator. A navigation pattern where screens are pushed onto and popped off a stack, with the top screen visible. Provides the back button / swipe back gesture behavior familiar from native apps. See also: native stack navigator.

staged rollout. A release strategy (supported by Google Play and, to a lesser extent, App Store Connect) where a new app version is gradually delivered to an increasing percentage of users, allowing early detection of critical bugs before full deployment.

state. Data that a component owns and can change over time, causing the component to re render. Managed locally with useState, or lifted/shared via Context, Redux, Zustand, Jotai, etc.

StyleSheet. A React Native API  for defining styles. Using it over plain objects gives slight performance benefits (styles are validated in development and IDs are sent across the bridge instead of full objects in the old architecture).

StyleSheet.flatten. A utility that merges an array of style objects or IDs into a single plain style object. Useful for inspecting the resolved styles of a component.

T.

tab navigator. A navigation pattern that displays a persistent tab bar (bottom or top) letting users switch between sibling screens without losing their individual navigation history. Common implementations.

Text. The only component in React Native that can render string content. All text must be wrapped in, raw strings outside of a Text component cause an error.

TextInput. A core component for accepting keyboard input. Key props include value, onChangeText, placeholder, secureTextEntry (for passwords), keyboardType, and multiline.

TouchableOpacity. A legacy wrapper that fades its child when pressed. Still widely used but Pressable is the current recommendation for new code.

TurboModule. A native module implementation in the new architecture that uses JSI and codegen to expose native APIs to JS synchronously and with type safety, replacing the old asynchronous bridge based NativeModules system.

U.

UI thread. The native main thread responsible for rendering views and processing touch events. In the old architecture, all JS logic ran on a separate JS thread and communicated asynchronously. Reanimated worklets and the new architecture's JSI enable code to run directly on the UI thread.

Universal Link (iOS) / App Link (Android). A mechanism to associate a web domain with an app so that tapping an URL opens the app (at the correct screen) if installed, or falls back to the browser. More reliable than custom URI schemes for deep linking.

useCallback. A React hook that memoizes a function reference, returning the same function instance between renders as long as its dependencies haven't changed. Critical for passing stable callbacks to memoized child components or list renderItem props.

useEffect. A React hook for running side effects (data fetching, subscriptions, timers) after render. The optional cleanup return function and dependency array control when the effect runs and is torn down.

useMemo. A React hook that memoizes the result of a computation, recalculating only when specified dependencies change. Avoids repeating expensive derivations on every render.

useRef. A React hook that returns a mutable object  persisting for the component's lifetime. Does not trigger re renders when current changes. Used for DOM/native node references and for storing mutable values.

useState. The fundamental React hook for local component state. Returns a state value and a setter. Calling the setter causes the component to re render with the new value.

useWindowDimensions. A React Native hook that returns the current window and re renders the component when orientation or window size changes, making it the preferred way to build responsive layouts.

V.

View. The fundamental layout container component in React Native, analogous to a in HTML. Accepts Flexbox layout props and style. Nearly every visible UI element is composed of Views.

VirtualizedList. The low level list component underlying FlatList and SectionList. Use it directly when you need complete control over data windowing or are working with non array data structures.

virtualization. The technique of rendering only the items currently visible in a scrollable list (plus a small buffer), recycling native views as the user scrolls. This keeps memory usage and render time proportional to the viewport, not the total dataset size. FlatList and SectionList implement this automatically.

W.

worklet. A JavaScript function annotated with (using Reanimated's Babel plugin) that is serialized and executed directly on the UI thread rather than the JS thread. Worklets can read and write shared values synchronously without crossing a thread boundary, enabling truly smooth animations.

worktree. A git concept (not React Native specific) allowing multiple checked out branches simultaneously. Useful in mobile CI where you need to build different branches in parallel without cloning the repository multiple times.

X.

Xcode. Apple's IDE and toolchain required to build, sign, and archive iOS apps. Even when developing primarily in VS Code, Xcode is needed on macOS to compile the native iOS layer and manage provisioning profiles.

Y.

Yoga. The open source cross platform layout engine (written in C++) that React Native uses to compute Flexbox layout. It runs off the JS thread and produces a layout tree that is then rendered by the native layer.

Z.

z index (zIndex). A style prop that controls the stacking order of sibling views. Higher zIndex values appear on top. Unlike CSS, React Native's zIndex only applies within a stacking context defined by a parent view.

Verify all version specific behaviour, API signatures, and pricing against the official React Native docs (reactnative.dev) and Expo docs (docs.expo.dev), these evolve across releases.
