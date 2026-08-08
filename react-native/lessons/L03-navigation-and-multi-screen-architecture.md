# Navigation and Multi-Screen Architecture
> **The navigation tree**: Model your app as nested navigators, pass typed params through routes, and handle deep links from a cold start.

**Tier:** Novice  ·  **Lesson handle:** Wire a three-tab app where one tab is a stack (list → detail → edit), pass an item id through route params, and make a deep link open the detail screen directly from a cold start.

---

## Intuition

Imagine a building with a lobby, three wings, and an elevator in one of those wings. The lobby holds the floor plan — it knows how to get you to any wing. Inside the elevator wing, the elevator maintains a stack: you go up to a higher floor, hit the back button, and you return to the floor below. The other two wings are flat — you can teleport in and out of them, but you can't drill deeper.

That building is your React Native app. The lobby is a **tab navigator**: always visible at the bottom of the screen, always showing which wing you're in. The elevator wing is a **stack navigator**: it holds a history of screens you've pushed, and the back arrow (or Android back gesture) pops the topmost one off the stack. The other two wings are simple standalone screens — they live inside the tab navigator but don't need their own sub-navigators.

Deep linking is the fire escape map posted on the outside of the building. It says: "If you receive URL `myapp://items/42`, go directly to Floor 2 (Detail) of Wing 1, with item 42 already loaded — even if the building is currently closed (cold start)."

The library that draws all of this is **React Navigation**. It is the community standard for navigation in React Native; it works in both Expo managed and bare workflows and has first-class TypeScript support. Alternatives exist (react-native-navigation, expo-router), but React Navigation is what you will encounter in most codebases and documentation. Verify its current version and API against the official docs at reactnavigation.org before building.

---

## What's Actually Happening

### Navigation as a tree of navigators

React Navigation models your app as a tree. Every **navigator** is a node in that tree. Navigators come in three main flavors:

- **Stack navigator** — maintains an ordered array (the stack) of screens. Pushing a new screen adds it to the top. Going back pops it. On iOS, a push slides the new screen in from the right; the back arrow slides back left. Android mirrors this with its system back gesture.
- **Tab navigator** — renders a persistent tab bar and shows one screen at a time. Switching tabs doesn't push onto a stack; it swaps which child is visible. Each tab retains its own state (and its own sub-navigator) independently.
- **Drawer navigator** — like tab navigation but the switcher lives behind a slide-in panel, usually triggered by a hamburger icon. Common for dashboards with many sections.

You can nest these freely. A tab navigator can have a stack navigator as one of its tabs, and that stack navigator can contain a drawer navigator. The parent navigator owns the outer chrome (tab bar, drawer toggle); child navigators own their inner chrome (back button, stack header).

```mermaid
flowchart TD
    NC[NavigationContainer] --> RootTab["Tab navigator<br/>(root)"]
    RootTab --> ItemsTab["ItemsTab"]
    RootTab --> ProfileTab["ProfileTab"]
    RootTab --> SettingsTab["SettingsTab"]
    ItemsTab --> ItemsStack["Stack navigator"]
    ItemsStack --> List
    ItemsStack --> Detail
    ItemsStack --> Edit
```

*Each tab is a leaf until the Items tab, which nests its own stack of screens.*

### The NavigationContainer

At the root of your app lives exactly one `NavigationContainer`. It:

1. Holds the **navigation state** — the full serializable snapshot of every navigator's current position. When you press the back button, the state is mutated and the tree re-renders.
2. Provides the **navigation context** — the `useNavigation` hook and `navigation` prop trace back to this container to find the right navigator to dispatch actions to.
3. Is the integration point for **deep links** and **state persistence** — you pass a `linking` config and an optional `initialState` loader here.

### Screen components and the navigation prop

Every screen registered with a navigator receives two special props automatically: `navigation` and `route`.

- `navigation` — an object with methods: `navigate()`, `push()`, `goBack()`, `setOptions()`, `addListener()`, etc. Which methods are available depends on the parent navigator type (stack, tab, drawer).
- `route` — an object containing `name` (the screen name string) and `params` (whatever you passed when navigating to this screen). The params are plain serializable values — strings, numbers, booleans, arrays, plain objects. Never pass functions or class instances as params; they won't survive serialization.

If a component is not a direct screen component, use the `useNavigation()` and `useRoute()` hooks to access these same objects from anywhere in the tree.

### Route params and the params contract

When you navigate to a screen and pass params:

```ts
navigation.navigate('Detail', { itemId: 42 });
```

The `Detail` screen receives `route.params.itemId === 42`. This is how screens communicate downward. If Detail needs to send data *back* to List, the idiomatic pattern is one of three approaches:

1. **Shared state** (Zustand, Context, React Query cache) — the detail screen mutates the store, the list screen re-renders from it.
2. **`navigation.navigate` back with params** — navigate back to the List route and pass updated params; List reads them from `route.params`.
3. **A callback param** — pass a function as a param. This works locally but breaks deep-link serialization, so reserve it for modal flows you control.

For most real apps, shared server state (covered in L04) makes params-as-communication unnecessary beyond the initial id.

### TypeScript and typed params

React Navigation has a typed params system. You declare a param list type for each navigator:

```ts
type RootTabParamList = {
  Items: undefined;     // no params
  Profile: undefined;
  Settings: undefined;
};

type ItemsStackParamList = {
  List: undefined;
  Detail: { itemId: number };
  Edit: { itemId: number };
};
```

You then pass these types to the navigator factory:

```ts
const Tab = createBottomTabNavigator<RootTabParamList>();
const Stack = createNativeStackNavigator<ItemsStackParamList>();
```

TypeScript will now tell you when you pass wrong params or forget required ones. This discipline pays dividends in large codebases where screens are navigated from many places.

### JS-driven vs. native screen primitives

React Navigation's original stack (`@react-navigation/stack`) renders everything in JS — the header, the animation, the gesture handler are all JavaScript-driven. This is flexible but costs a frame of overhead.

The **native stack** (`@react-navigation/native-stack`) uses the platform's own navigation primitives — `UINavigationController` on iOS, `Fragment` transactions on Android — delegated via a thin native module. Transitions are smoother (they happen on the UI thread), the header is a real native header, and the back gesture on iOS matches the system swipe-to-go-back behavior exactly. For new apps, prefer native stack unless you need the customization flexibility of the JS-driven one (custom header animations, fully custom tab bars with complex shared-element transitions).

### Deep linking

Deep linking is the process of opening a specific screen from a URL, whether the app is already running or cold-starting. On iOS this requires a URL scheme registered in `Info.plist` (and optionally Universal Links over HTTPS). On Android it requires an intent filter in `AndroidManifest.xml`. Expo managed workflow handles both with the `expo-linking` package and the `scheme` field in `app.json`.

React Navigation's `linking` prop accepts a config object that maps URL paths to screen names:

```ts
const linking = {
  prefixes: ['myapp://', 'https://myapp.com'],
  config: {
    screens: {
      Items: {
        screens: {
          Detail: 'items/:itemId',
        },
      },
    },
  },
};
```

When the URL `myapp://items/42` arrives, React Navigation walks this config tree, extracts `itemId: '42'` (always a string from the URL; coerce it to a number yourself), and navigates to the Detail screen inside the Items tab's stack, bypassing the List screen. This works identically on cold start and warm start.

```mermaid
sequenceDiagram
    participant User
    participant OS
    participant App
    participant NC as NavigationContainer
    User->>OS: open myapp://items/42
    OS->>App: launch (cold start)
    App->>NC: mount with linking config
    NC->>NC: walk config tree, extract itemId "42"
    NC->>NC: build Items stack as List underneath, Detail on top
    NC-->>User: show Detail screen with itemId 42
```

*List is still on the stack underneath Detail, so the back arrow works, but the user never sees List rendered.*

---

## The Workflow (copy this)

This procedure wires a three-tab app. Tab 1 (Items) is a stack with three screens: List, Detail, Edit. Tabs 2 and 3 are single flat screens. A deep link opens Detail directly.

**Prerequisites:** A working Expo project (created in L01/L02), plus the React Navigation packages installed. Check reactnavigation.org for the current install command — it typically involves `@react-navigation/native`, `@react-navigation/native-stack`, `@react-navigation/bottom-tabs`, and the peer dependencies `react-native-screens` and `react-native-safe-area-context`.

---

**Step 1 — Enable native screens**

In your app entry point (typically `App.tsx` or `index.ts`), call `enableScreens()` from `react-native-screens` before anything renders. This activates the native `Screen` and `ScreenStack` components that back the native stack navigator.

```ts
import { enableScreens } from 'react-native-screens';
enableScreens();
```

In Expo managed workflow, this may already be wired up. Verify against current Expo and React Navigation docs.

---

**Step 2 — Define your param list types**

Create a file `src/navigation/types.ts`. Define every navigator's param list here. This is your single source of truth for what params each screen accepts.

```ts
// src/navigation/types.ts

export type RootTabParamList = {
  ItemsTab: undefined;
  ProfileTab: undefined;
  SettingsTab: undefined;
};

export type ItemsStackParamList = {
  List: undefined;
  Detail: { itemId: number };
  Edit: { itemId: number };
};
```

---

**Step 3 — Build the Items stack navigator**

Create `src/navigation/ItemsStack.tsx`. This component returns a fully configured stack navigator. The navigator renders the List screen by default (it's the first child).

```tsx
// src/navigation/ItemsStack.tsx
import React from 'react';
import { createNativeStackNavigator } from '@react-navigation/native-stack';
import type { ItemsStackParamList } from './types';
import ListScreen from '../screens/ListScreen';
import DetailScreen from '../screens/DetailScreen';
import EditScreen from '../screens/EditScreen';

const Stack = createNativeStackNavigator<ItemsStackParamList>();

export default function ItemsStack() {
  return (
    <Stack.Navigator
      initialRouteName="List"
      screenOptions={{ headerBackTitleVisible: false }}
    >
      <Stack.Screen
        name="List"
        component={ListScreen}
        options={{ title: 'Items' }}
      />
      <Stack.Screen
        name="Detail"
        component={DetailScreen}
        options={{ title: 'Item Detail' }}
      />
      <Stack.Screen
        name="Edit"
        component={EditScreen}
        options={{ title: 'Edit Item' }}
      />
    </Stack.Navigator>
  );
}
```

`headerBackTitleVisible: false` removes the "Items" back label on iOS, which is almost always cleaner for apps. You can override this per-screen with `options` on a specific `Stack.Screen`.

---

**Step 4 — Build the root tab navigator**

Create `src/navigation/RootTabs.tsx`. The Items tab hosts the entire `ItemsStack` component — a navigator inside a tab.

```tsx
// src/navigation/RootTabs.tsx
import React from 'react';
import { createBottomTabNavigator } from '@react-navigation/bottom-tabs';
import type { RootTabParamList } from './types';
import ItemsStack from './ItemsStack';
import ProfileScreen from '../screens/ProfileScreen';
import SettingsScreen from '../screens/SettingsScreen';

const Tab = createBottomTabNavigator<RootTabParamList>();

export default function RootTabs() {
  return (
    <Tab.Navigator screenOptions={{ headerShown: false }}>
      <Tab.Screen
        name="ItemsTab"
        component={ItemsStack}
        options={{ title: 'Items' }}
      />
      <Tab.Screen
        name="ProfileTab"
        component={ProfileScreen}
        options={{ title: 'Profile' }}
      />
      <Tab.Screen
        name="SettingsTab"
        component={SettingsScreen}
        options={{ title: 'Settings' }}
      />
    </Tab.Navigator>
  );
}
```

`headerShown: false` on the tab navigator prevents a double header: the stack navigator inside each tab renders its own header. Without this, you'd see a blank tab-level header above the stack's header on the Items tab.

---

**Step 5 — Define the deep link config**

Create `src/navigation/linking.ts`. Map URL paths to screen names. Note the nested structure mirrors the nested navigator structure.

```ts
// src/navigation/linking.ts
import { LinkingOptions } from '@react-navigation/native';
import type { RootTabParamList } from './types';

const linking: LinkingOptions<RootTabParamList> = {
  prefixes: ['myapp://'],
  config: {
    screens: {
      ItemsTab: {
        screens: {
          Detail: 'items/:itemId',
          Edit: 'items/:itemId/edit',
        },
      },
      ProfileTab: 'profile',
      SettingsTab: 'settings',
    },
  },
};

export default linking;
```

The `:itemId` segment is extracted and injected into `route.params.itemId` as a string. In your screen, coerce: `const id = Number(route.params.itemId)`.

---

**Step 6 — Wire NavigationContainer in App.tsx**

```tsx
// App.tsx
import React from 'react';
import { NavigationContainer } from '@react-navigation/native';
import { enableScreens } from 'react-native-screens';
import RootTabs from './src/navigation/RootTabs';
import linking from './src/navigation/linking';

enableScreens();

export default function App() {
  return (
    <NavigationContainer linking={linking}>
      <RootTabs />
    </NavigationContainer>
  );
}
```

---

**Step 7 — Implement the screen trio**

**ListScreen** — fetches a list and navigates to Detail on tap.

```tsx
// src/screens/ListScreen.tsx
import React from 'react';
import { FlatList, TouchableOpacity, Text, StyleSheet } from 'react-native';
import { useNavigation } from '@react-navigation/native';
import type { NativeStackNavigationProp } from '@react-navigation/native-stack';
import type { ItemsStackParamList } from '../navigation/types';

type Nav = NativeStackNavigationProp<ItemsStackParamList, 'List'>;

const ITEMS = [
  { id: 1, name: 'Espresso' },
  { id: 2, name: 'Cortado' },
  { id: 3, name: 'Flat White' },
];

export default function ListScreen() {
  const navigation = useNavigation<Nav>();

  return (
    <FlatList
      data={ITEMS}
      keyExtractor={(item) => String(item.id)}
      renderItem={({ item }) => (
        <TouchableOpacity
          style={styles.row}
          onPress={() => navigation.navigate('Detail', { itemId: item.id })}
        >
          <Text style={styles.name}>{item.name}</Text>
        </TouchableOpacity>
      )}
    />
  );
}

const styles = StyleSheet.create({
  row: { padding: 16, borderBottomWidth: StyleSheet.hairlineWidth, borderColor: '#ccc' },
  name: { fontSize: 17 },
});
```

**DetailScreen** — reads params, shows item, offers Edit navigation.

```tsx
// src/screens/DetailScreen.tsx
import React from 'react';
import { View, Text, Button, StyleSheet } from 'react-native';
import { useRoute, useNavigation } from '@react-navigation/native';
import type { NativeStackNavigationProp, RouteProp } from '@react-navigation/native-stack';
import type { ItemsStackParamList } from '../navigation/types';

type Nav = NativeStackNavigationProp<ItemsStackParamList, 'Detail'>;
type Route = RouteProp<ItemsStackParamList, 'Detail'>;

export default function DetailScreen() {
  const navigation = useNavigation<Nav>();
  const route = useRoute<Route>();
  const { itemId } = route.params;

  return (
    <View style={styles.container}>
      <Text style={styles.label}>Item ID: {itemId}</Text>
      <Button
        title="Edit"
        onPress={() => navigation.navigate('Edit', { itemId })}
      />
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, padding: 24 },
  label: { fontSize: 20, marginBottom: 16 },
});
```

**EditScreen** — reads params, shows a save button that goes back.

```tsx
// src/screens/EditScreen.tsx
import React from 'react';
import { View, Text, Button, StyleSheet } from 'react-native';
import { useRoute, useNavigation } from '@react-navigation/native';
import type { NativeStackNavigationProp, RouteProp } from '@react-navigation/native-stack';
import type { ItemsStackParamList } from '../navigation/types';

type Nav = NativeStackNavigationProp<ItemsStackParamList, 'Edit'>;
type Route = RouteProp<ItemsStackParamList, 'Edit'>;

export default function EditScreen() {
  const navigation = useNavigation<Nav>();
  const route = useRoute<Route>();
  const { itemId } = route.params;

  return (
    <View style={styles.container}>
      <Text style={styles.label}>Editing item {itemId}</Text>
      <Button title="Save" onPress={() => navigation.goBack()} />
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, padding: 24 },
  label: { fontSize: 20, marginBottom: 16 },
});
```

---

**Step 8 — Test the deep link**

With the Expo Go app or a development build running, open a terminal and fire:

```bash
# iOS simulator
xcrun simctl openurl booted "myapp://items/2"

# Android emulator
adb shell am start -W -a android.intent.action.VIEW -d "myapp://items/2"
```

The app should open (or if already running, switch) directly to the Detail screen with `itemId` equal to `'2'`. You do not pass through the List screen first — the navigator sets up the stack so the back button takes you to List, but you arrive at Detail directly.

---

## Produce the Artifact

By the end of this lesson you should have:

```
src/
  navigation/
    types.ts          ← param list types for every navigator
    ItemsStack.tsx    ← stack: List → Detail → Edit
    RootTabs.tsx      ← tab bar with ItemsStack + 2 flat screens
    linking.ts        ← deep link URL mapping
  screens/
    ListScreen.tsx
    DetailScreen.tsx
    EditScreen.tsx
    ProfileScreen.tsx
    SettingsScreen.tsx
App.tsx               ← NavigationContainer with linking prop
```

The artifact is a running app where:

1. The tab bar is always visible across all three tabs.
2. Tapping a list item pushes Detail onto the Items stack.
3. Tapping Edit in Detail pushes Edit onto the same stack.
4. The back arrow (or Android back gesture) pops correctly at each step.
5. A cold-start URL `myapp://items/2` lands on Detail with itemId 2.

---

## Pitfalls

**1. Double header on the Items tab**

Symptom: two header bars appear on the Items tab — one empty, one with the stack title.

Cause: The tab navigator's `headerShown` defaults to `true` and renders its own header in addition to the stack navigator's header.

Fix: Pass `screenOptions={{ headerShown: false }}` to the `Tab.Navigator`. Let the nested stack own its own headers.

---

**2. Navigating to a nested screen from outside the nesting**

Symptom: You try `navigation.navigate('Detail', { itemId: 1 })` from ProfileScreen and it throws or does nothing.

Cause: `Detail` lives inside `ItemsStack`, which lives inside `ItemsTab`. From a sibling tab, the navigator doesn't know which stack the target belongs to without guidance.

Fix: Use the nested navigation syntax:

```ts
navigation.navigate('ItemsTab', {
  screen: 'Detail',
  params: { itemId: 1 },
});
```

React Navigation resolves the path through the tree, switches to the Items tab, and pushes Detail onto its stack.

---

**3. Route params are strings after a deep link**

Symptom: `itemId` behaves as `'2'` (a string) after arriving via deep link, but as `2` (a number) when navigated programmatically. Comparisons like `itemId === 2` fail.

Cause: URL segments are always strings. React Navigation passes them into params without coercion.

Fix: Always coerce at the point of use: `const id = Number(route.params.itemId)`. Better still, create a small helper: `const itemId = typeof route.params.itemId === 'string' ? Number(route.params.itemId) : route.params.itemId`.

---

**4. Back button on Android pops out of the app instead of going back one screen**

Symptom: From Detail, pressing the Android hardware back button exits the app instead of returning to List.

Cause: There is likely only one screen on the stack — the app navigated to Detail without List underneath it. This happens when a modal navigator is used improperly, or when the screen was opened via `navigation.reset()` with a single route.

Fix: Make sure List is always the initial route. If you're deep-linking into Detail, React Navigation's linking config automatically puts List underneath when it constructs the initial stack. Verify your `linking.ts` config nests Detail inside the correct navigator path.

---

**5. `useNavigation` returns the wrong navigator type**

Symptom: TypeScript complains that `navigate('Detail', { itemId: 1 })` isn't on the type, or autocomplete doesn't show your routes.

Cause: `useNavigation()` without a generic returns a generic navigation object that doesn't know about your specific param list.

Fix: Always provide the typed navigation prop: `useNavigation<NativeStackNavigationProp<ItemsStackParamList, 'List'>>()`. The second generic arg (the current screen name) is needed to narrow which `navigate` overload applies.

---

**6. Stale params after navigating back then forward**

Symptom: You edit an item, navigate back, then push to Detail again — but `route.params` in Detail shows the old item id.

Cause: React Navigation can cache the screen component and preserve its params. If you navigate with `navigate()` to a screen already in the stack, it goes back to that screen instance rather than pushing a new one.

Fix: If you always want a fresh push, use `navigation.push('Detail', { itemId: newId })` instead of `navigate`. `push` always adds a new entry to the stack regardless of whether that screen is already present. `navigate` collapses to the existing instance.

```mermaid
flowchart TD
    S["Stack: List, Detail"] --> Q{"Call navigate('Detail') or push('Detail')?"}
    Q -->|navigate, Detail already on stack| Collapse["Reuse existing Detail instance<br/>old params/state remain"]
    Q -->|push| NewEntry["Add new Detail instance<br/>Stack: List, Detail, Detail"]
```

*`navigate` jumps back to the existing screen instance; `push` always stacks a fresh one.*

---

**7. Header options not applying**

Symptom: You call `navigation.setOptions({ title: 'Custom Title' })` inside a `useEffect`, but the header doesn't change.

Cause: Calling `setOptions` asynchronously after the screen has mounted is fine, but calling it during a stale closure (e.g., inside a then-chain from a fetch without the right deps) may not trigger a re-render.

Fix: For static options, pass them as the `options` prop to `Stack.Screen`. For dynamic options that depend on params or fetched data, use `setOptions` inside a `useEffect` with a proper dependency array. This is the idiomatic React Navigation pattern for data-driven headers.

---

## Terms Used

**NavigationContainer** — The single root component that holds navigation state and provides navigation context to the entire tree. You render it once, at the app root.

**Navigator** — A component that manages a set of child screens and defines the transition model between them (stack, tabs, drawer, etc.).

**Stack navigator** — A navigator that maintains an ordered stack of screens. Navigating pushes; going back pops. The most recently pushed screen is on top and visible.

**Tab navigator** — A navigator that displays a persistent tab bar and renders one child screen (or sub-navigator) at a time. Switching tabs does not push to a stack.

**Drawer navigator** — A navigator that hides a list of sections behind a slide-in panel, typically accessed via a hamburger icon.

**Screen** — A component registered with a navigator via `<Navigator.Screen name="..." component={...} />`. It receives `navigation` and `route` props automatically.

**navigation prop** — The object injected into screen components (or obtained via `useNavigation()`) that exposes methods like `navigate`, `push`, `goBack`, `setOptions`, and event listeners.

**route prop** — The object injected into screen components (or obtained via `useRoute()`) that contains `name` and `params` for the current screen.

**Params** — Plain serializable values (strings, numbers, booleans, plain objects) passed from one screen to another at navigation time. Accessed via `route.params`.

**Param list type** — A TypeScript type that enumerates every screen in a navigator and the shape of its accepted params. Passed as a generic to the navigator factory for type-safe navigation calls.

**Deep link** — A URL (using a custom scheme like `myapp://` or a universal HTTPS link) that instructs the app to open a specific screen, optionally with params, from either a cold start or while already running.

**Linking config** — The object passed to `NavigationContainer`'s `linking` prop that maps URL patterns to screen names in the navigator tree.

**Native stack** — The `@react-navigation/native-stack` variant that delegates animations and back gestures to the platform's native navigation primitives (UINavigationController on iOS, Fragment transactions on Android), resulting in smoother transitions.

**JS-driven stack** — The `@react-navigation/stack` variant where animations, headers, and gestures are implemented in JavaScript. More customizable, slightly more expensive.

**`navigate` vs `push`** — `navigate` goes to an existing screen instance if one is already in the stack; `push` always adds a new instance. Use `push` when each entry should be independent (e.g., drilling into nested categories).

**`goBack`** — Programmatically pops the top screen off the stack, equivalent to the user pressing the back arrow.

**`setOptions`** — Dynamically updates a screen's header options (title, right button, etc.) from within the screen's body, typically called from a `useEffect`.

**`enableScreens`** — A function from `react-native-screens` that activates native Screen components, reducing memory usage and enabling hardware-accelerated transitions.

---

## Going Deeper

With navigation wired, the natural next question is: what happens inside those screens when the user is on a slow network, or when the app restarts and cached data is stale? The current screens use hardcoded data — L04 replaces that with real async data fetching, separating ephemeral UI state from cached server state, and handling the lifecycle of loading, error, and success correctly.

Before moving on, explore these areas:

**Modal presentation** — Screens can be presented modally (slide up from the bottom on iOS) by adding `presentation: 'modal'` to `screenOptions` or individual `options`. Modals have their own close button instead of a back arrow. They're ideal for "create new item" or "confirmation" flows that don't belong in the main stack history.

**Tab bar icons** — Production apps always show icons in the tab bar. The `tabBarIcon` option in `screenOptions` accepts a function receiving `{ focused, color, size }` — return an icon component. `@expo/vector-icons` or `react-native-vector-icons` supply the icon sets. Icon selection dramatically changes perceived quality of the app.

**Linking with Universal Links / App Links** — The `myapp://` scheme works but can be hijacked by other apps that register the same scheme. Apple's Universal Links (HTTPS with an `apple-app-site-association` file on your server) and Android's App Links (HTTPS with `assetlinks.json`) are the hardened alternative. They require server-side setup but are the production standard for anything security-sensitive.

**Screen lifecycle events** — Navigators fire events on screens: `focus` (screen became active) and `blur` (screen became inactive). These are accessible via `navigation.addListener('focus', callback)` or the `useFocusEffect` hook. Use `focus` to refresh data when returning to a list screen after an edit — a pattern you'll use constantly in L04.

**Typed navigation utilities** — As your navigator tree grows, threading the right param list type everywhere becomes tedious. React Navigation provides a `CompositeNavigationProp` utility for combining types across nested navigators. The community pattern of declaring a global `RootStackParamList` that all screens can reference is worth setting up early.

**State persistence** — `NavigationContainer` accepts an `initialState` prop and an `onStateChange` callback. Pairing these with `AsyncStorage` lets the app restore the exact screen the user was on when they last closed it — a small touch that meaningfully improves perceived quality.

The bridge to L04 is this: you now have a screen that opens with an `itemId` param. In L04, you'll use that id to fetch real data, handle the loading state, cache the result, and make the screen behave gracefully when the network is unavailable or slow.
