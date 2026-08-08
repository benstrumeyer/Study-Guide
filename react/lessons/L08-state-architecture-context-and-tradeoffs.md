# State Architecture: Context, Co-location, and Tradeoffs
> **Where does this state belong?**: Elevating from "how do I share state" to "where should each piece of state live and at what cost."

**Tier:** Advanced  ·  **Lesson handle:** Take a multi-screen app with prop-drilling and state sprawl, produce a written state map (local / lifted / contextual / server-state), then refactor — splitting one bloated context to kill a re-render storm, justifying every placement decision.

---

## Intuition

Imagine a large open-plan office. Early on, when it is just three people, everyone shouts across the room and it works fine. Then the team grows to fifty. Now every announcement — whether it is "free donuts in the kitchen" or "the fire alarm is a drill" — reaches all fifty desks simultaneously, whether those people care or not. Productivity collapses.

State in a React application has exactly this pathology. When a team is small (the component tree is shallow, state is local), shouting across the room is fine. When the app grows, every piece of state needs an address that matches how widely it actually needs to be heard:

- **Whisper** (local state): only the person next to you needs to know.
- **Team channel** (lifted state): your immediate cluster needs it.
- **Company-wide broadcast** (context): everyone with a subscription is notified — and that notification carries a cost.
- **External service** (server state / external store): managed by a system outside the React tree entirely.

The architectural skill this lesson develops is assigning the right "broadcast level" to every piece of state, so that changes wake up exactly the components that need them and no others.

---

## What's Actually Happening

### The React Context re-render contract

`React.createContext` produces a context object with a `Provider`. Every time the value prop passed to that `Provider` changes — by reference — React walks the subtree and schedules a re-render on **every component that called `useContext` (or the new `use()` hook) with that context**, regardless of which part of the value they actually read.

This is not a bug. It is the documented, intentional contract. React has no way to know, at the Provider level, that a consumer only cares about one field of a composite value object. The entire value is compared by reference (`Object.is`), and if the reference changed, every consumer is notified.

```jsx
// Every render of App creates a new object literal — even if count and theme
// haven't changed. Every consumer re-renders on every App render.
function App() {
  const [count, setCount] = useState(0);
  const [theme, setTheme] = useState('light');

  return (
    <AppContext.Provider value={{ count, setCount, theme, setTheme }}>
      <UI />
    </AppContext.Provider>
  );
}
```

The value `{ count, setCount, theme, setTheme }` is a new object on every render of `App`. Every consumer re-renders. This is the re-render storm.

```mermaid
flowchart TD
    A[App renders] --> B["New value object created<br/>{count, setCount, theme, setTheme}"]
    B --> C{"Reference changed?<br/>(Object.is check)"}
    C -->|Yes| D[React notifies every useContext consumer]
    D --> E[ThemeButton re-renders]
    D --> F[CountDisplay re-renders]
    D --> G[Every other consumer re-renders]
```

*React can't see which field a consumer reads — a changed reference wakes every subscriber, whether it cares about `theme` or not.*

### React 19 and the `use()` hook

React 19 introduced `use()` as a more flexible replacement for `useContext`. The critical difference: `use()` can be called **conditionally** (after early returns, inside loops), whereas `useContext` cannot. The re-render semantics are identical — the entire context value change still triggers all consumers. `use()` is a developer-experience improvement, not a performance fix.

```jsx
// React 19+
import { use } from 'react';

function ThemeButton() {
  const { theme } = use(ThemeContext); // can be called after an early return
  return <button className={theme}>Click</button>;
}
```

### Co-location: the first line of defense

Before reaching for context, ask whether the state needs to be shared at all. **Co-location** means placing state as close as possible to where it is actually used:

- If only one component reads and sets a value, it should live in `useState` inside that component.
- If two siblings need the same value, lift it to their nearest common ancestor — and no higher.
- Only when that ancestor is far away (many layers) or unknown (the consuming component is in a library or a slot) does context become appropriate.

The practical test: draw the component tree. Find every component that reads the state. The nearest common ancestor is the ceiling. Anything above the ceiling is over-lifting.

### The four state categories

A mature React application has four distinct categories of state, and each has a natural home:

| Category | Definition | Natural tool |
|---|---|---|
| **Local UI state** | Belongs to one component; no one else cares | `useState`, `useReducer` inside the component |
| **Shared UI state** | Multiple components need to read/write; purely client-side | Lifted state, or Context if the ancestor is far away |
| **Global environment state** | Theme, locale, authenticated user, feature flags — rarely changes | Context (splitting contexts by update frequency) |
| **Server state** | Remote data — fetched, cached, revalidated, mutated | TanStack Query, SWR, or framework data-fetching |

Getting server state out of your client-side store is often the biggest single win in a real refactor. Most "global state" in Redux stores is just cached API responses that belong in TanStack Query.

### Context splitting

When a single context holds unrelated values that change at different rates, split it. Components that only need the slow-changing value (theme) should never re-render when the fast-changing value (notification count) changes.

```jsx
// Before: one context, every consumer re-renders when either changes
const AppContext = createContext(null);

// After: two contexts, consumers only subscribe to what they need
const ThemeContext = createContext('light');
const NotificationsContext = createContext([]);
```

### Memoizing the context value

When you cannot or do not want to split contexts, wrapping the value in `useMemo` keeps the reference stable across renders of the Provider, as long as its inputs have not changed:

```jsx
function App() {
  const [count, setCount] = useState(0);
  const [theme, setTheme] = useState('light');

  const themeValue = useMemo(() => ({ theme, setTheme }), [theme]);
  const countValue = useMemo(() => ({ count, setCount }), [count]);

  return (
    <ThemeContext.Provider value={themeValue}>
      <CountContext.Provider value={countValue}>
        <UI />
      </CountContext.Provider>
    </ThemeContext.Provider>
  );
}
```

Now a `ThemeButton` that consumes only `ThemeContext` will not re-render when `count` changes, because `themeValue`'s reference is stable until `theme` itself changes.

### The useReducer + Context pattern

For non-trivial shared client state, pair `useReducer` with context. The reducer handles the logic; context distributes the dispatch function and the derived slices. Because `dispatch` is a stable reference (React guarantees this), components that only dispatch but don't read the state can consume a separate `DispatchContext` and will never re-render due to state changes.

```jsx
const StateContext = createContext(null);
const DispatchContext = createContext(null);

function AppProvider({ children }) {
  const [state, dispatch] = useReducer(reducer, initialState);

  // dispatch is stable — no useMemo needed for it
  return (
    <DispatchContext.Provider value={dispatch}>
      <StateContext.Provider value={state}>
        {children}
      </StateContext.Provider>
    </DispatchContext.Provider>
  );
}

// This component re-renders only when state changes
function Counter() {
  const { count } = use(StateContext);
  return <span>{count}</span>;
}

// This component NEVER re-renders due to state changes
function IncrementButton() {
  const dispatch = use(DispatchContext);
  return <button onClick={() => dispatch({ type: 'increment' })}>+</button>;
}
```

```mermaid
flowchart TD
    A[IncrementButton calls dispatch] --> B[reducer computes new state]
    B --> C[StateContext value changes]
    B --> D["DispatchContext value unchanged<br/>(dispatch is stable)"]
    C --> E[Counter re-renders]
    D --> F[IncrementButton does NOT re-render]
```

*Splitting state from dispatch means the button that only fires actions never re-renders when the count it doesn't display changes.*

### External stores: Zustand, Jotai, Redux Toolkit

When Context's broadcast semantics become genuinely painful even after splitting and memoizing, external stores let consumers **select** slices of state and only re-render when their selected slice changes. This is the key architectural difference:

- **Context**: re-renders every consumer on any value change.
- **External store with selector**: re-renders only consumers whose selected value changed.

**Zustand** is the lightest option — a plain JS store outside the React tree, with `useStore(selector)` for fine-grained subscriptions:

```js
import { create } from 'zustand';

const useStore = create((set) => ({
  count: 0,
  theme: 'light',
  increment: () => set((s) => ({ count: s.count + 1 })),
  setTheme: (t) => set({ theme: t }),
}));

// Only re-renders when count changes, not when theme changes
function Counter() {
  const count = useStore((s) => s.count);
  return <span>{count}</span>;
}
```

**Jotai** takes an atomic approach — small atoms of state that can be composed, derived, and subscribed to independently. Excellent for interactive UIs with many independently-moving parts (spreadsheets, rich-text editors, form builders).

**Redux Toolkit** remains the right call for large, multi-team applications where strict action-logging, time-travel debugging, and formal middleware (async flows via RTK Query or Redux-Saga) justify the structure overhead.

**The key principle**: choose the tool that matches the access pattern, not the one you used last time.

### Server state is a separate category

Fetched data is not client state. It lives on a server, has a staleness lifetime, can be re-fetched, and is shared implicitly across components via cache key — not via React tree. Treating fetched data as client state (putting it in `useState` and managing loading/error manually) is the most common over-engineering trap in React apps.

**TanStack Query** (formerly React Query) is the canonical tool for this. It handles:
- Deduplication of parallel requests for the same key
- Background revalidation (stale-while-revalidate)
- Cache invalidation and optimistic updates
- Automatic retry and error state

```jsx
function UserProfile({ userId }) {
  const { data: user, isPending, isError } = useQuery({
    queryKey: ['user', userId],
    queryFn: () => fetchUser(userId),
  });

  if (isPending) return <Skeleton />;
  if (isError) return <ErrorMessage />;
  return <Profile user={user} />;
}
```

No global store needed. No manual loading state. No prop-drilling of fetched data. Components that need the same `['user', userId]` key share the cache automatically.

### Refs: the imperative escape hatch

`useRef` gives you a mutable box whose contents do not trigger re-renders. It has two distinct use cases:

1. **Persisting a value across renders without triggering re-renders**: timers, interval IDs, previous values.
2. **Accessing a DOM node directly**: focus management, measuring layout, triggering animations imperatively.

In React 19, refs can be passed as regular props to function components. You no longer need `forwardRef` for the simple case of forwarding a ref to a DOM element:

```jsx
// React 19+: ref is just a prop
function FancyInput({ ref, ...props }) {
  return <input ref={ref} {...props} />;
}

// Parent
const inputRef = useRef(null);
<FancyInput ref={inputRef} placeholder="Type here" />
```

`forwardRef` still has a place when you need `useImperativeHandle` — which lets a child expose a **custom, minimal API** to its parent's ref rather than the raw DOM node:

```jsx
import { useRef, useImperativeHandle, forwardRef } from 'react';

const VideoPlayer = forwardRef(function VideoPlayer({ src }, ref) {
  const videoRef = useRef(null);

  useImperativeHandle(ref, () => ({
    play() { videoRef.current.play(); },
    pause() { videoRef.current.pause(); },
    // The parent cannot access .currentTime, .volume, etc. — by design
  }));

  return <video ref={videoRef} src={src} />;
});
```

The parent receives a stable object with `play` and `pause`. The underlying DOM node's full API remains encapsulated. This is the only legitimate use case for `useImperativeHandle` — and a narrow one. Reaching for refs when you could use state and events is almost always the wrong call. Refs are a last resort.

---

## The Workflow (copy this)

Use this procedure whenever you inherit or build a multi-screen React app that has prop-drilling or state sprawl.

**1. Audit: produce a state inventory.**
Walk every component in the app. For each piece of state (every `useState`, every prop that changes over time, every piece of data fetched from an API), write one line:
```
<StateName> | <CurrentHome> | <Who reads it> | <Who writes it>
```

**2. Classify each item into one of the four categories.**
- Local UI state — only one component; stay where it is.
- Shared UI state — multiple components; check if lifting to nearest common ancestor is sufficient.
- Global environment state — theme, locale, auth; candidate for context.
- Server state — fetched from an API; belongs in TanStack Query or SWR, not client state.

```mermaid
flowchart TD
    A[State item] --> B{Fetched from a server?}
    B -->|Yes| C[Server state: TanStack Query / SWR]
    B -->|No| D{Read by only one component?}
    D -->|Yes| E[Local UI state: useState in place]
    D -->|No| F{"Nearest common ancestor close by?"}
    F -->|Yes| G[Shared UI state: lift to that ancestor]
    F -->|No, or rarely changes| H[Global environment state: Context]
```

*Each classification question eliminates a tier — the goal is the lowest tier that still answers "who needs this."*

**3. Move server state out first.**
This step alone frequently eliminates 60–70% of "global state" in apps that weren't using a data-fetching library. Identify every `useState` / `useEffect` pair that fetches data, and replace with `useQuery`.

**4. Co-locate what remains.**
For items you classified as local, push the state down into the component that owns it. Delete the prop-drilling chain.

**5. Split context by update frequency.**
Group the remaining shared/global state into contexts by how often they change:
- Rarely (theme, locale, feature flags) → one context
- Occasionally (auth user) → one context
- Frequently (notification count, cart contents) → separate context or external store

**6. Memoize Provider values.**
Wrap each context's value in `useMemo` (for objects/arrays) or `useCallback` (for functions). Verify that `dispatch` from `useReducer` is not wrapped — it is already stable.

**7. Profile before and after.**
Use the React DevTools Profiler. Record a typical user interaction. Inspect the flame graph to confirm that components you expected to stop re-rendering have in fact stopped. Numbers matter; assumptions do not.

**8. Consider an external store if context still hurts.**
If after splitting and memoizing you still see unnecessary re-renders on fast-changing state, introduce Zustand or Jotai. This is a deliberate choice, not a default.

---

## Produce the Artifact

Below is a skeleton for the written state map. Fill it in for your own app before touching any code. Doing this in writing forces the clarity that refactoring without a plan never achieves.

```
=== STATE MAP: <App Name> ===

--- SERVER STATE (move to TanStack Query / SWR) ---
[ ] currentUser         → useQuery(['me'], fetchMe)
[ ] productList         → useQuery(['products', filters], fetchProducts)
[ ] orderHistory        → useQuery(['orders', userId], fetchOrders)

--- GLOBAL ENVIRONMENT STATE (Context, split by frequency) ---
[ ] theme               → ThemeContext   (changes: rarely)
[ ] locale              → ThemeContext   (changes: rarely)
[ ] authToken           → AuthContext    (changes: on login/logout)
[ ] currentUserId       → AuthContext    (changes: on login/logout)

--- SHARED CLIENT STATE (lift or Context) ---
[ ] cartItems           → CartContext + useReducer  (changes: often)
[ ] notificationCount   → NotificationContext       (changes: often)
[ ] selectedFilters     → lift to <ProductPage>     (only ProductPage subtree)

--- LOCAL STATE (stays where it is) ---
[ ] isDropdownOpen      → <NavMenu> local useState
[ ] formDraft           → <CheckoutForm> local useState
[ ] activeTab           → <SettingsTabs> local useState

--- REFS (imperative / no re-render needed) ---
[ ] searchInputRef      → <SearchBar> useRef for programmatic focus
[ ] videoPlayerRef      → <VideoPlayer> useImperativeHandle (play/pause API)
```

Once the map is written, the refactor becomes mechanical: move server state to queries, create the split contexts, co-locate the local state, and add `useMemo` to Provider values. Profile to confirm.

---

Here is a concrete before/after for the most common fix — splitting a bloated context:

**Before: one context, one re-render storm**

```jsx
// AuthAndThemeContext.jsx
export const AppContext = createContext(null);

export function AppProvider({ children }) {
  const [user, setUser] = useState(null);
  const [theme, setTheme] = useState('light');
  const [notifications, setNotifications] = useState([]);

  // New object on every render of AppProvider
  return (
    <AppContext.Provider value={{ user, setUser, theme, setTheme, notifications, setNotifications }}>
      {children}
    </AppContext.Provider>
  );
}

// NavBar re-renders every time notifications change, even though it only uses theme
function NavBar() {
  const { theme } = useContext(AppContext); // subscribed to the whole thing
  return <nav className={theme}>...</nav>;
}
```

**After: split contexts, memoized values**

```jsx
// contexts/ThemeContext.jsx
export const ThemeContext = createContext(null);

// contexts/AuthContext.jsx
export const AuthContext = createContext(null);

// contexts/NotificationsContext.jsx
export const NotificationsContext = createContext(null);

// providers/AppProvider.jsx
export function AppProvider({ children }) {
  const [user, setUser] = useState(null);
  const [theme, setTheme] = useState('light');
  const [notifications, setNotifications] = useState([]);

  const themeValue = useMemo(() => ({ theme, setTheme }), [theme]);
  const authValue  = useMemo(() => ({ user, setUser }),   [user]);
  // notifications is an array — memoize to prevent new ref on every render
  const notifValue = useMemo(() => ({ notifications, setNotifications }), [notifications]);

  return (
    <ThemeContext.Provider value={themeValue}>
      <AuthContext.Provider value={authValue}>
        <NotificationsContext.Provider value={notifValue}>
          {children}
        </NotificationsContext.Provider>
      </AuthContext.Provider>
    </ThemeContext.Provider>
  );
}

// NavBar now only re-renders when theme changes — not on auth or notification changes
function NavBar() {
  const { theme } = use(ThemeContext);
  return <nav className={theme}>...</nav>;
}

// NotificationBell only re-renders when notifications change
function NotificationBell() {
  const { notifications } = use(NotificationsContext);
  return <span>{notifications.length}</span>;
}
```

---

## Pitfalls

**Pitfall 1: Putting server state in Context or a global store.**

The most frequent mistake in React apps. Every fetched response ends up in a Redux store or a Context, with manual loading and error state alongside it. The fix is structural: treat server state as its own category. Move it to TanStack Query. Delete the loading/error boilerplate. The component tree becomes dramatically simpler.

**Pitfall 2: Creating a new context value object every render.**

```jsx
// Wrong: new object on every render, every consumer re-renders
<MyContext.Provider value={{ user, logout }}>

// Right: stable reference until user changes
const value = useMemo(() => ({ user, logout }), [user, logout]);
<MyContext.Provider value={value}>
```

Forgetting `useMemo` around a Provider value is the most common reason a "split context" refactor produces no measurable improvement.

**Pitfall 3: Over-lifting state.**

"What if something else needs this later?" is not a reason to put state in context. Lifting state to the nearest common ancestor is often far enough. Context should be reserved for state whose nearest common ancestor is genuinely far away or is the app root itself.

**Pitfall 4: Using `useEffect` to sync between pieces of client state.**

If you find yourself writing `useEffect(() => { setDerivedValue(compute(a, b)); }, [a, b])`, you are deriving state inside an effect. This creates a double-render, a stale-state window, and unnecessary complexity. Compute derived values during render instead:

```jsx
// Wrong
const [total, setTotal] = useState(0);
useEffect(() => { setTotal(items.reduce((s, i) => s + i.price, 0)); }, [items]);

// Right: compute during render, no effect needed
const total = items.reduce((s, i) => s + i.price, 0);
```

(This was covered in depth in L06; it bears repeating here in the architecture context.)

**Pitfall 5: Reaching for refs instead of state.**

`useRef` does not trigger re-renders. If the UI needs to reflect a value, that value is state, not a ref. Refs are for values the render output does not depend on (timer IDs, previous values for comparison) and for imperative DOM interactions (focus, scroll, media playback). Using a ref where state is appropriate produces a component whose UI goes stale silently.

**Pitfall 6: Exposing raw DOM nodes through `useImperativeHandle`.**

The point of `useImperativeHandle` is to expose a **minimal, stable API** — not to leak the entire DOM node. Exposing `ref.current = domNode` to the parent is the same as not using `useImperativeHandle` at all. Define exactly the methods the parent legitimately needs, and nothing more.

**Pitfall 7: Choosing an external store before verifying context actually hurts.**

"Context is slow" is a meme, not a law. Context with split providers and memoized values is fast enough for the vast majority of applications. Add Zustand or Jotai only after the React DevTools Profiler shows unnecessary re-renders that splitting + memoizing did not fix. Reaching for a library first adds bundle weight and an abstraction layer without a confirmed benefit.

**Pitfall 8: Nesting all global contexts in one massive Provider.**

```jsx
// The Provider pyramid of doom — common, but fragile
<RouterContext.Provider>
  <AuthContext.Provider>
    <ThemeContext.Provider>
      <CartContext.Provider>
        <NotificationsContext.Provider>
          <App />
        </NotificationsContext.Provider>
      </CartContext.Provider>
    </ThemeContext.Provider>
  </AuthContext.Provider>
</RouterContext.Provider>
```

This is not inherently wrong, but it becomes unmaintainable at scale. Compose Providers into a single `AppProviders` wrapper component, or use a small utility that composes an array of providers:

```jsx
function AppProviders({ children }) {
  return (
    <AuthProvider>
      <ThemeProvider>
        <CartProvider>
          {children}
        </CartProvider>
      </ThemeProvider>
    </AuthProvider>
  );
}
```

---

## Terms Used

**Co-location** — placing state in the component (or the nearest common ancestor) that actually uses it, rather than lifting it higher than necessary.

**Context splitting** — dividing a single large context into multiple smaller contexts, each covering one domain or update frequency, so consumers only subscribe to what they need.

**Nearest common ancestor** — the highest component in the tree that is a parent of all components that need a given piece of state; the correct lift target.

**Re-render storm** — when a context value change propagates re-renders to a large number of consumers unnecessarily, typically because the value object is recreated every render.

**Server state** — data that originates on a remote server, has a staleness lifetime, and should be managed by a dedicated data-fetching library (TanStack Query, SWR) rather than client-side state tools.

**Client state** — UI state that is purely local to the browser session and does not need to be persisted or fetched from a server (theme, form drafts, open/close toggles).

**Selector** — a function passed to an external store's hook that picks a slice of the store's state; the component only re-renders when the selected slice changes.

**`use()` hook** — introduced in React 19; a more flexible replacement for `useContext` that can be called conditionally or after early returns, while retaining the same re-render semantics.

**`forwardRef`** — a React API that wraps a component to allow a parent to pass a `ref` prop that the child can attach to a DOM node or expose via `useImperativeHandle`. In React 19, simple ref-forwarding no longer requires `forwardRef` — ref is just a prop.

**`useImperativeHandle`** — a hook that lets a child component define exactly which properties and methods are exposed on its ref, rather than exposing the raw DOM node.

**Stable reference** — an object or function whose identity (`===`) does not change between renders, preventing downstream consumers from re-rendering due to a reference change alone.

**TanStack Query** — a server-state management library for React that handles fetching, caching, background revalidation, deduplication, and mutation with minimal boilerplate.

**Zustand** — a lightweight external store for React with selector-based subscriptions; consumers only re-render when their selected slice changes.

**Jotai** — an atomic state library for React; state is broken into small atoms that components subscribe to independently.

---

## Going Deeper

- **React docs: Passing Data Deeply with Context** — the authoritative walkthrough of when and how to use context, including the Provider pattern and splitting strategy. (react.dev)
- **React docs: Scaling Up with Reducer and Context** — the official pattern for pairing `useReducer` with separate state and dispatch contexts for complex shared state.
- **TanStack Query documentation** — study the `queryKey` design, `staleTime` / `gcTime` (formerly `cacheTime`) configuration, and optimistic updates. These are the levers that replace most of what people put in Redux stores.
- **Zustand README** — the selector pattern and the `subscribeWithSelector` middleware, which are the practical implementation of "re-render only on the slice I care about."
- **React DevTools Profiler** — practice reading flame graphs. Every re-render optimization starts with a measurement, not a guess.
- **`use-context-selector`** — a community library that adds selector semantics to standard React Context, useful as a stepping stone before committing to an external store.

**Bridge to L09:** You now know where state lives and how to distribute it cheaply. The next rung — Concurrency, Suspense, and Performance at Scale — asks what happens when the state *changes* create UI work that is too expensive to finish synchronously. React's concurrency model (`useTransition`, `useDeferredValue`, `Suspense`) is the toolkit for keeping interfaces responsive when state updates are slow — and it plugs directly into the server-state and data-fetching patterns you built here.
