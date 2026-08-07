# React Native — Cross-Platform Mobile: Debugging at Staff Level

> A playbook for a runtime that fails in two threads, two operating systems, and two build layers — how to localize the fault fast, corner the classic nightmares, and know when to stop root-causing and stabilize.

Web debugging assumes one runtime you can inspect. React Native breaks that assumption three ways at once. Your bug lives on the JS thread *or* the UI thread, on iOS *or* Android *or* both, and in your JavaScript *or* the native layer beneath it — and the naive instinct is to debug all of that as if it were one thing. It isn't. Staff-level debugging here is mostly the discipline of *locating which boundary the fault sits on before spending a single minute inside it*. Get the boundary wrong and every subsequent move is wasted: you will read a healthy JS flamechart while the UI thread burns, or hunt a "React bug" that is really a native crash your JS logs never reached.

---

## How this layer fails

The characteristic failure modes of React Native are not generic app bugs — they are artifacts of the platform's specific seams:

- **Thread-boundary jank.** The screen stutters not because any code is slow but because the *wrong thread* is doing the work — an animation driven from the JS thread that a data fetch then blocks, or an image decoding synchronously on the UI thread. The symptom (dropped frames) is on one thread; the cause is on the other.
- **Bridge / boundary-cost failures.** High-frequency communication across the JS↔native boundary — chatty native-module calls, per-frame updates routed through JS — produces death by a thousand crossings. On the legacy bridge this was serialization cost; even with JSI/TurboModules, a badly placed boundary still shows up as latency that no single function explains.
- **Platform-divergence bugs.** It works perfectly on iOS and is broken on Android (or vice versa) because a permission flow, keyboard behavior, back gesture, or default style differs by OS. The bug is real but *only exists on one branch of `Platform.select`*.
- **Native crashes below the JS floor.** The app dies with no JS error because the crash happened in native code — a null in a native module, a missing native dependency, a bad main-thread call. Your `console.log` never ran; the JS debugger has nothing to attach to.
- **Worklet-context violations.** Code meant to run in a Reanimated worklet closes over mutable JS state or calls an unavailable API, failing in ways that don't look like ordinary exceptions because they happen in the restricted UI-thread runtime (rung 7).
- **List virtualization pathologies.** Blank cells while scrolling fast, jumpy scroll position, or memory blowups — all from virtualization assumptions (unstable keys, unknown item heights, heavy items) rather than from any single broken line (rung 5).
- **Build-layer lies.** The code you're running isn't the code you edited: a stale Metro bundle, a cached transform, or an OTA update that shipped a JS bundle mismatched to the native binary in the field.
- **New Architecture interop faults.** A third-party library that hasn't adopted Fabric/TurboModules misbehaves under the new architecture in ways that present as inexplicable rendering or module errors (rung 8).

---

## The triage sequence — the first fifteen minutes

The order is not arbitrary. Each step is cheaper than the next and eliminates a whole class of cause, so doing them out of order means paying for expensive investigation of a cheap problem.

1. **Establish which thread and which platform, first — before any deep tool.** Ask two questions: does it happen on both iOS and Android, and is the symptom about *smoothness* (UI thread) or *correctness/logic* (usually JS thread)? A both-platforms logic bug and an Android-only jank bug are different investigations; you must not start tooling until you know which one you have. This single classification saves more time than any profiler.
2. **Rule out the build layer.** Before you believe the runtime, confirm you are running the code you think you are. A clean Metro start / cache reset costs a minute and eliminates the "impossible" bugs that are really a stale bundle. In production, confirm which JS bundle the affected users are actually running versus which native binary — an OTA mismatch masquerades as a code bug.
3. **Read the right log for the layer.** If it's a crash or blank screen, read the *native* log (`adb logcat` on Android, the device console / Instruments on iOS) — because a native crash produces no JS error and your JS logs never ran. If it's a logic bug, go to the JS console and React Native DevTools. Reading the wrong log first is the most common wasted first move.
4. **Reproduce with a lever you control.** Find the smallest reliable trigger, then make it *worse on purpose* — a bigger list, a slower network, an artificially busy JS thread. Amplifying the symptom both confirms your hypothesis about the layer and makes the eventual measurement legible.
5. **Only now, open the deep instrument for that layer** — the React DevTools Profiler for re-render jank, a native trace for animation/frame jank, Sentry for field-only crashes. By this point you know which one, and you are measuring rather than guessing.

---

## Localizing the fault — cutting the search space in half

The whole game is bisection, but the axes you bisect on are React-Native-specific:

- **Bisect by thread.** Deliberately load the JS thread (a busy loop) and watch whether the symptom changes. If jank *worsens when JS is busy*, the work is on the JS thread; if it stays smooth, the work is off-thread (native/worklet). One experiment halves the search space between two runtimes.
- **Bisect by platform.** Run both OSes side by side. A bug on exactly one is a platform-divergence bug and immediately narrows the search to `Platform`-specific code, native config, or an OS behavior — you can ignore all shared logic. A bug on both points at your cross-platform JS or a library common to both.
- **Bisect by layer with the native log.** Presence or absence of a JS error is itself a bisection: a native crash with no JS error puts you below the JS floor and eliminates your entire component tree as the direct cause.
- **Bisect the component tree by subtraction.** For render/layout bugs, comment out or stub half the subtree and see if the symptom survives. Virtualized-list bugs especially yield to this: replace the item component with a trivial fixed box; if jank vanishes, the cost is in the item, not the list.
- **Bisect by build.** For "it broke and I didn't change anything," bisect across releases/bundles. Because OTA lets JS and native version independently, isolate whether the regression rode in on a JS bundle or a native binary — they have different fixes and different blast radii.
- **Bisect the boundary.** For suspected bridge/native-module cost, remove the crossing (mock the native call, batch it, or move it off the hot path) and measure. If latency collapses, the boundary was the cost.

---

## The hard bugs

**The it's-smooth-on-my-machine animation drop (heisenbug across threads).** A gesture animation is buttery in dev and janky for users. The trap is that the JS profiler shows nothing wrong. A staff engineer corners it by *reproducing the load condition*, not the animation: run a native UI-thread trace while artificially pegging the JS thread. Either the animation stays smooth (proving the worklet is truly off-thread and the jank is elsewhere) or it drops (proving animation work is leaking onto the JS thread and must be moved into a worklet, rung 7). The bug hides until you recreate the busy-JS reality of a real device doing real work.

**The production-only native crash you can't reproduce.** Crash-free rate dips after a release; it never happens on your devices. You corner it in Sentry, not the simulator: group the crashes by tag and find the shared condition — one OS version, one locale, one low-end device class. The native stack, *if you set up symbolication in advance*, names the frame. The nightmare version is when symbolication wasn't configured and the stack is unreadable — which is why the fix is upstream, in setup, not in debugging.

**The stale-bundle phantom (build-layer heisenbug).** Behavior contradicts the source; edits seem to have no effect or the reverse effect. Engineers burn hours debugging logic that is provably correct. The staff reflex is to *distrust the bundle before the logic*: clean Metro cache, rebuild, confirm the running bundle is current. In production the same bug wears an OTA mask — users on a JS bundle mismatched to their native binary — and is cornered by comparing bundle id to binary version in your crash tags.

**The virtualized-list re-render storm.** A `FlatList` scrolls fine at ten items and dies at ten thousand, or shows blank cells on fast flings. The cause is almost never a slow function; it's structural — unstable `keyExtractor`, inline closures/objects defeating `React.memo`, or unknown item heights forcing constant layout estimation. Corner it with the React DevTools Profiler (record one fling, look for items re-rendering whose data didn't change) and confirm the referential culprit with `why-did-you-render`. The fix is stable keys, memoized items, and known layout — not micro-optimizing the render body (rung 5).

**The worklet that fails silently (New Architecture / restricted-context bug).** A Reanimated worklet or a new-architecture native interaction misbehaves without a normal exception because it runs in a restricted runtime that can't close over mutable JS state or call arbitrary APIs. A staff engineer corners it by *shrinking the worklet to the minimum* that reproduces, checking every value it captures for whether it legally crosses into the UI-thread context, and consulting whether the third-party library in play has actually adopted the new architecture (rung 8). The bug is a boundary-contract violation, not a logic error.

---

## False trails

These are the symptoms that reliably send people at the wrong cause — know them cold:

- **"The JS profiler is clean, so performance is fine."** False when the symptom is *smoothness*. A clean JS flamechart during animation jank means the cost is on the UI thread, which that tool can't see. The clean profile is not exoneration — it's a redirect to the native trace.
- **"There's no JS error, so my code is fine."** A native crash produces no JS error. Absence of a red screen points people *away* from the real (native) cause. Read the native log before concluding the JS is innocent.
- **"It works in dev, so it'll work in prod."** Dev runs a different bundle, sometimes a different JS engine host, with dev-only checks and different timing. "Works in dev" predicts almost nothing about Hermes-on-device release behavior. Test against a release-like Hermes build before trusting it.
- **"It's broken on Android, so it's an Android bug."** Often it's *your* code making an iOS-shaped assumption (a style default, a permission timing, a keyboard behavior). The platform difference is real; the fault is usually in your cross-platform handling, not the OS.
- **"Memoization is there, so re-renders are handled."** A `React.memo` fed a fresh inline object every render does nothing. The presence of memo code lulls people into ruling out re-renders — which is exactly where the list jank lives. Verify with the profiler; don't trust the code's intent.
- **"The crash spiked, so my last commit caused it."** With OTA and staged rollouts, a spike can come from a JS bundle *or* a native binary rolling out on its own schedule, or from a device population that only just updated their OS. Correlate to the actual release axis before blaming your diff.

---

## When to stop debugging

Root-causing is a luxury that a live incident does not always afford. The staff judgment is knowing when to switch from *understand it* to *stop the bleeding* — and how to do that without destroying the evidence you'll need afterward.

**Mitigate/rollback first when:** users are actively crashing or blocked and you have a faster path to safety than to understanding. The fastest lever in React Native is often the *OTA JS rollback* — reverting the JS bundle to the last-known-good without a store review cycle — which is precisely why rung 10 insists you know your safe update path *before* you need it. If the regression is in the native binary, a staged rollout can be halted so the blast radius stops growing while you investigate. In both cases you stabilize the population first and root-cause on your own clock.

**But preserve evidence while you stabilize.** The failure mode is rolling back and losing all ability to diagnose. Before you revert: note the exact bundle id and binary version that were failing, capture the Sentry issue and its tag distribution (which OS/device/locale), and export or screenshot any trace you already have. Because your crash reporter tags every event by release, a rollback doesn't erase history — the failing release's events remain queryable — but only if you recorded *which* release it was before you moved on. A staff engineer treats the rollback and the evidence-capture as a single move, never as "fix now, figure out later" with nothing written down.

**Stop root-causing entirely when** the cost of continued investigation exceeds the cost of the bug: an intermittent, low-severity issue on a tiny device population, already mitigated, where the next hour of debugging is worth less than the hour spent elsewhere. Log it, tag it, set a threshold that would reopen it, and move on. Knowing that line — and defending it — is itself the staff skill.

---

## See also

- [Tools](./tools.md) — the instrument panel these moves depend on
- [Concepts ladder](./concepts.md) — the conceptual rungs (thread model, lists, Reanimated, new architecture) referenced throughout
- [L05: lists and rendering performance](./lessons/L05-lists-and-rendering-performance.md) — the re-render-storm bug in depth
- [L09: debugging, profiling & production observability](./lessons/L09-debugging-profiling-and-production-observability.md) — the production side, fully worked
- [Sentry](../sentry/_index.md) — production crash and error reporting
- [Debugging](../debugging/_index.md) — the general debugging discipline behind these platform-specific moves
- [Profiling & benchmarking](../profiling-benchmarking/_index.md) — measuring rather than guessing
