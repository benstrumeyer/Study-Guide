# The Runtime Underneath — Hermes, Bridgeless, and a New Performance Model

> Every performance instinct you have was trained on an engine React Native stopped shipping years ago. This lesson replaces the engine and the instincts.

**Tier:** Novice · **Lesson handle:** can-reason-about-startup-time-and-frame-drops-using-the-2026-runtime-model-rather-than-2018-bridge-heuristics

---

## Intuition

Picture two ways of running a play.

In 2019, JavaScriptCore was a touring theater company that shows up at the venue (your app launching) with a script and no rehearsal. The actors read the script cold, parsing and interpreting lines as they go, warming up their timing during the first few scenes. The audience (your user) sits through a slightly stumbling opening act while the cast finds its rhythm. That's a JIT (just-in-time) engine: it compiles and optimizes *while the show is running*.

Hermes is a resident company that rehearses the entire play at the print shop, before the truck even leaves — during your build step. By the time the curtain goes up on the user's phone, the actors already know every line, every blocking cue, every light change. There's no warm-up act. The show starts at full speed in scene one. That's ahead-of-time (AOT) bytecode compilation: the expensive work of turning JavaScript into something a machine executes happens once, on your CI server, not every single time a user opens the app on a mid-range Android phone in a subway.

Now picture the backstage crew. In 2018, every scene change required a runner to physically carry a note across a set boundary — from the JS world to the Native world — get a reply written back, and carry it back. That runner was the bridge: a **serialized, asynchronous, batched JSON message queue**. Every native call — "start this animation," "measure this view," "vibrate the phone" — got wrapped as a JSON message, pushed onto a queue, and flushed across that boundary in batches at the end of a frame. It worked, but it was one runner for the whole production, and if you sent him back and forth too many times per scene, the show visibly stuttered.

In 2026, there's no runner and no note-passing at all. JSI (the JavaScript Interface) gave JavaScript and native code a **shared memory space** — they're standing on the same stage, holding the same props, calling each other's functions directly and synchronously when needed, no queue, no serialization, no runner. Bridgeless mode is what happens when the production removes the runner's job description entirely, because nobody uses it anymore.

Your 2018-tuned instincts — "the bridge is the bottleneck, minimize round trips, batch your native calls" — were true stagecraft advice for a show that no longer has a runner. In 2026 that advice is a stagehand superstition left over from a role that was eliminated.

## What's actually happening

### Where you left off: JavaScriptCore, June 2019

When you shipped Hera OnSite, React Native's default JS engine was JavaScriptCore (JSC) — Apple's general-purpose JS engine, the same one that powers Safari. It's a solid, general-purpose JIT engine, but "general-purpose" is the key phrase: it was designed to run arbitrary web pages fast on a device that's usually plugged in or has a big battery, not to launch a small, predictable app bundle as fast as possible on a mid-range Android phone with a cold cache.

Hermes — a JS engine Meta built specifically for React Native — was announced at Chain React in **July 2019**, roughly one month after your last day at DWM. You left before it existed as an option. Every mental model you have about React Native startup and runtime performance was formed entirely on JSC.

### What Hermes actually changed

Hermes is not "JSC but faster" — it's a different architecture aimed at a different problem: mobile-first startup and memory, not general web-page throughput.

**Ahead-of-time (AOT) bytecode compilation.** With JSC, your JS bundle is source text (or source-adjacent) that gets parsed and JIT-compiled *on the device, at app launch*, every single time the app cold-starts. With Hermes, the JS bundle is compiled to Hermes bytecode *during your build*, on your machine or CI runner. The phone never parses JavaScript source at startup — it loads pre-compiled bytecode directly. This is the single biggest lever behind Hermes' headline win: dramatically improved Time To Interactive (TTI), especially on lower-end Android devices where on-device parsing used to be brutally slow.

**The Hades garbage collector.** Hermes' original collector (GenGC) already beat JSC on memory, but the collector that matters for your performance model is Hades — a mostly-concurrent, generational garbage collector. "Generational" means it separates short-lived objects (which get created and discarded constantly — think render-cycle temporaries) from long-lived ones, and collects the short-lived generation cheaply and often. "Mostly-concurrent" means the bulk of collection work happens on a background thread while your JS keeps running, with only brief stop-the-world pauses for things like root marking. The practical result, per Meta's own numbers: p99.9 GC pauses dropped roughly 34x compared to the previous collector on 64-bit devices. That's the difference between an animation that hitches when a garbage collection kicks in mid-frame, and one that doesn't.

**Memory footprint.** Bytecode is smaller and more compact than parsed JS ASTs sitting in memory, and Hermes was tuned from day one for devices with far less RAM than a typical MacBook. Lower baseline memory use is part of why Hermes apps also tend to have fewer background-kill evictions on constrained Android devices.

**Timeline — verify this shape, not the exact wording, if you're citing it live:** Hermes became the *default* engine for new React Native projects starting with **React Native 0.70** (released 2022). JavaScriptCore didn't disappear immediately — it stuck around as an option — but the New Architecture (JSI-based, which the rest of this lesson gets to) doesn't run on JSC. As of **React Native 0.81**, the built-in bundling of JSC was removed entirely; if you need it, it's now a separate community-maintained package. In practice, by 2026, "which JS engine does this app use" is barely a decision anymore — Hermes is the only real answer for a New Architecture app, and the New Architecture is the only architecture React Native ships.

**Hermes V1.** Most recently, **React Native 0.84** (released February 2026) made **Hermes V1** the default engine, after an experimental opt-in starting in 0.82. Hermes V1 is a rewritten compiler and bytecode format with a further-improved JIT — the specifics of exactly what's rewritten are still settling as of this writing, so speak to it qualitatively ("a newer compiler generation with measurably better execution speed") rather than reciting internals you haven't verified firsthand. If Hermes came up on the day of your FIXD interview, the correct, honest thing to say is: "Hermes has been default since 0.70, and I know it just went through another major revision — Hermes V1 — in early 2026. I haven't dug into V1's internals yet." That's a senior answer. Guessing at V1's internals is not.

### Bridgeless: removing the runner, not just speeding him up

This is the part your 2018 instincts get most wrong, so slow down here.

**What the bridge actually was.** In the architecture you shipped Hera OnSite on, JS and native lived in two separate worlds that could only talk by exchanging serialized, batched, asynchronous JSON messages across a queue. Every `NativeModules.SomeModule.doThing()` call, every layout measurement, every event from a native view back to JS — all of it got JSON-stringified, pushed onto a queue, and flushed in batches, once per frame at best. This is why "batch your native calls" and "minimize bridge traffic" were real, correct performance advice in 2018: the queue itself, and the serialization cost of turning every call into JSON and back, was a genuine bottleneck. [React Native L03](./L03-why-the-bridge-died.md) territory — cross-link it rather than re-deriving JSI here, but the short version for this lesson: JSI replaced the bridge with a **C++ interface that lets JS and native code hold direct references to each other's objects and call each other's functions**, synchronously when needed, no serialization, no queue.

**What "bridgeless" adds on top of JSI.** JSI alone (introduced with the New Architecture rollout) let *your app's own JS-to-native calls* skip the queue. But for years, React Native still kept the legacy bridge object alive underneath, as a compatibility shim, because a huge amount of the ecosystem — third-party native modules that hadn't migrated to TurboModules — still expected it to exist. **Bridgeless mode** is the step where that legacy bridge object itself is torn out of the runtime. Verified timeline: bridgeless arrived as an experimental opt-in in **0.73**, became the default *when the New Architecture was enabled* in **0.74** (April 22, 2024) — but since the New Architecture was itself still opt-in then, a stock app was **still on the bridge** — and only became the real-world default in **0.76** (October 23, 2024), the release that made the New Architecture the default and declared it production-ready. As of **0.82** (October 8, 2025) it is the *only* mode: the opt-out flags are ignored. Be precise about that last step, because it's an easy thing to get corrected on: 0.82 **disabled** the legacy path, it did not delete it — the release post explicitly says no Legacy Architecture APIs were removed in 0.82 and that removal would only *begin* in the next version. A further wrinkle worth knowing about, though you should verify the exact version before citing it in an interview: for a stretch of releases there was still a bridge *interoperability layer* available for modules that hadn't migrated, and that interop layer itself has since been slated for removal in later 0.8x releases — check the current release notes rather than assuming it's still there.

**Why this actually matters, mechanically.** With no bridge object, there's no JSON serialization step, no queue to flush, no batching boundary to think about at all for calls that go through JSI. Native module calls in a modern TurboModule can be synchronous, can pass rich typed data (not JSON strings), and can be made directly from any thread without waiting for a batched flush.

### Rewriting your 2018 perf heuristics

Here's the reframe, stated as directly as possible: **the bridge was the bottleneck in 2018 because there was a literal serialization-and-queue tax on every native call. In a bridgeless 2026 app, that tax doesn't exist, so "reduce bridge traffic" isn't advice anymore — there's no bridge to reduce traffic on.** That doesn't mean performance stopped mattering. It means the bottlenecks moved. The new places performance actually gets lost:

- **JS thread work on the render/commit path** — expensive computation, unmemoized re-renders, and heavy work inside render functions still block the JS thread exactly like they always did; this was never a bridge problem and still isn't one.
- **List virtualization and re-render cost** at scale — this is a real, current concern, and it's covered properly in [React Native L05](../../react-native/lessons/L05-lists-and-rendering-performance.md) rather than here.
- **Startup cost that isn't bridge-related at all**: bundle size, the amount of JS that must be parsed/executed at boot even with Hermes' AOT bytecode advantage, and how much native module initialization happens synchronously before first paint.
- **Layout and measurement work on Fabric**, the new rendering system, which has its own performance characteristics distinct from the old bridge-based UIManager — see this guide's own [L03](./L03-why-the-bridge-died.md) and the general [React Native ladder](../../react-native/_index.md) for where Fabric specifically is covered.
- **GC pauses**, which Hades genuinely improved but didn't eliminate — heavy allocation churn on the JS thread can still cause hitches, just far less often and far more briefly than under GenGC.

## The workflow (copy this)

You can't profile a runtime you can't see. Here's how to actually observe the difference between what you used to reason about and what's true now, on your own machine, without fabricating anything.

1. **Confirm which engine and mode a project is running.** In a modern RN app, check `android/app/build.gradle` (Android) or the Podfile/`Info.plist` (iOS) for Hermes flags, and check the New Architecture flag (`newArchEnabled` in `gradle.properties`, or `RCT_NEW_ARCH_ENABLED` on iOS). By default in any recently-scaffolded project, both should be on — verify against the actual project rather than assuming.
2. **Look at a Hermes bytecode bundle vs. a plain JS bundle.** Run your Metro build with Hermes enabled and inspect the output artifact — it's compiled bytecode, not readable JS source. This is the physical evidence of "compilation happened at build time, not at launch."
3. **Use Flipper or the React Native DevTools' performance/profiler surface (whatever your project has wired up) to capture a cold-start trace.** Look specifically for whether there's a visible "parse/compile JS" phase before your first render — on a Hermes + bridgeless app there shouldn't be one worth mentioning; the time goes almost straight to executing already-compiled bytecode and mounting the tree.
4. **Deliberately try to find "bridge traffic" in a current-architecture app and fail to find it.** Search the codebase and the profiler output for anything resembling the old `MessageQueue` or batched bridge calls. In a bridgeless app there is nothing there — that absence is the point, and seeing it with your own eyes is worth more than reading about it.

## Produce the artifact

Write a short, honest two-column table titled **"My 2018 perf heuristics vs. what's actually true in 2026"** — six to eight rows, each with a one-line justification. This is something you can write today, from this lesson plus your own memory of what you actually did at DWM, with no code required. Suggested rows to seed it (write your own justification for each in your own words, don't copy the table below verbatim — the goal is that you can defend it live in an interview):

| 2018 heuristic (what I believed at DWM) | What's actually true in 2026 |
|---|---|
| "Minimize the number of native calls per frame — the bridge batches them and too many round trips cause jank." | There is no bridge to batch calls on. JSI calls are direct function calls; the round-trip cost this heuristic was protecting against no longer exists in that form. |
| "Avoid passing large payloads across the bridge — JSON serialization is expensive." | JSI can share memory and pass typed data without JSON serialization at all. Payload size still matters for other reasons (memory, copy cost), but not because of JSON. |
| "App startup is slow because JS has to be parsed on the device." | Hermes compiles to bytecode ahead of time, at build; the device loads bytecode, it doesn't parse source JS at launch. |
| "GC pauses are an unavoidable cost of a garbage-collected runtime; not much to do about it." | Hades' mostly-concurrent generational collector cut p99.9 pause times by roughly 34x versus the old collector; GC-caused jank is far rarer, though not eliminated. |
| "Native modules should be written to minimize the number of bridge messages, even at the cost of a messier API." | TurboModules under JSI can be called synchronously and directly; that specific tradeoff (API cleanliness vs. call count) mostly stopped mattering. |
| "If the app feels slow, profile the bridge first." | The bridge doesn't exist to profile in a bridgeless app. Profile the JS thread's render/commit work, list virtualization, and startup bundle size instead. |

Keep this artifact — it's a legitimate interview prop. If a FIXD engineer asks "how has React Native's performance model changed since you last shipped," you read straight off a table you wrote yourself, with your own justifications, instead of freestyling under pressure.

## Pitfalls

- **Don't say "the bridge is gone so performance doesn't matter anymore."** It's the opposite: removing the fixed serialization tax exposed the *real* bottlenecks (render cost, list virtualization, bundle size) that used to be masked or dwarfed by bridge overhead. Performance work got harder to reason about with old mental models, not less important.
- **Don't cite Hermes V1's internals with specifics you haven't verified.** It's brand-new as of this lesson's writing (0.84, February 2026). Say what's confirmed — it's the default now, it's a compiler/bytecode rewrite, it targets execution speed — and stop there rather than inventing benchmark numbers or API names.
- **Don't conflate JSI and bridgeless.** JSI is the mechanism (direct calls, shared memory, no serialization). Bridgeless is the state where the legacy bridge *object* has been physically removed from the runtime as a compatibility shim. JSI shipped first and coexisted with the bridge object for years before bridgeless removed it. If asked, be able to state both timelines separately rather than treating them as one event.
- **Don't assume JavaScriptCore is simply "unavailable now."** It's not banned — it's been carved out into a separate community-maintained package, and it fundamentally cannot run the New Architecture (JSI depends on Hermes-specific capabilities). If someone asks "can I still use JSC," the honest answer is "as a legacy fallback via a community package, but not on the New Architecture, which is now the only architecture."
- **Don't reach for this lesson's material to explain list-rendering jank.** That's a real, separate topic with its own causes (key stability, virtualization windows, `getItemLayout`, etc.) — that's [React Native L05](../../react-native/lessons/L05-lists-and-rendering-performance.md), not this lesson.

> **Common misconception:** "Hermes is just a faster JIT, like a V8 tune-up." No — Hermes' biggest win over JSC isn't JIT speed at all, it's that it mostly *skips* the on-device compile step your old engine needed at every cold start, because compilation already happened ahead of time during your build. The GC and memory model are the other half of the story; JIT throughput is almost beside the point for why Hermes feels faster on a mid-range Android phone.

## Terms used

- **JavaScriptCore (JSC)** — Apple's general-purpose JS engine (also powers Safari); React Native's default engine through 2018–2019, still available today only as a separate community package, incompatible with the New Architecture.
- **Hermes** — Meta's JS engine purpose-built for React Native, announced July 2019, default since RN 0.70. Compiles JS to bytecode ahead-of-time at build, not at runtime.
- **AOT (ahead-of-time) compilation** — Compiling source to executable bytecode during the build step, so the device loads ready-to-run bytecode instead of parsing source JS at launch.
- **JIT (just-in-time) compilation** — Compiling/optimizing code while it runs, which is what JSC does and what causes a "warm-up" cost at launch that AOT avoids.
- **Hades** — Hermes' mostly-concurrent, generational garbage collector; dramatically reduced GC pause times versus its predecessor (GenGC).
- **The bridge** — React Native's pre-2019 mechanism for JS↔native communication: a serialized, batched, asynchronous JSON message queue. Fully removed from the runtime in bridgeless mode.
- **JSI (JavaScript Interface)** — The C++ layer that replaced the bridge's messaging model, allowing JS and native code to hold direct references and call each other's functions without serialization. Foundational to the New Architecture; covered in depth in [React Native L03](./L03-why-the-bridge-died.md).
- **Bridgeless mode** — The state where the legacy bridge object itself is removed from the runtime (not just bypassed by JSI for new calls). Default under the New Architecture since 0.74, and the real-world default since 0.76 when the New Architecture itself went default; the only mode since 0.82.
- **TurboModules** — The New Architecture's replacement for old-style native modules, built on JSI, supporting typed, synchronous, direct calls. Covered in [L07](./L07-owning-the-sdk-turbomodules-and-codegen.md) of this guide.
- **TTI (Time To Interactive)** — A startup metric: how long from process launch until the app is actually usable. Hermes' AOT compilation is the primary lever behind TTI improvements versus JSC.

## Going deeper

- [React Native L03](./L03-why-the-bridge-died.md) — the full JSI/Fabric/TurboModules/Codegen story; this lesson deliberately doesn't re-teach that mechanism, only the runtime/performance consequences of it.
- [React Native L05](../../react-native/lessons/L05-lists-and-rendering-performance.md) — where actual 2026 rendering and list-perf bottlenecks live now that the bridge tax is gone.
- [L03 of this guide](./L03-why-the-bridge-died.md) — this guide's own bridge-death lesson, if you haven't done it yet; read it before this one if the JSI mechanics feel unfamiliar.
- The official Hermes blog post "Toward Hermes being the Default" (reactnative.dev, 2021) and the React Native 0.84 release notes (reactnative.dev/blog/2026/02/11/react-native-0.84) — both are worth reading firsthand before an interview if this topic comes up; don't rely on secondhand paraphrase (including this lesson's) for anything you'd state as fact under questioning.

## Check yourself

<details>
<summary>What was actually wrong with JavaScriptCore for React Native's purposes — and what specifically did Hermes change to fix it?</summary>

JSC is a general-purpose JIT engine: it parses and compiles JS on-device, at every cold start, warming up as it runs. That's fine for a browser tab that stays open a while, but costly for a mobile app that gets killed and relaunched constantly. Hermes compiles to bytecode ahead-of-time during the build, so the device loads ready-to-execute bytecode instead of parsing source at launch — the primary driver of Hermes' TTI improvement. Its Hades garbage collector is a separate, additional win: a mostly-concurrent generational collector that cut p99.9 GC pause times roughly 34x versus the previous collector.
</details>

<details>
<summary>Is "bridgeless" just a rebrand of JSI, or a distinct architectural change? What's the actual difference?</summary>

Distinct, sequential changes. JSI (part of the New Architecture) let JS-to-native calls skip the old serialized queue by giving JS and native shared memory and direct function references — but for years the legacy bridge *object* stayed alive underneath as a compatibility shim for modules that hadn't migrated to TurboModules. Bridgeless mode is the later step where that shim object is physically removed from the runtime. JSI made the bridge optional for new code; bridgeless made it absent, period.
</details>

<details>
<summary>Your 2018 debugging instinct says "this feature feels janky, let me check the bridge." What's wrong with that instinct in a 2026 bridgeless app, and what should you check instead?</summary>

There's no bridge to check — it's been physically removed, so there's nothing there to be the bottleneck. The instinct isn't just outdated, it's not applicable at all. What to check instead: JS-thread render/commit cost (unmemoized re-renders, heavy work in render functions), list virtualization behavior at scale, startup bundle size and native module init cost, and Fabric layout/measurement work — none of which are bridge-related and all of which are the actual places 2026 performance problems live.
</details>

## TL;DR

You left React Native in June 2019, one month before Hermes even existed — every performance instinct you have was trained on JavaScriptCore, a general-purpose JIT engine that parsed and compiled JS on-device at every cold start. Hermes (default since 0.70, now on "V1" as of 0.84 in February 2026) compiles to bytecode ahead-of-time at build instead, and its Hades garbage collector cut GC pause times roughly 34x. Separately, the bridge — the serialized, batched JSON message queue you actually debugged against at DWM — is now completely gone: JSI replaced its mechanism with direct shared-memory calls, and bridgeless mode (default under New Arch since 0.74, the real-world default since 0.76, the only mode since 0.82) removed the legacy bridge object itself. Your 2018 heuristics ("minimize bridge traffic," "batch native calls") aren't wrong so much as they're describing a bottleneck that was physically removed from the runtime — the real 2026 bottlenecks moved to JS-thread render cost, list virtualization, startup bundle size, and Fabric layout work, none of which existed as separate concerns in your mental model because the bridge used to dwarf them.
