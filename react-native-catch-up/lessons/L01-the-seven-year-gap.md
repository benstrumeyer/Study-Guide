# The Seven-Year Gap — Mapping What Actually Changed

> Before you can relearn React Native, you need an accurate map of exactly what moved, when, and how far — not a vague sense of "it's probably different now."

**Tier:** Beginner  ·  **Lesson handle:** can-draw-the-2019-to-2026-delta-timeline-from-memory-and-locate-his-own-knowledge-boundary-on-it

---

## Intuition

Imagine you learned to drive stick shift in 2019, in a car with a carburetor, drum brakes, and a paper road atlas
on the passenger seat. You drove it well — you could rebuild the carburetor blind. Then you parked it for seven
years. When you come back to "driving" in 2026, the muscle memory in your hands (clutch, shifter, mirror checks)
is still real and still transfers. But the car itself has fuel injection, disc brakes, and a GPS that reroutes you
in real time — and worse, some of what you knew isn't just outdated, it's actively wrong for the new car. Pumping
the brakes to avoid lockup is the correct reflex for drum brakes; on a modern car with anti-lock brakes it fights
the system that's trying to help you stop faster. That's not "a little behind," that's a specific, namable
mismatch between an old mental model and a new mechanism.

This lesson is about drawing that map before you touch a single line of code. You shipped Hera OnSite on React
Native's old bridge — the equivalent of the carburetor era. You left in June 2019, three months after Hooks
landed and one month before Hermes was even announced. Almost everything that defines "modern React Native" in
2026 was built after you stopped watching. The goal here isn't to make you feel behind — it's the opposite: once
you can see the exact shape of the gap, it stops being a vague fog of anxiety ("I don't know what I don't know")
and becomes a short, concrete list of named things to learn. A senior engineer walking into FIXD doesn't need to
have used every version — they need to know precisely where their knowledge stops and be able to say so.

## What's actually happening

### Where you actually were, precisely

You worked on Hera OnSite at DWM from February 2018 to June 2019. To calibrate exactly what that means in RN
years, here's the timeline of what shipped while you were building it, and what shipped the moment you left:

- **RN 0.59 — March 12, 2019.** This is the release that shipped **Hooks** (`useState`, `useEffect`, etc.) as a
  stable feature, alongside an updated JavaScriptCore for Android and a "Lean Core" effort to split libraries out
  of the main repo. You were three months from leaving DWM when this landed. `[Ben: confirm whether Hera OnSite
  had already migrated to Hooks/functional components by the time you left, or whether it was still class
  components with lifecycle methods the whole way through]`
- **Hermes announced — July 12, 2019.** Facebook announced Hermes, a new JS engine built specifically for React
  Native, optimized for app start time and memory footprint on Android. This is one month *after* you left DWM.
  You never worked with an app running on Hermes — Hera OnSite almost certainly ran on JavaScriptCore (JSC), the
  general-purpose JS engine RN used by default at the time.

So the honest baseline is: you know the **bridge-era architecture** (JS thread and native thread talking through
an asynchronous, JSON-serializing bridge), you know **JSC**, and you know RN **right at the hinge point** where
Hooks arrived but before the ecosystem reorganized around them. Everything downstream of that hinge — the New
Architecture, Hermes as a first-class citizen, the modern toolchain — happened entirely without you in the room.

### The delta timeline, verified (2019 → 2026)

This list is intentionally version-numbered and dated, because vague statements like "they redid the architecture
at some point" are exactly what makes a comeback engineer sound rusty in an interview. Being able to say "0.76,
October 2024" instead of "recently" is the whole point of this lesson.

| Version | Date | What changed |
|---|---|---|
| 0.59 | Mar 2019 | Hooks ship stable. *(You were here — 3 months before leaving.)* |
| — | Jul 2019 | Hermes announced. *(1 month after you left.)* |
| 0.70 | Sep 2022 | **Hermes becomes the default** JS engine (Android first, then broadly). |
| 0.74 | Apr 2024 | **Bridgeless mode becomes the default** when the New Architecture is enabled — the async bridge is bypassed for direct JSI calls. Also ships Yoga 3.0. |
| 0.76 | Oct 23, 2024 | **The New Architecture becomes the default** for new projects, and is declared production-ready. Ships React Native DevTools as the unified debugger, replacing the old Chrome-based remote debugging. |
| 0.80 | Jun 12, 2025 | The **Legacy Architecture is formally frozen** — no new bugfixes or features, no longer tested in releases, deep imports deprecated. It still runs if you opt out, but it's a dead end. |
| 0.82 | Oct 8, 2025 | **"A New Era"** — the first release that runs *entirely* on the New Architecture. The Legacy Architecture is dropped outright; even setting the old opt-out flags is silently ignored. Hermes V1 ships as an experimental opt-in. |
| 0.84 | Feb 11, 2026 | **Hermes V1 becomes the default** engine, fully replacing JSC. Legacy-Architecture code is no longer even bundled into iOS builds. |
| 0.86 | Jun 9, 2026 | Current release as of this writing. Focused on polish (Android 15 edge-to-edge support, DevTools theme emulation) rather than another structural break — the architecture has stabilized. |

**Correction to flag explicitly:** an earlier draft of this guide's outline guessed that bridgeless mode became
default in 0.78. That's wrong — verified against the React Native blog, bridgeless became the default (when New
Architecture is enabled) in **0.74**, six months earlier than guessed. This is exactly the kind of detail you
must re-verify rather than trust from memory or a secondhand summary — including this one, a year from now.

### The one-sentence version of the whole timeline

Hooks (2019) changed how you *write* components. Everything from 2022–2026 changed how the JS side *talks to* the
native side — bridge → JSI → bridgeless → New-Architecture-only. Those are two completely different axes of
change, and conflating them is the single most common way people misdescribe "what's new in React Native."

### What's genuinely new vs. what's the same idea with a new name

This distinction is what separates sounding senior from sounding like you crammed a changelog. Some of what
looks unfamiliar is a real paradigm shift; some of it is repackaging.

**Genuinely new (a different mechanism, not just a new name):**
- **JSI (JavaScript Interface)** replacing the bridge. The old bridge serialized every native↔JS call to JSON and
  passed it asynchronously through a queue. JSI lets JavaScript hold direct references to C++ host objects and
  call native methods synchronously, no serialization. This is a real architectural break, not a rename — it's
  covered in depth in [React Native](../../react-native/_index.md) L08 rather than here.
- **Hermes as a bytecode-compiling engine.** JSC parses and JITs JS at runtime on-device. Hermes precompiles to
  bytecode ahead of time, trading JIT peak throughput for dramatically faster startup and lower memory — a
  different engine philosophy, not a faster JSC.
- **The freeze-then-removal of the Legacy Architecture (0.80 → 0.82 → 0.84).** This isn't a deprecation warning
  you can ignore for years like you might in some ecosystems. By 0.82 the old bridge path is *gone* from the
  runtime, not just discouraged.

**Same idea, new name or new default (don't over-claim novelty here):**
- "Bridgeless" is not a new concept bolted on top of JSI — it *is* JSI finished. The bridge wasn't replaced by a
  second new thing; bridgeless mode is what you get once JSI-based communication covers everything the bridge
  used to do and the bridge itself is deleted.
- React Native DevTools replacing Chrome-based remote debugging is a UX and delivery change (a purpose-built,
  unified debugger) — the underlying idea of "attach a debugger to inspect JS state" isn't new, it's just no
  longer piggybacking on Chrome's inspector.
- Hermes V1 (0.82 default, 0.84 default) is best understood as Hermes's second major generation, not an
  unrelated new engine — same lineage, compiler and VM rewritten for more performance headroom.

### Where this lesson stops (on purpose)

This lesson is a map, not the territory. It deliberately does not re-teach:
- **Hooks and the modern component model in depth** — that's [L02](./L02-hooks-and-typescript-component-layer.md).
- **JSI, Fabric, TurboModules, and Codegen mechanics** — that's [L03](./L03-why-the-bridge-died.md), and the
  general ladder's [React Native](../../react-native/_index.md) L08 already teaches JSI/TurboModules/Fabric from
  scratch if you need the fundamentals filled in rather than the delta.
- **Hermes internals and the bridgeless performance model** — that's [L04](./L04-hermes-bridgeless-and-the-new-performance-model.md).
- **Store shipping mechanics** (signing, OTA updates, staged rollout) — that's
  [mobile-release-and-app-store](../../mobile-release-and-app-store/_index.md), and it's relevant because FIXD's
  role explicitly lists "shipping to the App Store and Google Play" as a key skill.

If you find yourself wanting to go deep on any single row of the table above, that's a signal to jump to the
lesson that owns it rather than trying to absorb it here.

## The workflow (copy this)

This is how to build the self-inventory, not just read one someone else wrote.

1. **Re-derive the timeline from primary sources, not memory.** For each version boundary that matters (Hooks,
   Hermes announced, Hermes default, bridgeless default, New Architecture default, Legacy Architecture frozen,
   Legacy Architecture removed, Hermes V1 default), search `reactnative.dev/blog` directly and note the exact
   date. Do not trust a summary article's date without cross-checking the official blog post — summary articles
   in this search turned up at least one stale/wrong claim (0.78 vs. 0.74 for bridgeless) during this lesson's
   own research.
2. **Classify every row as "shipped it," "read about it," or "never touched it."** Be brutal here — "I read the
   blog post when it came out" is not the same tier as "I built something with it."
3. **Mark the hinge point.** Draw a single vertical line on your timeline at March–July 2019. Everything left of
   the line is your real, hands-on experience. Everything right of the line is post-departure — no exceptions,
   no fudging.
4. **Write down what you don't know about your own shipped work.** You cannot answer questions about Hera OnSite
   from vibes. Use the `[Ben: confirm...]` placeholders below as your literal to-do list before any interview.
5. **Re-run this whole exercise again closer to the interview.** This guide will visibly rot — by the time you
   read it, a newer minor version than 0.86 likely exists. The workflow (search the primary source, verify the
   date, classify honestly) is the artifact you keep; the specific version table is a snapshot.

## Produce the artifact

Build a single-page personal timeline document — plain markdown is fine, a `TIMELINE.md` in your own notes repo
or paperstack workspace — with two things on it, buildable this week with nothing but a browser:

1. **The delta table above, re-verified in your own words**, each row tagged `[shipped it]`, `[read about it]`,
   or `[never touched it]`. Do this from scratch by visiting `reactnative.dev/blog` yourself for each version
   rather than copying the table in this lesson — the point of the exercise is doing the verification, not
   inheriting someone else's verification.
2. **An honest Hera OnSite fact sheet**, using this exact set of placeholders (fill in what you actually know,
   leave the rest as literal `[Ben: confirm...]` markers you resolve before the interview):
   - `[Ben: confirm whether Hera OnSite shipped to the App Store / Google Play, or stayed internal/sideloaded]`
   - `[Ben: confirm whether Hera OnSite had any custom native modules, or was pure JS + off-the-shelf RN libraries]`
   - `[Ben: confirm roughly how many contractors/users were on Hera OnSite at DWM]`
   - `[Ben: confirm whether Hera OnSite was fully offline-capable or required connectivity, given it tracked and billed jobs]`
   - `[Ben: confirm whether the app had migrated to Hooks/functional components before you left, or was still class-component-based end to end]`
   - `[Ben: confirm what RN version Hera OnSite was pinned to near the end of the project]`

Keep this document open in a tab through the rest of this guide — L10 (the honest-narrative capstone) will ask
you to speak from it directly, unhedged, in an interview-ready form.

## Pitfalls

- **Treating this as "I'm a little rusty."** A little rusty is forgetting a hook's exact syntax. This is a
  structural discontinuity — the runtime you shipped on (bridge + JSC) has been architecturally deleted from the
  framework as of 0.82. Naming that precisely is more credible than either false modesty or false confidence.
- **Conflating the component-layer changes (Hooks, 2019) with the bridge-layer changes (JSI/bridgeless/New
  Architecture, 2022–2025).** They happened on different timelines for different reasons. Mixing them up in
  conversation is the fastest way to signal you're reciting a summary rather than understanding the shape of it.
- **Fabricating specifics about Hera OnSite to sound more impressive.** Nothing in your resume states whether
  Hera OnSite had native modules, shipped to the stores, or had any given user count. Inventing an answer under
  interview pressure is far worse than saying "I'd need to confirm that, but here's what I clearly remember." The
  placeholders above exist so you resolve this in a calm moment, not live.
- **Trusting a version number from a blog aggregator without checking the primary source.** This lesson caught
  its own outline's error (0.78 vs. the correct 0.74 for bridgeless-by-default) during research. Secondary
  sources compress and sometimes garble dates; `reactnative.dev/blog` is the ground truth.
- **Assuming "New Architecture" is optional forever.** It was optional from roughly 2018–2024, became the default
  in 0.76, and by 0.82 (Oct 2025) the old path is gone outright — opting out is no longer possible via flags.
  Anything built at FIXD in 2026 will be New-Architecture-only by default; there's no "just use the old way"
  fallback available to reach for.

## Terms used

- **Bridge (legacy)** — RN's original mechanism for JS↔native communication: asynchronous, batched, JSON-
  serialized messages passed through a queue. Deprecated and functionally removed by RN 0.82.
- **JSI (JavaScript Interface)** — the C++ layer that lets JavaScript hold direct references to native objects
  and call their methods synchronously, replacing the bridge's serialize-and-queue model. Deep mechanics in
  [React Native](../../react-native/_index.md) L08 and this guide's [L03](./L03-why-the-bridge-died.md).
- **Bridgeless mode** — the runtime state where the legacy bridge is not present at all and every native
  interaction goes through JSI; became the default (with New Architecture enabled) in RN 0.74.
- **New Architecture** — the umbrella term for JSI + Fabric (the new rendering system) + TurboModules (the new
  native-module system) + Codegen (typed glue-code generation), as a replacement for the bridge-era stack.
- **Hermes** — Meta's JavaScript engine purpose-built for React Native, precompiling to bytecode for fast startup
  and low memory use, as opposed to JSC's runtime-parse-and-JIT model. Default since 0.70; "V1" generation
  default since 0.84.
- **JSC (JavaScriptCore)** — Apple's general-purpose JS engine, RN's original default engine and almost certainly
  what Hera OnSite ran on, since it predates Hermes's existence.
- **Legacy Architecture** — the collective bridge + old rendering (UIManager) + old native-module system, frozen
  in 0.80 and removed outright by 0.82–0.84.

## Common misconception

> "React Native basically works the same as it did in 2019, they've just added some new libraries and Hooks."

This undersells the actual change by an order of magnitude. Hooks (2019) were a component-authoring change layered
on top of the *same* bridge architecture you already knew. What happened between 2022 and 2026 is a different
category of change entirely: the transport layer between JavaScript and native code was replaced (bridge → JSI),
the default rendering system was replaced (UIManager → Fabric), the default native-module system was replaced
(old NativeModules → TurboModules with generated glue via Codegen), and the old paths were then physically removed
from the framework, not just deprecated. If Hera OnSite is your only reference point, you have zero hands-on
exposure to any of those four things — not "some new APIs to learn," but the entire spine that used to connect
your JS code to the device.

## Check yourself

<details>
<summary>Q1: What's the single dividing line in your own RN experience, and what's on each side of it?</summary>

March–July 2019 (RN 0.59 shipping Hooks, then Hermes being announced a month after you left DWM). Left of the
line: bridge-era architecture, JSC, and RN right at the moment Hooks became stable. Right of the line: Hermes
becoming default (2022), bridgeless becoming default (2024), the New Architecture becoming default (2024) and
then becoming the *only* option (2025–2026), and Hermes V1 (2026). Everything right of the line happened without
you in the room.
</details>

<details>
<summary>Q2: Name two changes that are genuinely new mechanisms, and two that are the same idea under a new
name or a new default. Why does that distinction matter in an interview?</summary>

Genuinely new: JSI replacing the bridge's serialize-and-queue model with direct synchronous native object
references; Hermes's ahead-of-time bytecode compilation replacing JSC's runtime parse-and-JIT model. Same idea,
repackaged: bridgeless mode isn't a new thing bolted onto JSI, it's JSI finished (the bridge deleted once JSI
covers everything); Hermes V1 is the next generation of the same engine lineage, not an unrelated new engine. It
matters because overstating novelty ("everything is completely different") reads as someone parroting a
changelog, while collapsing real breaks into "just an update" reads as someone who hasn't actually looked. Senior
engineers get the granularity right.
</details>

<details>
<summary>Q3: Why does it matter that bridgeless mode became default in 0.74, not 0.78 as an earlier draft of
this guide's outline assumed?</summary>

Two reasons. First, the concrete fact: getting the version wrong by four releases (roughly six months) is exactly
the kind of unforced error that undermines credibility when you're trying to demonstrate you've done real
homework on a fast-moving ecosystem. Second, and more important, the process point: that error came from a
plausible-sounding secondhand assumption, and it was only caught by going to the primary source
(reactnative.dev/blog) and checking. That's the habit this whole guide is trying to install — verify against the
primary source, every time, especially for anything you're about to say out loud in an interview.
</details>

<details>
<summary>Q4: What are the two axes of change in this timeline, and why shouldn't you merge them into one story?</summary>

Axis one: how components are authored (class components with lifecycle methods → Hooks + function components),
which changed in 2019, right as you were leaving. Axis two: how JS talks to native code (bridge → JSI →
bridgeless → New-Architecture-only), which changed across 2022–2026, entirely after you left. They're driven by
different teams, different motivations (developer ergonomics vs. runtime performance), and different timelines.
Talking about them as one blob of "stuff that changed" is the fastest way to sound like you skimmed a changelog
rather than understanding what actually moved and why.
</details>

## Going deeper

- [React Native](../../react-native/_index.md) — the general RN ladder; its L08 teaches JSI/TurboModules/Fabric
  from first principles if you want the mechanics rather than the delta framing this lesson gives you.
- [mobile-release-and-app-store](../../mobile-release-and-app-store/_index.md) — store shipping, signing, OTA
  updates, staged rollout; directly relevant since FIXD lists App Store/Play Store shipping as a key skill.
- interview-stories — Ben's story bank; the Hera OnSite / DWM story lives
  here and should get updated once the `[Ben: confirm...]` placeholders above are resolved.
- Primary sources worth bookmarking directly: `reactnative.dev/blog` (the release-note ground truth used
  throughout this lesson) and `reactnative.dev/versions` (the canonical version list).

## TL;DR

You shipped Hera OnSite on the bridge-era architecture, right at the hinge point where Hooks landed (March 2019,
three months before you left) but one month before Hermes was even announced (July 2019). Since then: Hermes
became the default engine (0.70, 2022), bridgeless mode became the default (0.74, 2024), the New Architecture
became the default (0.76, Oct 2024) and then became the *only* option as the Legacy Architecture was frozen
(0.80, Jun 2025) and removed outright (0.82, Oct 2025), and Hermes V1 became the new default engine (0.84, Feb
2026) — with 0.86 (Jun 2026) as the current release, focused on polish rather than another structural break. Two
of those are genuinely new mechanisms (JSI replacing the bridge, Hermes's bytecode-compilation model); some of
the rest are the same idea shipping under a new name or a new default. The artifact this lesson produces is a
personal timeline you build yourself by checking `reactnative.dev/blog` directly, plus an honest Hera OnSite fact
sheet with explicit `[Ben: confirm...]` placeholders for everything you don't actually remember — so you never
have to improvise a fact about your own work under interview pressure.
