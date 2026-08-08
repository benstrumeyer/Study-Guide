# Concurrency, Suspense, and Performance at Scale

> **Responsive under load**: React's concurrency toolkit lets you declare what is urgent, what can wait, and what is still loading — so typing never freezes, slow renders never block fast ones, and loading states are expressed in markup instead of scattered flags.

**Tier:** Expert  ·  **Lesson handle:** Build a search-over-large-dataset screen that stays responsive: wrap the filtering update in a transition, use `useDeferredValue` for the expensive results list, add a `Suspense` boundary with an error boundary fallback for a lazily-loaded detail panel, and demonstrate (via the Profiler) that typing never blocks.

---

## Intuition

Imagine a restaurant kitchen during a dinner rush. The head chef has two queues: one for table orders and one for prep work. When a new table order arrives, prep work gets set aside — the chef doesn't finish slicing vegetables mid-stroke if a ticket just came in. Once the ticket is handled, prep resumes. The kitchen stays responsive to diners even though there is a continuous background load.

React's concurrent renderer works the same way. Before React 18, the renderer was like a single-threaded cook who would not look up from a long task. A slow render would block the entire browser — keystrokes would queue, the UI would freeze, and users would notice. The concurrent renderer introduces a priority system: some updates are urgent (typing, button presses) and some are non-urgent (re-filtering a 50,000-row dataset, re-rendering a heavy chart). React can interrupt, suspend, and resume non-urgent work so that urgent work always gets through.

The key insight is that this priority is **opt-in and explicit**. React does not guess what is urgent. You tell it — with `useTransition`, `useDeferredValue`, and `Suspense` — and it schedules accordingly.

Three ideas frame everything in this lesson:

1. **Transitions** — a state update you mark as non-urgent. React may delay it, show stale UI a little longer, and let higher-priority updates interrupt it.
2. **Deferred values** — a derived value you let lag behind its source. The heavy consumer always sees a slightly-old version while React prepares the new one off the critical path.
3. **Suspense** — a declarative loading boundary. Instead of `if (loading) return <Spinner>`, you write `<Suspense fallback={<Spinner />}>` and React fills in the fallback automatically when a child suspends.

These three compose. Transitions trigger Suspense boundaries to show their fallbacks. Error boundaries wrap Suspense to catch failures. `React.lazy` uses Suspense to load bundles on demand. The `use()` API makes any promise suspendable from inside a component, conditionally if needed. Virtualization keeps long lists from consuming the DOM in the first place. The React Profiler tells you whether any of this is actually helping.

---

## What's actually happening

### The concurrent renderer and interruptibility

React's render phase (computing what the DOM should look like) has always been pure and side-effect-free. That purity is what makes interruptibility safe: React can stop mid-render, throw away the partial work, and restart with fresh state. In legacy (synchronous) mode, React never did this — it would render to completion no matter how long it took. In concurrent mode (the default since React 18), React can pause rendering, yield to the browser's event loop, and resume later.

This is invisible to most components. Nothing in your JSX changes. The difference is that React now has a lane system internally: it assigns each update a priority and processes high-priority lanes first. When a high-priority update arrives while a low-priority render is in progress, React abandons the low-priority work, processes the urgent update, then retries the low-priority work.

### `useTransition` and `startTransition`

```ts
const [isPending, startTransition] = useTransition();
```

`startTransition` wraps a state update to mark it as non-urgent. React will start the update but allow it to be interrupted. `isPending` is `true` while the transition is in flight — you can use it to show a subtle "stale" indicator on the old UI rather than a full spinner.

In React 19, `startTransition` can accept an **async function**. React tracks the pending state across the async work, so `isPending` stays `true` until the async callback resolves. This makes it straightforward to wrap a fetch + setState sequence in a single transition without manually managing a loading flag.

```tsx
const [isPending, startTransition] = useTransition();

function handleSearch(query: string) {
  startTransition(async () => {
    const results = await fetchResults(query);
    setResults(results);
  });
}
```

What happens under the hood: React commits the urgent update (the controlled input value) immediately. Then it begins rendering the transition update (the new results list) in the background. If the user types another character before that render finishes, React abandons the in-progress background render and starts fresh with the newer value. The user never experiences a lag on their keystrokes.

```mermaid
sequenceDiagram
    participant User
    participant Input
    participant React
    participant List

    User->>Input: type "a"
    Input->>React: setInputValue("a"), urgent
    React->>Input: commit immediately
    React->>List: begin background render, query="a"
    User->>Input: type "ab" (before render finishes)
    Input->>React: setInputValue("ab"), urgent
    React->>Input: commit immediately
    React->>React: abandon in-progress render for "a"
    React->>List: begin background render, query="ab"
    List-->>User: commit once render is ready
```
*Typing always commits immediately; the transition render is thrown away and restarted whenever a newer keystroke arrives.*

### `useDeferredValue`

```ts
const deferredQuery = useDeferredValue(query);
```

`useDeferredValue` is the value-level complement to `useTransition`. You hand it a value that changes frequently; it gives you back a version of that value that lags slightly behind. Components that consume the deferred value will re-render only after React has time, without blocking the render that produced the original value.

Use `useDeferredValue` when you do not control the state setter — for example, when the expensive component is deep in the tree and you cannot wrap its update in `startTransition` at the source. If you do control the setter, `useTransition` at the source is cleaner.

```mermaid
flowchart TD
    Q{"Do you control the state setter?"}
    Q -->|Yes| T["Use useTransition at the source"]
    Q -->|"No, consumer is deep in the tree"| D["Use useDeferredValue at the consumer"]
```
*Same goal, different vantage point: wrap the setter if you can reach it, defer the value if you can't.*

The deferred value is always the same type as the original value. During the transition, the component rendering the expensive list receives the old deferred value (showing stale results) while React prepares the new render in the background. You can detect this with `deferredQuery !== query` and apply a visual dimming effect.

### `Suspense`

```tsx
<Suspense fallback={<Spinner />}>
  <SlowDataComponent />
</Suspense>
```

When a child component "suspends" — by throwing a Promise (the mechanism underlying `React.lazy` and `use()`) — React walks up the tree to find the nearest `<Suspense>` boundary and renders its `fallback` instead. When the promise resolves, React re-renders the suspended subtree with the resolved value.

Important behavior details:
- Multiple children can suspend independently. React shows the fallback until **all** children in the boundary are ready.
- Nesting Suspense boundaries lets you control granularity: outer boundary shows a coarse fallback; inner boundaries show fine-grained spinners.
- Transitions interact with Suspense: if a transition update would cause a Suspense boundary to show its fallback, React instead holds the old UI until the new one is ready (or a timeout elapses), preventing the jarring fallback flash. This is the "no flicker" behavior.

### Error boundaries and Suspense

`Suspense` handles the loading state. `ErrorBoundary` handles the failure state. They are separate concepts that compose:

```tsx
<ErrorBoundary fallback={<ErrorMessage />}>
  <Suspense fallback={<Spinner />}>
    <AsyncComponent />
  </Suspense>
</ErrorBoundary>
```

React does not ship a built-in `ErrorBoundary` component — you write a class component with `componentDidCatch` and `getDerivedStateFromError`, or use a library like `react-error-boundary`. The outer boundary catches both synchronous render errors and promise rejections that propagate past a Suspense boundary.

```mermaid
stateDiagram-v2
    [*] --> Rendering
    Rendering --> Suspended: child throws a Promise
    Suspended --> Rendering: promise resolves, re-render subtree
    Suspended --> Errored: promise rejects
    Rendering --> [*]: render completes normally
    Errored --> [*]: nearest ErrorBoundary shows fallback
```
*Suspense only handles the "waiting" branch; a rejection skips past it to the error boundary.*

### The `use()` API

`use()` is a React 19 function (not technically a hook in the traditional sense) that reads a resource during render:

```ts
const value = use(promise);
const theme = use(ThemeContext);
```

When `use()` receives a pending Promise, it suspends the component. When the Promise resolves, React re-renders with the resolved value. When it rejects, the nearest error boundary catches it.

The critical distinction from all other hooks: **`use()` can be called conditionally** — inside `if` blocks, loops, and after early returns. The Rules of Hooks do not apply to it. This is intentional: `use()` is not a hook; it is a render-time API.

```tsx
function UserProfile({ userId }: { userId: string | null }) {
  if (!userId) return <GuestView />;
  // Conditionally called — perfectly valid with use()
  const user = use(fetchUser(userId));
  return <ProfileCard user={user} />;
}
```

One critical caveat: the Promise you pass to `use()` must be **stable across renders**. Creating a `new Promise(...)` inline during render will cause an infinite suspend loop because React sees a new promise every time it tries to re-render. Cache promises outside the component, in a data library, or via `useMemo` with a stable cache key.

### `React.lazy` and code splitting

```tsx
const DetailPanel = React.lazy(() => import('./DetailPanel'));
```

`React.lazy` takes a function that returns a dynamic import and produces a lazily-loaded component. On first render, the component suspends while the bundle loads. React shows the nearest Suspense fallback. Once the bundle is ready, the component renders normally.

This is the most common use of Suspense in production apps today: split expensive, rarely-needed UI into separate bundles that load on demand. Route-level splitting is the lowest-effort win — each route is its own bundle, loaded only when navigated to.

### Large lists: virtualization

No concurrency tool fixes a DOM with 50,000 nodes. Virtualization (also called windowing) is the complementary strategy: only render the rows currently visible in the viewport. Libraries like `react-window` and `react-virtual` (TanStack Virtual) implement this pattern. The DOM stays small regardless of dataset size, and scrolling remains fluid.

Virtualization pairs naturally with transitions and deferred values: transitions handle the filtering debounce, and virtualization handles the rendering cost of the visible subset.

Keys remain critical in lists even when virtualized. Wrong keys (array index as key for a filtered/sorted list) cause React to unmount and remount components unnecessarily, destroying state and forcing expensive DOM reconciliation. See L07 for the full key identity discussion.

### The React Profiler

The React DevTools Profiler records renders, their duration, and which components re-rendered in each commit. When working with concurrency, the Profiler is your ground truth: it shows you whether `useTransition` is actually keeping frames under budget, whether a memoized component is correctly skipping re-renders, and where the heaviest render work lives.

The programmatic `<Profiler>` component is also available:

```tsx
<Profiler id="SearchResults" onRender={onRenderCallback}>
  <SearchResults />
</Profiler>
```

The `onRender` callback receives the phase (`"mount"` or `"update"`), actual duration, and base duration, among other fields. Use it in development to log render costs and confirm that deferred rendering is working as expected.

---

## The workflow (copy this)

1. **Identify the slow render.** Open React DevTools Profiler. Type in your search box. Look for the commit bar that spikes — that is the re-render you need to fix.

2. **Wrap the non-urgent setter in `startTransition`.** The state that drives the expensive list should be updated inside `startTransition`. The input's own controlled value should update outside it (immediately).

3. **Add `useDeferredValue` at the consumer** (optional, but useful when the state setter is not accessible). Pass the query down to the expensive list component as a deferred value so it can render with stale data while React prepares the new version.

4. **Dim stale results.** Inside the list component, compare `deferredQuery !== liveQuery`. If they differ, apply a CSS opacity transition to signal that results are updating without hiding them entirely.

5. **Lazily load the detail panel.** Extract the detail panel into a separate file. Wrap its import with `React.lazy`. Wrap it in `<Suspense fallback={<PanelSkeleton />}>`.

6. **Wrap with an error boundary.** Nest the Suspense boundary inside an `ErrorBoundary`. If the detail panel's data fetch rejects, the error boundary catches it gracefully.

7. **Add virtualization.** If the filtered results list still has hundreds of visible rows, introduce `react-window` or TanStack Virtual. Measure again with the Profiler.

8. **Verify.** Profile again. Typing commits should be short (under the 16 ms frame budget). The long transition render should appear as a separate, deferrable commit bar that does not overlap with input commits.

---

## Produce the artifact

Below is a complete, runnable skeleton for the search-over-large-dataset screen. Fill in the data source and styling.

```tsx
// data.ts — cache promises outside components
const cache = new Map<string, Promise<Product[]>>();

export function searchProducts(query: string): Promise<Product[]> {
  if (!cache.has(query)) {
    cache.set(
      query,
      fetch(`/api/products?q=${encodeURIComponent(query)}`).then((r) => r.json())
    );
  }
  return cache.get(query)!;
}

export interface Product {
  id: string;
  name: string;
  category: string;
}
```

```tsx
// ErrorBoundary.tsx — required class component, or use react-error-boundary
import { Component, ReactNode } from 'react';

interface Props { fallback: ReactNode; children: ReactNode; }
interface State { hasError: boolean; }

export class ErrorBoundary extends Component<Props, State> {
  state: State = { hasError: false };

  static getDerivedStateFromError(): State {
    return { hasError: true };
  }

  componentDidCatch(error: Error, info: React.ErrorInfo) {
    console.error('Boundary caught:', error, info);
  }

  render() {
    if (this.state.hasError) return this.props.fallback;
    return this.props.children;
  }
}
```

```tsx
// DetailPanel.tsx — lazily loaded, uses use() to read a promise
import { use } from 'react';
import { searchProducts, Product } from './data';

interface Props { productId: string; }

// Cache the detail promise outside the component
const detailCache = new Map<string, Promise<Product>>();
function getDetail(id: string): Promise<Product> {
  if (!detailCache.has(id)) {
    detailCache.set(id, fetch(`/api/products/${id}`).then((r) => r.json()));
  }
  return detailCache.get(id)!;
}

export default function DetailPanel({ productId }: Props) {
  // use() suspends until the promise resolves.
  // Can be called conditionally — unlike useEffect or useState.
  const product = use(getDetail(productId));

  return (
    <aside>
      <h2>{product.name}</h2>
      <p>{product.category}</p>
    </aside>
  );
}
```

```tsx
// ResultsList.tsx — receives deferred query, renders the heavy list
import { use } from 'react';
import { searchProducts } from './data';

interface Props {
  liveQuery: string;
  deferredQuery: string;
}

export function ResultsList({ liveQuery, deferredQuery }: Props) {
  // Always read the deferred version so this component renders
  // with the previous query while React prepares the next one.
  const results = use(searchProducts(deferredQuery));
  const isStale = liveQuery !== deferredQuery;

  return (
    <ul style={{ opacity: isStale ? 0.6 : 1, transition: 'opacity 0.2s' }}>
      {results.map((product) => (
        <li key={product.id}>{product.name}</li>
      ))}
    </ul>
  );
}
```

```tsx
// SearchScreen.tsx — orchestrates everything
import {
  lazy,
  Suspense,
  useState,
  useTransition,
  useDeferredValue,
  Profiler,
} from 'react';
import { ErrorBoundary } from './ErrorBoundary';
import { ResultsList } from './ResultsList';

// Lazily loaded — its bundle is only fetched when selectedId is set
const DetailPanel = lazy(() => import('./DetailPanel'));

function onRenderCallback(
  id: string,
  phase: 'mount' | 'update' | 'nested-update',
  actualDuration: number
) {
  if (process.env.NODE_ENV === 'development') {
    console.log(`[Profiler] ${id} ${phase} — ${actualDuration.toFixed(1)} ms`);
  }
}

export default function SearchScreen() {
  const [inputValue, setInputValue] = useState('');
  const [query, setQuery] = useState('');
  const [selectedId, setSelectedId] = useState<string | null>(null);
  const [isPending, startTransition] = useTransition();

  // The deferred query lags behind `query` so ResultsList can
  // render with stale data while React prepares the new render.
  const deferredQuery = useDeferredValue(query);

  function handleChange(e: React.ChangeEvent<HTMLInputElement>) {
    const value = e.target.value;
    // Urgent: update the controlled input immediately
    setInputValue(value);
    // Non-urgent: update the query that drives the expensive list
    startTransition(() => {
      setQuery(value);
    });
  }

  return (
    <div>
      <input
        value={inputValue}
        onChange={handleChange}
        placeholder="Search products…"
      />
      {isPending && <span aria-live="polite"> Updating…</span>}

      <Profiler id="ResultsList" onRender={onRenderCallback}>
        {/* Suspense boundary for the results list */}
        <Suspense fallback={<p>Loading results…</p>}>
          <ResultsList liveQuery={query} deferredQuery={deferredQuery} />
        </Suspense>
      </Profiler>

      {selectedId && (
        <ErrorBoundary fallback={<p>Could not load product details.</p>}>
          <Suspense fallback={<p>Loading details…</p>}>
            {/* DetailPanel bundle is fetched the first time selectedId is set */}
            <DetailPanel productId={selectedId} />
          </Suspense>
        </ErrorBoundary>
      )}
    </div>
  );
}
```

**What to verify:**

- Open React DevTools Profiler and record a typing session. Commits from keystrokes should be short (input update only). The longer "results" commit should appear as a separate bar after the keystroke commits, not simultaneous.
- In the Network tab, the `DetailPanel` chunk should not appear until a product is selected.
- Rejecting the detail fetch (e.g., by blocking the URL in DevTools) should render the error boundary fallback, not an unhandled exception.
- While `isPending` is `true`, the old results list should remain visible but slightly dimmed (opacity 0.6).

---

## Pitfalls

### 1. Creating new promises inline during render

```tsx
// BAD — new promise every render → infinite suspend loop
function BadComponent({ id }) {
  const data = use(fetch(`/api/items/${id}`).then(r => r.json()));
}

// GOOD — promise is cached by id
const cache = new Map();
function getItem(id) {
  if (!cache.has(id)) cache.set(id, fetch(`/api/items/${id}`).then(r => r.json()));
  return cache.get(id);
}
function GoodComponent({ id }) {
  const data = use(getItem(id));
}
```

Every render creates a new `Promise` object. React sees a new promise, suspends, the fallback shows, the new promise resolves immediately... but by then React is rendering again, creates yet another new promise, and the cycle repeats. Always stabilize the promise identity.

### 2. Putting the urgent update inside `startTransition`

```tsx
// BAD — input value is non-urgent, so typing feels laggy
startTransition(() => {
  setInputValue(value); // wrong — this should be urgent
  setQuery(value);
});

// GOOD — input is urgent, query is non-urgent
setInputValue(value);
startTransition(() => {
  setQuery(value);
});
```

`startTransition` is for the state update whose render result can lag. The controlled input value must update synchronously or the user will see their own keystrokes delayed.

### 3. Forgetting the error boundary around Suspense

```tsx
// BAD — a rejected promise propagates past Suspense and crashes the app
<Suspense fallback={<Spinner />}>
  <DataComponent />
</Suspense>

// GOOD — error boundary catches rejections
<ErrorBoundary fallback={<ErrorMessage />}>
  <Suspense fallback={<Spinner />}>
    <DataComponent />
  </Suspense>
</ErrorBoundary>
```

A Suspense boundary only handles the loading state (pending promises). If the promise rejects, Suspense does not catch it — the error propagates up to the nearest error boundary. Always pair them.

### 4. Using `useDeferredValue` when you own the setter

```tsx
// FINE but indirect — you have to pass both live and deferred values around
const deferredQuery = useDeferredValue(query);

// BETTER when you control the setter — use startTransition at the source
startTransition(() => setQuery(value));
```

`useDeferredValue` is the right tool when the expensive component is deep in the tree and you cannot easily thread `startTransition` up to the state setter. When you control the setter (the common case), `useTransition` at the source is cleaner and gives you `isPending`.

### 5. Assuming `useTransition` eliminates jank without profiling

`useTransition` prevents keystrokes from blocking, but if the transition render itself takes 800 ms, the UI will eventually catch up with a heavy update. The fix is not more concurrency — it is reducing the render cost itself: memoization (`memo`, `useMemo`), virtualization, or splitting the dataset. Profile first. Apply concurrency second.

### 6. Using array index as key in filtered/sorted lists

```tsx
// BAD — key changes when the list is filtered, causing full remounts
results.map((item, i) => <Row key={i} item={item} />)

// GOOD — stable identity key
results.map((item) => <Row key={item.id} item={item} />)
```

In a search scenario where filtering changes list membership and order, index-based keys cause React to treat every position as the same component, triggering unnecessary unmounts, remounts, and lost state.

### 7. Wrapping an entire app in a single Suspense boundary

```tsx
// BAD — one spinner for the whole app; everything blocks on everything
<Suspense fallback={<FullPageSpinner />}>
  <App />
</Suspense>

// GOOD — nested boundaries with appropriate granularity
<Suspense fallback={<HeaderSkeleton />}>
  <Header />
</Suspense>
<Suspense fallback={<ContentSkeleton />}>
  <MainContent />
</Suspense>
```

A Suspense boundary shows its fallback until every child is ready. Coarse boundaries mean fast-loading parts of the UI are hidden behind the slowest child. Granular nesting lets pieces appear as they arrive.

---

## Terms used

**Concurrent rendering** — React's ability to interrupt, pause, and resume render work, enabling priority-based scheduling of updates.

**Transition** — A state update marked as non-urgent via `startTransition` or `useTransition`. React may delay its render to process higher-priority updates first.

**`useTransition`** — A hook returning `[isPending, startTransition]`. `isPending` is `true` while the transition render is in progress. In React 19, the `startTransition` callback may be async.

**`useDeferredValue`** — A hook that accepts a rapidly-changing value and returns a version that lags behind, allowing expensive consumers to re-render off the critical path.

**`isPending`** — The boolean returned by `useTransition` indicating that a transition update is still being rendered. Used to show a "stale data" indicator rather than a full loading state.

**Suspense** — A React component (`<Suspense fallback={...}>`) that renders its `fallback` whenever a child suspends (throws a Promise). Renders the children once all pending promises resolve.

**Suspend** — What a component does when it encounters unresolved async work during render. Under the hood, it throws a Promise; React catches it and renders the nearest Suspense fallback.

**Error boundary** — A class component (or `react-error-boundary` wrapper) that catches render-time errors and promise rejections propagating past Suspense, rendering a fallback UI instead of crashing.

**`use()`** — A React 19 render-time API (not a hook) that reads a Promise or Context during render. Unlike hooks, it can be called conditionally. When passed a pending Promise, it suspends the component.

**`React.lazy`** — A function that accepts a dynamic `import()` and returns a lazily-loaded component. The component suspends on first render while its bundle loads.

**Code splitting** — Dividing a JavaScript bundle into smaller chunks that load on demand. `React.lazy` + Suspense is the standard mechanism in React apps.

**Virtualization (windowing)** — Rendering only the visible portion of a long list rather than all items. Keeps the DOM small regardless of dataset size. Libraries: `react-window`, TanStack Virtual.

**React Profiler** — React DevTools recording tool (and the `<Profiler>` component) that measures render timing, showing which components rendered, how long they took, and why.

**Promise identity** — The JavaScript object reference of a Promise. `use()` must receive the same Promise object across renders for a given cache key; a new object triggers a fresh suspend.

**`startTransition`** — A function (from `useTransition` or the standalone `import { startTransition } from 'react'`) that wraps a state update to mark it non-urgent. In React 19, accepts async callbacks.

---

## Going deeper

**React official docs on concurrency** — `react.dev/blog/2022/03/29/react-v18` covers the mental model; the individual API reference pages for `useTransition`, `useDeferredValue`, `Suspense`, and `use` cover current behavior and edge cases. Always verify against the live docs since these APIs continue to evolve.

**TanStack Query and SWR** — Production data libraries that manage the promise-caching layer `use()` requires. They handle deduplication, background refetching, stale-while-revalidate, and cache invalidation — problems you would otherwise solve by hand with `Map` caches.

**TanStack Virtual / react-window** — Go-to virtualization libraries for long lists. TanStack Virtual is more flexible and framework-agnostic; react-window is simpler and lighter for fixed-height rows.

**React Compiler** — Introduced in L07, the compiler automates memoization. In concurrent scenarios, a correctly memoized tree means transitions have less work to interrupt and resume, reducing the perceived cost of deferred renders. Check `react.dev` for current compiler opt-in status (it was in beta/RC as of mid-2025; verify current stable status).

**Bridge to L10** — Everything in this lesson runs client-side. The final rung, Server Components, moves data fetching to the server entirely: components that never reach the client bundle, server actions that replace API endpoints, and streaming that pipes Suspense-shaped HTML directly from the server. The concurrency and Suspense primitives you learned here are the client half of that architecture; L10 shows you the server half and how they interlock.
