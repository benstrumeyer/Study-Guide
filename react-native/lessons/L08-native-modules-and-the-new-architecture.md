# Native Modules and the New Architecture
> **Opening the black box**: How JS actually talks to native code, why the old bridge was a bottleneck, and what JSI, Fabric, and TurboModules change — so you can extend React Native beyond what libraries provide.

**Tier:** Expert  ·  **Lesson handle:** Expose one piece of native functionality (e.g., a device capability or a third-party SDK) to JS through a TurboModule-style interface, and explain in plain English what JSI changed versus the old asynchronous bridge.

---

## Intuition

Picture a diplomatic embassy in a foreign city. The JavaScript engine is the embassy: it speaks only its own language, operates on its own rules, and cannot directly touch the city around it. When an embassy official needs something from the city — say, a building permit — they hand a written request to a courier, who carries it to the city hall (native code), waits in line, and eventually returns with a reply. Until the reply comes back, the official just waits. Nothing else gets done.

That is the old React Native bridge in a nutshell. Every call from JavaScript to native had to be serialized into JSON (written on paper), handed to a courier (the bridge thread), deserialized on the other side (read at city hall), executed, re-serialized as a result, and returned the same way. The round-trip was asynchronous and batched — and every piece of data had to survive the round-trip in JSON form, meaning large payloads and certain native types simply could not cross efficiently.

```mermaid
sequenceDiagram
    participant JS as JS Thread
    participant Bridge as Bridge Thread
    participant Native as Native Thread
    JS->>Bridge: Serialize call to JSON
    Bridge->>Native: Deliver batched JSON message
    Native->>Native: Execute native code
    Native->>Bridge: Serialize result to JSON
    Bridge->>JS: Deliver batched JSON message
    Note over JS: JS thread blocked, waiting for the reply
```
*Every native call becomes a JSON round trip, and the JS thread waits idle until it returns.*

The New Architecture tears down the embassy walls. Instead of a courier system, it installs a direct intercom — JSI (JavaScript Interface) — that lets JavaScript hold a real C++ reference to a native object and call methods on it synchronously, without serialization. The embassy official can now pick up the phone and talk directly to the building department. No paper, no courier, no waiting in line.

```mermaid
sequenceDiagram
    participant JS as JavaScript
    participant Native as Native Object (via JSI)
    JS->>Native: Call method directly, holding a C++ reference
    Native-->>JS: Return value synchronously, same call frame
```
*No JSON, no queue, no round trip, JavaScript holds a real reference and calls straight through.*

That shift — from serialized messages to direct object references — is the single most important thing to understand about the New Architecture. Everything else (Fabric, TurboModules, Codegen) is what you get to build once that intercom exists.

---

## What's actually happening

### The legacy bridge

React Native's original architecture had three threads:

1. **JS thread** — where your JavaScript (and the React reconciler) ran.
2. **Native (main/UI) thread** — where iOS UIKit or Android's view system lived.
3. **Shadow thread** — where Yoga computed the Flexbox layout.

The bridge serialized all cross-thread communication to JSON. Every `setState`, every native event, every layout measurement was a JSON message that had to be queued, encoded, shipped across the bridge, and decoded on the other side. This created several hard constraints:

- **No synchronous calls.** If JS needed a native value — say, the measured width of a view — it had to ask, yield control, and pick up the answer in a callback on the next turn. Trying to do this synchronously would have deadlocked.
- **No shared memory.** The two sides could not share a pointer to a native object. Every value had to be a JSON-compatible primitive.
- **One serialization bottleneck.** All bridge traffic went through the same queue. A burst of touch events, scroll offsets, and layout changes all competed for the same pipe. Under load — exactly when you needed it least — the bridge became the limiting factor for frame rate.
- **Startup cost.** Every native module had to be initialized eagerly at startup so it could register itself with the bridge, even if your app never used it. Large apps accumulated dozens of registered modules, all initialized before the first JS line ran.

These were not bugs; they were fundamental consequences of the architecture. They could be mitigated but not eliminated without redesigning the boundary.

### JSI: the new boundary

JSI (JavaScript Interface) is a lightweight C++ abstraction over any JavaScript engine (V8, Hermes, JavaScriptCore). It lets native C++ code create objects that look like ordinary JavaScript objects — with real methods — and hand them to the JS runtime. Conversely, it lets native code call into JavaScript synchronously.

The critical insight: JSI objects are not serialized. When you hold a JSI `HostObject` reference in JavaScript, you hold a real C++ pointer wrapped in something the JS engine can inspect and call. No JSON, no queuing, no round-trip.

This enables two things that were impossible before:

1. **Synchronous native calls.** A TurboModule method can return a value directly to JavaScript in the same call frame — no callback, no Promise required (though you can still use Promises when the work is genuinely async).
2. **Shared ownership.** Native objects can be passed by reference across the boundary. The Fabric renderer uses this to let the JS reconciler directly manipulate shadow nodes in C++, eliminating the separate shadow thread communication cycle.

### TurboModules

A TurboModule is a native module built on top of JSI. The key differences from the old `NativeModules` API:

- **Lazy initialization.** A TurboModule is instantiated only when JavaScript first requests it. An app with fifty native modules no longer pays the initialization cost of all fifty at startup.
- **Typed interface, enforced by Codegen.** You write a Flow or TypeScript spec file describing the module's methods and their signatures. The Codegen tool generates the C++/ObjC/Java glue code from that spec, so mismatches between what JS expects and what native provides are caught at build time rather than at runtime.
- **Direct JSI binding.** The generated C++ class implements a `jsi::HostObject`, so JavaScript holds a direct reference and calls methods without queuing.

### Fabric

Fabric is the new rendering system, replacing the old UIManager-based renderer. Where the old renderer communicated with native views by sending batched JSON commands over the bridge, Fabric uses JSI to let the React reconciler (which now runs a C++ "shadow tree" computation) interact with native view descriptors directly.

The practical effects:

- **Synchronous layout measurement.** `measure` and similar APIs can return immediately instead of using callbacks.
- **Concurrent rendering.** Fabric's design is compatible with React's concurrent features (like `useTransition`) because the renderer can pause, interrupt, and resume work without the bridge serialization lock.
- **Event dispatching from any thread.** Native can dispatch events to JS without going through the main thread bottleneck.

### Codegen

Codegen is the build-time code generation step that makes the whole system safe. You write a typed JavaScript spec (using Flow types or TypeScript), run Codegen, and it produces:

- A C++ abstract base class for the native module (iOS and Android both get their own generated stubs)
- Type-checked native function signatures
- Serialization/deserialization helpers for any arguments that still need marshaling

The spec file is the contract. If your native implementation doesn't match the spec, the build fails. This eliminates an entire class of runtime crashes that plagued the old system, where a misnamed method or wrong argument type would only blow up when a user hit that code path.

### Where the architecture stands today

The New Architecture has been the default in new React Native projects for some time, though the exact version at which it became the default, and which pieces are fully stable, changes with releases. Always check the official React Native docs for the current status. Some ecosystems (Expo managed workflow) abstract these details and handle the migration for you; bare workflow projects may need to opt in explicitly. Third-party libraries must also be updated to support the New Architecture — most popular libraries have done this, but verify before adopting a dependency.

---

## The workflow (copy this)

This workflow walks you through writing a TurboModule that exposes a single piece of native functionality — using a simple "device info" example that returns the device model name. The same skeleton applies to any native capability.

**Prerequisites:** A bare React Native project (Expo bare or plain RN CLI). The New Architecture enabled (check your project settings against current docs).

```mermaid
flowchart TD
    A["Step 1<br/>Write the JS spec"] --> B["Step 2<br/>Run Codegen"]
    B --> C["Step 3<br/>Implement on iOS"]
    C --> D["Step 4<br/>Implement on Android"]
    D --> E["Step 5<br/>Use it in JavaScript"]
    E --> F["Step 6<br/>Verify on both platforms"]
```
*The spec file drives everything downstream, Codegen output must exist before either platform implementation compiles.*

### Step 1 — Write the JavaScript spec

Create a file in your project (common convention is `src/NativeDeviceInfo.ts` or similar):

```typescript
// src/NativeDeviceInfo.ts
import type { TurboModule } from 'react-native';
import { TurboModuleRegistry } from 'react-native';

export interface Spec extends TurboModule {
  getModelName(): string;
}

export default TurboModuleRegistry.getEnforcing<Spec>('DeviceInfo');
```

This file is the contract. `TurboModuleRegistry.getEnforcing` will throw at runtime if no native module named `'DeviceInfo'` is registered, giving you a clear error rather than a silent null.

### Step 2 — Run Codegen (or let the build do it)

In most setups, Codegen runs automatically as part of the native build when it detects spec files. Point it at your spec by registering it in `package.json` (check current RN docs for the exact key, as the config shape has evolved):

```json
{
  "codegenConfig": {
    "name": "DeviceInfoSpec",
    "type": "modules",
    "jsSrcsDir": "./src"
  }
}
```

Then build the native project (`npx react-native run-ios` or `run-android`). Codegen will produce C++ headers and platform-specific stubs in the build output. You should not commit this generated code; it is a build artifact.

### Step 3 — Implement on iOS (Objective-C / Swift)

Create `ios/DeviceInfo.mm`:

```objc
// ios/DeviceInfo.mm
#import "DeviceInfoSpec.h"   // generated by Codegen
#import <UIKit/UIKit.h>

@interface DeviceInfo : NSObject <NativeDeviceInfoSpec>
@end

@implementation DeviceInfo

RCT_EXPORT_MODULE()

- (NSString *)getModelName {
  return [[UIDevice currentDevice] model];
}

- (std::shared_ptr<facebook::react::TurboModule>)getTurboModule:
    (const facebook::react::ObjCTurboModule::InitParams &)params {
  return std::make_shared<facebook::react::NativeDeviceInfoSpecJSI>(params);
}

@end
```

`NativeDeviceInfoSpecJSI` is generated by Codegen. You do not write it; you just instantiate it. Your job is only to implement `getModelName`.

### Step 4 — Implement on Android (Kotlin / Java)

Create `android/src/main/java/com/yourapp/DeviceInfoModule.kt`:

```kotlin
package com.yourapp

import com.facebook.react.bridge.ReactApplicationContext
import com.yourapp.NativeDeviceInfoSpec  // generated by Codegen

class DeviceInfoModule(reactContext: ReactApplicationContext) :
    NativeDeviceInfoSpec(reactContext) {

  override fun getName() = NAME

  override fun getModelName(): String {
    return android.os.Build.MODEL
  }

  companion object {
    const val NAME = "DeviceInfo"
  }
}
```

Then register it in a `ReactPackage`:

```kotlin
class DeviceInfoPackage : ReactPackage {
  override fun createNativeModules(context: ReactApplicationContext) =
    listOf(DeviceInfoModule(context))

  override fun createViewManagers(context: ReactApplicationContext) =
    emptyList<ViewManager<*, *>>()
}
```

And add the package to `MainApplication`:

```kotlin
override fun getPackages() = PackageList(this).packages.apply {
  add(DeviceInfoPackage())
}
```

### Step 5 — Use it in JavaScript

```typescript
import NativeDeviceInfo from './src/NativeDeviceInfo';

function DeviceScreen() {
  const model = NativeDeviceInfo.getModelName();  // synchronous!
  return <Text>Running on: {model}</Text>;
}
```

Because this is a TurboModule backed by JSI, `getModelName()` returns synchronously — no `await`, no callback. If the underlying work were genuinely asynchronous (network request, file I/O), you would return a `Promise<string>` from both the spec and the native implementation instead.

### Step 6 — Verify on both platforms

Build and run on a real device or simulator for both iOS and Android. The module name must match exactly (`'DeviceInfo'` in the spec, `NAME = "DeviceInfo"` in the Kotlin companion, and `RCT_EXPORT_MODULE()` resolving to the class name on iOS). A mismatch produces a clear error at startup rather than a silent failure.

---

## Produce the artifact

Here is the complete skeleton of a TurboModule. Fill in `YOUR_MODULE_NAME`, `YOUR_METHOD`, the return type, and the platform implementations.

**JS spec (`src/NativeYourModule.ts`):**

```typescript
import type { TurboModule } from 'react-native';
import { TurboModuleRegistry } from 'react-native';

export interface Spec extends TurboModule {
  // Replace with your actual methods.
  // Synchronous: yourMethod(input: string): string;
  // Async:       yourMethodAsync(input: string): Promise<string>;
  yourMethod(input: string): string;
}

export default TurboModuleRegistry.getEnforcing<Spec>('YourModuleName');
```

**iOS (`ios/YourModuleName.mm`):**

```objc
#import "YourModuleNameSpec.h"

@interface YourModuleName : NSObject <NativeYourModuleNameSpec>
@end

@implementation YourModuleName

RCT_EXPORT_MODULE()

- (NSString *)yourMethod:(NSString *)input {
  // Call iOS SDK here.
  return @"result";
}

- (std::shared_ptr<facebook::react::TurboModule>)getTurboModule:
    (const facebook::react::ObjCTurboModule::InitParams &)params {
  return std::make_shared<facebook::react::NativeYourModuleNameSpecJSI>(params);
}

@end
```

**Android (`YourModuleNameModule.kt`):**

```kotlin
class YourModuleNameModule(ctx: ReactApplicationContext) :
    NativeYourModuleNameSpec(ctx) {

  override fun getName() = NAME

  override fun yourMethod(input: String): String {
    // Call Android SDK here.
    return "result"
  }

  companion object {
    const val NAME = "YourModuleName"
  }
}
```

**Usage in JS:**

```typescript
import NativeYourModule from './src/NativeYourModule';

const result = NativeYourModule.yourMethod('hello');
```

---

## Pitfalls

### Pitfall 1: Mismatched module names

The string in `TurboModuleRegistry.getEnforcing('Name')`, the `NAME` constant in Android, and the class name resolved by `RCT_EXPORT_MODULE()` on iOS must all be identical. A single character difference and the module silently fails to bind, giving you a cryptic "module not found" error.

**Fix:** Define the canonical name in one place (the JS spec) and treat it as a constant you copy exactly to each platform. Automate a check in CI if your team is large.

### Pitfall 2: Calling native methods on the wrong thread

Even with JSI, some native APIs must be called on the main (UI) thread. If you call UIKit from a background thread, you get undefined behavior or a crash. JSI does not automatically marshal calls to the right thread.

**Fix:** Wrap platform-specific calls in the appropriate thread dispatch. On iOS, use `dispatch_async(dispatch_get_main_queue(), ...)` for UI work. On Android, use `UiThreadUtil.runOnUiThread(...)`. If the operation is async, return a `Promise` from the spec and resolve it after the thread hop.

### Pitfall 3: Forgetting to run Codegen after spec changes

Codegen output is a build artifact. If you change the spec file but don't rebuild the native project, the generated headers are stale. Your native implementation may compile successfully against the old interface while your JS spec expects something different.

**Fix:** After changing a spec file, always do a clean native build — not just a JS bundle rebuild. A good habit: treat spec changes the same way you treat dependency version bumps; they require a native rebuild.

### Pitfall 4: Using old-architecture module patterns in new-architecture projects

The old `NativeModules.YourModule.yourMethod()` pattern still works in many cases for backward compatibility, but it bypasses JSI and goes through the bridge emulation layer. You lose the synchronous calling capability and you are not getting the performance benefit you think you are.

**Fix:** Always use `TurboModuleRegistry.getEnforcing` (or `get` for optional modules) when targeting the New Architecture. If you are wrapping a third-party library, verify it has published a New Architecture-compatible version.

### Pitfall 5: Over-crossing the boundary

JSI makes crossing the native boundary cheap, but it is not free. Developers sometimes react to the New Architecture by calling native methods in hot paths — inside render functions, list item renders, animation worklets — reasoning that "it's synchronous now, so it's fast."

Synchronous does not mean instant. Every cross-boundary call still invokes a C++ dispatch. If you are calling a native method 60 times per second inside an animation, profile it. Usually the right answer is to call it once, cache the result, and pass it through state.

**Fix:** Treat the native boundary like a function call that has non-trivial overhead. Fetch what you need, cache it on the JS side, and re-fetch only when something genuinely changes.

### Pitfall 6: Ignoring backward compatibility for library authors

If you are writing a library (not just an in-app module), some of your users may not yet be on the New Architecture. The community convention is to write a module that works in both modes — new architecture uses the TurboModule path; old architecture falls back to the bridge.

**Fix:** Check the React Native documentation and community guides for the "backward-compatible native modules" pattern. It involves a small adapter shim that detects which architecture is active. The details evolve with releases, so consult current docs rather than copying patterns from old tutorials.

### Pitfall 7: Assuming all popular libraries support the New Architecture

Adopting the New Architecture is not just about your own code. Every native library in your dependency tree must be compatible. Libraries that have not been updated will require the "bridge interop" compatibility layer, which has limitations and may be deprecated in future releases.

**Fix:** Before enabling the New Architecture in an existing app, audit your native dependencies. Check each library's GitHub issues and README for New Architecture support status. Plan time for either migrating or replacing incompatible dependencies.

---

## Terms used

**JSI (JavaScript Interface)**
A C++ abstraction layer that sits between the JavaScript engine and native code. JSI lets native code create objects that JS can hold references to and call methods on directly, without serialization. It is the foundation of the entire New Architecture.

**TurboModule**
A native module built on top of JSI. TurboModules are lazy (initialized on first use), typed (via a Codegen spec), and capable of synchronous calls. They replace the old `NativeModules` registration pattern.

**Fabric**
The new React Native rendering system. Fabric uses JSI to manage the shadow tree (layout computation) and view mutation directly in C++, replacing the old bridge-based UIManager approach.

**Codegen**
The build-time code generation tool that reads your typed JS spec files and produces C++ headers, ObjC interfaces, and Java/Kotlin abstract classes. It enforces that the native implementation matches the JS-visible interface at compile time.

**Bridge (legacy)**
The original React Native inter-process communication mechanism. All calls were serialized as JSON, queued on a bridge thread, deserialized on the other side, executed, and the result returned the same way. Asynchronous and serialization-bounded.

**Shadow tree / Shadow thread**
In the old architecture, a parallel tree of "shadow" (layout-only) nodes computed by the Yoga layout engine on a dedicated thread, then synchronized to native views via the bridge. Fabric merges this computation into the C++ renderer, accessible via JSI.

**Host Object**
A `jsi::HostObject` is a C++ class that JSI wraps to make it look like a plain JavaScript object. When JS code calls a method on it, the call dispatches directly to the C++ implementation. TurboModules are backed by HostObjects.

**`TurboModuleRegistry`**
The JavaScript-side registry for TurboModules. `getEnforcing` retrieves a module and throws if it is not found; `get` returns null instead. Both use JSI to bind to the native implementation.

**Spec file**
A TypeScript (or Flow) file that describes a TurboModule's interface — its name, methods, argument types, and return types. Codegen reads this file to generate native stubs. The spec is the single source of truth for the module's contract.

**`RCT_EXPORT_MODULE()`**
An Objective-C macro that registers a class as a native module with React Native's runtime. In the New Architecture, it works alongside the Codegen-generated JSI binding.

**Interop layer / backward compatibility mode**
A shim in newer React Native versions that lets old-style bridge modules work alongside the New Architecture without being fully rewritten. Useful during migration but not a long-term target.

**Hermes**
Meta's JavaScript engine, optimized for React Native (fast startup, low memory, ahead-of-time bytecode compilation). JSI was designed to work with Hermes but is engine-agnostic. Check current docs for the default engine on each platform.

---

## Going deeper

### What to study next

**Fabric renderer internals.** Once you are comfortable writing TurboModules, dig into how Fabric mounts views. The C++ `ShadowNode` model and commit phase explain why concurrent React features (Suspense, transitions) are now possible in RN when they were not before.

**Custom Fabric components (native view modules).** This lesson covered native modules (code), not native views. If you need a custom native UI component — say, a map tile layer or a custom camera preview — you will write a Fabric component spec instead of a TurboModule spec, but the Codegen workflow is similar.

**JSI deep dive.** Read the `jsi.h` header and the `HostObject` protocol directly. Understanding exactly what `get`, `set`, and `call` do in C++ demystifies what happens every time your JS calls a native method. Meta's RN architecture docs are the best starting point.

**Reanimated worklets revisited.** Lesson 7 introduced Reanimated. Now you know why it works: Reanimated uses JSI to install a second JS runtime on the UI thread, so worklets are real JS functions that run natively without bridge round-trips. The concepts are the same as TurboModules applied to animation.

**C++ shared modules.** React Native supports writing native modules in C++ that compile for both iOS and Android simultaneously. This is the most portable approach for pure computation modules (encoding, cryptography, protocol parsing) that do not touch platform UI.

**The official New Architecture migration guide.** Meta maintains a step-by-step migration guide for existing apps. If you are moving an existing production app to the New Architecture, follow that guide rather than piecing together the steps from tutorials — the details change with minor releases.

**Library authorship patterns.** If you are packaging a TurboModule as a library for others (via npm), study the community conventions for backward-compatible modules (sometimes called "the new module API with interop support"). The React Native community repository has template libraries you can fork.

### Bridge to the next rung

Now that you understand what happens at the JS/native boundary, rung 9 turns to what happens when things go wrong in production. Profiling, native crash inspection, and production observability assume you can read the stack traces that cross this boundary — and those traces look very different once you know what JSI, Fabric, and TurboModules are. The boundary you just learned to build is the same boundary you will learn to debug.
