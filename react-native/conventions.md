# React Native Conventions

> The rules a strong mobile team enforces in code review. This file assumes the React conventions already apply — components, hooks, state architecture, TypeScript, testing philosophy. What follows is only what is genuinely different because the renderer is not a browser. Written against React Native 0.76+ with the New Architecture (Fabric, TurboModules, bridgeless) on by default; version-dependent claims are marked.

The recurring failure mode on React Native teams is a web engineer applying web instincts to a platform that shares a language and almost nothing else. There is no DOM, no cascade, no `window`, no garbage-collected tab to bail you out, and a user who sees dropped frames rather than a slow page.

## Core components and the absence of a DOM

**There is no `div`, no `span`, no `p`.** The primitives map to real native views: `View` (a `UIView` / `android.view.View` laid out by Yoga), `Text`, `Image`, `ScrollView`, `TextInput`, `Pressable`. Anything not in that list is a library or a native module you own.

**All text must be inside `<Text>`.** A bare string inside a `View` throws at runtime on both platforms. Why: `Text` is the only primitive backed by a native text node; a `View` has no notion of a text child.

```tsx
// Bad — runtime error: "Text strings must be rendered within a <Text> component"
<View>Total: {amount}</View>
// Good
<View><Text>Total: {amount}</Text></View>
```

**`Text` nests and inherits; `View` does not.** Style inheritance exists only inside a `Text` tree — a nested `Text` inherits font family, size and colour from its parent `Text` and from nowhere else. There is no global stylesheet and no cascade. Put shared typography in a `Text` wrapper component, not in a "global style".

```tsx
export function Body({ style, ...rest }: TextProps) {
  return <Text {...rest} style={[styles.body, style]} />
}
```

**`Pressable` over `TouchableOpacity`, and never `onPress` on a `View`.** `Pressable` is the current primitive and exposes pressed state, `hitSlop` and `delayLongPress`. A `View` has no press semantics and no accessibility role.

```tsx
<Pressable
  onPress={save}
  hitSlop={8}
  accessibilityRole="button"
  accessibilityLabel="Save invoice"
  style={({ pressed }) => [styles.btn, pressed && styles.btnPressed]}
/>
```

**Minimum touch target 44x44 points (iOS HIG) / 48dp (Material).** Use `hitSlop` to reach it rather than padding that distorts the layout.

**`Image` needs explicit dimensions for local and remote sources alike.** A remote image with no width and height collapses to zero until it loads, then reflows. Use `expo-image` or `react-native-fast-image` when you need caching, priorities and transitions.

**`SafeAreaView` from `react-native-safe-area-context`, not from `react-native`.** The core one is iOS-only and does not handle Android display cutouts. Prefer `useSafeAreaInsets` and apply padding where you want it, because `SafeAreaView` applies insets on all four edges and usually fights your layout.

```tsx
const insets = useSafeAreaInsets()
<View style={{ paddingBottom: insets.bottom + 12 }} />
```

## Styling

**`StyleSheet.create` for anything static.** It gives you type-checked style keys and a stable identity across renders, which matters when styles feed into memoised components. Inline object literals are acceptable only for values that genuinely vary per render, and even then prefer an array `[styles.base, { width }]`.

**There is no cascade and no selectors.** No descendant styling, no pseudo-classes, no media queries. Variation is expressed by composing style arrays and by props. Accept it rather than importing a CSS-in-JS library that pretends otherwise.

**No shorthand properties.** `padding: 8` works, but there is no `margin: '0 auto'`, no `background: red url(...)`, no `border: 1px solid`. Write the longhand: `borderWidth`, `borderColor`, `borderStyle`.

**No units, and no strings for numbers.** Values are density-independent pixels as plain numbers. Percentage strings work for `width`, `height` and flex-basis; `em`, `rem`, `vh` and `vw` do not exist.

**`flexDirection` defaults to `column`, and `flex: 1` means "fill the parent".** This is the single most common source of "my layout is empty" — a screen container without `flex: 1` collapses to its content.

| Property | Web default | React Native default |
|---|---|---|
| `flexDirection` | `row` | `column` |
| `alignContent` | `stretch` | `flex-start` |
| `flexShrink` | `1` | `0` (Yoga default; RN sets `1` on `Text` in some paths) |
| `position` | `static` | `relative` |
| `boxSizing` | `content-box` | always border-box |

**`gap`, `rowGap` and `columnGap` are supported** (0.71+) and are preferable to margin hacks between list items — margins collapse nowhere and the last-child margin problem is real.

**Shadows are platform-split, and you must set both.** iOS uses `shadowColor`, `shadowOffset`, `shadowOpacity`, `shadowRadius`; Android uses `elevation`, which also controls z-ordering and ignores your shadow colour on older versions. A card with only `elevation` is flat on iOS; a card with only `shadow*` is flat on Android.

```ts
const card = StyleSheet.create({
  base: {
    backgroundColor: '#fff',
    borderRadius: 12,
    ...Platform.select({
      ios: {
        shadowColor: '#000',
        shadowOffset: { width: 0, height: 2 },
        shadowOpacity: 0.12,
        shadowRadius: 8,
      },
      android: { elevation: 3 },
    }),
  },
})
```

**`overflow: 'hidden'` does not clip on Android in every case**, particularly with `elevation`. If you need a clipped rounded image, put `borderRadius` on the `Image` itself.

**Never set `zIndex` and expect Android to obey it in isolation.** On Android, `elevation` wins for sibling ordering. Order in the tree is the reliable mechanism.

**Fonts, borders and hairlines.** Use `StyleSheet.hairlineWidth` for one-device-pixel dividers. `fontWeight` numeric strings behave differently across platforms for custom fonts — ship a named family per weight (`Inter-SemiBold`) rather than relying on synthetic weights.

**Design tokens live in one module and are imported.** No magic numbers in components. A `theme.ts` exporting spacing, radii, colours and type scale, consumed through a hook when it must respond to colour scheme.

## Layout with Yoga

**Yoga is a flexbox implementation, not the browser's.** It is close enough to lull you, and different enough to bite: no grid, no floats, no `position: fixed`, no `position: sticky`. `position: 'absolute'` positions against the nearest ancestor with a `position` set — which, since the default is `relative`, is effectively the parent.

**Absolute children do not contribute to their parent's size.** A parent that only contains absolutely positioned children measures zero.

**Percentage heights need a parent with a resolved height.** As on the web, but you will hit it more often because there is no viewport-sized document by default.

**Text truncation is `numberOfLines`, not CSS.** `numberOfLines={1}` plus `ellipsizeMode`. A `Text` inside a `row` will push its siblings out unless you give it `flex: 1` or `flexShrink: 1` — the commonest layout bug after the missing `flex: 1` container.

```tsx
<View style={{ flexDirection: 'row', alignItems: 'center' }}>
  <Text numberOfLines={1} style={{ flex: 1 }}>{title}</Text>
  <Badge/>
</View>
```

**Do not measure with `onLayout` when a style will do.** `onLayout` fires after layout, so any state you set from it causes a second pass and a visible jump. Reserve it for genuinely dynamic measurement, and debounce nothing — it already fires only on change.

## Platform differences

**`Platform.select` for values, `Platform.OS` for branches, and file extensions for anything structural.** Metro resolves `Component.ios.tsx` and `Component.android.tsx` automatically from `import Component from './Component'`. Use the file split when the two implementations genuinely diverge; use `Platform.select` for a few tokens. A component riddled with `Platform.OS === 'ios' ?` is two components.

```
DatePicker.tsx        # shared types + a re-export barrel is NOT needed
DatePicker.ios.tsx
DatePicker.android.tsx
DatePicker.types.ts   # shared props type, imported by both
```

**`Platform.Version` is a number on Android (API level) and a string on iOS.** Compare accordingly, or you will ship a broken feature gate.

**Behaviour that differs and must be handled, not discovered in QA:**

| Concern | iOS | Android |
|---|---|---|
| Back gesture / button | Swipe from edge; no hardware back | Hardware/gesture back — must be handled (`BackHandler`, navigator options) |
| Keyboard | `KeyboardAvoidingView` with `behavior="padding"` | Usually `windowSoftInputMode` in the manifest; `behavior="height"` or nothing |
| Status bar | Content style, translucent by default under safe area | `StatusBar` translucency and colour are explicit |
| Ripple / press feedback | Opacity | `android_ripple` on `Pressable` |
| Fonts | Added to the Xcode project + Info.plist | Dropped in `assets/fonts` and linked |
| Permissions | Prompt once, then Settings only | Runtime prompts, `shouldShowRequestPermissionRationale`, "don't ask again" |

**`useWindowDimensions` over `Dimensions.get('window')`.** `Dimensions.get` is a one-off read at call time; it does not update on rotation, split-screen, or when a foldable unfolds. `useWindowDimensions` is a hook that re-renders on change. `Dimensions.get` at module scope is always a bug.

```tsx
// Bad — frozen at first evaluation
const { width } = Dimensions.get('window')
// Good
const { width, fontScale } = useWindowDimensions()
```

**Respect `fontScale`.** Users set large text. Cap it deliberately (`maxFontSizeMultiplier` on `Text`) rather than letting a nav bar explode, and never disable scaling globally.

## Lists

**`FlatList` (or `FlashList`) for anything unbounded. `ScrollView` mounts every child.** A `ScrollView` with 500 rows mounts 500 native view hierarchies at once; on a mid-range Android device that is a multi-second freeze and an OOM risk. `ScrollView` is for short, known-length content — a form, a settings page.

**The props that actually matter:**

```tsx
<FlatList
  data={invoices}
  keyExtractor={(item) => item.id}          // stable id; never the index
  renderItem={renderItem}                    // defined OUTSIDE render, or useCallback
  getItemLayout={getItemLayout}              // only when rows are a fixed height
  initialNumToRender={10}                    // roughly one screenful
  maxToRenderPerBatch={10}
  windowSize={11}                            // screenfuls kept mounted (default 21)
  updateCellsBatchingPeriod={50}
  removeClippedSubviews                      // Android win; can cause blank cells on iOS
  onEndReachedThreshold={0.5}
  ListEmptyComponent={Empty}
/>
```

- **`keyExtractor`** — same rules as React keys. Index keys make row state follow the wrong row on reorder.
- **`renderItem` must be referentially stable**, and the row component wrapped in `memo`. An inline arrow re-creates every row on every parent render, and every optimisation downstream is void.
- **`getItemLayout`** removes the measurement pass and makes `scrollToIndex` exact. Only correct when every row is genuinely the same height, including separators.
- **`windowSize`** is measured in screenfuls, not items. Lowering it cuts memory; too low and fast scrolling shows blanks.
- **`removeClippedSubviews`** detaches offscreen views. A real win on Android lists; it has a history of blank-cell and text-disappearing bugs on iOS. Enable per-platform and verify by scrolling fast.

```tsx
const Row = memo(function Row({ item, onPress }: RowProps) { ... })
const renderItem = useCallback(
  ({ item }: ListRenderItemInfo<Invoice>) => <Row item={item} onPress={onPress} />,
  [onPress],
)
```

**Do not put a `FlatList` inside a `ScrollView` of the same orientation.** Virtualisation dies (the list is given infinite height and renders everything) and you get the nested-scroll warning. Use `ListHeaderComponent` and `ListFooterComponent` instead, or `SectionList`.

**`FlashList` (Shopify) when `FlatList` is not enough** — long lists, heterogeneous rows, or a measurable scroll problem on low-end Android. It recycles views rather than mounting and unmounting them, which is the real difference. It needs `estimatedItemSize` to be roughly right and it punishes rows that hold local state, because a recycled row keeps its instance. Note v2 removes the `estimatedItemSize` requirement; check the version you are on.

**Never hold row state inside the row.** With recycling, "expanded" or "checked" state on a recycled row leaks to another item. Keep selection in the list's state keyed by id and pass it down.

**`keyboardShouldPersistTaps="handled"`** on any list above a text input, or the first tap only dismisses the keyboard and your row press is swallowed.

## Navigation

**One navigation library, typed end to end.** With React Navigation, declare the param lists once and derive every screen's props from them. Untyped `navigation.navigate('Screen', {...})` is a runtime crash waiting for a rename.

```ts
export type RootStackParamList = {
  Invoices: undefined
  InvoiceDetail: { invoiceId: string }
  Settings: { section?: 'billing' | 'profile' }
}
declare global {
  namespace ReactNavigation { interface RootParamList extends RootStackParamList {} }
}
type Props = NativeStackScreenProps<RootStackParamList, 'InvoiceDetail'>
```

**Use the native stack (`@react-navigation/native-stack`), not the JS stack**, unless you need something it cannot do. It uses the platform's own navigation containers, so transitions, gestures and screen memory behave like the rest of the OS.

**Know which verb you mean:**

| Call | Effect | Use for |
|---|---|---|
| `navigate('X')` | Goes to X; if X is already in the stack, pops back to it | Ordinary navigation |
| `push('X')` | Always pushes a new instance | Drill-down into the same screen type (thread, folder) |
| `replace('X')` | Swaps the current screen | Post-login, splash to home |
| `reset({...})` | Rewrites the whole stack | Sign-out, deep-link entry, onboarding completion |
| `goBack()` | Pops one | Explicit back affordances |

**Params carry ids and primitives, never objects, class instances or functions.** Params are serialised for state persistence and deep linking; a non-serialisable param breaks both and warns. Fetch the entity on the destination screen with the id — the cache already has it, so it is not an extra request.

```tsx
// Bad
navigation.navigate('InvoiceDetail', { invoice, onSave })
// Good
navigation.navigate('InvoiceDetail', { invoiceId: invoice.id })
```

**`useFocusEffect` when the work should follow focus; `useEffect` when it should follow mount.** Screens stay mounted in a stack. An `useEffect` on a detail screen does not re-run when the user comes back to it.

```tsx
useFocusEffect(
  useCallback(() => {
    const sub = subscribeToPresence(roomId)
    return () => sub.remove()   // runs on blur, not only unmount
  }, [roomId]),
)
```

Wrap the callback in `useCallback` or it re-subscribes on every render. Prefer `useIsFocused` when you only need the boolean.

**Guard destructive exits with `beforeRemove`.** This is the only hook that catches back gesture, hardware back and header back at once.

```tsx
useEffect(
  () => navigation.addListener('beforeRemove', (e) => {
    if (!isDirty) return
    e.preventDefault()
    Alert.alert('Discard changes?', undefined, [
      { text: 'Keep editing', style: 'cancel' },
      { text: 'Discard', style: 'destructive', onPress: () => navigation.dispatch(e.data.action) },
    ])
  }),
  [navigation, isDirty],
)
```

**Deep links and universal links are configured once in the linking config**, and every route that can be linked has a path. Test cold start, not just warm — a cold deep link races your auth bootstrap, and that race is where the bugs are.

**Screens are lazy, and heavy screens are code-split.** `react-native-screens` is enabled (it is by default in current versions) so detached screens are actually removed from the native hierarchy.

## The threading model and animation

**There are two contexts: the JS thread and the UI thread.** Under the New Architecture, JS talks to native through JSI rather than the asynchronous bridge, but the split still stands: your React code runs on the JS thread, and anything that blocks it — a long loop, a big JSON parse, a re-render storm — freezes touch handling and animation that is driven from JS.

**Anything that animates continuously must run on the UI thread.** Two acceptable mechanisms:

1. `Animated` with `useNativeDriver: true`. Limited to non-layout properties (`transform`, `opacity`); it cannot animate `width`, `height`, `top` or colour.
2. Reanimated worklets, which run your JS on the UI thread. This is the default choice for anything non-trivial.

**Reanimated: shared values are not React state.** Writing to a shared value does not re-render, which is the point. Read them inside worklets; do not read `.value` during render.

```tsx
const x = useSharedValue(0)
const style = useAnimatedStyle(() => ({ transform: [{ translateX: x.value }] }))
// Good: driven entirely on the UI thread
x.value = withSpring(120)
```

**`runOnJS` on discrete events, never on every frame.** Calling back into JS per frame reintroduces exactly the cost you moved off. Use it at gesture end, at threshold crossings, at animation completion.

```tsx
const gesture = Gesture.Pan()
  .onUpdate((e) => { x.value = e.translationX })            // UI thread, no JS hop
  .onEnd((e) => {
    if (Math.abs(e.translationX) > 120) runOnJS(onDismiss)()  // one hop
    else x.value = withSpring(0)
  })
```

**Compose gestures with `Gesture.Simultaneous` / `Race` / `Exclusive`**, and always wrap the tree in `GestureHandlerRootView` at the app root — a missing root is the reason "gestures do nothing on Android".

**Prefer `react-native-gesture-handler` over the `PanResponder`.** `PanResponder` runs on the JS thread and loses to the native scroll view in a fight.

**`InteractionManager.runAfterInteractions` for work that can wait** until a navigation transition finishes. Cheaper than any optimisation of the work itself.

**`LayoutAnimation` is legacy and unreliable on Android** (requires `setLayoutAnimationEnabledExperimental`, does not compose). Use Reanimated's layout animations instead.

## Data fetching on device

**TanStack Query's defaults are browser-shaped and silently do nothing on a device.** `refetchOnWindowFocus` listens for a DOM focus event that never fires; the online manager listens for `navigator.onLine`. Wire both explicitly, once, at app start.

```ts
import { AppState, Platform } from 'react-native'
import NetInfo from '@react-native-community/netinfo'
import { focusManager, onlineManager } from '@tanstack/react-query'

onlineManager.setEventListener((setOnline) =>
  NetInfo.addEventListener((state) => {
    setOnline(Boolean(state.isConnected && state.isInternetReachable !== false))
  }),
)

AppState.addEventListener('change', (status) => {
  if (Platform.OS !== 'web') focusManager.setFocused(status === 'active')
})
```

**`isInternetReachable` is the flag that matters**, not `isConnected`. A device attached to a captive-portal wifi is connected and has no internet.

**Set `retry` with mobile networks in mind.** A user walking into a lift is not a 500. Keep retries for network errors, skip them for 4xx as on the web, and lengthen backoff rather than hammering a flaky connection.

**Persist the cache only when you have decided what may be persisted.** `@tanstack/query-async-storage-persister` will happily write everything to disk, including data you must not store at rest. Whitelist by key with `dehydrateOptions.shouldDehydrateQuery`, set a `maxAge`, and bump a `buster` string on schema change.

**Refetch on reconnect, and show it.** A silent refetch after ten minutes offline looks identical to a broken screen. A thin "updating" indicator costs nothing.

## Permissions

**Treat every permission as a state machine, not a boolean.** The states are: not requested, denied (can ask again), denied permanently ("don't ask again" on Android, second denial on iOS), granted, granted-limited (iOS photos, provisional notifications), and restricted (parental controls / MDM). Code that only handles granted/denied strands users in the permanently-denied state with a button that does nothing.

```ts
type PermissionState =
  | 'unavailable' | 'denied' | 'blocked' | 'granted' | 'limited'

async function ensureCamera(): Promise<PermissionState> {
  const status = await check(CAMERA)
  if (status === 'denied') return request(CAMERA)   // 'denied' means "can ask"
  return status                                     // 'blocked' means Settings only
}
```

**Ask in context, immediately before the feature needs it**, with an in-app explanation *before* the system dialog. You get exactly one system prompt on iOS; spending it on app launch is spending it badly.

**When the state is blocked, offer `Linking.openSettings()`** and explain what to turn on. There is no second prompt.

**Re-check on foreground.** The user may have changed the setting while your app was backgrounded. A cached `granted` from twenty minutes ago is not a fact.

**Declare purpose strings and manifest entries deliberately.** Every `NSCameraUsageDescription` and `<uses-permission>` is reviewed by the app stores, and an unexplained permission is a rejection. Delete the ones a library added that you do not use.

## App lifecycle and background

**`AppState` has `active`, `background` and `inactive` (iOS only — the transitional state during app switcher, incoming call, or Face ID).** Do not treat `inactive` as backgrounded; you will flash a privacy screen on every notification banner.

**On backgrounding, flush; do not assume you get more time.** Persist drafts and analytics, stop timers and location, pause video and sockets, and blur any sensitive screen if the platform snapshot matters to you.

```ts
useEffect(() => {
  const sub = AppState.addEventListener('change', (next) => {
    if (next === 'background') { void persistDraft(); analytics.flush() }
    if (next === 'active') { void revalidateSession() }
  })
  return () => sub.remove()
}, [])
```

**There is no reliable "on app close".** The OS may terminate you without notice. Anything that must survive is written when it changes or on background, never in a teardown handler.

**Background execution is a platform feature, not a JS one.** `setInterval` does not run in the background. Use the platform mechanisms (background fetch, push, foreground services) through a library, and treat any background window as short and not guaranteed.

## Storage and secrets

**Never put tokens, keys or personal data in `AsyncStorage`.** It is an unencrypted file (SQLite or plain files depending on platform and version), readable on a rooted or jailbroken device and included in some backup paths. Use Keychain / Keystore via `react-native-keychain` or `expo-secure-store`.

| Data | Store |
|---|---|
| Auth tokens, refresh tokens, API keys | Keychain / Keystore (`react-native-keychain`, `expo-secure-store`) |
| User preferences, cache metadata, feature flags | `AsyncStorage` or MMKV |
| Bulk cached data, offline documents | MMKV, SQLite (`op-sqlite`, WatermelonDB), or the filesystem |
| Anything derivable | Nowhere — recompute |

**Secrets do not go in the app bundle.** `.env` files bundled by `react-native-config` or `babel-plugin-inline-dotenv` end up as plain strings in the binary; anyone can extract them in minutes. Anything genuinely secret lives on your server behind an authenticated endpoint.

**MMKV over `AsyncStorage` for anything hot.** It is synchronous and roughly an order of magnitude faster, which matters when you read a value during startup.

**Clear everything on logout — including the query cache, secure storage, and any persisted navigation state.** Account switching that leaks the previous user's data into a list is a security incident, not a bug.

## Offline and correctness

**Assume the request will fail, arrive twice, or arrive out of order.** Mobile networks give you all three.

**Every mutation that changes money or state carries a client-generated idempotency key**, persisted with the queued mutation so a retry after a process death reuses it. Without this, a retried "create payment" creates two.

**Queue mutations, do not fire and hope.** A durable queue (persisted, with the key, the payload and an attempt count) drained on reconnect. TanStack Query's mutation persistence plus `onlineManager` covers the common case.

**Optimistic UI needs a visible pending state and a real rollback path**, and on mobile it needs to survive a cold start — an optimistic row that vanishes on relaunch is worse than a spinner.

**Server time, not device time.** Device clocks are wrong, deliberately or otherwise. Never compute token expiry or ordering from `Date.now()` alone.

## Performance

**Measure on the worst device you support, in release mode.** Dev builds carry the bridge inspector, no minification, and no Hermes bytecode precompilation. A profile from a recent iPhone in dev tells you nothing about a three-year-old Android.

**Tools, in the order you reach for them:** Flipper or the React Native DevTools for a first look; the React DevTools Profiler for render counts; Hermes sampling profiler for JS CPU; Xcode Instruments and Android Studio Profiler for native, memory and frame timing; `react-native-performance` for startup marks; the frame-rate overlay for the coarse signal.

**Startup budget is explicit.** Track time to interactive on a low-end device and treat regressions as bugs. The usual wins: fewer modules imported at the root, lazy screens, deferring analytics and crash-reporter init past the first frame, and Hermes (default since 0.70).

**Common causes of dropped frames, in rough order of frequency:**

1. A non-virtualised list, or a virtualised list with an unstable `renderItem`.
2. Re-rendering a whole screen on every keystroke because state lives too high.
3. Animating from the JS thread without the native driver or Reanimated.
4. Large uncompressed images decoded on the main thread.
5. Synchronous JSON parsing of a large payload on the JS thread.
6. `console.log` in a hot path in a release build — remove them with `babel-plugin-transform-remove-console`.

**Images: ship the size you display.** Serve resized variants from the CDN, set `resizeMode` deliberately, and cache with `expo-image`. A 4000px JPEG decoded into a 100px avatar is megabytes of memory per row.

**Bundle size still matters** — for install conversion and for startup parse. Audit with `react-native-bundle-visualizer`; the usual offenders are moment, lodash imported whole, and icon fonts pulled in for three glyphs. Enable the Hermes bytecode build and Proguard / R8 for release Android.

## Release engineering

**Version numbers are three separate things and they get out of step.** Keep them generated from one source in CI.

| Field | Platform | Rule |
|---|---|---|
| `version` / `CFBundleShortVersionString` | Both | Human-facing semver, may repeat across builds |
| `versionCode` | Android | Integer, must strictly increase per upload, never reused |
| `CFBundleVersion` | iOS | Build string, must increase within a given short version |

**Over-the-air updates (CodePush, Expo Updates, `expo-updates`) can ship JS and assets only.** A new native module, a permission change, a native config change or an SDK upgrade needs a store build. Shipping an OTA that expects a native module the installed binary lacks is a crash for every user on the old binary — gate updates by a runtime version, and never let a JS bundle load against a mismatched native runtime.

**Both stores permit OTA JS updates that do not change the app's purpose.** Using OTA to change what the app does, or to bypass review, is a policy violation. Treat OTA as a hotfix channel, not a release channel.

**Staged rollout by default** — phased release on iOS, staged rollout on Android — with crash-free-session and ANR rates as the halt criteria. Have a documented rollback: an OTA revert for JS, a halted rollout plus an expedited build for native.

**Source maps uploaded on every release build**, per platform and per version, or your crash reports are hex addresses. Verify by symbolicating a deliberate test crash before you rely on it.

**Never ship a debug binary, and strip development affordances.** No dev menu, no `__DEV__` branches leaking, no console logging, no unpinned staging endpoints.

**Minimum OS versions are a product decision with a cost.** Record the supported floor, and revisit it when a dependency raises theirs — React Native itself moves the floor regularly (0.76 requires iOS 15.1 and Android 7 / API 24 as of that release).

## Testing

**Unit and component tests with Jest and `@testing-library/react-native`.** Same query priority and same philosophy as the web: query by accessible role and label, use `userEvent`, assert on what the user observes.

```tsx
const user = userEvent.setup()
render(<InvoiceScreen invoiceId="1" />)
await user.press(screen.getByRole('button', { name: 'Mark paid' }))
expect(await screen.findByText('Paid')).toBeVisible()
```

**Accessibility props are your test handles.** `accessibilityLabel` and `accessibilityRole` serve both the screen reader and the test. `testID` is the fallback, and on a `Pressable` it is forwarded to the native view — worth keeping on elements with no natural label.

**Mock native modules once, in a setup file, not per test.** A missing mock surfaces as an inscrutable `TurboModuleRegistry.getEnforcing` error. Most libraries ship a mock (`react-native-reanimated/mock`, the gesture-handler jest setup) — use theirs rather than writing your own.

**jsdom is not the environment.** Use the `react-native` Jest preset. Layout does not happen, so nothing that depends on measured size can be asserted in a unit test — that is what the E2E and snapshot-image layers are for.

**End-to-end on real device farms with Detox or Maestro.** Keep the suite small and about journeys: launch, sign in, the two flows that generate revenue, sign out. Run it on a matrix that includes the lowest-spec Android you support, because that is where the timing bugs live.

**Test the offline path explicitly.** Toggle airplane mode in the E2E suite, background and foreground the app, kill and relaunch mid-flow. These are the states users actually hit and the states nobody tests.

**Manual pass before every release, on device**: a small phone, the largest text size, dark mode, and a slow network profile. Ten minutes here catches what no automated suite will.

## Complexity limits

As on the web, these are review triggers rather than build failures.

| Metric | Trigger |
|---|---|
| Screen component file | ~250 lines — screens legitimately run longer than web components, but not by much |
| `StyleSheet` in a component file | ~60 lines; beyond that, extract to `X.styles.ts` |
| `Platform.OS` checks in one file | 3 — the fourth means a `.ios.tsx` / `.android.tsx` split |
| Props on a screen | 0, plus route params — screens read their data from hooks |
| Native modules touched by one feature | 3 — more suggests the feature belongs behind its own facade |

**Rule of thumb:** if a file mixes layout, styling, data fetching and native-module coordination, split it along that seam first — the native-module coordination is the part that will need a platform-specific implementation, and it should already be behind a hook.
