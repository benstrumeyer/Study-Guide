# Hooks and TypeScript — The Component Layer He Missed by Three Months

> Ben left DWM in June 2019, three months after Hooks shipped and years before they became the only way anyone writes React Native. This lesson closes that specific, narrow, extremely fixable gap.

**Tier:** Beginner  ·  **Lesson handle:** can-rewrite-a-2018-era-class-component-with-lifecycle-methods-into-a-typed-hooks-function-component-and-explain-why-the-mental-model-changed

---

## Intuition

Picture Hera OnSite's component layer as a **factory with a shift bell**. `componentDidMount` is the 8am bell — everyone shows up, punches in, sets up their station, once. `componentDidUpdate` is a supervisor who walks the floor after every shift change and asks "did anything on your clipboard change? If so, react to it" — and you, the engineer, had to manually diff the old clipboard against the new one (`prevProps`, `prevState`) to figure out what actually changed. `componentWillUnmount` is the closing bell — clean up your station before you leave. It's a beautiful mental model if your job is to schedule *moments in a component's biological life*: birth, growth spurts, death. That was React's model in 2018, and it's the one Ben has muscle memory for.

Hooks — specifically `useEffect` — killed the shift-bell model and replaced it with a **thermostat**. A thermostat doesn't have a "mount" ritual or an "update" ritual. It has exactly one rule, running continuously: *if the room temperature doesn't match the target, run the compressor until it does.* It doesn't care whether this is the thermostat's first minute of existence or its ten-thousandth — it just re-checks its inputs (current temp, target temp) and reconciles. `useEffect(() => { ... }, [dep])` is that rule: "whenever `dep` doesn't match what it was last time I ran, re-synchronize." It happens to also run once after the first render, because the first render is the first time the thermostat checks the room — but that's a side effect of the reconciliation model, not the point of it. The classic returning-developer bug — the one that will out Ben as rusty in an interview if he doesn't drill it — is treating `useEffect(fn, [])` as "the new `componentDidMount`" and then being baffled when a `useEffect` with a stale closure keeps firing with old prop values, or when React 18/19's Strict Mode double-invokes his effect in development and his "mount-once" logic runs twice and breaks. The bell-ringer thinks in *events*. The thermostat thinks in *invariants*. That reframe is the whole lesson.

## What's actually happening

### The 2018 shape Ben shipped

At DWM in 2018–2019, a screen like Hera OnSite's job-tracking view was almost certainly class-based, because Hooks didn't exist yet (they landed in React 16.8, and RN picked them up in **RN 0.59, released March 2019** — three months before Ben left). The idioms of that era, all of which he has real muscle memory for:

- `class JobDetailScreen extends React.Component` with a constructor that does `this.state = {...}` and binds handlers (`this.handleSubmit = this.handleSubmit.bind(this)`), or uses class-field arrow functions to dodge the binding problem.
- `componentDidMount()` to kick off a fetch (job data from the ASP.NET MVC API, probably via `fetch` or `axios`) and to subscribe to anything (an event emitter, a Twilio SDK callback).
- `componentWillReceiveProps(nextProps)` or its safer-but-still-awkward replacement `componentDidUpdate(prevProps, prevState)` to react when a prop changed — this required Ben to manually write the "did the thing I care about actually change?" diff by hand every time: `if (nextProps.jobId !== this.props.jobId) { this.fetchJob(nextProps.jobId); }`.
- `componentWillUnmount()` to cancel timers, remove listeners, avoid the dreaded "Can't perform a React state update on an unmounted component" warning.
- `this.setState(prevState => ({...}), callback)` — the callback-based way to run code *after* a state update actually lands, because `setState` was (and still is, for class components) asynchronous and batched.
- `PropTypes.shape({...})` from the `prop-types` package for lightweight runtime type documentation — TypeScript was a second-class citizen in RN circles in 2018; plenty of shops, DWM's stack included React/JS not TS per the résumé, skipped static types entirely and leaned on PropTypes as the only form of "did I pass the right shape" checking.
- Reuse via **higher-order components** (`withNavigation(JobDetailScreen)`) or **render props**, because there was no way to extract "some stateful behavior" into a shareable unit without wrapping a component in another component.

None of this was wrong in 2018. It was the idiomatic, blessed way to write React Native. It is now a strong tell of a developer who hasn't touched the framework since 2019.

### What replaced it, and why

**Function components + Hooks** didn't just change syntax — they changed the unit of reuse and the mental model for synchronization. Two distinct things happened, and it's worth naming them separately because interviewers can tell the difference between someone who memorized `useEffect` syntax and someone who understands *why* the industry moved:

**1. Hooks let you extract stateful logic without wrapping components.** A `useJobPolling(jobId)` custom hook can hold its own `useState` and `useEffect` and return `{ job, loading, error }` — no wrapper component, no prop drilling through an HOC chain, no "wrapper hell" in the React DevTools tree. This is a real, structural improvement: HOCs and render props were workarounds for a limitation (components were the *only* unit that could hold state), and once functions could hold state via Hooks, the workarounds became unnecessary. This part is not a rename — it's a genuine capability that didn't exist before.

**2. `useEffect` is a fundamentally different model from the lifecycle methods, not a renamed version of them.** This is the part that trips up returning developers hardest, so it's worth being explicit about the mechanics:

- Lifecycle methods let you hook specific *moments* (mount, update, unmount) and inside `componentDidUpdate` you manually compare old vs. new to decide whether to act.
- `useEffect(fn, deps)` doesn't know or care about moments. React just asks, after every render: "is this dependency array shallow-equal to last render's array?" If not, it runs your cleanup function (if you returned one) from the *previous* run, then runs `fn` again. The mount case, the update case, and even remounts under Strict Mode are all just special cases of "the deps changed" (on mount, they changed from nothing to something).
- Because `fn` is defined fresh on every render, it closes over that render's props and state by value — this is the infamous **stale closure trap**. A `useEffect` that reads `jobId` from an outer scope but forgot to list it in `deps` will silently keep using the `jobId` from whenever the effect last actually ran, not the current one. This class of bug did not exist in the class-component world because `this.props` was always live.
- The **Rules of Hooks** exist entirely to make this dependency-tracking model possible: hooks must be called in the same order on every render (no hooks inside `if`, loops, or after an early `return`), because React identifies each hook by its *call-order slot*, not by name. Break the order and React attaches your state to the wrong slot. ESLint's `react-hooks/exhaustive-deps` rule exists specifically to catch missed dependencies — treat every warning from it as a real bug report, not a lint nag to silence, because a returning developer's instinct is often to `// eslint-disable-next-line` their way past it, which is exactly how stale-closure bugs ship to production.
- `useState`'s setter is still technically async/batched (same as class `setState`), but the "run something after the update lands" idiom is no longer a callback argument — it's a second `useEffect` watching that piece of state, another instance of "thermostat, not bell."
- `useRef` is the escape hatch for anything that needs to persist across renders *without* triggering a re-render when it changes — the direct replacement for instance fields like `this.timerId` or `this.scrollViewRef` on a class.
- `useCallback` and `useMemo` exist to fight a problem classes didn't have in the same way: because a function component's entire body re-runs on every render, every inline function and object literal is a *new reference* each time, which can cascade into unnecessary child re-renders or unnecessary effect re-runs (if that new-reference function is itself a dependency somewhere). `useCallback(fn, deps)` and `useMemo(() => value, deps)` memoize across renders until their deps change. The trap for a class-trained developer: reaching for these reflexively on everything ("classes only recreated methods once, so I should too!") is over-engineering — React docs and the current community consensus both treat premature `useCallback`/`useMemo` as a smell. Use them when a stable reference is *required* (passed to `React.memo`'d children, or into another hook's dependency array), not as a defensive habit.

**3. TypeScript went from optional to default, and PropTypes died along the way.** Verified: React Native has generated TypeScript projects by default since **RN 0.71**. PropTypes' story is its own small history worth knowing precisely, because "PropTypes is dead" is a fact Ben can state confidently: React Native shipped a deprecation warning for `PropTypes`/`ViewPropTypes` in **0.66** (2021), removed it in **0.68**, briefly restored it in **0.71** to give stragglers migration time, then removed it for good in **0.74**. The framework's own guidance is explicit: migrate to a real type system (TypeScript) instead. So the DWM-era idiom of `MyComponent.propTypes = { jobId: PropTypes.number.isRequired }` isn't just old-fashioned — the API it depends on has been physically deleted from the framework twice.

The newest layer on top of this, and the one Ben should be able to *name* even though it won't be load-bearing at the junior end of a rewrite exercise: React Native 0.80 introduced an opt-in **Strict TypeScript API**, which generates TypeScript types directly from React Native's own C++/Codegen source of truth rather than from hand-maintained `.d.ts` files — meaning the compiler catches drift between the JS-facing types and the actual native API surface. This is the same underlying idea as [Codegen for TurboModules](./L07-owning-the-sdk-turbomodules-and-codegen.md) applied to React Native's own built-in APIs: types generated from a single source of truth, not typed twice by hand. You don't need to use it to be credible in an interview — you need to know it exists and why it's directionally where the ecosystem is headed (less hand-typed glue, more generated-and-therefore-trustworthy glue).

### What's genuinely new vs. what's a rename

Be precise about this distinction, because conflating them is what makes a comeback story sound hand-wavy instead of sharp:

- **Genuinely new capability:** stateful logic extraction via custom hooks without a wrapper component. There was no equivalent in the class era.
- **Genuinely new mental model:** effects-as-continuous-synchronization instead of lifecycle-events-as-discrete-moments. Same underlying React reconciliation engine, different way of thinking about *when your code runs and why*.
- **Mostly a rename with sharper edges:** `useState` vs. `this.state`/`this.setState` — same batching semantics, same idea, different syntax, but now split into independent islands of state instead of one big state object, which pushes toward smaller, more composable pieces.
- **A deletion, not a replacement:** PropTypes wasn't graduated into something else — it was removed from the framework and its job was handed to TypeScript, a tool that already existed in 2018 but wasn't RN's default.

## The workflow (copy this)

When you hit a class component in unfamiliar (or your own rusty memory's) code and need to port it:

1. **Identify every instance field and `this.state` key.** Each independent piece of `this.state` becomes its own `useState`. Instance fields that don't need to trigger re-renders (timers, subscriptions, refs) become `useRef`.
2. **Walk every lifecycle method and ask "what is this actually synchronizing?"** not "when does this fire?" `componentDidMount` that fetches data on a prop → a `useEffect` that depends on that prop. `componentDidUpdate` that diffs `prevProps.x !== this.props.x` → a `useEffect` with `[x]` in its dependency array — the diffing is now React's job, not yours. `componentWillUnmount` → the cleanup function returned from the matching `useEffect`.
3. **Run ESLint's `exhaustive-deps` rule and trust it.** Every value read inside the effect that isn't a `useState` setter or `useRef.current` and can change over time belongs in the dependency array. If including it would cause an infinite loop or over-firing, that's a signal the effect is doing two things and should split, or the value needs its own `useRef`/`useCallback` treatment — not a signal to lie to the linter.
4. **Replace `PropTypes.shape({...})` with a TypeScript `interface` or `type`,** and type the component's props parameter directly: `function JobDetailScreen({ jobId }: Props)`.
5. **Replace any HOC wrapping ("this component needs X, so wrap it in `withX`") with a custom hook** the component calls directly: `const { job, loading } = useJob(jobId)`.
6. **Delete the constructor and all manual `.bind()` calls.** Arrow-function component bodies and hooks don't have a `this` binding problem to solve.

## Produce the artifact

Reconstruct one real-feeling screen from Hera OnSite's job-tracking/billing flow, written the way Ben would have actually written it in 2018–2019, then port it. This week, on your own machine, no scaffolding needed beyond a blank `.tsx` file — this doesn't require a running RN project, just valid TypeScript/JSX you can read and defend line by line.

**Step 1 — write the "as it probably was" version** (class component, no types, PropTypes, manual lifecycle diffing). Use placeholders for anything you don't actually remember about the real app:

```jsx
// JobDetailScreen.js — [Ben: confirm this is close to the real 2018 shape]
import React from 'react';
import { View, Text, Button } from 'react-native';
import PropTypes from 'prop-types';

class JobDetailScreen extends React.Component {
  constructor(props) {
    super(props);
    this.state = { job: null, loading: true, elapsedSeconds: 0 };
    this.handleClockIn = this.handleClockIn.bind(this);
  }

  componentDidMount() {
    this.fetchJob(this.props.jobId);
    // [Ben: confirm — did Hera OnSite poll for job status, or was it fetch-once?]
    this.timer = setInterval(() => {
      this.setState(prev => ({ elapsedSeconds: prev.elapsedSeconds + 1 }));
    }, 1000);
  }

  componentDidUpdate(prevProps) {
    if (prevProps.jobId !== this.props.jobId) {
      this.setState({ loading: true });
      this.fetchJob(this.props.jobId);
    }
  }

  componentWillUnmount() {
    clearInterval(this.timer);
  }

  fetchJob(jobId) {
    // [Ben: confirm the real endpoint shape against the ASP.NET MVC API]
    fetch(`https://api.example.com/jobs/${jobId}`)
      .then(res => res.json())
      .then(job => this.setState({ job, loading: false }));
  }

  handleClockIn() {
    this.setState(prev => ({ elapsedSeconds: 0 }), () => {
      // [Ben: confirm — did clock-in fire a Twilio SMS to the contractor?]
    });
  }

  render() {
    const { job, loading, elapsedSeconds } = this.state;
    if (loading) return <Text>Loading…</Text>;
    return (
      <View>
        <Text>{job.title}</Text>
        <Text>{elapsedSeconds}s elapsed</Text>
        <Button title="Clock In" onPress={this.handleClockIn} />
      </View>
    );
  }
}

JobDetailScreen.propTypes = {
  jobId: PropTypes.number.isRequired,
};

export default JobDetailScreen;
```

**Step 2 — port it to hooks + TypeScript,** and write one comment per hook explaining *what invariant it's maintaining*, not what event it fires on:

```tsx
// JobDetailScreen.tsx
import React, { useState, useEffect, useCallback } from 'react';
import { View, Text, Button } from 'react-native';

type Job = {
  id: number;
  title: string;
  // [Ben: confirm the real job shape — line items? contractor id? status enum?]
};

type Props = {
  jobId: number;
};

export function JobDetailScreen({ jobId }: Props) {
  const [job, setJob] = useState<Job | null>(null);
  const [loading, setLoading] = useState(true);
  const [elapsedSeconds, setElapsedSeconds] = useState(0);

  // Invariant: `job` always reflects `jobId`. Re-synchronizes whenever jobId changes —
  // this single effect covers both "first load" and "prop changed", which used to be
  // two separate hand-written code paths (componentDidMount + componentDidUpdate).
  useEffect(() => {
    let cancelled = false;
    setLoading(true);
    // [Ben: confirm the real endpoint shape against the ASP.NET MVC API]
    fetch(`https://api.example.com/jobs/${jobId}`)
      .then(res => res.json())
      .then((data: Job) => {
        if (!cancelled) {
          setJob(data);
          setLoading(false);
        }
      });
    return () => {
      cancelled = true; // guards against setting state after unmount/jobId change
    };
  }, [jobId]);

  // Invariant: the timer runs for as long as this screen is mounted, independent
  // of jobId. Empty deps array = "this synchronization has no external inputs."
  useEffect(() => {
    const id = setInterval(() => {
      setElapsedSeconds(prev => prev + 1);
    }, 1000);
    return () => clearInterval(id);
  }, []);

  const handleClockIn = useCallback(() => {
    setElapsedSeconds(0);
    // [Ben: confirm — did clock-in fire a Twilio SMS to the contractor?]
  }, []);

  if (loading || !job) return <Text>Loading…</Text>;

  return (
    <View>
      <Text>{job.title}</Text>
      <Text>{elapsedSeconds}s elapsed</Text>
      <Button title="Clock In" onPress={handleClockIn} />
    </View>
  );
}
```

Then write, in your own words, 3–4 sentences answering: *"Why does the ported version not need a `componentDidUpdate`-equivalent at all?"* (Answer to check against: because the single `useEffect([jobId])` already covers both the mount case and the "jobId changed" case — they were never actually two different situations, just two different code paths in the lifecycle-method model that the class API forced you to write separately.) If you can produce that answer cold, you have the handle for this lesson.

## Pitfalls

- **Treating `useEffect(fn, [])` as `componentDidMount`.** It isn't semantically the same — it's a special case ("no external dependencies") of a general rule. This distinction matters the moment React 18/19 Strict Mode double-invokes effects in development to help you find missing cleanup, and your "mount-once" logic breaks because it wasn't actually written to be idempotent.
- **Stale closures.** An effect or callback that reads a value from its enclosing scope but doesn't list it as a dependency will keep using an old snapshot of that value. This is the single most common bug returning-to-RN developers ship, because classes never had this failure mode — `this.props` was always current.
- **Fighting the linter instead of the bug.** Disabling `exhaustive-deps` to make a warning go away is almost always masking a real stale-closure or infinite-loop problem, not fixing one.
- **Reflexive `useCallback`/`useMemo` on everything**, imported wholesale from "classes only created methods once" instinct. It adds allocation and comparison overhead without benefit unless something downstream actually needs referential stability.
- **Writing `PropTypes` out of habit.** It's not just outdated, it was physically removed from React Native in 0.74 (after a 0.66→0.68→0.71→0.74 deprecate/remove/restore/remove-again arc) — reaching for it will read as three-generations-stale, not one.
- **One big `useState` object mirroring the old `this.state`.** It works, but it defeats the point of independent state slices and tends to reintroduce manual "did the part I care about change" diffing inside effects. Prefer several small `useState` calls, or `useReducer` if the updates are genuinely coupled.

## Terms used

- **Hooks** — functions (`useState`, `useEffect`, `useRef`, etc.) that let function components hold state and side effects, introduced in React 16.8 / RN 0.59 (March 2019).
- **Rules of Hooks** — call hooks only at the top level (never conditionally/in loops) and only from React functions; React relies on call order to match hook state across renders.
- **Stale closure** — a function that captured an old value of a variable from a previous render and keeps using it because it wasn't re-created or the dependency wasn't declared.
- **`useCallback` / `useMemo`** — memoize a function reference / a computed value across renders until their dependency array changes; for referential stability, not raw speed.
- **`exhaustive-deps`** — the ESLint rule (`react-hooks/exhaustive-deps`) that flags missing dependencies in `useEffect`/`useCallback`/`useMemo` arrays.
- **PropTypes** — runtime prop-shape validation library; deprecated in RN 0.66 (2021), removed in 0.68, briefly restored in 0.71, removed permanently in 0.74. Superseded by TypeScript.
- **Strict TypeScript API** — opt-in RN feature (introduced 0.80) that generates TypeScript types for React Native's own APIs directly from source/Codegen instead of hand-maintained `.d.ts` files.
- **Custom hook** — a function whose name starts with `use` that calls other hooks internally, the modern unit of stateful-logic reuse that displaced HOCs and render props.

## Going deeper

- General Hooks and TypeScript fundamentals (not RN-specific) are covered in depth in [React](../../react/_index.md) and [TypeScript](../../typescript/_index.md) — this lesson only teaches the *delta* from Ben's 2018 baseline, not Hooks or TS from scratch.
- The next rung, [L03 — Why the Bridge Died](./L03-why-the-bridge-died.md), moves from the component layer to the architecture underneath it: JSI, Fabric, TurboModules, and Codegen.
- [L07 — Owning the SDK](./L07-owning-the-sdk-turbomodules-and-codegen.md) picks the Strict TypeScript API / Codegen thread back up in the context of authoring FIXD's native SDK modules.
- For the general RN ladder's own treatment of the New Architecture from first principles, see [React Native L08](../../react-native/_index.md).

## Common misconception

> "Hooks are just class components with different syntax — `useEffect` is `componentDidMount` plus `componentDidUpdate` plus `componentWillUnmount` glued together."

This is close enough to work for the simplest cases and wrong in exactly the way that causes real bugs. Lifecycle methods hook *moments in time*; `useEffect` hooks *dependency changes*, full stop. The "runs once on mount" behavior isn't a special mode you opt into — it falls out of the general rule when the dependency array is empty (nothing to ever differ from). Once you internalize effects as "keep this thing synchronized with these inputs," the mount/update/unmount cases stop needing separate mental boxes.

## Check yourself

<details>
<summary>Why did `componentWillReceiveProps` get deprecated even before Hooks existed, and what replaced it in the late-class era?</summary>

`componentWillReceiveProps` ran during the render phase and made it too easy to trigger side effects (like `setState`) at a time React might discard and redo, especially once React started experimenting with interruptible rendering (what became Concurrent Mode/React 18). It was replaced by `componentDidUpdate` (runs after commit, safe for side effects) and, for the specific "derive state from new props" case, the static `getDerivedStateFromProps`. Hooks sidestepped the whole category of problem by making `useEffect` run after commit by design.
</details>

<details>
<summary>You have a `useEffect` that reads a prop called `jobId` inside a `setInterval` callback but doesn't list `jobId` in the dependency array. What breaks, and why doesn't ESLint's default RN setup catch it silently?</summary>

The interval callback closes over the `jobId` value from whichever render created that particular interval — if `jobId` changes on a later render, the running interval keeps acting on the old id, because the effect never re-ran to tear down the old interval and start a new one with the current closure. `react-hooks/exhaustive-deps` (installed in the current React Native template's ESLint config) is specifically designed to flag this: it would warn that `jobId` is used inside the effect but missing from the dependency array. The bug only ships if that warning gets ignored or suppressed.
</details>

<details>
<summary>Name one thing that's a genuinely new capability in the Hooks era with no real class-era equivalent, and one thing that's essentially a rename.</summary>

Genuinely new: extracting stateful logic into a custom hook (`useJobPolling`) that a component simply calls, with no wrapper component in the tree — HOCs and render props were workarounds for the fact that only components could hold state, and hooks removed that constraint. Essentially a rename: `useState`'s update-and-re-render behavior is functionally the same idea as `this.setState`, just split into independent slices instead of one shared state object.
</details>

## TL;DR

Ben's production instinct is class components, `componentDidMount`/`componentDidUpdate`/`componentWillUnmount`, manual prop-diffing, `PropTypes`, and reuse via HOCs — the idiomatic RN of 2018, three months before Hooks landed in 0.59 (March 2019). The replacement isn't a syntax swap: `useEffect` reasons about *dependency changes*, not *lifecycle moments*, which is why treating it as a renamed `componentDidMount` is the single most common bug a returning developer ships (stale closures, double-invoke surprises under Strict Mode). Custom hooks are a genuinely new capability — stateful logic without a wrapper component — that displaced HOCs and render props. TypeScript has been the RN default since 0.71; PropTypes was deprecated in 0.66, removed in 0.68, restored in 0.71, and removed for good in 0.74 — it's not old-fashioned, it's gone. The newest layer, the Strict TypeScript API (0.80+), generates types from source instead of hand-maintained `.d.ts` files, foreshadowing the same generated-from-source-of-truth idea covered fully at [L07](./L07-owning-the-sdk-turbomodules-and-codegen.md). The artifact: reconstruct a real Hera OnSite screen as it probably looked in 2018, port it to hooks + TypeScript, and be able to explain — cold — why the ported version collapses two lifecycle methods into one effect.
