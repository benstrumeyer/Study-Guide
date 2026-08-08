# Owning the SDK — TurboModules, Codegen, and Bridging to Swift and Kotlin

> Write the TypeScript contract once, let Codegen generate the native interfaces from it, and the compiler — not a QA pass — catches it when JS and native code disagree.

**Tier:** Advanced  ·  **Lesson handle:** can-author-a-typed-native-module-from-spec-to-generated-glue-to-swift-and-kotlin-implementation-and-choose-defensibly-among-the-competing-authoring-apis

---

## Intuition

In 2018, writing a native module felt like mailing a letter to a country with no postal standard. You wrote `RCT_EXPORT_METHOD(addNumbers:(nonnull NSNumber *)a b:(nonnull NSNumber *)b callback:(RCTResponseSenderBlock)callback)` in Objective-C, and on the JS side you just... called `NativeModules.Calculator.addNumbers(2, 3, callback)` and hoped. Hoped the method name was spelled identically on both sides. Hoped the argument order matched. Hoped nobody had renamed a parameter in the Java version and not the Objective-C one. There was no envelope-checking machine standing between the two countries — if the address was malformed, the letter didn't bounce, it just vanished, or arrived garbled, and you found out at 2am when a beta user's app crashed on a device you didn't have.

Codegen is that envelope-checking machine. You write one TypeScript file — the *spec* — that says exactly what a native module looks like: its methods, their argument types, their return types. Nothing runs yet. But from that one file, a build-time tool generates the Objective-C++ protocol Swift must conform to, and the Java interface Kotlin must implement. If your Swift class is missing a method the spec demands, or has the wrong return type, **the app fails to compile.** Not "fails at runtime when a user hits that code path." Fails to build, on your machine, right now, with a red squiggle pointing at the exact problem.

That's the whole shift in one sentence: 2018 shipped you a runtime failure disguised as working code. 2026 ships you a compiler error before the code exists. Everything else in this lesson is detail on how that machine works, and — because there are now three competing machines with real tradeoffs — which one to point at a job like FIXD's.

---

## What's actually happening

### The 2018 loop he actually lived (name it precisely)

Ben's Hera OnSite work at DWM (Feb 2018 – June 2019) predates all of this. On the old bridge, adding a native method meant:

1. Write an Objective-C header exposing the module (`RCT_EXPORT_MODULE()`), and export each method by hand with `RCT_EXPORT_METHOD(...)`, spelling out every argument's Objective-C type.
2. Write the matching Java class, extending `ReactContextBaseJavaModule`, and annotate each method `@ReactMethod`, spelling out Java types independently.
3. Nothing checked that the two matched. The only contract was the string name used at the JS call site (`NativeModules.Calculator`) and your memory of what you wrote on the other platform.
4. Every argument crossed the bridge as JSON — serialized on one side, parsed on the other, no matter what native type it started as. A `NSNumber` became a JSON number became a Java `Double`. Booleans, strings, and small objects were fine; anything bigger, or anything time-sensitive, paid a serialization tax.
5. If you typo'd a method name in one language, or the argument counts drifted after a change on only one platform, you got a **silent runtime failure** — often just `undefined is not a function`, thrown deep inside a callback, on a device on the other side of the bridge from your JS breakpoints.

That whole loop — hand-written bridging headers, string-keyed dispatch, JSON marshaling, and a contract that lived only in a person's head — is what died. [React Native L08](../../react-native/lessons/L08-native-modules-and-the-new-architecture.md) covers *why* it died architecturally (JSI replacing the bridge's async message queue with direct, synchronous C++ bindings). This lesson is about what you now do with your hands, day to day, as the person authoring the module.

### The 2026 loop: spec → Codegen → native implementation

**Step 1 — write the spec.** A TurboModule spec is a plain TypeScript file, named `Native<ModuleName>.ts`, that Codegen recognizes by that filename convention. It exports an interface extending `TurboModule`, and a `TurboModuleRegistry.get<Spec>('ModuleName')` call:

```ts
// NativeScanEngine.ts
import type { TurboModule } from 'react-native';
import { TurboModuleRegistry } from 'react-native';

export interface Spec extends TurboModule {
  startScan(deviceId: string): Promise<void>;
  stopScan(): void;
  getLastReading(): { rpm: number; voltage: number } | null;
}

export default TurboModuleRegistry.getEnforcing<Spec>('ScanEngine');
```

This file is the *only* place the contract is written down. Not in your head. Not in a wiki page that goes stale. In a file the build reads.

**Step 2 — Codegen generates native interfaces.** At build time (as part of the iOS pod install / Gradle build), Codegen parses that TypeScript, and produces:
- An Objective-C++ protocol on iOS that your Swift class must conform to (Swift interop with the New Architecture's C++ core still goes through an Objective-C shim class — you write Swift, but there's a thin generated Objective-C bridge layer connecting it to the C++ TurboModule machinery).
- A Java/Kotlin interface (`NativeScanEngineSpec`) on Android that your Kotlin class must implement.

You don't write either of those files. You *implement against* them.

**Step 3 — implement in Swift.**

```swift
@objc(ScanEngine)
class ScanEngine: NSObject, NativeScanEngineSpec {
  func startScan(_ deviceId: String, resolve: @escaping RCTPromiseResolveBlock,
                  reject: @escaping RCTPromiseRejectBlock) {
    // real BLE work here
    resolve(nil)
  }
  func stopScan() { /* ... */ }
  func getLastReading() -> [String: Any]? { /* ... */ }
}
```

If you drop `stopScan()`, or return a `String` where the spec says `Promise<void>`, this **does not compile**. Swift's `NativeScanEngineSpec` protocol conformance check catches it, in your editor, before you run anything.

**Step 4 — implement in Kotlin**, against the generated `NativeScanEngineSpec` interface:

```kotlin
class ScanEngineModule(reactContext: ReactApplicationContext) :
    NativeScanEngineSpec(reactContext) {
  override fun getName() = "ScanEngine"
  override fun startScan(deviceId: String, promise: Promise) {
    // real BLE work here
    promise.resolve(null)
  }
  override fun stopScan() { /* ... */ }
  override fun getLastReading(): WritableMap? { /* ... */ }
}
```

Same deal — mismatch, and Gradle refuses to build.

**Step 5 — confirm drift is structurally impossible, not just unlikely.** This is the part worth saying explicitly in an interview: the guarantee isn't "we write careful tests that catch drift." It's "the type system makes drift a compile error." That's a categorically stronger guarantee than anything available on the 2018 bridge, where the two implementations were two independently-typed files connected by nothing but a string and a developer's discipline.

### The real architectural decision: three competing authoring APIs

Here's the part that makes this a *senior* rung rather than a mechanical one. In 2018 there was one way to write a native module. In 2026 there are three, and picking among them is a real tradeoff a senior engineer is expected to own and defend — which is exactly the sentence in FIXD's posting: *"Build and maintain our React Native SDK, including the native modules that bridge to our iOS and Android scanning code."*

**TurboModules (the framework primitive).** What's shown above. Zero extra dependencies — it's the mechanism React Native itself is built on, so it's always available, in any RN project, New Architecture or Expo or bare. Codegen-typed. The tradeoff is ergonomics: you're still writing an Objective-C-adjacent Swift shim and a Java-flavored Kotlin interface, the ceremony DWM-era engineers would half-recognize, just now with a compiler backstop instead of a prayer. This is the right default when you want the fewest moving parts and the widest compatibility, or when C++ needs to sit directly in the implementation.

**Expo Modules API (ergonomics-first).** A Swift/Kotlin DSL built specifically to feel native to each language, rather than to a shared spec format. No Codegen step — you don't write a separate TypeScript spec that generates an interface; you write the Swift or Kotlin module directly using a declarative builder, and TypeScript types are hand-written to match afterward (so the compile-time drift guarantee TurboModules gives you doesn't exist here — you're back to keeping two things in sync by discipline, just with dramatically less boilerplate on each side). A minimal Swift module:

```swift
import ExpoModulesCore

public class ScanEngineModule: Module {
  public func definition() -> ModuleDefinition {
    Name("ScanEngine")
    AsyncFunction("startScan") { (deviceId: String) in
      // real BLE work here
    }
    Function("stopScan") { /* ... */ }
  }
}
```

Public reporting in 2026 describes Expo Modules API as having performance roughly on par with TurboModules for typical workloads (both sit on JSI, neither pays the old JSON-serialization tax), with the real differentiator being developer velocity: less boilerplate, built-in event emitters, first-class Swift/Kotlin ergonomics instead of an Objective-C/Java-shaped compatibility layer. Multiple 2026 sources describe it as the default recommendation for most teams starting new native module work, specifically because of that velocity — with the explicit caveat that it lacks Codegen's structural type-safety guarantee.

**Nitro Modules (performance ceiling).** A third-party project (Margelo, maintained by Marc Rousavy) built directly on `jsi::NativeState` rather than the `jsi::HostObject` pattern TurboModules use for property and method access — a lower-level, more direct binding with less per-call overhead. Vendor-published benchmarks (from Nitro's own maintainers, not an independent third party — treat them as a claim, not settled fact) report large multiples of speedup over both TurboModules and Expo Modules on tight numeric loops, on the order of 10-60x depending on the operation. That number is real for the specific micro-benchmark it was measured on; it is not automatically "how much faster your BLE scanning code will feel," because most of what makes a scanning SDK feel slow or fast is I/O and radio timing, not JSI call overhead. The honest framing repeated across 2026 sources: start with Expo Modules API for velocity, and reach for Nitro specifically when you've *measured* a real performance ceiling — not preemptively. Nitro is genuinely newer and less battle-tested than TurboModules (which ship inside React Native core) or Expo Modules API (which ships inside the Expo SDK); treat its maturity as "promising, actively used, third-party" rather than "default-safe," and say so plainly if it comes up.

| | TurboModules | Expo Modules API | Nitro Modules |
|---|---|---|---|
| Dependency | None (RN core) | Expo SDK | Third-party (Margelo) |
| Type-safety mechanism | Codegen (compile-time) | Hand-synced TS types | Codegen-style (compile-time) |
| Swift/Kotlin ergonomics | Objective-C/Java-shaped shim | Native DSL, low boilerplate | Native DSL, low boilerplate |
| Performance | Baseline (JSI HostObject) | ~parity with TurboModules | Highest (JSI NativeState), vendor-benchmarked |
| Maturity | Framework-level, oldest | Expo-official, widely adopted | Newest, third-party, growing fast |

### What's genuinely new vs. renamed

- **Genuinely new:** the compile-time contract itself. In 2018 there was no artifact that could fail to compile when JS and native drifted — the "contract" was social, not mechanical. Codegen (and its Nitro equivalent) turning that into a type-checked build step is a real paradigm change, not a rename.
- **Genuinely new:** having *three* competing authoring APIs with real tradeoffs, where in 2018 there was exactly one way to do this. That's a new decision a senior engineer now has to own.
- **Same idea, better tooling:** you're still writing Swift and Kotlin implementations of native methods that JS calls. That part of the job — the part Ben's resume already claims with "Swift + SwiftUI, Kotlin + Compose" — hasn't changed conceptually. He's not learning native development from zero; he's learning a new, better front door to native development he can already do.
- **Same idea, different plumbing under it:** the actual wire format changed (JSI direct calls vs. bridge JSON serialization — see [React Native L08](../../react-native/lessons/L08-native-modules-and-the-new-architecture.md)), but from the module author's seat, the daily loop of "define a method signature, implement it twice" is recognizable. It's the *checking* of that signature that's new.

---

## The workflow (copy this)

1. **Define the contract first, as a TurboModule spec**, even if you ultimately choose Expo Modules API for implementation — writing the spec forces you to think in typed method signatures before touching Swift or Kotlin.
2. **Run Codegen** (`pod install` on iOS regenerates it as part of the build; `./gradlew` does the equivalent on Android) and inspect the generated protocol/interface file once, so you've seen what you're implementing against.
3. **Implement the Swift side**, conforming to the generated protocol. Let the compiler tell you what's missing.
4. **Implement the Kotlin side**, extending/implementing the generated spec class. Same discipline.
5. **Deliberately break the contract once** — delete a method from the Swift implementation, or change a Kotlin return type — and watch the build fail. This is the artifact-of-understanding step: you want to have *seen* the compile-time guarantee fire, not just read about it.
6. **Fix it, then call the method from a JS/TS screen** and confirm the value round-trips correctly.
7. **Write the one-page recommendation** (see below) comparing TurboModules, Expo Modules API, and Nitro Modules for a scanning SDK specifically, citing what you just built as evidence for your reasoning, not just the vendor comparisons above.

---

## Produce the artifact

Build a tiny but real native module, spec-to-Swift-to-Kotlin, using the TurboModule/Codegen path (it's the one guaranteed to work with zero extra dependencies, so it's the fastest to get running this week):

1. In a fresh or existing bare React Native (New Architecture enabled) project, create `NativeDeviceLabel.ts`:
   ```ts
   import type { TurboModule } from 'react-native';
   import { TurboModuleRegistry } from 'react-native';
   export interface Spec extends TurboModule {
     getDeviceLabel(): string;
   }
   export default TurboModuleRegistry.getEnforcing<Spec>('DeviceLabel');
   ```
2. Implement it in Swift, returning something real from the device (e.g., `UIDevice.current.name` or a build-config string).
3. Implement it in Kotlin, returning `android.os.Build.MODEL` or similar.
4. Call `NativeDeviceLabel.getDeviceLabel()` from a screen and render it.
5. Deliberately typo a method name in the Kotlin implementation, rebuild, and screenshot (or paste) the compiler error. That artifact — a real compile failure caused by contract drift — is more convincing in an interview than any amount of talking about type safety.
6. Write a short (under one page) **native module authoring recommendation for a scanning SDK**: which of the three APIs you'd default to for AppraisalPRO's OBD-II bridge code, when you'd escalate to a different one, and why — grounded in the tradeoffs above, not the vendor marketing.

That recommendation doc, plus the working module and the screenshotted compile error, is the artifact for this lesson.

---

## Pitfalls

- **Reciting the Nitro benchmark numbers as fact.** They're real numbers from a real benchmark, published by the people who built Nitro. Say "Margelo's own benchmarks report" or "vendor-reported," not "Nitro is 15x faster than TurboModules," full stop — the second phrasing is the kind of unhedged claim that reads as bluffing to an engineer who's actually used both.
- **Assuming Expo Modules API has the same compile-time guarantee as TurboModules.** It doesn't — there's no Codegen step generating a checked interface from a spec; the TypeScript types are hand-maintained. That's a real, nameable tradeoff, not a detail to gloss over.
- **Forgetting that Swift still goes through an Objective-C-shaped shim.** New Architecture TurboModules on iOS are C++ underneath; Swift's interop with that layer is real but not as seamless as pure-Swift Expo Modules. Don't imply Swift talks to JSI with zero intermediary — it doesn't, quite.
- **Picking a module API before there's a performance number to justify it.** The house recommendation across current sources is Expo Modules API by default, TurboModules when you need dependency-free/C++-adjacent primitives, Nitro only once you've *measured* a ceiling. Defaulting straight to Nitro because it benchmarks fastest is the kind of premature optimization a senior engineer is expected not to do.
- **Conflating this lesson with New Architecture theory.** JSI, Fabric, the bridgeless runtime — that's [React Native L08](../../react-native/lessons/L08-native-modules-and-the-new-architecture.md). This lesson assumes that's already understood and focuses on the *authoring loop* on top of it.

---

## Terms used

- **Codegen** — the build-time tool that parses a TypeScript (or Flow) spec file and generates the native interfaces (Objective-C++ protocol on iOS, Java/Kotlin interface on Android) that a TurboModule implementation must conform to.
- **Spec file** — the `Native<Name>.ts` file that is the single source of truth for a TurboModule's shape; Codegen only recognizes files matching this naming convention.
- **`TurboModuleRegistry`** — the JS-side API (`getEnforcing<Spec>`, `get<Spec>`) used to obtain a typed reference to a native TurboModule.
- **`jsi::HostObject`** — the JSI primitive TurboModules use for exposing native methods/properties to JS; general-purpose but pays a small per-access indirection cost.
- **`jsi::NativeState`** — the lower-level JSI primitive Nitro Modules use instead, trading some generality for less per-call overhead.
- **Expo Modules API** — Expo's own Swift/Kotlin-first module-authoring DSL (`Module`, `Function`, `AsyncFunction`, `Name`), built for ergonomics over C++/Codegen ceremony; no generated type contract.
- **Nitro Modules** — a third-party (Margelo) JSI-based module framework optimized for minimal call overhead, with its own codegen-style type generation, positioned as the performance-ceiling option.
- **Bridging header / shim** — the thin Objective-C(++) layer that lets Swift TurboModule implementations conform to Codegen-generated Objective-C protocols; still present in the New Architecture, just generated and checked instead of hand-written.

---

## Going deeper

- [React Native L08](../../react-native/lessons/L08-native-modules-and-the-new-architecture.md) — the full JSI/Fabric/TurboModule/bridgeless theory this lesson assumes.
- [L08 BLE, Permissions, and the Background Lifecycle](./L08-ble-permissions-and-the-background-lifecycle.md) — what happens once the module you just authored has to survive real-world radio conditions.
- [L09 Greenfield Architecture and Shipping in 2026](./L09-greenfield-architecture-and-shipping.md) — where this authoring-API decision gets written down as a real architecture doc.
- [React Native _index](../../react-native/_index.md) — the general ladder this guide assumes as background.

---

## Common misconception

> "Codegen makes native modules type-safe end to end, automatically, no matter which authoring API I pick."

Only TurboModules (and Nitro, which does its own codegen-equivalent) get that guarantee. Choosing Expo Modules API is choosing ergonomics over that specific guarantee — a real, defensible tradeoff for most teams, but not a free upgrade on every axis. Know which one you're getting before you pick.

---

## Check yourself

<details>
<summary>What specifically fails, and when, if a TurboModule's Swift implementation is missing a method the spec declares?</summary>

The build fails to compile — Swift's protocol conformance check for the Codegen-generated protocol fails immediately, in the editor or at build time, before the app ever runs. This is different from the 2018 bridge, where a missing method surfaced as a runtime `undefined is not a function` the first time JS called it.
</details>

<details>
<summary>Why doesn't the Expo Modules API get the same compile-time drift guarantee as TurboModules?</summary>

Because there's no Codegen step generating a single checked native interface from a TypeScript spec — you write the Swift/Kotlin module directly with the Expo DSL, and hand-write matching TypeScript types afterward. The two sides are kept in sync by developer discipline, the same mechanism (a person, not a compiler) that governed the 2018 bridge — just with far less boilerplate to keep in sync than the old Objective-C/Java pattern.
</details>

<details>
<summary>Why should you be skeptical of "Nitro is 15-59x faster" as stated?</summary>

Those figures come from Nitro's own maintainers' benchmark on a specific micro-benchmark (numeric operations like `addNumbers`), not an independent audit, and not a measurement of any particular real workload. Real modules — especially BLE scanning code — are usually bottlenecked by I/O and radio timing, not JSI call overhead, so the multiple that matters for a given SDK has to be measured on that SDK, not assumed from a vendor number.
</details>

<details>
<summary>What part of this rung is genuinely new to Ben, and what part does his resume already cover?</summary>

Genuinely new: the compile-time spec-to-native contract (Codegen/TurboModules), and the three-way authoring decision itself. Already covered: writing the actual Swift and Kotlin implementations — his resume already lists "Swift + SwiftUI, Kotlin + Compose," so the native-language side of this isn't a gap, only the binding layer connecting it to JS is.
</details>

---

## TL;DR

The 2018 bridge connected Objective-C and Java native modules to JS with nothing but a shared method-name string and a prayer that both sides' hand-written signatures matched — drift was a silent runtime crash. In 2026, you write one typed TypeScript spec, Codegen generates the native interfaces from it, and Swift/Kotlin implementations that drift from the contract **fail to compile**, not fail at 2am on a stranger's phone. There are now three real ways to author a module — TurboModules (dependency-free, Codegen-checked, more ceremony), Expo Modules API (ergonomic Swift/Kotlin DSL, no compile-time contract, the 2026 default for most teams), and Nitro Modules (fastest, vendor-benchmarked, newest and least proven) — and picking among them for a real scanning SDK, with the tradeoffs named honestly rather than recited from marketing, is exactly the judgment call FIXD is hiring a senior RN engineer to make.
