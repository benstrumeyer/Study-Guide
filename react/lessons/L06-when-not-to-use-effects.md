# When NOT to Use an Effect

> **Effects are an escape hatch, not a general-purpose tool**: the moment you reach for `useEffect`, ask whether React can do the job for you during render or inside an event handler instead.

**Tier:** Intermediate  ·  **Lesson handle:** Audit the to-do app (and a deliberately over-effected example) and delete every unnecessary effect — converting derived state to render-time computation and moving event logic out of effects — until only true external-synchronization effects remain. You can justify each survivor.

---

## Intuition

Imagine you hire a plumber to fix a leaky pipe. The plumber shows up, fixes the pipe, and then — because they have time — rewires your doorbell, repaints the hallway, and reorganises the kitchen. The job is technically done, but you now have three extra things that can go wrong, and you have no idea what state your kitchen is in.

`useEffect` is that plumber. It will do what you ask, but React beginners chronically over-hire it. They reach for `useEffect` any time they want code to "run after something changes," not because there is a genuine external system to synchronise with, but because the pattern feels familiar and it appears to work.

The real rule — straight from the React team — is:

> **Effects are for synchronising with things outside React.** If there is no external system involved, you probably do not need an effect.

"Outside React" means: browser APIs like `document.title`, WebSockets, `setTimeout`, third-party widgets, analytics SDKs. It does not mean: another piece of state, a derived value, a transformation of props, or something the user just clicked.

When you use an effect where you don't need one, you pay a predictable set of costs:

1. **An extra render.** The effect runs after the browser has already painted. Setting state inside it causes a second render, making the UI visibly flicker or showing a stale intermediate state.
2. **Stale closure bugs.** The dependency array is a contract you can violate accidentally.
3. **Logic that is harder to trace.** An event handler is easy to find — it lives next to its button. An effect that reacts to a state change triggered by an event triggered by a click is three steps removed from what actually happened.

The rest of this lesson is a catalogue of the most common "wrong uses" and the right replacement for each.

---

## What's Actually Happening

### The lifecycle of a render

When React calls your component function, it runs top to bottom and returns JSX. Everything that happens in that function body — including plain variable declarations, inline computations, and calls to `useMemo` — runs synchronously as part of the render. The result is a description of the UI.

Effects run *after* the description has been handed to the browser for painting. They are a deliberate trapdoor out of the reactive world, used specifically when you need to reach beyond React's control.

This timing is crucial. If the value you need is derivable from props or state, you can compute it *during render* — before paint, without an extra round trip — and React will use the freshest value on every render automatically. Putting that computation in an effect defers it until after paint and introduces a lifecycle gap where the value is wrong.

```mermaid
sequenceDiagram
    participant React
    participant Browser
    participant Effect

    React->>React: Render with stale initial value
    React->>Browser: Paint (stale UI visible)
    Browser->>Effect: Effect fires after paint
    Effect->>React: setState with corrected value
    React->>React: Re-render with correct value
    React->>Browser: Paint (correct UI)
```
*The effect-driven path always shows a stale value first; render-time computation skips this gap entirely.*

### React's rendering contract

React guarantees that if the same props and state go in, the same UI comes out. Derived values computed during render participate in this guarantee automatically. Derived values stored in effect-driven state break it — the state variable starts at whatever initial value you gave it, and is only corrected later, after the effect fires.

### The external-system test

Before writing any `useEffect`, apply this test:

> "If I removed this effect, would my component lose the ability to stay in sync with something that lives outside React's component tree?"

If the answer is no, you probably do not need the effect.

```mermaid
flowchart TD
    A["Candidate useEffect"] --> B{"Does removing it break sync<br/>with something outside React's tree?<br/>(browser API, WebSocket, timer, network)"}
    B -->|No| C["Compute during render instead"]
    B -->|Yes| D["Legitimate effect - keep it"]
```
*The external-system test in one picture: no external system, no effect.*

---

## The Workflow (copy this)

Use this six-step audit whenever you review or write a component:

1. **List every `useEffect` in the component.** Write them out.
2. **For each effect, ask: what triggers it?** (Read the dependency array.)
3. **For each effect, ask: what does it do?**
4. **Apply the external-system test.** Does the work involve a browser API, a WebSocket, a third-party library, a timer, or a network request? If yes, the effect may be legitimate. If no, proceed to step 5.
5. **Classify the effect** using the patterns below (derived state, event-only, prop-reset, chain). Apply the corresponding fix.
6. **Delete the effect and verify** that the component still produces the same visible output. If it does, the effect was unnecessary.

---

## Produce the Artifact

Below is a deliberately over-effected to-do app. Work through it and delete every unnecessary effect. The annotated solution follows.

### Starting point — over-effected version

```tsx
import { useState, useEffect } from 'react';

type Todo = { id: number; text: string; done: boolean };

type Props = {
  userId: string;
  initialTodos: Todo[];
};

export function TodoApp({ userId, initialTodos }: Props) {
  const [todos, setTodos] = useState<Todo[]>([]);
  const [filter, setFilter] = useState<'all' | 'done' | 'pending'>('all');
  const [visibleTodos, setVisibleTodos] = useState<Todo[]>([]);
  const [doneCount, setDoneCount] = useState(0);
  const [inputText, setInputText] = useState('');
  const [savedText, setSavedText] = useState('');
  const [title, setTitle] = useState('');

  // Effect A — initialise todos from props
  useEffect(() => {
    setTodos(initialTodos);
  }, [initialTodos]);

  // Effect B — keep visibleTodos in sync with filter
  useEffect(() => {
    if (filter === 'all') setVisibleTodos(todos);
    else if (filter === 'done') setVisibleTodos(todos.filter(t => t.done));
    else setVisibleTodos(todos.filter(t => !t.done));
  }, [todos, filter]);

  // Effect C — keep doneCount in sync
  useEffect(() => {
    setDoneCount(todos.filter(t => t.done).length);
  }, [todos]);

  // Effect D — update document title
  useEffect(() => {
    document.title = `${doneCount} tasks done — ${userId}`;
  }, [doneCount, userId]);

  // Effect E — clear inputText after adding a todo
  useEffect(() => {
    if (savedText) {
      setInputText('');
    }
  }, [savedText]);

  function handleAdd() {
    const newTodo: Todo = { id: Date.now(), text: inputText, done: false };
    setTodos(prev => [...prev, newTodo]);
    setSavedText(inputText); // triggers Effect E
  }

  function handleToggle(id: number) {
    setTodos(prev =>
      prev.map(t => t.id === id ? { ...t, done: !t.done } : t)
    );
  }

  return (
    <div>
      <h1>{doneCount} tasks done</h1>
      <input value={inputText} onChange={e => setInputText(e.target.value)} />
      <button onClick={handleAdd}>Add</button>
      <select value={filter} onChange={e => setFilter(e.target.value as any)}>
        <option value="all">All</option>
        <option value="done">Done</option>
        <option value="pending">Pending</option>
      </select>
      <ul>
        {visibleTodos.map(t => (
          <li key={t.id} onClick={() => handleToggle(t.id)}>
            {t.done ? '✓' : '○'} {t.text}
          </li>
        ))}
      </ul>
    </div>
  );
}
```

### Audit — classify each effect

| Effect | Trigger | Action | External system? | Verdict |
|--------|---------|--------|-----------------|---------|
| A | `initialTodos` prop | `setTodos(initialTodos)` | No | Dead — just initialise `useState` with the prop |
| B | `todos`, `filter` | `setVisibleTodos(...)` | No | Dead — compute during render |
| C | `todos` | `setDoneCount(...)` | No | Dead — compute during render |
| D | `doneCount`, `userId` | `document.title = ...` | Yes — browser DOM | Survivor (but depends on corrected derived values) |
| E | `savedText` | `setInputText('')` | No | Dead — clear in the event handler directly |

### Cleaned-up version

```tsx
import { useState, useEffect } from 'react';

type Todo = { id: number; text: string; done: boolean };

type Props = {
  userId: string;
  initialTodos: Todo[];
};

export function TodoApp({ userId, initialTodos }: Props) {
  // Effect A removed: initialise directly
  const [todos, setTodos] = useState<Todo[]>(initialTodos);
  const [filter, setFilter] = useState<'all' | 'done' | 'pending'>('all');
  const [inputText, setInputText] = useState('');

  // Effects B and C removed: derive during render
  const visibleTodos =
    filter === 'all' ? todos
    : filter === 'done' ? todos.filter(t => t.done)
    : todos.filter(t => !t.done);

  const doneCount = todos.filter(t => t.done).length;

  // Effect D survives: external system (browser title)
  useEffect(() => {
    document.title = `${doneCount} tasks done — ${userId}`;
  }, [doneCount, userId]);

  // Effect E removed: clear input in the handler
  function handleAdd() {
    if (!inputText.trim()) return;
    setTodos(prev => [...prev, { id: Date.now(), text: inputText, done: false }]);
    setInputText(''); // direct, synchronous, correct
  }

  function handleToggle(id: number) {
    setTodos(prev =>
      prev.map(t => t.id === id ? { ...t, done: !t.done } : t)
    );
  }

  return (
    <div>
      <h1>{doneCount} tasks done</h1>
      <input value={inputText} onChange={e => setInputText(e.target.value)} />
      <button onClick={handleAdd}>Add</button>
      <select value={filter} onChange={e => setFilter(e.target.value as any)}>
        <option value="all">All</option>
        <option value="done">Done</option>
        <option value="pending">Pending</option>
      </select>
      <ul>
        {visibleTodos.map(t => (
          <li key={t.id} onClick={() => handleToggle(t.id)}>
            {t.done ? '✓' : '○'} {t.text}
          </li>
        ))}
      </ul>
    </div>
  );
}
```

Five effects became one. The component renders faster, has no stale-value windows, and the logic is easier to trace.

---

## Pattern Deep-Dives

### Pattern 1 — Derived State

**Wrong**
```tsx
const [fullName, setFullName] = useState('');

useEffect(() => {
  setFullName(`${firstName} ${lastName}`);
}, [firstName, lastName]);
```

**Right**
```tsx
const fullName = `${firstName} ${lastName}`;
```

`fullName` depends entirely on `firstName` and `lastName`, which are already in React's world. Any time either changes, React re-runs the component function, and `fullName` is automatically fresh. The effect was just making the same computation one render later, with a stale intermediate value visible in between.

If the computation is expensive, reach for `useMemo`:

```tsx
const sortedAndFiltered = useMemo(
  () => heavyFilter(items, query),
  [items, query]
);
```

`useMemo` is still render-time computation — it just skips re-computation when its inputs haven't changed. It is not an effect.

### Pattern 2 — Copying Props into State

**Wrong**
```tsx
function UserCard({ user }: { user: User }) {
  const [name, setName] = useState('');

  useEffect(() => {
    setName(user.name);
  }, [user]);

  return <p>{name}</p>;
}
```

This is a specific flavour of derived state. The effect exists to copy a prop into local state. The result: on first render, `name` is `''`. After the browser paints, the effect fires and sets `name` to `user.name`, causing a second render. The user briefly sees the wrong value.

**Right — if you don't need to edit it:**
```tsx
function UserCard({ user }: { user: User }) {
  return <p>{user.name}</p>;
}
```

**Right — if you need local editable copy, initialise once:**
```tsx
function UserCard({ user }: { user: User }) {
  const [name, setName] = useState(user.name); // reads prop at mount only
  return <input value={name} onChange={e => setName(e.target.value)} />;
}
```

If `user` can change externally and you need the editable copy to reset, use the `key` pattern (Pattern 4 below).

### Pattern 3 — Event-Only Logic in Effects

This is the most insidious pattern because it often "works" — but it's only correct by accident.

**Wrong**
```tsx
const [submitted, setSubmitted] = useState(false);

useEffect(() => {
  if (submitted) {
    analytics.track('form_submitted', formData);
    setSubmitted(false);
  }
}, [submitted, formData]);

function handleSubmit() {
  // save the form...
  setSubmitted(true);
}
```

The code works, but only because `submitted` is always changed by the one user action. The analytics call belongs to the *event*, not to a state change. Effects that react to state that is only ever changed by one event are secretly event handlers wearing an effect costume.

**Right**
```tsx
function handleSubmit() {
  // save the form...
  analytics.track('form_submitted', formData);
}
```

The distinction matters because effects run in response to *renders*, not events. If `formData` changes for an unrelated reason and causes a re-render while `submitted` is true, the analytics event fires spuriously. Move it to the handler where it belongs.

### Pattern 4 — Resetting State When a Prop Changes (the Key Pattern)

Suppose you have a profile editor. When the user navigates to a different profile, you want to reset the form to the new profile's defaults.

**Wrong**
```tsx
function ProfileEditor({ profileId }: { profileId: string }) {
  const [bio, setBio] = useState('');

  useEffect(() => {
    setBio(''); // reset on profile change
  }, [profileId]);

  // ...
}
```

This causes the stale-state flash again: when `profileId` changes, the old bio is visible until after paint, then wiped.

**Right — use `key`**
```tsx
function ProfilePage({ profileId }: { profileId: string }) {
  return <ProfileEditor key={profileId} profileId={profileId} />;
}

function ProfileEditor({ profileId }: { profileId: string }) {
  const [bio, setBio] = useState('');
  // ...
}
```

When `key` changes, React unmounts the old component instance and mounts a fresh one. `useState('')` runs again with the correct initial value. No effect needed, no stale intermediate state.

This is the canonical React solution for "reset all state when a controlling identity changes."

### Pattern 5 — The Effect Chain Trap

An effect chain is when Effect A sets state S1, which triggers Effect B which sets state S2, which might trigger Effect C, and so on. Each step is an extra render. The chain is fragile, hard to trace, and almost always wrong.

**Wrong**
```tsx
useEffect(() => {
  setStep(1);
}, [started]);

useEffect(() => {
  if (step === 1) setStep(2);
}, [step]);

useEffect(() => {
  if (step === 2) doSomething();
}, [step]);
```

```mermaid
sequenceDiagram
    participant User
    participant EffectA
    participant EffectB
    participant EffectC

    User->>EffectA: started becomes true (render 1)
    EffectA->>EffectA: setStep(1) (render 2)
    EffectA->>EffectB: step is now 1
    EffectB->>EffectB: setStep(2) (render 3)
    EffectB->>EffectC: step is now 2
    EffectC->>EffectC: doSomething() (render 4)
```
*Four renders to do what one event handler could do in one.*

**Ask:** what event originally set `started`? All of this was triggered by that event. Move the logic to the event handler:

**Right**
```tsx
function handleStart() {
  setStarted(true);
  setStep(2);
  doSomething();
}
```

The exception: effect chains are legitimate when each effect is independently synchronising with an external system and each step genuinely depends on the result of the previous asynchronous operation (e.g., fetch A, then use the result to fetch B). But that case is rarer than effect chains in the wild suggest.

### Pattern 6 — Transforming Data Before Rendering

**Wrong**
```tsx
const [displayItems, setDisplayItems] = useState<Item[]>([]);

useEffect(() => {
  setDisplayItems(
    items
      .filter(item => item.active)
      .map(item => ({ ...item, label: item.name.toUpperCase() }))
  );
}, [items]);
```

**Right**
```tsx
const displayItems = items
  .filter(item => item.active)
  .map(item => ({ ...item, label: item.name.toUpperCase() }));
```

If the transformation is expensive, memoize it with `useMemo`. But do not push it into an effect — there is no external system here.

---

## The Two Legitimate Effect Survivors

After the audit, two categories of effects should remain:

**1. Synchronising with external systems**

The browser's `document.title`, a WebSocket connection, a `setInterval`, a third-party map widget, a video player's `.play()` and `.pause()` methods — anything that lives outside React's component tree and needs to stay in step with your component's state.

```tsx
useEffect(() => {
  const connection = createChatConnection(roomId);
  connection.connect();
  return () => connection.disconnect();
}, [roomId]);
```

**2. Fetching data**

A network request is an interaction with an external system (the server). This is a legitimate use of effects — though in production code, a data-fetching library like React Query, SWR, or a framework like Next.js handles this more robustly, because they manage caching, deduplication, and race conditions that a raw `useEffect` fetch does not.

```tsx
useEffect(() => {
  let cancelled = false;
  fetch(`/api/user/${userId}`)
    .then(r => r.json())
    .then(data => { if (!cancelled) setUser(data); });
  return () => { cancelled = true; };
}, [userId]);
```

Note the cancellation flag — this is the minimal race-condition guard for a raw fetch effect. This is one reason data-fetching libraries are preferred.

---

## Why This Matters for Performance

Every unnecessary effect adds at least one extra render cycle. In a component with three chained unnecessary effects, you can have four renders for what should be one. Multiply that across a large component tree and you get janky interactions and poor Core Web Vitals scores.

More subtly, every extra state variable driven by an effect is a potential source of inconsistency. Between the moment the driving state changes and the moment the effect fires, the derived state is stale. If the component is used in Concurrent Mode (which all React 18+ apps use), React may render your component multiple times before committing, and each render will see the stale value.

Deriving values during render is not just cleaner — it's the only way to guarantee that every render is self-consistent.

---

## Pitfalls

### Pitfall 1 — "But the effect works, so it's fine"

It works now, in the happy path, in development. It may silently break in concurrent rendering, during fast prop changes, or when Strict Mode double-invokes effects. The absence of an observable bug is not correctness.

**Fix:** Apply the external-system test regardless of whether the effect appears to work.

### Pitfall 2 — Forgetting to initialise state from props

After removing "Effect A" (prop-to-state copy), beginners often leave `useState('')` instead of `useState(initialTodos)`. The initial state is then wrong on first render.

**Fix:** Always pass the correct initial value to `useState`. The initializer is evaluated once, at mount — it does not need an effect.

### Pitfall 3 — Expensive computation directly in render (the overcorrection)

After learning "compute during render," some developers put a 50ms sort loop directly in the function body and wonder why the app is slow.

**Fix:** Wrap expensive render-time computations in `useMemo`. This is still derived state — not an effect — just memoized.

```tsx
const sorted = useMemo(() => expensiveSort(items), [items]);
```

### Pitfall 4 — Confusing "reacting to a render" with "reacting to an event"

An effect runs because the component rendered. An event handler runs because the user did something. If your logic is "when the user does X, also do Y," that logic belongs in the event handler for X, not in an effect watching state set by X.

**Fix:** Trace the origin. Every effect dependency was set somewhere. If all the relevant state is only ever set in one event, move the effect's logic into that event handler.

### Pitfall 5 — Using `key` too aggressively

The `key` reset pattern is powerful, but if you put it on a component that has expensive setup (timers, subscriptions, large initialisation), you are paying for a full unmount/remount on every identity change.

**Fix:** Use `key` for cheap, purely presentational components. For components with expensive setup, manage the identity reset manually (reset just the fields that need resetting in the event handler).

### Pitfall 6 — Effect chains that are secretly legitimate

Not every multi-effect sequence is wrong. If Effect A subscribes to a WebSocket and Effect B logs analytics when the WebSocket status changes, those are two independent external-system synchronisations. The fact that one's output feeds the other's dependency is incidental.

**Fix:** Classify each effect independently. The question is always "does this individual effect synchronise with an external system?" not "do these effects form a chain?"

---

## Terms Used

**Derived state** — A value that can be computed from existing props or state during render. It should never be stored in a separate `useState` variable driven by an effect.

**External system** — Anything outside React's component tree: browser APIs, network, timers, third-party widgets, analytics SDKs. Effects are for synchronising with these.

**Effect chain** — A sequence of `useEffect` hooks where each one sets state that triggers the next. Almost always a sign that the logic belongs in a single event handler.

**Key reset** — Using React's `key` prop to unmount and remount a component with fresh state when a controlling identity changes. The canonical alternative to an effect that calls `setState` to reset form fields.

**Render-time computation** — Any value derived from props/state computed synchronously inside the component function body, before the return. Always fresh, always consistent, never requires an effect.

**Stale intermediate state** — The brief period between a render caused by a prop/state change and the subsequent render caused by the effect that "corrects" the derived state variable. The UI shows the wrong value during this window.

**`useMemo`** — A hook that memoizes the result of a render-time computation, recomputing only when specified dependencies change. Not an effect — it runs during render.

---

## Going Deeper

The primary source for this lesson is the official React documentation page [You Might Not Need an Effect](https://react.dev/learn/you-might-not-need-an-effect), which catalogs these patterns with full explanations and is the authoritative reference. Read it in full.

Next, study the [Separating Events from Effects](https://react.dev/learn/separating-events-from-effects) page, which explores the deeper question of what makes something inherently "reactive" versus inherently "event-driven," and introduces `useEffectEvent` (an experimental API as of the time of writing — check current docs for its status).

**Bridge to Lesson 7 — The Rendering Model:** Now that you know what triggers unnecessary renders (effect-driven derived state), you are ready to understand how React decides what to re-render at all. Lesson 7 opens the reconciliation black box: how the virtual DOM diff algorithm works, what `key` really does to component identity, and how the React Compiler is shifting manual memoization to build-time — making many `useMemo` calls unnecessary in the same way this lesson made many effects unnecessary.
