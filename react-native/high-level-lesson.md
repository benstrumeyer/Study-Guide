# React Native — Cross-Platform Mobile: The Complete Mini-Course

React Native lets you write JavaScript/TypeScript and React components that compile to genuine native widgets on iOS and Android — not a WebView, not a wrapper, but the same controls the platform's own apps use. That's the whole promise and the whole difficulty: you must think in two runtimes simultaneously — a JS engine running your product logic, and a native layer rendering real UI — and understand how they talk to each other, where that conversation is cheap and where it's expensive.

By the end of this lesson you will be able to: build real screens with the correct native primitives; lay them out with Flexbox that survives every screen size; wire multi-screen navigation with deep linking; manage server data correctly (loading/error/optimistic updates); make long lists fast; branch cleanly between iOS and Android and make the Expo-vs-bare call with eyes open; build silky gesture-driven animations that survive a busy JS thread; understand what's actually happening at the JS/native boundary (and extend it yourself); diagnose real bugs with real tools instead of guessing; and own a full build-and-release pipeline to both app stores, including hot-fixing JS bugs without a store review.

The ten levels build on each other in a strict dependency chain: you can't reason about navigation headers (L3) without knowing what a fixed-height layout region is (L2); you can't reason about list performance (L5) without knowing what state is (L4's ephemeral-vs-server split matters directly); you can't understand Reanimated (L7) without knowing there are two threads (introduced properly in L7, deepened in L8); and you can't debug production (L9) without understanding the JS/native boundary you just learned to build (L8). Work through them in order.

**A note on specifics, repeated because it matters:** React Native, Expo, React Navigation, Reanimated, and the whole ecosystem move fast. Version numbers, exact API shapes, default values, and library names in this lesson can drift. Where you're about to ship real code, verify against current official docs (reactnative.dev, docs.expo.dev, reactnavigation.org) rather than trusting any static document — including this one — for precise syntax.

## How to use this lesson

Read it top to bottom once for the mental models, then come back to specific levels when you're actually building. Ask me to go deeper on any concept, quiz you, or work through a concrete example — I have room to do that because this file was written to leave most of the conversation free. When you hit a real project and need exact current API syntax, say so and I'll flag it rather than guess.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Render a real screen from core components (View/Text/Image/ScrollView); understand JSX → native widgets, not HTML |
| 2 | Novice | Build adaptive layouts with Flexbox, density-independent units, and SafeAreaView |
| 3 | Novice | Wire stack/tab/drawer navigators, typed route params, and deep linking |
| 4 | Intermediate | Separate ephemeral UI state from server-cache state; fetch, persist, and optimistically mutate correctly |
| 5 | Intermediate | Make long lists fast via virtualization, stable keys, and memoization — measured, not guessed |
| 6 | Advanced | Branch cleanly between iOS/Android; make an informed Expo-managed-vs-bare decision |
| 7 | Advanced | Build UI-thread gesture/animation interactions with Reanimated worklets and Gesture Handler |
| 8 | Expert | Understand JSI/Fabric/TurboModules/Codegen; write or bind a native module |
| 9 | Expert | Debug and profile both threads; wire up production crash reporting with symbolicated stack traces |
| 10 | Master | Own signing, CI/CD, store submission, staged rollout, and OTA updates end to end |

---

## Level 1 — Core Components and the Render Model

**Capability:** Scaffold a project, write function components in JSX, and render `View`, `Text`, `Image`, `ScrollView` in a working app. Understand that JSX compiles to descriptions of native widgets — not HTML — and that there is no DOM. Distinguish props from state.

**Cluster:** View/Text/Image/ScrollView, JSX as a description of native views, props vs state, the function-component render loop, why there is no DOM.

### Teaching

Think of yourself as an architect: your JSX is a blueprint, and the React Native runtime is the contractor that builds real rooms from it — `UILabel`/`UIImageView` on iOS, `TextView`/`ImageView` on Android. You never touch those native widgets directly. There is no `<div>` in React Native because a `<div>` is an HTML element living in a browser's DOM, and React Native has no browser, no DOM, no HTML parser, no CSS engine — it has a JS runtime, a native rendering layer, and a bridge (or newer JSI mechanism) between them. When you write `<View>`, you're describing a native container widget, full stop.

The render sequence: (1) your JS executes and function components produce a virtual tree description; (2) React diffs the new tree against the previous one; (3) the list of changes is carried to the native side (via the bridge historically, JSI in the New Architecture — L8 covers this fully); (4) the native side creates/updates/destroys real native view objects — exactly what a Swift or Kotlin dev would create by hand; (5) the OS composites those views into pixels. The user cannot tell the difference from a "real" native app because there is no difference at this layer.

The render loop itself is a contract: `(props, state) → UI description`. Every time props change (parent re-renders, passes new values) or state changes (`useState` setter called), your function re-runs, producing a new description that gets diffed and patched. Describe → diff → patch → repeat. You never manually mutate a view; you update state and the framework figures out what changes in the native tree. And crucially: if a view isn't currently described by a component in your tree, it doesn't exist. There's no `document.getElementById` escape hatch. The component tree is the single source of truth for everything visible.

**The core catalog**, each mapping directly to a native widget: `View` (universal container, no intrinsic appearance, maps to `UIView`/`ViewGroup` — your substitute for `<div>`), `Text` (the *only* way to render text — a bare string inside a `View` throws a runtime error; maps to `UILabel`/`TextView`), `Image` (renders local or remote bitmaps; maps to `UIImageView`/`ImageView`; unlike `<img>`, requires explicit width/height for remote URIs or it renders as an invisible zero-size box, because RN has no way to know remote image dimensions until download completes — this trips up nearly everyone from HTML), `ScrollView` (scrolls its children, but renders *all* of them immediately regardless of visibility — fine for short bounded content like a bio, wrong for long dynamic lists, which is `FlatList`'s job in L5), `TextInput`, `Pressable` (modern touch wrapper, supersedes `TouchableOpacity`), `SafeAreaView` (insets content from notches/status bars — essential from your very first screen), and `StatusBar`.

**Props vs state**, the two inputs to any component: props are read-only inputs from a parent — like function arguments the caller decides — and flow down the tree; events flow back up via callback props. State is data a component owns and manages itself, created with `useState`, and changing it (via the setter, never by direct mutation) schedules a re-render. A purely display-driven screen is mostly props; state enters when something is genuinely interactive.

### Pitfalls worth internalizing now
Reaching for `<div>`/`<p>`/`<img>` out of muscle memory (map mentally: div→View, p/span→Text, img→Image, button→Pressable+Text). Rendering bare text outside `<Text>`. Forgetting explicit dimensions on `Image` with a remote URI (zero-size, invisible). Using `ScrollView` for large dynamic lists (fine to ~100 items, breaks or feels broken past that). Mutating state directly (`count = count + 1`) instead of calling the setter — React never finds out, so it never re-renders.

**Prove it:** Build a single static profile screen from scratch using only core components — an avatar `Image`, a name `Text`, a scrollable bio in a `ScrollView`, wrapped in `SafeAreaView` — and explain out loud why `<div>`/`<p>`/`<img>` don't exist and what each component actually renders to on iOS and Android.

---

## Level 2 — Flexbox Layout and Styling

**Capability:** Build adaptive layouts with `StyleSheet`, understand that all dimensions are density-independent units (not pixels), apply RN's Flexbox defaults correctly (column main axis, `flex` shorthand) without cargo-culting web CSS, and produce layouts that survive a range of screen sizes.

**Cluster:** StyleSheet, density-independent unit model, RN's Flexbox defaults, justify/align, absolute positioning, SafeAreaView, designing for many screen sizes and notches.

### Teaching

Picture packing a moving truck: you stack boxes from the top toward the back by default (RN's main axis is **column**, not row like web CSS — the single biggest source of beginner layout confusion). `flex: 1` is the instruction "give this box whatever room is left" — the refrigerator that fills remaining space. And some trucks have awkward wheel wells or a raised roof beam — those are notches, home indicators, and status bars; `SafeAreaView` is the tape on the floor that says don't stack past this line. Column-first stacking, flex-grow shorthand, and safe insets are 80% of RN layout.

**StyleSheet.create** doesn't parse CSS strings — every style is a plain JS object. It gives you two real things: dev-time validation (typos like `fontWieght` get flagged) and, historically, ID-based referencing so style objects don't need to be recopied across the bridge every render. Inline styles work fine too; `StyleSheet.create` is a good habit, not a hard requirement.

**Density-independent units:** RN layout numbers are logical pixels/points, converted to real screen pixels by the device's pixel ratio — `width: 100` is 200 physical pixels on a 2× screen, 300 on a 3× screen. You never write `px`. `PixelRatio.get()` gives you the multiplier if you ever need a true 1-physical-pixel line (`StyleSheet.hairlineWidth` is the pre-built constant for this). For screen-size queries, prefer the reactive `useWindowDimensions()` hook over the one-time-snapshot `Dimensions.get()` — the latter won't re-render your component on rotation.

**Flexbox differences from web CSS** (via Yoga, RN's C++ layout engine): `flexDirection` defaults to `column` not `row`; `alignContent` defaults to `flex-start` not `stretch`; `flexShrink` defaults to `0` not `1`; `position` defaults to `relative` not `static`. The `flex` shorthand is also different — in RN it's a single number, not CSS's three-value grow/shrink/basis: a positive integer means "take this share of remaining space," `0` means "take only what your content needs." You'll write `flex: 1` constantly to mean "fill available space." The classic layout skeleton is: root `flex:1` container → fixed-height header → `flex:1` scrollable middle → fixed-height footer. `justifyContent` distributes along the main axis (vertical by default); `alignItems` aligns along the cross axis (horizontal by default) — memorize `flex-start`/`center`/`flex-end`/`space-between`/`space-around` for justify, and `flex-start`/`center`/`flex-end`/`stretch` (the default) for align.

**Absolute positioning:** `position: 'absolute'` pulls a view out of flex flow entirely; it's then positioned relative to its nearest ancestor with `position: 'relative'` (the default, so usually the direct parent), via `top`/`bottom`/`left`/`right`. It overlays siblings rather than displacing them — correct for badges, floating buttons, overlays.

**SafeAreaView and safe-area insets:** modern devices have notches, Dynamic Islands, rounded corners, and home indicators that intrude into the display rectangle. The community-standard package is `react-native-safe-area-context` (not RN core's built-in version, which has weak Android support) — it exposes `SafeAreaProvider` (wrap your app root once), `SafeAreaView`, and the `useSafeAreaInsets()` hook for applying insets selectively (e.g., only bottom, because a nav header already handles top).

**Adapting to screen size:** there are no media queries in RN. You branch programmatically — `useWindowDimensions()` for reactive width/height, or width thresholds like `width >= 768` as a tablet heuristic (verify against your actual design targets; community packages like `react-native-device-info` offer `isTablet()`).

### Pitfalls worth internalizing now
Forgetting `flex: 1` on the root View — a `View` shrinks to wrap its content, and if content hasn't rendered yet (or is a `ScrollView`) the container collapses to zero height, making the whole screen look blank. Hardcoding heights for regions meant to adapt (works on your simulator, breaks on every other size — only intentionally-fixed elements like headers/buttons get hardcoded heights). Confusing `ScrollView`'s `style` prop (outer container) with `contentContainerStyle` (the actual scrollable content area) — padding/background set on the wrong one silently does nothing useful. Importing `SafeAreaView` from RN core instead of `react-native-safe-area-context` (insets return zero, especially on Android). Double-applying bottom inset to both padding and a fixed height (bar ends up twice as tall as intended). Reading `Dimensions.get()` once at mount instead of `useWindowDimensions()` (layout doesn't respond to rotation). Setting only iOS shadow properties (`shadowColor`/`shadowOffset`/`shadowOpacity`/`shadowRadius`) and shipping flat, shadow-less cards to Android, which needs the separate `elevation` integer property — you must set both.

**Prove it:** Reproduce a given app screen (header, scrolling content, pinned bottom bar) pixel-faithfully on both a small phone and a tablet using only Flexbox and `SafeAreaView` — no fixed heights for the flexible regions.

---

## Level 3 — Navigation and Multi-Screen Architecture

**Capability:** Wire up stack, tab, and drawer navigators; structure the navigation tree; pass typed route params without prop-drilling; configure headers; set up deep linking so an external URL opens the correct screen, even cold-start.

**Cluster:** Stack/tab/drawer navigators, navigation tree and route params, deep linking and URL mapping, headers and screen options, JS-driven vs native screen primitives.

### Teaching

Picture a building: a lobby with a floor plan (the tab navigator, always visible, knows how to get you anywhere), one wing with an elevator maintaining a push/pop history (the stack navigator — push goes up a floor, back pops you down), and other wings that are flat, teleport-only (standalone screens with no sub-navigator needed). Deep linking is the fire-escape map on the outside wall: "if URL `myapp://items/42` arrives, go directly to the Detail floor of the Items wing with item 42 loaded — even from a cold start." **React Navigation** is the community-standard library that draws this whole diagram; it composes navigators into a tree mirroring your app's UX hierarchy.

**Navigators come in three flavors** and nest freely: a **stack navigator** maintains an ordered array of screens — push adds to the top, back pops it, and each platform gets its native transition feel. A **tab navigator** renders a persistent tab bar and swaps which child is visible without pushing to any stack; each tab retains its own independent state (and can host its own sub-navigator — a tab whose first screen is itself a stack is the single most common production shell). A **drawer navigator** hides sections behind a slide-in panel. The parent navigator owns outer chrome (tab bar, drawer toggle); nested children own their own inner chrome (back button, stack header) — and you must explicitly turn off the parent's default header (`headerShown: false` on the Tab.Navigator) or you get a double-header bug.

**NavigationContainer** sits once at your app's root: it holds the full serializable navigation state, provides the navigation context that `useNavigation`/`useRoute` trace back to, and is the integration point for deep links (via its `linking` prop) and state persistence.

**Screen components** automatically receive `navigation` (methods: `navigate()`, `push()`, `goBack()`, `setOptions()`, event listeners) and `route` (`name` + `params`) props. Non-screen components use the equivalent `useNavigation()`/`useRoute()` hooks. **Route params** are plain serializable values only — never functions or class instances, they won't survive serialization — passed like `navigation.navigate('Detail', { itemId: 42 })` and read via `route.params.itemId`. For a Detail screen to communicate *back* to a List screen, prefer shared state (Zustand/Context/the server cache from L4) over callback params, which break deep-link serialization.

**Typed params** are a real discipline win: declare a param-list type per navigator (`type ItemsStackParamList = { List: undefined; Detail: { itemId: number }; Edit: { itemId: number } }`), pass it as a generic to the navigator factory, and TypeScript now catches wrong or missing params at every call site.

**`navigate` vs `push`** matters: `navigate` goes to an existing instance of a screen already in the stack if one exists; `push` always adds a fresh entry regardless. Use `push` when each visit should be independent (drilling into nested categories); relying on `navigate` when you wanted a fresh screen is a classic source of stale-params bugs.

**JS-driven vs native stack:** the original `@react-navigation/stack` renders header, animation, and gesture handling entirely in JS — flexible, costs a frame of overhead. The newer `@react-navigation/native-stack` delegates to the platform's actual navigation primitives (`UINavigationController` on iOS, Fragment transactions on Android) — smoother, matches native back-gesture feel exactly, less JS customizable. Prefer native stack for new apps unless you need heavy header/tab customization.

**Deep linking:** you map URL paths to screens via the `linking` prop's `config.screens` object, mirroring your nested navigator structure (`ItemsTab: { screens: { Detail: 'items/:itemId' } }`). On cold start or warm start, React Navigation walks the config, extracts params (always strings from URL segments — coerce yourself: `Number(route.params.itemId)`), and constructs the correct stack underneath so the back button still works sensibly. iOS needs a URL scheme (or Universal Links over HTTPS for the hardened production version); Android needs an intent filter (or App Links). Expo handles the wiring via `expo-linking` and the `scheme` field in `app.json`.

### Pitfalls worth internalizing now
Double header on a tab that hosts a stack (fix: `headerShown: false` on the Tab.Navigator, let the nested stack own its header). Navigating to a screen nested in a sibling tab without the nested-navigation syntax (`navigation.navigate('ItemsTab', { screen: 'Detail', params: {...} })` — a flat call from outside the nesting throws or silently no-ops). Treating deep-link params as numbers when they always arrive as strings (always coerce). Android hardware back exiting the app instead of popping one screen (usually means there's only one screen on the stack — check your linking config nests Detail correctly under List). `useNavigation()` without a typed generic losing autocomplete and type-safety. Stale params after navigate-back-then-forward because `navigate()` collapsed to an existing instance instead of pushing fresh (use `push()` when you want a guaranteed-fresh screen). Calling `setOptions()` for dynamic headers outside a proper `useEffect` dependency array.

**Prove it:** Wire a three-tab app where one tab is a stack (list → detail → edit), pass an item id through route params, and make a deep link open the detail screen directly from a cold start.

---

## Level 4 — State, Data Fetching, and Async

**Capability:** Manage local state, lift shared state appropriately, recognize when a dedicated solution beats plain `useState`, fetch with proper loading/error/success states via a server-cache library, apply optimistic updates, and persist user data with the right storage tier.

**Cluster:** Local vs shared state, lifting state, async fetching with loading/empty/error states, a server-cache library for queries/mutations, optimistic updates, local persistence (key-value and secure storage).

### Teaching

Picture a library: you deciding which shelf to walk to is **ephemeral UI state** — exists only in your head, resets if you leave and come back. The catalog of what books exist and who has them checked out lives on the library's server — **server state** — your app didn't create that data, it just requested a copy that might already be stale. The mental shift this level demands: stop thinking of fetching as "get data, put it in state" and start thinking "subscribe to a slot in a shared cache that knows freshness on its own."

**Ephemeral UI state** — active tab, modal open/closed, in-progress search text, accordion state — belongs in `useState`/`useReducer`. Fast, local, zero overhead; don't reach for a global library here. **Server/cached state** has a genuinely different lifecycle: fetched async, can go stale, often needed by multiple screens at once, needs rollback on failed mutations. React's built-in hooks have no concept of staleness, dedup, background refetch, or rollback — hand-rolling this in `useEffect` is the well-known trap that produces four bugs at once: no cleanup (response arrives after unmount), no deduplication, missing error handling, loading state that resets even after unmount.

**A server-cache library** (TanStack/React Query is the dominant choice; SWR is lighter) maintains an in-memory key/value cache keyed by tuples like `['tasks', userId, filter]`. Any component subscribing to a key gets: an immediate cache hit if fresh, a background fetch if stale/absent, automatic re-render of every subscriber when new data lands, deduplication (ten subscribers to the same key = one network request), and structured `isLoading`/`isFetching`/`isError`/`data`/`error` state for free. **`staleTime`** is the critical tuning knob: how long cached data is trusted before a background refetch triggers on next mount — tune per resource based on how often it actually changes.

**`useMutation`** separates "sending a write" from "reading cached data" and gives you the full optimistic-update lifecycle in three callbacks, all three of which every optimistic mutation should implement: **`onMutate`** — first cancel in-flight queries for that key (critical: an in-flight background refetch can land after your optimistic write and silently overwrite it with stale data), snapshot the current cache value for rollback, then write the optimistic value immediately. **`onError`** — restore the snapshot. **`onSettled`** (not `onSuccess` — settled fires on both outcomes) — always invalidate the query so the cache re-syncs with whatever the server actually committed, since the optimistic guess might not exactly match (e.g., a server-set timestamp you didn't populate).

**Local persistence:** cached server state lives in memory and dies with the process. For preferences, filter selections, auth tokens, onboarding flags, you need real persistence. **AsyncStorage** (`@react-native-async-storage/async-storage`) is simple, unencrypted, string key→value, async — right for non-sensitive prefs. **SecureStore** (or bare-workflow equivalents) is encrypted via the device keychain/keystore — right for tokens and secrets, but has per-value size limits and is meaningfully slower, so never stash a large JSON blob there "to be safe." Both are promise-based, so read once at startup, hydrate a `hydrated` boolean flag alongside your state, and gate rendering (and especially gate starting any network request) on that flag — otherwise you fire a fetch with the default filter, then immediately re-fetch with the stored value, producing a flicker and a wasted request.

**The event loop and `useEffect`:** RN's JS thread is a single-threaded event loop identical in model to the browser's. `await` yields control back to the loop so a fetch never blocks the UI, but the resulting state update and re-render happen asynchronously with no interaction-relative timing guarantee. `useEffect` runs after paint and is the right place to *start* a fetch only when you're not using a server-cache library — with TanStack Query, `useEffect` for data-fetching largely disappears; legitimate remaining uses are native event subscriptions, timers, and syncing to storage.

### Pitfalls worth internalizing now
Fetching in `useEffect` with raw `useState` (four bugs at once, described above — use `useQuery` instead, or at minimum an `AbortController` and a cleanup flag). Forgetting the `hydrated` guard on persisted state (double-fetch and a flash of wrong content). Missing `await queryClient.cancelQueries()` as the very first line of `onMutate` (a stale background refetch silently clobbers your optimistic value, making the mutation look like it never happened). Skipping `invalidateQueries` in `onSettled` (optimistic value can permanently diverge from what the server actually committed). Using SecureStore for large non-sensitive data (slow, size-limited — belongs in the query cache or a dedicated SQLite/MMKV layer instead). Conflating `isLoading` (true only on the very first load with no cached data) with `isFetching` (true on *any* in-flight request including silent background refreshes) — showing a full-screen spinner on `isFetching` makes your list disappear and reappear on every background refresh. Forgetting a React error boundary around data screens — a render-time throw (bad data shape, undefined access) crashes to a white screen with zero recovery path, and RN has no browser-devtools equivalent to explain what happened to the user.

**Prove it:** Build a screen that fetches a remote list with proper loading/empty/error UI, persists the user's last filter across app restarts, and performs one mutation with an optimistic update that rolls back on failure.

---

## Level 5 — Lists and Rendering Performance

**Capability:** Reach for `FlatList`/`SectionList` instead of mapping over `ScrollView` for non-trivial data; supply a stable `keyExtractor`; memoize items; provide `getItemLayout`; understand and tune windowing; avoid inline function/object props in list paths; measure before optimizing.

**Cluster:** FlatList/SectionList virtualization, keyExtractor and stable keys, item memoization, getItemLayout, windowing knobs, avoiding inline functions/objects in render, measuring re-renders, choosing a higher-performance list when scale demands it.

### Teaching

Picture a library with ten thousand books: a naive librarian pulls every book onto the floor before a visitor can see anything — slow and a mess. A smart librarian keeps almost everything shelved and only pulls the dozen near the patron's current position, returning passed books and fetching upcoming ones as the patron walks. That's exactly **virtualization** — `FlatList` keeps only a window of rendered items alive, recycling as the user scrolls, so memory and render work stay proportional to viewport, not dataset size.

The second half of the intuition is re-renders: every parent re-render re-invokes every function it contains. An inline arrow function passed as `renderItem` is a brand-new function object every render; React sees a new reference and re-renders the child even if the underlying data is byte-identical. Multiply by hundreds of items and you drop frames before the user scrolls a single pixel. **Render economy** means being miserly about two separate things: how many items exist in the view hierarchy at once (virtualization), and how often each existing item updates when nothing actually changed (memoization).

**FlatList mechanics:** it wraps `VirtualizedList`, which wraps `ScrollView` with windowing. Key knobs: `initialNumToRender` (items rendered before first paint), `windowSize` (a viewport-height multiplier — default around 21, verify current docs — defining the total render window centered on scroll position), `maxToRenderPerBatch` (items added per scroll-triggered batch). Items scrolling out of the window are unmounted (native views destroyed, though RN doesn't reuse view instances the way Android's RecyclerView does — React *element* creation is still much cheaper than the initial native view creation, so it wins anyway).

**Keys and reconciliation:** React's reconciler matches elements between renders via `key`. A stable, unique key (a real ID) lets React reconcile with a simple map lookup. An unstable key — array index on reorderable/filterable data, or `Math.random()` — forces React to treat every render as though all items are brand new, destroying and recreating views for no reason. Index keys are only safe for genuinely static, never-reordered lists.

**Memoization:** `React.memo(Component)` short-circuits a re-render when all props are shallowly equal to their previous values. This only pays off if the props it's checking actually *are* stable — which means `useCallback(fn, deps)` for handlers (so `renderItem`/`onPress` keep the same reference across parent renders) and `StyleSheet.create` (not inline style object literals, which allocate a new object every render) for styles. `React.memo` does shallow equality — if a parent recreates a data object inline on every render (e.g., from an ad-hoc `.map()` transform), each item prop is a "new" reference every time regardless of whether the values changed, and memoization silently does nothing. Fix by keeping the data array itself a stable reference (from a query cache, or wrapped in `useMemo`).

**`getItemLayout`:** normally `VirtualizedList` measures each item's height by rendering it off-screen before it can accurately place the scroll indicator or support `scrollToIndex`. If every item has a fixed (or formulaically predictable) height, `getItemLayout` supplies offset and height directly from the index, without measuring — this unlocks instant, accurate `scrollToIndex` and removes measurement overhead. If heights genuinely vary, don't fake this — let the list measure, or your scroll indicators and `scrollToIndex` will land wrong.

**The measurement-first workflow:** add a render counter (`useRef` incremented on every render, displayed in `__DEV__`) to your item component and scroll — if items at the top re-render while you scroll the middle, that's a prop-stability problem, not a virtualization problem, and needs fixing first. Use the in-app **Perf Monitor** (shake device / Cmd+D) for a rough JS FPS / UI FPS read, and the **React DevTools Profiler** for precise per-component render timing. Only then apply fixes in order: switch `ScrollView`+`.map()` to `FlatList` if you haven't; stabilize `keyExtractor`; wrap items in `React.memo`; stabilize `renderItem` and callbacks with `useCallback`; move styles into `StyleSheet.create`; add `getItemLayout` for fixed heights; tune windowing knobs *only if measurement showed a specific bottleneck*; handle images correctly (explicit dimensions always, a caching image library like `expo-image` or `FastImage` instead of core `Image` for lists of hundreds+, avoid `resizeMode: 'contain'` in tight cells since it triggers more layout recalculation than `cover`/`stretch` with fixed dimensions); re-measure.

**FlashList** (`@shopify/flash-list`) is the community answer when full `FlatList` optimization still doesn't hit your frame-rate target — it *reuses* component instances rather than mounting fresh ones on recycle, which is a fundamentally different and more aggressive model. It requires `estimatedItemSize` (or `getItemLayout`) and strict discipline: item components must be purely data-driven with zero instance-level side effects (timers, subscriptions), because the same component instance gets handed new data as it recycles.

### Pitfalls worth internalizing now
Array index as key on reorderable/filterable data (items appear in wrong positions or animate wrong after a filter). Nesting `FlatList` inside `ScrollView` (explicit console warning; breaks Android scroll behavior; if you need a header, use `ListHeaderComponent`, not a wrapping ScrollView). Expecting `React.memo` to help when the data objects themselves are recreated every render (fix the data source's stability, not the memo). Wrong or incomplete `getItemLayout` math that ignores separators or section headers (scroll indicators jump, items overlap). Enabling `removeClippedSubviews` on iOS without testing — it's an Android-targeted GPU optimization that can cause disappearing/blank items on iOS; gate it with `Platform.OS === 'android'`. Calling `scrollToIndex` on a large list with no `getItemLayout` (explicit warning, wrong landing position). Over-optimizing before measuring — memoization's comparison overhead is not free, and wrapping a single cheap `Text` element in `React.memo` can cost more than it saves. Switching to FlashList without reading its recycling constraints (instance-level state/timers break silently on recycle).

**Prove it:** Take a janky list of thousands of items with images and make it scroll smoothly — diagnose the wasted re-renders, add memoization and stable keys, and demonstrate the before/after with a frame-rate or render-count measurement.

---

## Level 6 — Platform Differences and the Expo-vs-Bare Decision

**Capability:** Use `Platform.select` and platform-specific file suffixes deliberately, respect per-platform UX conventions, and make a defensible, informed decision between the Expo managed workflow and the bare workflow for a given project.

**Cluster:** Platform.select and platform-specific files, per-platform UI/permission/back-button conventions, managed vs bare tradeoff, config plugins and prebuild, choosing runtime/tooling for a project's native-dependency needs.

### Teaching

Think of RN's cross-platform promise like a good bilingual translator: not identical sentences in both languages, but sentences that mean the same thing expressed in each language's own idiom. "Cross-platform" means your *intent* travels the boundary, not that pixels are byte-identical. iOS and Android are genuinely different systems with users who've internalized years of platform convention — ignore that and you get an app that feels subtly foreign on both.

**Three branching primitives, different granularity:** `Platform.OS` is a plain string (`'ios'`/`'android'`/`'web'`) for boolean logic. `Platform.select({ ios: ..., android: ... })` is a dictionary lookup that works for any value type — numbers, style objects, even component references — cleaner than an if-chain for single values. **Platform-specific file extensions** (`Component.ios.tsx` / `Component.android.tsx`) are the right tool when divergence is large enough that a single file gets unreadable — Metro resolves the correct one automatically at import time, with zero runtime branching, and each platform only bundles what it needs. Rule of thumb: single value differs → `Platform.select`; a logic block differs → `Platform.OS` conditional; the whole component/screen differs → platform files; shared logic with different UI → a shared hook plus platform-specific view files.

**Where the platforms genuinely diverge**, not just cosmetically: **navigation** — Android has a system back gesture/hardware button requiring explicit `BackHandler` listeners on screens where default behavior is wrong (with mandatory `.remove()` cleanup in the effect's teardown, or listeners stack across remounts); iOS's swipe-back is handled by the navigator and has no `BackHandler` equivalent at all. **Safe areas** — inset *values* differ per device/platform even though `react-native-safe-area-context` abstracts the API; never hardcode a pixel offset, always query at runtime. **Permissions** — iOS permissions are one-shot: deny once and you cannot re-prompt in-app, you must send the user to Settings; Android has a "don't ask again" state but permits re-requesting before that point. Code handling only the happy path works on Android and silently breaks on iOS — every permission-gated feature needs explicit denied *and* permanently-denied handling. **Typography** — iOS defaults to San Francisco, Android to Roboto, and font-weight ladders don't map 1:1 between them. **Shadows** — iOS uses `shadowColor`/`shadowOffset`/`shadowOpacity`/`shadowRadius`; Android uses the single `elevation` integer; each platform silently ignores the other's properties, so you set both or ship flat cards on one platform. **Keyboard behavior** — `KeyboardAvoidingView`'s `behavior` prop wants `'padding'` on iOS, usually `'height'` on Android. **Status bar** — Android lets you set background color and icon style; iOS only lets you control icon style (the bar itself is transparent).

**The Expo managed workflow** is renting a furnished apartment: `npx create-expo-app` puts Expo in charge of the native layer — you write JS/TS, EAS Build compiles the native project on Expo's servers, you never open Xcode or Android Studio. The value is the curated Expo SDK (camera, location, sensors, secure storage, etc., pre-integrated into Expo Go and managed builds) — as long as your native needs are covered, you ship faster and avoid a whole class of native-config bugs. **Config plugins** are JS functions that transform `app.json`/`app.config.js` into real native project modifications during `expo prebuild`, letting managed apps configure native behavior (most third-party libraries ship their own plugin) without touching native files. **Prebuild** (`npx expo prebuild`) is the command that actually generates `ios/`/`android/` from your config — run it, and if you then commit and start editing those directories yourself, you've entered the bare workflow, one-way.

**The bare workflow** is owning a house: `ios/`/`android/` are committed and yours to maintain — `pod install`, Gradle tweaks, signing yourself — in exchange for being able to use any native library including ones with no config plugin. Critically, **bare doesn't mean no Expo** — Expo SDK packages and EAS Build both still work fine in bare projects; you only lose the "Expo fully owns the native layer" guarantee. Plain React Native CLI (Expo not involved at all) is the extreme end, trading away EAS Build and the curated SDK for the smallest possible abstraction.

**Making the call is a capability audit, not a taste preference:** list every native capability the app needs today *and* on the roadmap, check Expo SDK docs for each (supported out of the box / via config plugin / not supported — bare required), and if anything in that third bucket is on the critical path, start bare; otherwise start managed and revisit at the first real wall. Write a one-page decision record (an ADR: context, decision, consequences, alternatives considered) so future teammates understand why. Doing this audit *before* the first line of app code beats discovering the wall three screens in.

### Pitfalls worth internalizing now
Piling `Platform.OS` conditionals inside a single shared component past two or three branches instead of splitting into platform files (extract shared logic to a hook, split the UI). Hardcoding status bar height or safe-area insets as magic numbers (always `useSafeAreaInsets()`). Forgetting `BackHandler` listener cleanup on unmount (handlers stack, fire multiple times per back press after remount). Starting managed and hitting a native-dependency wall mid-project, forcing a disruptive mid-project `prebuild`/eject that suddenly requires Xcode/Android Studio for every developer (do the capability audit first). Applying only iOS shadow properties and shipping flat Android cards. Treating `expo eject` (a legacy command) as the current path to bare — it's `npx expo prebuild` now; any doc mentioning `eject` is a signal it may be outdated. Testing only in simulators/emulators, which don't accurately model home-indicator behavior, some safe-area insets, camera, biometrics, or real permission dialogs — gate permission- and layout-sensitive features on a real-device test. Assuming bare means losing Expo libraries entirely (it doesn't — default to Expo SDK packages for anything they cover, even in bare).

**Prove it:** Write up a one-page decision record for a hypothetical app choosing managed vs bare — list the native capabilities it needs, map each to whether it's supported out of the box — then implement one screen that legitimately diverges in behavior between iOS and Android.

---

## Level 7 — Gestures and Animation with Reanimated

**Capability:** Understand the JS-thread/UI-thread split and why it causes jank; write Reanimated worklets that run entirely on the UI thread; compose gestures with Gesture Handler; interpolate shared values into smooth animated styles; diagnose and fix dropped frames.

**Cluster:** UI-thread vs JS-thread distinction, Reanimated shared values and worklets, the Gesture Handler API, driving animations off the JS thread for 60fps, interpolation, composing gestures.

### Teaching

Imagine painting a portrait while someone keeps interrupting with questions — every interruption stops your brush, and if they talk fast enough the painting visibly stutters. That's exactly what happens when you drive animation with `setState`: the JS thread is your painter, and every render cycle, network callback, or event handler is an interruption competing for a ~16ms frame budget that JS routinely blows. Now imagine hiring a second painter who works in a silent room next door: you describe the animation once — "start here, end there, spring constant X" — and that painter runs uninterrupted no matter how loud your room gets. That second painter is the **UI thread**; the description is a **worklet**; the variable both painters share to coordinate is a **shared value**.

**Two threads, historically one bridge:** JS executes on a background JS thread; native UI draws on the main/UI thread. In the old architecture these talked over an asynchronous, serializing bridge — every animation frame driven from JS paid a serialization round-trip cost even in the best case, and dropped frames under bridge congestion in the worst. **Reanimated** solves this by compiling small annotated JS functions called **worklets** to run directly on the UI thread, never crossing the bridge during the animation loop. **Gesture Handler** solves the touch-input half: it replaces RN's default JS-routed touch system with native recognizers (`UIGestureRecognizer` on iOS, `GestureDetector` on Android) that report gesture state directly to worklets — again, no bridge round-trip.

**Shared values** are the JS↔UI synchronization primitive: `useSharedValue(initial)` creates one; reading/writing `.value` from JS looks synchronous but is really a shared slot both sides can access — a gesture handler updates it on the UI thread while Reanimated reads it, with zero round-tripping. **`useAnimatedStyle(() => {...})`** wraps a worklet that re-runs on the UI thread every time a referenced shared value changes, applying the resulting style directly to the native view with zero JS involvement mid-animation. **Animation functions** (`withSpring`, `withTiming`, `withDecay`, `withSequence`, `withRepeat`) are assigned to a shared value's `.value` — `sharedValue.value = withSpring(0)` doesn't set the value to zero immediately, it tells the UI-thread runtime to animate toward zero using spring physics, consumed frame-by-frame on that thread. **`interpolate`** maps an input range to an output range — e.g. derive fading opacity from the same translation driving a card's horizontal position, so both stay perfectly synchronized without explicit coordination. `Extrapolation.CLAMP` prevents the interpolated value from overshooting when the input exceeds the defined range.

**Gesture Handler's composable API:** `Gesture.Pan().onUpdate(e => {...}).onEnd(e => {...})` — callbacks are automatically treated as worklets. Compose with `Gesture.Race`, `Gesture.Simultaneous`, `Gesture.Exclusive` for conflict resolution between nested recognizers (a pan gesture inside a ScrollView is the classic case, requiring `.simultaneousWithExternalGesture(scrollRef)` to make both cooperate). Wrap the target with `<GestureDetector gesture={composed}>`, and the whole tree must sit inside a root-level `<GestureHandlerRootView>` — forgetting this is the single most common setup mistake: taps still work, but Pan/Pinch are silently swallowed.

**`runOnJS`** is the deliberate escape hatch: you cannot call a JS-thread function (a `setState` call, a navigation action, a Redux dispatch) directly from inside a worklet — wrap it as `runOnJS(myJsFunction)(arg)`, which schedules an asynchronous call back to the JS event loop. This is also how you bridge a completed animation (e.g., a dismiss gesture crossing its threshold) back into a React state update. The conceptual leap this level demands: accept that worklet code runs in a restricted environment — no arbitrary JS APIs, no closing over ordinary mutable JS-thread state — rather than as ordinary component code.

**Setup requirements:** the Reanimated Babel plugin (`react-native-reanimated/plugin` in `babel.config.js`, must come after preset transforms) transforms `'worklet'`-annotated functions so the runtime can serialize and relocate them to the UI thread — skip it and you get a cryptic runtime error, or worse, silent JS-thread execution that only reveals itself as stutter under load. Import `Animated` from `react-native-reanimated`, never from `react-native` — Reanimated's own `Animated.View`/`Animated.Text` are the only things that accept `useAnimatedStyle` output.

### Pitfalls worth internalizing now
Forgetting the Babel plugin (cryptic worklet errors, or an animation that silently drives from JS and stutters under load — the giveaway is that it *works* on an idle simulator). Missing `GestureHandlerRootView` (Pan/Pinch swallowed, taps still fine). Calling a JS function directly from inside a worklet instead of wrapping with `runOnJS` (TypeError or silent no-op). Reading `.value` directly inside JSX to drive conditional rendering — shared values are not reactive to React's render system, so this gives a stale snapshot at render time, not a live subscription; use `useDerivedValue`/`useAnimatedReaction` + `runOnJS` to bridge back to real React state instead. Importing `Animated` from `react-native` core instead of Reanimated (styles silently fail to apply, no error thrown). The naive PanResponder + `setState({x: event.dx})` approach — tracks fine on an idle simulator, stutters badly on a real device under any JS load, which is the entire reason Reanimated exists. Misunderstanding `withSpring`'s config — it's physics parameters (`damping`, `stiffness`, `mass`), not a duration; higher damping = less oscillation, lower stiffness = slower, typical "snappy" values are damping 15–25 / stiffness 150–300. Composing conflicting gestures (pan inside a ScrollView) without explicit `Gesture.Simultaneous` or `.simultaneousWithExternalGesture` — one or the other silently stops working.

**Prove it:** Build a swipe-to-dismiss card or a draggable bottom sheet that tracks the finger in real time and springs to a resting position — and prove it stays smooth even while the JS thread is artificially busy (e.g., a `setInterval` that burns ~100ms of JS-thread time every 200ms).

---

## Level 8 — Native Modules and the New Architecture

**Capability:** Understand the legacy bridge's limitations, understand what JSI/Fabric/TurboModules/Codegen replace it with, write or bind a native module on both platforms, and reason about where crossing the JS/native boundary helps vs hurts.

**Cluster:** The legacy bridge and its serialization cost, the New Architecture (Fabric, TurboModules, JSI, Codegen), writing/binding a native module, reasoning about the JS/native boundary as feature vs liability.

### Teaching

Picture a diplomatic embassy in a foreign city: the JS engine speaks only its own language and can't touch the city directly. An embassy official needing something writes a request, hands it to a courier, who carries it to city hall, waits in line, and returns with a reply — meanwhile the official just waits. That's the **legacy bridge**: every JS-to-native call serialized to JSON, queued, shipped across an asynchronous boundary, deserialized, executed, and returned the same way. The New Architecture tears down the embassy walls and installs a direct intercom — **JSI** — letting JS hold a real C++ reference to a native object and call its methods synchronously, no paper, no courier, no queue. That shift, from serialized messages to direct object references, is the single most important thing to understand here; Fabric, TurboModules, and Codegen are what becomes possible once that intercom exists.

**The legacy bridge's hard constraints** (not bugs — fundamental consequences of the design): no synchronous calls (a value like a view's measured width had to be requested, yielded on, and picked up in a callback next turn — doing it synchronously would deadlock); no shared memory (every value had to survive as a JSON-compatible primitive, no passing a pointer to a native object); one serialization bottleneck (a burst of touch events, scroll offsets, and layout changes all competed for the same queue, and under load — exactly when you needed it least — the bridge became the frame-rate ceiling); startup cost (every native module registered itself eagerly at startup whether or not the app ever used it, so large apps paid initialization cost for dozens of unused modules before the first line of JS even ran).

**JSI** is a lightweight C++ abstraction over any JS engine (V8, Hermes, JSC) letting native code create JS-visible objects with real methods, and letting native call into JS synchronously too. The critical property: JSI objects are not serialized — a JSI `HostObject` reference held in JS is a real C++ pointer the JS engine can inspect and call directly. This enables two previously-impossible things: synchronous native calls returning a value in the same call frame (no callback or Promise required, though you still use Promises for genuinely async work), and shared ownership — native objects passed by reference across the boundary, which is how Fabric lets the JS reconciler directly manipulate C++ shadow nodes without a separate shadow-thread sync cycle.

**TurboModules** are native modules built on JSI, differing from the old `NativeModules` pattern in three ways: lazy initialization (instantiated only on first JS request — an app with fifty native modules stops paying for all fifty at startup); a typed interface enforced by **Codegen** (you write a Flow/TypeScript spec file, Codegen generates the C++/ObjC/Java glue, catching JS/native mismatches at build time instead of blowing up at runtime on a specific code path); and direct JSI binding (the generated class implements `jsi::HostObject`, so JS holds a direct reference with no queuing).

**Fabric** is the new rendering system replacing the old UIManager-based renderer: instead of batched JSON commands over the bridge, the React reconciler (now a C++ shadow-tree computation) interacts with native view descriptors directly via JSI. Practical effects: synchronous layout measurement (`measure` can return immediately instead of via callback), concurrent-rendering compatibility (React's `useTransition` and friends work because the renderer can pause/interrupt/resume without a serialization lock), and event dispatch from any thread without the old main-thread bottleneck.

**Codegen** is the build-time step making all of this safe: you write a typed spec, Codegen produces a C++ abstract base class, type-checked native signatures, and any needed marshaling helpers. The spec file is the contract — a mismatched native implementation fails the build rather than crashing a user's device on a code path nobody tested.

**Writing a TurboModule** (workflow sketch): write a JS spec (`interface Spec extends TurboModule { getModelName(): string }`, exported via `TurboModuleRegistry.getEnforcing<Spec>('DeviceInfo')` — the enforcing variant throws a clear error at startup if no matching native module registers, rather than a silent null); register Codegen in `package.json`'s `codegenConfig`; implement the iOS side in Objective-C/Swift (a class conforming to the generated spec protocol, instantiating the generated `...SpecJSI` C++ class); implement the Android side in Kotlin/Java (a class extending the generated spec, registered via a `ReactPackage`); then call it from JS — synchronously, no `await`, if it's a sync method. Where the underlying work is genuinely async, both the spec and native implementation return a `Promise` instead.

**Reasoning about the boundary as feature vs liability:** JSI makes crossing cheap, not free — every cross-boundary call still invokes a real C++ dispatch. Calling a native method 60 times per second inside an animation worklet (reasoning "it's synchronous now, so it's fast") is a common New-Architecture-era mistake; the fix is to fetch once, cache on the JS side, and only re-fetch when something genuinely changes. The boundary helps when it offloads real work (heavy computation, platform SDK access) and hurts when it's crossed reflexively in a hot path.

### Pitfalls worth internalizing now
Mismatched module names across the JS spec string, the Android `NAME` constant, and the class iOS's `RCT_EXPORT_MODULE()` resolves to — a single-character mismatch silently fails to bind with a cryptic "module not found" error (define the name once, copy it exactly everywhere). Calling native APIs that require the main/UI thread from a background thread — JSI does not automatically marshal calls to the right thread; you still need `dispatch_async(dispatch_get_main_queue(), ...)` on iOS or `UiThreadUtil.runOnUiThread(...)` on Android. Forgetting to rebuild natively after a spec change — Codegen output is a build artifact, and a stale native build can compile fine against an outdated interface while your JS spec has already moved on. Using the old `NativeModules.YourModule.method()` pattern in a New-Architecture project — it still works via a bridge-emulation compatibility layer, but you lose synchronous calling and the performance benefit you think you're getting. Over-crossing the boundary in hot paths (render functions, list-item renders, animation worklets) just because it's now synchronous — synchronous isn't free; profile before assuming. Ignoring backward compatibility if you're authoring a library for others who may not be on the New Architecture yet (the community pattern is a small adapter shim detecting which architecture is active). Assuming every third-party native dependency already supports the New Architecture — audit before enabling it in an existing app; unsupported libraries need the bridge-interop layer, which has limitations and may be deprecated later.

**Prove it:** Expose one piece of native functionality (a device sensor or a third-party SDK) to JS through a TurboModule-style interface, and explain in plain English what JSI changed versus the old asynchronous bridge.

---

## Level 9 — Debugging, Profiling, and Production Observability

**Capability:** Use the modern JS debugger, profile the JS and UI threads separately and distinguish which is at fault, inspect native crashes, wire up source-mapped production error reporting, and triage a regression from real users' devices you can't touch.

**Cluster:** Modern debugging tooling, profiling JS and UI threads, native crash inspection, source-mapped crash/error reporting in production, performance monitoring, structured logging.

### Teaching

Picture a patient walking into a doctor's office and saying only "I feel awful" — no symptoms, no vitals. A good doctor doesn't guess; they measure temperature, blood pressure, pulse, form a hypothesis, confirm it, then treat. "It's slow" and "it crashes sometimes" are symptoms a user hands you, not diagnoses — your job is converting them into a reading on an instrument, locating the actual cause in code, and fixing that rather than the problem you imagined. RN gives you three distinct instrument panels answering three different questions, and conflating them causes misdiagnosis: **the debugger** answers "what is the program doing right now?"; **the profiler** answers "where is the time actually going?"; **production observability** answers "what happened on a device I can't reproduce locally?"

**The two-thread model, reprised for debugging:** JS thread jank means your JavaScript is doing too much between frames (heavy computation, unnecessary re-renders, synchronous I/O) while the UI thread idles waiting for instructions. UI thread jank means the native rendering pipeline itself can't keep up (complex compositing, expensive shadow calculations, off-screen rendering) even though JS finished its work. These require different tools — a JS profiler tells you nothing about UI-thread stalls, and tracing the native pipeline won't reveal a runaway `useEffect`. Check the **Perf Monitor**'s JS FPS / UI FPS split first, before opening any profiler, to know which instrument to reach for.

**Source maps and symbolication:** in dev, Metro serves an unminified bundle with source maps mapping bundle lines back to your real TypeScript/JSX. In production, the bundle is minified and its source maps are kept separately, uploaded to your crash-reporting service rather than shipped in the app. This is the whole mechanism of production observability: the app sends a minified stack trace, the reporting service re-symbolizes it against the uploaded map for that exact release, and you see real file/line info instead of `bundle.js:1:34829`.

**Two fundamentally different failure classes:** **JS exceptions** — unhandled Promise rejections, errors past a React error boundary, calling a method on `undefined` — happen in JS-land, catchable with Sentry/Bugsnag/Datadog, symbolicated via bundle source maps. **Native crashes** — segfaults, ObjC/Kotlin exceptions including third-party native module bugs — terminate the process immediately; iOS collects `.ips` crash logs, Android collects vitals crash logs, and crash SDKs install signal handlers before the crash to capture and upload on next launch. These are symbolicated differently — dSYM files on iOS, ProGuard/R8 mapping files on Android. The distinction matters because the fix path differs completely: a JS error is a TypeScript code change; a native crash usually means a bug in a native module or a misused native API needing a workaround or upgrade.

**The modern debugger story:** historically RN debugging ran through Chrome DevTools over a remote WebSocket, which switched the JS runtime to V8 during debugging — a mismatch from the production Hermes runtime that caused debug-only-visible or production-only-visible bugs. The modern approach connects the debugger directly to the actual Hermes engine running in the app, so you're debugging the real production runtime, not a surrogate. React DevTools connects separately to inspect the component tree, props, state, hooks, and can trigger re-renders. Flipper adds an optional plugin architecture on top (network inspection, layout inspection, crash log viewing).

**The end-to-end diagnostic procedure:** reproduce the report in dev without profiling yet; classify (crash vs stutter/hang; if crash, JS red-screen vs silent native termination) — classification dictates the next tool; add temporary `console.log`/`console.time`/`console.timeEnd` logging (cheap, remove before shipping); open the dev menu and attach React DevTools and/or set a `debugger;` breakpoint (remove before committing); wrap major screen subtrees in an **Error Boundary** (`getDerivedStateFromError` + `componentDidCatch`) so one component's crash doesn't take the whole UI down and you get a recovery path plus a reporting hook; enable the Perf Monitor to see which thread (JS vs UI) is actually suffering; if JS, use the Hermes profiler (via dev menu "Start Profiling," loadable in Chrome DevTools or Flipper) to find functions with large self-time (doing expensive work themselves) vs large total-time-small-self-time (calling expensive children) vs unexpectedly-repeated calls (over-rendering); if UI, switch to Xcode Instruments (Time Profiler, Core Animation) or Android Studio Profiler — these show native stack traces and rendering timelines, revealing things like excessive `overflow: hidden` layers or expensive iOS shadow properties.

**Wiring production observability:** install a crash SDK (Sentry is the ecosystem default, with first-class Expo support and CLI-managed source-map upload); initialize it before any other app code runs so its crash handlers install first; make source-map upload part of the automated build pipeline, not a manual step, tagged to a unique release identifier (version + build number) per build so a crash from build 47 fetches build 47's map; add user context, tags, and **breadcrumbs** (structured trail entries for user actions/screen transitions/API responses) so a crash report reads as "TypeError in checkout, 847 users on iOS 17.4, after tapping Place Order with an empty cart" instead of a bare stack trace; build a structured logger that mirrors `console.log`/`warn`/`error` in dev but forwards breadcrumbs/exceptions to the crash service always; and verify the entire pipeline end to end by triggering a deliberate test exception and confirming it arrives symbolicated in your dashboard — before, not after, your first real production crash.

### Pitfalls worth internalizing now
Profiling in development mode — dev bundles include prop-types validation, strict-mode double-invocation, and unminified code, all measurably slower than production; "it's fast in the simulator" is meaningless since simulators use your Mac's CPU with no thermal throttling. Always profile a release build on a physical device. Forgetting source-map uploads (a build ships, a crash occurs, the dashboard shows minified garbage, and you cannot retroactively symbolicate a build whose maps you never kept — make upload part of the automated pipeline, treat an un-uploaded build as a broken build). Catching errors silently in a bare `try/catch` with an empty or comment-only catch block (an observability black hole — always log even swallowed errors through your structured logger). Over-sampling in production (`tracesSampleRate: 1.0` on a high-traffic app burns your event quota with noise, not signal — start at 0.1–0.2 for traces, keep error capture at 1.0). Confusing JS-thread stalls with UI-thread stalls (if JS FPS is healthy and UI FPS is low, more memoization does literally nothing — always check the Perf Monitor split first). Missing error context (a bare stack trace tells you what broke, not what the user was doing or what state the app held — use breadcrumbs systematically). Shipping `debugger;` statements (dead weight at best, unexpected pauses if tooling happens to be attached — lint it as an error via ESLint's `no-debugger` rule).

**Prove it:** Diagnose a real performance or crash issue end to end — reproduce it, profile to find the cause, fix it — then wire up source-mapped crash reporting so the same class of bug surfaces with a readable stack trace from real users' devices.

---

## Level 10 — Build, Release Pipeline, and App Architecture Ownership

**Capability:** Own signing and credentials for both stores, author CI/CD build profiles that produce signed binaries reproducibly, understand store submission and review realities, manage staged rollouts and versioning, and know the boundary between what OTA JS updates can and cannot fix.

**Cluster:** Signing and credentials for both stores, build profiles and CI/CD, store submission and review realities, staged rollouts and versioning, OTA JS updates and their boundaries, owning end-to-end architecture and release cadence.

### Teaching

Picture a commercial flight: passengers only see the cabin (the app users download), but behind it is maintenance crews certifying the aircraft (signing), a tower coordinating takeoff slots (the stores), a dispatcher routing fuel and crew (CI/CD), and a procedure for returning to the gate with minimal disruption when something's wrong (OTA updates and staged rollouts). A solo dev "just shipping from their laptop" is the pilot who also fuels the jet and files the flight plan by hand — that works exactly once. As a team and platform count grows, the informal process breaks in embarrassing, expensive ways. This level builds the ground operation: a written, executable runbook any engineer can follow to produce a signed binary, submit to both stores, roll it out incrementally, and hot-fix a JS bug without waiting for the next store review.

**The two-track release model**, and confusing them is the single most common architectural mistake at this level: the **native binary track** — compiled `.ipa`/`.aab` files, signed with platform credentials, submitted through App Store Connect/Google Play Console, reviewed by store teams, distributed over hours to days; you cannot change native code, build-time assets, or permissions outside this track. The **JavaScript bundle track (OTA)** — because the native shell is already installed, you push a new JS bundle directly and the app loads it on next launch, no store review, minutes not days. The boundary (verify against current store policy) is roughly: JS-only logic, UI changes, and non-native-module fixes are fair game via OTA; new native permissions or native code require a binary release.

**Signing is non-negotiable cryptographic proof of authorship.** iOS needs: an Apple Developer Program membership; a distribution **certificate** (`.p12`, private key + cert pair); a **provisioning profile** (binds the certificate to a bundle ID, broader for distribution than development); and an **App Store Connect API key** (`.p8`, lets automation authenticate without a human login — downloadable only once, so store it immediately). Android needs: a **keystore** file (`.jks`/`.keystore`) generated once and kept *forever* — losing it means you cannot update your existing app on Google Play at all; you'd have to ship a new app under a new package name and lose every existing user, which is why it gets backed up to at least two secure offline locations before the first production upload; plus the key alias, store password, and key password; plus a Google Play service account JSON for API-driven uploads. All of this belongs in a real secrets manager, never in source control.

**Build profiles and environments:** most apps need at least development/staging/production, each with its own API base URL, feature flags, and analytics/crash-reporting keys (so test data doesn't pollute production dashboards) — sometimes even a separate bundle ID so staging and production coexist on one device. Native-layer values (bundle ID, deep-link scheme, native SDK keys) must be baked in at build time; JS-layer values can still be swapped via OTA later.

**CI as the single source of truth for release builds:** past one developer, local machine builds become a liability — "works on my machine" signing failures, inconsistent toolchain versions producing subtly different binaries, secrets scattered across laptops instead of a controlled vault. The fix: CI, on a clean environment, from a tagged commit, pulling credentials from a secrets manager at build time, is the *only* place that produces release artifacts. EAS Build (Expo's hosted infra, works with both managed and bare) is one path; GitHub Actions + Fastlane (self-orchestrated, `match` for iOS cert management) is another; Bitrise/CircleCI/Codemagic are hosted alternatives. This is the same managed-vs-self-hosted tradeoff from L6, now applied to the build layer.

**Two version numbers, different audiences:** the user-visible **version** (semantic, `1.4.2`, shown in stores and Settings) versus the invisible **build number** (a monotonically increasing integer the stores use to distinguish uploads — never reused, never decreased, and colliding across two developers building locally causes a rejected upload). Automate this — `autoIncrement: true` in `eas.json` or a CI run-counter — never manage it by hand across a team.

**Store submission mechanics, briefly:** iOS — archive/export a signed `.ipa`, upload to App Store Connect (Transporter or the App Store Connect API for automation), it processes then goes to review (timelines vary, check current typical times), then either manual or phased release (rolls out to a growing percentage over roughly a week, pausable). Android — build a signed `.aab` (Google's preferred format, enabling per-device optimization over `.apk`), upload via Play Console or the Play Developer API, assign to a track (internal/closed/open/production), and for production use a staged rollout monitored via Android Vitals (crash rate, ANR rate) before increasing percentage.

**OTA updates, the fast lane:** Expo Updates (pointing at EAS Update or a self-hosted server) is the dominant solution; CodePush is the non-Expo alternative (verify its current support status — Microsoft's roadmap has shifted). Mechanically: you push a bundle, it's signed and stored on a CDN, the installed app's update module checks on next launch, downloads if a *compatible* update exists, applies it the launch after that, and auto-rolls-back if the new bundle crashes on launch. The linchpin is **runtime version** — a field tying a JS bundle to the specific native binary it was built against; you must increment it whenever you ship a native change, and mismatching (sending a bundle expecting a native module that isn't present) causes crashes. OTA can fix JS logic bugs, layout problems, copy, feature flags, non-native-module library bumps; it cannot (per current store policy — verify) add native permissions, new native modules, or change binary-baked assets like the icon or splash screen.

**The release runbook** you're building toward as this level's artifact should capture, per app: the stack and environments table; where every credential physically lives; a native-binary release checklist (merge → bump version → changelog → QA on staging → tag → CI triggers → EAS build completes → EAS submit uploads → phased/staged rollout → monitor crash-free rate for 48h before 100%); a parallel OTA hot-fix checklist (confirm JS-only → fix on a hotfix branch → `eas update --branch production` → confirm in `eas update:list` → monitor error tracking for 30 minutes); and rollback procedures for both tracks.

### Pitfalls worth internalizing now
Losing the Android keystore (unrecoverable — Google Play will not accept a re-signed APK for an existing package; you'd have to ship a brand-new app and lose every existing user — the only defense is backing it up before the first production upload, treating it like the master key to your company's data). Pushing an OTA update that depends on a native change to users who haven't yet received the corresponding binary update mid-rollout (crash on launch for anyone still on the old native shell — always finish the binary rollout to 100% first, or let `runtimeVersion` act as the architectural guardrail that refuses incompatible bundles). Build-number collisions from two developers building locally (never build release artifacts locally — CI only, with `autoIncrement` or a guaranteed-unique CI counter). Secrets committed to source control (`.p12`, keystore, service-account JSON — gitignore them from day one, scan for high-entropy strings in pre-commit, rotate anything that ever touched a commit even briefly). Skipping staged rollout and shipping to 100% immediately (a race-condition crash only reproducible under production load hits your entire user base at once instead of a small percentage — default to phased release for every non-trivial change). No CHANGELOG (you can't bisect a regression against a release history you didn't record, and empty release notes attract reviewer scrutiny). Treating environment config as an afterthought a developer has to remember to set correctly (staging hitting the production API, or vice versa — bake env vars into build profiles, not human memory). Not dry-running the full pipeline (expired provisioning profile, missing Play service account permission, wrong CI runner Java version) until launch day — do a dry-run release to an internal testing track at least two weeks before your real launch.

**Prove it:** Produce a written, reproducible release runbook that takes a commit to both stores — environments/secrets, signing, automated build, submission, staged rollout, and an OTA update path for JS-only fixes — and dry-run it through at least one full build-and-submit cycle.

---

## Glossary

**Accessibility (a11y)** — Making apps usable by people with disabilities via `accessible`, `accessibilityLabel`, `accessibilityRole`, mapping to native VoiceOver/TalkBack.

**ActivityIndicator** — Built-in platform-native loading spinner component.

**Animated API** — RN core's built-in JS-thread-driven animation system; works for simple cases, superseded by Reanimated for jank-free gesture-linked motion.

**AppRegistry** — The entry point registering the root component with the native runtime (`AppRegistry.registerComponent`).

**AppState** — Reports whether the app is foreground/background/inactive.

**AsyncStorage** — Unencrypted async key-value string persistence; not for sensitive data.

**auto-linking** — Automatic native library linking on package install, eliminating manual link steps.

**bare workflow** — Expo config where you own `ios/`/`android/` directly but can still use Expo libraries and EAS.

**bridge (legacy)** — The original async, JSON-serialized JS↔native communication channel; replaced by JSI in the New Architecture.

**build profile** — A named EAS/CI configuration (dev/preview/production) specifying env vars, credentials, distribution type.

**bundle identifier** — The reverse-DNS iOS app ID; Android's equivalent is the application ID.

**codegen** — Build-time step generating typed native glue code from TypeScript/Flow specs for TurboModules/Fabric.

**code signing** — Cryptographically signing a binary so OS/stores can verify origin and integrity.

**config plugin** — A JS function that modifies native project files during `expo prebuild`.

**crash reporting** — A service (Sentry, Crashlytics) capturing and symbolicating unhandled exceptions/native crashes.

**deep linking** — Opening a specific screen via a custom-scheme or Universal/App Link URL.

**density-independent pixel (dp/point)** — A unit scaling with screen density so UI appears the same physical size across devices.

**dSYM** — iOS debug symbol file mapping compiled binary addresses back to source; required for crash symbolication.

**EAS (Expo Application Services)** — Expo's cloud platform for building, submitting, and OTA-updating.

**Expo Go** — A companion app running managed-workflow projects via QR code without a full native build.

**Expo Router** — File-system-based routing for Expo apps, built on React Navigation internally.

**Fabric** — The new rendering system using JSI to manage layout/mounting synchronously, replacing UIManager.

**FlatList** — RN's virtualized list component; renders only near-viewport items.

**FlashList** — Shopify's more aggressive drop-in FlatList replacement that reuses component instances on recycle.

**Flexbox** — RN's layout system, a Flexbox subset with `column` as the default main axis.

**functional component** — A plain-function React component; the only kind that can use hooks.

**Gesture Handler** — Native-UI-thread gesture recognition library, pairs with Reanimated.

**getItemLayout** — A FlatList prop pre-computing item height/offset for fixed-height lists, without measuring.

**Hermes** — Meta's RN-optimized JS engine; pre-compiles to bytecode for fast startup.

**hook** — A `use`-prefixed function giving function components access to state/effects/context/refs.

**JSI (JavaScript Interface)** — The C++ layer letting JS hold direct native object references and call methods synchronously; foundation of the New Architecture.

**JSX** — Syntax extension compiling to `React.createElement`; in RN describes native widgets, not HTML.

**keyExtractor** — A FlatList/SectionList prop returning a unique stable key per item, for reconciliation.

**managed workflow** — The Expo mode where Expo owns the native directories entirely.

**memoization** — Caching computed results/component output to skip unnecessary work (`React.memo`, `useMemo`, `useCallback`).

**Metro** — RN's default bundler; resolves modules, transforms JSX/TS, generates source maps.

**native module** — Native code exposed to JS to reach platform APIs RN doesn't expose by default.

**native stack navigator** — A React Navigation stack backed by real native navigation primitives.

**new architecture** — The collective name for Fabric + TurboModules + JSI + codegen, replacing the async bridge.

**optimistic update** — Updating UI immediately as if a mutation succeeded, rolling back on server error.

**over-the-air (OTA) update** — Delivering a new JS bundle directly to installed apps, bypassing store review.

**Platform.select** — A dictionary-style utility returning the current platform's value from a map.

**prebuild** — `expo prebuild`; generates native `ios/`/`android/` directories from Expo config.

**Pressable** — The modern flexible touchable component, superseding TouchableOpacity/Highlight/NativeFeedback.

**provisioning profile** — An Apple file binding a cert to an App ID and device set / distribution method.

**query invalidation** — Marking a cached query stale so it refetches on next use (TanStack Query).

**React Navigation** — The dominant third-party navigation library, providing stack/tab/drawer navigators.

**Reanimated** — Runs animation logic on the UI thread via worklets, avoiding JS-thread round-trips.

**renderer** — The part of React translating the virtual tree into platform views (Fabric, for RN).

**route params** — Serializable data passed to a destination screen at navigation time.

**SafeAreaView** — Insets content to avoid notches, status bars, home indicators (best from `react-native-safe-area-context`).

**secure storage** — Encrypted keychain/keystore-backed key-value storage for sensitive values.

**server cache** — The in-memory store a data-fetching library (TanStack Query, SWR) manages for fetched responses.

**shadow node** — Yoga's internal layout-node representation, computed off the main thread.

**shared value** — A Reanimated value readable/writable synchronously from both JS and UI threads.

**source map** — Maps minified production code back to original source, for readable crash traces.

**stack navigator** — A push/pop screen-history navigation pattern with native back-gesture behavior.

**staged rollout** — Gradually delivering a new version to an increasing percentage of users.

**StyleSheet** — RN's style-definition API (`StyleSheet.create`), validated at dev time.

**tab navigator** — A persistent tab-bar navigation pattern with independent per-tab state.

**Text** — The only RN component that can render string content.

**TurboModule** — A JSI-backed native module: lazy, typed via codegen, capable of synchronous calls.

**UI thread** — The native main thread responsible for drawing frames and handling touch.

**Universal Link / App Link** — HTTPS-based deep linking, more reliable than a custom URI scheme.

**useWindowDimensions** — A reactive hook for current window size, re-rendering on rotation.

**View** — The universal RN layout container, the substitute for `<div>`.

**VirtualizedList** — The low-level list component underlying FlatList/SectionList.

**virtualization** — Rendering only currently-visible list items, recycling as the user scrolls.

**worklet** — A JS function compiled to run directly on the UI thread via Reanimated's Babel plugin.

**Yoga** — The C++ Flexbox layout engine RN uses internally.

---

*This lesson consolidates the React Native — Cross-Platform Mobile 10-level ladder (concepts.md, rubric.md, dictionary.md, and all ten lesson files) into one standalone teaching document. As with all fast-moving frameworks: verify exact current syntax, defaults, and library names against official docs (reactnative.dev, docs.expo.dev, reactnavigation.org) before shipping real code from anything above.*
