# Architecting Large Animation Systems

> **From animator to architect**: Build a maintainable motion layer with shared tokens, reusable factories, lifecycle-safe scoping, and a ScrollTrigger registry — then prove it mounts, reverts, and re-mounts cleanly across navigation.

**Tier:** Master  ·  **Lesson handle:** Design a small animation system module: ease/duration tokens, a few reusable timeline factories, `gsap.context` scoping for component mount/cleanup, and a registry coordinating ScrollTriggers — then prove it mounts, reverts, and re-mounts cleanly across navigation.

---

## Intuition

Think about how a design system works for visual UI. Before it exists, every engineer picks their own font sizes, spacing values, and button colors. The product looks inconsistent, and changing the brand palette means hunting through a thousand files. The design system solves this by establishing tokens — named values that carry meaning — and components that consume them. When the brand color changes, you update one token and the whole product follows.

Animation has the same problem at product scale. Without intentional architecture, every engineer writes durations like `0.4` and `0.6` and `0.35`, picks eases by feel, and builds timelines that are impossible to audit or change systematically. The hero animation and the modal animation and the carousel animation feel like they belong to three different products. When the creative director says "everything needs to feel snappier," you're back to searching and praying.

A **motion system** applies the same token-and-component thinking to animation:

- **Duration tokens** give semantic names to time intervals. `duration.fast` is faster than `duration.base`, which is faster than `duration.slow`. You never hard-code `0.4` again.
- **Ease tokens** give semantic names to timing curves. `ease.enter` means something different from `ease.exit` and `ease.emphasize`.
- **Animation factories** are functions that take a target and produce a configured timeline. They consume tokens internally so changing a token changes every factory that uses it.
- **`gsap.context`** is the mechanism that keeps all of the above from leaking across component lifecycles. It is what turns a collection of animations into a system that can be safely mounted, unmounted, and remounted.

The analogy for `gsap.context`: imagine every animation you create inside a component gets tagged with a colored sticky note. When the component unmounts, you peel off every sticky note of that color and throw them away — tweens, timelines, ScrollTriggers, all of them, gone. Without it, animations from destroyed components keep running, ScrollTriggers keep listening, and you get memory leaks and ghost animations that flicker on pages they no longer belong to.

At product scale, you also need a way for many components, many ScrollTriggers, and many timelines to coexist without stepping on each other. That is the job of a **registry** — a thin coordinator that gives each animation a name, tracks what is alive, and provides a single point of control for global operations like pausing all motion during a loading state or killing everything before a page transition.

---

## What's actually happening

### `gsap.context` — the mechanism

When you call `gsap.context(fn, scope)`, GSAP does two things:

1. It executes `fn` immediately, and while that function runs, it tracks every tween, timeline, and ScrollTrigger that GSAP creates — not by magic, but because all those factories go through the GSAP scheduler, which the context hooks into.
2. It returns a context object with a `.revert()` method. Calling `.revert()` kills every tracked animation and resets every target to its pre-animation state. A `.add()` method lets you keep adding animations to the same context after initial creation.

The optional `scope` argument is an element or ref. When a scope is provided, you can use selector strings inside the context function and GSAP will scope them to that element, preventing the classic bug where `.hero` matches the wrong element on a page with multiple components.

```mermaid
stateDiagram-v2
  [*] --> Unmounted
  Unmounted --> Mounted: mount creates gsap.context
  Mounted --> Unmounted: unmount calls ctx.revert()
  Unmounted --> Mounted: remount creates a fresh context
  Mounted --> Mounted: ctx.add() tracks more animations
```
*A component is in exactly one state at a time; `ctx.revert()` is what makes remounting safe instead of leaking tweens and ScrollTriggers.*

```js
const ctx = gsap.context((self) => {
  // self.selector is scoped to the provided element
  gsap.from(self.selector('.card'), { opacity: 0, y: 40 });
}, containerRef.current);

// later, on unmount:
ctx.revert(); // kills all tracked animations, resets targets
```

### Global defaults — `gsap.defaults` and `gsap.config`

`gsap.defaults()` sets property defaults that apply to every tween created after the call. If you set `gsap.defaults({ ease: 'power2.out', duration: 0.5 })`, every subsequent tween that does not specify its own ease or duration will inherit those values. This is how you make your token system apply globally without passing options to every call.

`gsap.config()` controls engine-level behavior: whether GSAP auto-sleeps after inactivity, the unit used for transforms, and so on. Unlike `defaults`, these are engine flags, not animation properties.

### The `ScrollTrigger` refresh lifecycle

Every `ScrollTrigger` instance calculates its trigger positions at creation time. When the page layout changes — on resize, after dynamic content loads, after a font finishes loading — those cached positions go stale. `ScrollTrigger.refresh()` recalculates all of them. In an architecture with many triggers, you want a single coordinated refresh, not each component independently calling refresh and causing a cascade.

`ScrollTrigger.addEventListener('refresh', fn)` lets you hook into the refresh cycle to update anything that depends on scroll positions.

### Why double-init breaks everything

In frameworks with strict mode or hot module reloading, component setup functions can run twice. If your animation setup code runs twice against the same DOM without cleanup between runs, you get doubled tweens, doubled ScrollTriggers, and doubled event listeners. The result is erratic motion and scroll behavior that is almost impossible to debug because the symptom (weird animation timing) is far from the cause (a stale second instance).

`gsap.context` solves this because the canonical pattern is: create context in setup, call `context.revert()` in teardown. If teardown runs before setup runs again — which it does in every well-implemented framework lifecycle — there is no double-init.

### Factories vs. direct calls

A **factory** is a function that returns a configured, paused timeline. The caller decides when to play it. This separation of configuration from playback is the architectural key:

```js
// Direct call — hard to reuse, hard to coordinate
gsap.from('.hero-title', { opacity: 0, y: 60, duration: 0.6 });

// Factory — reusable, testable, paused until the coordinator says go
function heroEntrance(container) {
  return gsap.timeline({ paused: true })
    .from(container.querySelector('.hero-title'), {
      opacity: 0, y: 60,
      duration: duration.base,
      ease: ease.enter
    })
    .from(container.querySelector('.hero-sub'), {
      opacity: 0, y: 30,
      duration: duration.base,
      ease: ease.enter
    }, '-=0.3');
}
```

When all your animations are factories, a page transition coordinator can call `.play()` on each one in order, `.pause()` them during loading, or `.reverse()` them on exit — without knowing anything about their internals.

---

## The workflow (copy this)

**1. Define your motion tokens.**

Create a single module — `motion/tokens.js` — that exports named duration and ease values. These are the only place you ever write raw numbers or ease strings. Everything else imports from here.

**2. Set global defaults.**

In your app's entry point (before any animations run), call `gsap.defaults()` with your base token values. This means factories that do not specify an ease or duration will automatically use your tokens, saving you from threading tokens through every call.

**3. Write animation factories.**

Each factory is a pure function: it takes DOM references (or a container element), creates a paused timeline using tokens, and returns it. It does not play the timeline. It does not know about the component lifecycle. It does not touch the DOM beyond what GSAP needs.

**4. Wire factories into components via `gsap.context`.**

In each component, create a `gsap.context` in the mount/setup hook, run your factories inside it, and call `.play()` on the timelines you want to start immediately. Store the context object. In the unmount/cleanup hook, call `context.revert()`.

**5. Build a ScrollTrigger registry.**

Create a module that maintains a `Map` from string IDs to `ScrollTrigger` instances. Expose `register(id, trigger)`, `get(id)`, `kill(id)`, and `killAll()`. Components register their triggers through this registry. Page transitions call `killAll()` before tearing down the page. This prevents stale triggers from outliving their DOM.

**6. Test mount-revert-remount.**

In your test harness or a dedicated test page, render a component, verify animations play, unmount it (triggering `context.revert()`), verify all styles are cleared, and mount it again. Verify animations play correctly the second time. This is your regression test for double-init and memory leaks.

---

## Produce the artifact

Below is a complete, runnable motion system. It is intentionally small — the point is the shape, not the size. Extend it rather than replacing it.

### `motion/tokens.js` — the shared motion language

```js
// motion/tokens.js
// Single source of truth for all timing and easing values.
// Never write raw durations or ease strings outside this file.

export const duration = {
  instant:  0.1,   // micro-feedback: button press, tooltip appear
  fast:     0.25,  // small UI state changes
  base:     0.45,  // standard entrance/exit
  slow:     0.7,   // emphasis, hero reveals
  crawl:    1.2,   // cinematic, deliberate
};

export const ease = {
  enter:     'power3.out',    // things arriving: fast start, soft landing
  exit:      'power2.in',     // things leaving: gentle start, decisive end
  emphasize: 'back.out(1.4)', // draws attention: slight overshoot
  smooth:    'power1.inOut',  // neutral, balanced
  snap:      'expo.out',      // fast-snapping UI feedback
};

// Stagger rhythms — use these with gsap's stagger option
export const stagger = {
  tight:  0.04,
  base:   0.08,
  loose:  0.14,
  reveal: { amount: 0.4, from: 'start' },
};
```

### `motion/defaults.js` — global GSAP configuration

```js
// motion/defaults.js
// Call this once at app startup, before any animations run.
// Sets engine-level defaults so all factories inherit base tokens.

import gsap from 'gsap';
import ScrollTrigger from 'gsap/ScrollTrigger';
import { duration, ease } from './tokens.js';

export function initMotionSystem() {
  gsap.registerPlugin(ScrollTrigger);

  // Base defaults — factories that omit duration/ease inherit these.
  gsap.defaults({
    duration: duration.base,
    ease:     ease.enter,
  });

  // Engine config — adjust to taste.
  // autoSleep: pause the ticker when the tab is hidden (saves battery).
  // units: force px for transforms to avoid Safari sub-pixel bugs.
  gsap.config({
    autoSleep: 60,
    nullTargetWarn: false, // suppress warnings for optional elements
  });

  // Ensure ScrollTrigger recalculates after fonts and images load.
  // (window load fires after DOMContentLoaded — catches late-loading assets)
  window.addEventListener('load', () => ScrollTrigger.refresh());
}
```

### `motion/registry.js` — the ScrollTrigger coordinator

```js
// motion/registry.js
// Thin registry for named ScrollTrigger instances.
// Components register triggers here; page transitions call killAll().

const triggers = new Map();

export const registry = {
  /**
   * Register a ScrollTrigger under a unique ID.
   * If a trigger with this ID already exists, kill it first
   * to prevent double-init leaks.
   */
  register(id, trigger) {
    if (triggers.has(id)) {
      triggers.get(id).kill();
    }
    triggers.set(id, trigger);
  },

  get(id) {
    return triggers.get(id) ?? null;
  },

  kill(id) {
    const t = triggers.get(id);
    if (t) {
      t.kill();
      triggers.delete(id);
    }
  },

  killAll() {
    triggers.forEach((t) => t.kill());
    triggers.clear();
  },

  /** Snapshot of all live trigger IDs — useful for debugging. */
  snapshot() {
    return [...triggers.keys()];
  },
};
```

### `motion/factories.js` — reusable timeline factories

```js
// motion/factories.js
// Pure functions: take DOM references, return paused timelines.
// They do NOT play themselves. The component decides when to play.

import gsap from 'gsap';
import { duration, ease, stagger } from './tokens.js';

/**
 * Fade-and-rise entrance for a single element or list of elements.
 * @param {Element|Element[]} targets
 * @param {Object} overrides  — optional per-call token overrides
 */
export function fadeRise(targets, overrides = {}) {
  return gsap.timeline({ paused: true }).from(targets, {
    opacity: 0,
    y: overrides.y ?? 40,
    duration: overrides.duration ?? duration.base,
    ease:     overrides.ease     ?? ease.enter,
    stagger:  overrides.stagger  ?? stagger.base,
  });
}

/**
 * Hero section reveal: heading, sub-heading, and CTA in sequence.
 * @param {Element} container  — scoped root element
 */
export function heroReveal(container) {
  const q = gsap.utils.selector(container);

  return gsap.timeline({ paused: true })
    .from(q('.hero-eyebrow'), {
      opacity: 0, y: 20,
      duration: duration.fast,
      ease: ease.enter,
    })
    .from(q('.hero-heading'), {
      opacity: 0, y: 60,
      duration: duration.slow,
      ease: ease.enter,
    }, '-=0.1')
    .from(q('.hero-sub'), {
      opacity: 0, y: 30,
      duration: duration.base,
      ease: ease.smooth,
    }, '-=0.35')
    .from(q('.hero-cta'), {
      opacity: 0, scale: 0.92,
      duration: duration.fast,
      ease: ease.emphasize,
    }, '-=0.2');
}

/**
 * Card grid stagger — animates a NodeList of card elements.
 * Suitable for use as a ScrollTrigger batch animation target.
 * @param {NodeList|Element[]} cards
 */
export function cardGridEnter(cards) {
  return gsap.timeline({ paused: true }).from(cards, {
    opacity: 0,
    y: 50,
    duration: duration.base,
    ease: ease.enter,
    stagger: stagger.loose,
  });
}

/**
 * Exit animation — fade and slide up for outgoing page content.
 * @param {Element} container
 */
export function pageExit(container) {
  return gsap.timeline({ paused: true }).to(container, {
    opacity: 0,
    y: -30,
    duration: duration.fast,
    ease: ease.exit,
  });
}
```

### `motion/useMotion.js` — React hook for lifecycle-safe mounting

```js
// motion/useMotion.js
// React hook that wires gsap.context to component mount/unmount.
// Framework-agnostic pattern: adapt setup/teardown to Vue's onMounted/onUnmounted,
// Svelte's onMount return, or any other lifecycle model.

import { useEffect, useRef } from 'react';
import gsap from 'gsap';

/**
 * @param {(context: gsap.Context) => void} setupFn
 *   Called on mount with the gsap.context instance.
 *   Register timelines and ScrollTriggers inside this function.
 * @param {React.RefObject} scopeRef
 *   Ref to the root container element. Used to scope selector strings.
 * @param {Array} deps
 *   Re-run the effect when these change (default: run once on mount).
 */
export function useMotion(setupFn, scopeRef, deps = []) {
  const ctxRef = useRef(null);

  useEffect(() => {
    // Create context, scoped to the container element.
    const ctx = gsap.context((self) => {
      setupFn(self);
    }, scopeRef.current);

    ctxRef.current = ctx;

    // Cleanup: revert kills all tracked animations and resets targets.
    return () => {
      ctx.revert();
      ctxRef.current = null;
    };
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, deps);

  return ctxRef;
}
```

### `HeroSection.jsx` — a component that uses the system

```jsx
// HeroSection.jsx
// A component that consumes the motion system cleanly.
// On unmount, context.revert() kills the timeline and its ScrollTrigger.

import React, { useRef } from 'react';
import ScrollTrigger from 'gsap/ScrollTrigger';
import { useMotion } from '../motion/useMotion.js';
import { heroReveal } from '../motion/factories.js';
import { registry } from '../motion/registry.js';

export function HeroSection() {
  const containerRef = useRef(null);

  useMotion((ctx) => {
    // Factory returns a paused timeline.
    const tl = heroReveal(containerRef.current);

    // Wire to scroll: play on enter, reverse on leave-back.
    const trigger = ScrollTrigger.create({
      trigger: containerRef.current,
      start: 'top 80%',
      onEnter:    () => tl.play(),
      onLeaveBack: () => tl.reverse(),
    });

    // Register the trigger so page transitions can clean it up.
    registry.register('hero-section', trigger);

    // ctx.add lets you add cleanup steps beyond what context auto-tracks.
    // Here we remove the registry entry when the context reverts.
    ctx.add(() => () => registry.kill('hero-section'));

  }, containerRef);

  return (
    <section ref={containerRef} className="hero">
      <span className="hero-eyebrow">New this season</span>
      <h1 className="hero-heading">Motion with intention.</h1>
      <p className="hero-sub">A design system for time.</p>
      <a href="#start" className="hero-cta">Get started</a>
    </section>
  );
}
```

### `motion/pageTransition.js` — coordinating navigation

```js
// motion/pageTransition.js
// Called by your router on navigation events.
// Kills all registered ScrollTriggers before tearing down the page,
// then optionally plays an entrance animation for the new page.

import gsap from 'gsap';
import ScrollTrigger from 'gsap/ScrollTrigger';
import { registry } from './registry.js';
import { pageExit } from './factories.js';
import { duration } from './tokens.js';

/**
 * Animate the current page out, then navigate.
 * @param {Element} outgoingContainer  — the element wrapping the current page
 * @param {Function} navigateFn        — your router's navigate function
 */
export async function transitionOut(outgoingContainer, navigateFn) {
  // 1. Kill all registered ScrollTriggers so they don't fire during exit.
  registry.killAll();

  // 2. Pause the GSAP ticker briefly to prevent flicker.
  //    (ScrollTrigger.getAll().forEach(t => t.disable()) is an alternative)
  ScrollTrigger.getAll().forEach((t) => t.disable());

  // 3. Play the exit animation and wait for it to finish.
  await pageExit(outgoingContainer).play();

  // 4. Navigate. The incoming page's components will mount fresh contexts.
  navigateFn();
}

/**
 * After new page mounts: re-enable ticker, refresh trigger positions.
 */
export function transitionIn() {
  // Give the DOM one frame to settle before refreshing.
  gsap.delayedCall(0.05, () => {
    ScrollTrigger.refresh();
  });
}
```

### The mount-revert-remount test

This is the core correctness proof for your system. Run it manually on a dedicated test page, or automate it in your test suite using a headless browser:

```js
// test/motion.mount-cycle.test.js
// Pseudocode — adapt to your test framework (Playwright, Vitest + jsdom, etc.)

describe('HeroSection motion lifecycle', () => {
  it('mounts, reverts, and remounts cleanly', async () => {
    // 1. Mount the component.
    const { container, unmount } = render(<HeroSection />);
    await waitForAnimationsToStart();

    // 2. Verify the timeline played: hero-heading should have opacity > 0.
    const heading = container.querySelector('.hero-heading');
    expect(parseFloat(getComputedStyle(heading).opacity)).toBeGreaterThan(0);

    // 3. Unmount — triggers context.revert() and registry.kill('hero-section').
    unmount();

    // 4. Verify cleanup: opacity reset, no registered trigger.
    expect(registry.get('hero-section')).toBeNull();
    // After revert, GSAP resets inline styles. opacity should be '' (no inline style).
    expect(heading.style.opacity).toBe('');

    // 5. Remount the component.
    const { container: container2 } = render(<HeroSection />);
    await waitForAnimationsToStart();

    // 6. Verify the second mount works correctly.
    const heading2 = container2.querySelector('.hero-heading');
    expect(parseFloat(getComputedStyle(heading2).opacity)).toBeGreaterThan(0);
    expect(registry.get('hero-section')).not.toBeNull();
  });
});
```

---

## Pitfalls

**Pitfall 1: Running factories outside a context.**

If you call a factory function outside a `gsap.context`, the timeline and any ScrollTriggers it creates are untracked. They will not be reverted when the component unmounts. The fix: always create your context first, then call factories inside it.

```js
// Wrong — timeline is untracked
const tl = heroReveal(ref.current);

// Right — timeline is tracked by ctx
const ctx = gsap.context(() => {
  const tl = heroReveal(ref.current);
  tl.play();
}, ref.current);
```

**Pitfall 2: Storing the timeline reference outside the context and playing it after revert.**

```js
let tl;
const ctx = gsap.context(() => {
  tl = heroReveal(ref.current);
}, ref.current);

ctx.revert(); // tl is now killed

tl.play(); // This does nothing or throws — tl is dead
```

If you need to replay the animation, re-create the context. Do not hold references to timelines across a revert boundary.

**Pitfall 3: Not scoping selectors.**

Without a scope element, `gsap.utils.selector('.card')` matches every `.card` on the page. On a page with multiple mounted instances of the same component, every instance animates every card. Always pass the container element as the scope or use `gsap.utils.selector(containerRef.current)`.

**Pitfall 4: Calling `ScrollTrigger.refresh()` inside a ScrollTrigger callback.**

Refreshing inside an `onUpdate` or `onEnter` callback causes a recursive refresh loop. Keep refresh calls outside of callbacks — use `gsap.delayedCall(0, () => ScrollTrigger.refresh())` to push it to the next tick if you need to refresh in response to an event.

**Pitfall 5: Forgetting `gsap.registerPlugin` when the plugin is tree-shaken.**

In a bundled app, plugins are tree-shaken unless explicitly imported and registered. If ScrollTrigger animations silently do nothing, the first thing to check is whether `gsap.registerPlugin(ScrollTrigger)` was called before any ScrollTrigger usage. Call it once in your `initMotionSystem()` entry point.

**Pitfall 6: Double-registering triggers without checking.**

If a component's setup function runs twice (React strict mode, HMR) without an intervening cleanup, and your registry's `register()` does not kill the existing trigger before storing the new one, you end up with two live triggers pointing to the same DOM element. The registry's `register` implementation above handles this with an explicit kill check — keep that guard.

**Pitfall 7: Hardcoding durations in some factories and using tokens in others.**

The whole point of the token system is consistency. Audit your factories periodically: grep for raw duration numbers and ease strings in `motion/factories.js` and replace them with token references. A linter rule that flags raw numbers in that file pays dividends at scale.

**Pitfall 8: Calling `gsap.defaults()` after animations have already started.**

`gsap.defaults()` affects tweens created after the call, not tweens already in flight. If you set defaults late — after components have begun mounting — some animations will inherit the defaults and some will not. Always call `initMotionSystem()` (which sets defaults) in your app's entry point, before any component tree renders.

**Pitfall 9: Using `gsap.killTweensOf()` instead of `context.revert()`.**

`gsap.killTweensOf(element)` kills tweens targeting that element, but does not reset inline styles and does not kill ScrollTriggers. It is a sledgehammer for specific targets, not a lifecycle tool. Use `context.revert()` for component teardown; reserve `killTweensOf` for targeted interruption of specific animations.

**Pitfall 10: Not testing on actual route navigation.**

The mount-revert-remount unit test catches double-init bugs, but real navigation has timing differences — the outgoing page unmounts while the incoming page begins mounting. Test your page transition sequence end-to-end in a browser: navigate forward, navigate back, navigate forward again. Watch for ghost animations and stale ScrollTriggers using the browser's animation inspector and `registry.snapshot()`.

---

## Terms used

**motion system** — The combination of tokens, factories, lifecycle hooks, and a ScrollTrigger registry that together constitute a maintainable, team-scale animation layer.

**duration token** — A named constant representing a semantic time interval (e.g., `duration.fast = 0.25`). Used in place of raw number literals.

**ease token** — A named constant representing a semantic timing curve (e.g., `ease.enter = 'power3.out'`). Used in place of raw ease strings.

**animation factory** — A pure function that accepts DOM references and returns a paused, configured GSAP timeline. It does not play itself; the caller controls playback.

**`gsap.context`** — A GSAP API that tracks all tweens, timelines, and ScrollTriggers created within a scope function, and provides a `.revert()` method that kills them all and resets their targets.

**`.revert()`** — The context method that kills all tracked animations and removes any inline styles GSAP set on their targets, restoring the DOM to its pre-animation state.

**scope element** — The optional second argument to `gsap.context`. When provided, selector strings inside the context function are resolved relative to this element rather than the document root.

**ScrollTrigger registry** — A Map-based coordinator that tracks named ScrollTrigger instances. Enables centralized cleanup before page transitions and global operations like disabling all triggers during a loading state.

**`gsap.defaults()`** — Sets property defaults that are inherited by every tween created after the call, unless the tween specifies its own values. The mechanism by which global token values propagate without explicit threading.

**`gsap.config()`** — Sets engine-level GSAP flags (auto-sleep, unit preferences, etc.) that are distinct from per-tween animation properties.

**double-init** — The bug that occurs when a component's setup function runs twice against the same DOM without an intervening cleanup, producing duplicate tweens and ScrollTriggers.

**mount-revert-remount test** — The canonical integration test for a `gsap.context`-based motion system: render a component, verify animations, unmount, verify cleanup, remount, verify animations again.

**`ctx.add()`** — A method on the context object that lets you register additional cleanup functions or add more animations to a context after its initial creation.

**`gsap.utils.selector(scope)`** — Returns a selector function scoped to a given element, so CSS selector strings only match descendants of that element.

---

## Going deeper

You have now worked through the complete arc from individual tween to product-scale motion architecture. Here is where to go next:

**Deepen `gsap.context` mastery.** The GSAP docs cover advanced patterns: adding named functions to the context so they can be called externally (for imperative triggers like button clicks), conditional cleanup logic, and context reuse across async operations. Read the official context documentation with your new mental model — it will land differently now.

**Explore the GSAP Plugin Club.** Lessons 9 and 10 have referenced the club plugins (Flip, MotionPath, Draggable, SplitText, MorphSVG, and others) without going deep on each. Each plugin has its own architectural considerations for lifecycle and cleanup. The patterns in this lesson — contexts, factories, registry — apply equally to club plugin animations.

**Study real motion design systems.** Several design-forward companies have published their animation tokens and principles: look for Stripe, Linear, and Vercel's motion documentation. The vocabulary you've built in this guide lets you read and critique these systems technically rather than just aesthetically.

**Write a motion audit.** Take an existing codebase and apply the lens from this lesson: where are raw duration literals? Which animations are not inside contexts? Which ScrollTriggers are not tracked? A motion audit is a high-leverage engineering task that produces measurable improvements in consistency and robustness.

**Integrate with your router.** The `pageTransition.js` module in this lesson is a sketch. Wiring it to your actual router (React Router, Next.js, TanStack Router, Vue Router) requires hooking into navigation events — each router exposes this differently. The GSAP community forums and the ScrollTrigger docs have router-specific examples worth studying.

**Performance-profile your system.** Lesson 7 covered the rendering pipeline and compositor-friendly properties. Now that you have a system, run a Chrome Performance trace during a page load: look for long-running JS frames during animation setup, and for paint or layout events triggered by your tweens. The system you built in this lesson makes that easier, because all animation creation is centralized and traceable.

---

*This is the final lesson in the GSAP Professional Web Animation guide. The arc: a single tween (L1) → the feel of motion (L2) → sequences (L3) → many targets (L4) → scroll-driven motion (L5) → resilient scroll systems (L6) → performance fundamentals (L7) → accessibility (L8) → the plugin ecosystem (L9) → and now, the architecture of the system that produces it all (L10). The tools are in your hands. Build things that move with intention.*
