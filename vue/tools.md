# Vue: Tools

> The staff engineer's instrument panel for a fine-grained-reactivity framework — the tools that answer "what did Vue track, why did it re-run, and where did the SSR blueprint diverge."

Vue almost never fails loudly. Because its whole model is *implicit* — track on read, trigger on write, the dependency graph builds itself while your code runs — the failures are also implicit: a view that quietly went stale, a `watch` that never fired, a component that re-rendered forty times a second, an SSR page that silently rebuilt its whole subtree on the client. The instruments below exist to make Vue's invisible machinery visible. A staff engineer's edge here is not knowing *more* tools; it's knowing which one turns a specific class of "it just doesn't update" into a concrete, observable fact.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|---|---|---|
| **Vue DevTools** (browser extension) | "What is this component's actual state/props right now, and which components re-rendered?" | First stop for any "the UI is wrong but I don't know why" — inspect live state before you touch code |
| **`onRenderTracked` / `onRenderTriggered`** | "*Which reactive dependency* caused this component to re-render?" | A component re-renders too often or at the wrong time and you need the exact key that triggered it |
| **`onTrack` / `onTrigger`** debug options on `watch`/`computed` | "Why did this specific watcher/computed run — or why *didn't* it?" | A watcher fires when you didn't expect, or a computed recomputes on an unrelated change |
| **`app.config.performance = true`** + browser Performance panel | "Where is render/patch time actually going across the whole app?" | Perf regressions, jank, "the app feels slow after we added the big table" |
| **`app.config.errorHandler` / `warnHandler`** | "What errored/warned in production, and in which component?" | Instrumenting *before* an incident so component errors surface with a component trace |
| **`onErrorCaptured`** (error-boundary hook) | "Can I contain this subtree's crash instead of blanking the whole app?" | Wrapping a risky island/widget so one failure doesn't take down everything |
| **Pinia integration** (DevTools + `$subscribe` / `$onAction`) | "Who mutated the store, when, and from which action?" | Shared-state bugs where the *source of truth* changed and you don't know who wrote it |
| **The hydration warning** (`[Vue warn] Hydration … mismatch`) | "Where did server HTML disagree with the client's first render?" | Any Nuxt/SSR page that flickers, rebuilds, or throws away its server render |
| **Nuxt DevTools** | "What did SSR fetch/serialize, and which islands hydrated?" | SSR data-flow and payload questions that the browser DevTools can't see |
| **The ~55-line hand-rolled engine** | "What is Vue *actually* doing underneath this API?" | Whenever an abstraction is lying to you and you need to reason from the mechanism |

## Core tools, deeply

### Vue DevTools — the live state microscope

**What it is:** a browser extension that attaches to any Vue app on the page and gives you a live, editable view of the component tree: each component's props, its reactive state (refs, reactive objects, computeds), its emitted events on a timeline, and — critically — a highlight-on-update mode that flashes components as they re-render.

**How a staff engineer actually uses it:** not to *browse* — to *falsify a hypothesis in one look*. The tutorial usage is "click around and see state." The staff usage is: you have a specific belief ("the button is disabled because `canSubmit` is false") and you open DevTools to confirm the actual value of that one computed against the actual values of the refs feeding it. Nine times out of ten the bug is a broken derivation chain — the source ref is what you expect but the computed disagrees, which instantly tells you the dependency wasn't tracked (you mutated an *unread* `reactive` property, per L02) rather than that your logic is wrong. You also use the re-render highlight as a *cheap profiler*: flip it on, interact once, and watch which components flash. A component flashing that has nothing to do with your interaction is a tracking leak — it read something it shouldn't have.

**One power move:** turn on the component re-render highlight and just *use the app for ten seconds*. The components that flash on unrelated interactions are your over-reactivity map — no profiling session required, no code changed. This is how you find the "the whole page re-renders when I type one character" class of bug in under a minute.

**Blind spot:** DevTools shows you *state*, not *causality*. It will happily show you that `count` is 7 and that Component X re-rendered, but it will not tell you *which read* linked them. For "why did this re-render," you have to drop to `onRenderTriggered`. It also can't see the server — anything that happened during SSR before the client runtime attached is invisible to it.

### `onRenderTracked` / `onRenderTriggered` — the causality probe

**What it is:** two real lifecycle debug hooks (dev mode) that fire during a component's render. `onRenderTracked` fires each time the render *reads* a reactive dependency (a track event); `onRenderTriggered` fires when one of those dependencies *changes and forces the re-render* (a trigger event). Each hands you a debugger event describing the `key`, the `target` object, and the operation type.

**How a staff engineer actually uses it:** this is the tool for the single most confusing Vue symptom — "this component re-renders and I have no idea what's changing." You register `onRenderTriggered` and log the event; the next re-render tells you *exactly* which key on which object triggered it. This collapses hours of guesswork into one log line. The mental model from L08 makes this legible: an effect (here, the render function) is subscribed to whatever it read; `onRenderTriggered` is Vue telling you which subscription fired.

**One power move:** when a component re-renders "for no reason," add `onRenderTriggered` and look at the `target`. If the target is a large object you're passing down whole, you've found an over-deep reactivity problem — the fix is `shallowRef` (L04) or narrowing what the template actually reads, not memoization.

**Blind spot:** these only cover the *render* effect of *one component*. They say nothing about non-render effects (`watch`, `watchEffect`) and nothing about children. For a watcher that misbehaves, you need the watcher's own debug options.

### `onTrack` / `onTrigger` on `watch` and `computed` — the per-effect wiretap

**What it is:** both `watch(...)` and `computed(...)` accept debug options (dev mode) that fire a callback whenever that specific watcher/computed tracks a new dependency (`onTrack`) or gets triggered by one (`onTrigger`).

**How a staff engineer actually uses it:** to answer the two symmetric bugs of L02 — "my watcher fired when it shouldn't have" and "my watcher never fired at all." `onTrigger` catches the first: it shows the exact key that woke the watcher, which is usually a `deep: true` watch reacting to a nested change you forgot it was subscribed to. `onTrack` catches the second: if your watcher *never* fires, log `onTrack` and see whether the dependency you *think* you're watching ever appears. If it doesn't, you're watching the wrong thing — commonly a destructured `reactive` value that copied the primitive out and severed the tracking (the L02/L04 destructuring trap), which `toRefs` fixes.

**One power move:** for the "initialize-from-source logic never ran on load" footgun, don't reach for the debugger — you already know the answer is a missing `{ immediate: true }`. Save `onTrack`/`onTrigger` for the genuinely mysterious case where the dependency graph isn't shaped the way you assume.

**Blind spot:** dev-only, and per-effect — you must already suspect *which* watcher is the culprit to instrument it. It won't find an unknown watcher for you.

### `app.config.performance` + the browser Performance panel

**What it is:** setting `app.config.performance = true` makes Vue emit User Timing marks around component init, render, and patch, which then show up on the flame timeline of the browser's built-in Performance panel alongside everything else on the page.

**How a staff engineer actually uses it:** you record a Performance profile of the *actual slow interaction*, then read the Vue marks in context — not in isolation. The insight you're hunting is whether time is going to *your* renders/patches or to something underneath (a huge synchronous computed, layout thrash, a third-party script). Because the marks sit on the same timeline as layout/paint, you can see the thing the guide warns about in L04 directly: deep-proxying a 2,000-key object shows up as a real cost spike on replace, and you can *watch* it. This is also how you catch a watcher cascade (L08): the `flush: 'sync'` chain appears as multiple back-to-back synchronous render passes inside one frame where there should have been one batched pass.

**One power move:** profile the *first* interaction after load separately from a *warm* one. Cold cost that vanishes when warm is proxy-construction overhead (Vue wrapping your state) — a signal to go shallower. Cost that's constant every time is genuine render work — a signal to narrow reactivity or virtualize.

**Blind spot:** it measures *time*, not *correctness*, and it can't tell you *why* a render is expensive — only that it is. It also adds its own small overhead, so treat absolute numbers as relative signals, not budgets.

### `app.config.errorHandler` / `warnHandler` and `onErrorCaptured`

**What they are:** `app.config.errorHandler` is a single global function that receives every uncaught error thrown inside a component (render, watcher, lifecycle) *with a component trace* saying where it happened. `warnHandler` does the same for Vue's dev warnings. `onErrorCaptured` is a lifecycle hook that lets an ancestor component intercept errors bubbling up from its descendants — a real error boundary.

**How a staff engineer actually uses it:** these are *setup-before-the-incident* tools (see "Setup that pays rent"). The global `errorHandler` is where you wire your error reporter so that a production component crash arrives with Vue's component trace attached, not as a bare stack that stops at the framework internals. `onErrorCaptured` is how you make an island or a risky widget *fail in place* — return `false` from it to stop the error propagating and render a fallback, so one broken third-party embed doesn't blank the entire app (directly relevant to the isolation goal of L10).

**One power move:** wrap each island (L10) in its own `onErrorCaptured` boundary. The whole promise of island architecture is that one runtime's failure can't corrupt another — an error boundary per island is what makes that promise true at runtime rather than just at the DOM level.

**Blind spot:** `errorHandler` catches *thrown* errors. It does nothing for the far more common Vue bug — the value that's silently *wrong* but never throws. Stale computeds, missed triggers, and hydration mismatches don't raise exceptions.

### Pinia: DevTools integration + `$subscribe` / `$onAction`

**What it is:** Pinia integrates into Vue DevTools as a dedicated store view (see state, time-travel through mutations), and every store exposes `$subscribe` (fires on any state change with a mutation descriptor) and `$onAction` (fires around every action call, before and after, with access to the args and the eventual result/error).

**How a staff engineer actually uses it:** for the hardest class of shared-state bug — "the source of truth changed and I don't know who changed it." Because Pinia is the *single* source of truth (L06), a stale or wrong screen almost always traces to an unexpected store write. `$subscribe` logs every mutation with its origin; `$onAction` tells you which action ran, with what arguments, and whether it threw. This turns "the session says logged-out but I never logged out" into a concrete log of the exact action that flipped `isLoggedIn`.

**One power move:** when a navigation guard (L06) does the wrong thing, remember the guard runs *outside* component setup and must be handed the Pinia instance explicitly. If a guard reads a suspiciously empty store, the bug is almost always the missing explicit `pinia` instance, not the store's contents — check that before you instrument anything.

**Blind spot:** the store view shows Pinia state, but reactivity bugs *between* the store and a component (a consumer that destructured the store and lost reactivity) look fine in the store view — the state is correct; the *subscription* is broken. That's an `onTrack` problem, not a Pinia problem.

### The hydration warning + Nuxt DevTools

**What it is:** on SSR mismatch, Vue emits `[Vue warn] Hydration … mismatch`, and in dev it names the offending node and shows the server value vs. the client value. Nuxt DevTools additionally exposes what SSR fetched and serialized into the payload, and which islands hydrated.

**How a staff engineer actually uses it:** the mismatch warning is not noise to suppress — it is a *precise coordinate*. Per L07, it points at one of two culprits nearly every time: a time-dependent value (`Date.now()`, `Math.random()`, `new Date()`) that differs between server and client by milliseconds, or an environment branch (`process.client`, `typeof window`) that renders extra nodes the server never emitted. The warning tells you which node; the two-cause taxonomy tells you which fix. Nuxt DevTools answers the upstream question — "did `useFetch` actually serialize this into the payload, or is the client re-fetching and getting something different?"

**One power move:** read the *node count* in the warning first. A content mismatch (same node, different text) is usually a time/random value → make it deterministic or defer it. A *structural* mismatch (different number of nodes) is an environment branch → wrap it in `<ClientOnly>` so the server renders nothing there and the node-by-node comparison stays clean.

**Blind spot:** the warning is dev-only and fires *after* the damage — it tells you a subtree was rebuilt, not that you're about to pay that cost on every production page load. Production hydration cost is silent; you only see it as a slow time-to-interactive.

### The ~55-line hand-rolled engine — a tool for thinking

**What it is:** the `makeRef` / `makeReactive` / `track` / `trigger` / `makeEffect` mini-engine from L08. It's not something you ship — it's an instrument for *reasoning*.

**How a staff engineer actually uses it:** when an abstraction is behaving in a way that contradicts your mental model, you don't argue with the docs — you ask "what would the 55-line version do here?" Almost every baffling Vue behavior becomes obvious at that altitude: a `shallowRef`'s inner mutation doesn't fire because that inner object was never wrapped in a proxy; a destructured `reactive` value goes dead because destructuring copied the primitive out before any proxy could intercept it; ten writes produce one render because the scheduler batches into a microtask. Keeping the mechanism in your head is the difference between memorizing rules and deriving them.

**Blind spot:** it's a model, not the real engine — it omits `computed` caching, scheduling nuance, and the compiler. Don't mistake "the toy doesn't do X" for "Vue doesn't do X."

## Choosing under pressure

- **"The UI shows the wrong value."** Vue DevTools first — read the actual state and the actual computed. If the source ref is right but the derived value is wrong, it's a broken/missing dependency edge → confirm with `onTrack`. Don't touch code until you've seen the live values.
- **"It re-renders way too much / feels janky."** DevTools re-render highlight to *find which* component, then `onRenderTriggered` on that component to find *which key*. Only after you know the key do you decide between `shallowRef`, narrowing the template read, or virtualization. Reaching for memoization before you know the trigger is guessing.
- **"The SSR page flickers or rebuilds."** Go straight to the console hydration warning — it names the node. Classify by node-count (content vs. structural) → apply the L07 fix (deterministic value vs. `<ClientOnly>`). Nuxt DevTools only if you suspect the payload itself.
- **"Shared state is wrong and I don't know who wrote it."** Pinia `$subscribe` / `$onAction` to catch the write at its source. If the *store* is correct but a *component* disagrees, it's a lost-reactivity subscription bug (destructured store) → `onTrack` on the consumer.

## Setup that pays rent

The incident is not the time to add logging. Instrument the seams *before* you need them:

- **Wire `app.config.errorHandler` to your error reporter on day one**, so every production component crash arrives with a component trace instead of a framework-internal stack. Retrofitting this mid-incident means you're debugging blind through the exact window you most need visibility.
- **Put an `onErrorCaptured` boundary around every island and every third-party embed** (L10). Isolation is the whole point of islands; an error boundary per island is what makes "one island can't take down the others" true at runtime, not just in the DOM.
- **Add `$onAction` logging to critical stores** (session/auth) behind a debug flag. When a "how did I get logged out?" bug lands, you want the action log already recording, not to reproduce it after the fact.
- **Keep `app.config.performance` behind a dev/staging toggle** so profiling a regression is one flag away, not a code change under pressure.
- **Treat the hydration warning as a CI gate, not a runtime nuisance.** A mismatch that appears in dev *will* cost you a subtree rebuild in prod on every load. Catch it when someone introduces `Date.now()` in a template, not when time-to-interactive quietly degrades in production.
- **Standardize `onRenderTriggered` as a paste-in snippet** the whole team knows. The "why did this re-render" question recurs constantly; make answering it a ten-second reflex rather than a research project.

The pattern across all of these: Vue's failures are quiet, so your *observability* has to be loud and pre-installed. You cannot add tracking-visibility to a stale computed after it's already shipped a wrong number to a user — you install the microscope first, and then the invisible machinery has nowhere to hide.

## See also

- [Debugging at Staff Level](./debug.md) — the playbook that puts these instruments to work
- [The Vue guide (high-level lesson)](./high-level-lesson.md) — the 10-level arc these tools serve
- [L02 — watch vs watchEffect vs lifecycle](./lessons/L02-watch-effect.md) · [L04 — reactivity depth & performance](./lessons/L04-shallow-ref-perf.md) · [L07 — Nuxt hydration](./lessons/L07-nuxt-hydration.md) · [L08 — reactivity internals](./lessons/L08-reactivity-internals.md)
- [React](../react/_index.md) · [Frontend architecture tradeoffs](../frontend-architecture-tradeoffs/_index.md) · [Browser rendering pipeline](../browser-rendering-pipeline/_index.md) · [Web performance](../web-performance/_index.md)
