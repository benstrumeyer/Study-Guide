# Flexbox Layout and Styling
> **Layout is the first wall**: RN's Flexbox defaults differ from the web, there is no CSS cascade, and real devices have notches — master these three things and your screens survive every size.

**Tier:** Novice  ·  **Lesson handle:** Reproduce a given app screen (header, scrolling content, pinned bottom bar) pixel-faithfully on both a small phone and a tablet using only Flexbox and SafeAreaView — no fixed heights for the flexible regions.

---

## Intuition

Imagine you are packing boxes inside a moving truck. The truck has a fixed height and width. You stack boxes from the **top** of the truck toward the back — that is the default in React Native. On the web you would line them up side-by-side from left to right first (row), but in RN the default main axis is **column**. That one difference is the source of most beginner layout confusion.

Now imagine the truck driver tells you: "I don't care how tall each individual box is, just make the refrigerator fill all the remaining space after the small boxes are loaded." That is `flex: 1` — a box that says "give me whatever room is left."

Finally, imagine some trucks have awkward wheel wells at the bottom corners, and some have a raised roof beam at the top. Those are the notch, the home indicator, and the status bar on real devices. `SafeAreaView` is the piece of tape you put on the truck floor that says "don't stack boxes past this line."

Three ideas — column-first stacking, flex-grow shorthand, safe insets — and you have 80% of RN layout.

---

## What's Actually Happening

### The StyleSheet object

React Native does not parse CSS strings at runtime. Every style is a plain JavaScript object. `StyleSheet.create()` is not strictly required, but it provides two concrete benefits:

1. **Validation at dev time.** Unknown keys are flagged immediately instead of silently doing nothing.
2. **ID-based referencing.** Internally, `StyleSheet.create` can register styles by integer ID and send those IDs to the native layer rather than copying the full object on every render. This is an implementation detail that may vary by RN version, but the validation benefit is always real.

```js
import { StyleSheet } from 'react-native';

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#fff',
  },
  title: {
    fontSize: 18,
    fontWeight: '600',
  },
});
```

Styles are applied via the `style` prop — a single object, an array of objects (last one wins on conflict), or a conditional inline object. There is no class selector, no inheritance, and no cascade. Each component is styled in isolation.

### Density-independent units

RN's layout numbers are **logical pixels** (also called density-independent pixels, or "points" on iOS). The runtime converts them to real screen pixels using the device's pixel ratio. A `width: 100` on a 2× screen becomes 200 physical pixels; on a 3× screen it becomes 300. You never write `px` — the number alone is the logical unit.

Querying the screen dimensions:

```js
import { Dimensions } from 'react-native';

const { width, height } = Dimensions.get('window');
```

`'window'` is the visible area; `'screen'` includes system chrome. For safe-area-aware layouts, prefer the hooks from `react-native-safe-area-context` over raw `Dimensions`, because raw dimensions do not account for notches or the bottom home indicator.

`PixelRatio.get()` returns the device multiplier (2, 3, etc.) if you ever need to specify something in exact physical pixels — for example, a 1-physical-pixel border:

```js
import { PixelRatio } from 'react-native';

const hairline = 1 / PixelRatio.get(); // e.g. 0.5 on a 2× screen
```

### Flexbox in React Native vs. the web

RN implements a subset of Flexbox (via the Yoga layout engine). The key differences from CSS:

| Property | CSS default | RN default |
|---|---|---|
| `flexDirection` | `row` | `column` |
| `alignContent` | `stretch` | `flex-start` |
| `flexShrink` | `1` | `0` |
| `position` | `static` | `relative` |

The most important: **`flexDirection` defaults to `column`**. Children stack vertically unless you say otherwise.

**`flex` shorthand.** In CSS, `flex` is a three-value shorthand (`flex-grow flex-shrink flex-basis`). In RN, `flex` is a single number: a positive integer means "take this share of remaining space," `0` means "take only as much as your content needs," and `-1` means "shrink below your declared size if needed." You almost always write `flex: 1` to mean "fill all available space."

```js
// Common pattern: header fixed, content grows, footer fixed
<View style={{ flex: 1 }}>         {/* full screen */}
  <View style={{ height: 56 }}>    {/* fixed header */}
  <ScrollView style={{ flex: 1 }}> {/* grows to fill middle */}
  <View style={{ height: 80 }}>    {/* fixed footer */}
</View>
```

```mermaid
flowchart TD
    Root["Root View<br/>flex: 1"] --> Header["Header<br/>height: 56 (fixed)"]
    Root --> Scroll["ScrollView<br/>flex: 1 (fills remaining space)"]
    Root --> Footer["Bottom bar<br/>height: 80 (fixed)"]
```
*The fixed header and footer claim their own space; the scrollable middle gets whatever is left over.*

**`justifyContent`** controls distribution along the main axis (vertical by default).
**`alignItems`** controls alignment along the cross axis (horizontal by default).

```
flexDirection: 'column'

justifyContent: 'flex-start'    ← items packed at top
justifyContent: 'center'        ← items centered vertically
justifyContent: 'flex-end'      ← items packed at bottom
justifyContent: 'space-between' ← first at top, last at bottom, space between
justifyContent: 'space-around'  ← equal space around each item

alignItems: 'flex-start'  ← items left-aligned
alignItems: 'center'      ← items centered horizontally
alignItems: 'flex-end'    ← items right-aligned
alignItems: 'stretch'     ← items stretch to fill width (default)
```

### Absolute positioning

Setting `position: 'absolute'` removes a view from the flex flow. It is then positioned relative to its nearest ancestor that has `position: 'relative'` (which is the default, so typically the direct parent). Use `top`, `bottom`, `left`, `right` to place it.

```js
const styles = StyleSheet.create({
  badge: {
    position: 'absolute',
    top: -4,
    right: -4,
    width: 18,
    height: 18,
    borderRadius: 9,
    backgroundColor: 'red',
  },
});
```

An absolutely positioned sibling does not push other siblings around — it overlays them. This is the correct pattern for overlays, badges, floating buttons, and tooltips.

### SafeAreaView and safe-area insets

Modern phones have hardware that intrudes into the display rectangle: status bars, notches (Dynamic Island on newer iPhones), rounded corners, and home indicators. If you paint a background edge-to-edge and place a button at the bottom of the screen, on some devices it will hide under the home indicator bar.

`SafeAreaView` from React Native core adds padding equal to the system insets on all four sides. However, the community package `react-native-safe-area-context` is now the standard:

- It provides `useSafeAreaInsets()`, a hook that gives you the exact pixel values per edge.
- It provides `SafeAreaView` and `SafeAreaProvider`.
- It works correctly when you need to apply insets selectively (e.g., only the bottom, not the top, because the top is already handled by a navigation header).

```js
import { SafeAreaProvider, useSafeAreaInsets } from 'react-native-safe-area-context';

function BottomBar() {
  const insets = useSafeAreaInsets();
  return (
    <View style={{ paddingBottom: insets.bottom, backgroundColor: '#fff' }}>
      {/* tab bar items */}
    </View>
  );
}
```

Wrap your entire app in `<SafeAreaProvider>` once, at the root, and then consume `useSafeAreaInsets()` anywhere in the tree.

### Adapting to screen size

Because there are no CSS media queries in RN, size adaptation is done programmatically:

```js
const { width } = Dimensions.get('window');
const isTablet = width >= 768; // rough heuristic — verify against your design targets
```

For more robust adaptation, the community uses `react-native-device-info` (provides `isTablet()`) or builds breakpoints from `Dimensions`. For layouts that need to reflow when the window size changes (foldables, iPad split-screen), listen to `Dimensions` change events or use the `useWindowDimensions` hook:

```js
import { useWindowDimensions } from 'react-native';

function MyScreen() {
  const { width } = useWindowDimensions();
  const numColumns = width >= 600 ? 2 : 1;
  // ...
}
```

`useWindowDimensions` is reactive — the component re-renders when the window size changes. `Dimensions.get()` is a one-time snapshot.

---

## The Workflow (copy this)

When you receive a design and need to build a layout:

1. **Identify the structural regions.** Every screen can be decomposed into: a fixed header, a scrollable middle, and a fixed footer. Some screens omit one or two of these; most real apps have all three.

2. **Draw the box tree on paper.** Before writing code, sketch which `View`s will exist and label each one: "this is fixed 56pt," "this flex: 1 fills the rest," "this is absolute at bottom-right."

3. **Start from the outermost container.** Give the root `View` `flex: 1`. This makes it fill the `SafeAreaProvider`-managed space. Without `flex: 1` on the root, children won't have space to grow into.

4. **Use `flex: 1` on the scrollable region, not a fixed height.** The scrollable middle region should use `flex: 1` so it occupies whatever space the header and footer don't claim. Never hardcode the height of a region that should adapt.

5. **Add `SafeAreaView` (or insets) at the boundaries that touch the screen edges.** If the header is flush with the top, it needs top-inset padding. If the footer is flush with the bottom, it needs bottom-inset padding.

6. **Test on two simulators at once.** Run the small phone (e.g., iPhone SE — a 4.7" form factor) and a tablet (e.g., iPad Pro) side by side. Any hardcoded pixel value that looks fine on one will usually break on the other.

7. **Extract styles into `StyleSheet.create`.** Inline styles are fine for prototyping. Before committing, move them into a `StyleSheet` at the bottom of the file for validation and readability.

```mermaid
flowchart TD
    A["1. Identify structural regions"] --> B["2. Sketch the box tree on paper"]
    B --> C["3. Root View gets flex: 1"]
    C --> D["4. Scrollable region gets flex: 1,<br/>not a fixed height"]
    D --> E["5. Add SafeAreaView / insets<br/>at screen edges"]
    E --> F["6. Test on small phone<br/>and tablet side by side"]
    F --> G["7. Extract styles into<br/>StyleSheet.create"]
```
*Each step assumes the ones before it are already in place — skip the root's `flex: 1` and everything downstream breaks.*

---

## Produce the Artifact

Build the following screen: a fixed **header** with a title, a **scrollable content area** in the middle, and a **pinned bottom action bar** with a single button. The layout must work on both a small phone and a tablet — no hardcoded heights except for the header and button bar, which have intentional fixed heights.

```jsx
// screens/LayoutDemo.js
import React from 'react';
import {
  View,
  Text,
  ScrollView,
  TouchableOpacity,
  StyleSheet,
} from 'react-native';
import {
  SafeAreaProvider,
  SafeAreaView,
  useSafeAreaInsets,
} from 'react-native-safe-area-context';

// -------------------------------------------------------------------
// Header — fixed height, respects status bar via SafeAreaView edges
// -------------------------------------------------------------------
function Header() {
  return (
    <View style={styles.header}>
      <Text style={styles.headerTitle}>My App</Text>
    </View>
  );
}

// -------------------------------------------------------------------
// Scrollable content — takes all remaining vertical space
// -------------------------------------------------------------------
function ContentArea() {
  return (
    <ScrollView
      style={styles.scrollView}
      contentContainerStyle={styles.scrollContent}
    >
      {Array.from({ length: 30 }, (_, i) => (
        <View key={i} style={styles.card}>
          <Text style={styles.cardText}>Card {i + 1}</Text>
        </View>
      ))}
    </ScrollView>
  );
}

// -------------------------------------------------------------------
// Pinned bottom bar — uses insets so button clears the home indicator
// -------------------------------------------------------------------
function BottomBar() {
  const insets = useSafeAreaInsets();
  return (
    <View style={[styles.bottomBar, { paddingBottom: insets.bottom + 12 }]}>
      <TouchableOpacity style={styles.button} activeOpacity={0.8}>
        <Text style={styles.buttonText}>Continue</Text>
      </TouchableOpacity>
    </View>
  );
}

// -------------------------------------------------------------------
// Screen root — outermost SafeAreaView handles top + side insets;
// bottom is handled manually in BottomBar so the bar background
// extends to the physical edge while text stays above the indicator.
// -------------------------------------------------------------------
function LayoutDemoScreen() {
  return (
    <SafeAreaView style={styles.root} edges={['top', 'left', 'right']}>
      <Header />
      <ContentArea />
      <BottomBar />
    </SafeAreaView>
  );
}

// -------------------------------------------------------------------
// Entry point — wrap once in SafeAreaProvider
// -------------------------------------------------------------------
export default function App() {
  return (
    <SafeAreaProvider>
      <LayoutDemoScreen />
    </SafeAreaProvider>
  );
}

// -------------------------------------------------------------------
// Styles
// -------------------------------------------------------------------
const styles = StyleSheet.create({
  root: {
    flex: 1,
    backgroundColor: '#F5F5F5',
  },

  // Header
  header: {
    height: 56,
    backgroundColor: '#1A73E8',
    justifyContent: 'center',
    paddingHorizontal: 16,
  },
  headerTitle: {
    color: '#fff',
    fontSize: 18,
    fontWeight: '600',
  },

  // Scrollable region
  scrollView: {
    flex: 1, // ← critical: fills space between header and bottom bar
  },
  scrollContent: {
    padding: 16,
    gap: 12, // RN supports gap; verify against the RN version you target
  },

  // Individual card
  card: {
    backgroundColor: '#fff',
    borderRadius: 8,
    padding: 16,
    // Shadow — iOS
    shadowColor: '#000',
    shadowOffset: { width: 0, height: 1 },
    shadowOpacity: 0.08,
    shadowRadius: 4,
    // Shadow — Android
    elevation: 2,
  },
  cardText: {
    fontSize: 15,
    color: '#333',
  },

  // Bottom bar
  bottomBar: {
    backgroundColor: '#fff',
    paddingTop: 12,
    paddingHorizontal: 16,
    borderTopWidth: StyleSheet.hairlineWidth,
    borderTopColor: '#E0E0E0',
  },
  button: {
    backgroundColor: '#1A73E8',
    borderRadius: 8,
    height: 48,
    justifyContent: 'center',
    alignItems: 'center',
  },
  buttonText: {
    color: '#fff',
    fontSize: 16,
    fontWeight: '600',
  },
});
```

**What to verify after building:**

- On a small phone, the scroll area fills exactly the space between the blue header and the white bottom bar.
- On a tablet, the same layout stretches proportionally; no element is cut off or overflows.
- On an iPhone with a notch/Dynamic Island, the header title is not obscured by the status bar.
- On an iPhone with a home indicator, the "Continue" button sits above the indicator, not behind it.
- Rotate to landscape on the phone: the bottom bar adjusts because `insets.bottom` is reported correctly in landscape.

**Tablet adaptation (optional extension):** Center the content column on wide screens:

```js
// Add to scrollContent
scrollContent: {
  padding: 16,
  gap: 12,
  maxWidth: 600,         // content never stretches wider than 600pt
  width: '100%',
  alignSelf: 'center',  // centers the column when screen > 600pt
},
```

---

## Pitfalls

### 1. Forgetting `flex: 1` on the root View

**Symptom:** The screen appears blank or only the first child renders in a tiny sliver at the top.

**Why it happens:** Without `flex: 1`, a `View` shrinks to wrap its content. If the content hasn't rendered yet (or is a `ScrollView`), the container collapses to zero height.

**Fix:** Every container that should fill available space needs `flex: 1`. Start at the root and work inward.

```js
// Wrong
<View>
  <Header />
  <ScrollView /> {/* collapses to 0 height */}
</View>

// Right
<View style={{ flex: 1 }}>
  <Header />
  <ScrollView style={{ flex: 1 }} />
</View>
```

---

### 2. Hardcoding heights for adaptive regions

**Symptom:** The layout looks correct on the device you developed on but breaks on every other screen size.

**Why it happens:** You set `height: 600` for the content area based on what visually filled the screen on your simulator.

**Fix:** Never hardcode the height of a region that should adapt. Use `flex: 1` instead. Only hardcode heights for intentionally fixed elements (headers, buttons) and document why.

---

### 3. Putting styles directly on `ScrollView` when you mean `contentContainerStyle`

**Symptom:** Padding or background color set on `ScrollView` is not applied to the scrollable content; or the content background appears only in the visible viewport.

**Why it happens:** `ScrollView` has two style props: `style` (applied to the outer container) and `contentContainerStyle` (applied to the inner scrollable area).

```js
// Background and padding on the scrollable content:
<ScrollView
  style={{ flex: 1 }}                    // outer container: fill space
  contentContainerStyle={{ padding: 16, backgroundColor: '#F5F5F5' }}
/>
```

---

### 4. Using `SafeAreaView` from the wrong package

**Symptom:** Safe-area insets are ignored or always return zero, especially on Android.

**Why it happens:** React Native's built-in `SafeAreaView` has limited Android support and does not expose the inset values. The community standard is `react-native-safe-area-context`.

**Fix:** Always import from `react-native-safe-area-context`, and always wrap your app in `<SafeAreaProvider>`.

---

### 5. Applying the bottom inset to both padding and `height`

**Symptom:** The bottom bar is twice as tall as intended on phones with a home indicator.

**Why it happens:** The bar has a fixed `height` that already accounts for the indicator, and then `paddingBottom: insets.bottom` is added on top.

**Fix:** Decide on one mechanism. The cleaner approach is: use a design height for the visible content (e.g., 48pt for the button), add `paddingBottom: insets.bottom` to push the content up, and let the container's total height grow naturally.

```mermaid
flowchart TD
    Start["Bottom bar needs to clear<br/>the home indicator"] --> Wrong["Fixed height already sized<br/>for the indicator, PLUS<br/>paddingBottom: insets.bottom"]
    Start --> Right["Fixed height for content only,<br/>paddingBottom: insets.bottom<br/>added on top, container grows"]
    Wrong --> WrongResult["Bar renders twice as tall"]
    Right --> RightResult["Bar renders the correct height"]
```
*Picking one mechanism, not both, for the inset is what keeps the bar's height correct.*

---

### 6. Using `Dimensions.get()` without accounting for orientation changes

**Symptom:** The layout is correct in portrait but snaps to wrong column counts in landscape because `width` was read at mount time.

**Fix:** Use `useWindowDimensions()` (reactive) instead of `Dimensions.get()` (snapshot) whenever your layout should respond to rotation or window resizing.

---

### 7. Shadow styles that only appear on one platform

**Symptom:** Card shadows appear on iOS but not Android, or vice versa.

**Why it happens:** iOS uses `shadowColor`, `shadowOffset`, `shadowOpacity`, and `shadowRadius`. Android uses `elevation`. You must set both to get shadows on both platforms.

```js
card: {
  shadowColor: '#000',           // iOS
  shadowOffset: { width: 0, height: 2 },
  shadowOpacity: 0.1,
  shadowRadius: 4,
  elevation: 3,                  // Android
},
```

---

### 8. `gap` availability

**Symptom:** `gap` in `StyleSheet` throws a warning or has no effect.

**Why it happens:** `gap` support was added to Yoga (RN's layout engine) in a relatively recent version. Older RN versions do not support it.

**Fix:** Check the RN changelog for when `gap` was introduced. As a fallback, use `marginBottom` on each child item — it's more verbose but universally supported.

---

## Terms Used

**StyleSheet.create**
A React Native API that takes a plain object of named style rules and returns an optimized reference. Validates style keys in development.

**Logical pixel (point)**
The density-independent unit RN uses for all layout numbers. The runtime multiplies by the device's pixel ratio to produce real screen pixels.

**Pixel ratio**
The number of physical pixels per logical pixel. Common values: 2× (most iPhones and mid-range Androids), 3× (high-end phones). Retrieve with `PixelRatio.get()`.

**Yoga**
The open-source C++ layout engine Facebook built and that React Native uses internally. It implements a subset of Flexbox.

**Main axis**
The axis along which flex children are stacked. In RN the default `flexDirection` is `column`, so the main axis runs top-to-bottom.

**Cross axis**
The axis perpendicular to the main axis. In `column` direction the cross axis runs left-to-right.

**`flex: 1`**
RN's shorthand meaning "this view should grow to fill all remaining space on the main axis, sharing proportionally with other flex siblings."

**`justifyContent`**
Controls distribution of children along the main axis (vertically in `column` mode).

**`alignItems`**
Controls alignment of children along the cross axis (horizontally in `column` mode).

**`position: 'absolute'`**
Removes a view from the flex flow and positions it relative to its nearest `position: 'relative'` ancestor (the default for all views).

**Safe area insets**
The per-edge distances (top, bottom, left, right) by which device hardware (notch, home indicator, rounded corners) intrudes into the display rectangle.

**`SafeAreaView`**
A component (best sourced from `react-native-safe-area-context`) that adds padding equal to the safe area insets on the edges you specify.

**`useSafeAreaInsets()`**
A hook from `react-native-safe-area-context` that returns the four inset values. Use when you need to apply insets selectively or to non-`View` elements.

**`SafeAreaProvider`**
A context provider from `react-native-safe-area-context` that measures the device's safe area and makes the values available to `useSafeAreaInsets()`. Wrap the app root once.

**`contentContainerStyle`**
The style prop on `ScrollView` that applies to the scrollable content area, as opposed to `style`, which applies to the outer fixed container.

**`useWindowDimensions()`**
A built-in RN hook that returns the current `width` and `height` of the window and re-renders when they change. Prefer over `Dimensions.get()` for reactive layouts.

**`elevation`**
The Android-only shadow system. An integer value that maps to a material-design shadow depth.

**`StyleSheet.hairlineWidth`**
A constant equal to the thinnest line the device can render (1 physical pixel). Useful for dividers and borders.

---

## Going Deeper

**Percentage widths.** `width: '50%'` works in RN and is calculated relative to the parent container's width, not the screen. Combine with Flexbox rather than replacing it.

**`flexWrap`.** By default, children that overflow the main axis are clipped. `flexWrap: 'wrap'` causes them to wrap to the next row/column, which is the starting point for grid-like layouts without a `FlatList`.

**`alignSelf`.** Just like CSS, an individual child can override the parent's `alignItems` with its own `alignSelf`. Useful for one-off alignment exceptions in an otherwise uniform row.

**Platform-specific shadows.** iOS and Android shadow APIs are completely separate. Some teams abstract this into a utility style object that sets both; some use a library like `react-native-shadow-2` for uniform cross-platform shadows.

**Reanimated layout animations.** Once you need a layout to *animate* between sizes — a card that expands, a list that reorders — static Flexbox is no longer enough. That is the territory of Reanimated's layout animation API, covered in Lesson 7.

**What comes next — Lesson 3 (Navigation and Multi-Screen Architecture):** A single screen with great layout is just a room. The next lesson connects rooms into a building: you will model navigation as a tree of navigators, pass typed params between screens, and handle the back button correctly on both platforms. The structural discipline you built in this lesson — knowing which container owns which space — transfers directly, because navigation headers and tab bars are just more fixed-height layout regions that the navigator library manages for you.
