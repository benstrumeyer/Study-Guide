# Lists and Rendering Performance
> **Render economy**: Long lists are the most common performance trap in mobile — fix them by measuring first, then applying virtualization and memoization rather than guessing.

**Tier:** Intermediate  ·  **Lesson handle:** Take a janky list of thousands of items with images and make it scroll smoothly — diagnose the wasted re-renders, add memoization and stable keys, and demonstrate the before/after with a frame-rate or render-count measurement.

---

## Intuition

Imagine you are organizing a public library with ten thousand books. A naive librarian pulls every book off the shelf, reads the title, and lays them all out on the floor before a visitor can see anything. That takes forever and makes a mess. A smart librarian keeps almost all books shelved and only pulls the dozen that are near the patron's current location — then, as the patron walks forward, she returns the books just passed and fetches the ones just ahead.

That is exactly what React Native's `FlatList` does. The "shelf" is your full data array in memory. The "floor" is the rendered view hierarchy. The librarian is the virtualization engine. A well-tuned list keeps only a window of rendered items alive at any moment, recycles them as the user scrolls, and never creates a view it does not immediately need.

The second half of the intuition is about re-renders. Every time a parent component re-renders, it re-invokes every function it contains. If your `renderItem` is an inline arrow function, it is a brand-new function object on every parent render. When React sees a new function reference, it considers the child "changed" and re-renders it even if the actual item data is identical. Multiply that by hundreds of list items and you get dropped frames before the user has scrolled a single pixel.

Render economy means being miserly about two things: how many items exist in the view hierarchy at once, and how often each of those items updates when nothing about it actually changed.

---

## What's actually happening

### The JavaScript thread and the UI thread

React Native runs JavaScript on a dedicated JS thread. The UI is drawn on a separate native UI thread. Communication between them has historically gone through a serialized bridge (and increasingly through JSI/Fabric in the new architecture — covered in L08). The crucial implication: if you block the JS thread with heavy computation during a scroll gesture, the UI thread cannot receive new layout instructions in time, frames get dropped, and the scroll feels janky. Virtualization reduces JS-thread work per scroll event by limiting how many items it needs to diff and commit.

```mermaid
sequenceDiagram
    participant JS as JS Thread
    participant Bridge as Bridge / JSI
    participant UI as UI Thread
    JS->>Bridge: Layout instructions
    Bridge->>UI: Apply updates
    UI-->>JS: Render committed
    Note over JS: Heavy computation blocks the JS thread
    JS--xBridge: Layout instructions delayed
    Note over UI: No new instructions arrive in time, frame dropped
```
*A blocked JS thread starves the UI thread of layout updates, so frames drop mid-scroll.*

### FlatList and its recycling window

`FlatList` is a wrapper around `VirtualizedList`, which in turn wraps `ScrollView` with an internal windowing mechanism. It maintains:

- **render window**: the items that currently exist as React elements and native views, typically the visible viewport plus a buffer above and below.
- **initial render count** (`initialNumToRender`): how many items to render before the first paint.
- **window size** (`windowSize`): expressed as a multiplier of the viewport height; the total render window is `windowSize × viewportHeight` centered on the scroll position.
- **max render per batch** (`maxToRenderPerBatch`): how many items are added to the render window per scroll batch update.

Items that scroll out of the render window are unmounted (their native views destroyed) and their slots become available for new items scrolling into view. This is the recycling — not view reuse in the Android RecyclerView sense (RN does not reuse native view instances), but React element creation is much cheaper than the initial native view creation, so it still wins.

```mermaid
flowchart TD
    Scroll["User scrolls down"] --> Exit["Item leaves render window<br/>native view unmounted"]
    Scroll --> Enter["New item enters render window<br/>React element created"]
    Exit --> Freed["Slot freed"]
    Enter --> Mounted["Item now visible on screen"]
```
*The render window slides with scroll position — items exiting it are unmounted, items entering it are freshly mounted.*

### Keys and reconciliation

React's reconciler uses `key` props to match elements between renders. When you scroll and new items come into the window, React must figure out which previously-rendered elements correspond to which new data items. A stable, unique key (typically your item's database ID or a natural identifier) means React can reconcile with a simple map lookup. An unstable key (like array index when data can be reordered, or `Math.random()`) forces React to treat every new render as if all items are new — destroying and recreating views unnecessarily.

### Memoization with React.memo and useCallback

`React.memo(Component)` wraps a component so it only re-renders when its props change by reference (shallow equality). Combined with stable prop references, this means a list item that received the same `item` object and the same `onPress` handler will skip its render pass entirely.

`useCallback(fn, deps)` returns the same function reference across renders as long as `deps` have not changed. This is how you give `renderItem` a stable identity so memoized item components do not see a "new" handler on every parent render.

### getItemLayout and layout measurement

Normally, `VirtualizedList` must measure each item's height by rendering it off-screen before it can accurately position the scroll indicator and scroll-to-index. If your items have a fixed (or predictable) height, you can provide `getItemLayout`, which tells the list the exact offset and height of any item given its index — without measuring. This unlocks accurate scroll indicators on long lists and makes `scrollToIndex` instant and reliable.

### The inline function / inline object trap

Every render pass creates new heap allocations for inline arrow functions and object literals. Consider:

```jsx
// Bad — new function reference every render
<FlatList
  data={data}
  renderItem={({ item }) => <ItemCard item={item} onPress={() => handlePress(item.id)} />}
/>
```

The outer arrow function is new on every render. Inside it, the `() => handlePress(item.id)` is also new on every item render. If `ItemCard` is wrapped in `React.memo`, it still re-renders because `onPress` is a new reference every time.

```mermaid
flowchart TD
    Render["Parent component re-renders"] --> NewFn["Inline renderItem creates<br/>a new onPress function reference"]
    NewFn --> Check{"React.memo shallow-compares<br/>the onPress prop"}
    Check -->|"Same reference"| Skip["Skip re-render"]
    Check -->|"New reference"| Rerender["ItemCard re-renders<br/>even though item data is unchanged"]
```
*A memoized component still re-renders if a prop's reference changes, even when the underlying value didn't.*

```jsx
// Also bad — inline style object
<View style={{ flex: 1, padding: 16 }}>
```

Every render creates a new object `{ flex: 1, padding: 16 }`. Move styles to `StyleSheet.create()` — that produces stable references (and also runs a validation pass once at startup, not every render).

---

## The workflow (copy this)

### Step 1 — Measure before you touch anything

Do not optimize blind. Start by counting re-renders.

Add a render counter to your list item:

```jsx
const ItemCard = React.memo(({ item, onPress }) => {
  const renderCount = useRef(0);
  renderCount.current += 1;

  return (
    <View style={styles.card}>
      {__DEV__ && (
        <Text style={styles.debug}>renders: {renderCount.current}</Text>
      )}
      <Text>{item.title}</Text>
    </View>
  );
});
```

Scroll the list. If items at the top are re-rendering while you scroll the middle, you have a prop-stability problem, not a virtualization problem. Fix that first.

For frame rate, enable the **Perf Monitor** in the dev menu (shake device or `Cmd+D` in simulator). Watch the JS FPS and UI FPS. JS FPS dropping below ~55 during scroll means your JS thread is overloaded. UI FPS dropping means you may have expensive native view operations or shadow-tree work.

For more precise measurement, use the **React DevTools Profiler** (the Profiler tab in the standalone React DevTools). It shows exactly which components rendered, for how long, and why.

### Step 2 — Virtualize: switch to FlatList if you haven't already

Never render a long list inside a plain `ScrollView` with `.map()`. That creates all items upfront with no recycling. If you are doing this, that is your biggest win and the fix is straightforward:

```jsx
// Before (kills performance past ~100 items)
<ScrollView>
  {data.map(item => <ItemCard key={item.id} item={item} />)}
</ScrollView>

// After
<FlatList
  data={data}
  keyExtractor={item => item.id}
  renderItem={({ item }) => <ItemCard item={item} />}
/>
```

### Step 3 — Stabilize keys

Provide `keyExtractor` that returns a string unique to the item's identity, not its position:

```jsx
keyExtractor={item => String(item.id)}
```

Never use index as a key for data that can be reordered, filtered, or paginated. For static, immutable lists where order never changes, index keys are acceptable.

### Step 4 — Memoize the item component

```jsx
const ItemCard = React.memo(({ item, onPress }) => {
  return (
    <Pressable style={styles.card} onPress={() => onPress(item.id)}>
      <Image source={{ uri: item.imageUrl }} style={styles.image} />
      <Text style={styles.title}>{item.title}</Text>
    </Pressable>
  );
});
```

`React.memo` by default does a shallow equality check on all props. If `item` is the same object reference and `onPress` is the same function reference, the component skips rendering entirely.

### Step 5 — Stabilize renderItem and callbacks with useCallback

In the parent screen:

```jsx
const handlePress = useCallback((id) => {
  navigation.navigate('Detail', { id });
}, [navigation]);

const renderItem = useCallback(({ item }) => (
  <ItemCard item={item} onPress={handlePress} />
), [handlePress]);
```

Now `renderItem` is the same function reference across parent re-renders (as long as `handlePress` is stable, which it is because `navigation` is stable from React Navigation).

### Step 6 — Eliminate inline styles

```jsx
// Before
<View style={{ flex: 1, backgroundColor: '#fff', padding: 12 }}>

// After
const styles = StyleSheet.create({
  container: { flex: 1, backgroundColor: '#fff', padding: 12 },
});
<View style={styles.container}>
```

`StyleSheet.create` IDs are registered once. The style object reference is stable across renders.

### Step 7 — Add getItemLayout for fixed-height items

If every item is the same height (e.g., 80dp), provide layout upfront:

```jsx
const ITEM_HEIGHT = 80;
const SEPARATOR_HEIGHT = 1;

<FlatList
  data={data}
  keyExtractor={item => String(item.id)}
  renderItem={renderItem}
  getItemLayout={(data, index) => ({
    length: ITEM_HEIGHT,
    offset: (ITEM_HEIGHT + SEPARATOR_HEIGHT) * index,
    index,
  })}
  ItemSeparatorComponent={() => <View style={styles.separator} />}
/>
```

This also makes `scrollToIndex` work instantly and accurately.

### Step 8 — Tune the windowing knobs if necessary

Only do this if you have measured and identified specific bottlenecks:

```jsx
<FlatList
  data={data}
  keyExtractor={item => String(item.id)}
  renderItem={renderItem}
  initialNumToRender={10}       // items rendered before first paint
  maxToRenderPerBatch={10}      // items added per scroll batch
  windowSize={5}                // total render window = 5 × viewport height
  removeClippedSubviews={true}  // detach off-screen native views (Android especially)
/>
```

`removeClippedSubviews` is an Android-targeted optimization that detaches (but does not destroy) off-screen views from the native view hierarchy, reducing GPU load. It can cause visual glitches on iOS in some cases — measure before enabling on both platforms.

`windowSize` defaults to around 21 (verify current default in docs). Lowering it reduces memory but increases blank-frame flashes during fast scrolling. Raising it reduces blanks but increases memory. Most apps do not need to change this default.

### Step 9 — Handle images correctly

Images are the second most common culprit after re-renders. For a list of thousands of items with images:

- Use `FastImage` (or `expo-image` in Expo) instead of the built-in `Image`. These libraries implement proper disk caching and prevent re-downloading images that have already been fetched.
- Set explicit `width` and `height` on images. Without dimensions, RN must do an async size fetch before it can lay out the image, causing layout jank.
- Avoid `resizeMode="contain"` in tight list cells — it triggers more layout recalculation than `cover` or `stretch` with fixed dimensions.

### Step 10 — Re-measure

Return to the render counter and the Perf Monitor. Items at the top should no longer re-render as you scroll. JS FPS should be stable near the device maximum. If it is not, profile with React DevTools Profiler to identify the remaining hot components.

---

## Produce the artifact

Here is a complete, production-style list screen with all the optimizations applied. Read this as the target state, not a starting skeleton.

```jsx
import React, { useCallback, useRef } from 'react';
import {
  FlatList,
  View,
  Text,
  Pressable,
  StyleSheet,
  ActivityIndicator,
} from 'react-native';
import { Image } from 'expo-image'; // or react-native-fast-image

// ---------------------------------------------------------------------------
// Item component — wrapped in React.memo so it only re-renders when props change
// ---------------------------------------------------------------------------
const ITEM_HEIGHT = 72;

const ProductCard = React.memo(({ item, onPress }) => {
  const renderCount = useRef(0);
  renderCount.current += 1;

  return (
    <Pressable
      style={styles.card}
      onPress={() => onPress(item.id)}
      android_ripple={{ color: '#e0e0e0' }}
    >
      <Image
        source={{ uri: item.imageUrl }}
        style={styles.thumbnail}
        contentFit="cover"  // expo-image equivalent of resizeMode
        transition={150}
      />
      <View style={styles.cardBody}>
        <Text style={styles.title} numberOfLines={1}>
          {item.title}
        </Text>
        <Text style={styles.subtitle} numberOfLines={1}>
          {item.subtitle}
        </Text>
      </View>
      {__DEV__ && (
        <Text style={styles.devBadge}>r:{renderCount.current}</Text>
      )}
    </Pressable>
  );
});

// ---------------------------------------------------------------------------
// Separator — extracted so FlatList can measure it once
// ---------------------------------------------------------------------------
const Separator = () => <View style={styles.separator} />;

// ---------------------------------------------------------------------------
// Empty state
// ---------------------------------------------------------------------------
const Empty = () => (
  <View style={styles.empty}>
    <Text>No items found.</Text>
  </View>
);

// ---------------------------------------------------------------------------
// Main screen
// ---------------------------------------------------------------------------
export function ProductListScreen({ navigation }) {
  // In a real app this data comes from a query (see L04).
  // Here we generate a stable fake dataset.
  const data = useProductData(); // returns stable array reference

  // Stable handler — navigation ref is stable, so no deps needed beyond it
  const handlePress = useCallback(
    (id) => navigation.navigate('ProductDetail', { id }),
    [navigation],
  );

  // Stable renderItem — only recreated if handlePress changes
  const renderItem = useCallback(
    ({ item }) => <ProductCard item={item} onPress={handlePress} />,
    [handlePress],
  );

  // getItemLayout — avoids per-item measurement for fixed-height rows
  const getItemLayout = useCallback(
    (_, index) => ({
      length: ITEM_HEIGHT,
      offset: (ITEM_HEIGHT + StyleSheet.hairlineWidth) * index,
      index,
    }),
    [],
  );

  return (
    <FlatList
      data={data}
      keyExtractor={item => String(item.id)}
      renderItem={renderItem}
      getItemLayout={getItemLayout}
      ItemSeparatorComponent={Separator}
      ListEmptyComponent={Empty}
      initialNumToRender={12}
      maxToRenderPerBatch={10}
      windowSize={5}
      removeClippedSubviews={true}
      // Performance: avoid anonymous functions here — all handlers are stable refs
    />
  );
}

// ---------------------------------------------------------------------------
// Styles — defined once, stable object references
// ---------------------------------------------------------------------------
const styles = StyleSheet.create({
  card: {
    flexDirection: 'row',
    alignItems: 'center',
    height: ITEM_HEIGHT,
    backgroundColor: '#fff',
    paddingHorizontal: 16,
  },
  thumbnail: {
    width: 48,
    height: 48,
    borderRadius: 6,
    backgroundColor: '#f0f0f0',
  },
  cardBody: {
    flex: 1,
    marginLeft: 12,
  },
  title: {
    fontSize: 15,
    fontWeight: '600',
    color: '#111',
  },
  subtitle: {
    fontSize: 13,
    color: '#666',
    marginTop: 2,
  },
  separator: {
    height: StyleSheet.hairlineWidth,
    backgroundColor: '#e5e5e5',
  },
  empty: {
    flex: 1,
    alignItems: 'center',
    justifyContent: 'center',
    padding: 32,
  },
  devBadge: {
    fontSize: 9,
    color: 'red',
    position: 'absolute',
    top: 2,
    right: 4,
  },
});
```

**What to notice:**
- `ProductCard` is `React.memo` — it skips rendering if `item` and `onPress` are the same references.
- `handlePress` and `renderItem` are both `useCallback` — their references are stable across parent re-renders.
- `ITEM_HEIGHT` is a constant, `getItemLayout` uses it directly.
- All styles are in `StyleSheet.create`.
- The dev render badge lets you see memoization working in real time — as you scroll, only new items entering the window should show `r:1`.

---

## Pitfalls

### Pitfall 1 — Using array index as key when data changes

**Symptom:** After filtering or paginating, items appear in wrong positions or animate incorrectly.

**Fix:** Always use a stable, unique identifier from your data. If your data genuinely has no ID, derive one from the content that will not change (e.g., a slug or hash), or add IDs at the API layer. Index keys are only safe for truly static lists that are never reordered or filtered.

---

### Pitfall 2 — Wrapping FlatList in a ScrollView

**Symptom:** Warning in the console: "VirtualizedLists should never be nested inside plain ScrollViews." List renders all items immediately. Scroll behavior is broken on Android.

**Fix:** Never put `FlatList` inside `ScrollView`. If you need a header above the list, use the `ListHeaderComponent` prop. If you need multiple sections, use `SectionList`. If you genuinely need nested scrolling, you need a library like `@shopify/flash-list` or a custom approach with `nestedScrollEnabled` — but this is rare and warrants careful thought.

---

### Pitfall 3 — Expecting React.memo to help when item objects are recreated each render

**Symptom:** Items still re-render even though you added `React.memo`. The render counter keeps climbing.

**Why:** `React.memo` does shallow equality. If the parent creates a new object `{ id: 1, title: 'Foo' }` on every render (e.g., from an inline map), each item prop is a new reference even if the values are identical.

**Fix:** Ensure your data array and its items are stable references. Use libraries like TanStack Query (covered in L04), Redux Toolkit with normalized state, or `useMemo` to memoize the data array when it is derived. If you must transform data, do it outside the render function or inside `useMemo` with correct deps.

---

### Pitfall 4 — getItemLayout that is wrong or incomplete

**Symptom:** After adding `getItemLayout`, scroll indicators jump, `scrollToIndex` lands in the wrong place, or items overlap.

**Why:** Your calculation does not account for separators, section headers, or items with variable heights.

**Fix:** If heights truly vary, do not use `getItemLayout` — let the list measure. If you have separators, include their height in the offset: `offset: (ITEM_HEIGHT + SEPARATOR_HEIGHT) * index`. If you use `SectionList`, the calculation must also account for section header heights. When in doubt, add a debug output that logs `getItemLayout` results and compares to actual measured positions.

---

### Pitfall 5 — Enabling removeClippedSubviews on iOS without testing

**Symptom:** After enabling `removeClippedSubviews`, some off-screen items disappear or render blank when scrolled back into view.

**Why:** On iOS, `removeClippedSubviews` can conflict with certain overflow-based layouts (absolute-positioned children that extend outside the item's bounds).

**Fix:** Test on physical iOS devices before shipping. If you see visual glitches, disable `removeClippedSubviews` on iOS using `Platform.OS`:

```jsx
removeClippedSubviews={Platform.OS === 'android'}
```

---

### Pitfall 6 — Calling scrollToIndex without getItemLayout on a large list

**Symptom:** `scrollToIndex` fails with a warning: "scrollToIndex should be used in conjunction with getItemLayout." The list either scrolls to the wrong position or throws.

**Fix:** Provide `getItemLayout` (if heights are fixed) or provide `onScrollToIndexFailed` as a fallback that uses `scrollToOffset` after measuring.

---

### Pitfall 7 — Over-optimizing before measuring

**Symptom:** You spend hours adding `useMemo`, `useCallback`, and `React.memo` everywhere, and the list is still janky. Or worse — it is now slower because memoization's comparison overhead exceeds the cost of the renders it prevents.

**Fix:** Memoization is not free. The comparison function runs every render. For very cheap components (a single `Text` element), memoization can cost more than it saves. Measure first: if the Profiler shows a component taking less than 1ms to render and it renders infrequently, leave it alone. Spend optimization effort where the Profiler shows actual hotspots.

---

### Pitfall 8 — Images without explicit dimensions in list cells

**Symptom:** List items have inconsistent heights, layout jank during initial scroll, and the list "jumps" as images load.

**Fix:** Always provide explicit `width` and `height` for images inside list items. Use a fixed aspect ratio or a fixed size. If images have unknown dimensions, reserve space with a placeholder view of the expected size before the image loads.

---

### Pitfall 9 — Using FlashList without understanding its constraints

**Symptom:** You switched from `FlatList` to `@shopify/flash-list` for its performance gains, but items render with incorrect sizes or the list misreports its scroll position.

**Why:** FlashList requires either `estimatedItemSize` (which it uses as a default and corrects after measurement) or `getItemLayout`. It is more aggressive about recycling than `FlatList`, which means components must be purely data-driven — any internal state in an item component must be keyed to the item ID, not to the component instance.

**Fix:** Read FlashList's migration guide carefully. Ensure item components have no instance-based side effects (timers, subscriptions) that break on recycling. Provide an accurate `estimatedItemSize` — it only needs to be close, not exact, but wildly wrong values cause layout flashes.

---

## Terms used

**Virtualization**
The technique of only creating native view instances for items near the current scroll position, rather than for all items in the dataset. Items outside the render window are unmounted. This keeps memory and render work proportional to the viewport, not the dataset size.

**Render window**
The range of list items that currently exist as React elements and native views, typically the visible viewport plus configurable buffers above and below.

**keyExtractor**
A `FlatList` prop that returns a unique string key for each item. Used by React's reconciler to match elements between renders. Must be stable (same item always produces same key) and unique across all items.

**React.memo**
A higher-order component that wraps a function component and short-circuits rendering when all props are shallowly equal to their previous values. The memoized component's render function is simply not called if no props changed.

**useCallback**
A React hook that returns a memoized version of a callback function. The function reference is stable across renders as long as the declared dependency array does not change.

**getItemLayout**
A `FlatList`/`VirtualizedList` prop that provides the height and scroll offset of any item given its index, without measuring. Enables instant `scrollToIndex` and accurate scroll indicators on lists with fixed item heights.

**initialNumToRender**
The number of items rendered in the first paint. High values improve perceived content availability but slow initial load. Low values show fewer items initially but allow faster first render.

**maxToRenderPerBatch**
How many items are added to the render window per asynchronous batch update during scrolling. Higher values add more items at once (smoother coverage, more JS work per frame). Lower values spread the work across more frames.

**windowSize**
Expressed as a viewport-height multiplier. The total render window is `windowSize × viewportHeight` centered on the current scroll position. Default is around 21 (verify in current docs). Lowering it reduces memory; raising it reduces blank-area flashes during fast scrolls.

**removeClippedSubviews**
A native hint that detaches off-screen views from the native view hierarchy (without destroying them) to reduce GPU compositing overhead. Most beneficial on Android. Can cause visual artifacts on iOS.

**JS FPS / UI FPS**
Two separate frame-rate readings available in the RN dev Perf Monitor. JS FPS measures how often the JavaScript thread is producing layout updates. UI FPS measures how often the native UI thread is compositing frames. A smooth experience requires both to be near the device maximum (~60 or ~120 Hz depending on hardware).

**Memoization**
The general technique of caching a computed result and returning the cache instead of recomputing when inputs have not changed. In React Native performance, memoization is applied to both components (`React.memo`) and values/callbacks (`useMemo`/`useCallback`).

**FlashList**
A drop-in replacement for `FlatList` from Shopify that achieves higher frame rates by reusing (rather than unmounting/remounting) item component instances as items scroll off screen. Requires components to be purely data-driven with no instance-level side effects.

**Render economy**
The discipline of minimizing both the number of React elements that exist at any moment and the frequency with which they update. The two levers are virtualization (limit existence) and memoization (limit updates).

---

## Going deeper

**Measure with Flashlight (or Maestro + perfetto on Android):** The in-app Perf Monitor is a rough gauge. For production-quality frame-time analysis, tools like Flashlight (open source) can record a full performance trace against a real device and report per-frame budgets, making it easier to identify whether jank is JS-thread or UI-thread.

**FlashList deep dive:** If `FlatList` with full memoization still does not hit your frame-rate target, study `@shopify/flash-list`. Its recycling model is fundamentally different (it reuses component instances rather than mounting fresh ones), which means both bigger performance gains and stricter component discipline requirements.

**SectionList for grouped data:** Everything in this lesson applies equally to `SectionList`, which adds section header and footer components. The `getItemLayout` calculation is more complex because it must account for headers, but the memoization and key discipline are identical.

**Pagination and infinite scroll:** Large datasets are rarely loaded all at once. Combine `FlatList`'s `onEndReached` and `onEndReachedThreshold` props with a cursor-based query (from L04's TanStack Query patterns) to load the next page as the user approaches the bottom. The key discipline here is ensuring that the data array grows by appending (not replacing) so existing item references remain stable and memoized items do not re-render.

**Bridge to L06 — Platform Differences:** Now that you can render large lists efficiently, the next challenge is that iOS and Android do not behave identically even for `FlatList` — `removeClippedSubviews` being the first example you saw here. L06 maps out where the platforms genuinely diverge and how to branch cleanly without forking your codebase.
