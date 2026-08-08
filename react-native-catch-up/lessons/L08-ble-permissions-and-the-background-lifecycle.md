# The Hard Part Nobody Warns You About — BLE, Permissions, and the Background Lifecycle

> BLE is not a phone call. It's shouting across a crowded room at someone who may have already left — and the OS decides, on its own schedule and for its own reasons, whether you're even allowed to keep shouting.

**Tier:** Advanced  ·  **Lesson handle:** can-design-a-ble-connection-lifecycle-that-survives-permissions-backgrounding-reconnection-and-partial-failure-on-both-platforms

---

## Intuition

Picture a crowded, noisy conference hall. You're trying to find one specific person — call her the OBD-II dongle — who is standing somewhere in the room, periodically shouting her name and a few facts about herself ("I'm a Bosch OBD-II adapter, firmware 4.2, here's my business card") to nobody in particular. That shouting is **advertising**. You are the phone, and you're standing at the door with your hands cupped around your ears, listening for her voice among a hundred others. That listening is **scanning**.

When you finally hear her and push through the crowd to reach her, you don't just start talking. You have to walk up, introduce yourself, and ask what she's willing to discuss — this is **connecting**, then **discovering services and characteristics**: she hands you a business card listing the topics she'll talk about (a "Vehicle Diagnostics" service) and, under each topic, the specific questions she'll answer or tell you about unprompted (characteristics — some you can `read` on demand, some she'll `notify` you about the moment something changes, like a stock ticker tapping you on the shoulder).

Now the venue's fire marshal — the OS — walks over and says: "Sir, you can't stand here shouting into a crowd without a permit, and if you leave this room, I'm going to mute you, and I might also physically remove you if the building gets crowded." That's the background lifecycle. In 2018, this whole scene didn't matter to Ben, because Hera OnSite never needed it — it was a request/response app talking to a Rails-style backend over HTTP. At FIXD, the entire product **is** this conference hall. The OBD-II sensor is the only reason AppraisalPRO exists. Getting this scene right — reliably, on two operating systems with two different fire marshals who have completely different rules — is the actual job.

## What's actually happening

### The GATT model, briefly and precisely

Bluetooth Low Energy communication is structured around **GATT** (Generic Attribute Profile). Two roles matter here:

- **Peripheral** — the device that advertises and accepts connections. FIXD's OBD-II sensor is the peripheral.
- **Central** — the device that scans and initiates connections. The phone, running your RN app, is the central.

Once connected, a peripheral exposes a hierarchy:

- **Services** — logical groupings of functionality, each identified by a UUID (e.g., a "Vehicle Diagnostics Service").
- **Characteristics** — the actual data points inside a service (e.g., "current DTC codes," "battery voltage"), each with its own UUID and a set of allowed operations: `read` (you ask, it answers once), `write` (you send it a value), and `notify`/`indicate` (it pushes you an update whenever the value changes, without you having to ask again).

That `notify` mechanic is the important architectural fact for FIXD's use case. A live diagnostic scan is a *stream* — DTC codes arriving as they're read off the vehicle bus, connection quality metrics changing in real time — not a single request/response round trip. This is the first place a mobile engineer coming from web habits gets it wrong: you don't poll a characteristic in a loop the way you'd poll a REST endpoint. You subscribe once, and the peripheral pushes.

### Why scanning and connecting are inherently unreliable

Every step in the conference-hall analogy can fail, silently, and the failure modes are different in kind from an HTTP request timing out:

- The peripheral might not be advertising right now (asleep, out of range, someone else already connected to it — many BLE peripherals only accept one central connection at a time).
- Scanning is a **radio operation with no delivery guarantee**. You might scan for ten seconds and hear nothing, not because the device isn't there, but because of RF interference, distance, or you handling advertisement packets during a duty-cycle gap.
- A connection attempt can time out, or the peripheral can accept the connection and then drop it moments later (low battery, moved out of range, its own firmware bug).
- Service and characteristic discovery — the "business card handoff" — is itself an asynchronous round trip that can fail independently of the connection succeeding.
- The **JS context can be killed while the native connection is still alive**, or the native connection can drop while the JS layer still thinks it's subscribed. State on the JS side and state on the native/radio side are two separate sources of truth that can drift apart, and reconciling them is the whole game.

None of this maps onto `fetch().then().catch()`. There is no single failure boundary. This is why senior BLE engineering is mostly about building an honest **state machine** rather than writing clever async code — you name every state the connection can actually be in, and you name every legal transition, including the ugly ones.

### The 2018 baseline, for the delta

In the Hera OnSite era, the honest baseline is: none of this existed in Ben's production experience. DWM's stack was HTTP + Twilio + a React Native UI over a C#/SQL Server backend — a request/response world. There is no "old BLE approach" to contrast against here the way [L02](./L02-hooks-and-typescript-component-layer.md) contrasts class components against hooks. This lesson isn't a delta lesson. It's new terrain, and the honest framing for the interview is exactly that: *"I haven't shipped BLE in production. Here's how I'd reason about it, and here's the lifecycle I'd design."*

### iOS: Core Bluetooth's background story

iOS's BLE stack, Core Bluetooth, has two background-relevant mechanisms that are easy to conflate but solve different problems:

**Background execution modes.** To do anything with Bluetooth while your app is backgrounded, you declare `UIBackgroundModes` in `Info.plist` — `bluetooth-central` (to keep scanning/connected as a central while backgrounded) and/or `bluetooth-peripheral` (if your app also advertises, which AppraisalPRO's phone app would not typically do). Without this entitlement, the moment the user backgrounds the app, your central manager's world goes dark: no more scan results, and existing connections are suspended by the OS on its own schedule.

**State preservation and restoration.** This is the deeper mechanism, and it's the one that answers the actual hard question: *what happens to a live BLE session when iOS kills your app to reclaim memory?* Since iOS 7, `CBCentralManager` supports being initialized with a `CBCentralManagerOptionRestoreIdentifierKey`. Opt in, and the system remembers — on your app's behalf, even after full termination — which peripherals you were scanning for, connecting to, or already connected to, and which characteristics you were subscribed to. When a relevant Bluetooth event happens later (say, the OBD-II sensor reconnects), iOS relaunches your app in the background and calls a restoration delegate method so you can pick the session back up.

This is *not* magic and it is *not* unconditional. A user who force-quits the app (swipes it away in the app switcher) or turns Bluetooth off in Settings breaks the chain — the OS will not resurrect you from that. So the honest architecture accepts: state restoration buys you resilience against the OS's own memory-pressure kills, not against the user's own explicit "no."

Also verify current at build time, because Apple's privacy requirements have tightened over the years: the app needs an `NSBluetoothAlwaysUsageDescription` string in `Info.plist` describing, in plain language, why it uses Bluetooth — this has been required since iOS 13 and remains required.

### Android: the permission model that kept changing under everyone's feet

This is the part of the platform story that's genuinely painful, and it's painful specifically because it *changed shape* three times across the exact years Ben was away from RN:

- **Android 6 (Marshmallow, 2015) onward** — runtime permissions arrived. To get useful BLE scan results, apps needed `ACCESS_COARSE_LOCATION`, later tightened toward `ACCESS_FINE_LOCATION`. This coupling was never really about location — it existed because BLE scan results can be used to infer a user's physical position from nearby beacons, so Google folded BLE scanning under the location-permission umbrella as a blunt instrument.
- **Android 10 (2019)** — background location access was split out as its own runtime prompt, adding another layer apps needed if they wanted scan results while backgrounded.
- **Android 12 (API level 31, 2021)** — this is the fix that matters most for a greenfield app in 2026. Google introduced two new runtime permissions specifically for Bluetooth: `BLUETOOTH_SCAN` and `BLUETOOTH_CONNECT` (plus `BLUETOOTH_ADVERTISE` for peripheral-role apps), decoupled from location entirely. If your `BLUETOOTH_SCAN` declaration in the manifest carries `android:usesPermissionFlags="neverForLocation"`, and you can honestly assert your app never derives physical location from scan results, you no longer need to request location permission at all just to find nearby BLE devices. For a diagnostics tool like AppraisalPRO — which cares about "is the sensor nearby and connectable," not "where is the user standing" — this is exactly the right flag to use, and being able to say so, unprompted, in an interview is a strong senior signal.

The manifest declaration looks like this on modern Android:

```xml
<uses-permission android:name="android.permission.BLUETOOTH_SCAN"
    android:usesPermissionFlags="neverForLocation" />
<uses-permission android:name="android.permission.BLUETOOTH_CONNECT" />
```

The practical consequence for an architecture doc: you can no longer write "request location permission, then scan" as a single universal code path. You need to branch on API level (or rely on a library/native module that already does), because pre-Android-12 devices still expect the old location-coupled flow, and Android 12+ devices expect the new Bluetooth-specific runtime permissions. This is a real, structural platform divergence — not a naming difference — and it's a good example of "genuinely new" rather than "renamed" for this lesson's honesty rule.

### Why this is a native-module problem, not a JS-library problem

Three structural facts push BLE work behind the SDK boundary rather than leaving it as ordinary JS application code:

1. **The connection lifecycle outlives the JS context.** A `CBPeripheral` connection or an Android `BluetoothGatt` session is native OS state. If the JS engine is torn down and recreated (which happens more often than app authors expect — backgrounding, memory pressure, a JS-side crash and recovery), the native connection can still be alive, or the OS can be mid-restoration on iOS. The source of truth for "are we actually connected" has to live natively and be *reported into* JS, not owned by JS.
2. **Backgrounding rules are OS-level, not JS-level.** `UIBackgroundModes` and Android's foreground-service requirements for sustained background BLE work are declared in native project config and enforced by native OS scheduling. No amount of JS cleverness changes what the OS will and won't let a backgrounded process do with a radio.
3. **Streaming sensor data wants an event-emitter surface, not request/response.** GATT notifications are a push model. The natural bridge for a stream of values arriving at unpredictable times, from native code into JS, is a native module that emits events (built on the same `TurboModule`/JSI-callback machinery covered in [L07](./L07-owning-the-sdk-turbomodules-and-codegen.md)) — not a promise you `await` once.

This is precisely the shape of the FIXD SDK problem statement: "build and maintain our React Native SDK, including the native modules that bridge to our iOS and Android scanning code." The scanning code — GATT operations, permission requests, background session management — is written once per platform in Swift and Kotlin. The SDK's job is to expose a clean, typed, JS-friendly surface over it: methods like `startScan()`/`connect(id)` that return promises for one-shot actions, and event subscriptions like `onDataReceived` for the notify stream — while keeping GATT UUIDs, retry policy, and platform-permission quirks *inside* the native layer where they belong, not leaking into every screen that touches the sensor.

### The ecosystem, briefly

For teams that don't want to hand-roll the entire native GATT layer, **react-native-ble-plx** (maintained under the `dotintent` org) has long been the dominant community library — it wraps Core Bluetooth and Android's BLE APIs behind a single JS API with promise-based scan/connect/read/write and observable-based notify subscriptions. As of mid-2026 it's still receiving activity, but has real gaps: it does not cleanly support the newest Expo SDK releases or the newest React Native versions on the New Architecture, and a community fork exists specifically because of that lag, itself currently looking for maintainers. `[Ben: re-verify react-native-ble-plx's New Architecture / TurboModule support status close to interview time — this space moves fast and any specific claim here should be re-checked, not repeated from memory.]`

The architectural point that matters more than any specific library's release notes: for a company whose product **is** its BLE integration, and who explicitly wants an engineer to "own the architecture" and write the native bridge, the real decision isn't "which library do we `npm install`." It's what belongs behind the SDK's own boundary — built and owned in-house, as TurboModules calling directly into Swift and Kotlin — versus what can lean on a community wrapper. A thin, well-tested off-the-shelf library might be the right call for a first version; but a company built around 130M+ OBD scans is going to want fine-grained control over retry policy, connection quality telemetry, and firmware-specific quirks that a generic library was never designed to expose. Being able to articulate *that* tradeoff — not just name the library — is the senior signal FIXD is actually screening for.

## The workflow (copy this)

When you sit down to design (or discuss) a BLE connection lifecycle for a product like AppraisalPRO, work through it in this order:

1. **Name every state the connection can be in**, as nouns, not verbs — `Idle`, `PermissionRequired`, `Scanning`, `Connecting`, `DiscoveringServices`, `Subscribed`, `Degraded`, `Reconnecting`, `Disconnected`. Resist the urge to represent connection status as a boolean.
2. **For each state, name every legal transition out of it** — including the ones nobody wants to admit exist, like "connected peripheral silently stops responding" or "user denies the permission prompt."
3. **Assign each transition a trigger and an owner** — is it triggered by a native OS callback (peripheral disconnected), a timeout you set yourself (no advertisement heard in N seconds), or a user action (tapped "cancel")? Native-owned events and app-owned timeouts need to be visually distinct in the diagram, because they fail differently.
4. **Decide what crosses the SDK boundary into JS, and in what shape.** One-shot actions (`connect`, `disconnect`) are promises. The live data stream and state-machine transitions themselves are emitted events, because JS is a *subscriber* to native BLE reality, never its owner.
5. **Write the permission-denial paths as first-class states**, not error branches bolted on afterward — `PermissionRequired` should be a state a user can sit in indefinitely (Android: denied `BLUETOOTH_SCAN`; iOS: denied Bluetooth entirely in Settings), with an explicit, honest UI for it.
6. **Only after the state machine is on paper**, decide backgrounding policy per platform — what `UIBackgroundModes` you actually need, whether you're opting into Core Bluetooth state restoration, and whether Android needs a foreground service for any sustained background scan/connect work.

## Produce the artifact

Write out, on paper or in a markdown file, a full connection-lifecycle state machine for a single OBD-II sensor session. Concretely, this week, on your own machine:

1. Draw (ASCII, or a `mermaid` `stateDiagram-v2` block, doesn't matter) the state machine with at minimum these states: `Idle → PermissionCheck → Scanning → Connecting → DiscoveringServices → Subscribed → Degraded → Reconnecting → Disconnected`, plus a `PermissionDenied` state reachable from `PermissionCheck`.
2. For every arrow, write one line naming the trigger (e.g., `Scanning → Connecting: matched peripheral heard, connect() called`; `Subscribed → Degraded: notify stream silent for 8s`; `Connecting → Scanning: connection timeout, retry with backoff`).
3. Explicitly separate an **iOS lane** and an **Android lane** on backgrounding: what `UIBackgroundModes` value(s) would you declare, would you opt into `CBCentralManagerOptionRestoreIdentifierKey`, and on Android, at what point (if any) does sustained scanning require a foreground service versus being fine as a background operation.
4. Explicitly write the two Android permission branches side by side: pre-Android-12 (location-coupled) and Android 12+ (`BLUETOOTH_SCAN`/`BLUETOOTH_CONNECT` with `neverForLocation`), and one sentence on how your code decides which branch to take.
5. Write one paragraph naming what lives behind the native SDK boundary (Swift/Kotlin, TurboModule surface) versus what JS is allowed to see, using [L07](./L07-owning-the-sdk-turbomodules-and-codegen.md)'s vocabulary.

You now have a document you could put in front of Eric Pate on day one and say "here's how I'd think about the connection lifecycle" — built from first principles, not memorized from a tutorial.

## Pitfalls

- **Treating "connected" as a boolean.** A GATT connection can exist at the OS level while your JS layer has stale or wrong beliefs about it, especially across a JS context reload. Model it as a state machine or you will chase ghost bugs.
- **Polling a `notify` characteristic like a REST endpoint.** If you find yourself writing a `setInterval` that calls `read()` on a characteristic that supports `notify`, stop — you've reinvented push notifications badly and you're draining the peripheral's battery and the radio channel for no reason.
- **Requesting Android location permission unconditionally in 2026.** If your app never derives physical location from scan results, requesting `ACCESS_FINE_LOCATION` anyway (out of habit, or because a five-year-old tutorial said to) is both an unnecessary privacy overreach and a worse App Store/Play Store review posture. Use `neverForLocation` on Android 12+ and branch for older OS versions.
- **Assuming iOS state restoration means "my app never really dies."** It resurrects your central manager's *native* state after an OS-initiated kill under specific conditions. It does not survive a user force-quit, and it does not mean your JS-side application state comes back — you still have to reconcile.
- **Building the whole GATT layer in JS "for speed," then discovering backgrounding doesn't work.** Because backgrounding permissions and lifecycle are native-OS concepts, a pure-JS BLE implementation (even one riding on a JS Bluetooth Web API polyfill) will hit a wall the first time the app needs to survive being backgrounded. This needs a native module from day one, not as a later "port to native" migration.
- **Silently swallowing partial failures.** A connection that succeeds but whose service-discovery step fails, or a subscription that silently stops delivering notifications, needs its own named state (`Degraded` above) — don't let it masquerade as `Subscribed` just because the initial handshake worked.
- **Bluffing BLE experience Ben doesn't have.** The honest move in an interview is not to imply Hera OnSite touched Bluetooth (it didn't) — it's to show up with exactly this kind of from-scratch state machine and reasoning, and say plainly that this is new terrain he's built real understanding of, not claimed history. See [L10](./L10-the-honest-narrative.md) for how to say this out loud without hedging it into mush.

## Terms used

- **GATT (Generic Attribute Profile)** — the data-organization model BLE peripherals expose their functionality through: services containing characteristics.
- **Peripheral / Central** — peripheral advertises and is connected to; central scans and connects. The phone is always the central for AppraisalPRO's use case.
- **Service** — a UUID-identified logical grouping of related characteristics on a peripheral.
- **Characteristic** — a UUID-identified individual data point on a peripheral, supporting some combination of `read`, `write`, and `notify`/`indicate`.
- **Notify / Indicate** — the peripheral pushes updated characteristic values to a subscribed central, rather than the central polling.
- **Advertising** — a peripheral periodically broadcasting its presence and basic identifying data before any connection exists.
- **Core Bluetooth** — Apple's iOS/macOS framework for BLE central and peripheral roles.
- **State preservation and restoration** — Core Bluetooth's mechanism (opt-in via `CBCentralManagerOptionRestoreIdentifierKey`) for the OS to remember and later resurrect a BLE session across an OS-initiated app termination.
- **`UIBackgroundModes`** — the `Info.plist` declaration of which background execution categories (e.g., `bluetooth-central`) an iOS app is entitled to use.
- **`BLUETOOTH_SCAN` / `BLUETOOTH_CONNECT` / `BLUETOOTH_ADVERTISE`** — the Android 12+ (API 31+) runtime permissions for Bluetooth operations, decoupled from location when declared with `neverForLocation`.
- **`neverForLocation`** — a manifest flag on `BLUETOOTH_SCAN` asserting the app never derives physical location from BLE scan results, exempting it from the location-permission requirement.
- **Foreground service (Android)** — an Android mechanism for running sustained background work (potentially including BLE operations) with a persistent, user-visible notification, required in some circumstances for background-restricted operations.
- **react-native-ble-plx** — the long-standing community React Native BLE library wrapping Core Bluetooth and Android BLE behind a shared JS API.

## Going deeper

- [L07 — Owning the SDK: TurboModules and Codegen](./L07-owning-the-sdk-turbomodules-and-codegen.md) — the native-module mechanics this lesson's SDK boundary is built on.
- [L09 — Greenfield Architecture and Shipping in 2026](./L09-greenfield-architecture-and-shipping.md) — where this connection-lifecycle design slots into a full app architecture doc.
- [L10 — The Honest Narrative](./L10-the-honest-narrative.md) — how to talk about this rung's real limits (no shipped BLE history) without either hiding it or over-apologizing for it.
- [React Native — full ladder](../../react-native/_index.md) — general RN fundamentals this lesson assumes.
- [Mobile Release and App Store](../../mobile-release-and-app-store/_index.md) — background-mode entitlements and permission strings also matter at App Store/Play Store review time; see that guide for the shipping side.
- Apple's Core Bluetooth background processing documentation and Android's official Bluetooth permissions page are both living documents — re-check them close to the interview rather than trusting this lesson's snapshot of them.

> ## Common misconception
> "I'll just use `react-native-ble-plx` and the permission stuff is basically handled for me." A BLE library can request the *right* permissions for you, but it cannot decide your product's permission *policy* — whether you can honestly claim `neverForLocation`, what your background-mode entitlement should be, how you reconnect after a `Degraded` state, or what belongs behind your own SDK boundary versus what's generic. Those are architecture decisions a senior engineer owns; the library is plumbing underneath them.

## Check yourself

<details>
<summary>Why can't you just poll a BLE characteristic on an interval instead of subscribing to notify?</summary>

You technically can for `read`-only characteristics, but for anything that supports `notify`, polling wastes battery and radio bandwidth reproducing a push mechanism the peripheral already offers for free, and it introduces latency between when a value actually changes and when your poll happens to catch it. Subscribe once; let the peripheral tell you.
</details>

<details>
<summary>What's the practical difference between the pre-Android-12 and Android-12+ permission models for BLE scanning?</summary>

Before Android 12, BLE scanning was folded under location permissions (`ACCESS_COARSE_LOCATION`/`ACCESS_FINE_LOCATION`) because scan results could reveal physical position. Android 12 introduced dedicated `BLUETOOTH_SCAN`/`BLUETOOTH_CONNECT` runtime permissions; declaring `BLUETOOTH_SCAN` with `usesPermissionFlags="neverForLocation"` lets an app that genuinely doesn't use scan results for location skip requesting location permission entirely. A production app supporting both OS eras needs to branch its permission-request flow by API level.
</details>

<details>
<summary>Does iOS Core Bluetooth state restoration mean your app effectively never gets killed while connected to a BLE peripheral?</summary>

No. It means that if the *system* kills your app for memory reasons while it holds live Core Bluetooth state, the system can relaunch the app in the background and call a restoration delegate method to resume that state, provided you opted in with a restoration identifier and declared `bluetooth-central` in `UIBackgroundModes`. It does not survive a user force-quitting the app, and your JS-side application state still needs to be reconciled on restoration — the native connection object being alive again is not the same as your UI knowing what to do with it.
</details>

<details>
<summary>Why does GATT communication push BLE handling behind a native-module boundary rather than living as plain JS?</summary>

Three reasons: the connection's real state lives in native OS objects that can outlive or be inconsistent with the JS context; backgrounding permissions and execution modes are declared and enforced natively, not in JS; and the `notify` mechanic is a native push stream that maps onto a native-module event emitter, not a request/response call. JS should be a subscriber to a native-owned BLE reality, not its owner.
</details>

## TL;DR

BLE is fundamentally an asynchronous, failure-prone, native-OS-owned process — a peripheral shouting into a room you may or may not be listening to, followed by a connection whose real state lives outside your JS context. Model it as an explicit state machine (`Scanning → Connecting → DiscoveringServices → Subscribed → Degraded → Reconnecting`, with permission-denial as a first-class state), not a boolean. iOS gives you Core Bluetooth's background modes and opt-in state preservation/restoration, bounded by real limits (no survival across a user force-quit). Android's permission model for BLE genuinely changed shape — location-coupled before Android 12, dedicated `BLUETOOTH_SCAN`/`BLUETOOTH_CONNECT` with a `neverForLocation` escape hatch from Android 12 onward — and a real app has to branch for both eras. Because the connection lifecycle, backgrounding rules, and the `notify` push stream are all native concerns, this belongs behind a native-module SDK boundary (TurboModules calling into Swift and Kotlin), exactly the shape of the SDK FIXD wants owned. Ben has no shipped BLE production history — this lesson exists to build the real reasoning from scratch, not to manufacture a claim he can't back up.
