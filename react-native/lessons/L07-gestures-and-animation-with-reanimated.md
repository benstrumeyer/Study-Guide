# Gestures and Animation with Reanimated
> **Off-thread motion**: Fluid, finger-tracking interactions require running animations on the UI thread — worklets, not setState.

**Tier:** Advanced  ·  **Lesson handle:** Build a swipe-to-dismiss card or a draggable bottom sheet that tracks the finger in real time and springs to a resting position — and prove it stays smooth even while the JS thread is artificially busy.

---

## Intuition

Imagine you are painting a portrait while someone keeps asking you questions. Every time they interrupt you, your brush stops moving. If they talk fast enough, the painting appears to stutter — freezing, lurching, freezing again. That is exactly what happens when you drive animations with `setState`: the JavaScript thread is your painter, and every render cycle, network callback, and event handler is someone talking to it. The frame budget is roughly 16 ms. JS rarely finishes in time.

Now imagine you hire a second painter who works in complete silence in the next room. You describe the animation once — "start here, end there, spring constant X" — and that painter runs without interruption no matter how loud the room next door gets. That is the Reanimated model. The second painter is the **UI thread**. The description you hand over is a **worklet**. The variable both painters share to coordinate is a **shared value**.

The practical upshot: a bottom sheet that tracks your finger at 60 fps (or 120 fps on ProMotion screens) even while the JavaScript thread is busy parsing a large JSON response, running a re-render cascade, or doing anything else. The finger never feels disconnected from the element.

Gesture Handler is the companion library that captures touch events on the UI thread and feeds them directly to Reanimated without ever touching JavaScript. Together they form the modern RN animation stack.

---

## What's Actually Happening

### Two threads, one app

React Native runs JavaScript on a background thread (historically called the "JS thread" or "Shadow thread"). The native UI is drawn on the **main thread** (called the UI thread on Android, the main thread on iOS). In the old architecture, these communicated over an asynchronous **bridge** — a serialization bottleneck that meant every animation driven from JS had to serialize values, cross the bridge, and arrive on the UI thread, only to do it again next frame. Even at best, you paid the serialization cost. At worst, the bridge was congested and frames dropped.

**React Native Reanimated** (the library, often imported as `react-native-reanimated`) solves this by letting you write small JavaScript functions called **worklets** that are compiled and executed directly on the UI thread. They never cross the bridge during the animation loop.

**React Native Gesture Handler** solves the other half: it replaces the default RN touch system (which routes through JS) with native recognizers on each platform (UIGestureRecognizer on iOS, GestureDetector on Android). These recognizers report gesture state directly to Reanimated worklets — again, no bridge.

```mermaid
flowchart TD
  subgraph Old["Old model: driven from JS"]
    A1["JS thread: setState"] --> A2["Serialize"]
    A2 --> A3["Bridge"]
    A3 --> A4["UI thread: apply one frame"]
    A4 -.next frame.-> A1
  end

  subgraph New["Reanimated model: driven on UI thread"]
    B1["Gesture Handler: native recognizer"] --> B2["UI thread worklet"]
    B2 --> B3["Shared value updated"]
    B3 --> B4["Animated style re-runs"]
    B4 --> B2
  end
```
*The old loop round-trips through JS every frame; the new one stays on the UI thread entirely.*

### Shared values

A **shared value** is the synchronization primitive between the JS thread and the UI thread. You create one with `useSharedValue(initialValue)`. Reads and writes from JS look like `sharedValue.value = 0`. Inside a worklet, the same access is synchronous on the UI thread. Because both sides see the same underlying slot, a gesture handler can update the value on the UI thread and Reanimated can read it — all without round-tripping through JS.

### Animated styles

You apply motion by creating an **animated style** with `useAnimatedStyle(() => { ... })`. The callback is a worklet. Every time a shared value it references changes, the callback re-runs on the UI thread and the result is applied directly to the native view — zero JS involvement during the animation.

### Animation functions

Reanimated provides **animation functions** that you assign to shared values: `withSpring`, `withTiming`, `withDecay`, `withSequence`, `withRepeat`. When you write `sharedValue.value = withSpring(0)`, you are not setting the value to zero immediately — you are telling the UI thread to animate toward zero using a spring physics model. The function returns a special descriptor; the runtime on the UI thread consumes it frame by frame.

### Interpolation

`interpolate` maps an input range to an output range. If your card's horizontal translation goes from 0 to 300, you can interpolate opacity from 1 to 0 over that same range. Both the translation and the opacity are derived from the same shared value, so they stay perfectly synchronized without any explicit coordination.

### Gesture Handler's role

The `Gesture` API (the newer, composable API) lets you declare gestures as objects and compose them:

```js
const pan = Gesture.Pan()
  .onUpdate(e => { /* runs on UI thread */ })
  .onEnd(e => { /* runs on UI thread */ });

const tap = Gesture.Tap().onEnd(() => { /* ... */ });

const composed = Gesture.Race(pan, tap);
```

You wrap your component with `<GestureDetector gesture={composed}>`. The detector attaches the native recognizers. Callbacks are automatically treated as worklets — they run on the UI thread.

### The `runOnJS` escape hatch

Sometimes you need to call back into JavaScript from a worklet — for example, to call a React state setter when the user completes a dismiss gesture. You cannot call JS functions directly from a worklet. Instead, wrap the JS function with `runOnJS(myJsFunction)(arg)`. This schedules a call back to the JS thread asynchronously.

---

## The Workflow (copy this)

1. **Install the libraries.** You need `react-native-reanimated` and `react-native-gesture-handler`. With Expo managed workflow, both are included in the Expo SDK; check the Expo docs for the version bundled with your SDK. In a bare workflow, follow the native installation steps in each library's docs (Reanimated needs a Babel plugin; Gesture Handler needs a root-level wrap and, on Android, a MainActivity change). Verify current docs — installation steps have changed between major versions.

2. **Add the Reanimated Babel plugin** to `babel.config.js`:

   ```js
   module.exports = {
     presets: ['babel-preset-expo'],
     plugins: ['react-native-reanimated/plugin'],
   };
   ```

   The plugin transforms functions annotated with `'worklet'` (or functions called by the Gesture API) so the Reanimated runtime can serialize and move them to the UI thread. Without it, you get a cryptic error at runtime.

3. **Wrap your app root** with `<GestureHandlerRootView style={{ flex: 1 }}>`. Gesture Handler needs this boundary to set up its native event system. Forgetting it is the single most common setup mistake — taps work but complex gestures silently fail.

4. **Create a shared value** for each animatable dimension: `const translateX = useSharedValue(0)`.

5. **Write an animated style** with `useAnimatedStyle`. Reference shared values inside; Reanimated tracks the dependencies automatically.

6. **Declare the gesture** with `Gesture.Pan()` (or Tap, Pinch, Rotation, etc.). Set callbacks with `.onUpdate` and `.onEnd`. Inside `.onEnd`, decide the resting position and assign an animation function to the shared value.

7. **Apply the style** by using `<Animated.View style={[staticStyles, animatedStyle]}>`. Animated.View is from Reanimated (`import Animated from 'react-native-reanimated'`), not from `react-native`.

8. **Wrap with GestureDetector**: `<GestureDetector gesture={pan}><Animated.View ...></GestureDetector>`.

9. **Test on a real device or a high-fidelity emulator**. Simulator frame timing is not reliable for judging smoothness. The Flipper / Reanimated dev tools can show which thread a value is being driven from.

10. **Artificially busy the JS thread** to prove thread isolation works. Drop this snippet somewhere in your JS:
    ```js
    useEffect(() => {
      const interval = setInterval(() => {
        // Burn ~100ms every 200ms on the JS thread
        const start = Date.now();
        while (Date.now() - start < 100) {}
      }, 200);
      return () => clearInterval(interval);
    }, []);
    ```
    If the animation still tracks your finger smoothly, the worklet is running on the UI thread. If it stutters, something is being driven from JS.

---

## Produce the Artifact

Below is a complete swipe-to-dismiss card. Read every comment — the architecture is the lesson.

```tsx
import React from 'react';
import { StyleSheet, Text, View, Dimensions } from 'react-native';
import Animated, {
  useSharedValue,
  useAnimatedStyle,
  withSpring,
  withTiming,
  interpolate,
  Extrapolation,
  runOnJS,
} from 'react-native-reanimated';
import {
  Gesture,
  GestureDetector,
  GestureHandlerRootView,
} from 'react-native-gesture-handler';

const SCREEN_WIDTH = Dimensions.get('window').width;
// How far (px) the card must travel before we commit the dismiss
const DISMISS_THRESHOLD = SCREEN_WIDTH * 0.4;

interface SwipeCardProps {
  label: string;
  onDismiss: () => void;
}

function SwipeCard({ label, onDismiss }: SwipeCardProps) {
  // Shared values live on the UI thread; the JS thread can read/write .value
  const translateX = useSharedValue(0);
  const translateY = useSharedValue(0);

  // Animated style: a worklet that runs on the UI thread every frame
  const cardStyle = useAnimatedStyle(() => {
    // Rotate proportionally to horizontal drag, capped at ±20 degrees
    const rotate = interpolate(
      translateX.value,
      [-SCREEN_WIDTH, 0, SCREEN_WIDTH],
      [-20, 0, 20],
      Extrapolation.CLAMP,
    );

    // Fade out as the card approaches the dismiss threshold
    const opacity = interpolate(
      Math.abs(translateX.value),
      [0, DISMISS_THRESHOLD],
      [1, 0.4],
      Extrapolation.CLAMP,
    );

    return {
      transform: [
        { translateX: translateX.value },
        { translateY: translateY.value },
        { rotate: `${rotate}deg` },
      ],
      opacity,
    };
  });

  // The pan gesture — callbacks are automatically worklets (UI thread)
  const pan = Gesture.Pan()
    .onUpdate((event) => {
      // event.translationX / Y are the cumulative drag from touch-start
      translateX.value = event.translationX;
      translateY.value = event.translationY;
    })
    .onEnd((event) => {
      const shouldDismiss = Math.abs(event.translationX) > DISMISS_THRESHOLD;

      if (shouldDismiss) {
        // Fling the card off-screen in the direction the user was dragging
        const targetX = event.translationX > 0 ? SCREEN_WIDTH * 1.5 : -SCREEN_WIDTH * 1.5;
        translateX.value = withTiming(targetX, { duration: 250 }, (finished) => {
          // Third arg to withTiming is a completion callback — also a worklet.
          // runOnJS bridges back to the JS thread to call the React callback.
          if (finished) runOnJS(onDismiss)();
        });
      } else {
        // Spring back to center — withSpring uses physics, not a fixed duration
        translateX.value = withSpring(0, { damping: 20, stiffness: 200 });
        translateY.value = withSpring(0, { damping: 20, stiffness: 200 });
      }
    });

  return (
    <GestureDetector gesture={pan}>
      {/* Animated.View from reanimated, not from react-native */}
      <Animated.View style={[styles.card, cardStyle]}>
        <Text style={styles.label}>{label}</Text>
        <Text style={styles.hint}>Swipe left or right to dismiss</Text>
      </Animated.View>
    </GestureDetector>
  );
}

// Root component — GestureHandlerRootView must wrap everything
export default function App() {
  const [cards, setCards] = React.useState(['Card A', 'Card B', 'Card C']);

  const dismissTop = () => setCards((prev) => prev.slice(1));

  return (
    <GestureHandlerRootView style={styles.root}>
      <View style={styles.stack}>
        {cards.map((label, i) => (
          // Only the topmost card receives a gesture; the rest are inert
          i === 0 ? (
            <SwipeCard key={label} label={label} onDismiss={dismissTop} />
          ) : (
            <View key={label} style={[styles.card, styles.cardBehind, { top: i * 8 }]}>
              <Text style={styles.label}>{label}</Text>
            </View>
          )
        ))}
        {cards.length === 0 && (
          <Text style={styles.empty}>All cards dismissed</Text>
        )}
      </View>
    </GestureHandlerRootView>
  );
}

const styles = StyleSheet.create({
  root: { flex: 1, backgroundColor: '#f0f0f0' },
  stack: { flex: 1, alignItems: 'center', justifyContent: 'center' },
  card: {
    width: SCREEN_WIDTH * 0.85,
    height: 220,
    borderRadius: 16,
    backgroundColor: '#fff',
    alignItems: 'center',
    justifyContent: 'center',
    position: 'absolute',
    shadowColor: '#000',
    shadowOpacity: 0.12,
    shadowRadius: 12,
    shadowOffset: { width: 0, height: 4 },
    elevation: 6,
  },
  cardBehind: { zIndex: -1 },
  label: { fontSize: 24, fontWeight: '700', color: '#1a1a1a' },
  hint: { marginTop: 8, fontSize: 13, color: '#999' },
  empty: { fontSize: 18, color: '#777' },
});
```

**Extend it into a draggable bottom sheet** by changing the axis: use `translateY` as the primary shared value, clamp upward travel, and snap to two resting positions (open / closed) in `.onEnd` based on velocity (`event.velocityY`) rather than distance. The pattern is identical — only the threshold logic changes.

```mermaid
flowchart TD
  Start(["pan.onEnd(event)"]) --> Q1{"abs(translationX) > DISMISS_THRESHOLD?"}
  Q1 -->|Yes| D1["translateX = withTiming(targetX, ...)"]
  D1 --> D2["on finish, runOnJS(onDismiss)()"]
  Q1 -->|No| S1["translateX = withSpring(0)"]
  S1 --> S2["translateY = withSpring(0)"]
```
*Distance past the threshold decides whether the card flings off-screen or springs back to center.*

---

## Pitfalls

### 1. Forgetting the Babel plugin

**Symptom:** Runtime error like `"Calling worklet from the JS thread is not supported"` or the animation drives from JS instead of the UI thread (you can tell because it stutters when the JS thread is busy).

**Fix:** Add `plugins: ['react-native-reanimated/plugin']` to `babel.config.js` and restart the bundler with the cache cleared (`npx expo start --clear` or `npx react-native start --reset-cache`). The plugin must come after any preset transforms.

---

### 2. Missing GestureHandlerRootView

**Symptom:** Taps work, but Pan or Pinch gestures are silently swallowed — your `.onUpdate` callback never fires.

**Fix:** Wrap the outermost component in `<GestureHandlerRootView style={{ flex: 1 }}>`. It must be a true ancestor in the component tree, not a sibling.

---

### 3. Calling JS functions directly from a worklet

**Symptom:** `TypeError: X is not a worklet` or the call silently does nothing.

**Fix:** Any JS-thread function (setState, a navigation call, a Redux dispatch) must be wrapped with `runOnJS`. Example:
```js
// Wrong — calling React setState from UI thread directly
.onEnd(() => { setDismissed(true); }) // crashes or silently fails

// Correct
.onEnd(() => { runOnJS(setDismissed)(true); })
```

```mermaid
sequenceDiagram
  participant G as Gesture recognizer
  participant U as UI thread worklet
  participant J as JS thread

  G->>U: onEnd(event)
  U->>U: run worklet logic
  U->>J: runOnJS(setDismissed)(true)
  J->>J: React state update, re-render
```
*The worklet cannot call setDismissed directly, it has to schedule the call back onto the JS thread.*

---

### 4. Reading .value inside JSX (not inside useAnimatedStyle)

**Symptom:** The component re-renders correctly but you're getting stale values, or you're using `.value` to drive conditional rendering and it's always showing the initial state.

**Fix:** Shared values are not reactive to React's render system. Reading `translateX.value` in JSX gives you a snapshot at render time, not a live subscription. Live derived values for JSX belong in `useDerivedValue` + `useAnimatedProps`, or you bridge back to React state with `useAnimatedReaction` + `runOnJS`. Never read `.value` directly in JSX to drive rendering.

---

### 5. Using Animated from react-native instead of react-native-reanimated

**Symptom:** The style updates don't seem to apply; no errors thrown.

**Fix:** Reanimated exports its own `Animated` object. Import it explicitly:
```js
import Animated from 'react-native-reanimated';
// NOT: import { Animated } from 'react-native';
```
The styles returned from `useAnimatedStyle` only work with Reanimated's `Animated.View`, `Animated.Text`, etc.

---

### 6. Driving animations with setState (the naive approach)

**Symptom:** You wired up a PanResponder and called `setState({ x: event.dx })`. The card tracks the finger on an idle simulator but stutters badly on a real device under load.

**Fix:** This is the entire reason Reanimated exists. `setState` queues a React re-render, which runs on the JS thread, which serializes, which crosses (at minimum) a conceptual bridge to the UI thread. Under any meaningful JS load you will drop frames. The migration path: replace `useState` for animation values with `useSharedValue`, replace PanResponder with the Gesture API, replace conditional `style` objects with `useAnimatedStyle`.

---

### 7. Misunderstanding withSpring's config

**Symptom:** The spring overshoots wildly, or the animation feels sluggish and damp.

**Fix:** `withSpring` uses physics parameters — `damping`, `stiffness`, and `mass` — not duration. Higher damping = less oscillation. Lower stiffness = slower. Typical "snappy" UI values are in the range of damping 15–25, stiffness 150–300. There is no magic formula; try values in the Reanimated Playground (reanimated.dev has an interactive one) and transfer to code.

---

### 8. Composing conflicting gestures without simultaneousWithExternalGesture

**Symptom:** Your swipeable card is inside a ScrollView. Vertical scrolling works or horizontal swipe works, but not both.

**Fix:** Gesture composition requires explicit declaration. Use `Gesture.Simultaneous` for recognizers that should both fire, or `.simultaneousWithExternalGesture(scrollRef)` to tell Gesture Handler to cooperate with a ScrollView's native recognizer. This is one of the more nuanced parts of the library — read the official docs on gesture composition carefully.

---

## Terms Used

**Worklet** — A JavaScript function annotated (by the Babel plugin) for execution on the UI thread. Worklets cannot close over arbitrary JS-thread state; they can only access other worklets and shared values.

**Shared value** — A synchronization primitive created with `useSharedValue`. Readable and writable from both the JS thread (via `.value`) and the UI thread (inside worklets). The mechanism by which gesture callbacks and animated styles stay in sync without crossing the bridge per frame.

**useAnimatedStyle** — A hook that accepts a worklet returning a style object. Reanimated re-runs the worklet on the UI thread whenever referenced shared values change, applying the result directly to the native view.

**useSharedValue** — The hook that creates a shared value. The initial argument sets the starting value.

**withSpring / withTiming / withDecay** — Animation descriptors. Assigned to a shared value's `.value`, they instruct the UI-thread runtime to advance the value toward a target over time using physics (spring), a fixed curve (timing), or momentum (decay).

**interpolate** — Maps an input number (the shared value) through an input range to an output range. Used for derived properties like opacity, rotation, and scale that should move in sync with a primary translation.

**Extrapolation.CLAMP** — Tells `interpolate` not to extrapolate beyond the defined input range. Without it, a value that overshoots the range produces an extrapolated output (opacity could go negative, for example).

**runOnJS** — A Reanimated utility that wraps a JS-thread function so it can be scheduled from a worklet. The call is asynchronous (it posts to the JS event loop).

**GestureDetector** — The Gesture Handler component that attaches native recognizers to its single child. Replaces the older `PanGestureHandler` / `TapGestureHandler` JSX components.

**GestureHandlerRootView** — A required root boundary component from Gesture Handler. Must wrap the entire app (or at least the subtree containing gestures).

**Gesture.Pan / Gesture.Tap / Gesture.Pinch** — Factory functions returning gesture configuration objects. Chainable with `.onBegin`, `.onUpdate`, `.onEnd`, `.onFinalize`, and composition helpers.

**Gesture.Simultaneous / Gesture.Race / Gesture.Exclusive** — Composition primitives. Simultaneous fires all recognizers together; Race fires the first to activate and cancels the rest; Exclusive fires only the recognizer that activates first.

**UI thread** — The native main thread responsible for drawing frames. In Reanimated's model, worklets and gesture callbacks run here, isolated from JavaScript work.

**JS thread** — React Native's JavaScript execution context. React renders, state updates, network callbacks, and most application logic run here.

**Bridge** — The (now legacy) serialized communication channel between JS and native. The old animation approach used this per-frame; Reanimated's worklet model bypasses it for the animation loop.

**Velocity** — The speed of a gesture at the moment it ends, exposed as `event.velocityX` / `event.velocityY` in `.onEnd`. Used to implement fling-to-dismiss (if the user flicks fast enough, dismiss even if the threshold wasn't reached).

---

## Going Deeper

**Compose more gestures.** The pan-dismiss card is one pattern. Practice building a pinch-to-zoom image viewer (combine `Gesture.Pinch` and `Gesture.Pan` with `Gesture.Simultaneous`) and a pull-to-refresh indicator (clamp vertical translation, drive a progress ring with `interpolate`). Each exercise reinforces the same model; the complexity grows only in the gesture logic.

**Learn useDerivedValue and useAnimatedReaction.** `useDerivedValue` creates a read-only shared value derived from others — useful for complex transforms computed from multiple inputs. `useAnimatedReaction` watches a shared value and runs a worklet side effect, or bridges back to JS with `runOnJS` — useful for syncing animation progress into React state for conditional rendering.

**Study the Reanimated layout animations.** Entering/exiting animations (`FadeIn`, `SlideInLeft`, `ZoomOut`) and shared element transitions are built on the same worklet model but require only a prop on `Animated.View`. They are fast to add and cover many common cases without writing custom gesture logic.

**Read the Gesture Handler docs on scroll view integration.** The interaction between Gesture Handler and ScrollView is the most common production pain point. The docs explain `simultaneousWithExternalGesture`, `waitFor`, and `blocksExternalGesture` — all of which become necessary the moment your swipeable component lives inside a list.

**Bridge to the next rung.** L08 opens the black box below Reanimated itself: how JavaScript actually talks to native code via JSI, and why Fabric and TurboModules — the "New Architecture" — make worklets possible without a bridge at all. Understanding L07 gives you the user-facing intuition; L08 gives you the mechanism that makes it work.
