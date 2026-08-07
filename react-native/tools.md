# React Native — Cross-Platform Mobile: Tools

> The staff engineer's instrument panel for a runtime split across two threads and two operating systems — what each instrument reads, when to reach for it, and what it will never show you.

The thing that makes React Native tooling hard is the same thing that makes the platform hard: you are always debugging *two runtimes at once*. A JavaScript engine (Hermes, usually) runs your product logic on the JS thread; a native layer renders real widgets on the UI thread; and both of those exist twice, once per OS. Almost every tool below lives on exactly one side of one of those boundaries. The staff move is not memorizing tools — it is knowing, for a given symptom, *which boundary you are standing on*, and picking the instrument that reads that side. Reach for a JS-thread profiler to explain a dropped animation frame and you will stare at a flamechart that looks perfectly healthy while the app stutters, because the stutter lives on the UI thread where that instrument cannot see.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| **React Native DevTools / Hermes debugger** | "What is my JS actually doing right now — breakpoints, console, component tree?" | First stop for any JS-side logic, state, or render question in development |
| **React DevTools Profiler** | "Which components re-rendered, how often, and why?" | List jank, sluggish screens, suspected wasted renders (rung 5) |
| **`why-did-you-render`** | "*Why* did this specific component re-render when its data didn't change?" | You suspect referential-equality bugs (inline funcs/objects) but can't see them |
| **Xcode Instruments** | "Where is the UI thread / native side spending time and memory?" | iOS-only stutter, layout/draw cost, native memory growth, real crash traces |
| **Android Studio Profiler / Perfetto** | "Where is the Android UI thread spending frame budget?" | Android-only jank, frame drops, GPU/layout cost |
| **`adb logcat` / device console** | "What is the *native* side logging or crashing with, before JS even loads?" | White screen on launch, native crash, a bug JS logs never reach |
| **Metro bundler console** | "Is my bundle building, and what module graph / transform errors exist?" | Red screens on startup, missing modules, stale bundle behavior |
| **Sentry (or equivalent)** | "What is breaking on real users' devices that I can't reproduce?" | Everything in production — crashes, JS errors, performance from the field |
| **Flipper / Reactotron** | "Can I inspect network, storage, and state from a desktop panel live?" | Rich in-development inspection of network + async storage + Redux/state |
| **EAS Build / native build tooling** | "Can I produce a signed binary reproducibly, and why did the build fail?" | Release pipeline, signing, CI binary production (rung 10) |

---

## Core tools, deeply

### React Native DevTools (the Hermes debugger)

**What it is.** The modern in-app JS debugger that attaches to the Hermes runtime over the debugger protocol — breakpoints, the console, a component inspector, and stepping through your actual JavaScript as it runs on the device or simulator. It replaced the old "Debug JS Remotely" flow that used to run your JS inside desktop Chrome (a lie that changed timing and hid Hermes-specific bugs).

**How a staff engineer actually uses it.** Not for `console.log` archaeology. The tutorial usage is "set a breakpoint, look at a value." The staff usage is *interrogating state transitions you can't reason about statically*: pausing on the exact commit where a navigator param arrives malformed, or watching a React Query cache entry mutate to confirm whether the stale render is a cache problem or a component problem. You use conditional breakpoints to catch the one render in a thousand that misbehaves, rather than stepping through the 999 healthy ones.

**Power move.** Attach the debugger to a *release-like* build running Hermes, not just your dev build. Timing, inlining, and error behavior differ between the Chrome-hosted JS of old and on-device Hermes; debugging against the engine you actually ship kills an entire class of "works in dev, breaks in prod" ghosts before they reach users.

**Blind spot.** It sees only the JS thread. A janky animation driven by a Reanimated worklet runs on the UI thread and is *invisible* here — the JS call stack can be idle while the screen stutters. It also cannot show you native crashes that happen before or below the JS runtime.

### React DevTools Profiler

**What it is.** A flamechart of your React commit tree: which components rendered in a given interaction, how long each took, and (with the right settings) what triggered the render.

**How a staff engineer actually uses it.** You record a *specific interaction* — one scroll fling, one tab switch — not "the app." Then you read the chart for the shape that means wasted work: a whole subtree lighting up on every keystroke, or list items re-rendering when only one item's data changed. The number you care about is not absolute render time but *how many components rendered that had no business rendering*. This is the primary instrument for rung 5 (lists and rendering performance): it turns "the list feels janky" into "the `ListItem` memo is broken because `renderItem` is a new closure every parent render."

**Power move.** Turn on "record why each component rendered" and correlate a suspicious re-render directly to a prop that changed identity but not value. That single setting collapses hours of guessing into a pointed fix, and it is what makes `why-did-you-render` often unnecessary.

**Blind spot.** It measures *React's* work, not the native render or the bridge. A screen can profile clean in React and still stutter because the native view hierarchy is too deep, or because an image is decoding on the UI thread. It also tells you *that* something re-rendered, not whether that re-render was actually cheap enough to ignore — you still need judgment about which waste matters.

### `why-did-you-render`

**What it is.** A development-only instrumentation library that patches React to log, at runtime, the exact reason a tracked component re-rendered — naming the prop or state whose reference changed.

**How a staff engineer actually uses it.** Surgically and temporarily. You do not leave it on. You turn it on around *one* component you already suspect, watch it print "props.style changed: same value, different reference," and confirm the referential-equality hypothesis before you touch code. It is a hypothesis *confirmer*, not an explorer.

**Power move.** Point it at a memoized list-item component to prove whether your `React.memo` is doing nothing because a parent hands it a fresh inline object every render — the single most common reason a "memoized" list is still slow (rung 5).

**Blind spot.** It only explains re-renders. It is silent on everything that isn't a React render: native performance, animation smoothness, async timing, network. And because it hooks render, leaving it enabled distorts the very timings you might be measuring.

### Xcode Instruments (and Android Studio Profiler / Perfetto)

**What it is.** The native-side profilers. Instruments (iOS) and Android Studio's profiler / Perfetto / the GPU rendering tools (Android) trace the *UI thread and native runtime*: CPU time, allocations, frame timing, layout and draw passes, and real native call stacks.

**How a staff engineer actually uses it.** This is where you go when the JS profiler says everything is fine but the app still misses frames — because the cost is on the native side. You capture a trace during the stutter and look for frames that blow the ~16ms budget, then read *what* consumed them: an oversized image decoding synchronously, a shadow being rasterized, a native view tree too deep to lay out in budget. On rung 7 (Reanimated), this is the only instrument that can prove an animation is actually running on the UI thread and holding 60fps under JS load, because that smoothness is a property of a thread the JS tools can't see.

**Power move.** Run a UI-thread trace *while artificially loading the JS thread* (a deliberate busy loop). If the animation stays smooth in the native trace while JS is pegged, you have proven your worklets are truly off-thread — the exact evidence rung 7 asks for, and something no JS tool can give you.

**Blind spot.** These tools are largely blind to your JavaScript's *meaning*. They show you native stacks and time, but they won't tell you that the expensive re-render originated from a bad React dependency array. And they are strictly per-platform: an Instruments trace tells you nothing about the Android build.

### Sentry (production crash + error + performance reporting)

**What it is.** A production observability service that captures JS errors, native crashes, and performance traces from real devices and — critically — *symbolicates* them against uploaded source maps (for JS) and dSYMs / mapping files (for native), turning an unreadable minified or native stack into a real one.

**How a staff engineer actually uses it.** As the primary sensor for everything you cannot reproduce, which in mobile is *most* things — a specific OS version, a device with an odd locale, a network that fails halfway. You triage by *release*, watching a new build's crash-free-session rate against the previous one, and you use the tags (OS, device, app version, JS bundle id) to find the shared condition behind a cluster. This is the backbone of rung 9's production observability.

**Power move.** Wire source-map and dSYM upload into the build pipeline itself and *verify it on the very first production build* — before any crash — so that when the first real crash lands, it arrives already readable. The staff principle: the incident is not the time to discover your symbolication was never configured.

**Blind spot.** It reports what was instrumented and what got captured. A silent hang that never throws, a wrong-but-not-crashing calculation, or a crash so early the SDK hasn't initialized will simply not appear. Absence of reports is not evidence of health.

### Metro bundler

**What it is.** React Native's JavaScript bundler and dev server — it resolves your module graph, transforms JSX/TypeScript, serves the bundle to the device, and drives fast refresh.

**How a staff engineer actually uses it.** You *read the Metro console* as a first-class signal. A startup red screen, a "module not found," or a mysteriously stale behavior after a dependency change is usually a Metro resolution or cache story, not an app-logic story. Staff engineers reach for a clean rebuild / cache reset early when symptoms smell like "the code I'm running isn't the code I edited," rather than debugging phantom logic.

**Power move.** When behavior contradicts the source, suspect a stale bundle *before* you suspect your logic — clearing Metro's cache and doing a clean start resolves a whole category of "impossible" bugs that are really the device running yesterday's bundle.

**Blind spot.** Metro is a build-time actor. Once the bundle is on the device and running, Metro has nothing to say about runtime behavior, performance, or crashes.

---

## Choosing under pressure

**"A screen scrolls/animates janky."** Decide the thread first. If it's a *list* scrolling, start in the React DevTools Profiler — the cause is almost always wasted re-renders (rung 5). If it's a *gesture-driven animation*, go straight to a native trace (Instruments / Android profiler), because the question is whether the animation is on the UI thread at all (rung 7). Do not open the JS debugger for either — smoothness is not a breakpoint problem.

**"White/blank screen on launch."** This is below JS. Read the native log (`adb logcat` on Android, the device console / Instruments on iOS) and the Metro console *before* touching your components. A blank launch usually means a native crash or a bundle that never loaded — your JS `console.log`s never ran, so looking for them is a trap.

**"It's broken for some users and I can't reproduce it."** Sentry, filtered by release and grouped by tag. You are hunting for the shared condition (an OS version, a locale, a device class), not staring at your own working simulator. Reproduction comes *after* the field data tells you the condition to reproduce.

**"State is wrong / the UI shows stale data."** React Native DevTools plus the React DevTools Profiler. Pause on the transition, inspect whether the wrong value is in the source of truth (a cache/state problem) or only in what rendered (a render/memo problem). This is a JS-thread question and belongs to the JS-thread tools.

---

## Setup that pays rent

The staff move is that the instrument is already installed and verified *before* the incident. Configure these when the app is calm:

- **Source-map + dSYM / mapping upload in the release pipeline, verified on the first prod build.** This is the single highest-leverage setup item. Symbolication you add *after* the first unreadable crash means that crash is lost. Confirm a deliberately-triggered test error arrives in Sentry fully symbolicated before you ship (rung 9).
- **Release health and app-version tagging in your crash reporter.** Tag every event with app version, native binary version, JS bundle id, OS, and device so that when a spike appears you can immediately answer "which release, which platform, which JS bundle." Owning that mapping is a rung-10 responsibility (what native binary is in the wild, what JS are those users running).
- **Structured logging with breadcrumbs, on both platforms.** Consistent, structured logs that flow into breadcrumbs turn a bare crash into a story of the last actions before it. Ad-hoc `console.log` does not survive to production.
- **A profiling build profile you can hand a device.** Keep a build configuration that runs Hermes and is release-like but debuggable, so you can attach real profilers to something representative rather than only ever measuring the dev bundle (whose timing lies).
- **`why-did-you-render` wired but off by default.** Have it available behind a dev flag so that when a re-render mystery appears you enable it in seconds, rather than adding instrumentation mid-fire.
- **Device coverage that matches your crash tags.** Keep at least one low-end Android device and one older iOS device in the loop; a huge fraction of "prod-only" jank and layout bugs are simply the classes of hardware your dev machine's simulator never represents.

---

## See also

- [Debugging playbook](./debug.md) — how to *use* this panel when something is on fire
- [Concepts ladder](./concepts.md) — the conceptual rungs these tools serve
- [Dictionary](./dictionary.md) — every term used above, defined
- [Sentry](../sentry/_index.md) — the crash/error reporting service in depth
- [Profiling & benchmarking](../profiling-benchmarking/_index.md) — the general discipline behind these traces
- [Mobile release & app store](../mobile-release-and-app-store/_index.md) — the pipeline the build tooling feeds
