# Why the Bridge Died — JSI, Fabric, TurboModules, and Codegen
> The thing Ben built Hera OnSite on top of got torn out and replaced. Here's exactly what was wrong with it, what replaced it, and why that story is an asset, not a liability.

**Tier:** Novice · **Lesson handle:** can-explain-to-a-cto-what-was-wrong-with-the-2018-bridge-and-what-jsi-replaced-it-with-without-reciting-marketing-copy

---

## Intuition

Picture the old bridge the way it actually felt from inside a 2018 React Native app: it's a hospital pneumatic tube system. You've seen them in old hospitals — a nurse writes a lab request on paper, rolls it into a canister, and shoots it through a network of tubes to the lab on another floor. The lab reads it, does the work, writes the result on another slip, canisters it, and shoots it back. It works. Nobody dies from it. But every single request — "what's this patient's heart rate," "please deliver this medication," "how tall is this exam table" — goes through the same tube, one canister at a time, in order, with a real physical delay on each leg of the trip.

Now imagine you're the nurse (JavaScript), and you need the exam table's height *right now*, mid-sentence, to finish a calculation. You can't. You write the request, send the canister, and you have to stop what you're doing and wait for the reply to come back through the tube before you can continue. If ten other requests are already queued in the tube — a med delivery, three lab results, a page for a doctor — yours waits behind all of them, in order, because there is exactly one tube.

That was React Native's original bridge, and Ben worked directly on top of it building Hera OnSite in 2018–2019. Every call from JavaScript to native code — "give me this device's location," "render this button," "tell me how wide this view measured out to be" — got serialized into a JSON string, dropped into a queue, shipped across a single asynchronous channel, deserialized on the other side, executed, and shipped back the same way. That's why a busy scroll view with native events firing 60 times a second could visibly stutter: touch events, layout measurements, and your actual business logic calls were all cramming through the same tube.

The New Architecture doesn't widen the tube. It removes it. In its place: a phone line that's just always open, where JavaScript and native code can call each other directly and get an answer back in the same breath — no canister, no queue, no waiting your turn. That's JSI. Everything else in this lesson — Fabric, TurboModules, Codegen — is what became buildable once that direct line existed.

---

## What's actually happening

### What Ben actually built on (name it precisely)

Hera OnSite shipped on React Native's original architecture: the bridge. It's worth being precise about what that means, because "the bridge was slow" is the kind of vague claim that makes an interviewer suspicious you're reciting a blog post rather than describing something you lived through. Concretely, the pre-2018 (and still-2019) architecture had:

- **One asynchronous, serialized channel** between the JS thread and native. Every cross-boundary call — a native module method, a UI update, a measured layout dimension — became a JSON message, batched with other pending messages, and shipped across the bridge on a fixed cadence (roughly matched to the frame loop, but not synchronized to it).
- **No synchronous native calls, ever.** If your JS code needed to know a view's current on-screen size, you couldn't just ask and get the number back on the same line — you had to send a request, yield, and consume the answer in a callback whenever the bridge got around to delivering it.
- **A separate shadow thread for layout.** The Yoga layout engine ran on its own thread, computed Flexbox results, and shipped a snapshot of the resulting tree across the bridge to actually mutate native views. Three threads (JS, shadow, native/UI) all coordinating through one serialized pipe.
- **Eager module initialization.** Every native module in your app registered itself with the bridge at startup, whether or not you ever called it. More native modules meant more start-up cost, paid on every launch, unconditionally.

None of this was a bug someone forgot to fix. It was the direct, load-bearing consequence of choosing JSON-over-a-queue as the boundary. You could tune it, batch it more cleverly, avoid triggering it in hot paths — and RN engineers spent years doing exactly that — but the ceiling was structural. This is the honest, specific version of "the bridge was slow," and it's the version that reads as lived experience instead of a blog post.

### JSI: the actual paradigm shift

JSI — the JavaScript Interface — is the one piece of this story that is a genuine architectural break, not a rename. It's a lightweight C++ layer sitting directly on top of the JS engine (Hermes today, though JSI itself is engine-agnostic) that lets native code hand JavaScript a real object reference instead of a serialized description of one. When JS holds a JSI `HostObject`, it is holding something the engine can call methods on directly, synchronously, in the same call frame — not a proxy that triggers a queued round trip.

That one change is what makes everything downstream possible:

- **Synchronous native calls.** A method can return an actual value to JS immediately, no `await`, no callback required, if the work itself is synchronous on the native side.
- **Shared ownership across the boundary.** Native objects can be referenced from JS by pointer rather than copied by serialization. This is what lets Fabric's C++ shadow tree be manipulated directly by the React reconciler instead of shipped across a queue on every layout pass.

This is the delta interviewers actually care about, and it's worth being able to say precisely: **the old bridge could only ever be asynchronous and serialized, structurally, no matter how you optimized it. JSI removes that structural constraint — it doesn't just make the old model faster.**

### Fabric: the renderer, rebuilt on the new boundary

Fabric is the replacement for the old `UIManager`-based renderer. Where the legacy renderer computed layout on a separate shadow thread and then shipped a batch of commands across the bridge to mutate native views, Fabric moves the shadow tree itself into a shared C++ core that both JS and native can touch through JSI. Practical consequences:

- Layout measurement (`measure`, `onLayout` internals) can be synchronous instead of callback-driven.
- The renderer is compatible with React's concurrent features (`useTransition`, `Suspense`) because work can be paused and resumed without a serialization lock forcing everything through one queue.
- Events can be dispatched to JS from any thread, not funneled through one bottleneck.

This one is a real rewrite, not a rename — the old UIManager model and the Fabric shadow-tree model are structurally different systems that happen to produce the same rendered output.

### TurboModules: same job, different plumbing, real constraints removed

A TurboModule is a native module, same conceptual job as the old `NativeModules` API Ben used at DWM — but built on JSI instead of the bridge. The concrete differences:

- **Lazy initialization.** A TurboModule is instantiated the first time JS actually asks for it, not eagerly at startup. This directly removes the "every module pays a startup tax whether used or not" problem from the old architecture.
- **A typed contract, enforced at build time.** You write a TypeScript (or Flow) spec describing the module's methods and signatures, and Codegen — not a human, not a runtime check — generates the platform glue from it.
- **Direct JSI binding.** The generated class implements a `jsi::HostObject`, so calls go straight through, no queue.

This one is worth naming as evolutionary in job, revolutionary in plumbing: the *shape* of "define a native module with methods JS can call" is the same idea Ben already knows from `NativeModules` in 2018. What's actually new is the typed contract and the synchronous, lazy, JSI-backed implementation underneath it.

### Codegen: the piece that makes the contract real

Codegen is the build step that turns a typed JS/TS spec file into the C++ base class, the Objective-C protocol, and the Kotlin/Java abstract class — for both platforms, from one source of truth. If the native implementation doesn't match what the spec says, the native build fails, not the app at runtime three weeks after a contractor changed a method signature and nobody noticed. This is the single biggest quality-of-life change relative to 2018, where a `NativeModules.SomeModule.someMethod()` typo was a runtime crash you found the hard way, often on someone else's device.

The deep hands-on TurboModule-authoring walkthrough — writing the spec file, implementing both platforms, wiring the package — already exists in [React Native L08](../../react-native/lessons/L08-native-modules-and-the-new-architecture.md). This lesson is not re-teaching that; it's building the *delta narrative*: what Ben lived through, precisely what broke, and precisely what replaced it.

### The interop layer, and why it's now gone — with real dates

During the multi-year migration, React Native shipped a **bridge interop layer**: a compatibility shim that let old-style modules, written against the legacy `NativeModules` API, keep functioning inside a New-Architecture app without being rewritten. This was the sane way to migrate a huge ecosystem incrementally — nobody expected every third-party library to update overnight.

That escape hatch has a real, dated end, and it is worth knowing precisely because it's recent enough to be a live talking point in mid-2026:

- **React Native 0.76** (October 2024) made the New Architecture the *default* for new projects, after years as an opt-in experimental/beta feature. You could still opt back out.
- **React Native 0.82** (October 2025) removed the ability to opt back into the Legacy Architecture at all — the old flags (`newArchEnabled = false` in `gradle.properties`, `RCT_NEW_ARCH_ENABLED=0`) stopped having any effect. Every app on 0.82+ runs on the New Architecture, full stop. The bridge interop layer itself, however, was explicitly kept in the codebase through this release — the React Native team said at the time it wasn't going away "anytime soon," specifically to give library maintainers more runway.
- **React Native 0.84** was the last release where that bridge interop layer still functioned for legacy modules.
- **React Native 0.85** (April 2026 — three months before this is being written) removed the bridge and its interop layer outright. No fallback, no compatibility shim, no legacy code path of any kind. Every native module, in every app and every library, must be built against JSI/TurboModules or it does not run.

That last date matters for how Ben talks about this: as of this guide, the bridge Hera OnSite ran on has been fully gone from the framework for about three months. This isn't ancient history he read about — it's a transition that just finished.

### Common misconception

> "The New Architecture is basically a performance patch — same app, faster pipes." No. It's a different threading and ownership model. The old architecture guaranteed JS and native could never share memory and could never call each other synchronously — that constraint shaped how every animation, gesture, and native integration had to be written (measure-then-callback, batch-then-flush). The New Architecture removes that constraint entirely, which is why libraries like Reanimated could move worklets onto a JS runtime that lives on the UI thread, and why Fabric can support concurrent React features that were structurally impossible under the bridge. Faster is a side effect. The real change is what kinds of code you're now allowed to write.

### Tying it to FIXD's AppraisalPRO

This is the rung where the target role connects most directly, so it's worth spelling out precisely. FIXD is asking Ben to "own the architecture of a greenfield mobile app" and "build and maintain our React Native SDK, including the native modules that bridge to our iOS and Android scanning code." A greenfield app started today has no legacy bridge modules to migrate and no interop layer to reason about — it's TurboModules and Fabric from line one. The SDK piece is exactly the TurboModule/Codegen authoring workflow this lesson names and [React Native L08](../../react-native/lessons/L08-native-modules-and-the-new-architecture.md) teaches hands-on: a typed spec describing what the OBD-II scanning layer exposes to JS, Codegen-generated glue, Swift and Kotlin implementations underneath. Ben's actual asset here isn't that he's used TurboModules in production — he hasn't — it's that he can explain, from direct memory, exactly what problem they were built to solve, because he shipped a real app on the system they replaced.

---

## The workflow (copy this)

You don't need a running app to build the artifact for this lesson — you need to be able to produce the explanation cold, under a follow-up question, without reaching for a script. Here's how to actually drill it:

1. **Write the one-paragraph bridge description from memory**, no notes, in your own words: what thread did what, what was serialized, why synchronous calls were impossible. Time yourself — under 90 seconds, spoken.
2. **Write the one-paragraph JSI description** the same way: what a `HostObject` is, why holding a reference instead of a serialized message matters, what became possible that wasn't before.
3. **Do a forced round-trip test.** Have someone (or write it yourself, cold) ask: "So what specifically changed — is it just faster serialization?" Your answer must reject that framing and name the threading/ownership shift, unprompted. If you catch yourself saying "it's basically the same but optimized," that's the misconception from this lesson — stop and correct it.
4. **Name the four pieces and what each one is FOR, not just what it's called**: JSI (the boundary), Fabric (the renderer built on it), TurboModules (native modules built on it), Codegen (the thing that keeps both sides honest). If you can only recite the acronyms, you haven't internalized the delta yet.
5. **State the interop-layer timeline with real numbers**: opt-in through 2024, default in 0.76, no opt-out in 0.82, interop layer itself removed in 0.85 (April 2026). Being able to cite the actual version numbers and dates — not "recently" — is what separates "I looked this up before the interview" from "I actually understand the migration."
6. **Connect it to Hera OnSite in one sentence**, unprompted: "I built and shipped a production app on the exact system that got replaced, so I know precisely what problem JSI solves because I lived inside the problem." Practice saying this without it sounding defensive — it's a credibility statement, not an apology.

---

## Produce the artifact

Write a single page — literally one page, this is a speaking artifact, not a code artifact — with four sections, each 3-5 sentences, that you could hand to yourself five minutes before the FIXD interview:

```
1. THE BRIDGE (what I built on)
   [your own words — thread model, serialization, why sync calls were impossible]

2. WHAT REPLACED IT (JSI, in one paragraph)
   [HostObject, direct reference vs serialized message, what became possible]

3. THE REST OF THE STACK (Fabric / TurboModules / Codegen, one line each)
   [renderer / native modules / the typed contract — what each one IS FOR]

4. THE TIMELINE (so I don't sound like I read one blog post)
   0.76 (Oct 2024) — New Arch default, opt-out still exists
   0.82 (Oct 2025) — no opt-out; New Arch mandatory; interop layer KEPT
   0.84 — last release where interop layer functions
   0.85 (Apr 2026) — bridge + interop layer removed entirely
```

Save this. Read it out loud twice, then close it and say it again from memory. That's the artifact — a script you no longer need.

---

## Pitfalls

### Pitfall 1: Reciting "the bridge was slow" without the mechanism

Anyone can say the bridge was slow — it's in every blog post about the New Architecture. What makes Ben's version credible is naming *why*, specifically: JSON serialization, a single asynchronous queue, no synchronous native calls, eager module init. Saying "it was slow" without the mechanism sounds like recited marketing copy, which is exactly the failure mode this lesson exists to prevent.

**Fix:** Always attach at least one concrete consequence to the claim — "which meant you couldn't measure a view's width synchronously" or "which meant every module paid a startup cost whether you used it or not." Specificity is what reads as lived experience.

### Pitfall 2: Calling the New Architecture "just faster"

Covered above as the Common Misconception, but worth repeating as a pitfall because it's the single most likely wrong answer to slip out under interview pressure. If asked "what changed," resist the reflex to say "performance" first. Lead with the ownership/threading model; performance is the consequence, not the change itself.

### Pitfall 3: Fabricating a version number

Don't guess at when the New Architecture became default, when opt-out was removed, or when the interop layer was actually deleted. This lesson gives you the verified numbers (0.76 / 0.82 / 0.84 / 0.85) as of July 2026 — but RN ships fast. If you're prepping close to an actual interview date, re-verify against the official React Native blog before you cite a version number out loud. A wrong version number is a worse look than saying "I'd want to check the exact release."

### Pitfall 4: Confusing "New Architecture" with "Expo"

Expo's managed workflow abstracts a lot of the New Architecture migration mechanics away — config plugins, prebuild, EAS handling native project generation. That's a toolchain choice, not the architecture itself. Don't conflate "I used Expo" with "I understand JSI." [L05](./L05-the-expo-renaissance.md) covers that toolchain decision separately — keep the two ideas distinct in your head and in your answers.

### Pitfall 5: Overclaiming production New-Architecture experience

Ben has not shipped a New-Architecture app. Hera OnSite predates all of this by years. The honest, and actually stronger, framing is: deep first-hand understanding of the problem being solved, verified current knowledge of the solution, zero hands-on TurboModule shipping experience yet. Do not let a fluent explanation of JSI drift into implying production experience with it — that's a fabrication a technical interviewer at a company owning their own native SDK will catch fast.

---

## Terms used

**Bridge (legacy)**
React Native's original JS-to-native communication mechanism. All cross-boundary calls were serialized to JSON, queued, shipped asynchronously, and deserialized on the other side. What Hera OnSite was built on.

**JSI (JavaScript Interface)**
A lightweight C++ abstraction sitting on the JS engine that lets native code hand JavaScript direct, callable object references instead of serialized messages. The structural break that makes everything else in this lesson possible.

**HostObject**
A C++ class (`jsi::HostObject`) that JSI wraps so JavaScript can treat it like a normal object with real methods. TurboModules are backed by HostObjects.

**Fabric**
The New Architecture's rendering system, replacing the old `UIManager`. Moves the shadow tree computation into a shared C++ core reachable via JSI instead of shipping layout commands across the bridge.

**TurboModule**
A JSI-backed native module: lazily initialized, typed via a Codegen spec, capable of synchronous calls. The New Architecture's replacement for the old `NativeModules` API.

**Codegen**
The build-time tool that reads a typed JS/TS spec file and generates the C++/Objective-C/Kotlin glue for both platforms, enforcing that native implementations match the JS-visible contract at compile time.

**Interop layer / Legacy Architecture interop**
The compatibility shim that let bridge-era native modules keep working inside a New-Architecture app during the migration period. Present through React Native 0.84; removed entirely in 0.85 (April 2026).

**Shadow tree / Shadow thread**
In the legacy architecture, a separate thread computing Flexbox layout (via Yoga) and shipping results across the bridge. Fabric folds this into the shared C++ core, directly reachable via JSI.

---

## Going deeper

### What to study next

**The hands-on TurboModule build.** This lesson gave you the narrative and the delta. [React Native L08](../../react-native/lessons/L08-native-modules-and-the-new-architecture.md) gives you the actual step-by-step: writing a spec file, running Codegen, implementing on both iOS and Android. Do that lesson's workflow once, even for a trivial module, before the interview — having actually run Codegen once is a different level of confidence than having only read about it.

**The Hermes and bridgeless runtime model.** [L04](./L04-hermes-bridgeless-and-the-new-performance-model.md) picks up directly where this lesson leaves off — what "bridgeless mode" specifically means at runtime, and how startup and frame-drop reasoning changes now that there's no bridge to reason about at all.

**The official migration and release notes.** Meta's React Native blog posts for 0.76, 0.82, and 0.85 are short, specific, and dated — worth skimming directly rather than trusting secondhand summaries (including this one), especially if your actual interview date is more than a few weeks out and a newer release has shipped.

**Ben's own story.** Interview Stories S11 has the raw Hera OnSite story. [L10](./L10-the-honest-narrative.md) in this guide is where the bridge history taught here and that story get fused into one interview-ready answer.

### Bridge to the next rung

Now that you know precisely what the bridge was and what tore it down, [L04](./L04-hermes-bridgeless-and-the-new-performance-model.md) asks the next honest question: without a bridge to reason about, how do you actually reason about app startup time and frame drops in 2026? The old heuristics — "minimize bridge traffic," "batch your native calls" — don't just need updating, some of them stop meaning anything at all once there's no bridge left to batch traffic across.

---

## Check yourself

<details>
<summary>Without looking back, describe the legacy bridge's threading model and its one core structural limitation.</summary>

Three threads (JS, shadow/layout, native/UI) coordinated through one asynchronous, JSON-serialized queue. The core structural limitation: no synchronous calls were possible across that boundary, no matter how the queue was tuned, because every message had to be serialized, queued, and shipped in both directions.
</details>

<details>
<summary>What specifically does a JSI HostObject let JavaScript do that it could not do before?</summary>

Hold a direct, callable reference to a native object and invoke its methods synchronously in the same call frame — no serialization, no queue, no callback required (though async work can still return a Promise).
</details>

<details>
<summary>Give the four version numbers (or as close as you can) that mark the interop layer's actual end, and what changed at each.</summary>

0.76 (Oct 2024) — New Architecture default for new projects, opt-out still available. 0.82 (Oct 2025) — opt-out flags stop working, New Architecture mandatory, but the bridge interop layer itself is explicitly kept. 0.84 — last release where that interop layer still functions. 0.85 (Apr 2026) — bridge and interop layer removed entirely, no fallback of any kind.
</details>

<details>
<summary>Correct this claim in one sentence: "The New Architecture is basically the old bridge, just optimized to be faster."</summary>

No — it's a different threading and ownership model that removes the structural requirement for serialization and asynchronicity entirely; faster performance is a downstream consequence, not the core change.
</details>

---

## TL;DR

Hera OnSite ran on React Native's original bridge: every JS-to-native call was serialized to JSON, queued, shipped asynchronously across one shared channel, and deserialized on the other side — which meant no synchronous native calls were structurally possible, and every native module paid a startup cost whether or not it was used. JSI replaced that boundary with direct, callable object references between JS and native — a real paradigm shift, not a rename — and Fabric (the renderer), TurboModules (native modules), and Codegen (the typed-contract build step) are what became buildable on top of it. The migration off the old model has real, checkable dates: New Architecture became default in 0.76 (Oct 2024), mandatory with no opt-out in 0.82 (Oct 2025), and the bridge plus its interop layer were removed entirely in 0.85 (Apr 2026) — three months before this was written. Ben's asset here is precise, first-hand knowledge of the exact problem this system replaced; his gap is zero hands-on production experience with the replacement. Say both, plainly.
