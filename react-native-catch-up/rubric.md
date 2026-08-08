---
title: "React Native Catch-Up — From the 2018 Bridge to the 2026 New Architecture — RUBRIC"
tags: [react-native, mobile, new-architecture, catch-up, rubric, ladder]
---

# React Native Catch-Up — From the 2018 Bridge to the 2026 New Architecture — RUBRIC

This rubric does not measure "how good are you at React Native." It measures something narrower and more
useful: **how much of the 2018→2026 delta have you actually closed.** Someone can be a strong mobile engineer
today and still sit at Level 2 here, because the gap this guide targets is specific — a seven-year hole between
the old bridge era (class components, the async JSON bridge, no Hermes, no Fabric) and the current New
Architecture (JSI, TurboModules, Fabric, Codegen, bridgeless mode) plus everything that grew up around it
(Expo/EAS, the current navigation/server-state/animation/list defaults).

Rate yourself honestly. Sit at the highest level where *every* descriptor is true without looking anything up
or hedging in your head. This is not a guide you get to grade generously — the entire point of building this
ladder is an accurate self-model Ben can speak from live, in front of a CTO who will ask one specific follow-up
question. A bluffed rating here becomes a bluffed answer there, and a bluffed answer in a technical interview
with an actual CTO of a 10-engineer shop is not a style problem — it's the interview ending. Rate for what you
can produce under a follow-up question, not for what sounds right on first read.

---

## Level 1 — Bridge-Era Ghost
*Cluster: Orientation*

- **Can do:** State that you shipped React Native once, years ago, and that "the New Architecture" is a phrase
  you've heard.
- **Can't yet:** Say in specific terms what changed since you last shipped. You could not name what replaced
  the bridge, when it happened, or what actually broke about the old model that made replacing it worth years
  of core-team effort.
- **The tell:** Asked "what's different about React Native now?" you reach for a vibe ("it's faster," "it's more
  modern") instead of a mechanism. You don't yet know where your own knowledge stops — everything past 2019
  is one undifferentiated fog.

## Level 2 — Timeline Cartographer
*Cluster: Orientation*

- **Can do:** Draw the 2019→2026 timeline of major React Native milestones from memory and honestly mark, item
  by item, which ones you shipped, which you've only read about, and which you've never touched.
- **Can't yet:** Go deep on any single item on that timeline — you can point at "Hermes" or "Fabric" and place
  it correctly in time, but you can't yet explain the mechanism underneath either one.
- **The tell:** You can produce the list without prompting, and — critically — you don't round your own
  experience up. You say "shipped" only for things you actually shipped, "read about" for things you only
  know secondhand, and you can point to the exact date (June 2019) where your own production experience
  stops. See [L01](../react-native-catch-up/lessons/L01-the-seven-year-gap.md).

## Level 3 — Hooks-Literate
*Cluster: Language & Component Layer*

- **Can do:** Take a 2018-era class component — `componentDidMount`, `componentDidUpdate`, `this.setState` —
  and rewrite it as a typed function component using hooks, correctly and without a reference open.
- **Can't yet:** Reliably reason about *why* a `useEffect` dependency array is wrong in someone else's code,
  or explain the mental-model shift beyond "hooks replaced lifecycle methods" as a slogan.
- **The tell:** You can articulate that `useEffect` is a synchronization primitive — it describes "keep this
  external thing in sync with these values" — rather than a lifecycle event, and you can say why that
  reframing matters for correctness (stale closures, missing dependencies), not just recite it. See
  [L02](../react-native-catch-up/lessons/L02-hooks-and-typescript-component-layer.md).

## Level 4 — Bridge Autopsy
*Cluster: The New Architecture*

- **Can do:** Explain to a CTO, from having actually felt it, what was wrong with the 2018 bridge — the async
  JSON-serialized message queue between JS and native, the batching, the latency it forced into every
  cross-boundary call.
- **Can't yet:** Fully own the replacement's tradeoffs — you can name JSI, Fabric, TurboModules, and Codegen
  and place each one's job correctly, but you haven't yet built something on top of them.
- **The tell:** You never recite marketing copy ("it's synchronous now, so it's faster") without the mechanism
  behind it (JSI gives JS a direct, synchronous reference to native objects/methods, replacing the
  serialize-everything-and-queue-it model). You can say what specifically would have been impossible or
  painfully hacky under the old bridge that is now straightforward. See
  [L03](../react-native-catch-up/lessons/L03-why-the-bridge-died.md).

## Level 5 — Runtime-Aware
*Cluster: The New Architecture*

- **Can do:** Reason about startup time and frame drops using the current Hermes/bridgeless performance model
  instead of 2018 bridge heuristics.
- **Can't yet:** Necessarily profile a real app and find the bottleneck yourself — this level is about having
  the right mental model, not yet having exercised it under real production load.
- **The tell:** You can name which of your 2018 performance instincts are now actively misleading — for
  example, obsessing over bridge message count/size when there may be no serialized bridge crossing at all
  in bridgeless mode — instead of quietly carrying stale heuristics forward as if they still apply. See
  [L04](../react-native-catch-up/lessons/L04-hermes-bridgeless-and-the-new-performance-model.md).

## Level 6 — Toolchain Decider
*Cluster: Toolchain & Greenfield*

- **Can do:** Make and defend a greenfield toolchain decision — prebuild, config plugins, development builds,
  EAS — for an app that must own custom native code (like a BLE SDK), without falling back on a 2018-era
  "Expo can't do native code" objection that hasn't been true for years.
- **Can't yet:** Necessarily have run that toolchain through a real store submission yourself on this stack —
  this is a defensible-on-paper decision, not yet a shipped one.
- **The tell:** When someone says "we can't use Expo, we need native modules," you can correct that
  specifically — prebuild and config plugins let you own the native project while keeping the managed
  workflow's tooling — rather than either agreeing reflexively or dismissing Expo's whole model out of
  outdated habit. See [L05](../react-native-catch-up/lessons/L05-the-expo-renaissance.md).

## Level 7 — Library-Layer Current
*Cluster: Toolchain & Greenfield*

- **Can do:** Name the current default library for each major concern — navigation, server state, animation,
  lists — and explain what each one displaced and roughly why the ecosystem moved.
- **Can't yet:** Necessarily have production scars with all of them — naming the current default and having
  shipped extensively with it are different rungs.
- **The tell:** You never name a dead default out loud by reflex (dropping a 2018-era library name as if it's
  still the obvious choice) — every name you say, you can back with "and that's because it displaced X for Y
  reason," and you say it as current fact, not as a guess you're hoping is still true. See
  [L06](../react-native-catch-up/lessons/L06-the-library-layer-reset.md).

## Level 8 — Module Author
*Cluster: Native SDK Ownership*

- **Can do:** Author a typed native module end to end — write the spec, run Codegen, implement the native side
  in both Swift and Kotlin — and choose defensibly among the competing authoring APIs (TurboModules, Expo
  Modules, Nitro) for a given constraint.
- **Can't yet:** Claim years of production mileage doing this — this is "I can build this correctly from spec
  to shipped module," not "I've maintained a native SDK across many release cycles."
- **The tell:** You can explain *why* you'd pick one authoring API over another for a specific constraint
  (e.g., Nitro's synchronous JSI-direct calls for a latency-sensitive BLE read versus a TurboModule for broad
  ecosystem compatibility) instead of defaulting to whichever one you happen to have read about most recently.
  See [L07](../react-native-catch-up/lessons/L07-owning-the-sdk-turbomodules-and-codegen.md).

## Level 9 — Lifecycle Engineer
*Cluster: Native SDK Ownership*

- **Can do:** Design a BLE connection lifecycle that survives permissions prompts, app backgrounding,
  reconnection, and partial failure, on both iOS and Android.
- **Can't yet:** Necessarily claim this is battle-tested against real hardware in the field across many device
  models — that's the difference between a sound design and years of production hardening.
- **The tell:** You can say plainly, without prompting, which parts of that lifecycle you've actually built
  versus only designed on paper. You don't let a strong design doc quietly stand in for shipped experience
  when someone asks "have you done this before." See
  [L08](../react-native-catch-up/lessons/L08-ble-permissions-and-the-background-lifecycle.md).

## Level 10 — The Honest Architect
*Cluster: The Interview Artifact*

- **Can do:** Tell the real Hera OnSite story cleanly in the agency spine, state the seven-year gap unhedged
  before anyone probes for it, and then architect a greenfield SDK live in the room using the current
  toolchain — with zero claims that would not survive one specific follow-up question.
- **Can't yet:** Substitute for the "5+ years shipping production React Native" bar the role asks for — this
  level is about closing the *knowledge* gap completely and being maximally credible about the *experience*
  gap, not about pretending the experience gap doesn't exist.
- **The tell:** You lead with the gap instead of waiting to be caught by it, and the interviewer's technical
  follow-ups land on solid ground every time because there's no inflated claim underneath to be exposed. See
  [L09](../react-native-catch-up/lessons/L09-greenfield-architecture-and-shipping.md) and
  [L10](../react-native-catch-up/lessons/L10-the-honest-narrative.md).

---

## Where Ben is right now (honest baseline)

Grounded only in verified facts — nothing invented.

**The one real data point:** "Software Engineer – DWM Comprehensive Facility Solutions – Albany, NY — Feb 2018 –
June 2019." Ben was 1 of 2 engineers responsible for all of DWM's B2B projects company-wide, and he designed and
built Hera OnSite, a React Native mobile app that tracks and bills jobs for contractors, on top of DWM's
broader stack (React, C# .NET, ASP.NET MVC, SQL Server, Jenkins, IIS, Twilio). That's **his only production
React Native experience**, and it ended in June 2019 — three months after RN 0.59 shipped Hooks (March 2019),
before Hermes existed as an announced project (July 2019), and years before Fabric, TurboModules, Codegen, or
the modern Expo/EAS toolchain existed at all. `[Ben: confirm whether Hera OnSite actually shipped to the App
Store / Play Store, roughly how many contractors used it, whether it had any custom native modules, and
whether it needed to work offline — none of that is in the verified record and none of it should be asserted
without your confirmation.]`

**Stale rungs (this is squarely what this guide exists to fix):**
- Levels 4–9 are the real gap. Ben's hands-on RN experience predates JSI, Fabric, TurboModules, Codegen,
  Hermes, bridgeless mode, prebuild/config plugins, EAS, and the current navigation/server-state/animation/list
  defaults entirely. None of that is "rusty" — it's simply after his time on the bridge, so there is no muscle
  memory to reactivate here, only new ground to cover.
- The "5+ years building and shipping production React Native apps" bar in the FIXD posting is not something
  this guide can close, and it shouldn't try to — Ben has roughly a year and a half of RN experience total,
  seven years old. The honest move (Level 10) is to say that plainly and pivot to demonstrated technical depth,
  not to imply years he doesn't have.

**Transferable strength (this is what makes closing the gap plausible, not just aspirational):**
- Current, active TypeScript and React — the component-layer language and the surrounding library ecosystem
  Ben works in now (not RN-specific, but the exact skill Level 3 draws on) is a live skill, not something to
  relearn from scratch.
- Swift + SwiftUI and Kotlin + Compose are both on his skills list — meaning the *native* side of Levels 8–9
  (writing the Swift/Kotlin implementation a TurboModule bridges to) is not a cold start either, unlike a
  candidate who has only ever touched the JS side of React Native.
- The relevant Hera OnSite architecture and ownership story — B2B, contractor-facing, billing/job-tracking,
  one of two engineers owning it end to end — already exists in the story bank at
  ../../interview-stories/_index.md and is the real spine Level 10 builds
  the honest narrative on top of.

**Bottom line:** Ben's honest starting rung on this specific ladder is **Level 2 at best going into this
guide** — he can (once this guide's L01 is done) draw the timeline and know where his knowledge stops, but
Levels 3 upward each require deliberately walking through material that genuinely postdates his last RN
production experience. `[Ben: confirm your own gut-check starting level after reading L01 — this baseline is
the guide author's best-effort estimate from the verified resume facts alone, not a claim about what you
already know.]`
