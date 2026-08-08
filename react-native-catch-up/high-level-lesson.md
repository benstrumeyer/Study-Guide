# React Native Catch-Up: The Seven-Year Gap, Voice Edition

> One file, ten parts. Paste this whole thing into a mobile chat and talk through it out loud — ask it to
> quiz you, explain a part back to you, or go deeper on anything. It's self-contained: you don't need the
> other lesson files to get the full 2018-to-2026 picture.

**Why this exists:** you're prepping for a Senior Engineer, React Native role at FIXD Automotive — a
~35-40 person, bootstrapped Atlanta company (10 engineers, CTO Eric Pate, founded 2014/15 by Georgia Tech
grads) that makes an OBD-II car-diagnostics sensor. You'd own **AppraisalPRO**, a B2B mobile app for used-car
dealers: plug in the sensor, scan the car, get a repair-cost estimate back, so the dealer can price a trade-in
fairly. It launched from stealth in June 2024, built on FIXD's base of 130 million-plus OBD scans across
5 million-plus vehicles. The job wants someone to "own the architecture of a greenfield mobile app," build the
React Native SDK including the native modules that bridge to the iOS and Android scanning code, and lists
"5+ years building and shipping production React Native apps" as a key skill, plus Bluetooth/BLE experience,
native module/TurboModule development bridging to Swift or Kotlin, Ruby on Rails backend exposure, and comfort
with AI coding tools.

**The honest math:** your only production React Native experience is Hera OnSite, a job-tracking-and-billing
app you built at DWM Comprehensive Facility Solutions between February 2018 and June 2019 — about a year and
a half, as one of two engineers who owned all of DWM's B2B software (the rest of that stack was React, C#
.NET, ASP.NET MVC, SQL Server, Jenkins, IIS, and Twilio). You have not shipped React Native code since June
2019. That's a seven-year gap against a "5+ years" bar you don't technically meet. This guide's job is to
close the *technical* gap — so you can talk fluently about everything that changed — and to arm you with an
honest way to talk about the *experience* gap. It is not a script for pretending the gap doesn't exist. If you
catch yourself wanting to fudge a number or imply Hera OnSite was bigger than it was, stop — Part 10 covers
exactly how to handle this in the room.

A note on precision: React Native moves fast, and some version numbers below may have ticked forward again by
the time you read this. Treat the *shape* of each change (bridge → JSI, class components → hooks, bare RN →
Expo-first, Redux → Zustand + TanStack Query) as durable. Treat specific version numbers as "true as of when
this was written," worth a quick sanity-check if it matters in the moment.

---

## Part 1 [Beginner]: The Seven-Year Gap — Mapping What Actually Changed

**Lesson handle:** you can draw the 2019-to-2026 delta timeline from memory and point to exactly where your
own knowledge stops.

### Intuition

Picture React Native in June 2019 as a house you moved out of. Seven years later you're moving back in. The
street address is the same — components, `View`, `StyleSheet` — but someone gutted the plumbing, rewired the
electrical, and knocked out a wall you used to lean on. Touch things the way you remember and you'll get a
shock. This guide is the inspection report before you touch anything.

### What's actually happening

When you left, in mid-2019, this was the world: class components were the default (though hooks had just
shipped in React Native 0.59, March 2019 — you brushed past this at the tail of your tenure, but didn't build
muscle memory with it). JS-to-native communication went through "the bridge" — an asynchronous, serialized,
batched message-passing system. Every prop update, every native call, got JSON-stringified, thrown over the
bridge, and parsed on the other side. It worked, but was slow for high-frequency things like scroll-linked
animations or camera frame processing, and made native modules clunky to author. There was no Hermes yet
(Facebook's own JS engine, announced July 2019 — the month after you left). There was a hard fork between
"bare React Native" (full native-code access) and "Expo" (a managed layer that hid native code entirely,
meaning Expo apps genuinely couldn't do custom Bluetooth work). Redux plus redux-thunk or redux-saga was the
default answer to state management. React Navigation existed in an early form.

Here is the honest shape of everything that changed underneath that address, roughly in order:

1. **2019–2020:** Hooks become the normal way to write components. Hermes ships as an opt-in engine.
2. **2021–2023:** The "New Architecture" — JSI (a synchronous C++ layer replacing the async bridge), Fabric
   (the new renderer), TurboModules (the new native-module system), and Codegen (generates typed glue between
   JS and native from a spec you write) — is built and made available, opt-in, alongside the old bridge. Expo
   ships "prebuild" and config plugins, quietly killing the bare-vs-managed divide: custom native code *and*
   Expo's tooling, together.
3. **October 2024, RN 0.76:** the New Architecture becomes the **default** for new projects — the version
   where it stops being a special opt-in and becomes just "how React Native works."
4. **October 2025, RN 0.82:** the old bridge is **removed entirely**. No opt-out flag, no
   `newArchEnabled=false` escape hatch. A library never updated for the New Architecture breaks your build.
5. **Along the way:** Redux gets displaced by Zustand (client-side state) plus TanStack Query (server state —
   cache, retries, refetch-on-focus, built in). React Navigation moves through major versions toward
   native-feel navigation primitives. Reanimated reaches a major version requiring the New Architecture
   outright. FlashList, built by Shopify, becomes the answer for large scrolling lists once `FlatList` shows
   jank, by recycling rendered rows instead of destroying and recreating them.

So: you left right as hooks arrived and Hermes was announced. Everything from "the bridge is going away"
onward — most of the substantive architectural change — happened entirely in your gap. That's the scope of
what Parts 2 through 9 cover.

### The workflow (copy this)

When you're orienting yourself in *any* unfamiliar-feeling piece of 2026 React Native, ask these three
questions in order:

1. **Is this a New Architecture concept?** (JSI, Fabric, TurboModules, Codegen) — if yes, it postdates you
   entirely; treat it as genuinely new material.
2. **Is this a library-layer swap?** (Redux → Zustand/TanStack Query, navigation, `Animated` → Reanimated,
   `FlatList` → FlashList) — if yes, the *concept* is familiar; only the tool changed. Learn the new API
   surface, not the underlying problem.
3. **Is this a component-layer or tooling concept?** (hooks, TypeScript, Expo prebuild/EAS) — you had a few
   months' exposure at most; budget real learning time, but the mental model isn't foreign once you see it.

### Produce the artifact

Out loud, without looking anything up: name one thing from each of the three buckets above, and say one
sentence on why it exists (what problem it solves). If you can do six sentences total, you've internalized the
map.

### Pitfalls

- Don't assume "I used React Native for a year and a half" and "I've used modern React Native" are the same
  claim — they aren't, and conflating them is the exact overstatement Part 10 warns against.
- Don't treat every unfamiliar term as equally deep. Fabric is a genuine architectural rewrite; FlashList is
  "FlatList, but faster." They deserve different amounts of study time.

### Terms used

- **Bridge** — the old async JSON-serialized JS↔native communication layer, removed in RN 0.82.
- **New Architecture** — the JSI/Fabric/TurboModules/Codegen system, default since RN 0.76.
- **Hermes** — Meta's own JavaScript engine for React Native, built for fast startup on mobile.

### Going deeper

The full technical breakdown of the New Architecture pieces lives in [../../react-native/_index.md](../react-native/_index.md)
(its L08 teaches JSI/TurboModules/Fabric from first principles). Parts 3–4 below give you the version tuned
for someone who already knows the *old* bridge system and just needs the delta.

## Check yourself

<details><summary>What are the four pieces of the New Architecture, and what did each replace?</summary>

JSI replaced the async bridge (sync C++ communication layer). Fabric replaced the old UI manager/renderer.
TurboModules replaced the old native-module system. Codegen replaced hand-written bridging glue by generating
typed code from a spec.
</details>

<details><summary>Which RN version made the New Architecture the default, and which version removed the old bridge entirely?</summary>

0.76 (October 2024) made it default. 0.82 (October 2025) removed the old bridge with no opt-out.
</details>

---

## Part 2 [Beginner]: Hooks and TypeScript — The Component Layer He Missed by Three Months

**Lesson handle:** you can rewrite a 2018-era class component with lifecycle methods into a typed hooks
function component, and explain why the mental model changed, not just the syntax.

### Intuition

A class component is a filing cabinet: state lives in labeled drawers (`this.state`), and you have fixed forms
to fill out at fixed moments — `componentDidMount` when the cabinet is first placed in the room,
`componentDidUpdate` whenever a drawer changes, `componentWillUnmount` when the cabinet gets hauled away. Hooks
throw out the filing cabinet. A function component is more like a recipe that gets re-read from the top every
time an ingredient changes, and `useEffect` is a sticky note on the recipe that says "also do this side thing
whenever these specific ingredients change." It's not a reorganization of the same furniture — it's a
different way of thinking about "what does this component do over time."

### What's actually happening

In your DWM-era code, a stateful component looked like this:

```js
class JobDetail extends React.Component {
  constructor(props) {
    super(props);
    this.state = { job: null, loading: true };
  }
  componentDidMount() {
    fetchJob(this.props.jobId).then(job => this.setState({ job, loading: false }));
  }
  componentDidUpdate(prevProps) {
    if (prevProps.jobId !== this.props.jobId) {
      this.setState({ loading: true });
      fetchJob(this.props.jobId).then(job => this.setState({ job, loading: false }));
    }
  }
  render() {
    if (this.state.loading) return <ActivityIndicator />;
    return <Text>{this.state.job.title}</Text>;
  }
}
```

Notice the bug-prone part: the fetch logic is duplicated between mount and update, and it's easy to forget one
of the two spots when the fetch logic changes. In 2026 hooks-plus-TypeScript style:

```tsx
type Job = { id: string; title: string };

function JobDetail({ jobId }: { jobId: string }) {
  const [job, setJob] = useState<Job | null>(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    let cancelled = false;
    setLoading(true);
    fetchJob(jobId).then(j => {
      if (!cancelled) { setJob(j); setLoading(false); }
    });
    return () => { cancelled = true; };
  }, [jobId]);

  if (loading || !job) return <ActivityIndicator />;
  return <Text>{job.title}</Text>;
}
```

The fetch logic exists in exactly one place — `useEffect` re-runs it automatically whenever `jobId` changes,
because `jobId` is in the dependency array. That array is the whole mental model: "re-run this effect whenever
any of these values differ from last render." Get it wrong (omit something you read inside the effect) and you
get stale-closure bugs — the effect keeps using an old value because React was never told to re-run it. This
is the single most common hooks mistake, and ESLint's `react-hooks/exhaustive-deps` rule exists to catch it.

The cleanup function (`return () => { cancelled = true }`) replaces `componentWillUnmount` — it runs before
the next effect fires *and* on unmount, closing race conditions like "user navigated away before the fetch
resolved, don't call `setJob` on an unmounted component."

TypeScript is the other half of the shift. In 2018-2019 RN codebases, PropTypes (a runtime prop-checker) was
the closest thing to type safety, and it only caught mistakes at render time. By 2026, TypeScript is the
default for new React Native projects — Expo's templates are TypeScript-first — catching a `jobId` typed
`number` instead of `string` at compile time. The practical skill isn't "know TypeScript syntax" so much as
"type props, state, and API responses so the compiler catches mismatches you used to catch at runtime, or not
at all."

Other hooks worth fluency in: `useState` (the drawer, a `let`-like binding tied to a render), `useEffect` (the
sticky note for side effects), `useMemo` (cache an expensive calculation unless its inputs changed),
`useCallback` (cache a function reference — mostly to avoid re-triggering effects or child re-renders that
depend on referential equality), and `useRef` (a mutable box surviving re-renders without triggering one — the
modern replacement for instance variables like `this.someTimer`).

### The workflow (copy this)

When you hit a class component in old code (or in your own memory) and need the hooks equivalent:

1. Every `this.state.x` becomes a `useState` pair: `const [x, setX] = useState(initial)`.
2. Every read of `this.props` becomes a destructured function argument.
3. `componentDidMount` logic and the *matching* `componentDidUpdate` logic for the same concern merge into one
   `useEffect`, with the changing values it depends on listed in the dependency array.
4. `componentWillUnmount` logic becomes the function returned from that `useEffect`.
5. Type the props with an inline type or interface; type `useState` generics where the initial value doesn't
   make the type obvious (`useState<Job | null>(null)`, not `useState(null)`).

### Produce the artifact

Say out loud: "a `useEffect` with an empty dependency array runs ___, one with `[x]` runs ___, and one with no
array at all runs ___." (Answers: once, on mount only / whenever `x` changes between renders / after every
single render, which is almost always a bug if it does anything expensive or has side effects.)

### Pitfalls

- Forgetting a value in the dependency array — the classic stale-closure bug where an effect keeps a variable
  frozen from whenever it last ran.
- Treating `useEffect` as a religious requirement for anything on mount — if you can compute a value straight
  from props/state during render, do that instead of stuffing it into an effect that calls `setState`.

### Common misconception

> "Hooks are just class components with different syntax." No — the *lifecycle* framing (mount/update/unmount
> as separate buckets) is gone. Hooks reframe everything around "what should happen when these specific values
> change," why one `useEffect` can replace logic once split across two class methods.

### Terms used

- **Stale closure** — a function (like an effect callback) that captured an old value from a previous render
  because it wasn't told to re-run when that value changed.
- **Dependency array** — the second argument to `useEffect`/`useMemo`/`useCallback` listing what should trigger
  a re-run.

### Going deeper

[../../react/_index.md](../react/_index.md) and [../../typescript/_index.md](../typescript/_index.md) cover hooks and TypeScript
in general React depth — this section is scoped to what changed for *you specifically* between 2018 and 2019.

## Check yourself

<details><summary>Why does the hooks version of JobDetail above not have the "duplicated fetch logic in two places" bug the class version has?</summary>

Because one `useEffect` with `[jobId]` as its dependency handles both "first render" and "jobId changed" —
there's no separate mount vs. update code path to keep in sync.
</details>

---

## Part 3 [Novice]: Why the Bridge Died — JSI, Fabric, TurboModules, and Codegen

**Lesson handle:** you can explain to a CTO what was wrong with the 2018 bridge and what JSI replaced it with,
without reciting marketing copy.

### Intuition

The old bridge was like two people in separate rooms passing notes under the door — every note has to be
written out in full sentences (serialized to JSON), slid under the door (sent across the bridge), and read
back out (deserialized) before either side can act on it. It's asynchronous by nature: you can't get an
instant answer, you can only send a note and wait for a note back. JSI knocks the door down. JS and native code
now share the same room and can call each other's functions directly and synchronously, the way two objects in
the same process normally do.

### What's actually happening

**JSI (JavaScript Interface)** is a C++ layer that lets JavaScript hold direct references to native C++
objects and call methods on them synchronously — no serialization, no queue, no waiting for a batch. This is
the foundational change; Fabric and TurboModules are both built on top of it.

**Fabric** is the new renderer. In the bridge era, a component-tree change computed a new "shadow tree" on the
JS side and threw the whole diff over the bridge for native to apply, asynchronously. Fabric puts the shadow
tree in C++, shared between JS and native via JSI, so layout and commit happen synchronously and native code
reads current tree state directly instead of waiting for a bridge message — this is what makes measuring a
view's layout, or syncing a native gesture with a JS-driven animation, dramatically less janky.

**TurboModules** replace the old native-module system. In 2018-2019, every native module was eagerly loaded at
startup whether used or not, and every call went through the same JSON-serialize-and-queue pipeline as
everything else. TurboModules are lazily loaded (only initialized the first time JS calls into them) and,
sitting on JSI, calls can be synchronous when needed.

**Codegen** makes TurboModules and Fabric components type-safe and consistent between JS and native. You write
a TypeScript (or Flow) spec describing a native module's interface, and Codegen generates the actual
C++/Objective-C++/Java glue at build time. Real shift in authoring: in 2018 you hand-wrote bridging boilerplate
on both sides and hoped the types matched. In 2026 you write one spec file and the boilerplate is generated,
so a mismatch is a build error instead of a runtime crash.

Concretely, a 2026 TurboModule spec file looks something like this:

```ts
// NativeCarScanner.ts
import type { TurboModule } from 'react-native';
import { TurboModuleRegistry } from 'react-native';

export interface Spec extends TurboModule {
  startScan(deviceId: string): Promise<void>;
  getLatestReading(): { code: string; description: string } | null;
}

export default TurboModuleRegistry.getEnforcing<Spec>('CarScanner');
```

Codegen reads that spec and generates the native-side interface you implement in Swift/Kotlin (covered in
depth in Part 7). This is directly relevant to the FIXD role — "build and maintain our React Native SDK,
including the native modules that bridge to our iOS and Android scanning code" is describing exactly this
spec-to-native workflow.

### The workflow (copy this)

When asked "what changed architecturally," give the chain in order, cause to effect:

1. JSI replaces the async bridge with direct, synchronous JS-to-native object references.
2. Fabric uses JSI to put the shadow tree somewhere both JS and native can read it synchronously — that's
   what kills the render-diff-serialize-send round trip.
3. TurboModules use JSI so native modules can be lazily loaded and called synchronously when needed, instead
   of all-loaded-at-startup and always-async.
4. Codegen generates the typed glue between a TypeScript spec and the native implementation, so the interface
   is enforced at build time instead of trusted at runtime.

### Produce the artifact

In one breath, answer: "what specifically was slow about the old bridge, and which New Architecture piece
fixes it?" (Async round-trip per call → JSI. Whole-tree diffing over the bridge → Fabric's shared shadow tree.
Every module loaded eagerly → TurboModules' lazy loading.)

### Pitfalls

- Don't describe the New Architecture as "just faster" without saying *why* — interviewers push on mechanism,
  not marketing adjectives.
- Don't confuse Fabric (the renderer) with Codegen (the code-generation tool) — different problems.
- As of RN 0.82 there is no opt-out — don't frame this as a 2026 greenfield choice; it's simply how RN works.

### Terms used

- **Shadow tree** — the intermediate representation of your component tree used for layout calculation before
  it's committed to actual native views.
- **Lazy loading (TurboModules)** — a native module is only initialized the first time JS calls into it, not
  at app startup.

### Going deeper

[../../react-native/_index.md](../react-native/_index.md) L08 builds JSI/Fabric/TurboModules from scratch with more native-code
detail. Part 7 below picks this up specifically for authoring the FIXD-style scanning SDK.

## Check yourself

<details><summary>What specific problem does JSI solve that Fabric and TurboModules both depend on?</summary>

JSI lets JS hold direct, synchronous references to native C++ objects instead of communicating through an
async serialized bridge. Fabric uses this to share the shadow tree; TurboModules use it for synchronous,
lazily-loaded native calls.
</details>

---

## Part 4 [Novice]: The Runtime Underneath — Hermes, Bridgeless, and a New Performance Model

**Lesson handle:** you can reason about startup time and frame drops using the 2026 runtime model rather than
2018 bridge heuristics.

### Intuition

In the bridge era, performance problems mostly lived in one place: "something is waiting on a bridge round
trip." In 2026, the runtime itself changed underneath you, so the performance questions shifted from "is the
bridge congested" to "did Hermes precompile this, and is anything falling back onto the old bridge-shaped
patterns even though the bridge is gone."

### What's actually happening

**Hermes** is Meta's own JavaScript engine, purpose-built for mobile — announced the month after you left DWM.
Its headline feature is bytecode precompilation: instead of shipping raw JS source parsed on every launch,
Hermes compiles JS to bytecode ahead of time (at build), so startup only loads and runs bytecode — a
meaningfully different profile than the old JSC (JavaScriptCore) default. Hermes has been RN's default engine
for a while, and by 2026 it's simply assumed.

**"Bridgeless"** describes RN's runtime once the async bridge is fully gone (since RN 0.82 removed it
outright, this is just "how it works now"). The practical performance consequence: you stop reasoning about
"batch these bridge calls together," because there's no batched async queue to optimize around. What matters
instead: is expensive synchronous work blocking the JS thread; are native modules actually lazy-loading via
TurboModules or eagerly initializing anyway; is list rendering (Part 6) recycling views or destroying/
recreating them.

For a BLE-heavy app like AppraisalPRO, this matters concretely: real-time sensor data streaming over Bluetooth
used to risk bridge congestion (dozens of readings per second all serialized and queued). With JSI-based
synchronous calls, high-frequency native-to-JS data doesn't fight a serialization queue the same way — though
you still have to avoid flooding the JS thread with more updates than the UI can render (throttling/batching
is still your job, just not fighting the bridge to do it).

### The workflow (copy this)

When diagnosing a performance issue in 2026 RN, check in this order:

1. Is expensive synchronous work blocking the JS thread (heavy computation in a render path, a big JSON parse,
   a non-virtualized huge list)?
2. Is a native module doing eager, expensive initialization at startup instead of lazy TurboModule init?
3. Is Hermes bytecode precompilation actually enabled (it should be, by default, but verify in the build
   config if something looks like source is being parsed at runtime)?
4. Is a high-frequency data stream (sensor data, scroll position, gesture tracking) updating JS state faster
   than the UI can usefully re-render, regardless of how fast the underlying transport now is?

### Produce the artifact

State in one sentence what changed about *where* you'd look for a startup-time regression, 2026 versus 2019.
(2019: the bridge queue or JSC parsing raw source. 2026: JS-thread-blocking work, an eagerly initialized
native module, or — rarely, since it's default — a Hermes precompilation misconfiguration.)

### Pitfalls

- Don't diagnose a 2026 perf issue by reaching for "bridge congestion" — that vocabulary retired with the bridge.
- Don't assume "New Architecture" automatically means "fast" — a flooded state-update loop from a Bluetooth
  stream can still overwhelm the JS thread even with JSI's synchronous calls; the transport got faster, your
  app's update discipline still matters.

### Terms used

- **Hermes** — Meta's JS engine for React Native; precompiles to bytecode for faster startup.
- **Bridgeless** — describes RN's runtime once it no longer relies on the old async bridge at all (the norm
  since the bridge's removal in 0.82).

### Going deeper

[../../react-native/_index.md](../react-native/_index.md) covers Hermes internals and profiling tools in more depth than this
orientation needs.

## Check yourself

<details><summary>What's the headline performance feature of Hermes, and what problem does it solve?</summary>

Ahead-of-time bytecode precompilation — app startup loads and runs bytecode instead of parsing raw JS source
on every launch.
</details>

---

## Part 5 [Intermediate]: The Expo Renaissance — Prebuild, Config Plugins, EAS, and the Death of a False Binary

**Lesson handle:** you can make and defend a greenfield toolchain decision for an app that must ship custom
native BLE code.

### Intuition

In 2018-2019, "Expo or bare React Native" was a real fork in the road, like choosing between a rental car
(Expo — convenient, but you can't pop the hood) and buying your own car (bare RN — full access, but you're on
the hook for maintenance). By 2026 that fork is mostly gone. Expo built a garage door into the rental car:
"prebuild" generates the actual native iOS/Android project folders on demand, so you get Expo's tooling *and*
full native code access whenever you need it.

### What's actually happening

**Prebuild** is the mechanism that killed the false binary. Instead of Expo hiding the native `ios/` and
`android/` folders permanently (the old "managed workflow"), `expo prebuild` generates those folders from your
app config plus any installed config plugins, on demand. You can add custom native code, custom Swift/Kotlin
modules, whatever you need — and to regenerate the native folders (say, after upgrading Expo), you re-run
prebuild instead of hand-reconciling merge conflicts in native project files.

**Config plugins** make this maintainable for third-party native dependencies: instead of manually editing
`Info.plist`, `AndroidManifest.xml`, or Xcode settings every time a library needs a permission or native SDK
hook, a config plugin declares those changes in JS/JSON, and prebuild applies them deterministically. For a
BLE sensor SDK, this is exactly the mechanism for declaring Bluetooth permissions across both platforms'
manifests in one place instead of hand-maintaining two native codebases.

**EAS (Expo Application Services)** is Expo's cloud build/submit/update platform — it replaced "you need a Mac
to build iOS locally" for teams that don't want to maintain build infra. EAS Build supports build caching that
cuts clean build times meaningfully, and "EAS Update" handles over-the-air JS updates to already-shipped apps
(OTA and store submission live in [../../mobile-release-and-app-store/_index.md](../mobile-release-and-app-store/_index.md) — not re-taught here).

**The practical decision for a greenfield BLE-scanning app like AppraisalPRO:** you'd almost certainly start
from Expo's tooling (prebuild + EAS) rather than truly bare React Native, *specifically because* prebuild no
longer forces a tradeoff between Expo's dev-experience/build tooling and custom native BLE code — you get
both. What still matters is whether a given native BLE library ships as a config-plugin-compatible package or
whether you'll be hand-authoring native modules yourself (Part 7-8 territory) — a question about the specific
library, not Expo-versus-bare as a philosophy.

### The workflow (copy this)

When defending a toolchain choice for a greenfield native-heavy app:

1. Start from Expo's tooling by default in 2026 — the old "Expo can't do native code" objection is stale.
2. Confirm whether native dependencies (BLE library, etc.) ship config plugins; if not, write one or hand-edit
   after prebuild — still less painful than bare RN was in 2019.
3. Use EAS for build/submit unless there's a concrete reason to self-host (compliance, cost at scale, a build
   environment EAS doesn't support).
4. Treat "prebuild" as a regeneratable artifact, not a hand-edited source of truth — check in app config and
   plugins, not necessarily every native file (teams vary; know your project's convention).

### Produce the artifact

Say out loud, in two sentences: why the 2019 "Expo vs. bare RN" framing is outdated, and what specifically
replaced it as the actual decision point for a BLE-heavy greenfield app.

### Pitfalls

- Don't answer "would you use Expo for a BLE app" with a flat no — that's a 2019 answer to a question the
  ecosystem has since made obsolete.
- Don't imply Expo apps still can't touch native code — the single most out-of-date thing you could say here.

### Common misconception

> "Expo is for simple apps, bare RN is for serious/native-heavy apps." Roughly true in 2018-2019. Since
> prebuild, it's not a capability distinction anymore, just a tooling preference — serious, native-heavy
> greenfield apps commonly start from Expo's tooling now precisely because prebuild removed the capability gap.

### Terms used

- **Prebuild** — generates native `ios/`/`android/` project folders from your Expo config, on demand.
- **Config plugin** — declares native project changes (permissions, manifest entries, native SDK hooks) in
  JS/JSON so prebuild applies them deterministically.
- **EAS** — Expo's cloud build/submit/update platform.

### Going deeper

[../../mobile-release-and-app-store/_index.md](../mobile-release-and-app-store/_index.md) covers EAS build/submit and OTA updates in
shipping depth.

## Check yourself

<details><summary>What specific mechanism killed the "Expo can't do custom native code" limitation?</summary>

`expo prebuild`, which generates the actual native iOS/Android project folders on demand from your config, so
you get full native code access without giving up Expo's tooling.
</details>

---

## Part 6 [Intermediate]: The Library Layer Reset — Navigation, Server State, Animation, and Lists

**Lesson handle:** you can name the 2026 default library for each major concern and explain what it displaced
and why.

### Intuition

Four different rooms in the house got new furniture, and each swap was solving a real complaint people had
about the old furniture — this isn't churn for its own sake.

### What's actually happening

**Server state: Redux/redux-thunk → TanStack Query, with Zustand for client state.** Redux's original sin was
never "state management" in the abstract — it was that people used it for *everything*, including data that
came from a server and needed caching, retries, and refetch-on-focus logic Redux gave no help with (you
hand-wrote all of that in thunks/sagas). TanStack Query is purpose-built for that: give it a query key and a
fetch function, and it handles caching, dedup of in-flight requests, retries, and refetch-on-focus
automatically. Zustand picks up the smaller remaining job — genuinely client-side state (is a modal open, what's
the current form draft) — with a tiny API and none of Redux's action/reducer/dispatch ceremony. The 2026
default pairing is TanStack Query for anything server-sourced, Zustand for everything else.

**Navigation: React Navigation, several majors later.** Same name you'd remember, but it's moved through
multiple major versions, with the current line pushing toward native-feeling navigation primitives (native
bottom tabs, native stack transitions) rather than JS-reimplemented ones — navigation indistinguishable from a
fully native app's, which matters for a polished B2B tool dealers use daily.

**Animation: `Animated` → Reanimated.** RN's built-in `Animated` API had a real limitation: animation logic
ran on the JS thread, so a busy JS thread (a network response, a big re-render) could stutter it. Reanimated
runs animation logic on the UI thread directly, decoupled from JS thread congestion — worklets (functions
marked to run on the UI thread) let you write gesture-driven or physics-based animation that stays smooth even
when JS is busy. Reanimated's current major version requires the New Architecture outright — old-architecture
apps are stuck on an earlier, unmaintained release, itself an argument for "no reason to be on old
architecture in 2026."

**Lists: `FlatList` → FlashList (for large lists).** `FlatList` is still the default and fine for short-to-
medium lists. FlashList, built by Shopify's React Native team, is a recycler-pattern list — it reuses already-
rendered row components instead of destroying and recreating them as you scroll, the same idea Android's
`RecyclerView` and iOS's `UITableView` cell reuse have always used natively. 2026 guidance roughly: `FlatList`
for small-to-medium lists, FlashList once you see real jank or large datasets (low hundreds of items and up),
LegendList for teams pushing the absolute limit.

### The workflow (copy this)

When asked "what would you use for X" in a 2026 greenfield app, answer in this shape: name the current default,
name what it replaced, name the *specific complaint* about the old tool that the new one fixes. That third part
is what separates "I read a blog post" from "I understand why this happened":

- Server state → TanStack Query (replaced hand-rolled Redux thunks; fixes: no built-in caching/retry/refetch).
- Client state → Zustand (replaced Redux for non-server state; fixes: action/reducer/dispatch ceremony for
  simple state).
- Navigation → React Navigation, current major (replaced earlier RN Navigation eras; fixes: JS-simulated nav
  feeling less native than users expect).
- Animation → Reanimated (replaced `Animated`; fixes: JS-thread-bound animation stuttering under load).
- Large lists → FlashList (supplements `FlatList`; fixes: destroy/recreate row churn on big lists).

### Produce the artifact

Pick any two rows above and say, out loud, the "replaced X, fixes Y" sentence for each without looking.

### Pitfalls

- Don't say "Redux is dead" flatly — plenty of production apps still run it; it's just not the 2026 default
  for a greenfield app.
- Don't recommend FlashList for every list reflexively — for a short settings screen, `FlatList` is still
  right. Knowing when *not* to reach for the fancier tool is part of the signal.

### Terms used

- **Worklet (Reanimated)** — a function marked to run on the UI thread instead of the JS thread, enabling
  animation that survives JS thread congestion.
- **Recycler pattern (FlashList)** — reusing already-rendered row components as you scroll instead of
  destroying and recreating them.

### Going deeper

None of these libraries are RN-specific concepts you're missing wholesale — they're mature answers to problems
you already understood (state, navigation, animation, list rendering) with 2019-era tools. If you want deeper
practice with any single one, that's a "go build something" exercise more than a "read another lesson" one.

## Check yourself

<details><summary>What specific complaint about Redux does the TanStack Query + Zustand pairing address, and how do the two libraries divide the work?</summary>

Redux gave no built-in help for server-state concerns (caching, retries, refetch-on-focus) — people hand-wrote
that in thunks/sagas. TanStack Query owns anything that came from a server; Zustand owns genuinely client-side
state, with far less boilerplate than Redux's action/reducer/dispatch pattern.
</details>

---

## Part 7 [Advanced]: Owning the SDK — TurboModules, Codegen, and Bridging to Swift and Kotlin

**Lesson handle:** you can author a typed native module from spec to generated glue to Swift and Kotlin
implementation, and choose defensibly among the competing authoring APIs.

### Intuition

Writing a TurboModule in 2026 is like filling out a permit application before you build: you describe exactly
what the finished structure will expose (the spec), the city (Codegen) generates the exact scaffolding both
crews need to build against, and then the iOS crew (Swift) and the Android crew (Kotlin) build to that shared
scaffolding independently, confident their two structures will actually connect at the doorway.

### What's actually happening

The authoring workflow has three stages, and this is the concrete version of what Part 3 introduced:

**Stage 1 — the spec.** You write a TypeScript interface extending `TurboModule`, listing the exact methods,
argument types, and return types the native module exposes to JS. This is the single source of truth for the
module's shape — both platforms' native implementations are built to satisfy it.

```ts
// specs/NativeCarScanner.ts
import type { TurboModule } from 'react-native';
import { TurboModuleRegistry } from 'react-native';

export type Reading = {
  code: string;
  description: string;
  severity: 'low' | 'medium' | 'high';
};

export interface Spec extends TurboModule {
  connect(deviceId: string): Promise<void>;
  disconnect(): void;
  startScan(): Promise<void>;
  readonly onReading: EventEmitter<Reading>;
}

export default TurboModuleRegistry.getEnforcing<Spec>('CarScanner');
```

**Stage 2 — Codegen.** At build time, Codegen reads that spec and generates the native-side protocol/interface
files: an Objective-C++ protocol on iOS, a Java/Kotlin abstract class on Android. You never hand-write this
glue layer — it's regenerated from the spec every build, which is exactly what makes a spec change
impossible to silently mismatch with a native implementation (it becomes a build error instead).

**Stage 3 — the native implementation.** You implement the generated interface in Swift (iOS) and Kotlin
(Android). This is where the actual Bluetooth/OBD-II scanning code lives — the TurboModule is the typed
doorway JS calls through, not where the scanning logic itself lives.

```swift
// CarScanner.swift (iOS)
@objc(CarScanner)
class CarScanner: NSObject, NativeCarScannerSpec {
  func connect(_ deviceId: String, resolve: @escaping RCTPromiseResolveBlock,
               reject: @escaping RCTPromiseRejectBlock) {
    bleManager.connect(to: deviceId) { result in
      switch result {
      case .success: resolve(nil)
      case .failure(let error): reject("CONNECT_FAILED", error.localizedDescription, error)
      }
    }
  }
}
```

```kotlin
// CarScannerModule.kt (Android)
class CarScannerModule(reactContext: ReactApplicationContext) :
    NativeCarScannerSpec(reactContext) {
  override fun connect(deviceId: String, promise: Promise) {
    bleManager.connect(deviceId) { result ->
      result.fold(
        onSuccess = { promise.resolve(null) },
        onFailure = { promise.reject("CONNECT_FAILED", it.message, it) }
      )
    }
  }
}
```

A real nuance worth knowing by name: there are competing *authoring APIs* on top of this core workflow.
Facebook's own turbo-module templates are one option; Callstack's community-driven "Nitro Modules" project is
a newer, increasingly popular alternative aiming for less boilerplate and faster JSI-native bindings than
hand-rolled Codegen specs in some cases. A defensible 2026 answer isn't "I'd use X" flatly — it's "the core
mental model (typed spec → generated glue → native implementation) is fixed by the New Architecture itself;
which specific authoring tool sits on top is a build-time/DX choice I'd evaluate against the team's tooling
and how actively each option is maintained at decision time." Don't over-commit to a specific third-party tool
as guaranteed current — verify what's actively maintained when you're actually making the call.

**Error handling across the boundary** matters because it's a common bug source: native errors need to become
JS-catchable errors with useful codes, not crash the app or silently resolve with garbage data. The Swift/
Kotlin examples show the shape — reject with a string error code plus a human-readable message the JS layer
explicitly handles (a `CONNECT_FAILED` shown to the dealer as "couldn't connect to your scanner," not a raw
stack trace).

### The workflow (copy this)

Authoring a new native module, in order:

1. Write the TypeScript `Spec` interface — this is a design step, not busywork; get the method signatures and
   event shapes right before touching native code, because changing them later means regenerating and
   re-implementing on both platforms.
2. Run Codegen (via your build tooling) to generate the native protocol/interface files.
3. Implement the generated interface in Swift for iOS.
4. Implement the generated interface in Kotlin for Android.
5. Design error codes deliberately — decide up front what native failure modes exist (device not found,
   permission denied, connection timeout, malformed sensor data) and give each a stable string code the JS
   layer can branch on.

### Produce the artifact

Talk through, out loud, the three-stage pipeline (spec → Codegen → native implementation) using the
`CarScanner` example above, without looking at the code block.

### Pitfalls

- Don't hand-write the native glue layer that Codegen generates — reintroduces the drift-out-of-sync problem
  the New Architecture was built to eliminate.
- Don't let native errors surface as raw crashes or silent failures — design the error-code vocabulary
  deliberately.
- Don't claim confident familiarity with a specific third-party authoring tool without verifying it's still
  current at interview time — name the durable workflow first, the tool choice second, with a "I'd verify
  what's current" caveat.

### Terms used

- **Spec (TurboModule)** — the TypeScript interface defining a native module's JS-facing shape; the single
  source of truth Codegen builds from.
- **Generated glue** — the native protocol/interface files Codegen produces from the spec at build time.

### Going deeper

[../../react-native/_index.md](../react-native/_index.md) L08 has additional JSI/TurboModule mechanics. Part 9 below covers how
this SDK-authoring workflow fits into a full greenfield architecture doc.

## Check yourself

<details><summary>What are the three stages of authoring a TurboModule, in order, and what's the single source of truth?</summary>

Spec (TypeScript interface) → Codegen (generates native protocol/interface files) → native implementation
(Swift + Kotlin, implementing the generated interface). The spec is the single source of truth.
</details>

---

## Part 8 [Advanced]: The Hard Part Nobody Warns You About — BLE, Permissions, and the Background Lifecycle

**Lesson handle:** you can design a BLE connection lifecycle that survives permissions, backgrounding,
reconnection, and partial failure on both platforms.

### Intuition

BLE isn't a normal API call where you ask once and get an answer. It's a radio conversation with someone who
might walk out of range, whose battery might die, and who you're legally required to ask permission from
twice — once to even see them, once to actually talk to them. The connection lifecycle is the whole job here,
not a footnote.

### What's actually happening

**Permissions are a two-layer, two-platform problem.** On iOS, Bluetooth access requires an `Info.plist`
usage-description string plus, on recent iOS versions, an explicit runtime permission prompt the user can
deny. On Android, `BLUETOOTH_SCAN` and `BLUETOOTH_CONNECT` are now separate runtime permissions from location
access (older Android tied BLE scanning to location permission, confusing users — "why does a car-scanner app
want my location?"). A production BLE feature has to handle: not-yet-requested, denied, denied-and-don't-ask-
again (Android), and revoked-after-grant (the user can do this mid-session in system settings on both
platforms). Each needs its own UI state, not one generic "BLE not available" fallback — a dealer standing next
to a car needs to know *why* the scanner isn't connecting, not just that something's wrong.

**The connection lifecycle has more states than "connected/disconnected."** A realistic BLE state machine for
a scanning session looks roughly like: `idle → scanning → deviceFound → connecting → connected → scanning-
for-service → subscribed → receiving-data`, with error/retry branches off nearly every state (device not found
within timeout, connection dropped mid-scan, service discovery failed, characteristic subscription failed).
Treating this as a boolean "connected" flag is the single most common mistake — it can't represent "we were
connected, lost the signal, are we reconnecting or should the user re-pair."

**Backgrounding is where most BLE bugs live in production.** iOS and Android both aggressively suspend or kill
background app activity, and BLE connections do not survive that by default. iOS has specific Bluetooth
background modes you must declare for scanning/connection to continue while backgrounded (with real
restrictions on what's allowed), and Android's background-service and battery-optimization constraints vary by
OEM (some manufacturers are notoriously aggressive beyond stock Android). For a dealer-facing scan tool, the
realistic decision is: don't promise background scanning works everywhere — design the UX around foreground
scanning, and treat background survival as a bonus you'd only claim after testing against the OEMs your
dealers actually use.

**Reconnection needs to be deliberate, not automatic-and-silent.** If a connection drops mid-scan (walked too
far, a metal chassis blocking the signal, the sensor's battery), the app needs a visible "reconnecting..."
state with a bounded retry count and a clear failure message — not an infinite silent retry loop.

### The workflow (copy this)

Designing a BLE feature for a device-scanning app:

1. Map every permission state on both platforms explicitly (not requested / denied / denied-permanently /
   revoked-after-grant) and design a UI state for each — don't collapse them into one generic error.
2. Model the connection lifecycle as an explicit state machine, not a boolean, with named states for scanning,
   connecting, connected-and-idle, connected-and-streaming, and disconnected-was-connected (distinct from
   never-connected).
3. Decide, deliberately, what your backgrounding guarantee is — foreground-only is a legitimate, honest answer
   for many products; don't imply background reliability you haven't tested against real OEM variance.
4. Build reconnection as a visible, bounded-retry state, never a silent infinite loop.

### Produce the artifact

Sketch, out loud, the state machine states for a scanning session (idle through receiving-data) and name one
plausible failure branch off each state.

### Pitfalls

- Don't model BLE connection as a boolean — can't express "was connected, attempting recovery" vs. "never
  connected."
- Don't conflate iOS's Bluetooth permission model with Android's — genuinely different, and Android's
  location-permission history is a real point of user confusion worth explaining.
- Don't promise background reliability as a blanket feature — varies by OS version and, on Android, by OEM.

### Terms used

- **State machine (BLE)** — modeling a connection as a set of named states with explicit transitions, instead
  of a single connected/disconnected boolean.
- **OEM variance** — differences in how individual Android manufacturers modify stock background-process
  behavior, which affects background BLE reliability unpredictably.

### Going deeper

This is genuinely specialized, product-specific territory — the general React Native guide doesn't cover BLE.
This section is as deep as the guide goes; real fluency here comes from building or studying an actual BLE
integration.

## Check yourself

<details><summary>Why is a boolean "connected" flag inadequate for a BLE scanning session?</summary>

It can't represent intermediate/recovery states — "was connected, lost signal, currently attempting
reconnection" is a distinct, important state from "never connected," and a boolean collapses both to false.
</details>

---

## Part 9 [Expert]: Greenfield Architecture and Shipping in 2026

**Lesson handle:** you can write the opening architecture doc for a greenfield RN app plus SDK and defend
every decision, including the ones you'd revisit.

### Intuition

An architecture doc for a greenfield app is a bet placed in public, on purpose — you write down which
tradeoffs you're accepting now so that six months later, when something hurts, whoever inherits it can tell
whether it hurts because of a bad call or because the world changed. The skill isn't "know the right answer,"
it's "make a defensible call and say out loud what would make you revisit it."

### What's actually happening

Stitching Parts 3 through 8 into one opening architecture decision set for something like AppraisalPRO:

**Toolchain:** Expo-first via prebuild + config plugins (Part 5) — full native BLE access without giving up
Expo's build/update tooling. EAS for build/submit unless there's a specific reason to self-host.

**Architecture baseline:** New Architecture, full stop — as of RN 0.82 there's no old-architecture option left
to debate, and the ecosystem (Reanimated's current major, for one) increasingly assumes it anyway.

**State layer:** TanStack Query for anything server-sourced (repair-cost estimates, vehicle data, dealer
account info from the Rails backend), Zustand for client-only state (in-progress scan session, UI state). A
place to be honest about revisiting it: if the scan-session state machine (Part 8) needs something Zustand
doesn't serve well — time-travel debugging of a complex multi-step BLE session, say — that's a legitimate
reason to reconsider, not a sign the original call was wrong.

**Native SDK:** the spec → Codegen → Swift/Kotlin pipeline from Part 7, with the BLE lifecycle discipline from
Part 8 baked into the native implementation layer, not bolted on later. A concrete decision worth stating
explicitly: keep *scanning/BLE logic* in native code behind the TurboModule boundary, keep *business logic*
(what a reading means, how to price a repair estimate) in JS/TypeScript talking to Rails. That split keeps
native focused on "talk to the hardware reliably" and JS focused on "talk to the business" — also the natural
boundary for who can safely touch which side of the codebase.

**Backend integration:** the job lists Rails as the backend and GraphQL as "exposure to," not a hard
requirement — TanStack Query works the same whether the transport is REST or GraphQL; the query-key-and-fetch-
function model doesn't change. Honest answer if asked: "I haven't worked with Rails specifically, but the
RN-side pattern is agnostic to that — TanStack Query talks to whatever endpoint shape the backend exposes."

**What you'd flag as open, not settled:** exact background-BLE guarantees pending OEM testing (Part 8);
whether a third-party native-module authoring tool beyond hand-rolled Codegen specs is worth adopting (Part
7) — a call to make with the team once you know what's actively maintained; and how much FlashList vs.
`FlatList` matters depends on how large the dealer's list data gets in practice, learned from real usage.

### The workflow (copy this)

Structure for an opening architecture doc:

1. State the toolchain decision and the one-sentence "why now" (prebuild killed the old tradeoff).
2. State the architecture baseline as a given, not a choice (New Architecture, no debate needed in 2026).
3. State the state-management split (server vs. client state) and the one condition that would make you
   revisit it.
4. State the native/JS boundary explicitly — what lives in Swift/Kotlin, what lives in TypeScript, and why.
5. List open questions explicitly, distinct from settled decisions — signals judgment, not indecision.

### Produce the artifact

Out loud, give the five-point structure above filled in for AppraisalPRO in under two minutes, the way you'd
say it in a whiteboard-style interview conversation.

### Pitfalls

- Don't present every decision as equally uncertain — reads as indecisive. Distinguish "settled, here's why"
  from "genuinely open, here's what would resolve it."
- Don't skip the native/JS boundary question — "own the architecture... build the SDK" is the job description.

### Terms used

(No new terms — this section synthesizes Parts 3–8.)

### Going deeper

There's no further lesson beyond this one for architecture specifically — this is the synthesis. Part 10
covers how to talk about all of this, including the experience gap, out loud in the actual interview.

## Check yourself

<details><summary>What's the concrete native/JS boundary this guide argues for in the AppraisalPRO SDK, and why?</summary>

BLE/scanning logic lives in native Swift/Kotlin behind the TurboModule boundary; business logic (what a
reading means, pricing) lives in JS/TypeScript talking to the Rails backend. This keeps native code focused on
hardware reliability and JS focused on business logic — a natural ownership boundary too.
</details>

---

## Part 10 [Expert]: The Honest Narrative — Speaking About a Seven-Year Gap Without Inflating It

**Lesson handle:** you can tell the real Hera OnSite story, state the gap unhedged, and architect their SDK
live without a single inflated claim.

### Intuition

The gap isn't a hole to hide — it's a fact to state plainly and immediately follow with evidence that you've
already closed the part of it that matters for the job. A good boxer doesn't pretend they haven't been hit;
they show they're still standing and still landing punches. The worst version of this conversation is one
where the interviewer discovers the gap themselves, mid-conversation, because you tried to talk around it.

### What's actually happening

**The real Hera OnSite story, as far as it's verifiably known:** at DWM Comprehensive Facility Solutions,
February 2018 to June 2019, you were one of two engineers responsible for all of DWM's B2B software
company-wide — architecture, design, and system reliability, across React, C# .NET, ASP.NET MVC, SQL Server,
Jenkins, IIS, and Twilio. Within that, you designed and built Hera OnSite, a React Native app that tracks and
bills jobs for contractors. That's what's on the record.

`[Ben: confirm before the interview — did Hera OnSite ship to the App Store/Play Store or stay internal/pilot;
roughly how many contractors used it (don't invent a number if unsure); did it have any custom native modules
or was it pure JS/RN; did it have any offline capability — AppraisalPRO's field-scanning use case makes this a
fair follow-up question.]`

**The honest framing of the gap, stated plainly:** "My hands-on production React Native experience is from
2018 to 2019, at DWM — about a year and a half, where I was one of two engineers owning all the company's B2B
software and built a contractor job-tracking app in React Native. I haven't shipped React Native code since
then, so there's a real seven-year gap between what I know cold and what's current. What I've done to prepare
is go deep on exactly what changed architecturally — the move off the bridge to JSI/Fabric/TurboModules, the
Expo prebuild changes, current state-management and navigation defaults — so I understand not just that things
changed but *why*, and I can talk through how I'd architect a native BLE SDK the way this role needs, even
though the specific 2020-2025 hands-on years the posting asks for aren't there." One honest paragraph, not a
hedge-everything ramble, not a single inflated number.

**Why this framing works better than either extreme:** overclaiming ("I've basically been doing this the whole
time") is discoverable within two follow-up questions and burns trust for the rest of the interview. Underselling
("I probably don't even qualify") wastes real value — systems-level judgment from owning a company's entire
B2B stack as one of two engineers, and cross-stack experience (React, C#, SQL Server, a shipped RN app) that
doesn't evaporate because seven years passed. The honest middle: name the gap once, don't apologize for it,
then spend the rest of the conversation demonstrating you closed the technical half through the depth Parts
1-9 cover.

**A live-architecture moment, if asked to sketch the SDK on the spot:** don't reach for a memorized answer —
walk the actual reasoning, out loud, using Part 7's three-stage pipeline and Part 9's native/JS boundary.
Naming the *why* behind each choice, not just the *what*, is what separates "I looked this up beforehand" from
"I understand this well enough to reason about it live" — and the second is what a "help set our technical
direction" hire needs to demonstrate.

**On "comfortable using AI coding tools"** — a skill you can speak to directly without any gap at all: this
very guide was built through exactly that kind of AI-assisted, verified research-and-synthesis workflow, a
legitimate, concrete answer if it comes up.

### The workflow (copy this)

If directly asked "you don't have 5 years of React Native, why should we hire you for this":

1. Confirm the fact plainly — don't minimize or contest it. "That's right, my hands-on RN experience is from
   2018-2019, not continuous since."
2. State specifically what you did about it — not "I've been reading up," but: "I mapped every architectural
   change since I left — bridge removal, New Architecture, toolchain and library shifts — well enough to
   reason about them, not just recite them."
3. Redirect to transferable weight the gap doesn't diminish: owning a full B2B stack as one of two engineers,
   shipping a mobile app end to end, adjacent stack experience (React, C#, SQL Server) showing the underlying
   judgment travels across stacks.
4. Offer to demonstrate live rather than just assert — walk the SDK architecture reasoning (Part 9) right
   there if they're open to it.

### Produce the artifact

Say the one-paragraph honest framing above, out loud, from memory, in under 45 seconds, without a single
number or claim you can't back up if pressed on it.

### Pitfalls

- Never state a specific number (contractors served, app store rating, padded "RN experience" years) that
  isn't independently confirmed — the `[Ben: confirm ...]` placeholder above exists precisely so you fill in
  only what's actually true before this happens for real.
- Don't let the honest-gap paragraph turn into over-apologizing — say it once, plainly, then move into
  demonstrated depth.
- Don't manufacture native-module claims about Hera OnSite if unsure — "I'd need to check whether that app had
  custom native modules or was pure JS" is a fine, honest answer.

### Common misconception

> "If I don't meet the years-of-experience bar, I shouldn't apply / should pretend I do." Neither is right.
> Companies list "5+ years" as a filter heuristic, not a hard wall — a hiring manager who reaches a real
> conversation with someone who clearly understands the *current* architecture, asks sharp questions, and is
> transparent about the gap is often more confident in that person than someone technically at 5 years but
> shallow. The honesty itself is a positive signal for a "help set technical direction" role, not just risk
> mitigation.

### Terms used

(No new terms — this section is entirely about how to talk, not what to know.)

### Going deeper

../../interview-stories/_index.md holds your full story bank (S1-S12), including the DWM/Hera
OnSite story in more general-interview form — this section is the FIXD-specific, gap-aware version of that
story.

## Check yourself

<details><summary>What are the four steps in the workflow for handling a direct "you don't meet the 5-year bar" question?</summary>

Confirm the fact plainly (don't minimize) → state specifically what you did to close the technical gap →
redirect to transferable weight the gap doesn't diminish (full-stack ownership, shipped mobile app, adjacent
stack experience) → offer to demonstrate live rather than just assert.
</details>

<details><summary>Why is repeating the "I know I don't have 5 years" caveat multiple times worse than stating it once?</summary>

Stated once and plainly, it reads as confident honesty. Repeated, it reads as over-apologizing and undercuts
the demonstrated depth that's supposed to carry the rest of the conversation.
</details>

---

## Closing: the one-page version of this whole guide

If you only remember one page: the bridge died (JSI/Fabric/TurboModules/Codegen replaced it, no opt-out since
RN 0.82), hooks and TypeScript are just how components are written now, Expo's prebuild killed the old
"managed vs. bare" tradeoff so a BLE-heavy greenfield app gets Expo's tooling *and* full native access, Redux
gave way to TanStack Query plus Zustand, `Animated` gave way to Reanimated, `FlatList` gets replaced by
FlashList once lists get big, a native module is authored as a typed spec Codegen turns into generated
Swift/Kotlin glue, BLE needs a real state machine and honest backgrounding limits — not a boolean and a
promise — and your own gap is real, stated once, plainly, then followed by depth that shows you closed the
technical half of it.

`[Ben: before the interview, fill in the Hera OnSite confirmation placeholder in Part 10 — App Store/Play
Store shipping status, rough contractor usage, custom native modules or not, offline capability. Everything
else here is either verified against current sources or explicitly framed as something to double-check.]`
