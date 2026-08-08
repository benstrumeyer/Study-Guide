# Core Components and the Render Model

> **The fundamental shift**: JSX in React Native doesn't describe a web page — it describes a tree of real native widgets, and understanding that gap is the entire job of this lesson.

**Tier:** Beginner  ·  **Lesson handle:** Build a single static profile screen from scratch using only core components — avatar `Image`, name `Text`, a scrollable bio in a `ScrollView` — and explain out loud why `<div>`, `<p>`, and `<img>` don't exist and what each component renders to on iOS and Android.

---

## Intuition

Imagine you are an architect. When you design a building, you draw blueprints: rectangles labeled "bedroom", "kitchen", "bathroom". The blueprint is not the building — it is a precise description of what to build. A contractor reads those blueprints and constructs the real rooms using real materials: lumber, drywall, tile.

React Native works the same way. Your JSX is the blueprint. The "contractor" is the React Native runtime. The real rooms it constructs are native UI widgets: `UILabel` and `UIImageView` on iOS, `TextView` and `ImageView` on Android. You never touch those widgets directly. You write blueprints, and the framework builds the house.

This is why `<div>` doesn't exist in React Native. A `<div>` is an HTML element — it lives in a browser's Document Object Model (DOM), which is a tree of web content rendered by a browser engine. React Native has no browser, no DOM, no HTML parser, and no CSS engine. It has a JavaScript runtime, a native rendering layer, and a thin bridge between them. When you write `<View>`, you are not writing a `<div>` with different spelling — you are describing a native container widget that will be instantiated as a `UIView` on iOS and a `ViewGroup` on Android.

Once you internalize this, everything else follows logically. The primitive catalog is small because native platforms only have so many widget types. The styling system is its own thing because CSS was designed for documents, not native UI. The layout engine (Flexbox) is built in because native layouts have always needed one. None of this is arbitrary — it is what a thin layer over real native views looks like.

---

## What's Actually Happening

### The component tree becomes a native view tree

When your React Native app renders, a few things happen in sequence:

1. **Your JavaScript executes.** Your function components run, JSX is evaluated, and React builds a virtual representation of your UI — a tree of component descriptions in memory.

2. **React diffing happens.** React compares the new tree to the previous one and computes what changed. This is the same reconciliation algorithm React uses on the web.

3. **The bridge (or JSI) carries instructions to the native side.** The list of changes — "create a view here, set this text there, update this image" — is serialized and sent from the JavaScript thread to the native thread.

4. **The native side builds real widgets.** The native renderer reads the instructions and creates, updates, or destroys real native view objects. On iOS this means UIKit views. On Android this means Android View objects. These are exactly the same objects a Swift or Kotlin developer would create by hand.

5. **The platform draws the screen.** The OS composites those native views into pixels just as it would for any other app.

The result: a React Native app is, at the OS level, a real native app. Its scrolling is native scrolling. Its text rendering is native text rendering. Its images are decoded and displayed by the platform's own image pipeline. The user cannot tell the difference because there is no difference — they are looking at the same UIKit and Android widgets used in every other app on their device.

```mermaid
sequenceDiagram
    participant JS as JavaScript Thread
    participant Bridge as Bridge / JSI
    participant Native as Native Thread
    participant OS as Platform Renderer

    JS->>JS: Run components, build virtual tree
    JS->>JS: Diff new tree vs previous tree
    JS->>Bridge: Send list of changes
    Bridge->>Native: Deliver instructions
    Native->>Native: Create, update, or destroy native views
    Native->>OS: Hand off updated view tree
    OS->>OS: Composite views into pixels
```

*Only the diff crosses the bridge — the native side never re-derives the whole tree from scratch.*

### The render loop

A React Native component is a function that maps props and state to a description of UI. That is the entire contract:

```
(props, state) → UI description
```

Every time props change (parent re-renders and passes new values) or state changes (you call `setState` or a `useState` setter), React re-runs your function and produces a new description. React diffs the new description against the old one and sends only the changes to the native side.

This is called the **render loop**: describe → diff → patch → repeat. You never manually update a view. You update state, and the framework figures out what needs to change in the native view tree.

```mermaid
flowchart LR
    A["Describe<br/>(props/state to UI description)"] --> B["Diff<br/>(compare to previous tree)"]
    B --> C["Patch<br/>(send only the changes to native)"]
    C --> A
```

*The loop has no exit — every state change re-enters at "Describe."*

### Why every visible thing must live in the component tree

On the web, you can theoretically manipulate the DOM directly with `document.getElementById`. In React Native, there is no equivalent escape hatch for most purposes — the native view tree is owned and managed by the framework. If a view isn't described by a component in your tree, it doesn't exist. If you stop describing it (by conditionally omitting it), it gets destroyed. The component tree is the single source of truth for everything the user can see.

```mermaid
stateDiagram-v2
    [*] --> Described: JSX includes the component
    Described --> Rendered: native view created
    Rendered --> Destroyed: component omitted from tree
    Destroyed --> [*]
```

*There is no third state — a view is either described and present, or gone.*

### The core component catalog

React Native ships a small, deliberate set of primitive components. These are the ones you will use constantly:

**`View`** — The universal container. Maps to `UIView` (iOS) and `View` (Android). It has no intrinsic visual appearance: no background, no border by default. It is a layout box. Use it for grouping, positioning, and applying styles. Everything you would reach for a `<div>` for on the web, you use `View` for here.

**`Text`** — The only way to render text. Maps to `UILabel` (iOS) and `TextView` (Android). Text must always live inside a `<Text>` component. If you write a string outside of a `<Text>` tag (e.g., directly inside a `<View>`), you will get an error at runtime. There is no implicit text rendering the way browsers render plain text nodes.

**`Image`** — Renders a bitmap image from a local file, a bundled asset, or a remote URL. Maps to `UIImageView` (iOS) and `ImageView` (Android). Unlike `<img>` in HTML, `Image` requires explicit dimensions — it will not infer its size from the source by default.

**`ScrollView`** — A container that can scroll its children. Maps to `UIScrollView` (iOS) and `ScrollView` (Android). Critically: ScrollView renders all of its children at once, even those off-screen. It is appropriate for content of known, bounded length (a short bio, a settings panel). For long lists of dynamic data, you will use `FlatList` or `SectionList` instead — but that is Rung 5's domain.

**`TextInput`** — An editable text field. Maps to `UITextField`/`UITextView` (iOS) and `EditText` (Android).

**`Pressable`** (and the older `TouchableOpacity`) — Makes any view respond to taps. Maps to native gesture recognizers.

**`SafeAreaView`** — A View that automatically insets its content to avoid the device's notch, status bar, and home indicator. Essential for screens that extend edge-to-edge.

**`StatusBar`** — Controls the appearance of the system status bar (light/dark content, background color on Android).

That is most of what you need to build real screens. The catalog is small by design: each primitive maps cleanly to a native counterpart. When you need a component that doesn't exist (a date picker, a map, a camera), you reach for a library that wraps native code — and that library's API still looks like a component in your tree.

### Props vs state: the two inputs to a component

A React Native component has two sources of data:

**Props** are inputs passed by the parent. They are read-only inside the component. If a parent passes `name="Ada Lovelace"`, the child renders that name and cannot change it. Props flow down the tree; events flow up through callback props.

**State** is data the component owns and manages itself. When state changes, the component re-renders. State is created with the `useState` hook and updated with the setter it returns.

The mental model: props are like arguments to a function — the caller decides them. State is like a local variable the function manages between calls.

For a static profile screen (which is what you are building in this lesson), you will mostly use props to pass data into components and state only if you need a dynamic element like a toggle. A profile screen that just displays data is mostly stateless — it receives data as props and renders it.

---

## The Workflow (Copy This)

Here is the exact sequence to follow when building a new screen from scratch in React Native.

**1. Set up your environment.**

If you have not already, initialize a project with Expo (the fastest path for beginners):

```bash
npx create-expo-app ProfileApp
cd ProfileApp
npx expo start
```

Scan the QR code with Expo Go on your phone, or press `i` for iOS simulator / `a` for Android emulator. You should see the default Expo screen.

**2. Create the screen file.**

Create a new file at `screens/ProfileScreen.js` (or `.tsx` if using TypeScript). Start with the minimal skeleton:

```js
import { View, Text, StyleSheet } from 'react-native';

export default function ProfileScreen() {
  return (
    <View style={styles.container}>
      <Text>Hello</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#fff',
  },
});
```

**3. Import your screen in `App.js` and render it.**

```js
import ProfileScreen from './screens/ProfileScreen';

export default function App() {
  return <ProfileScreen />;
}
```

Save and confirm the simulator shows "Hello". You now have a working feedback loop.

**4. Add the avatar image.**

Replace the `<Text>Hello</Text>` with an `Image` component. For this lesson, use a placeholder URL:

```js
import { View, Text, Image, StyleSheet } from 'react-native';

// inside the return:
<Image
  source={{ uri: 'https://placekitten.com/200/200' }}
  style={styles.avatar}
/>
```

```js
// in StyleSheet.create:
avatar: {
  width: 100,
  height: 100,
  borderRadius: 50,
},
```

Note: `Image` with a remote URI always requires explicit `width` and `height`. Without them, nothing renders — the component exists in the tree but has zero size, so it is invisible. This trips up nearly everyone coming from HTML.

**5. Add the name and tagline with `Text` components.**

```js
<Text style={styles.name}>Ada Lovelace</Text>
<Text style={styles.tagline}>Mathematician · Pioneer · First Programmer</Text>
```

```js
name: {
  fontSize: 24,
  fontWeight: 'bold',
  marginTop: 12,
},
tagline: {
  fontSize: 14,
  color: '#888',
  marginTop: 4,
},
```

**6. Add a scrollable bio with `ScrollView`.**

Wrap the bio text in a `ScrollView` so it scrolls if the content overflows the screen:

```js
import { View, Text, Image, ScrollView, StyleSheet } from 'react-native';

// inside the return, after the tagline:
<ScrollView style={styles.bioContainer}>
  <Text style={styles.bioText}>
    Augusta Ada King, Countess of Lovelace, was an English mathematician and
    writer, chiefly known for her work on Charles Babbage's proposed mechanical
    general-purpose computer, the Analytical Engine. She was the first to
    recognise that the machine had applications beyond pure calculation, and
    to have published what is now regarded as the first algorithm intended to
    be carried out by such a machine. As a result, she is often regarded as
    the first computer programmer.
  </Text>
</ScrollView>
```

```js
bioContainer: {
  marginTop: 16,
  paddingHorizontal: 24,
},
bioText: {
  fontSize: 16,
  lineHeight: 24,
  color: '#333',
},
```

**7. Wrap the whole screen in `SafeAreaView`.**

Import `SafeAreaView` and use it as the outermost container so content doesn't hide under the notch or status bar:

```js
import { SafeAreaView, View, Text, Image, ScrollView, StyleSheet } from 'react-native';

export default function ProfileScreen() {
  return (
    <SafeAreaView style={styles.safe}>
      {/* ... rest of content ... */}
    </SafeAreaView>
  );
}

// in StyleSheet:
safe: {
  flex: 1,
  backgroundColor: '#fff',
},
```

**8. Verify on both platforms.**

If you have access to both an iOS simulator and an Android emulator, check both. Confirm the avatar is round, the name is readable, the bio scrolls, and the content doesn't hide under the status bar.

---

## Produce the Artifact

Below is the complete, working `ProfileScreen.js`. Copy this, get it running, then modify it — swap in your own name, write your own bio, change the colors. The goal is to own the feedback loop: change something, see it update.

```js
import {
  SafeAreaView,
  View,
  Text,
  Image,
  ScrollView,
  StyleSheet,
} from 'react-native';

const PROFILE = {
  name: 'Ada Lovelace',
  tagline: 'Mathematician · Pioneer · First Programmer',
  avatarUri: 'https://placekitten.com/200/200',
  bio: `Augusta Ada King, Countess of Lovelace, was an English mathematician
and writer, chiefly known for her work on Charles Babbage's proposed
mechanical general-purpose computer, the Analytical Engine.

She was the first to recognise that the machine had applications beyond
pure calculation, and to have published what is now regarded as the first
algorithm intended to be carried out by such a machine.

As a result, she is often regarded as the first computer programmer. She
also had an interest in phrenology and mesmerism. Byron was her father, which
is to say she came from a family comfortable with building things that had
never existed before.`,
};

export default function ProfileScreen() {
  return (
    <SafeAreaView style={styles.safe}>
      <View style={styles.header}>
        <Image
          source={{ uri: PROFILE.avatarUri }}
          style={styles.avatar}
          accessibilityLabel={`Avatar for ${PROFILE.name}`}
        />
        <Text style={styles.name}>{PROFILE.name}</Text>
        <Text style={styles.tagline}>{PROFILE.tagline}</Text>
      </View>

      <ScrollView
        style={styles.bioContainer}
        contentContainerStyle={styles.bioContent}
      >
        <Text style={styles.sectionLabel}>About</Text>
        <Text style={styles.bioText}>{PROFILE.bio}</Text>
      </ScrollView>
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  safe: {
    flex: 1,
    backgroundColor: '#fff',
  },
  header: {
    alignItems: 'center',
    paddingTop: 32,
    paddingBottom: 16,
    borderBottomWidth: StyleSheet.hairlineWidth,
    borderBottomColor: '#e0e0e0',
  },
  avatar: {
    width: 100,
    height: 100,
    borderRadius: 50,
    backgroundColor: '#eee', // shows while the image loads
  },
  name: {
    marginTop: 12,
    fontSize: 24,
    fontWeight: '700',
    color: '#111',
  },
  tagline: {
    marginTop: 4,
    fontSize: 14,
    color: '#888',
    textAlign: 'center',
    paddingHorizontal: 32,
  },
  bioContainer: {
    flex: 1,
  },
  bioContent: {
    padding: 24,
  },
  sectionLabel: {
    fontSize: 12,
    fontWeight: '600',
    letterSpacing: 1,
    color: '#aaa',
    textTransform: 'uppercase',
    marginBottom: 8,
  },
  bioText: {
    fontSize: 16,
    lineHeight: 26,
    color: '#333',
  },
});
```

Walk through this component and narrate it to yourself, out loud or in writing:

- "This `SafeAreaView` will become a `UIView` subclass on iOS that knows about safe area insets. On Android it maps to a container that respects the status bar."
- "This `Image` with `source={{ uri: '...' }}` will call the platform's native image-loading pipeline. On iOS that's `SDWebImage` under the hood in older Expo versions, or the platform's built-in loader. On Android it goes through Fresco or Glide."
- "This `ScrollView` is a `UIScrollView` on iOS with momentum scrolling, rubber banding at the edges, and all the platform behavior I expect — for free."

That narration is the mental model this lesson is building. You want to see native widgets, not browser elements, when you read your JSX.

---

## Pitfalls

### 1. Reaching for `<div>`, `<p>`, `<span>`, or `<img>`

**Mistake:** Typing web HTML tags out of muscle memory.

**What happens:** A runtime error: `"div" is not a valid component`. React Native does not know what `<div>` means. There is no HTML parser.

**Fix:** `<div>` → `<View>`. `<p>` and `<span>` → `<Text>`. `<img>` → `<Image>`. `<button>` → `<Pressable>` wrapping a `<Text>`.

Keep this mapping on a sticky note until it is automatic.

---

### 2. Rendering text outside a `<Text>` component

**Mistake:**

```js
<View>
  Hello, world
</View>
```

**What happens:** A runtime error: `"Text strings must be rendered within a <Text> component."` Unlike browsers, which will happily display orphaned text nodes, React Native enforces that all visible text lives in a `<Text>`.

**Fix:**

```js
<View>
  <Text>Hello, world</Text>
</View>
```

---

### 3. Forgetting dimensions on `Image` with a URI source

**Mistake:**

```js
<Image source={{ uri: 'https://example.com/photo.jpg' }} />
```

**What happens:** The image exists in the component tree but renders as a zero-size box. You see nothing.

**Why:** When you use a local bundled asset (`source={require('./photo.jpg')}`), React Native can read the image dimensions at build time and use them as defaults. For remote URIs, it has no way to know the dimensions until the image is downloaded, so it defaults to zero.

**Fix:** Always provide explicit `width` and `height` in the style for URI sources. If you want the image to be responsive, use a percentage or calculate from screen dimensions — but always provide something.

```js
<Image source={{ uri: '...' }} style={{ width: 100, height: 100 }} />
```

---

### 4. Using `ScrollView` for long lists of dynamic data

**Mistake:** Wrapping fifty list items in a `ScrollView` because scrolling works.

**What happens:** ScrollView renders all children immediately, regardless of whether they are visible. With fifty items this is fine. With five hundred it is slow. With five thousand it will crash or make the app feel broken.

**Why it matters now:** The habit forms early. Even if your first screen has only a short bio, recognize that `ScrollView` is appropriate for short, bounded content. When you have data that comes from an API and might be long, you want `FlatList` — but that is Rung 5.

**Fix for now:** `ScrollView` is correct here for a bio section. Just know its limitation and remember "short bounded content = ScrollView, long dynamic lists = FlatList."

---

### 5. Forgetting `SafeAreaView` and wondering why content hides under the notch

**Mistake:** Using `View` as the root element and noticing that on newer iPhones the status bar overlaps your content.

**Why:** Modern iPhones (and some Android devices) have notches, dynamic islands, or curved corners. The OS will draw your views behind these elements unless you tell it not to. `SafeAreaView` handles this automatically.

**Fix:** Use `SafeAreaView` as the root of every screen. If you need more control, the `useSafeAreaInsets` hook from the `react-native-safe-area-context` library gives you exact inset values you can apply manually.

---

### 6. Mutating state directly instead of using the setter

**Mistake:**

```js
const [count, setCount] = useState(0);
// somewhere later:
count = count + 1; // wrong
```

**What happens:** The variable updates but React doesn't know it changed, so the component doesn't re-render. The screen stays stale.

**Fix:** Always use the setter:

```js
setCount(count + 1); // correct
```

Or with a function updater for safety:

```js
setCount(prev => prev + 1); // best when new value depends on old value
```

React schedules a re-render when the setter is called, diffing the new output and patching the native view tree.

---

### 7. Treating `StyleSheet.create` as mandatory

**Mistake (misunderstanding):** Assuming inline styles are always wrong, or that `StyleSheet.create` does meaningful optimization.

**Reality:** `StyleSheet.create` validates your style objects in development (catching typos like `fontWieght`) and can improve performance slightly by sending style IDs over the bridge rather than full objects. But inline styles work fine for learning and for one-off styles. Don't let this be a source of confusion — start with `StyleSheet.create` as a habit because the validation is useful, but don't think inline styles are broken.

---

## Terms Used

**Component** — A function that takes props (and optionally manages state) and returns a description of UI. The fundamental unit of composition in React Native.

**JSX** — A syntax extension that lets you write what looks like HTML inside JavaScript. It compiles to `React.createElement(...)` calls. In React Native, JSX describes native widgets, not HTML elements.

**Props** — Read-only inputs passed from a parent component to a child. They customize the child's appearance or behavior. Changing props in the parent causes the child to re-render.

**State** — Data owned and managed by a component. Changing state via the setter triggers a re-render. Created with the `useState` hook.

**Re-render** — When React re-runs your function component because props or state changed, producing a new UI description to diff against the previous one.

**Reconciliation** — React's diffing process: comparing the previous UI description tree to the new one and computing the minimal set of changes to apply to the native view tree.

**Native view tree** — The tree of actual native UI objects (UIKit views on iOS, Android Views on Android) that the OS renders to the screen. React Native manages this tree on your behalf.

**Bridge / JSI** — The communication layer between the JavaScript thread and the native thread. The bridge serializes messages; JSI (JavaScript Interface) is the newer, lower-latency mechanism that lets JS hold direct references to native objects. You don't need to interact with either directly at this level, but knowing it exists explains why cross-thread communication has a cost.

**`View`** — The core container component. Maps to `UIView` (iOS) and `ViewGroup` (Android). The substitute for `<div>`.

**`Text`** — The only way to render text content. Maps to `UILabel`/`UITextView` (iOS) and `TextView` (Android).

**`Image`** — Renders a bitmap from a local asset or remote URI. Maps to `UIImageView` (iOS) and `ImageView` (Android).

**`ScrollView`** — A scrollable container that renders all its children at once. Appropriate for short, bounded content.

**`SafeAreaView`** — A container that automatically insets its content to avoid device notches, status bars, and home indicators.

**`StyleSheet.create`** — A helper that validates style objects in development and returns an optimized reference. Not strictly required, but a useful convention.

**`flex: 1`** — A Flexbox shorthand meaning "take all available space in the main axis." On a root container, it means "fill the screen."

**Fiber** — React's internal reconciliation engine (used under the hood). You will not use this term directly, but it explains why React can schedule and interrupt renders efficiently.

---

## Going Deeper

You have built a static screen and internalized why JSX in React Native describes native widgets, not HTML. Every visible thing is a component in the tree; there is no DOM escape hatch. The render loop — describe, diff, patch, repeat — is the only mechanism React uses to communicate with the native side.

**What to study next:**

- **`StyleSheet` properties in full:** React Native's style system covers a subset of CSS (no cascade, no inheritance except inside `Text`, no pseudo-selectors). The Flexbox defaults differ from the web: the default `flexDirection` is `'column'`, not `'row'`. This trips up every web developer. [Consult the official React Native docs on Layout with Flexbox before proceeding to Rung 2.]

- **The `useState` and `useEffect` hooks:** This lesson kept state minimal. You will need `useEffect` the moment your screen fetches data — Rungs 3 and 4 depend on it.

- **Platform-specific files:** React Native lets you create `MyComponent.ios.js` and `MyComponent.android.js` — the bundler picks the right one at build time. You don't need this yet, but knowing it exists explains how libraries handle platform differences cleanly.

**Bridge to Rung 2:** The profile screen you just built has no layout beyond stacking elements vertically. Real screens have cards, rows, grids, and elements that need to align and space correctly across screen sizes. Rung 2 — Flexbox Layout and Styling — takes the same mental model (no CSS cascade, everything is a box, you describe layout with style props) and gives you the full toolkit for arranging those boxes. The key surprise: RN's Flexbox defaults differ from the web, and mastering those defaults is the difference between a screen that works on one phone and a screen that works on all of them.
