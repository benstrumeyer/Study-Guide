React Native Catch Up. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/react-native-catch-up/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/react-native-catch-up/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/react-native-catch-up/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/react-native-catch-up/high-level-lesson.md)
5. [The Seven Year Gap](https://github.com/benstrumeyer/Study-Guide/blob/main/react-native-catch-up/lessons/L01-the-seven-year-gap.md)
6. [Hooks And Typescript Component Layer](https://github.com/benstrumeyer/Study-Guide/blob/main/react-native-catch-up/lessons/L02-hooks-and-typescript-component-layer.md)
7. [Why The Bridge Died](https://github.com/benstrumeyer/Study-Guide/blob/main/react-native-catch-up/lessons/L03-why-the-bridge-died.md)
8. [Hermes Bridgeless And The New Performance Model](https://github.com/benstrumeyer/Study-Guide/blob/main/react-native-catch-up/lessons/L04-hermes-bridgeless-and-the-new-performance-model.md)
9. [The Expo Renaissance](https://github.com/benstrumeyer/Study-Guide/blob/main/react-native-catch-up/lessons/L05-the-expo-renaissance.md)
10. [The Library Layer Reset](https://github.com/benstrumeyer/Study-Guide/blob/main/react-native-catch-up/lessons/L06-the-library-layer-reset.md)
11. [Owning The Sdk Turbomodules And Codegen](https://github.com/benstrumeyer/Study-Guide/blob/main/react-native-catch-up/lessons/L07-owning-the-sdk-turbomodules-and-codegen.md)
12. [Ble Permissions And The Background Lifecycle](https://github.com/benstrumeyer/Study-Guide/blob/main/react-native-catch-up/lessons/L08-ble-permissions-and-the-background-lifecycle.md)
13. [Greenfield Architecture And Shipping](https://github.com/benstrumeyer/Study-Guide/blob/main/react-native-catch-up/lessons/L09-greenfield-architecture-and-shipping.md)
14. [The Honest Narrative](https://github.com/benstrumeyer/Study-Guide/blob/main/react-native-catch-up/lessons/L10-the-honest-narrative.md)
15. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/react-native-catch-up/dictionary.md)


Part 1. Index.

React Native Catch Up, From the 2018 Bridge to the 2026 New Architecture.

You shipped production React Native once, on Hera OnSite at DWM, from February 2018 to June 2019. Then you spent seven years doing web and desktop work, and the entire mobile platform underneath you was rebuilt. Hooks landed in RN 0.59 in March 2019, three months before you left. Hermes was announced in July 2019, one month after you left. Everything else (Fabric, TurboModules, Codegen, bridgeless, the Expo/EAS renaissance, Reanimated worklets, the death of Flipper) happened entirely in your absence, and as of RN 0.82 in October 2025 the bridge you actually built against cannot be turned back on at all. This guide is not a React Native course, the general ladder already exists at React Native and the shipping ladder at Mobile Release & App Store. This is the DELTA only: exactly what changed, what you must relearn, what your Swift and Kotlin actually buy you when the job is bridging to native BLE scanning code, and, at Rung 10, how to say all of it out loud to a CTO honestly, including the part where you have not shipped production React Native since 2019.

Who this is for: an engineer who shipped production React Native on the old bridge (2018, 19) and stopped, and now needs to own a greenfield RN app and a native module SDK. This guide is the delta, not a React Native
course. It assumes you already know React and TypeScript well.

What this guide deliberately does NOT do:
Teach React Native from scratch becomes that's React Native (its
L08 teaches JSI/TurboModules/Fabric ground up).
Teach store shipping becomes that's Mobile Release & the App Store.
Teach TypeScript or React becomes TypeScript, React.

Start here.

The ladder.

Related.
React Native, the general ladder this one refuses to duplicate
Mobile Release & the App Store, signing, review, OTA, staged rollout
Interview Stories, the story bank (DWM / Hera OnSite lives there)
Interview Questions, one document per interviewer
Interviewing Mastery, the agency spine, tells, running the room


Part 2. Rubric.

React Native Catch Up, From the 2018 Bridge to the 2026 New Architecture, RUBRIC.

This rubric does not measure "how good are you at React Native." It measures something narrower and more
useful: how much of the 2018 becomes 2026 delta have you actually closed. Someone can be a strong mobile engineer
today and still sit at Level 2 here, because the gap this guide targets is specific, a seven year hole between
the old bridge era (class components, the async JSON bridge, no Hermes, no Fabric) and the current New
Architecture (JSI, TurboModules, Fabric, Codegen, bridgeless mode) plus everything that grew up around it
(Expo/EAS, the current navigation/server state/animation/list defaults).

Rate yourself honestly. Sit at the highest level where every descriptor is true without looking anything up
or hedging in your head. This is not a guide you get to grade generously, the entire point of building this
ladder is an accurate self model Ben can speak from live, in front of a CTO who will ask one specific follow up
question. A bluffed rating here becomes a bluffed answer there, and a bluffed answer in a technical interview
with an actual CTO of a 10 engineer shop is not a style problem, it's the interview ending. Rate for what you
can produce under a follow up question, not for what sounds right on first read.

Level 1, Bridge Era Ghost.

Cluster: Orientation
Can do: State that you shipped React Native once, years ago, and that "the New Architecture" is a phrase
you've heard.
Can't yet: Say in specific terms what changed since you last shipped. You could not name what replaced
the bridge, when it happened, or what actually broke about the old model that made replacing it worth years
of core team effort.
The tell: Asked "what's different about React Native now?" you reach for a vibe ("it's faster," "it's more
modern") instead of a mechanism. You don't yet know where your own knowledge stops, everything past 2019
is one undifferentiated fog.

Level 2, Timeline Cartographer.

Cluster: Orientation
Can do: Draw the 2019 becomes 2026 timeline of major React Native milestones from memory and honestly mark, item
by item, which ones you shipped, which you've only read about, and which you've never touched.
Can't yet: Go deep on any single item on that timeline, you can point at "Hermes" or "Fabric" and place
it correctly in time, but you can't yet explain the mechanism underneath either one.
The tell: You can produce the list without prompting, and, critically, you don't round your own
experience up. You say "shipped" only for things you actually shipped, "read about" for things you only
know secondhand, and you can point to the exact date (June 2019) where your own production experience
stops. See L01.

Level 3, Hooks Literate.

Cluster: Language & Component Layer
Can do: Take a 2018 era class component, componentDidMount, componentDidUpdate, this.setState, and rewrite it as a typed function component using hooks, correctly and without a reference open.
Can't yet: Reliably reason about why a useEffect dependency array is wrong in someone else's code,
or explain the mental model shift beyond "hooks replaced lifecycle methods" as a slogan.
The tell: You can articulate that useEffect is a synchronization primitive, it describes "keep this
external thing in sync with these values", rather than a lifecycle event, and you can say why that
reframing matters for correctness (stale closures, missing dependencies), not just recite it. See
L02.

Level 4, Bridge Autopsy.

Cluster: The New Architecture
Can do: Explain to a CTO, from having actually felt it, what was wrong with the 2018 bridge, the async
JSON serialized message queue between JS and native, the batching, the latency it forced into every
cross boundary call.
Can't yet: Fully own the replacement's tradeoffs, you can name JSI, Fabric, TurboModules, and Codegen
and place each one's job correctly, but you haven't yet built something on top of them.
The tell: You never recite marketing copy ("it's synchronous now, so it's faster") without the mechanism
behind it (JSI gives JS a direct, synchronous reference to native objects/methods, replacing the
serialize everything and queue it model). You can say what specifically would have been impossible or
painfully hacky under the old bridge that is now straightforward. See
L03.

Level 5, Runtime Aware.

Cluster: The New Architecture
Can do: Reason about startup time and frame drops using the current Hermes/bridgeless performance model
instead of 2018 bridge heuristics.
Can't yet: Necessarily profile a real app and find the bottleneck yourself, this level is about having
the right mental model, not yet having exercised it under real production load.
The tell: You can name which of your 2018 performance instincts are now actively misleading, for
example, obsessing over bridge message count/size when there may be no serialized bridge crossing at all
in bridgeless mode, instead of quietly carrying stale heuristics forward as if they still apply. See
L04.

Level 6, Toolchain Decider.

Cluster: Toolchain & Greenfield
Can do: Make and defend a greenfield toolchain decision, prebuild, config plugins, development builds,
EAS, for an app that must own custom native code (like a BLE SDK), without falling back on a 2018 era
"Expo can't do native code" objection that hasn't been true for years.
Can't yet: Necessarily have run that toolchain through a real store submission yourself on this stack, this is a defensible on paper decision, not yet a shipped one.
The tell: When someone says "we can't use Expo, we need native modules," you can correct that
specifically, prebuild and config plugins let you own the native project while keeping the managed
workflow's tooling, rather than either agreeing reflexively or dismissing Expo's whole model out of
outdated habit. See L05.

Level 7, Library Layer Current.

Cluster: Toolchain & Greenfield
Can do: Name the current default library for each major concern, navigation, server state, animation,
lists, and explain what each one displaced and roughly why the ecosystem moved.
Can't yet: Necessarily have production scars with all of them, naming the current default and having
shipped extensively with it are different rungs.
The tell: You never name a dead default out loud by reflex (dropping a 2018 era library name as if it's
still the obvious choice), every name you say, you can back with "and that's because it displaced X for Y
reason," and you say it as current fact, not as a guess you're hoping is still true. See
L06.

Level 8, Module Author.

Cluster: Native SDK Ownership
Can do: Author a typed native module end to end, write the spec, run Codegen, implement the native side
in both Swift and Kotlin, and choose defensibly among the competing authoring APIs (TurboModules, Expo
Modules, Nitro) for a given constraint.
Can't yet: Claim years of production mileage doing this, this is "I can build this correctly from spec
to shipped module," not "I've maintained a native SDK across many release cycles."
The tell: You can explain why you'd pick one authoring API over another for a specific constraint
(e.g., Nitro's synchronous JSI direct calls for a latency sensitive BLE read versus a TurboModule for broad
ecosystem compatibility) instead of defaulting to whichever one you happen to have read about most recently.
See L07.

Level 9, Lifecycle Engineer.

Cluster: Native SDK Ownership
Can do: Design a BLE connection lifecycle that survives permissions prompts, app backgrounding,
reconnection, and partial failure, on both iOS and Android.
Can't yet: Necessarily claim this is battle tested against real hardware in the field across many device
models, that's the difference between a sound design and years of production hardening.
The tell: You can say plainly, without prompting, which parts of that lifecycle you've actually built
versus only designed on paper. You don't let a strong design doc quietly stand in for shipped experience
when someone asks "have you done this before." See
L08.

Level 10, The Honest Architect.

Cluster: The Interview Artifact
Can do: Tell the real Hera OnSite story cleanly in the agency spine, state the seven year gap unhedged
before anyone probes for it, and then architect a greenfield SDK live in the room using the current
toolchain, with zero claims that would not survive one specific follow up question.
Can't yet: Substitute for the "5+ years shipping production React Native" bar the role asks for, this
level is about closing the knowledge gap completely and being maximally credible about the experience
gap, not about pretending the experience gap doesn't exist.
The tell: You lead with the gap instead of waiting to be caught by it, and the interviewer's technical
follow ups land on solid ground every time because there's no inflated claim underneath to be exposed. See
L09 and
L10.

Where Ben is right now (honest baseline).

Grounded only in verified facts, nothing invented.

The one real data point: "Software Engineer, DWM Comprehensive Facility Solutions, Albany, NY, Feb 2018, June 2019." Ben was 1 of 2 engineers responsible for all of DWM's B2B projects company wide, and he designed and
built Hera OnSite, a React Native mobile app that tracks and bills jobs for contractors, on top of DWM's
broader stack (React, C.NET, ASP.NET MVC, SQL Server, Jenkins, IIS, Twilio). That's his only production
React Native experience, and it ended in June 2019, three months after RN 0.59 shipped Hooks (March 2019),
before Hermes existed as an announced project (July 2019), and years before Fabric, TurboModules, Codegen, or
the modern Expo/EAS toolchain existed at all. Ben: confirm whether Hera OnSite actually shipped to the App
Store / Play Store, roughly how many contractors used it, whether it had any custom native modules, and
whether it needed to work offline, none of that is in the verified record and none of it should be asserted
without your confirmation.

Stale rungs (this is squarely what this guide exists to fix):
Levels 4, 9 are the real gap. Ben's hands on RN experience predates JSI, Fabric, TurboModules, Codegen,
Hermes, bridgeless mode, prebuild/config plugins, EAS, and the current navigation/server state/animation/list
defaults entirely. None of that is "rusty", it's simply after his time on the bridge, so there is no muscle
memory to reactivate here, only new ground to cover.
The "5+ years building and shipping production React Native apps" bar in the FIXD posting is not something
this guide can close, and it shouldn't try to, Ben has roughly a year and a half of RN experience total,
seven years old. The honest move (Level 10) is to say that plainly and pivot to demonstrated technical depth,
not to imply years he doesn't have.

Transferable strength (this is what makes closing the gap plausible, not just aspirational):
Current, active TypeScript and React, the component layer language and the surrounding library ecosystem
Ben works in now (not RN specific, but the exact skill Level 3 draws on) is a live skill, not something to
relearn from scratch.
Swift + SwiftUI and Kotlin + Compose are both on his skills list, meaning the native side of Levels 8, 9
(writing the Swift/Kotlin implementation a TurboModule bridges to) is not a cold start either, unlike a
candidate who has only ever touched the JS side of React Native.
The relevant Hera OnSite architecture and ownership story, B2B, contractor facing, billing/job tracking,
one of two engineers owning it end to end, already exists in the story bank at././interview stories/ index.md and is the real spine Level 10 builds
the honest narrative on top of.

Bottom line: Ben's honest starting rung on this specific ladder is Level 2 at best going into this
guide, he can (once this guide's L01 is done) draw the timeline and know where his knowledge stops, but
Levels 3 upward each require deliberately walking through material that genuinely postdates his last RN
production experience. Ben: confirm your own gut check starting level after reading L01, this baseline is
the guide author's best effort estimate from the verified resume facts alone, not a claim about what you
already know.


Part 3. Concepts.

React Native Catch Up, From the 2018 Bridge to the 2026 New Architecture, CONCEPTS Ladder.

You shipped production React Native once, on Hera OnSite at DWM, from February 2018 to June 2019. Then you spent
seven years doing web and desktop work, and the entire mobile platform underneath you was rebuilt. Hooks landed in
RN 0.59 in March 2019, three months before you left. Hermes was announced in July 2019, one month after you left.
Everything else (Fabric, TurboModules, Codegen, bridgeless, the Expo/EAS renaissance, Reanimated worklets, the death
of Flipper) happened entirely in your absence, and as of RN 0.82 in October 2025 the bridge you actually built
against cannot be turned back on at all. This guide is not a React Native course, the general ladder already
exists at React Native and the shipping ladder at
Mobile Release & App Store. This is the DELTA only: exactly what
changed, what you must relearn, what your Swift and Kotlin actually buy you when the job is bridging to native BLE
scanning code, and, at Rung 10, how to say all of it out loud to a CTO honestly, including the part where you
have not shipped production React Native since 2019.

This is a delta ladder. Every rung below names something that changed, or didn't exist yet, between June 2019
and July 2026. It deliberately does not re teach React Native fundamentals, TypeScript, React, navigation, state
management, or app store shipping mechanics from scratch, those live in the general ladders this guide cross links
throughout. If a rung feels thin on "how do I actually build a screen," that's intentional: go read the general
React Native ladder for that, and come back here for what's specifically different
from what you knew.
Beginner The Seven Year Gap, Mapping What Actually Changed.

Cluster: Orientation

You cannot decide what to relearn until you can see, precisely, where your knowledge stops. This rung builds a
verified timeline of every architectural release between the day you left DWM and today, so the rest of the guide
has a spine to hang off of. Hooks shipped in RN 0.59 (March 2019), three months before you left, you may have
brushed against them but almost certainly shipped Hera OnSite in classes. Hermes was announced in July 2019, one
month after you left, Hera OnSite ran on JavaScriptCore, full stop. From there the New Architecture rolled out in
stages over years: Hermes became the default engine in 0.70 (September 2022); 0.74 (April 22, 2024) made bridgeless
mode the default when the New Architecture was enabled, which was still opt in, so a stock app was still on
the bridge; 0.76 (October 23, 2024) is the release that actually flipped the world, enabling the New Architecture
by default and declaring it production ready; 0.80 (June 12, 2025) froze the Legacy Architecture, no more bugfixes
or features land on it, and the framework starts warning you off it; 0.82 (October 8, 2025, "A New Era") made the
New Architecture the only architecture, setting on Android or on
iOS is now simply ignored. Note the precision here, because it's the kind of thing an interviewer corrects you on:
0.82 disabled the escape hatch but did not delete the legacy code, the release post is explicit that no
Legacy Architecture APIs were removed in 0.82 and that removal would only begin in the next version, with the
interop layers staying "for the foreseeable future." 0.84 (February 11, 2026) made Hermes V1 the default engine on
both platforms and removed the Legacy Architecture's remaining scaffolding entirely, shipping precompiled iOS
binaries; 0.86 (June 11, 2026) is current as of this writing, focused on stability (Android 15+ edge to edge
support, DevTools light/dark emulation) and notably marks the React Native repository's move from the facebook
GitHub org to the new independent react org under the React Foundation. Treat every version number in this guide
as perishable, re verify against reactnative.dev/blog before repeating any of it in an interview, because this
ecosystem does not sit still.

The framing that matters more than any single date: your muscle memory doesn't just predate a few features, it
targets a runtime that no longer exists and literally cannot be re enabled. There is no flag, no downgrade path,
no "well actually the old way still works if you." The bridge is gone. That's a stronger and cleaner story than
"I'm a little rusty", it's "I built on a bridge that was deliberately and completely deleted, here is exactly
what happened between then and now."

Produce the artifact: build a self inventory table with one row per item above (Hooks, Hermes, Fabric,
TurboModules, Codegen, bridgeless, Expo/EAS renaissance, Reanimated worklets, the New Architecture becoming
mandatory) and mark each row honestly: "shipped it," "read about it," or "never touched it." For anything about
Hera OnSite itself you cannot verify, did it ship to the App Store or Play Store, how many contractors used it,
whether it had custom native modules, whether it worked offline, write an explicit
placeholder rather than guessing. Cross link React Native as the place to fill any
genuine fundamentals gap this inventory surfaces; that ladder is not duplicated here.

Handle: can draw the 2019 to 2026 delta timeline from memory and locate his own knowledge boundary on it
Beginner Hooks and TypeScript, The Component Layer He Missed by Three Months.

Cluster: Language & Component Layer

You left DWM in June 2019, right as Hooks (RN 0.59, March 2019) landed but well before they became the industry
default, so your production instinct is almost certainly classes: componentDidMount, componentWillReceiveProps,
setState callbacks, PropTypes for runtime type checks. The delta this rung closes isn't syntax, it's a mental
model swap. Class lifecycle methods think in scheduled moments, "when this component mounts, do X; when this prop
changes, do Y", like a factory with shift bells that ring at fixed times regardless of what's actually true on the
floor. Hooks, specifically useEffect, think in continuous synchronization, "keep this side effect in sync with
these values, whatever they currently are", like a thermostat that doesn't care when it last ran, only whether the
room currently matches the setpoint. Treating useEffect as a renamed componentDidMount is the classic
returning developer bug: forgetting the dependency array, missing cleanup, or effects re running because a value
changed identity are all symptoms of thinking in lifecycle moments instead of synchronization. Learn the rules of
hooks (top level calls only, consistent order), useCallback/useMemo/useRef as tools for controlling identity
and mutable escape hatches, and custom hooks as the reuse primitive that displaced higher order components and
render props entirely, if you remember HOCs as the answer to "how do I share logic," that answer is stale.

TypeScript underwent a parallel shift: in 2018 it was optional and often skipped under deadline pressure; by the
mid 2020s it is the default in the RN template, and the ecosystem has been moving further, toward Codegen
generating types directly from a typed native module spec (the framework's "Strict TypeScript API" direction)
rather than hand maintained files that drift from the code they describe. Verify the current template's
TypeScript posture before asserting specifics; it has kept moving.

Produce the artifact: take a screen genuinely shaped like something you built at DWM, reconstruct it from
Hera OnSite's job tracking or billing flow if you can recall its shape, marking anything you're not sure of with, and port it from a 2018 style class component to a typed function component with
hooks. Do this for real code, not a toy counter example.

This rung does not re teach TypeScript or React generally, cross link TypeScript
and React for anything beyond the hooks specific delta.

Handle: can rewrite a 2018 era class component with lifecycle methods into a typed hooks function component and explain why the mental model changed
Novice Why the Bridge Died, JSI, Fabric, TurboModules, and Codegen.

Cluster: The New Architecture

This is the conceptual centerpiece of the whole guide, and the rung most likely to get probed directly in a FIXD
interview, because you literally built on the thing that got deleted. Start from what you actually lived through:
the 2018 bridge was asynchronous, batched, and JSON serialized, every call crossing between JS and native was a
message, serialized to a string, pushed onto a queue, and processed in a separate hop, both directions. That's why
scroll driven interactions stuttered and why any gesture linked animation had to be faked with useNativeDriver
workarounds rather than actually running in sync with touch. You didn't read about that problem, you fought it.

The replacement, piece by piece: JSI (JavaScript Interface) is a lightweight C++ interface that lets JavaScript
hold a direct reference to a native C++ object and call it synchronously, in process, no serialization, no queue,
no round trip. Fabric is the rewritten UI renderer built on that same shared C++ core, with a shadow tree designed
to be compatible with concurrent React (interruptible, priority aware rendering) rather than bolted onto a
synchronous only model. TurboModules are native modules that load lazily (only when first used, not all at app
boot) and are statically typed against a spec instead of resolved by string lookup at runtime. Codegen is the tool
that reads a typed JS/TS module spec and generates the matching C++/Objective C/Java glue on both sides, so the JS
contract and the native implementation cannot silently drift apart, the exact failure mode of hand written bridging
code, where a typo'd method name just silently did nothing at runtime.

There was an interop layer that let legacy (old architecture style) modules keep working during the migration
window, that escape hatch is now gone; as of 0.82, the opt out flags that used to re enable the old bridge are
simply ignored.
Common misconception: "The New Architecture is basically a performance optimization for the old app." It
isn't. It's a different threading and ownership model, native objects can now be held and called from the JS
thread directly, rendering can be interrupted and reprioritized, and modules resolve lazily instead of all
loading at startup. Performance is a downstream effect of that change, not the change itself.

Do not re teach this from first principles here, React Native L08
already does that job thoroughly. This rung's job is narrower and more valuable: turning "I built on the bridge"
into a precise, credible narrative, you felt the exact pain JSI, Fabric, TurboModules, and Codegen were each built
to solve, which is a genuine asset almost no candidate under thirty five has.

Produce the artifact: write the two minute version of this story you'd actually say out loud to a CTO, the
bridge's specific failure mode you personally hit, named precisely (serialization cost, async round trips, no
synchronous native calls), followed by which New Architecture piece answers each one.

Handle: can explain to a cto what was wrong with the 2018 bridge and what jsi replaced it with without reciting marketing copy
Novice The Runtime Underneath, Hermes, Bridgeless, and a New Performance Model.

Cluster: The New Architecture

Hermes was announced in July 2019, one month after you left DWM, so Hera OnSite ran on JavaScriptCore, and every
performance instinct you formed was shaped by an engine React Native has since moved away from entirely. Hermes is
a mobile first JS engine that compiles to bytecode ahead of time (at build), instead of parsing and compiling
JavaScript source on every app launch, which is most of why startup time (TTI) improved and memory use dropped
versus JSC. It runs its own concurrent garbage collector (Hades) tuned to avoid the long pause the world GC stalls
that used to show up as dropped frames. Hermes became the default engine in 0.70 (2022), and in 0.84
(February 11, 2026) "Hermes V1", a rewritten compiler and bytecode format with an improved JIT, became the
default over the original Hermes, reportedly delivering roughly 10, 15% TTI improvements on complex views; verify
Hermes V1's exact current status and any remaining JSC support before asserting specifics, since this keeps moving.

Bridgeless mode is the second half of the runtime delta: it became the default in 0.74 for apps with the New
Architecture enabled, became the real world default in 0.76 when the New Architecture itself went default, and as
of 0.82 it's the only mode, the opt out flags are ignored. Say "disabled," not "deleted": 0.82 explicitly kept the
Legacy Architecture APIs in the codebase and scheduled their removal to start in the following version.

The payoff of learning this precisely: your 2018 debugging heuristics are not just outdated, they're actively
wrong now. "Reduce bridge traffic" and "batch your native calls" were the correct, load bearing advice in a world
where every native call was a serialized message on a queue. In a bridgeless app with synchronous JSI calls, that
advice is close to meaningless, the actual costs shifted to things like JS thread work, Fabric's layout/commit
cost, and bundle size/startup compilation, not message passing overhead. Walking into 2026 still optimizing for
"fewer bridge calls" is a tell that you haven't updated the model, not that you're being careful.

Produce the artifact: a written two column table, "my 2018 perf heuristic" vs. "what's actually true in a
2026 bridgeless/Hermes V1 app," with each row justified in a sentence, not just asserted.

Cross link React Native L05 for list specific
performance work rather than re teaching it here.

Handle: can reason about startup time and frame drops using the 2026 runtime model rather than 2018 bridge heuristics
Intermediate The Expo Renaissance, Prebuild, Config Plugins, EAS, and the Death of a False Binary.

Cluster: Toolchain & Greenfield

In 2018, "Expo vs. bare React Native" was a real and painful fork: Expo meant a managed sandbox with no room for
custom native code, and the moment your app needed something Expo's managed runtime didn't expose, which any
BLE scanning app needs immediately, you "ejected" into bare RN and gave up the managed tooling for good. That
binary decision no longer exists, and the instinct to say "we need native modules, so Expo is out" is arguably the
single most dated opinion you could voice in a FIXD interview, given that FIXD's whole SDK is native BLE modules.

What replaced it is continuous native generation. prebuild regenerates the and native project
directories from your app config on demand, instead of you hand maintaining checked in native projects forever.
Config plugins are small, composable functions that programmatically modify the generated native project (add a
permission string, register a native module, tweak an Info.plist key) so that regeneration doesn't wipe out
customizations. Development builds, a custom build of your own app with the Expo dev client baked in, replace
Expo Go for any app that needs custom native code, which is now the normal path, not a fallback. EAS Build, Submit,
and Update are Expo's managed cloud CI for building, store submission, and over the air JS updates.

Verify current specifics before repeating them, as this moves fast: SDK 54 was the last release supporting the
Legacy Architecture; SDK 55 removed the newArchEnabled config option entirely (there's nothing left to opt out
of); SDK 56 shipped inline native modules (write Swift/Kotlin files directly inside your project, with TypeScript
interfaces generated for you, no separate module package needed), a stable Expo UI (SwiftUI/Jetpack Compose native
primitives available from JS), and forked the pieces of React Navigation that depends on (see
Rung 6); SDK 57 tracks RN 0.86, re check expo.dev/changelog before quoting any of this as current.

Produce the artifact: a written toolchain ADR for a hypothetical AppraisalPRO shaped app that must own custom
BLE native code end to end, take an actual position (Expo with prebuild + dev builds + inline or standalone
native modules, vs. bare RN) and defend the real tradeoffs, not a hedge.

Cross link React Native L06
and Design Docs & ADRs.

Handle: can make and defend a greenfield toolchain decision for an app that must ship custom native ble code
Intermediate The Library Layer Reset, Navigation, Server State, Animation, and Lists.

Cluster: Toolchain & Greenfield

Nearly every library you reached for reflexively in 2018 has been displaced by something built on the New
Architecture's capabilities, and naming a dead default out loud is an instant, avoidable credibility leak in a
senior interview. Four resets to know cold.

Navigation: React Navigation is still central, but a significant 2026 development is that Expo Router, the
file based router most new Expo apps use, forked the internal pieces of React Navigation it depends on, and
no longer lists as a dependency at all. That means imports
do not simply coexist with a modern Expo Router app without migration; Expo ships a codemod that rewrites those
imports to, and the runtime API (, file based routing) is
unchanged. Verify current majors and the exact fork boundary before asserting specifics in an interview.

Server state: the 2018 reflex, hand rolled Redux with thunks or sagas manually tracking loading/error/data
flags for every request, has been broadly displaced by TanStack Query, which treats server data as a cache with
its own lifecycle (staleness, refetch, invalidation) rather than state you manually synchronize. Client only state
(UI toggles, ephemeral form state) shrank correspondingly to something lightweight like Zustand instead of a global
Redux store.

Animation: Reanimated 2 introduced worklets, functions that run on the UI thread instead of the JS thread, which is precisely the mechanism that finally solved the bridge era jank you fought directly. Reanimated 4 is the
first stable release of that next generation; the worklets runtime was split out into its own
package (a dependency of Reanimated 4, requiring its own Babel plugin entry), and Reanimated
4 added a declarative, CSS compatible animation API alongside the imperative worklet API. RN 0.82 also shipped a
newer animation backend under the hood, verify the current major and interaction before asserting details. Also
note, so you never misname it in conversation: on the web side, became the independent motion
package in November 2024 (import from now), not directly relevant to RN, but the kind of stale
name that outs a candidate as behind.

Lists: FlashList v2 is a ground up, New Architecture only rewrite (it will not run on the old architecture at
all) that measures items synchronously via the New Architecture's layout capabilities and no longer requires you to
estimate item sizes, a real pain point in FlashList v1 and in FlatList before it.

Produce the artifact: a "my 2018 default becomes the 2026 default becomes why it changed" table covering all four areas
above, each row defensible in one or two sentences, not just a name drop.

Cross link React Native L03,
L04, and
L07.

Handle: can name the 2026 default library for each major concern and explain what it displaced and why
Advanced Owning the SDK, TurboModules, Codegen, and Bridging to Swift and Kotlin.

Cluster: Native SDK Ownership

This rung maps almost exactly onto the job FIXD is actually hiring for, "build and maintain our React Native SDK,
including the native modules that bridge to our iOS and Android scanning code", and it's where you have a real,
underappreciated edge: your resume lists Swift + SwiftUI and Kotlin + Compose. The native side of this job is not
foreign to you. Only the binding layer between JS and that native code has changed shape.

The authoring loop, concretely: write a TypeScript spec describing the module's methods, types, and events; run
Codegen against it to produce the native interface stubs (Objective C/Swift protocol conformance on iOS, a Java/
Kotlin interface on Android); implement the actual logic in Swift and Kotlin against those generated interfaces;
wire the module up for autolinking. Because the JS spec and the native signatures are generated from the same
source, they cannot silently drift the way your 2018 bridging code could, contrast that directly with what you
actually did at DWM: RCT EXPORT METHOD macros, hand written bridging headers, manual type marshaling between JS
and Objective C, and a typo'd method or argument name failing silently at runtime instead of at compile time.

There's a real three way architectural choice to make and defend here, not just one "correct" answer. TurboModules
are the framework native, dependency free primitive, no extra package, maximum long term stability, more
boilerplate. The Expo Modules API trades some of that raw control for real ergonomic wins, noticeably less
boilerplate in the Swift/Kotlin implementation, tighter integration with Expo's config plugin and prebuild model.
Nitro Modules (from the package) target near zero overhead JSI bindings generated by
its "Nitrogen" codegen from TypeScript interfaces, aimed at performance critical native surfaces; treat its
benchmark claims as vendor reported rather than settled fact, and note it is still pre 1.0 as of mid 2026, actively developed, not yet a boring, universally battle tested default the way TurboModules is. For an SDK meant
to bridge to real time BLE sensor streaming, the performance ceiling argument for Nitro is plausible; the maturity
argument against it (pre 1.0, smaller ecosystem, fewer battle scars) is equally real, and a senior engineer should
be able to hold both at once rather than picking the trendy answer.

Produce the artifact: a real spec to implementation module, however small (even a single method that returns a
device's Bluetooth adapter state), taken all the way from TypeScript spec through Codegen through a working Swift
and Kotlin implementation, plus a short written recommendation for which of the three authoring APIs a scanning
SDK like AppraisalPRO's should use, and why, including what you'd revisit if the ecosystem answer changes.

This rung does not re teach New Architecture theory from scratch, that's Rung 3 and
React Native L08.

Handle: can author a typed native module from spec to generated glue to swift and kotlin implementation and choose defensibly among the competing authoring apis
Advanced The Hard Part Nobody Warns You About, BLE, Permissions, and the Background Lifecycle.

Cluster: Native SDK Ownership

FIXD's product is an OBD II sensor talking to a phone over Bluetooth Low Energy, so BLE is the actual domain of
the job, and BLE is where mobile engineers genuinely bleed, because the hard problems here are not JavaScript
problems at all. Learn the real mechanics rather than a JS library's abstraction of them: the GATT model
(peripherals expose services, which expose characteristics; you read a characteristic's value, subscribe to
notifications on it, or write to it); why scanning and connecting are inherently asynchronous, order sensitive, and
prone to silent, ambiguous failure (a scan that finds nothing might mean "no device nearby" or "permission denied"
or "Bluetooth radio off", and distinguishing those matters).

The platform stories diverge sharply and both need real, current research rather than memory, verify against
current platform docs before asserting anything specific. iOS Core Bluetooth has its own state restoration model
for reconnecting after the OS kills a backgrounded app, and specific background modes that must be declared to keep
a BLE connection alive off screen. Android's runtime permission model for Bluetooth has a genuinely painful history:
older Android versions required location permission just to scan for BLE devices at all (because BLE scan results
can reveal physical location), and newer Android (12+) introduced the dedicated BLUETOOTH SCAN and
BLUETOOTH CONNECT runtime permissions, with a neverForLocation manifest flag an app can declare on
BLUETOOTH SCAN to assert it never derives location from scan results and skip the location permission requirement
entirely, a real improvement, but only if you know to ask for it correctly.

The reason this is a native module problem and not something a JS library can fully paper over: the connection's
actual lifecycle outlives the JS context entirely (a backgrounded or killed JS runtime doesn't tear down an active
BLE connection the OS is still managing), backgrounding rules are enforced at the OS level below anything RN
controls, and streaming sensor data wants an event emitter surface pushing data into JS, not a request/response
call JS initiates. Survey the ecosystem ( and peers) but frame the real design question as
what belongs behind the SDK boundary, invisible to app code, versus what the SDK should actually expose to JS.

Frame it vividly, because it's true: BLE is not a phone call. It's shouting across a crowded, noisy room at someone
who may have already left, may not have heard you, or may answer a full second later after you've moved on.

Produce the artifact: a written connection lifecycle state machine, scanning becomes connecting becomes discovering
services/characteristics becomes subscribed becomes degraded becomes reconnecting, with explicit transitions for permission denial,
timeout, and unexpected disconnect on both platforms.

Be explicit with yourself here: you have no verified BLE production history. This rung builds real, defensible
understanding of the domain, it does not certify that you've shipped it, and Rung 10 will require you to say so.

Handle: can design a ble connection lifecycle that survives permissions backgrounding reconnection and partial failure on both platforms
Expert Greenfield Architecture and Shipping in 2026.

Cluster: Native SDK Ownership

FIXD's posting says "own the architecture of a greenfield mobile app, and help set our technical direction", this
rung assembles Rungs 1, 8 into the actual artifact that job produces on day one: an architecture doc, not a
lecture. Cover the decisions that simply didn't exist as decisions in 2018. New Architecture vs. old is no longer
a choice, 0.82 settled it by removing the alternative. Expo with prebuild vs. bare RN is a real, live decision
(Rung 5). Which module authoring API the SDK is built on is a real, live decision (Rung 7). Newer still: where the
SDK/app boundary actually sits and how the SDK is versioned and consumed as its own package by the app (and
potentially by other FIXD surfaces); monorepo shape; and how strict the TypeScript configuration should be from
day one, given Codegen's move toward generating types from source.

Cover the debugging and shipping delta honestly too, since your 2018 toolkit here is genuinely dead: Flipper's
first party integration was deprecated starting in RN 0.73, removed from the default template in 0.74, and the
Flipper repository itself was archived (read only) on September 26, 2025. React Native DevTools, a Chrome
DevTools Protocol based experience built specifically for Hermes, has been the default debugging experience since
0.76 (October 23, 2024) and has kept gaining features since (0.86 added light/dark theme emulation inside the
DevTools panel itself). Then EAS Build/Submit and OTA update mechanics, covered here only as the delta from the
2018 experience you actually had, Jenkins pipelines and manual App Store Connect / Play Console uploads, not as
a shipping tutorial; store signing, staged rollout, and review process live at
Mobile Release & App Store and
React Native L09/
L10.

FIXD also explicitly lists "comfortable using AI coding tools to work efficiently" as a skill. Include an honest
note on what that actually looks like in a fast moving ecosystem where a model's training data goes stale on
exactly this kind of version specific fact: use AI tools for scaffolding, boilerplate, and known patterns, but treat
any AI generated version number, API name, or "this is the current default" claim as a hypothesis to verify against
current docs, never trust it silently, which is the same discipline this whole guide has tried to model.

Produce the artifact: a real greenfield architecture ADR set for an AppraisalPRO shaped SDK + app, New
Architecture (a given), toolchain choice, module authoring API, SDK/app boundary, TypeScript strictness, each
decision with a one paragraph rationale and an explicit "what would make me revisit this."

Handle: can write the opening architecture doc for a greenfield rn app plus sdk and defend every decision including the ones he would revisit
Expert The Honest Narrative, Speaking About a Seven Year Gap Without Inflating It.

Cluster: The Interview Artifact

This rung follows the securing ai systems L10
convention exactly, and produces the actual interview artifact in three parts, with hard anti inflation rails
throughout.

Part one, the real Hera OnSite story, in first person, spoken register, in the agency spine shape "I saw becomes I
chose becomes I did becomes the team executed becomes I owned the outcome." Grounded only in verified facts: Software Engineer at
DWM Comprehensive Facility Solutions, Albany NY, February 2018, June 2019; one of two engineers responsible for
all B2B projects company wide, owning architecture, design, and system reliability; designed and developed Hera
OnSite, a React Native app that tracks and bills jobs for contractors, alongside a broader stack of React, C.NET/ASP.NET MVC, SQL Server, Jenkins, IIS, and Twilio. Every unknown gets an explicit
placeholder rather than an invented detail, whether it shipped to the App Store or Play Store, how many
contractors actually used it, whether it had any custom native modules, whether it worked offline. Do not fill any
of those gaps with a plausible sounding guess; an unverified specific stated as fact is worse than no detail at all.

Part two, the unhedged boundary paragraph, standing completely alone, with no "however I do have." rescue
clause tacked onto the end of it. Say plainly: you have not shipped production React Native since June 2019; your
subsequent roles, Ghostery (2019, 2021), Hook (2022), Doxy.me (2023, 2025), were web and desktop work, not mobile;
Snowboarding Insights is a video analysis coaching platform, not a React Native app; you have never shipped Fabric,
TurboModules, or Codegen in production, only studied and built with them outside of a shipped product; you have
roughly 1.5 years of production React Native experience against FIXD's stated 5+ year bar, and that gap is real, say the number, don't let the interviewer discover it by cross examination. The reason to volunteer this rather
than let it surface under questioning: an unprobed gap reads as something being hidden, while a named gap makes
everything on the other side of the line, the architecture instinct, the Swift/Kotlin, the felt memory of exactly
what was wrong with the 2018 bridge, read as credible instead of inflated. This is the same logic as the
pilot with forty honest hours framing: bounded, named experience that's true beats unbounded experience that
isn't, every time it gets tested.

Part three, the live reflex, a short silent checklist to run the moment a CTO starts describing the
AppraisalPRO SDK out loud, improvised in the room from Rungs 7, 8 rather than recited from a script: where does
native state outlive the JS context (a live BLE connection, a background scan)? What crosses the JS/native
boundary, in which direction, and how often, a single connect call, or a continuous stream of sensor events? What
does the type contract at that boundary actually look like, and who owns keeping it honest, a hand written type,
or something Codegen generates from a spec?

Rails: never let this rung drift into coaching him to imply currency he doesn't have. "I've read about Fabric"
must never soften into "I've worked with Fabric" mid conversation. State the genuine asymmetric edges plainly and
only the ones that are real: real Swift and Kotlin on the resume, having actually felt the old bridge's specific
pain rather than only reading about it, and real B2B architecture ownership at DWM, not inflated ones.

Cross link Interview Stories (the DWM/Hera OnSite story lives in the S1, S12
bank), Interview Tact, and Rubric.

Handle: can tell the real hera onsite story state the gap unhedged and architect their sdk live without a single inflated claim


Part 4. High Level Lesson.

React Native Catch Up: The Seven Year Gap, Voice Edition.
One file, ten parts. Paste this whole thing into a mobile chat and talk through it out loud, ask it to
quiz you, explain a part back to you, or go deeper on anything. It's self contained: you don't need the
other lesson files to get the full 2018 to 2026 picture.

Why this exists: you're prepping for a Senior Engineer, React Native role at FIXD Automotive, a
35 40 person, bootstrapped Atlanta company (10 engineers, CTO Eric Pate, founded 2014/15 by Georgia Tech
grads) that makes an OBD II car diagnostics sensor. You'd own AppraisalPRO, a B2B mobile app for used car
dealers: plug in the sensor, scan the car, get a repair cost estimate back, so the dealer can price a trade in
fairly. It launched from stealth in June 2024, built on FIXD's base of 130 million plus OBD scans across
5 million plus vehicles. The job wants someone to "own the architecture of a greenfield mobile app," build the
React Native SDK including the native modules that bridge to the iOS and Android scanning code, and lists
"5+ years building and shipping production React Native apps" as a key skill, plus Bluetooth/BLE experience,
native module/TurboModule development bridging to Swift or Kotlin, Ruby on Rails backend exposure, and comfort
with AI coding tools.

The honest math: your only production React Native experience is Hera OnSite, a job tracking and billing
app you built at DWM Comprehensive Facility Solutions between February 2018 and June 2019, about a year and
a half, as one of two engineers who owned all of DWM's B2B software (the rest of that stack was React, C.NET, ASP.NET MVC, SQL Server, Jenkins, IIS, and Twilio). You have not shipped React Native code since June
That's a seven year gap against a "5+ years" bar you don't technically meet. This guide's job is to
close the technical gap, so you can talk fluently about everything that changed, and to arm you with an
honest way to talk about the experience gap. It is not a script for pretending the gap doesn't exist. If you
catch yourself wanting to fudge a number or imply Hera OnSite was bigger than it was, stop, Part 10 covers
exactly how to handle this in the room.

A note on precision: React Native moves fast, and some version numbers below may have ticked forward again by
the time you read this. Treat the shape of each change (bridge becomes JSI, class components becomes hooks, bare RN becomes
Expo first, Redux becomes Zustand + TanStack Query) as durable. Treat specific version numbers as "true as of when
this was written," worth a quick sanity check if it matters in the moment.

Part 1 Beginner: The Seven Year Gap, Mapping What Actually Changed.

Lesson handle: you can draw the 2019 to 2026 delta timeline from memory and point to exactly where your
own knowledge stops.

Intuition.

Picture React Native in June 2019 as a house you moved out of. Seven years later you're moving back in. The
street address is the same, components, View, StyleSheet, but someone gutted the plumbing, rewired the
electrical, and knocked out a wall you used to lean on. Touch things the way you remember and you'll get a
shock. This guide is the inspection report before you touch anything.

What's actually happening.

When you left, in mid 2019, this was the world: class components were the default (though hooks had just
shipped in React Native 0.59, March 2019, you brushed past this at the tail of your tenure, but didn't build
muscle memory with it). JS to native communication went through "the bridge", an asynchronous, serialized,
batched message passing system. Every prop update, every native call, got JSON stringified, thrown over the
bridge, and parsed on the other side. It worked, but was slow for high frequency things like scroll linked
animations or camera frame processing, and made native modules clunky to author. There was no Hermes yet
(Facebook's own JS engine, announced July 2019, the month after you left). There was a hard fork between
"bare React Native" (full native code access) and "Expo" (a managed layer that hid native code entirely,
meaning Expo apps genuinely couldn't do custom Bluetooth work). Redux plus redux thunk or redux saga was the
default answer to state management. React Navigation existed in an early form.

Here is the honest shape of everything that changed underneath that address, roughly in order:
2019, 2020: Hooks become the normal way to write components. Hermes ships as an opt in engine.
2021, 2023: The "New Architecture", JSI (a synchronous C++ layer replacing the async bridge), Fabric
(the new renderer), TurboModules (the new native module system), and Codegen (generates typed glue between
JS and native from a spec you write), is built and made available, opt in, alongside the old bridge. Expo
ships "prebuild" and config plugins, quietly killing the bare vs managed divide: custom native code and
Expo's tooling, together.
October 2024, RN 0.76: the New Architecture becomes the default for new projects, the version
where it stops being a special opt in and becomes just "how React Native works."
October 2025, RN 0.82: the old bridge is removed entirely. No opt out flag, no
escape hatch. A library never updated for the New Architecture breaks your build.
Along the way: Redux gets displaced by Zustand (client side state) plus TanStack Query (server state, cache, retries, refetch on focus, built in). React Navigation moves through major versions toward
native feel navigation primitives. Reanimated reaches a major version requiring the New Architecture
outright. FlashList, built by Shopify, becomes the answer for large scrolling lists once FlatList shows
jank, by recycling rendered rows instead of destroying and recreating them.

So: you left right as hooks arrived and Hermes was announced. Everything from "the bridge is going away"
onward, most of the substantive architectural change, happened entirely in your gap. That's the scope of
what Parts 2 through 9 cover.

The workflow (copy this).

When you're orienting yourself in any unfamiliar feeling piece of 2026 React Native, ask these three
questions in order:
Is this a New Architecture concept? (JSI, Fabric, TurboModules, Codegen), if yes, it postdates you
entirely; treat it as genuinely new material.
Is this a library layer swap? (Redux becomes Zustand/TanStack Query, navigation, Animated becomes Reanimated,
FlatList becomes FlashList), if yes, the concept is familiar; only the tool changed. Learn the new API
surface, not the underlying problem.
Is this a component layer or tooling concept? (hooks, TypeScript, Expo prebuild/EAS), you had a few
months' exposure at most; budget real learning time, but the mental model isn't foreign once you see it.

Produce the artifact.

Out loud, without looking anything up: name one thing from each of the three buckets above, and say one
sentence on why it exists (what problem it solves). If you can do six sentences total, you've internalized the
map.

Pitfalls.
Don't assume "I used React Native for a year and a half" and "I've used modern React Native" are the same
claim, they aren't, and conflating them is the exact overstatement Part 10 warns against.
Don't treat every unfamiliar term as equally deep. Fabric is a genuine architectural rewrite; FlashList is
"FlatList, but faster." They deserve different amounts of study time.

Terms used.
Bridge, the old async JSON serialized JS and native communication layer, removed in RN 0.82.
New Architecture, the JSI/Fabric/TurboModules/Codegen system, default since RN 0.76.
Hermes, Meta's own JavaScript engine for React Native, built for fast startup on mobile.

Going deeper.

The full technical breakdown of the New Architecture pieces lives in././react native/ index.md
(its L08 teaches JSI/TurboModules/Fabric from first principles). Parts 3, 4 below give you the version tuned
for someone who already knows the old bridge system and just needs the delta.

Check yourself.

What are the four pieces of the New Architecture, and what did each replace?

JSI replaced the async bridge (sync C++ communication layer). Fabric replaced the old UI manager/renderer.
TurboModules replaced the old native module system. Codegen replaced hand written bridging glue by generating
typed code from a spec.

Which RN version made the New Architecture the default, and which version removed the old bridge entirely?

0.76 (October 2024) made it default. 0.82 (October 2025) removed the old bridge with no opt out.

Part 2 Beginner: Hooks and TypeScript, The Component Layer He Missed by Three Months.

Lesson handle: you can rewrite a 2018 era class component with lifecycle methods into a typed hooks
function component, and explain why the mental model changed, not just the syntax.

Intuition.

A class component is a filing cabinet: state lives in labeled drawers (this.state), and you have fixed forms
to fill out at fixed moments, componentDidMount when the cabinet is first placed in the room,
componentDidUpdate whenever a drawer changes, componentWillUnmount when the cabinet gets hauled away. Hooks
throw out the filing cabinet. A function component is more like a recipe that gets re read from the top every
time an ingredient changes, and useEffect is a sticky note on the recipe that says "also do this side thing
whenever these specific ingredients change." It's not a reorganization of the same furniture, it's a
different way of thinking about "what does this component do over time."

What's actually happening.

In your DWM era code, a stateful component looked like this:

Notice the bug prone part: the fetch logic is duplicated between mount and update, and it's easy to forget one
of the two spots when the fetch logic changes. In 2026 hooks plus TypeScript style:

The fetch logic exists in exactly one place, useEffect re runs it automatically whenever jobId changes,
because jobId is in the dependency array. That array is the whole mental model: "re run this effect whenever
any of these values differ from last render." Get it wrong (omit something you read inside the effect) and you
get stale closure bugs, the effect keeps using an old value because React was never told to re run it. This
is the single most common hooks mistake, and ESLint's rule exists to catch it.

The cleanup function  replaces componentWillUnmount, it runs before
the next effect fires and on unmount, closing race conditions like "user navigated away before the fetch
resolved, don't call setJob on an unmounted component."

TypeScript is the other half of the shift. In 2018 2019 RN codebases, PropTypes (a runtime prop checker) was
the closest thing to type safety, and it only caught mistakes at render time. By 2026, TypeScript is the
default for new React Native projects, Expo's templates are TypeScript first, catching a jobId typed
number instead of string at compile time. The practical skill isn't "know TypeScript syntax" so much as
"type props, state, and API responses so the compiler catches mismatches you used to catch at runtime, or not
at all."

Other hooks worth fluency in: useState (the drawer, a let like binding tied to a render), useEffect (the
sticky note for side effects), useMemo (cache an expensive calculation unless its inputs changed),
useCallback (cache a function reference, mostly to avoid re triggering effects or child re renders that
depend on referential equality), and useRef (a mutable box surviving re renders without triggering one, the
modern replacement for instance variables like this.someTimer).

The workflow (copy this).

When you hit a class component in old code (or in your own memory) and need the hooks equivalent:
Every this.state.x becomes a useState pair.
Every read of this.props becomes a destructured function argument.
componentDidMount logic and the matching componentDidUpdate logic for the same concern merge into one
useEffect, with the changing values it depends on listed in the dependency array.
componentWillUnmount logic becomes the function returned from that useEffect.
Type the props with an inline type or interface; type useState generics where the initial value doesn't
make the type obvious (, not ).

Produce the artifact.

Say out loud: "a useEffect with an empty dependency array runs, one with runs, and one with no
array at all runs." (Answers: once, on mount only / whenever x changes between renders / after every
single render, which is almost always a bug if it does anything expensive or has side effects.)

Pitfalls.
Forgetting a value in the dependency array, the classic stale closure bug where an effect keeps a variable
frozen from whenever it last ran.
Treating useEffect as a religious requirement for anything on mount, if you can compute a value straight
from props/state during render, do that instead of stuffing it into an effect that calls setState.

Common misconception.
"Hooks are just class components with different syntax." No, the lifecycle framing (mount/update/unmount
as separate buckets) is gone. Hooks reframe everything around "what should happen when these specific values
change," why one useEffect can replace logic once split across two class methods.

Terms used.
Stale closure, a function (like an effect callback) that captured an old value from a previous render
because it wasn't told to re run when that value changed.
Dependency array, the second argument to useEffect/useMemo/useCallback listing what should trigger
a re run.

Going deeper././react/ index.md and././typescript/ index.md cover hooks and TypeScript
in general React depth, this section is scoped to what changed for you specifically between 2018 and 2019.

Check yourself.

Why does the hooks version of JobDetail above not have the "duplicated fetch logic in two places" bug the class version has?

Because one useEffect with as its dependency handles both "first render" and "jobId changed", there's no separate mount vs. update code path to keep in sync.

Part 3 Novice: Why the Bridge Died, JSI, Fabric, TurboModules, and Codegen.

Lesson handle: you can explain to a CTO what was wrong with the 2018 bridge and what JSI replaced it with,
without reciting marketing copy.

Intuition.

The old bridge was like two people in separate rooms passing notes under the door, every note has to be
written out in full sentences (serialized to JSON), slid under the door (sent across the bridge), and read
back out (deserialized) before either side can act on it. It's asynchronous by nature: you can't get an
instant answer, you can only send a note and wait for a note back. JSI knocks the door down. JS and native code
now share the same room and can call each other's functions directly and synchronously, the way two objects in
the same process normally do.

What's actually happening.

JSI (JavaScript Interface) is a C++ layer that lets JavaScript hold direct references to native C++
objects and call methods on them synchronously, no serialization, no queue, no waiting for a batch. This is
the foundational change; Fabric and TurboModules are both built on top of it.

Fabric is the new renderer. In the bridge era, a component tree change computed a new "shadow tree" on the
JS side and threw the whole diff over the bridge for native to apply, asynchronously. Fabric puts the shadow
tree in C++, shared between JS and native via JSI, so layout and commit happen synchronously and native code
reads current tree state directly instead of waiting for a bridge message, this is what makes measuring a
view's layout, or syncing a native gesture with a JS driven animation, dramatically less janky.

TurboModules replace the old native module system. In 2018 2019, every native module was eagerly loaded at
startup whether used or not, and every call went through the same JSON serialize and queue pipeline as
everything else. TurboModules are lazily loaded (only initialized the first time JS calls into them) and,
sitting on JSI, calls can be synchronous when needed.

Codegen makes TurboModules and Fabric components type safe and consistent between JS and native. You write
a TypeScript (or Flow) spec describing a native module's interface, and Codegen generates the actual
C++/Objective C++/Java glue at build time. Real shift in authoring: in 2018 you hand wrote bridging boilerplate
on both sides and hoped the types matched. In 2026 you write one spec file and the boilerplate is generated,
so a mismatch is a build error instead of a runtime crash.

Concretely, a 2026 TurboModule spec file looks something like this:

Codegen reads that spec and generates the native side interface you implement in Swift/Kotlin (covered in
depth in Part 7). This is directly relevant to the FIXD role, "build and maintain our React Native SDK,
including the native modules that bridge to our iOS and Android scanning code" is describing exactly this
spec to native workflow.

The workflow (copy this).

When asked "what changed architecturally," give the chain in order, cause to effect:
JSI replaces the async bridge with direct, synchronous JS to native object references.
Fabric uses JSI to put the shadow tree somewhere both JS and native can read it synchronously, that's
what kills the render diff serialize send round trip.
TurboModules use JSI so native modules can be lazily loaded and called synchronously when needed, instead
of all loaded at startup and always async.
Codegen generates the typed glue between a TypeScript spec and the native implementation, so the interface
is enforced at build time instead of trusted at runtime.

Produce the artifact.

In one breath, answer: "what specifically was slow about the old bridge, and which New Architecture piece
fixes it?" (Async round trip per call becomes JSI. Whole tree diffing over the bridge becomes Fabric's shared shadow tree.
Every module loaded eagerly becomes TurboModules' lazy loading.)

Pitfalls.
Don't describe the New Architecture as "just faster" without saying why, interviewers push on mechanism,
not marketing adjectives.
Don't confuse Fabric (the renderer) with Codegen (the code generation tool), different problems.
As of RN 0.82 there is no opt out, don't frame this as a 2026 greenfield choice; it's simply how RN works.

Terms used.
Shadow tree, the intermediate representation of your component tree used for layout calculation before
it's committed to actual native views.
Lazy loading (TurboModules), a native module is only initialized the first time JS calls into it, not
at app startup.

Going deeper././react native/ index.md L08 builds JSI/Fabric/TurboModules from scratch with more native code
detail. Part 7 below picks this up specifically for authoring the FIXD style scanning SDK.

Check yourself.

What specific problem does JSI solve that Fabric and TurboModules both depend on?

JSI lets JS hold direct, synchronous references to native C++ objects instead of communicating through an
async serialized bridge. Fabric uses this to share the shadow tree; TurboModules use it for synchronous,
lazily loaded native calls.

Part 4 Novice: The Runtime Underneath, Hermes, Bridgeless, and a New Performance Model.

Lesson handle: you can reason about startup time and frame drops using the 2026 runtime model rather than
2018 bridge heuristics.

Intuition.

In the bridge era, performance problems mostly lived in one place: "something is waiting on a bridge round
trip." In 2026, the runtime itself changed underneath you, so the performance questions shifted from "is the
bridge congested" to "did Hermes precompile this, and is anything falling back onto the old bridge shaped
patterns even though the bridge is gone."

What's actually happening.

Hermes is Meta's own JavaScript engine, purpose built for mobile, announced the month after you left DWM.
Its headline feature is bytecode precompilation: instead of shipping raw JS source parsed on every launch,
Hermes compiles JS to bytecode ahead of time (at build), so startup only loads and runs bytecode, a
meaningfully different profile than the old JSC (JavaScriptCore) default. Hermes has been RN's default engine
for a while, and by 2026 it's simply assumed.

"Bridgeless" describes RN's runtime once the async bridge is fully gone (since RN 0.82 removed it
outright, this is just "how it works now"). The practical performance consequence: you stop reasoning about
"batch these bridge calls together," because there's no batched async queue to optimize around. What matters
instead: is expensive synchronous work blocking the JS thread; are native modules actually lazy loading via
TurboModules or eagerly initializing anyway; is list rendering (Part 6) recycling views or destroying/
recreating them.

For a BLE heavy app like AppraisalPRO, this matters concretely: real time sensor data streaming over Bluetooth
used to risk bridge congestion (dozens of readings per second all serialized and queued). With JSI based
synchronous calls, high frequency native to JS data doesn't fight a serialization queue the same way, though
you still have to avoid flooding the JS thread with more updates than the UI can render (throttling/batching
is still your job, just not fighting the bridge to do it).

The workflow (copy this).

When diagnosing a performance issue in 2026 RN, check in this order:
Is expensive synchronous work blocking the JS thread (heavy computation in a render path, a big JSON parse,
a non virtualized huge list)?
Is a native module doing eager, expensive initialization at startup instead of lazy TurboModule init?
Is Hermes bytecode precompilation actually enabled (it should be, by default, but verify in the build
config if something looks like source is being parsed at runtime)?
Is a high frequency data stream (sensor data, scroll position, gesture tracking) updating JS state faster
than the UI can usefully re render, regardless of how fast the underlying transport now is?

Produce the artifact.

State in one sentence what changed about where you'd look for a startup time regression, 2026 versus 2019.
(2019: the bridge queue or JSC parsing raw source. 2026: JS thread blocking work, an eagerly initialized
native module, or, rarely, since it's default, a Hermes precompilation misconfiguration.)

Pitfalls.
Don't diagnose a 2026 perf issue by reaching for "bridge congestion", that vocabulary retired with the bridge.
Don't assume "New Architecture" automatically means "fast", a flooded state update loop from a Bluetooth
stream can still overwhelm the JS thread even with JSI's synchronous calls; the transport got faster, your
app's update discipline still matters.

Terms used.
Hermes, Meta's JS engine for React Native; precompiles to bytecode for faster startup.
Bridgeless, describes RN's runtime once it no longer relies on the old async bridge at all (the norm
since the bridge's removal in 0.82).

Going deeper././react native/ index.md covers Hermes internals and profiling tools in more depth than this
orientation needs.

Check yourself.

What's the headline performance feature of Hermes, and what problem does it solve?

Ahead of time bytecode precompilation, app startup loads and runs bytecode instead of parsing raw JS source
on every launch.

Part 5 Intermediate: The Expo Renaissance, Prebuild, Config Plugins, EAS, and the Death of a False Binary.

Lesson handle: you can make and defend a greenfield toolchain decision for an app that must ship custom
native BLE code.

Intuition.

In 2018 2019, "Expo or bare React Native" was a real fork in the road, like choosing between a rental car
(Expo, convenient, but you can't pop the hood) and buying your own car (bare RN, full access, but you're on
the hook for maintenance). By 2026 that fork is mostly gone. Expo built a garage door into the rental car:
"prebuild" generates the actual native iOS/Android project folders on demand, so you get Expo's tooling and
full native code access whenever you need it.

What's actually happening.

Prebuild is the mechanism that killed the false binary. Instead of Expo hiding the native and
folders permanently (the old "managed workflow"), generates those folders from your
app config plus any installed config plugins, on demand. You can add custom native code, custom Swift/Kotlin
modules, whatever you need, and to regenerate the native folders (say, after upgrading Expo), you re run
prebuild instead of hand reconciling merge conflicts in native project files.

Config plugins make this maintainable for third party native dependencies: instead of manually editing
Info.plist, AndroidManifest.xml, or Xcode settings every time a library needs a permission or native SDK
hook, a config plugin declares those changes in JS/JSON, and prebuild applies them deterministically. For a
BLE sensor SDK, this is exactly the mechanism for declaring Bluetooth permissions across both platforms'
manifests in one place instead of hand maintaining two native codebases.

EAS (Expo Application Services) is Expo's cloud build/submit/update platform, it replaced "you need a Mac
to build iOS locally" for teams that don't want to maintain build infra. EAS Build supports build caching that
cuts clean build times meaningfully, and "EAS Update" handles over the air JS updates to already shipped apps
(OTA and store submission live in././mobile release and app store/ index.md, not re taught here).

The practical decision for a greenfield BLE scanning app like AppraisalPRO: you'd almost certainly start
from Expo's tooling (prebuild + EAS) rather than truly bare React Native, specifically because prebuild no
longer forces a tradeoff between Expo's dev experience/build tooling and custom native BLE code, you get
both. What still matters is whether a given native BLE library ships as a config plugin compatible package or
whether you'll be hand authoring native modules yourself (Part 7 8 territory), a question about the specific
library, not Expo versus bare as a philosophy.

The workflow (copy this).

When defending a toolchain choice for a greenfield native heavy app:
Start from Expo's tooling by default in 2026, the old "Expo can't do native code" objection is stale.
Confirm whether native dependencies (BLE library, etc.) ship config plugins; if not, write one or hand edit
after prebuild, still less painful than bare RN was in 2019.
Use EAS for build/submit unless there's a concrete reason to self host (compliance, cost at scale, a build
environment EAS doesn't support).
Treat "prebuild" as a regeneratable artifact, not a hand edited source of truth, check in app config and
plugins, not necessarily every native file (teams vary; know your project's convention).

Produce the artifact.

Say out loud, in two sentences: why the 2019 "Expo vs. bare RN" framing is outdated, and what specifically
replaced it as the actual decision point for a BLE heavy greenfield app.

Pitfalls.
Don't answer "would you use Expo for a BLE app" with a flat no, that's a 2019 answer to a question the
ecosystem has since made obsolete.
Don't imply Expo apps still can't touch native code, the single most out of date thing you could say here.

Common misconception.
"Expo is for simple apps, bare RN is for serious/native heavy apps." Roughly true in 2018 2019. Since
prebuild, it's not a capability distinction anymore, just a tooling preference, serious, native heavy
greenfield apps commonly start from Expo's tooling now precisely because prebuild removed the capability gap.

Terms used.
Prebuild, generates native / project folders from your Expo config, on demand.
Config plugin, declares native project changes (permissions, manifest entries, native SDK hooks) in
JS/JSON so prebuild applies them deterministically.
EAS, Expo's cloud build/submit/update platform.

Going deeper././mobile release and app store/ index.md covers EAS build/submit and OTA updates in
shipping depth.

Check yourself.

What specific mechanism killed the "Expo can't do custom native code" limitation?, which generates the actual native iOS/Android project folders on demand from your config, so
you get full native code access without giving up Expo's tooling.

Part 6 Intermediate: The Library Layer Reset, Navigation, Server State, Animation, and Lists.

Lesson handle: you can name the 2026 default library for each major concern and explain what it displaced
and why.

Intuition.

Four different rooms in the house got new furniture, and each swap was solving a real complaint people had
about the old furniture, this isn't churn for its own sake.

What's actually happening.

Server state: Redux/redux thunk becomes TanStack Query, with Zustand for client state. Redux's original sin was
never "state management" in the abstract, it was that people used it for everything, including data that
came from a server and needed caching, retries, and refetch on focus logic Redux gave no help with (you
hand wrote all of that in thunks/sagas). TanStack Query is purpose built for that: give it a query key and a
fetch function, and it handles caching, dedup of in flight requests, retries, and refetch on focus
automatically. Zustand picks up the smaller remaining job, genuinely client side state (is a modal open, what's
the current form draft), with a tiny API and none of Redux's action/reducer/dispatch ceremony. The 2026
default pairing is TanStack Query for anything server sourced, Zustand for everything else.

Navigation: React Navigation, several majors later. Same name you'd remember, but it's moved through
multiple major versions, with the current line pushing toward native feeling navigation primitives (native
bottom tabs, native stack transitions) rather than JS reimplemented ones, navigation indistinguishable from a
fully native app's, which matters for a polished B2B tool dealers use daily.

Animation: Animated becomes Reanimated. RN's built in Animated API had a real limitation: animation logic
ran on the JS thread, so a busy JS thread (a network response, a big re render) could stutter it. Reanimated
runs animation logic on the UI thread directly, decoupled from JS thread congestion, worklets (functions
marked to run on the UI thread) let you write gesture driven or physics based animation that stays smooth even
when JS is busy. Reanimated's current major version requires the New Architecture outright, old architecture
apps are stuck on an earlier, unmaintained release, itself an argument for "no reason to be on old
architecture in 2026."

Lists: FlatList becomes FlashList (for large lists). FlatList is still the default and fine for short to
medium lists. FlashList, built by Shopify's React Native team, is a recycler pattern list, it reuses already
rendered row components instead of destroying and recreating them as you scroll, the same idea Android's
RecyclerView and iOS's UITableView cell reuse have always used natively. 2026 guidance roughly: FlatList
for small to medium lists, FlashList once you see real jank or large datasets (low hundreds of items and up),
LegendList for teams pushing the absolute limit.

The workflow (copy this).

When asked "what would you use for X" in a 2026 greenfield app, answer in this shape: name the current default,
name what it replaced, name the specific complaint about the old tool that the new one fixes. That third part
is what separates "I read a blog post" from "I understand why this happened":
Server state becomes TanStack Query (replaced hand rolled Redux thunks; fixes: no built in caching/retry/refetch).
Client state becomes Zustand (replaced Redux for non server state; fixes: action/reducer/dispatch ceremony for
simple state).
Navigation becomes React Navigation, current major (replaced earlier RN Navigation eras; fixes: JS simulated nav
feeling less native than users expect).
Animation becomes Reanimated (replaced Animated; fixes: JS thread bound animation stuttering under load).
Large lists becomes FlashList (supplements FlatList; fixes: destroy/recreate row churn on big lists).

Produce the artifact.

Pick any two rows above and say, out loud, the "replaced X, fixes Y" sentence for each without looking.

Pitfalls.
Don't say "Redux is dead" flatly, plenty of production apps still run it; it's just not the 2026 default
for a greenfield app.
Don't recommend FlashList for every list reflexively, for a short settings screen, FlatList is still
right. Knowing when not to reach for the fancier tool is part of the signal.

Terms used.
Worklet (Reanimated), a function marked to run on the UI thread instead of the JS thread, enabling
animation that survives JS thread congestion.
Recycler pattern (FlashList), reusing already rendered row components as you scroll instead of
destroying and recreating them.

Going deeper.

None of these libraries are RN specific concepts you're missing wholesale, they're mature answers to problems
you already understood (state, navigation, animation, list rendering) with 2019 era tools. If you want deeper
practice with any single one, that's a "go build something" exercise more than a "read another lesson" one.

Check yourself.

What specific complaint about Redux does the TanStack Query + Zustand pairing address, and how do the two libraries divide the work?

Redux gave no built in help for server state concerns (caching, retries, refetch on focus), people hand wrote
that in thunks/sagas. TanStack Query owns anything that came from a server; Zustand owns genuinely client side
state, with far less boilerplate than Redux's action/reducer/dispatch pattern.

Part 7 Advanced: Owning the SDK, TurboModules, Codegen, and Bridging to Swift and Kotlin.

Lesson handle: you can author a typed native module from spec to generated glue to Swift and Kotlin
implementation, and choose defensibly among the competing authoring APIs.

Intuition.

Writing a TurboModule in 2026 is like filling out a permit application before you build: you describe exactly
what the finished structure will expose (the spec), the city (Codegen) generates the exact scaffolding both
crews need to build against, and then the iOS crew (Swift) and the Android crew (Kotlin) build to that shared
scaffolding independently, confident their two structures will actually connect at the doorway.

What's actually happening.

The authoring workflow has three stages, and this is the concrete version of what Part 3 introduced:

Stage 1, the spec. You write a TypeScript interface extending TurboModule, listing the exact methods,
argument types, and return types the native module exposes to JS. This is the single source of truth for the
module's shape, both platforms' native implementations are built to satisfy it.

Stage 2, Codegen. At build time, Codegen reads that spec and generates the native side protocol/interface
files: an Objective C++ protocol on iOS, a Java/Kotlin abstract class on Android. You never hand write this
glue layer, it's regenerated from the spec every build, which is exactly what makes a spec change
impossible to silently mismatch with a native implementation (it becomes a build error instead).

Stage 3, the native implementation. You implement the generated interface in Swift (iOS) and Kotlin
(Android). This is where the actual Bluetooth/OBD II scanning code lives, the TurboModule is the typed
doorway JS calls through, not where the scanning logic itself lives.

A real nuance worth knowing by name: there are competing authoring APIs on top of this core workflow.
Facebook's own turbo module templates are one option; Callstack's community driven "Nitro Modules" project is
a newer, increasingly popular alternative aiming for less boilerplate and faster JSI native bindings than
hand rolled Codegen specs in some cases. A defensible 2026 answer isn't "I'd use X" flatly, it's "the core
mental model (typed spec becomes generated glue becomes native implementation) is fixed by the New Architecture itself;
which specific authoring tool sits on top is a build time/DX choice I'd evaluate against the team's tooling
and how actively each option is maintained at decision time." Don't over commit to a specific third party tool
as guaranteed current, verify what's actively maintained when you're actually making the call.

Error handling across the boundary matters because it's a common bug source: native errors need to become
JS catchable errors with useful codes, not crash the app or silently resolve with garbage data. The Swift/
Kotlin examples show the shape, reject with a string error code plus a human readable message the JS layer
explicitly handles (a CONNECT FAILED shown to the dealer as "couldn't connect to your scanner," not a raw
stack trace).

The workflow (copy this).

Authoring a new native module, in order:
Write the TypeScript Spec interface, this is a design step, not busywork; get the method signatures and
event shapes right before touching native code, because changing them later means regenerating and
re implementing on both platforms.
Run Codegen (via your build tooling) to generate the native protocol/interface files.
Implement the generated interface in Swift for iOS.
Implement the generated interface in Kotlin for Android.
Design error codes deliberately, decide up front what native failure modes exist (device not found,
permission denied, connection timeout, malformed sensor data) and give each a stable string code the JS
layer can branch on.

Produce the artifact.

Talk through, out loud, the three stage pipeline (spec becomes Codegen becomes native implementation) using the
CarScanner example above, without looking at the code block.

Pitfalls.
Don't hand write the native glue layer that Codegen generates, reintroduces the drift out of sync problem
the New Architecture was built to eliminate.
Don't let native errors surface as raw crashes or silent failures, design the error code vocabulary
deliberately.
Don't claim confident familiarity with a specific third party authoring tool without verifying it's still
current at interview time, name the durable workflow first, the tool choice second, with a "I'd verify
what's current" caveat.

Terms used.
Spec (TurboModule), the TypeScript interface defining a native module's JS facing shape; the single
source of truth Codegen builds from.
Generated glue, the native protocol/interface files Codegen produces from the spec at build time.

Going deeper././react native/ index.md L08 has additional JSI/TurboModule mechanics. Part 9 below covers how
this SDK authoring workflow fits into a full greenfield architecture doc.

Check yourself.

What are the three stages of authoring a TurboModule, in order, and what's the single source of truth?

Spec (TypeScript interface) becomes Codegen (generates native protocol/interface files) becomes native implementation
(Swift + Kotlin, implementing the generated interface). The spec is the single source of truth.

Part 8 Advanced: The Hard Part Nobody Warns You About, BLE, Permissions, and the Background Lifecycle.

Lesson handle: you can design a BLE connection lifecycle that survives permissions, backgrounding,
reconnection, and partial failure on both platforms.

Intuition.

BLE isn't a normal API call where you ask once and get an answer. It's a radio conversation with someone who
might walk out of range, whose battery might die, and who you're legally required to ask permission from
twice, once to even see them, once to actually talk to them. The connection lifecycle is the whole job here,
not a footnote.

What's actually happening.

Permissions are a two layer, two platform problem. On iOS, Bluetooth access requires an Info.plist
usage description string plus, on recent iOS versions, an explicit runtime permission prompt the user can
deny. On Android, BLUETOOTH SCAN and BLUETOOTH CONNECT are now separate runtime permissions from location
access (older Android tied BLE scanning to location permission, confusing users, "why does a car scanner app
want my location?"). A production BLE feature has to handle: not yet requested, denied, denied and don't ask
again (Android), and revoked after grant (the user can do this mid session in system settings on both
platforms). Each needs its own UI state, not one generic "BLE not available" fallback, a dealer standing next
to a car needs to know why the scanner isn't connecting, not just that something's wrong.

The connection lifecycle has more states than "connected/disconnected." A realistic BLE state machine for
a scanning session looks roughly like: idle becomes scanning becomes deviceFound becomes connecting becomes connected becomes scanning
for service becomes subscribed becomes receiving data, with error/retry branches off nearly every state (device not found
within timeout, connection dropped mid scan, service discovery failed, characteristic subscription failed).
Treating this as a boolean "connected" flag is the single most common mistake, it can't represent "we were
connected, lost the signal, are we reconnecting or should the user re pair."

Backgrounding is where most BLE bugs live in production. iOS and Android both aggressively suspend or kill
background app activity, and BLE connections do not survive that by default. iOS has specific Bluetooth
background modes you must declare for scanning/connection to continue while backgrounded (with real
restrictions on what's allowed), and Android's background service and battery optimization constraints vary by
OEM (some manufacturers are notoriously aggressive beyond stock Android). For a dealer facing scan tool, the
realistic decision is: don't promise background scanning works everywhere, design the UX around foreground
scanning, and treat background survival as a bonus you'd only claim after testing against the OEMs your
dealers actually use.

Reconnection needs to be deliberate, not automatic and silent. If a connection drops mid scan (walked too
far, a metal chassis blocking the signal, the sensor's battery), the app needs a visible "reconnecting."
state with a bounded retry count and a clear failure message, not an infinite silent retry loop.

The workflow (copy this).

Designing a BLE feature for a device scanning app:
Map every permission state on both platforms explicitly (not requested / denied / denied permanently /
revoked after grant) and design a UI state for each, don't collapse them into one generic error.
Model the connection lifecycle as an explicit state machine, not a boolean, with named states for scanning,
connecting, connected and idle, connected and streaming, and disconnected was connected (distinct from
never connected).
Decide, deliberately, what your backgrounding guarantee is, foreground only is a legitimate, honest answer
for many products; don't imply background reliability you haven't tested against real OEM variance.
Build reconnection as a visible, bounded retry state, never a silent infinite loop.

Produce the artifact.

Sketch, out loud, the state machine states for a scanning session (idle through receiving data) and name one
plausible failure branch off each state.

Pitfalls.
Don't model BLE connection as a boolean, can't express "was connected, attempting recovery" vs. "never
connected."
Don't conflate iOS's Bluetooth permission model with Android's, genuinely different, and Android's
location permission history is a real point of user confusion worth explaining.
Don't promise background reliability as a blanket feature, varies by OS version and, on Android, by OEM.

Terms used.
State machine (BLE), modeling a connection as a set of named states with explicit transitions, instead
of a single connected/disconnected boolean.
OEM variance, differences in how individual Android manufacturers modify stock background process
behavior, which affects background BLE reliability unpredictably.

Going deeper.

This is genuinely specialized, product specific territory, the general React Native guide doesn't cover BLE.
This section is as deep as the guide goes; real fluency here comes from building or studying an actual BLE
integration.

Check yourself.

Why is a boolean "connected" flag inadequate for a BLE scanning session?

It can't represent intermediate/recovery states, "was connected, lost signal, currently attempting
reconnection" is a distinct, important state from "never connected," and a boolean collapses both to false.

Part 9 Expert: Greenfield Architecture and Shipping in 2026.

Lesson handle: you can write the opening architecture doc for a greenfield RN app plus SDK and defend
every decision, including the ones you'd revisit.

Intuition.

An architecture doc for a greenfield app is a bet placed in public, on purpose, you write down which
tradeoffs you're accepting now so that six months later, when something hurts, whoever inherits it can tell
whether it hurts because of a bad call or because the world changed. The skill isn't "know the right answer,"
it's "make a defensible call and say out loud what would make you revisit it."

What's actually happening.

Stitching Parts 3 through 8 into one opening architecture decision set for something like AppraisalPRO:

Toolchain: Expo first via prebuild + config plugins (Part 5), full native BLE access without giving up
Expo's build/update tooling. EAS for build/submit unless there's a specific reason to self host.

Architecture baseline: New Architecture, full stop, as of RN 0.82 there's no old architecture option left
to debate, and the ecosystem (Reanimated's current major, for one) increasingly assumes it anyway.

State layer: TanStack Query for anything server sourced (repair cost estimates, vehicle data, dealer
account info from the Rails backend), Zustand for client only state (in progress scan session, UI state). A
place to be honest about revisiting it: if the scan session state machine (Part 8) needs something Zustand
doesn't serve well, time travel debugging of a complex multi step BLE session, say, that's a legitimate
reason to reconsider, not a sign the original call was wrong.

Native SDK: the spec becomes Codegen becomes Swift/Kotlin pipeline from Part 7, with the BLE lifecycle discipline from
Part 8 baked into the native implementation layer, not bolted on later. A concrete decision worth stating
explicitly: keep scanning/BLE logic in native code behind the TurboModule boundary, keep business logic
(what a reading means, how to price a repair estimate) in JS/TypeScript talking to Rails. That split keeps
native focused on "talk to the hardware reliably" and JS focused on "talk to the business", also the natural
boundary for who can safely touch which side of the codebase.

Backend integration: the job lists Rails as the backend and GraphQL as "exposure to," not a hard
requirement, TanStack Query works the same whether the transport is REST or GraphQL; the query key and fetch
function model doesn't change. Honest answer if asked: "I haven't worked with Rails specifically, but the
RN side pattern is agnostic to that, TanStack Query talks to whatever endpoint shape the backend exposes."

What you'd flag as open, not settled: exact background BLE guarantees pending OEM testing (Part 8);
whether a third party native module authoring tool beyond hand rolled Codegen specs is worth adopting (Part, a call to make with the team once you know what's actively maintained; and how much FlashList vs.
FlatList matters depends on how large the dealer's list data gets in practice, learned from real usage.

The workflow (copy this).

Structure for an opening architecture doc:
State the toolchain decision and the one sentence "why now" (prebuild killed the old tradeoff).
State the architecture baseline as a given, not a choice (New Architecture, no debate needed in 2026).
State the state management split (server vs. client state) and the one condition that would make you
revisit it.
State the native/JS boundary explicitly, what lives in Swift/Kotlin, what lives in TypeScript, and why.
List open questions explicitly, distinct from settled decisions, signals judgment, not indecision.

Produce the artifact.

Out loud, give the five point structure above filled in for AppraisalPRO in under two minutes, the way you'd
say it in a whiteboard style interview conversation.

Pitfalls.
Don't present every decision as equally uncertain, reads as indecisive. Distinguish "settled, here's why"
from "genuinely open, here's what would resolve it."
Don't skip the native/JS boundary question, "own the architecture. build the SDK" is the job description.

Terms used.

(No new terms, this section synthesizes Parts 3, 8.)

Going deeper.

There's no further lesson beyond this one for architecture specifically, this is the synthesis. Part 10
covers how to talk about all of this, including the experience gap, out loud in the actual interview.

Check yourself.

What's the concrete native/JS boundary this guide argues for in the AppraisalPRO SDK, and why?

BLE/scanning logic lives in native Swift/Kotlin behind the TurboModule boundary; business logic (what a
reading means, pricing) lives in JS/TypeScript talking to the Rails backend. This keeps native code focused on
hardware reliability and JS focused on business logic, a natural ownership boundary too.

Part 10 Expert: The Honest Narrative, Speaking About a Seven Year Gap Without Inflating It.

Lesson handle: you can tell the real Hera OnSite story, state the gap unhedged, and architect their SDK
live without a single inflated claim.

Intuition.

The gap isn't a hole to hide, it's a fact to state plainly and immediately follow with evidence that you've
already closed the part of it that matters for the job. A good boxer doesn't pretend they haven't been hit;
they show they're still standing and still landing punches. The worst version of this conversation is one
where the interviewer discovers the gap themselves, mid conversation, because you tried to talk around it.

What's actually happening.

The real Hera OnSite story, as far as it's verifiably known: at DWM Comprehensive Facility Solutions,
February 2018 to June 2019, you were one of two engineers responsible for all of DWM's B2B software
company wide, architecture, design, and system reliability, across React, C.NET, ASP.NET MVC, SQL Server,
Jenkins, IIS, and Twilio. Within that, you designed and built Hera OnSite, a React Native app that tracks and
bills jobs for contractors. That's what's on the record.

Ben: confirm before the interview, did Hera OnSite ship to the App Store/Play Store or stay internal/pilot;
roughly how many contractors used it (don't invent a number if unsure); did it have any custom native modules
or was it pure JS/RN; did it have any offline capability, AppraisalPRO's field scanning use case makes this a
fair follow up question.

The honest framing of the gap, stated plainly: "My hands on production React Native experience is from
2018 to 2019, at DWM, about a year and a half, where I was one of two engineers owning all the company's B2B
software and built a contractor job tracking app in React Native. I haven't shipped React Native code since
then, so there's a real seven year gap between what I know cold and what's current. What I've done to prepare
is go deep on exactly what changed architecturally, the move off the bridge to JSI/Fabric/TurboModules, the
Expo prebuild changes, current state management and navigation defaults, so I understand not just that things
changed but why, and I can talk through how I'd architect a native BLE SDK the way this role needs, even
though the specific 2020 2025 hands on years the posting asks for aren't there." One honest paragraph, not a
hedge everything ramble, not a single inflated number.

Why this framing works better than either extreme: overclaiming ("I've basically been doing this the whole
time") is discoverable within two follow up questions and burns trust for the rest of the interview. Underselling
("I probably don't even qualify") wastes real value, systems level judgment from owning a company's entire
B2B stack as one of two engineers, and cross stack experience (React, C, SQL Server, a shipped RN app) that
doesn't evaporate because seven years passed. The honest middle: name the gap once, don't apologize for it,
then spend the rest of the conversation demonstrating you closed the technical half through the depth Parts
1 9 cover.

A live architecture moment, if asked to sketch the SDK on the spot: don't reach for a memorized answer, walk the actual reasoning, out loud, using Part 7's three stage pipeline and Part 9's native/JS boundary.
Naming the why behind each choice, not just the what, is what separates "I looked this up beforehand" from
"I understand this well enough to reason about it live", and the second is what a "help set our technical
direction" hire needs to demonstrate.

On "comfortable using AI coding tools", a skill you can speak to directly without any gap at all: this
very guide was built through exactly that kind of AI assisted, verified research and synthesis workflow, a
legitimate, concrete answer if it comes up.

The workflow (copy this).

If directly asked "you don't have 5 years of React Native, why should we hire you for this":
Confirm the fact plainly, don't minimize or contest it. "That's right, my hands on RN experience is from
2018 2019, not continuous since."
State specifically what you did about it, not "I've been reading up," but: "I mapped every architectural
change since I left, bridge removal, New Architecture, toolchain and library shifts, well enough to
reason about them, not just recite them."
Redirect to transferable weight the gap doesn't diminish: owning a full B2B stack as one of two engineers,
shipping a mobile app end to end, adjacent stack experience (React, C, SQL Server) showing the underlying
judgment travels across stacks.
Offer to demonstrate live rather than just assert, walk the SDK architecture reasoning (Part 9) right
there if they're open to it.

Produce the artifact.

Say the one paragraph honest framing above, out loud, from memory, in under 45 seconds, without a single
number or claim you can't back up if pressed on it.

Pitfalls.
Never state a specific number (contractors served, app store rating, padded "RN experience" years) that
isn't independently confirmed, the placeholder above exists precisely so you fill in
only what's actually true before this happens for real.
Don't let the honest gap paragraph turn into over apologizing, say it once, plainly, then move into
demonstrated depth.
Don't manufacture native module claims about Hera OnSite if unsure, "I'd need to check whether that app had
custom native modules or was pure JS" is a fine, honest answer.

Common misconception.
"If I don't meet the years of experience bar, I shouldn't apply / should pretend I do." Neither is right.
Companies list "5+ years" as a filter heuristic, not a hard wall, a hiring manager who reaches a real
conversation with someone who clearly understands the current architecture, asks sharp questions, and is
transparent about the gap is often more confident in that person than someone technically at 5 years but
shallow. The honesty itself is a positive signal for a "help set technical direction" role, not just risk
mitigation.

Terms used.

(No new terms, this section is entirely about how to talk, not what to know.)

Going deeper././interview stories/ index.md holds your full story bank (S1 S12), including the DWM/Hera
OnSite story in more general interview form, this section is the FIXD specific, gap aware version of that
story.

Check yourself.

What are the four steps in the workflow for handling a direct "you don't meet the 5 year bar" question?

Confirm the fact plainly (don't minimize) becomes state specifically what you did to close the technical gap becomes
redirect to transferable weight the gap doesn't diminish (full stack ownership, shipped mobile app, adjacent
stack experience) becomes offer to demonstrate live rather than just assert.

Why is repeating the "I know I don't have 5 years" caveat multiple times worse than stating it once?

Stated once and plainly, it reads as confident honesty. Repeated, it reads as over apologizing and undercuts
the demonstrated depth that's supposed to carry the rest of the conversation.

Closing: the one page version of this whole guide.

If you only remember one page: the bridge died (JSI/Fabric/TurboModules/Codegen replaced it, no opt out since
RN 0.82), hooks and TypeScript are just how components are written now, Expo's prebuild killed the old
"managed vs. bare" tradeoff so a BLE heavy greenfield app gets Expo's tooling and full native access, Redux
gave way to TanStack Query plus Zustand, Animated gave way to Reanimated, FlatList gets replaced by
FlashList once lists get big, a native module is authored as a typed spec Codegen turns into generated
Swift/Kotlin glue, BLE needs a real state machine and honest backgrounding limits, not a boolean and a
promise, and your own gap is real, stated once, plainly, then followed by depth that shows you closed the
technical half of it.

Ben: before the interview, fill in the Hera OnSite confirmation placeholder in Part 10, App Store/Play
Store shipping status, rough contractor usage, custom native modules or not, offline capability. Everything
else here is either verified against current sources or explicitly framed as something to double check.


Part 5. The Seven Year Gap.

The Seven Year Gap, Mapping What Actually Changed.
Before you can relearn React Native, you need an accurate map of exactly what moved, when, and how far, not a vague sense of "it's probably different now."

Tier: Beginner Lesson handle: can draw the 2019 to 2026 delta timeline from memory and locate his own knowledge boundary on it

Intuition.

Imagine you learned to drive stick shift in 2019, in a car with a carburetor, drum brakes, and a paper road atlas
on the passenger seat. You drove it well, you could rebuild the carburetor blind. Then you parked it for seven
years. When you come back to "driving" in 2026, the muscle memory in your hands (clutch, shifter, mirror checks)
is still real and still transfers. But the car itself has fuel injection, disc brakes, and a GPS that reroutes you
in real time, and worse, some of what you knew isn't just outdated, it's actively wrong for the new car. Pumping
the brakes to avoid lockup is the correct reflex for drum brakes; on a modern car with anti lock brakes it fights
the system that's trying to help you stop faster. That's not "a little behind," that's a specific, namable
mismatch between an old mental model and a new mechanism.

This lesson is about drawing that map before you touch a single line of code. You shipped Hera OnSite on React
Native's old bridge, the equivalent of the carburetor era. You left in June 2019, three months after Hooks
landed and one month before Hermes was even announced. Almost everything that defines "modern React Native" in
2026 was built after you stopped watching. The goal here isn't to make you feel behind, it's the opposite: once
you can see the exact shape of the gap, it stops being a vague fog of anxiety ("I don't know what I don't know")
and becomes a short, concrete list of named things to learn. A senior engineer walking into FIXD doesn't need to
have used every version, they need to know precisely where their knowledge stops and be able to say so.

What's actually happening.

Where you actually were, precisely.

You worked on Hera OnSite at DWM from February 2018 to June 2019. To calibrate exactly what that means in RN
years, here's the timeline of what shipped while you were building it, and what shipped the moment you left:
RN 0.59, March 12, 2019. This is the release that shipped Hooks (useState, useEffect, etc.) as a
stable feature, alongside an updated JavaScriptCore for Android and a "Lean Core" effort to split libraries out
of the main repo. You were three months from leaving DWM when this landed. Ben: confirm whether Hera OnSite
had already migrated to Hooks/functional components by the time you left, or whether it was still class
components with lifecycle methods the whole way through
Hermes announced, July 12, 2019. Facebook announced Hermes, a new JS engine built specifically for React
Native, optimized for app start time and memory footprint on Android. This is one month after you left DWM.
You never worked with an app running on Hermes, Hera OnSite almost certainly ran on JavaScriptCore (JSC), the
general purpose JS engine RN used by default at the time.

So the honest baseline is: you know the bridge era architecture (JS thread and native thread talking through
an asynchronous, JSON serializing bridge), you know JSC, and you know RN right at the hinge point where
Hooks arrived but before the ecosystem reorganized around them. Everything downstream of that hinge, the New
Architecture, Hermes as a first class citizen, the modern toolchain, happened entirely without you in the room.

The delta timeline, verified (2019 becomes 2026).

This list is intentionally version numbered and dated, because vague statements like "they redid the architecture
at some point" are exactly what makes a comeback engineer sound rusty in an interview. Being able to say "0.76,
October 2024" instead of "recently" is the whole point of this lesson.

Correction to flag explicitly: an earlier draft of this guide's outline guessed that bridgeless mode became
default in 0.78. That's wrong, verified against the React Native blog, bridgeless became the default (when New
Architecture is enabled) in 0.74, six months earlier than guessed. This is exactly the kind of detail you
must re verify rather than trust from memory or a secondhand summary, including this one, a year from now.

The one sentence version of the whole timeline.

Hooks (2019) changed how you write components. Everything from 2022, 2026 changed how the JS side talks to the
native side, bridge becomes JSI becomes bridgeless becomes New Architecture only. Those are two completely different axes of
change, and conflating them is the single most common way people misdescribe "what's new in React Native."

What's genuinely new vs. what's the same idea with a new name.

This distinction is what separates sounding senior from sounding like you crammed a changelog. Some of what
looks unfamiliar is a real paradigm shift; some of it is repackaging.

Genuinely new (a different mechanism, not just a new name):
JSI (JavaScript Interface) replacing the bridge. The old bridge serialized every native and JS call to JSON and
passed it asynchronously through a queue. JSI lets JavaScript hold direct references to C++ host objects and
call native methods synchronously, no serialization. This is a real architectural break, not a rename, it's
covered in depth in React Native L08 rather than here.
Hermes as a bytecode compiling engine. JSC parses and JITs JS at runtime on device. Hermes precompiles to
bytecode ahead of time, trading JIT peak throughput for dramatically faster startup and lower memory, a
different engine philosophy, not a faster JSC.
The freeze then removal of the Legacy Architecture (0.80 becomes 0.82 becomes 0.84). This isn't a deprecation warning
you can ignore for years like you might in some ecosystems. By 0.82 the old bridge path is gone from the
runtime, not just discouraged.

Same idea, new name or new default (don't over claim novelty here):
"Bridgeless" is not a new concept bolted on top of JSI, it is JSI finished. The bridge wasn't replaced by a
second new thing; bridgeless mode is what you get once JSI based communication covers everything the bridge
used to do and the bridge itself is deleted.
React Native DevTools replacing Chrome based remote debugging is a UX and delivery change (a purpose built,
unified debugger), the underlying idea of "attach a debugger to inspect JS state" isn't new, it's just no
longer piggybacking on Chrome's inspector.
Hermes V1 (0.82 default, 0.84 default) is best understood as Hermes's second major generation, not an
unrelated new engine, same lineage, compiler and VM rewritten for more performance headroom.

Where this lesson stops (on purpose).

This lesson is a map, not the territory. It deliberately does not re teach:
Hooks and the modern component model in depth, that's L02.
JSI, Fabric, TurboModules, and Codegen mechanics, that's L03, and the
general ladder's React Native L08 already teaches JSI/TurboModules/Fabric from
scratch if you need the fundamentals filled in rather than the delta.
Hermes internals and the bridgeless performance model, that's L04.
Store shipping mechanics (signing, OTA updates, staged rollout), that's
mobile release and app store, and it's relevant because FIXD's
role explicitly lists "shipping to the App Store and Google Play" as a key skill.

If you find yourself wanting to go deep on any single row of the table above, that's a signal to jump to the
lesson that owns it rather than trying to absorb it here.

The workflow (copy this).

This is how to build the self inventory, not just read one someone else wrote.
Re derive the timeline from primary sources, not memory. For each version boundary that matters (Hooks,
Hermes announced, Hermes default, bridgeless default, New Architecture default, Legacy Architecture frozen,
Legacy Architecture removed, Hermes V1 default), search directly and note the exact
date. Do not trust a summary article's date without cross checking the official blog post, summary articles
in this search turned up at least one stale/wrong claim (0.78 vs. 0.74 for bridgeless) during this lesson's
own research.
Classify every row as "shipped it," "read about it," or "never touched it." Be brutal here, "I read the
blog post when it came out" is not the same tier as "I built something with it."
Mark the hinge point. Draw a single vertical line on your timeline at March, July 2019. Everything left of
the line is your real, hands on experience. Everything right of the line is post departure, no exceptions,
no fudging.
Write down what you don't know about your own shipped work. You cannot answer questions about Hera OnSite
from vibes. Use the placeholders below as your literal to do list before any interview.
Re run this whole exercise again closer to the interview. This guide will visibly rot, by the time you
read it, a newer minor version than 0.86 likely exists. The workflow (search the primary source, verify the
date, classify honestly) is the artifact you keep; the specific version table is a snapshot.

Produce the artifact.

Build a single page personal timeline document, plain markdown is fine, a TIMELINE.md in your own notes repo
or paperstack workspace, with two things on it, buildable this week with nothing but a browser:
The delta table above, re verified in your own words, each row tagged,
or. Do this from scratch by visiting yourself for each version
rather than copying the table in this lesson, the point of the exercise is doing the verification, not
inheriting someone else's verification.
An honest Hera OnSite fact sheet, using this exact set of placeholders (fill in what you actually know,
leave the rest as literal markers you resolve before the interview):

Keep this document open in a tab through the rest of this guide, L10 (the honest narrative capstone) will ask
you to speak from it directly, unhedged, in an interview ready form.

Pitfalls.
Treating this as "I'm a little rusty." A little rusty is forgetting a hook's exact syntax. This is a
structural discontinuity, the runtime you shipped on (bridge + JSC) has been architecturally deleted from the
framework as of 0.82. Naming that precisely is more credible than either false modesty or false confidence.
Conflating the component layer changes (Hooks, 2019) with the bridge layer changes (JSI/bridgeless/New
Architecture, 2022, 2025). They happened on different timelines for different reasons. Mixing them up in
conversation is the fastest way to signal you're reciting a summary rather than understanding the shape of it.
Fabricating specifics about Hera OnSite to sound more impressive. Nothing in your resume states whether
Hera OnSite had native modules, shipped to the stores, or had any given user count. Inventing an answer under
interview pressure is far worse than saying "I'd need to confirm that, but here's what I clearly remember." The
placeholders above exist so you resolve this in a calm moment, not live.
Trusting a version number from a blog aggregator without checking the primary source. This lesson caught
its own outline's error (0.78 vs. the correct 0.74 for bridgeless by default) during research. Secondary
sources compress and sometimes garble dates; is the ground truth.
Assuming "New Architecture" is optional forever. It was optional from roughly 2018, 2024, became the default
in 0.76, and by 0.82 (Oct 2025) the old path is gone outright, opting out is no longer possible via flags.
Anything built at FIXD in 2026 will be New Architecture only by default; there's no "just use the old way"
fallback available to reach for.

Terms used.
Bridge (legacy), RN's original mechanism for JS and native communication: asynchronous, batched, JSON
serialized messages passed through a queue. Deprecated and functionally removed by RN 0.82.
JSI (JavaScript Interface), the C++ layer that lets JavaScript hold direct references to native objects
and call their methods synchronously, replacing the bridge's serialize and queue model. Deep mechanics in
React Native L08 and this guide's L03.
Bridgeless mode, the runtime state where the legacy bridge is not present at all and every native
interaction goes through JSI; became the default (with New Architecture enabled) in RN 0.74.
New Architecture, the umbrella term for JSI + Fabric (the new rendering system) + TurboModules (the new
native module system) + Codegen (typed glue code generation), as a replacement for the bridge era stack.
Hermes, Meta's JavaScript engine purpose built for React Native, precompiling to bytecode for fast startup
and low memory use, as opposed to JSC's runtime parse and JIT model. Default since 0.70; "V1" generation
default since 0.84.
JSC (JavaScriptCore), Apple's general purpose JS engine, RN's original default engine and almost certainly
what Hera OnSite ran on, since it predates Hermes's existence.
Legacy Architecture, the collective bridge + old rendering (UIManager) + old native module system, frozen
in 0.80 and removed outright by 0.82, 0.84.

Common misconception.
"React Native basically works the same as it did in 2019, they've just added some new libraries and Hooks."

This undersells the actual change by an order of magnitude. Hooks (2019) were a component authoring change layered
on top of the same bridge architecture you already knew. What happened between 2022 and 2026 is a different
category of change entirely: the transport layer between JavaScript and native code was replaced (bridge becomes JSI),
the default rendering system was replaced (UIManager becomes Fabric), the default native module system was replaced
(old NativeModules becomes TurboModules with generated glue via Codegen), and the old paths were then physically removed
from the framework, not just deprecated. If Hera OnSite is your only reference point, you have zero hands on
exposure to any of those four things, not "some new APIs to learn," but the entire spine that used to connect
your JS code to the device.

Check yourself.

Q1: What's the single dividing line in your own RN experience, and what's on each side of it?

March, July 2019 (RN 0.59 shipping Hooks, then Hermes being announced a month after you left DWM). Left of the
line: bridge era architecture, JSC, and RN right at the moment Hooks became stable. Right of the line: Hermes
becoming default (2022), bridgeless becoming default (2024), the New Architecture becoming default (2024) and
then becoming the only option (2025, 2026), and Hermes V1 (2026). Everything right of the line happened without
you in the room.

Q2: Name two changes that are genuinely new mechanisms, and two that are the same idea under a new
name or a new default. Why does that distinction matter in an interview?

Genuinely new: JSI replacing the bridge's serialize and queue model with direct synchronous native object
references; Hermes's ahead of time bytecode compilation replacing JSC's runtime parse and JIT model. Same idea,
repackaged: bridgeless mode isn't a new thing bolted onto JSI, it's JSI finished (the bridge deleted once JSI
covers everything); Hermes V1 is the next generation of the same engine lineage, not an unrelated new engine. It
matters because overstating novelty ("everything is completely different") reads as someone parroting a
changelog, while collapsing real breaks into "just an update" reads as someone who hasn't actually looked. Senior
engineers get the granularity right.

Q3: Why does it matter that bridgeless mode became default in 0.74, not 0.78 as an earlier draft of
this guide's outline assumed?

Two reasons. First, the concrete fact: getting the version wrong by four releases (roughly six months) is exactly
the kind of unforced error that undermines credibility when you're trying to demonstrate you've done real
homework on a fast moving ecosystem. Second, and more important, the process point: that error came from a
plausible sounding secondhand assumption, and it was only caught by going to the primary source
(reactnative.dev/blog) and checking. That's the habit this whole guide is trying to install, verify against the
primary source, every time, especially for anything you're about to say out loud in an interview.

Q4: What are the two axes of change in this timeline, and why shouldn't you merge them into one story?

Axis one: how components are authored (class components with lifecycle methods becomes Hooks + function components),
which changed in 2019, right as you were leaving. Axis two: how JS talks to native code (bridge becomes JSI becomes
bridgeless becomes New Architecture only), which changed across 2022, 2026, entirely after you left. They're driven by
different teams, different motivations (developer ergonomics vs. runtime performance), and different timelines.
Talking about them as one blob of "stuff that changed" is the fastest way to sound like you skimmed a changelog
rather than understanding what actually moved and why.

Going deeper.
React Native, the general RN ladder; its L08 teaches JSI/TurboModules/Fabric
from first principles if you want the mechanics rather than the delta framing this lesson gives you.
mobile release and app store, store shipping, signing, OTA
updates, staged rollout; directly relevant since FIXD lists App Store/Play Store shipping as a key skill.
interview stories, Ben's story bank; the Hera OnSite / DWM story lives
here and should get updated once the placeholders above are resolved.
Primary sources worth bookmarking directly: (the release note ground truth used
throughout this lesson) and (the canonical version list).

TL;DR.

You shipped Hera OnSite on the bridge era architecture, right at the hinge point where Hooks landed (March 2019,
three months before you left) but one month before Hermes was even announced (July 2019). Since then: Hermes
became the default engine (0.70, 2022), bridgeless mode became the default (0.74, 2024), the New Architecture
became the default (0.76, Oct 2024) and then became the only option as the Legacy Architecture was frozen
(0.80, Jun 2025) and removed outright (0.82, Oct 2025), and Hermes V1 became the new default engine (0.84, Feb, with 0.86 (Jun 2026) as the current release, focused on polish rather than another structural break. Two
of those are genuinely new mechanisms (JSI replacing the bridge, Hermes's bytecode compilation model); some of
the rest are the same idea shipping under a new name or a new default. The artifact this lesson produces is a
personal timeline you build yourself by checking directly, plus an honest Hera OnSite fact
sheet with explicit placeholders for everything you don't actually remember, so you never
have to improvise a fact about your own work under interview pressure.


Part 6. Hooks And Typescript Component Layer.

Hooks and TypeScript, The Component Layer He Missed by Three Months.
Ben left DWM in June 2019, three months after Hooks shipped and years before they became the only way anyone writes React Native. This lesson closes that specific, narrow, extremely fixable gap.

Tier: Beginner Lesson handle: can rewrite a 2018 era class component with lifecycle methods into a typed hooks function component and explain why the mental model changed

Intuition.

Picture Hera OnSite's component layer as a factory with a shift bell. componentDidMount is the 8am bell, everyone shows up, punches in, sets up their station, once. componentDidUpdate is a supervisor who walks the floor after every shift change and asks "did anything on your clipboard change? If so, react to it", and you, the engineer, had to manually diff the old clipboard against the new one (prevProps, prevState) to figure out what actually changed. componentWillUnmount is the closing bell, clean up your station before you leave. It's a beautiful mental model if your job is to schedule moments in a component's biological life: birth, growth spurts, death. That was React's model in 2018, and it's the one Ben has muscle memory for.

Hooks, specifically useEffect, killed the shift bell model and replaced it with a thermostat. A thermostat doesn't have a "mount" ritual or an "update" ritual. It has exactly one rule, running continuously: if the room temperature doesn't match the target, run the compressor until it does. It doesn't care whether this is the thermostat's first minute of existence or its ten thousandth, it just re checks its inputs (current temp, target temp) and reconciles. is that rule: "whenever dep doesn't match what it was last time I ran, re synchronize." It happens to also run once after the first render, because the first render is the first time the thermostat checks the room, but that's a side effect of the reconciliation model, not the point of it. The classic returning developer bug, the one that will out Ben as rusty in an interview if he doesn't drill it, is treating as "the new componentDidMount" and then being baffled when a useEffect with a stale closure keeps firing with old prop values, or when React 18/19's Strict Mode double invokes his effect in development and his "mount once" logic runs twice and breaks. The bell ringer thinks in events. The thermostat thinks in invariants. That reframe is the whole lesson.

What's actually happening.

The 2018 shape Ben shipped.

At DWM in 2018, 2019, a screen like Hera OnSite's job tracking view was almost certainly class based, because Hooks didn't exist yet (they landed in React 16.8, and RN picked them up in RN 0.59, released March 2019, three months before Ben left). The idioms of that era, all of which he has real muscle memory for:
with a constructor that does and binds handlers, or uses class field arrow functions to dodge the binding problem.
componentDidMount to kick off a fetch (job data from the ASP.NET MVC API, probably via fetch or axios) and to subscribe to anything (an event emitter, a Twilio SDK callback).
or its safer but still awkward replacement to react when a prop changed, this required Ben to manually write the "did the thing I care about actually change?" diff by hand every time.
componentWillUnmount to cancel timers, remove listeners, avoid the dreaded "Can't perform a React state update on an unmounted component" warning., the callback based way to run code after a state update actually lands, because setState was (and still is, for class components) asynchronous and batched.
from the package for lightweight runtime type documentation, TypeScript was a second class citizen in RN circles in 2018; plenty of shops, DWM's stack included React/JS not TS per the résumé, skipped static types entirely and leaned on PropTypes as the only form of "did I pass the right shape" checking.
Reuse via higher order components  or render props, because there was no way to extract "some stateful behavior" into a shareable unit without wrapping a component in another component.

None of this was wrong in 2018. It was the idiomatic, blessed way to write React Native. It is now a strong tell of a developer who hasn't touched the framework since 2019.

What replaced it, and why.

Function components + Hooks didn't just change syntax, they changed the unit of reuse and the mental model for synchronization. Two distinct things happened, and it's worth naming them separately because interviewers can tell the difference between someone who memorized useEffect syntax and someone who understands why the industry moved:

1. Hooks let you extract stateful logic without wrapping components. A custom hook can hold its own useState and useEffect and return, no wrapper component, no prop drilling through an HOC chain, no "wrapper hell" in the React DevTools tree. This is a real, structural improvement: HOCs and render props were workarounds for a limitation (components were the only unit that could hold state), and once functions could hold state via Hooks, the workarounds became unnecessary. This part is not a rename, it's a genuine capability that didn't exist before.

2. useEffect is a fundamentally different model from the lifecycle methods, not a renamed version of them. This is the part that trips up returning developers hardest, so it's worth being explicit about the mechanics:
Lifecycle methods let you hook specific moments (mount, update, unmount) and inside componentDidUpdate you manually compare old vs. new to decide whether to act.
doesn't know or care about moments. React just asks, after every render: "is this dependency array shallow equal to last render's array?" If not, it runs your cleanup function (if you returned one) from the previous run, then runs fn again. The mount case, the update case, and even remounts under Strict Mode are all just special cases of "the deps changed" (on mount, they changed from nothing to something).
Because fn is defined fresh on every render, it closes over that render's props and state by value, this is the infamous stale closure trap. A useEffect that reads jobId from an outer scope but forgot to list it in deps will silently keep using the jobId from whenever the effect last actually ran, not the current one. This class of bug did not exist in the class component world because this.props was always live.
The Rules of Hooks exist entirely to make this dependency tracking model possible: hooks must be called in the same order on every render (no hooks inside if, loops, or after an early return), because React identifies each hook by its call order slot, not by name. Break the order and React attaches your state to the wrong slot. ESLint's rule exists specifically to catch missed dependencies, treat every warning from it as a real bug report, not a lint nag to silence, because a returning developer's instinct is often to their way past it, which is exactly how stale closure bugs ship to production.
useState's setter is still technically async/batched (same as class setState), but the "run something after the update lands" idiom is no longer a callback argument, it's a second useEffect watching that piece of state, another instance of "thermostat, not bell."
useRef is the escape hatch for anything that needs to persist across renders without triggering a re render when it changes, the direct replacement for instance fields like this.timerId or this.scrollViewRef on a class.
useCallback and useMemo exist to fight a problem classes didn't have in the same way: because a function component's entire body re runs on every render, every inline function and object literal is a new reference each time, which can cascade into unnecessary child re renders or unnecessary effect re runs (if that new reference function is itself a dependency somewhere). and memoize across renders until their deps change. The trap for a class trained developer: reaching for these reflexively on everything ("classes only recreated methods once, so I should too!") is over engineering, React docs and the current community consensus both treat premature useCallback/useMemo as a smell. Use them when a stable reference is required (passed to React.memo'd children, or into another hook's dependency array), not as a defensive habit.

3. TypeScript went from optional to default, and PropTypes died along the way. Verified: React Native has generated TypeScript projects by default since RN 0.71. PropTypes' story is its own small history worth knowing precisely, because "PropTypes is dead" is a fact Ben can state confidently: React Native shipped a deprecation warning for PropTypes/ViewPropTypes in 0.66 (2021), removed it in 0.68, briefly restored it in 0.71 to give stragglers migration time, then removed it for good in 0.74. The framework's own guidance is explicit: migrate to a real type system (TypeScript) instead. So the DWM era idiom of isn't just old fashioned, the API it depends on has been physically deleted from the framework twice.

The newest layer on top of this, and the one Ben should be able to name even though it won't be load bearing at the junior end of a rewrite exercise: React Native 0.80 introduced an opt in Strict TypeScript API, which generates TypeScript types directly from React Native's own C++/Codegen source of truth rather than from hand maintained files, meaning the compiler catches drift between the JS facing types and the actual native API surface. This is the same underlying idea as Codegen for TurboModules applied to React Native's own built in APIs: types generated from a single source of truth, not typed twice by hand. You don't need to use it to be credible in an interview, you need to know it exists and why it's directionally where the ecosystem is headed (less hand typed glue, more generated and therefore trustworthy glue).

What's genuinely new vs. what's a rename.

Be precise about this distinction, because conflating them is what makes a comeback story sound hand wavy instead of sharp:
Genuinely new capability: stateful logic extraction via custom hooks without a wrapper component. There was no equivalent in the class era.
Genuinely new mental model: effects as continuous synchronization instead of lifecycle events as discrete moments. Same underlying React reconciliation engine, different way of thinking about when your code runs and why.
Mostly a rename with sharper edges: useState vs. this.state/this.setState, same batching semantics, same idea, different syntax, but now split into independent islands of state instead of one big state object, which pushes toward smaller, more composable pieces.
A deletion, not a replacement: PropTypes wasn't graduated into something else, it was removed from the framework and its job was handed to TypeScript, a tool that already existed in 2018 but wasn't RN's default.

The workflow (copy this).

When you hit a class component in unfamiliar (or your own rusty memory's) code and need to port it:
Identify every instance field and this.state key. Each independent piece of this.state becomes its own useState. Instance fields that don't need to trigger re renders (timers, subscriptions, refs) become useRef.
Walk every lifecycle method and ask "what is this actually synchronizing?" not "when does this fire?" componentDidMount that fetches data on a prop becomes a useEffect that depends on that prop. componentDidUpdate that diffs becomes a useEffect with in its dependency array, the diffing is now React's job, not yours. componentWillUnmount becomes the cleanup function returned from the matching useEffect.
Run ESLint's rule and trust it. Every value read inside the effect that isn't a useState setter or useRef.current and can change over time belongs in the dependency array. If including it would cause an infinite loop or over firing, that's a signal the effect is doing two things and should split, or the value needs its own useRef/useCallback treatment, not a signal to lie to the linter.
Replace with a TypeScript interface or type, and type the component's props parameter directly.
Replace any HOC wrapping ("this component needs X, so wrap it in withX") with a custom hook the component calls directly.
Delete the constructor and all manual calls. Arrow function component bodies and hooks don't have a this binding problem to solve.

Produce the artifact.

Reconstruct one real feeling screen from Hera OnSite's job tracking/billing flow, written the way Ben would have actually written it in 2018, 2019, then port it. This week, on your own machine, no scaffolding needed beyond a blank file, this doesn't require a running RN project, just valid TypeScript/JSX you can read and defend line by line.

Step 1, write the "as it probably was" version (class component, no types, PropTypes, manual lifecycle diffing). Use placeholders for anything you don't actually remember about the real app:

Step 2, port it to hooks + TypeScript, and write one comment per hook explaining what invariant it's maintaining, not what event it fires on:

Then write, in your own words, 3, 4 sentences answering: "Why does the ported version not need a componentDidUpdate equivalent at all?" (Answer to check against: because the single already covers both the mount case and the "jobId changed" case, they were never actually two different situations, just two different code paths in the lifecycle method model that the class API forced you to write separately.) If you can produce that answer cold, you have the handle for this lesson.

Pitfalls.
Treating as componentDidMount. It isn't semantically the same, it's a special case ("no external dependencies") of a general rule. This distinction matters the moment React 18/19 Strict Mode double invokes effects in development to help you find missing cleanup, and your "mount once" logic breaks because it wasn't actually written to be idempotent.
Stale closures. An effect or callback that reads a value from its enclosing scope but doesn't list it as a dependency will keep using an old snapshot of that value. This is the single most common bug returning to RN developers ship, because classes never had this failure mode, this.props was always current.
Fighting the linter instead of the bug. Disabling to make a warning go away is almost always masking a real stale closure or infinite loop problem, not fixing one.
Reflexive useCallback/useMemo on everything, imported wholesale from "classes only created methods once" instinct. It adds allocation and comparison overhead without benefit unless something downstream actually needs referential stability.
Writing PropTypes out of habit. It's not just outdated, it was physically removed from React Native in 0.74 (after a 0.66 becomes 0.68 becomes 0.71 becomes 0.74 deprecate/remove/restore/remove again arc), reaching for it will read as three generations stale, not one.
One big useState object mirroring the old this.state. It works, but it defeats the point of independent state slices and tends to reintroduce manual "did the part I care about change" diffing inside effects. Prefer several small useState calls, or useReducer if the updates are genuinely coupled.

Terms used.
Hooks, functions (useState, useEffect, useRef, etc.) that let function components hold state and side effects, introduced in React 16.8 / RN 0.59 (March 2019).
Rules of Hooks, call hooks only at the top level (never conditionally/in loops) and only from React functions; React relies on call order to match hook state across renders.
Stale closure, a function that captured an old value of a variable from a previous render and keeps using it because it wasn't re created or the dependency wasn't declared.
useCallback / useMemo, memoize a function reference / a computed value across renders until their dependency array changes; for referential stability, not raw speed., the ESLint rule  that flags missing dependencies in useEffect/useCallback/useMemo arrays.
PropTypes, runtime prop shape validation library; deprecated in RN 0.66 (2021), removed in 0.68, briefly restored in 0.71, removed permanently in 0.74. Superseded by TypeScript.
Strict TypeScript API, opt in RN feature (introduced 0.80) that generates TypeScript types for React Native's own APIs directly from source/Codegen instead of hand maintained files.
Custom hook, a function whose name starts with use that calls other hooks internally, the modern unit of stateful logic reuse that displaced HOCs and render props.

Going deeper.
General Hooks and TypeScript fundamentals (not RN specific) are covered in depth in React and TypeScript, this lesson only teaches the delta from Ben's 2018 baseline, not Hooks or TS from scratch.
The next rung, L03, Why the Bridge Died, moves from the component layer to the architecture underneath it: JSI, Fabric, TurboModules, and Codegen.
L07, Owning the SDK picks the Strict TypeScript API / Codegen thread back up in the context of authoring FIXD's native SDK modules.
For the general RN ladder's own treatment of the New Architecture from first principles, see React Native L08.

Common misconception.
"Hooks are just class components with different syntax, useEffect is componentDidMount plus componentDidUpdate plus componentWillUnmount glued together."

This is close enough to work for the simplest cases and wrong in exactly the way that causes real bugs. Lifecycle methods hook moments in time; useEffect hooks dependency changes, full stop. The "runs once on mount" behavior isn't a special mode you opt into, it falls out of the general rule when the dependency array is empty (nothing to ever differ from). Once you internalize effects as "keep this thing synchronized with these inputs," the mount/update/unmount cases stop needing separate mental boxes.

Check yourself.

Why did componentWillReceiveProps get deprecated even before Hooks existed, and what replaced it in the late class era?

componentWillReceiveProps ran during the render phase and made it too easy to trigger side effects (like setState) at a time React might discard and redo, especially once React started experimenting with interruptible rendering (what became Concurrent Mode/React 18). It was replaced by componentDidUpdate (runs after commit, safe for side effects) and, for the specific "derive state from new props" case, the static getDerivedStateFromProps. Hooks sidestepped the whole category of problem by making useEffect run after commit by design.

You have a useEffect that reads a prop called jobId inside a setInterval callback but doesn't list jobId in the dependency array. What breaks, and why doesn't ESLint's default RN setup catch it silently?

The interval callback closes over the jobId value from whichever render created that particular interval, if jobId changes on a later render, the running interval keeps acting on the old id, because the effect never re ran to tear down the old interval and start a new one with the current closure. (installed in the current React Native template's ESLint config) is specifically designed to flag this: it would warn that jobId is used inside the effect but missing from the dependency array. The bug only ships if that warning gets ignored or suppressed.

Name one thing that's a genuinely new capability in the Hooks era with no real class era equivalent, and one thing that's essentially a rename.

Genuinely new: extracting stateful logic into a custom hook (useJobPolling) that a component simply calls, with no wrapper component in the tree, HOCs and render props were workarounds for the fact that only components could hold state, and hooks removed that constraint. Essentially a rename: useState's update and re render behavior is functionally the same idea as this.setState, just split into independent slices instead of one shared state object.

TL;DR.

Ben's production instinct is class components, componentDidMount/componentDidUpdate/componentWillUnmount, manual prop diffing, PropTypes, and reuse via HOCs, the idiomatic RN of 2018, three months before Hooks landed in 0.59 (March 2019). The replacement isn't a syntax swap: useEffect reasons about dependency changes, not lifecycle moments, which is why treating it as a renamed componentDidMount is the single most common bug a returning developer ships (stale closures, double invoke surprises under Strict Mode). Custom hooks are a genuinely new capability, stateful logic without a wrapper component, that displaced HOCs and render props. TypeScript has been the RN default since 0.71; PropTypes was deprecated in 0.66, removed in 0.68, restored in 0.71, and removed for good in 0.74, it's not old fashioned, it's gone. The newest layer, the Strict TypeScript API (0.80+), generates types from source instead of hand maintained files, foreshadowing the same generated from source of truth idea covered fully at L07. The artifact: reconstruct a real Hera OnSite screen as it probably looked in 2018, port it to hooks + TypeScript, and be able to explain, cold, why the ported version collapses two lifecycle methods into one effect.


Part 7. Why The Bridge Died.

Why the Bridge Died, JSI, Fabric, TurboModules, and Codegen.
The thing Ben built Hera OnSite on top of got torn out and replaced. Here's exactly what was wrong with it, what replaced it, and why that story is an asset, not a liability.

Tier: Novice Lesson handle: can explain to a cto what was wrong with the 2018 bridge and what jsi replaced it with without reciting marketing copy

Intuition.

Picture the old bridge the way it actually felt from inside a 2018 React Native app: it's a hospital pneumatic tube system. You've seen them in old hospitals, a nurse writes a lab request on paper, rolls it into a canister, and shoots it through a network of tubes to the lab on another floor. The lab reads it, does the work, writes the result on another slip, canisters it, and shoots it back. It works. Nobody dies from it. But every single request, "what's this patient's heart rate," "please deliver this medication," "how tall is this exam table", goes through the same tube, one canister at a time, in order, with a real physical delay on each leg of the trip.

Now imagine you're the nurse (JavaScript), and you need the exam table's height right now, mid sentence, to finish a calculation. You can't. You write the request, send the canister, and you have to stop what you're doing and wait for the reply to come back through the tube before you can continue. If ten other requests are already queued in the tube, a med delivery, three lab results, a page for a doctor, yours waits behind all of them, in order, because there is exactly one tube.

That was React Native's original bridge, and Ben worked directly on top of it building Hera OnSite in 2018, 2019. Every call from JavaScript to native code, "give me this device's location," "render this button," "tell me how wide this view measured out to be", got serialized into a JSON string, dropped into a queue, shipped across a single asynchronous channel, deserialized on the other side, executed, and shipped back the same way. That's why a busy scroll view with native events firing 60 times a second could visibly stutter: touch events, layout measurements, and your actual business logic calls were all cramming through the same tube.

The New Architecture doesn't widen the tube. It removes it. In its place: a phone line that's just always open, where JavaScript and native code can call each other directly and get an answer back in the same breath, no canister, no queue, no waiting your turn. That's JSI. Everything else in this lesson, Fabric, TurboModules, Codegen, is what became buildable once that direct line existed.

What's actually happening.

What Ben actually built on (name it precisely).

Hera OnSite shipped on React Native's original architecture: the bridge. It's worth being precise about what that means, because "the bridge was slow" is the kind of vague claim that makes an interviewer suspicious you're reciting a blog post rather than describing something you lived through. Concretely, the pre 2018 (and still 2019) architecture had:
One asynchronous, serialized channel between the JS thread and native. Every cross boundary call, a native module method, a UI update, a measured layout dimension, became a JSON message, batched with other pending messages, and shipped across the bridge on a fixed cadence (roughly matched to the frame loop, but not synchronized to it).
No synchronous native calls, ever. If your JS code needed to know a view's current on screen size, you couldn't just ask and get the number back on the same line, you had to send a request, yield, and consume the answer in a callback whenever the bridge got around to delivering it.
A separate shadow thread for layout. The Yoga layout engine ran on its own thread, computed Flexbox results, and shipped a snapshot of the resulting tree across the bridge to actually mutate native views. Three threads (JS, shadow, native/UI) all coordinating through one serialized pipe.
Eager module initialization. Every native module in your app registered itself with the bridge at startup, whether or not you ever called it. More native modules meant more start up cost, paid on every launch, unconditionally.

None of this was a bug someone forgot to fix. It was the direct, load bearing consequence of choosing JSON over a queue as the boundary. You could tune it, batch it more cleverly, avoid triggering it in hot paths, and RN engineers spent years doing exactly that, but the ceiling was structural. This is the honest, specific version of "the bridge was slow," and it's the version that reads as lived experience instead of a blog post.

JSI: the actual paradigm shift.

JSI, the JavaScript Interface, is the one piece of this story that is a genuine architectural break, not a rename. It's a lightweight C++ layer sitting directly on top of the JS engine (Hermes today, though JSI itself is engine agnostic) that lets native code hand JavaScript a real object reference instead of a serialized description of one. When JS holds a JSI HostObject, it is holding something the engine can call methods on directly, synchronously, in the same call frame, not a proxy that triggers a queued round trip.

That one change is what makes everything downstream possible:
Synchronous native calls. A method can return an actual value to JS immediately, no await, no callback required, if the work itself is synchronous on the native side.
Shared ownership across the boundary. Native objects can be referenced from JS by pointer rather than copied by serialization. This is what lets Fabric's C++ shadow tree be manipulated directly by the React reconciler instead of shipped across a queue on every layout pass.

This is the delta interviewers actually care about, and it's worth being able to say precisely: the old bridge could only ever be asynchronous and serialized, structurally, no matter how you optimized it. JSI removes that structural constraint, it doesn't just make the old model faster.

Fabric: the renderer, rebuilt on the new boundary.

Fabric is the replacement for the old UIManager based renderer. Where the legacy renderer computed layout on a separate shadow thread and then shipped a batch of commands across the bridge to mutate native views, Fabric moves the shadow tree itself into a shared C++ core that both JS and native can touch through JSI. Practical consequences:
Layout measurement (measure, onLayout internals) can be synchronous instead of callback driven.
The renderer is compatible with React's concurrent features (useTransition, Suspense) because work can be paused and resumed without a serialization lock forcing everything through one queue.
Events can be dispatched to JS from any thread, not funneled through one bottleneck.

This one is a real rewrite, not a rename, the old UIManager model and the Fabric shadow tree model are structurally different systems that happen to produce the same rendered output.

TurboModules: same job, different plumbing, real constraints removed.

A TurboModule is a native module, same conceptual job as the old NativeModules API Ben used at DWM, but built on JSI instead of the bridge. The concrete differences:
Lazy initialization. A TurboModule is instantiated the first time JS actually asks for it, not eagerly at startup. This directly removes the "every module pays a startup tax whether used or not" problem from the old architecture.
A typed contract, enforced at build time. You write a TypeScript (or Flow) spec describing the module's methods and signatures, and Codegen, not a human, not a runtime check, generates the platform glue from it.
Direct JSI binding. The generated class implements a, so calls go straight through, no queue.

This one is worth naming as evolutionary in job, revolutionary in plumbing: the shape of "define a native module with methods JS can call" is the same idea Ben already knows from NativeModules in 2018. What's actually new is the typed contract and the synchronous, lazy, JSI backed implementation underneath it.

Codegen: the piece that makes the contract real.

Codegen is the build step that turns a typed JS/TS spec file into the C++ base class, the Objective C protocol, and the Kotlin/Java abstract class, for both platforms, from one source of truth. If the native implementation doesn't match what the spec says, the native build fails, not the app at runtime three weeks after a contractor changed a method signature and nobody noticed. This is the single biggest quality of life change relative to 2018, where a typo was a runtime crash you found the hard way, often on someone else's device.

The deep hands on TurboModule authoring walkthrough, writing the spec file, implementing both platforms, wiring the package, already exists in React Native L08. This lesson is not re teaching that; it's building the delta narrative: what Ben lived through, precisely what broke, and precisely what replaced it.

The interop layer, and why it's now gone, with real dates.

During the multi year migration, React Native shipped a bridge interop layer: a compatibility shim that let old style modules, written against the legacy NativeModules API, keep functioning inside a New Architecture app without being rewritten. This was the sane way to migrate a huge ecosystem incrementally, nobody expected every third party library to update overnight.

That escape hatch has a real, dated end, and it is worth knowing precisely because it's recent enough to be a live talking point in mid 2026:
React Native 0.76 (October 2024) made the New Architecture the default for new projects, after years as an opt in experimental/beta feature. You could still opt back out.
React Native 0.82 (October 2025) removed the ability to opt back into the Legacy Architecture at all, the old flags ( in gradle.properties, ) stopped having any effect. Every app on 0.82+ runs on the New Architecture, full stop. The bridge interop layer itself, however, was explicitly kept in the codebase through this release, the React Native team said at the time it wasn't going away "anytime soon," specifically to give library maintainers more runway.
React Native 0.84 was the last release where that bridge interop layer still functioned for legacy modules.
React Native 0.85 (April 2026, three months before this is being written) removed the bridge and its interop layer outright. No fallback, no compatibility shim, no legacy code path of any kind. Every native module, in every app and every library, must be built against JSI/TurboModules or it does not run.

That last date matters for how Ben talks about this: as of this guide, the bridge Hera OnSite ran on has been fully gone from the framework for about three months. This isn't ancient history he read about, it's a transition that just finished.

Common misconception.
"The New Architecture is basically a performance patch, same app, faster pipes." No. It's a different threading and ownership model. The old architecture guaranteed JS and native could never share memory and could never call each other synchronously, that constraint shaped how every animation, gesture, and native integration had to be written (measure then callback, batch then flush). The New Architecture removes that constraint entirely, which is why libraries like Reanimated could move worklets onto a JS runtime that lives on the UI thread, and why Fabric can support concurrent React features that were structurally impossible under the bridge. Faster is a side effect. The real change is what kinds of code you're now allowed to write.

Tying it to FIXD's AppraisalPRO.

This is the rung where the target role connects most directly, so it's worth spelling out precisely. FIXD is asking Ben to "own the architecture of a greenfield mobile app" and "build and maintain our React Native SDK, including the native modules that bridge to our iOS and Android scanning code." A greenfield app started today has no legacy bridge modules to migrate and no interop layer to reason about, it's TurboModules and Fabric from line one. The SDK piece is exactly the TurboModule/Codegen authoring workflow this lesson names and React Native L08 teaches hands on: a typed spec describing what the OBD II scanning layer exposes to JS, Codegen generated glue, Swift and Kotlin implementations underneath. Ben's actual asset here isn't that he's used TurboModules in production, he hasn't, it's that he can explain, from direct memory, exactly what problem they were built to solve, because he shipped a real app on the system they replaced.

The workflow (copy this).

You don't need a running app to build the artifact for this lesson, you need to be able to produce the explanation cold, under a follow up question, without reaching for a script. Here's how to actually drill it:
Write the one paragraph bridge description from memory, no notes, in your own words: what thread did what, what was serialized, why synchronous calls were impossible. Time yourself, under 90 seconds, spoken.
Write the one paragraph JSI description the same way: what a HostObject is, why holding a reference instead of a serialized message matters, what became possible that wasn't before.
Do a forced round trip test. Have someone (or write it yourself, cold) ask: "So what specifically changed, is it just faster serialization?" Your answer must reject that framing and name the threading/ownership shift, unprompted. If you catch yourself saying "it's basically the same but optimized," that's the misconception from this lesson, stop and correct it.
Name the four pieces and what each one is FOR, not just what it's called: JSI (the boundary), Fabric (the renderer built on it), TurboModules (native modules built on it), Codegen (the thing that keeps both sides honest). If you can only recite the acronyms, you haven't internalized the delta yet.
State the interop layer timeline with real numbers: opt in through 2024, default in 0.76, no opt out in 0.82, interop layer itself removed in 0.85 (April 2026). Being able to cite the actual version numbers and dates, not "recently", is what separates "I looked this up before the interview" from "I actually understand the migration."
Connect it to Hera OnSite in one sentence, unprompted: "I built and shipped a production app on the exact system that got replaced, so I know precisely what problem JSI solves because I lived inside the problem." Practice saying this without it sounding defensive, it's a credibility statement, not an apology.

Produce the artifact.

Write a single page, literally one page, this is a speaking artifact, not a code artifact, with four sections, each 3 5 sentences, that you could hand to yourself five minutes before the FIXD interview:

Save this. Read it out loud twice, then close it and say it again from memory. That's the artifact, a script you no longer need.

Pitfalls.

Pitfall 1: Reciting "the bridge was slow" without the mechanism.

Anyone can say the bridge was slow, it's in every blog post about the New Architecture. What makes Ben's version credible is naming why, specifically: JSON serialization, a single asynchronous queue, no synchronous native calls, eager module init. Saying "it was slow" without the mechanism sounds like recited marketing copy, which is exactly the failure mode this lesson exists to prevent.

Fix: Always attach at least one concrete consequence to the claim, "which meant you couldn't measure a view's width synchronously" or "which meant every module paid a startup cost whether you used it or not." Specificity is what reads as lived experience.

Pitfall 2: Calling the New Architecture "just faster".

Covered above as the Common Misconception, but worth repeating as a pitfall because it's the single most likely wrong answer to slip out under interview pressure. If asked "what changed," resist the reflex to say "performance" first. Lead with the ownership/threading model; performance is the consequence, not the change itself.

Pitfall 3: Fabricating a version number.

Don't guess at when the New Architecture became default, when opt out was removed, or when the interop layer was actually deleted. This lesson gives you the verified numbers (0.76 / 0.82 / 0.84 / 0.85) as of July 2026, but RN ships fast. If you're prepping close to an actual interview date, re verify against the official React Native blog before you cite a version number out loud. A wrong version number is a worse look than saying "I'd want to check the exact release."

Pitfall 4: Confusing "New Architecture" with "Expo".

Expo's managed workflow abstracts a lot of the New Architecture migration mechanics away, config plugins, prebuild, EAS handling native project generation. That's a toolchain choice, not the architecture itself. Don't conflate "I used Expo" with "I understand JSI." L05 covers that toolchain decision separately, keep the two ideas distinct in your head and in your answers.

Pitfall 5: Overclaiming production New Architecture experience.

Ben has not shipped a New Architecture app. Hera OnSite predates all of this by years. The honest, and actually stronger, framing is: deep first hand understanding of the problem being solved, verified current knowledge of the solution, zero hands on TurboModule shipping experience yet. Do not let a fluent explanation of JSI drift into implying production experience with it, that's a fabrication a technical interviewer at a company owning their own native SDK will catch fast.

Terms used.

Bridge (legacy)
React Native's original JS to native communication mechanism. All cross boundary calls were serialized to JSON, queued, shipped asynchronously, and deserialized on the other side. What Hera OnSite was built on.

JSI (JavaScript Interface)
A lightweight C++ abstraction sitting on the JS engine that lets native code hand JavaScript direct, callable object references instead of serialized messages. The structural break that makes everything else in this lesson possible.

HostObject
A C++ class  that JSI wraps so JavaScript can treat it like a normal object with real methods. TurboModules are backed by HostObjects.

Fabric
The New Architecture's rendering system, replacing the old UIManager. Moves the shadow tree computation into a shared C++ core reachable via JSI instead of shipping layout commands across the bridge.

TurboModule
A JSI backed native module: lazily initialized, typed via a Codegen spec, capable of synchronous calls. The New Architecture's replacement for the old NativeModules API.

Codegen
The build time tool that reads a typed JS/TS spec file and generates the C++/Objective C/Kotlin glue for both platforms, enforcing that native implementations match the JS visible contract at compile time.

Interop layer / Legacy Architecture interop
The compatibility shim that let bridge era native modules keep working inside a New Architecture app during the migration period. Present through React Native 0.84; removed entirely in 0.85 (April 2026).

Shadow tree / Shadow thread
In the legacy architecture, a separate thread computing Flexbox layout (via Yoga) and shipping results across the bridge. Fabric folds this into the shared C++ core, directly reachable via JSI.

Going deeper.

What to study next.

The hands on TurboModule build. This lesson gave you the narrative and the delta. React Native L08 gives you the actual step by step: writing a spec file, running Codegen, implementing on both iOS and Android. Do that lesson's workflow once, even for a trivial module, before the interview, having actually run Codegen once is a different level of confidence than having only read about it.

The Hermes and bridgeless runtime model. L04 picks up directly where this lesson leaves off, what "bridgeless mode" specifically means at runtime, and how startup and frame drop reasoning changes now that there's no bridge to reason about at all.

The official migration and release notes. Meta's React Native blog posts for 0.76, 0.82, and 0.85 are short, specific, and dated, worth skimming directly rather than trusting secondhand summaries (including this one), especially if your actual interview date is more than a few weeks out and a newer release has shipped.

Ben's own story. Interview Stories S11 has the raw Hera OnSite story. L10 in this guide is where the bridge history taught here and that story get fused into one interview ready answer.

Bridge to the next rung.

Now that you know precisely what the bridge was and what tore it down, L04 asks the next honest question: without a bridge to reason about, how do you actually reason about app startup time and frame drops in 2026? The old heuristics, "minimize bridge traffic," "batch your native calls", don't just need updating, some of them stop meaning anything at all once there's no bridge left to batch traffic across.

Check yourself.

Without looking back, describe the legacy bridge's threading model and its one core structural limitation.

Three threads (JS, shadow/layout, native/UI) coordinated through one asynchronous, JSON serialized queue. The core structural limitation: no synchronous calls were possible across that boundary, no matter how the queue was tuned, because every message had to be serialized, queued, and shipped in both directions.

What specifically does a JSI HostObject let JavaScript do that it could not do before?

Hold a direct, callable reference to a native object and invoke its methods synchronously in the same call frame, no serialization, no queue, no callback required (though async work can still return a Promise).

Give the four version numbers (or as close as you can) that mark the interop layer's actual end, and what changed at each.

0.76 (Oct 2024), New Architecture default for new projects, opt out still available. 0.82 (Oct 2025), opt out flags stop working, New Architecture mandatory, but the bridge interop layer itself is explicitly kept. 0.84, last release where that interop layer still functions. 0.85 (Apr 2026), bridge and interop layer removed entirely, no fallback of any kind.

Correct this claim in one sentence: "The New Architecture is basically the old bridge, just optimized to be faster."

No, it's a different threading and ownership model that removes the structural requirement for serialization and asynchronicity entirely; faster performance is a downstream consequence, not the core change.

TL;DR.

Hera OnSite ran on React Native's original bridge: every JS to native call was serialized to JSON, queued, shipped asynchronously across one shared channel, and deserialized on the other side, which meant no synchronous native calls were structurally possible, and every native module paid a startup cost whether or not it was used. JSI replaced that boundary with direct, callable object references between JS and native, a real paradigm shift, not a rename, and Fabric (the renderer), TurboModules (native modules), and Codegen (the typed contract build step) are what became buildable on top of it. The migration off the old model has real, checkable dates: New Architecture became default in 0.76 (Oct 2024), mandatory with no opt out in 0.82 (Oct 2025), and the bridge plus its interop layer were removed entirely in 0.85 (Apr 2026), three months before this was written. Ben's asset here is precise, first hand knowledge of the exact problem this system replaced; his gap is zero hands on production experience with the replacement. Say both, plainly.


Part 8. Hermes Bridgeless And The New Performance Model.

The Runtime Underneath, Hermes, Bridgeless, and a New Performance Model.
Every performance instinct you have was trained on an engine React Native stopped shipping years ago. This lesson replaces the engine and the instincts.

Tier: Novice Lesson handle: can reason about startup time and frame drops using the 2026 runtime model rather than 2018 bridge heuristics

Intuition.

Picture two ways of running a play.

In 2019, JavaScriptCore was a touring theater company that shows up at the venue (your app launching) with a script and no rehearsal. The actors read the script cold, parsing and interpreting lines as they go, warming up their timing during the first few scenes. The audience (your user) sits through a slightly stumbling opening act while the cast finds its rhythm. That's a JIT (just in time) engine: it compiles and optimizes while the show is running.

Hermes is a resident company that rehearses the entire play at the print shop, before the truck even leaves, during your build step. By the time the curtain goes up on the user's phone, the actors already know every line, every blocking cue, every light change. There's no warm up act. The show starts at full speed in scene one. That's ahead of time (AOT) bytecode compilation: the expensive work of turning JavaScript into something a machine executes happens once, on your CI server, not every single time a user opens the app on a mid range Android phone in a subway.

Now picture the backstage crew. In 2018, every scene change required a runner to physically carry a note across a set boundary, from the JS world to the Native world, get a reply written back, and carry it back. That runner was the bridge: a serialized, asynchronous, batched JSON message queue. Every native call, "start this animation," "measure this view," "vibrate the phone", got wrapped as a JSON message, pushed onto a queue, and flushed across that boundary in batches at the end of a frame. It worked, but it was one runner for the whole production, and if you sent him back and forth too many times per scene, the show visibly stuttered.

In 2026, there's no runner and no note passing at all. JSI (the JavaScript Interface) gave JavaScript and native code a shared memory space, they're standing on the same stage, holding the same props, calling each other's functions directly and synchronously when needed, no queue, no serialization, no runner. Bridgeless mode is what happens when the production removes the runner's job description entirely, because nobody uses it anymore.

Your 2018 tuned instincts, "the bridge is the bottleneck, minimize round trips, batch your native calls", were true stagecraft advice for a show that no longer has a runner. In 2026 that advice is a stagehand superstition left over from a role that was eliminated.

What's actually happening.

Where you left off: JavaScriptCore, June 2019.

When you shipped Hera OnSite, React Native's default JS engine was JavaScriptCore (JSC), Apple's general purpose JS engine, the same one that powers Safari. It's a solid, general purpose JIT engine, but "general purpose" is the key phrase: it was designed to run arbitrary web pages fast on a device that's usually plugged in or has a big battery, not to launch a small, predictable app bundle as fast as possible on a mid range Android phone with a cold cache.

Hermes, a JS engine Meta built specifically for React Native, was announced at Chain React in July 2019, roughly one month after your last day at DWM. You left before it existed as an option. Every mental model you have about React Native startup and runtime performance was formed entirely on JSC.

What Hermes actually changed.

Hermes is not "JSC but faster", it's a different architecture aimed at a different problem: mobile first startup and memory, not general web page throughput.

Ahead of time (AOT) bytecode compilation. With JSC, your JS bundle is source text (or source adjacent) that gets parsed and JIT compiled on the device, at app launch, every single time the app cold starts. With Hermes, the JS bundle is compiled to Hermes bytecode during your build, on your machine or CI runner. The phone never parses JavaScript source at startup, it loads pre compiled bytecode directly. This is the single biggest lever behind Hermes' headline win: dramatically improved Time To Interactive (TTI), especially on lower end Android devices where on device parsing used to be brutally slow.

The Hades garbage collector. Hermes' original collector (GenGC) already beat JSC on memory, but the collector that matters for your performance model is Hades, a mostly concurrent, generational garbage collector. "Generational" means it separates short lived objects (which get created and discarded constantly, think render cycle temporaries) from long lived ones, and collects the short lived generation cheaply and often. "Mostly concurrent" means the bulk of collection work happens on a background thread while your JS keeps running, with only brief stop the world pauses for things like root marking. The practical result, per Meta's own numbers: p99.9 GC pauses dropped roughly 34x compared to the previous collector on 64 bit devices. That's the difference between an animation that hitches when a garbage collection kicks in mid frame, and one that doesn't.

Memory footprint. Bytecode is smaller and more compact than parsed JS ASTs sitting in memory, and Hermes was tuned from day one for devices with far less RAM than a typical MacBook. Lower baseline memory use is part of why Hermes apps also tend to have fewer background kill evictions on constrained Android devices.

Timeline, verify this shape, not the exact wording, if you're citing it live: Hermes became the default engine for new React Native projects starting with React Native 0.70 (released 2022). JavaScriptCore didn't disappear immediately, it stuck around as an option, but the New Architecture (JSI based, which the rest of this lesson gets to) doesn't run on JSC. As of React Native 0.81, the built in bundling of JSC was removed entirely; if you need it, it's now a separate community maintained package. In practice, by 2026, "which JS engine does this app use" is barely a decision anymore, Hermes is the only real answer for a New Architecture app, and the New Architecture is the only architecture React Native ships.

Hermes V1. Most recently, React Native 0.84 (released February 2026) made Hermes V1 the default engine, after an experimental opt in starting in 0.82. Hermes V1 is a rewritten compiler and bytecode format with a further improved JIT, the specifics of exactly what's rewritten are still settling as of this writing, so speak to it qualitatively ("a newer compiler generation with measurably better execution speed") rather than reciting internals you haven't verified firsthand. If Hermes came up on the day of your FIXD interview, the correct, honest thing to say is: "Hermes has been default since 0.70, and I know it just went through another major revision, Hermes V1, in early 2026. I haven't dug into V1's internals yet." That's a senior answer. Guessing at V1's internals is not.

Bridgeless: removing the runner, not just speeding him up.

This is the part your 2018 instincts get most wrong, so slow down here.

What the bridge actually was. In the architecture you shipped Hera OnSite on, JS and native lived in two separate worlds that could only talk by exchanging serialized, batched, asynchronous JSON messages across a queue. Every call, every layout measurement, every event from a native view back to JS, all of it got JSON stringified, pushed onto a queue, and flushed in batches, once per frame at best. This is why "batch your native calls" and "minimize bridge traffic" were real, correct performance advice in 2018: the queue itself, and the serialization cost of turning every call into JSON and back, was a genuine bottleneck. React Native L03 territory, cross link it rather than re deriving JSI here, but the short version for this lesson: JSI replaced the bridge with a C++ interface that lets JS and native code hold direct references to each other's objects and call each other's functions, synchronously when needed, no serialization, no queue.

What "bridgeless" adds on top of JSI. JSI alone (introduced with the New Architecture rollout) let your app's own JS to native calls skip the queue. But for years, React Native still kept the legacy bridge object alive underneath, as a compatibility shim, because a huge amount of the ecosystem, third party native modules that hadn't migrated to TurboModules, still expected it to exist. Bridgeless mode is the step where that legacy bridge object itself is torn out of the runtime. Verified timeline: bridgeless arrived as an experimental opt in in 0.73, became the default when the New Architecture was enabled in 0.74 (April 22, 2024), but since the New Architecture was itself still opt in then, a stock app was still on the bridge, and only became the real world default in 0.76 (October 23, 2024), the release that made the New Architecture the default and declared it production ready. As of 0.82 (October 8, 2025) it is the only mode: the opt out flags are ignored. Be precise about that last step, because it's an easy thing to get corrected on: 0.82 disabled the legacy path, it did not delete it, the release post explicitly says no Legacy Architecture APIs were removed in 0.82 and that removal would only begin in the next version. A further wrinkle worth knowing about, though you should verify the exact version before citing it in an interview: for a stretch of releases there was still a bridge interoperability layer available for modules that hadn't migrated, and that interop layer itself has since been slated for removal in later 0.8x releases, check the current release notes rather than assuming it's still there.

Why this actually matters, mechanically. With no bridge object, there's no JSON serialization step, no queue to flush, no batching boundary to think about at all for calls that go through JSI. Native module calls in a modern TurboModule can be synchronous, can pass rich typed data (not JSON strings), and can be made directly from any thread without waiting for a batched flush.

Rewriting your 2018 perf heuristics.

Here's the reframe, stated as directly as possible: the bridge was the bottleneck in 2018 because there was a literal serialization and queue tax on every native call. In a bridgeless 2026 app, that tax doesn't exist, so "reduce bridge traffic" isn't advice anymore, there's no bridge to reduce traffic on. That doesn't mean performance stopped mattering. It means the bottlenecks moved. The new places performance actually gets lost:
JS thread work on the render/commit path, expensive computation, unmemoized re renders, and heavy work inside render functions still block the JS thread exactly like they always did; this was never a bridge problem and still isn't one.
List virtualization and re render cost at scale, this is a real, current concern, and it's covered properly in React Native L05 rather than here.
Startup cost that isn't bridge related at all: bundle size, the amount of JS that must be parsed/executed at boot even with Hermes' AOT bytecode advantage, and how much native module initialization happens synchronously before first paint.
Layout and measurement work on Fabric, the new rendering system, which has its own performance characteristics distinct from the old bridge based UIManager, see this guide's own L03 and the general React Native ladder for where Fabric specifically is covered.
GC pauses, which Hades genuinely improved but didn't eliminate, heavy allocation churn on the JS thread can still cause hitches, just far less often and far more briefly than under GenGC.

The workflow (copy this).

You can't profile a runtime you can't see. Here's how to actually observe the difference between what you used to reason about and what's true now, on your own machine, without fabricating anything.
Confirm which engine and mode a project is running. In a modern RN app, check (Android) or the Podfile/Info.plist (iOS) for Hermes flags, and check the New Architecture flag (newArchEnabled in gradle.properties, or RCT NEW ARCH ENABLED on iOS). By default in any recently scaffolded project, both should be on, verify against the actual project rather than assuming.
Look at a Hermes bytecode bundle vs. a plain JS bundle. Run your Metro build with Hermes enabled and inspect the output artifact, it's compiled bytecode, not readable JS source. This is the physical evidence of "compilation happened at build time, not at launch."
Use Flipper or the React Native DevTools' performance/profiler surface (whatever your project has wired up) to capture a cold start trace. Look specifically for whether there's a visible "parse/compile JS" phase before your first render, on a Hermes + bridgeless app there shouldn't be one worth mentioning; the time goes almost straight to executing already compiled bytecode and mounting the tree.
Deliberately try to find "bridge traffic" in a current architecture app and fail to find it. Search the codebase and the profiler output for anything resembling the old MessageQueue or batched bridge calls. In a bridgeless app there is nothing there, that absence is the point, and seeing it with your own eyes is worth more than reading about it.

Produce the artifact.

Write a short, honest two column table titled "My 2018 perf heuristics vs. what's actually true in 2026", six to eight rows, each with a one line justification. This is something you can write today, from this lesson plus your own memory of what you actually did at DWM, with no code required. Suggested rows to seed it (write your own justification for each in your own words, don't copy the table below verbatim, the goal is that you can defend it live in an interview):

Keep this artifact, it's a legitimate interview prop. If a FIXD engineer asks "how has React Native's performance model changed since you last shipped," you read straight off a table you wrote yourself, with your own justifications, instead of freestyling under pressure.

Pitfalls.
Don't say "the bridge is gone so performance doesn't matter anymore." It's the opposite: removing the fixed serialization tax exposed the real bottlenecks (render cost, list virtualization, bundle size) that used to be masked or dwarfed by bridge overhead. Performance work got harder to reason about with old mental models, not less important.
Don't cite Hermes V1's internals with specifics you haven't verified. It's brand new as of this lesson's writing (0.84, February 2026). Say what's confirmed, it's the default now, it's a compiler/bytecode rewrite, it targets execution speed, and stop there rather than inventing benchmark numbers or API names.
Don't conflate JSI and bridgeless. JSI is the mechanism (direct calls, shared memory, no serialization). Bridgeless is the state where the legacy bridge object has been physically removed from the runtime as a compatibility shim. JSI shipped first and coexisted with the bridge object for years before bridgeless removed it. If asked, be able to state both timelines separately rather than treating them as one event.
Don't assume JavaScriptCore is simply "unavailable now." It's not banned, it's been carved out into a separate community maintained package, and it fundamentally cannot run the New Architecture (JSI depends on Hermes specific capabilities). If someone asks "can I still use JSC," the honest answer is "as a legacy fallback via a community package, but not on the New Architecture, which is now the only architecture."
Don't reach for this lesson's material to explain list rendering jank. That's a real, separate topic with its own causes (key stability, virtualization windows, getItemLayout, etc.), that's React Native L05, not this lesson.
Common misconception: "Hermes is just a faster JIT, like a V8 tune up." No, Hermes' biggest win over JSC isn't JIT speed at all, it's that it mostly skips the on device compile step your old engine needed at every cold start, because compilation already happened ahead of time during your build. The GC and memory model are the other half of the story; JIT throughput is almost beside the point for why Hermes feels faster on a mid range Android phone.

Terms used.
JavaScriptCore (JSC), Apple's general purpose JS engine (also powers Safari); React Native's default engine through 2018, 2019, still available today only as a separate community package, incompatible with the New Architecture.
Hermes, Meta's JS engine purpose built for React Native, announced July 2019, default since RN 0.70. Compiles JS to bytecode ahead of time at build, not at runtime.
AOT (ahead of time) compilation, Compiling source to executable bytecode during the build step, so the device loads ready to run bytecode instead of parsing source JS at launch.
JIT (just in time) compilation, Compiling/optimizing code while it runs, which is what JSC does and what causes a "warm up" cost at launch that AOT avoids.
Hades, Hermes' mostly concurrent, generational garbage collector; dramatically reduced GC pause times versus its predecessor (GenGC).
The bridge, React Native's pre 2019 mechanism for JS and native communication: a serialized, batched, asynchronous JSON message queue. Fully removed from the runtime in bridgeless mode.
JSI (JavaScript Interface), The C++ layer that replaced the bridge's messaging model, allowing JS and native code to hold direct references and call each other's functions without serialization. Foundational to the New Architecture; covered in depth in React Native L03.
Bridgeless mode, The state where the legacy bridge object itself is removed from the runtime (not just bypassed by JSI for new calls). Default under the New Architecture since 0.74, and the real world default since 0.76 when the New Architecture itself went default; the only mode since 0.82.
TurboModules, The New Architecture's replacement for old style native modules, built on JSI, supporting typed, synchronous, direct calls. Covered in L07 of this guide.
TTI (Time To Interactive), A startup metric: how long from process launch until the app is actually usable. Hermes' AOT compilation is the primary lever behind TTI improvements versus JSC.

Going deeper.
React Native L03, the full JSI/Fabric/TurboModules/Codegen story; this lesson deliberately doesn't re teach that mechanism, only the runtime/performance consequences of it.
React Native L05, where actual 2026 rendering and list perf bottlenecks live now that the bridge tax is gone.
L03 of this guide, this guide's own bridge death lesson, if you haven't done it yet; read it before this one if the JSI mechanics feel unfamiliar.
The official Hermes blog post "Toward Hermes being the Default" (reactnative.dev, 2021) and the React Native 0.84 release notes (reactnative.dev/blog/2026/02/11/react native 0.84), both are worth reading firsthand before an interview if this topic comes up; don't rely on secondhand paraphrase (including this lesson's) for anything you'd state as fact under questioning.

Check yourself.

What was actually wrong with JavaScriptCore for React Native's purposes, and what specifically did Hermes change to fix it?

JSC is a general purpose JIT engine: it parses and compiles JS on device, at every cold start, warming up as it runs. That's fine for a browser tab that stays open a while, but costly for a mobile app that gets killed and relaunched constantly. Hermes compiles to bytecode ahead of time during the build, so the device loads ready to execute bytecode instead of parsing source at launch, the primary driver of Hermes' TTI improvement. Its Hades garbage collector is a separate, additional win: a mostly concurrent generational collector that cut p99.9 GC pause times roughly 34x versus the previous collector.

Is "bridgeless" just a rebrand of JSI, or a distinct architectural change? What's the actual difference?

Distinct, sequential changes. JSI (part of the New Architecture) let JS to native calls skip the old serialized queue by giving JS and native shared memory and direct function references, but for years the legacy bridge object stayed alive underneath as a compatibility shim for modules that hadn't migrated to TurboModules. Bridgeless mode is the later step where that shim object is physically removed from the runtime. JSI made the bridge optional for new code; bridgeless made it absent, period.

Your 2018 debugging instinct says "this feature feels janky, let me check the bridge." What's wrong with that instinct in a 2026 bridgeless app, and what should you check instead?

There's no bridge to check, it's been physically removed, so there's nothing there to be the bottleneck. The instinct isn't just outdated, it's not applicable at all. What to check instead: JS thread render/commit cost (unmemoized re renders, heavy work in render functions), list virtualization behavior at scale, startup bundle size and native module init cost, and Fabric layout/measurement work, none of which are bridge related and all of which are the actual places 2026 performance problems live.

TL;DR.

You left React Native in June 2019, one month before Hermes even existed, every performance instinct you have was trained on JavaScriptCore, a general purpose JIT engine that parsed and compiled JS on device at every cold start. Hermes (default since 0.70, now on "V1" as of 0.84 in February 2026) compiles to bytecode ahead of time at build instead, and its Hades garbage collector cut GC pause times roughly 34x. Separately, the bridge, the serialized, batched JSON message queue you actually debugged against at DWM, is now completely gone: JSI replaced its mechanism with direct shared memory calls, and bridgeless mode (default under New Arch since 0.74, the real world default since 0.76, the only mode since 0.82) removed the legacy bridge object itself. Your 2018 heuristics ("minimize bridge traffic," "batch native calls") aren't wrong so much as they're describing a bottleneck that was physically removed from the runtime, the real 2026 bottlenecks moved to JS thread render cost, list virtualization, startup bundle size, and Fabric layout work, none of which existed as separate concerns in your mental model because the bridge used to dwarf them.


Part 9. The Expo Renaissance.

The Expo Renaissance, Prebuild, Config Plugins, EAS, and the Death of a False Binary.
In 2018 "Expo vs. bare" was a real, painful fork, Expo meant a sandbox you ejected from the moment you needed native code. That fork is gone. If Ben walks into FIXD saying "we need BLE, so Expo is out," he'll sound exactly as rusty as his résumé gap suggests.

Tier: Intermediate Lesson handle: can make and defend a greenfield toolchain decision for an app that must ship custom native ble code

Intuition.

In 2018, choosing Expo was like renting a furnished apartment with a lease that said "no drilling into the walls, ever." It was fantastic while your needs matched the furniture: you moved in fast, camera and location and push notifications just worked, and you never touched a wrench. But the moment you needed something the landlord hadn't provided, say, a custom shelf bolted into a load bearing wall, which is exactly what a Bluetooth scanning OBD II dongle integration is, you had exactly one option: eject. tore up the lease, dumped you into a bare apartment you now owned outright, and there was no going back. Once you'd drilled that hole, you couldn't un drill it and return to the furnished unit. So in 2018, any team that knew on day one it would need custom native code (BLE, a proprietary SDK, a weird camera pipeline) had to make an irreversible, unglamorous choice up front: rent (Expo, but stay boxed in forever) or own (bare RN, but do your own plumbing from hour one).

That's the model Ben shipped Hera OnSite under, and it's the model most engineers who haven't touched RN since 2019 are still carrying around in their heads. It's also completely obsolete, and here's the twist that makes it worth a whole lesson: the fix wasn't "make Expo more powerful within its box." The fix was to stop treating "the box" as a fixed structure at all. Modern Expo isn't a furnished apartment anymore, it's a landlord who hands you a 3D printer that regenerates the entire building from a blueprint file every time you run it. You keep the blueprint (app.json / app.config.ts plus your JS/TS/Swift/Kotlin source) under version control. You never hand edit the printed building  because it isn't the source of truth, it's disposable output, printed fresh from the blueprint on demand. Need a load bearing shelf for BLE? You add a page to the blueprint (a config plugin, or as of 2026, inline native module files sitting right next to your TypeScript), reprint the building, and the shelf is there, properly integrated, not bolted on as an afterthought. Nothing was "ejected." Nothing is irreversible. You can print the building a thousand times and never diverge from the blueprint.

That's the paradigm shift this lesson exists to install: continuous native generation replaced one way ejection. The managed/bare binary that made "Expo vs. bare React Native" a real fork in 2018 has collapsed into a single continuum, and the tool that collapsed it is called prebuild.

What's actually happening.

First, name the 2018 thing precisely.

When Ben shipped Hera OnSite (Feb 2018, June 2019), and early Expo SDKs offered a "managed workflow": you wrote JS, Expo's SDK gave you a curated set of native modules, and you tested in the Expo Go client app on your phone. If your app's needs stayed inside that curated set, this was genuinely great, fast iteration, no Xcode/Android Studio required day to day. But the SDK's native surface was fixed by Expo's release schedule. If you needed a native module Expo hadn't shipped, which any BLE hardware scanning app needs immediately, since Expo has never shipped a first party general BLE module, your only path forward was. Ejecting generated and directories once, handed you ownership of them, and from that point on you were maintaining native project files by hand, same as plain React Native CLI. It was a one time, one directional door. Nobody "re ejected" cleanly; the generated projects drifted from what a fresh Expo project would produce the moment you touched them, and re syncing later was a manual, error prone diff exercise.

This is why "Expo vs. bare" was taught, correctly, as an early, weighty architectural decision in 2018 2019 material, including in the general React Native guide's own treatment of this exact question, which still frames the modern picture accurately; this lesson goes one level deeper into why the tradeoff structure changed underneath it.

What actually replaced it: continuous native generation.

The mental model swap is this: and stopped being source code you own and started being build output you regenerate.

Prebuild  reads your app config (app.json or the more expressive app.config.ts) plus the native config of every installed library, and generates the and directories from scratch, the way tsc generates from, or Terraform generates infrastructure from a file. Crucially, prebuild is idempotent and re runnable: delete and entirely, run again, and you get the same native projects back, because they were never the thing you were supposed to be editing. This directly kills the "ejection is one way" problem: there is no ejection anymore, just generation, and generation is repeatable by construction.

Config plugins are the mechanism that makes prebuild expressive enough to replace hand editing native files. A config plugin is a small JavaScript/TypeScript function that receives the in memory representation of your native project during prebuild and modifies it programmatically, add an Info.plist entry, register a Gradle dependency, insert an Android permission, wire up a push notification capability. Most third party native libraries ship their own config plugin now; you list the library in app.json's plugins array and its native requirements get applied automatically on every prebuild. When no plugin exists for something you need, you write your own, this is a real, teachable skill (see Going deeper), not an escape hatch back to 2018 style manual editing. SDK 56 (verified: shipped 2026, current as of writing) pushed this further with type safe config plugins, the plugin API surface gained proper TypeScript types, so a plugin that tries to set a non existent Info.plist key or malforms an Android manifest edit is now a compile time error in your plugin code rather than a runtime prebuild failure you debug by staring at generated XML.

Development builds replaced Expo Go as the day to day dev loop for any app with custom native code. Expo Go is a pre built generic client app Expo ships on the App Store/Play Store, it's genuinely still useful, but only for apps whose entire native surface is covered by Expo's own SDK modules, because Expo Go can't contain code it wasn't compiled with. The moment your app needs a native module Expo Go doesn't ship, or (as of SDK 56) an inline module you wrote yourself, you build your own dev client via: a custom build of your app, with your native code baked in, that still gives you Expo Go's fast refresh JS iteration loop on top. You build it once (or whenever native dependencies change), then iterate on JS/TS all day without rebuilding native. This is the piece that most cleanly replaces what "ejecting to get custom native code" used to force you into, you get the custom native code and keep a fast iteration loop, which was never possible under the 2018 binary.

EAS (Expo Application Services) is the managed cloud infrastructure wrapping all of this: EAS Build compiles your native project (iOS and Android) on Expo's cloud runners, Android on Linux, iOS on Expo's macOS runners, so nobody on the team needs a local Xcode/Android Studio install just to produce a signed binary. EAS Submit takes a successful build and uploads it to the App Store / Play Store programmatically. EAS Update ships JavaScript only changes (bug fixes, copy changes, anything that doesn't touch native code) over the air, bypassing store review entirely, delivered to already installed app binaries within minutes. None of these are "the managed workflow" reborn under a new name, they're infrastructure that works identically whether your / directories are prebuild generated and gitignored or hand owned and committed. That's the real death of the binary: EAS doesn't care which side of the old fork you're on.

What's genuinely new vs. what's the same idea renamed, say this part out loud in the interview.
Genuinely new, structural: prebuild's idempotent regeneration model. In 2018 there was no way to regenerate / from config without losing hand edits, the native directories were the only source of truth once you ejected. Now the config is the source of truth and the native directories are derived, disposable artifacts. This is a real paradigm shift, not a rename.
Genuinely new (2026, experimental): inline native modules, shipped in SDK 56. You write a Swift or Kotlin file directly inside your Expo project, no separate native module package, no manual Xcode/Gradle wiring, and prebuild autolinks it into the build. A companion tool, parses your Swift/Kotlin module and generates the matching TypeScript interface for you, including a watch mode that regenerates types as you edit the native file. Expo has stated they're working to upstream this into React Native itself. Verify the maturity level before leaning on it in an interview claim, it shipped as experimental in SDK 56 (May 2026), not stabilized.
Same idea, new name (mostly): config plugins are conceptually a cleaner, programmatic, composable version of what manual Info.plist/AndroidManifest.xml editing always was, they don't do anything a bare workflow engineer in 2018 couldn't do by hand, they just make it declarative, shareable as an npm package, and (as of SDK 56) type checked.
Same idea, new name: "managed vs. bare" as concepts didn't disappear, every RN project still has native iOS/Android projects that get compiled somewhere. What disappeared is the requirement to choose once, permanently, on day one. You can run prebuild, inspect the generated native output, even hand patch it temporarily for a spike, and run prebuild again later to reset to clean generated, as long as you route your customizations back into config plugins rather than leaving permanent hand edits in the generated folders. Committing / to git (rather than gitignoring them) is now a spectrum choice about workflow, not a structural fork in what tooling is available to you.

Current SDK state (verify this before the interview, it moves fast).

As of writing (mid 2026), confirmed via Expo's own changelog:
SDK 54 was the last release where the Legacy Architecture (the old bridge) could still be opted into via.
SDK 55 (shipped February 2026, React Native 0.83) removed the newArchEnabled config option entirely, the New Architecture is unconditionally on, full stop. This lines up with what you'll cover mechanically in L03 and L04; this lesson doesn't re teach why the bridge died, only that by SDK 55 there's no toggle left to disable its replacement.
SDK 56 (shipped May 21, 2026, React Native 0.85, React 19.2) is the release that matters most for this lesson: type safe config plugins, experimental inline native modules with generated TypeScript interfaces, and Expo UI (a native UI component layer, out of scope here).
SDK 57 (shipped June 30, 2026, React Native 0.86, React unchanged at 19.2) was described by Expo as a small, focused release, mostly Android edge to edge fixes, DevTools light/dark emulation, and rendering/animation fixes, no breaking changes from 0.85.

Given the pace here, treat every version number above as perishable, re check the week before the interview, and say so out loud if asked ("as of SDK 56/57 this spring, I'd verify against the current changelog before we commit to it" is a senior answer, not a hedge).

The workflow (copy this).

This is the toolchain decision process to run at the start of any greenfield RN project, the same shape as an ADR you'd write for FIXD's AppraisalPRO style app:
Inventory every native capability the app needs, today and on the near term roadmap. For a BLE scanning dealer tool: Bluetooth LE central role scanning and characteristic read/write, background BLE reconnection, push notifications, possibly biometric auth for dealer login, camera (VIN photo capture?), secure token storage.
For each capability, check whether it's covered by an Expo SDK module, a third party library with a maintained config plugin, or neither. BLE has no first party Expo module; is the standard third party library and ships a config plugin as of recent versions, verify current plugin coverage before committing.
Decide whether any capability needs code that has no plugin and no library at all, i.e., you're writing a TurboModule from scratch. If yes (this is true for FIXD shaped work: bridging to proprietary iOS/Android scanning SDKs), that's not a reason to reject the modern Expo toolchain, TurboModules and inline native modules are first class inside prebuild based projects. It's a reason to plan for from day one, since Expo Go can never contain custom native code.
Default to starting the project with and prebuild generated (gitignored) native directories, not committed/hand owned ones, this is the default because it keeps EAS Build, config plugins, and future Expo SDK upgrades frictionless. Only commit / to version control if you have a specific, current reason to hand patch native files outside the config plugin system long term (rare, and worth writing down explicitly if you do it).
Set up and build your first development build via EAS Build before writing any BLE integration code, this is your actual day to day iteration loop, not Expo Go.
Write the ADR (below) capturing this decision, its tradeoffs, and what would make you revisit it.
Wire EAS Build, EAS Submit, and EAS Update into CI early, not as an afterthought before the first store submission, see Mobile Release & App Store for the shipping mechanics this feeds into.

Produce the artifact.

Write a toolchain ADR, one page, in the Design Docs & ADRs house format, for a hypothetical AppraisalPRO shaped app: a greenfield React Native mobile app that must own custom BLE native code bridging to a proprietary iOS/Android OBD II scanning SDK, backed by a Rails API. Do this on your own machine this week; you don't need FIXD's actual native SDK to write an honest, defensible ADR, you need the real capability inventory and a real position.

ADR 002: React Native Toolchain for a Greenfield BLE Scanning Dealer App
Date: (fill in)
Status: Decided

Context:
The app must scan a vehicle via a Bluetooth LE OBD II dongle, retrieve diagnostic codes through a proprietary native scanning SDK (iOS/Android), and surface repair cost estimates from a Ruby on Rails backend. It ships to dealers (B2B), so onboarding friction for the engineering team, not end users, is a real cost to weigh, a small team needs to move fast without owning unnecessary native build complexity.

Decision:
Start with, prebuild generated (gitignored) /, and from day one. This is not the 2018 "start bare because BLE forces it" call, the modern toolchain supports arbitrary native code, including a hand authored TurboModule bridging to the vendor SDK, without ever leaving the prebuild/config plugin model. Use EAS Build for CI compiles, EAS Submit for store delivery, EAS Update for JS only hotfixes between binary releases.

Consequences:
Native directories are never hand committed or hand patched outside config plugins; any customization goes through a plugin, so prebuild stays a clean, repeatable operation and upgrades (SDK 56 becomes 57 becomes.) stay tractable.
The proprietary SDK bridge is authored as a real TurboModule (see L07), Expo's toolchain doesn't remove this work, it just removes the "must go bare to do it" tax around it.
Engineers need builds (via EAS Build) whenever native dependencies change; day to day JS/TS iteration stays fast between those builds.
We accept a dependency on Expo's tooling and release cadence (SDK versions, EAS uptime) in exchange for not hand maintaining native project files.

Alternatives considered:
Plain React Native CLI, no Expo at all. Rejected: gains nothing over the prebuild model for this app's needs, loses EAS Build/Submit/Update's managed infrastructure and the config plugin ecosystem, for no BLE specific advantage, BLE was never actually blocked by Expo's tooling, only by the old ejection model.
Committing / to the repo from day one ("modern bare"). Rejected for now: nothing in this app's roadmap requires hand patching native files outside what config plugins and an authored TurboModule already cover. Revisit if that changes.

Pitfalls.

Pitfall 1: Saying "Expo is out because we need native modules" in the interview.
This is the single most dated opinion available to say out loud at FIXD. It was true through 2019; it has been false since prebuild matured. The correct 2026 framing is "does the specific native need require going outside config plugins and authored TurboModules", and for almost any BLE integration, the answer is "no, prebuild handles it," not "yes, therefore bare/no Expo."
Fix: Practice saying the ADR's actual reasoning out loud, not the 2018 shorthand.

Pitfall 2: Hand editing generated / files and expecting them to survive the next prebuild.
If you gitignore the native directories (the modern default) and hand patch Info.plist or build.gradle directly, the next silently regenerates over your edit and it's gone. This is the single most common "prebuild ate my change" bug report.
Fix: Any customization that needs to persist belongs in a config plugin, not a direct edit. If you're spiking something quickly, know you're on borrowed time until the next prebuild.

Pitfall 3: Trying to use Expo Go for an app with custom native code.
Expo Go is a fixed, pre compiled client, it cannot load a native module it wasn't built with, full stop. Trying to test BLE or a custom TurboModule inside Expo Go just fails silently or errors confusingly.
Fix: The instant a project needs any native code outside Expo's own SDK, switch the dev loop to via EAS Build. Don't debug "why doesn't Expo Go see my module", it structurally can't.

Pitfall 4: Treating as a still valid escape hatch.
Tutorials and Stack Overflow answers from 2024 2025 still reference disabling the New Architecture. As of SDK 55, that option doesn't exist. If you find advice mentioning it, treat the advice's freshness as suspect for everything else it says too.
Fix: Confirm the SDK version any advice was written against before trusting version sensitive claims.

Pitfall 5: Confusing EAS Update with a way to ship native code changes.
EAS Update ships JavaScript/asset bundle changes over the air. It cannot deliver a new TurboModule, a new native dependency, or any change to the compiled binary, those require a new build and a new store submission (or at minimum a new EAS Build even for internal distribution).
Fix: Draw the line explicitly on the team: "JS logic bug becomes EAS Update; anything touching native code or dependencies becomes new build, new store review cycle." See Mobile Release & App Store L09 for how this interacts with store review policy.

Pitfall 6: Assuming inline native modules (SDK 56) are production stable today.
They shipped labeled experimental in SDK 56 (May 2026). Building FIXD's proprietary SDK bridge on an experimental, still being upstreamed feature is a real risk to flag in the ADR, not to gloss over.
Fix: Default to a conventional authored TurboModule package (stable, well understood) for anything load bearing; treat inline modules as something to watch, and verify their maturity level again before adopting for anything shipping to production.

Common misconception.
Common misconception: "Managed workflow" still means "you can't touch native code" and "bare workflow" still means "you own hand edited native files forever." Neither is true anymore. Every prebuild based project, regardless of whether you gitignore or commit /, can contain arbitrary native code via config plugins and authored TurboModules/inline modules. The only thing "committing the native directories" changes is whether you're editing generated output by hand alongside the config plugin system, which is a workflow preference now, not a capability ceiling.

Terms used.

Prebuild, the command that generates and from your app config and installed libraries' native requirements. Idempotent and re runnable; the mechanism that replaced one way ejection.

Config plugin, A JS/TS function that programmatically modifies the native project during prebuild (an Info.plist entry, a Gradle dependency, a manifest permission). Third party libraries ship their own; you can author custom ones for anything unsupported.

Type safe config plugins, SDK 56's addition of proper TypeScript types to the config plugin API, catching malformed native project edits at compile time rather than at prebuild runtime.

Development build, A custom build of your app (built via EAS Build, run via ) that includes your app's actual native code, replacing Expo Go as the dev loop client the moment you have any native module Expo Go doesn't ship.

Expo Go, Expo's generic, pre compiled client app for quickly running Expo SDK only projects without a custom build. Cannot load any native code it wasn't compiled with.

Inline native module, SDK 56's experimental feature letting you write Expo modules (Swift/Kotlin) directly inside your project, with generating matching TypeScript interfaces; prebuild autolinks them automatically.

EAS Build, Expo's cloud build service; compiles iOS (on Expo's macOS runners) and Android (on Linux runners) binaries without requiring local Xcode/Android Studio.

EAS Submit, Programmatic upload of an EAS Build output to the App Store or Google Play.

EAS Update, Over the air delivery of JavaScript/asset bundle changes to already installed app binaries, bypassing store review; cannot deliver native code changes.

New Architecture, React Native's JSI/Fabric/TurboModule stack (covered fully in L03); unconditionally on as of Expo SDK 55, with no toggle to disable it.

Going deeper.

This lesson is the toolchain decision; the native code authoring itself, the actual TurboModule you'd write to bridge to FIXD's proprietary scanning SDK, is L07: Owning the SDK, TurboModules, Codegen, and Bridging to Swift and Kotlin. The BLE specific lifecycle problems (permissions, backgrounding, reconnection) that sit on top of whatever toolchain you pick are L08: The Hard Part Nobody Warns You About.

For the general cross platform and Expo vs bare grounding this lesson assumes and extends, see React Native L06: Platform Differences and the Expo vs Bare Decision, its capability audit table and ADR template are the pattern this lesson's artifact reuses, updated for the 2026 toolchain. For how to structure and defend the ADR itself as a document, see Design Docs & ADRs. For what happens after the build, signing, store submission, staged rollout, and OTA policy, see Mobile Release & App Store.

To go deeper on this rung specifically, the authoritative, actively maintained source for SDK version facts; re check every claim in this lesson here before repeating it in an interview, since this ecosystem ships a new SDK roughly every 1 2 months.
Expo's "Adopting Prebuild" guide, walks through migrating an existing bare or CLI only project onto prebuild, useful context for understanding what teams that didn't start greenfield have to do.
Expo's config plugins guide, covers writing a custom plugin from scratch, including the withInfoPlist/withAndroidManifest mod helpers, for the day a third party library doesn't ship one.
The package docs, if inline native modules mature past experimental by the time you're evaluating them for FIXD, this is where the type generation CLI  is documented.

Check yourself.
In one sentence, what changed between 2018's Expo and 2026's Expo that killed the "managed vs. bare, choose once" decision?

Prebuild made / a regenerable build artifact derived from config (via config plugins and authored native modules) instead of a one way ejected, hand owned set of files, so the decision became reversible and continuous rather than a permanent fork made on day one.
Your team needs a native module for a BLE library with no config plugin available. Is "we can't use Expo's toolchain" a correct conclusion?

No. You write a custom config plugin (or an authored TurboModule / inline module) for the missing piece and keep using prebuild, EAS Build, and the rest of the toolchain. The absence of a pre built plugin for one library was never a reason to reject the whole toolchain, it's a reason to author the missing piece, the same work a bare workflow team would have to do anyway.
Why can't Expo Go be used to test an app with a custom TurboModule?

Expo Go is a fixed, pre compiled client binary distributed on the App Store/Play Store, it only contains the native code Expo built it with. It has no mechanism to load native code it wasn't compiled with, so any custom native module (a TurboModule, an inline module, a third party library without Expo Go support) simply isn't present at runtime. A development build (, built via EAS Build) is required instead.
What's the difference between what EAS Update can and can't ship?

EAS Update ships JavaScript/TypeScript logic and asset bundle changes over the air to already installed binaries, bypassing store review, but it cannot deliver any change to compiled native code (a new native dependency, a new TurboModule, a native config change). Those require a new EAS Build and a new store submission cycle.
As of SDK 55, is still a way to opt back into the old bridge?

No. SDK 55 removed the newArchEnabled config option entirely, the New Architecture is unconditionally enabled with no toggle to disable it. SDK 54 was the last release where opting out was possible.

TL;DR.
The 2018 "Expo vs. bare, choose once" binary is dead, it was replaced by prebuild, which regenerates / from config instead of ejecting them once, permanently.
Config plugins are how native project modifications happen declaratively during prebuild; most libraries ship their own, and you can author custom ones.
Development builds (via, built with EAS Build) replaced Expo Go the moment an app has any custom native code, Expo Go structurally can't load code it wasn't compiled with.
EAS Build / Submit / Update are managed cloud infrastructure that work identically regardless of whether native directories are prebuild generated and gitignored or hand committed.
SDK 55 (Feb 2026) removed the option to disable the New Architecture entirely. SDK 56 (May 2026) added type safe config plugins and experimental inline native modules with generated TypeScript interfaces. SDK 57 (June 2026) was a small, low risk release on RN 0.86. Re verify these against before repeating them, this moves fast.
Needing custom BLE native code is not a reason to reject Expo's modern toolchain, it's a reason to author a TurboModule (L07) and set up a development build from day one.
Saying "we need native modules, so Expo is out" is the most dated opinion Ben could voice in this interview, replace it with the actual, current reasoning captured in this lesson's ADR.


Part 10. The Library Layer Reset.

The Library Layer Reset, Navigation, Server State, Animation, and Lists.
Every library Ben reached for reflexively in 2018 has been displaced. Naming a dead default out loud in a senior interview is an instant credibility leak.

Tier: Intermediate Lesson handle: can name the 2026 default library for each major concern and explain what it displaced and why

Intuition.

Imagine you learned to cook in a restaurant kitchen in 2018, then didn't set foot in a professional kitchen again until 2026. You still reach for the tools you trained on: the heavy cast iron reflex for searing, the specific brand of stock you always doctored by hand because nothing came pre made that was any good. You walk back into a kitchen in 2026 and every one of those reflexes is now a liability, not because you're wrong about cooking, but because the supply chain changed underneath you. There's a pre made stock now that's actually better than what you hand rolled, because a team of people spent seven years reducing it. The cast iron is still fine, but there's a new pan that does the same job with half the babysitting.

That's the library layer in React Native between 2019 and 2026. Ben's 2018 reflexes weren't wrong, they were the correct answer to the problems of 2018. But four separate ecosystems quietly matured out from under him: navigation, server state, animation, and lists. Each one had a "hand roll it because nothing good exists yet" phase in 2018, and each one now has a boring, load bearing, ecosystem standard default that displaced the hand rolled version. The danger isn't that Ben doesn't know React Native, it's that he'll say "I'd reach for Redux with thunks for the API layer" in an interview and the CTO will silently recalibrate his whole resume downward, because that sentence is a timestamp. It says "last shipped in 2019" louder than his actual resume does.

This lesson is a delta table for four kitchens: what he used to reach for, what's on the shelf now, and why the swap happened, not just "it's newer" but the actual failure mode the new tool solves.

What's actually happening.
Navigation: from React Navigation the framework to React Navigation the engine room.

In 2018, 2019, "add navigation to a React Native app" meant (the pre 5.x, entirely JS driven stack) or, if you were performance sensitive, from Wix, which used real native view controllers instead of JS rendered screens. React Navigation 3/4 was what Ben most likely touched at DWM, declarative navigators (createStackNavigator, createBottomTabNavigator), configured as a big nested object, no TypeScript generics for route params, and known for jank on lower end Android devices because the whole stack lived in JS land with the old bridge underneath it.

React Navigation itself matured a lot in the years since, version 5 (2020) rewrote the API to be component based instead of config object based, version 6 refined it further, and version 7 (current stable through 2025) is what most existing RN codebases run today, with React Navigation 8 in alpha as of 2026, built on a tighter integration with for native backed screen transitions. That's the "same tool, matured" story, worth knowing, but not the headline.

The headline for a 2026 greenfield decision is bigger: Expo Router. Expo Router is file based routing for React Navigation, you get a screen by creating a file in an directory, the same mental model as Next.js, and it shipped its own major architectural shift in 2026 with Expo Router v56 (part of Expo SDK 56). Historically Expo Router was a thin file based layer on top of, it imported React Navigation packages directly and its APIs were mostly React Navigation's APIs with a routing convention bolted on. In SDK 56, Expo Router forked the parts of React Navigation it depends on and dropped as a runtime dependency entirely. The stated reason (from Expo's own writeup, after collaboration with React Navigation's maintainer) is that Expo Router needed deeper control over navigator internals to support things like streaming SSR and web first routing patterns that don't fit cleanly inside React Navigation's own release cadence.

The practical consequence, and this is the part that will bite anyone who assumes the old mental model still holds: imports and Expo Router SDK 56+ do not casually coexist. If you're on Expo Router and you the way you would have in 2019, that's now the wrong import path, Expo Router routes those APIs through its own entry points instead. Expo ships a codemod that rewrites most of these imports automatically, but it's a real migration step, not a no op. Verify the exact current major numbers before an interview, this moved fast in 2026 and the specifics (which SDK, which React Navigation version it forked from) are worth a five minute freshness check the week of the call, not something to memorize once and recite.

Why this matters for FIXD specifically: AppraisalPRO is greenfield. The very first architectural decision on a 2026 greenfield RN app is "raw React Navigation, or Expo Router." That decision is covered in depth in React Native L03 and in L05 of this guide, don't re derive it here. The thing to hold onto for this lesson is narrower: the 2018 reflex was "React Navigation, full stop." The 2026 reflex is "React Navigation is now often something you use through Expo Router rather than directly, and the two are no longer the same dependency tree."
Server state: from hand rolled Redux to "server data isn't state".

This is the biggest mental model shift of the four, and it's the one most likely to come up in a system design conversation with FIXD's CTO, because AppraisalPRO talks to a Ruby on Rails backend and someone has to decide how the mobile app manages that data.

The 2018 reflex, and almost certainly what Ben did at DWM for Hera OnSite's job/billing data, was: Redux store, action creators, reducers, and, because API calls aren't synchronous, either or to orchestrate the fetch, and then hand managing loading and error flags as literal boolean fields in the store, dispatch FETCH JOBS REQUEST / FETCH JOBS SUCCESS / FETCH JOBS FAILURE, wire up a reducer case for each. This is a lot of boilerplate, and worse, it treats server data as if it were the same kind of thing as UI state (is this modal open?), something your app owns and must keep manually in sync.

The mental model that displaced this is: server data isn't state, it's a cache. The data already lives somewhere else (the Rails backend, the database), your app doesn't own it, it's borrowing a copy that can go stale. Once you frame it that way, the actual product you need is a cache manager: something that fetches, deduplicates in flight requests, retries on failure, refetches on a schedule or on reconnect, and gives you isLoading/isError/data for free without you writing a single reducer case. That product is TanStack Query (the library formerly known as React Query, now framework agnostic, same team, same API family, current major is v5 as of 2026). You call and the loading/error/success states, caching, retries, and refetch on focus behavior all come for free.

The consequence for the rest of your state is important and often missed: once server data moves out of Redux and into TanStack Query, almost nothing is left that needs a heavyweight global store. What remains is small, is the BLE scan modal open, which tab is active, has the user dismissed this onboarding tooltip, and that's exactly the problem Zustand was built for: a global store with none of Redux's action/reducer ceremony, just a hook and a plain object, at roughly 1 KB. The 2026 pattern reported across the ecosystem is consistently "TanStack Query for server state, Zustand for the small residue of client state," and it's explicitly credited with covering most of what teams used Redux for, with a fraction of the code. Redux Toolkit is still around and still legitimate for large teams that want the auditability of an explicit reducer/action log, but it's no longer the reflexive default, naming Redux with thunks as your first move for API data in 2026 is the single fastest way to date yourself in this stack. This ties directly to React Native L04, which teaches TanStack Query from scratch, don't re teach the mechanics here, just the why it replaced Redux framing.
Animation: from LayoutAnimation and the Animated bridge tax to worklets on the UI thread.

This is the one closest to Ben's actual pain in 2018. The old Animated API existed then, and let some animations (transform, opacity) run without crossing the bridge every frame, but anything that needed to read layout, respond to a gesture, or drive JS side logic per frame had to bounce across the JS and native bridge on every single frame, and on a loaded JS thread that bounce is exactly where frames get dropped. This is the concrete mechanism behind the "animation jank" Ben likely fought at DWM, and it's the same underlying problem L03 covers for the bridge generally, this lesson is the animation specific instance of that story.

Reanimated 2 (2021) was the first real fix, and it's worth naming because it predates and set up everything since: it introduced worklets, small JS functions marked with a special syntax that get extracted and run directly on the UI thread, not the JS thread, and not bounced through the bridge at all. That's a genuine paradigm shift, not a rename: instead of "compute in JS, ship the result across the bridge every frame," you ship the function itself to the UI thread once, and it runs there natively, frame after frame, with zero bridge traffic per frame.

Reanimated 4 is the current generation, and it shipped its first stable release in 2025 (current version in the 4.x line as of mid 2026). Two things changed structurally that are worth knowing cold:
The worklets runtime itself was extracted into an independent package, which Reanimated now depends on rather than owns. This matters because worklets turned out to be useful beyond animation, other libraries can now build on the worklets runtime without pulling in all of Reanimated.
Reanimated 4 added a declarative, CSS compatible animation API, you can write animations that look like CSS transitions/keyframes rather than imperative withTiming/withSpring calls, lowering the ceremony for the common case.
Reanimated 4.x and current Worklets both require the New Architecture and only support the latest React Native versions, there is no legacy bridge fallback anymore. That's a real constraint on any greenfield decision.

There's a second, newer development worth naming precisely because it's easy to get wrong in conversation: React Native itself shipped a Shared Animation Backend starting in RN 0.85 (April 2026), built in collaboration with Software Mansion (Reanimated's maintainer). This is a new internal engine, currently experimental, meant to eventually power both the built in Animated API and Reanimated from one shared, well tested core inside React Native itself, the first time animation update logic has moved into RN core rather than living entirely in userland libraries. Verify the exact stability status before asserting it in an interview, as of its introduction it was explicitly a preview/experimental feature, not the default.

One more naming trap, this time from the web side, because it's easy to blur web and RN libraries in conversation: Framer Motion, the popular web React animation library, was renamed Motion in November 2024 and spun out as an independent, framework agnostic project (imports now come from instead of ). This has nothing to do with React Native's animation story directly, but if Ben says "Framer Motion" in an interview about a company that also has a web product, using the old name is a small but real tell. This whole cluster, worklets, gestures, the current Reanimated API, is taught from scratch in React Native L07; this lesson only needs the delta and the naming precision.
Lists: from manual FlatList tuning to a New Architecture only rewrite that needs no tuning at all.

In 2018, a long scrolling list in React Native meant FlatList, and making it perform well meant hand tuning a pile of props, windowSize, initialNumToRender, maxToRenderPerBatch, removeClippedSubviews, getItemLayout if you wanted to skip layout measurement, and even then, virtualization on the old architecture involved async layout passes that could show blank cells while scrolling fast ("blank flash"). Getting a long list buttery smooth was genuinely fiddly work, and it's the kind of thing a senior engineer in 2018 had scar tissue about.

Shopify's FlashList (v1, 2022) was the first major displacement, a drop in FlatList replacement that used a recycling strategy closer to native list views, but it still needed you to supply size estimates (estimatedItemSize) because the old architecture couldn't measure layout synchronously.

FlashList v2 is the relevant 2026 default, and it's a ground up rewrite specifically because the New Architecture changed what's possible: with Fabric, layout can be measured synchronously instead of waiting on an async bridge round trip, so FlashList v2 can measure items, calculate exact positions, and correct before anything paints, which means it needs no size estimates at all, adaptive rendering windows that account for scroll velocity and device performance, and it's now a JS only library with no native module of its own. The tradeoff to know cold: FlashList v2 requires the New Architecture, there's no old architecture fallback, which is itself a small, concrete data point for the "when did the New Architecture actually become mandatory in practice" story from L03 and L04.

The workflow (copy this).

When a 2026 conversation calls for a library decision in one of these four domains, run this four step check rather than reaching for the 2018 reflex on autopilot:
Name the 2018 default out loud to yourself first, Redux+thunks, raw FlatList with hand tuned props, 3/4, Animated with the bridge tax. This isn't nostalgia, it's a deliberate check: if the words in your head are one of these four, that's the signal to pause and verify you're not about to say it in the room.
Ask what problem the old default was actually solving. Redux+thunk was solving "I need loading/error/success state for async data." FlatList tuning was solving "don't render 10,000 rows at once." Naming the problem, not just the tool, is what lets you evaluate whether the new tool actually solves it better or just relabels it.
Name the current default and the mechanism that displaced the old one, not just "it's newer" but the specific thing that changed underneath (synchronous layout measurement, worklets running off thread, treating server data as cache not state, file based routing needing deeper navigator control).
Verify the version/status before asserting it in a high stakes conversation. This ecosystem moves in months, not years, in 2026. A number that was current in March can be stale by July. Five minutes of search before the interview is cheap insurance against being confidently wrong about a version number.

Produce the artifact.

Build a single markdown table, saved somewhere you'll actually reread it the night before the FIXD interview, with these four rows filled in from memory first, then checked against this lesson:

The rule: for each "why it changed" cell, write one sentence that names a mechanism, a technical reason the old approach broke down, not a vibe. "TanStack Query is more modern" fails this test. "Server data isn't state, it's a cache with staleness, and TanStack Query is a cache manager instead of a hand rolled reducer for that cache" passes it. If you can't write the mechanism sentence, that's a flag to go back and reread the relevant section above (or the linked deep dive lesson) until you can.

Do this cold first, then check your version numbers with a live search the same day, don't trust the numbers in this document to still be current by the time you use it, given how fast this specific ecosystem moves.

Pitfalls.
Saying "React Navigation" as if it's a single, stable thing. In a 2026 greenfield conversation, the real first question is Expo Router vs. raw React Navigation, and if you're on Expo Router the import paths and dependency graph are no longer the same as raw React Navigation. Collapsing these into one answer reads as not having touched a greenfield RN project recently.
Reaching for Redux+thunk as the reflexive answer to "how would you handle the API layer" in a system design conversation. Even if Redux Toolkit is a defensible choice for a specific team, leading with the 2018 pattern (manual loading/error booleans, action type constants) is the single most dating thing you can say in this whole lesson's territory.
Treating Reanimated 4's worklets as "the same idea as useNativeDriver, just newer." They're not the same idea, useNativeDriver still required the value to be pre computed and shipped once; worklets run arbitrary logic on the UI thread continuously. Collapsing this distinction undersells the actual paradigm shift and misses the JSI story from L03.
Citing FlashList v1's estimatedItemSize requirement as if it's still true of v2. It's the single most checkable fact in this lesson, get it backwards and it signals you read one blog post from 2022 and never came back.
Confusing web's Motion (formerly Framer Motion) with any React Native animation library. They solve related problems on different platforms with different runtimes; naming Motion as your RN animation answer is a real error, not a naming nitpick.
Memorizing today's version numbers as permanent facts. Every number in this lesson (React Navigation 8 alpha, Reanimated 4.5.x, TanStack Query 5.101.x, RN 0.85) is a snapshot from mid 2026. Say "as of my last check" and actually re check before an interview rather than reciting stale digits with false confidence.

Terms used.
Worklet, a small JS function, marked for extraction, that Reanimated/Worklets ships to and runs directly on the UI thread rather than the JS thread, avoiding per frame bridge traffic.
File based routing, a routing convention (popularized by Next.js, adopted by Expo Router) where the file/folder structure under a directory like directly defines the app's screens and nested navigation, rather than a hand written navigator config object.
Cache manager (in the TanStack Query sense), a library whose job is fetching, deduplicating, retrying, and invalidating copies of data that live authoritatively somewhere else (a server), as distinct from a state manager that owns data outright.
Synchronous layout measurement, a New Architecture / Fabric capability where layout can be measured on the same render pass instead of waiting for an async round trip across the old bridge; this is what let FlashList v2 drop size estimates entirely.
Codemod, an automated script that mechanically rewrites source code to match a new API surface (Expo's React Navigation becomes Expo Router import codemod is a concrete instance).

Going deeper.
React Native L03, Navigation and Multi Screen Architecture teaches React Navigation and Expo Router from scratch; this lesson only covers the delta and the 2026 decoupling.
React Native L04, State, Data Fetching, and Async teaches TanStack Query's actual API; this lesson only covers why it displaced Redux+thunk.
React Native L07, Gestures and Animation with Reanimated teaches the current Reanimated API hands on.
L03, Why the Bridge Died and L04, Hermes, Bridgeless, and the New Performance Model give the underlying JSI/New Architecture mechanics that explain why worklets and synchronous layout measurement became possible at all.
L05, The Expo Renaissance covers the toolchain level Expo Router vs. bare RN decision this lesson only touches from the library naming angle.

Common misconception.
"The new default library is just a rebrand of the old one with better marketing."

For three of these four (server state, animation, navigation's Expo Router fork), the underlying mechanism genuinely changed, synchronous layout measurement, off thread worklets, and a cache vs state mental model are not the old tools wearing new names. The one place this misconception is partly true is React Navigation's own point version history (5 becomes 6 becomes 7): those were real API improvements but not a paradigm shift the way JSI era worklets were. Knowing which is which, and saying so plainly, is exactly the distinction that reads as senior instead of rusty.

Check yourself.

Q1: What specifically changed in SDK 56 that makes a stale reflex in a fresh Expo Router project?

Expo Router v56 forked the parts of React Navigation it depends on and dropped as a runtime dependency. Application code should import navigation APIs from entry points instead; Expo ships a codemod to migrate existing imports.

Q2: Why is "TanStack Query is a cache manager, not a state manager" a meaningfully different claim than "TanStack Query is easier than Redux"?

It reframes what server data is: data that already lives authoritatively on the server (or Rails backend, in FIXD's case) rather than something the app owns and must keep in sync by hand. That reframe is what eliminates the need for manual loading/error booleans and action type reducers, not just less boilerplate for the same job, but a different job description.

Q3: What New Architecture capability specifically let FlashList v2 drop the estimatedItemSize requirement that FlashList v1 needed?

Synchronous layout measurement under Fabric, items can be measured and positioned on the same render pass instead of waiting on an async bridge round trip, so the library no longer needs a size guess up front to avoid blank flash while scrolling.

Q4: Name one thing that is a genuine paradigm shift in this lesson and one thing that is "the same idea with a new name" (or a name change with no mechanism change), and say which is which.

Genuine paradigm shift: Reanimated 2's worklets running on the UI thread (functions shipped once and executed natively per frame, versus the old bridge tax model of shipping computed values across the bridge every frame). Name change with no mechanism shift: Framer Motion becoming Motion (November 2024), same library, same team, same API family, new name and broader framework support, not a new underlying model.

TL;DR.

Every library Ben's 2018 reflexes point to has a 2026 successor, and each swap has a real mechanism behind it, not just fashion: Expo Router forked React Navigation's internals in SDK 56 and no longer takes imports directly; TanStack Query displaced hand rolled Redux+thunk by treating server data as a cache instead of app owned state, leaving Zustand for the small residue of client state; Reanimated's worklets (now split into ) run animation logic on the UI thread instead of bouncing it across the bridge, with RN 0.85's new Shared Animation Backend starting to fold that logic into React Native core itself; and FlashList v2's New Architecture only rewrite dropped size estimates entirely because Fabric allows synchronous layout measurement. Verify every version number here before an interview, this ecosystem moves fast enough in 2026 that "current" has a shelf life of months, and reciting a stale number with confidence is its own tell.


Part 11. Owning The Sdk Turbomodules And Codegen.

Owning the SDK, TurboModules, Codegen, and Bridging to Swift and Kotlin.
Write the TypeScript contract once, let Codegen generate the native interfaces from it, and the compiler, not a QA pass, catches it when JS and native code disagree.

Tier: Advanced Lesson handle: can author a typed native module from spec to generated glue to swift and kotlin implementation and choose defensibly among the competing authoring apis

Intuition.

In 2018, writing a native module felt like mailing a letter to a country with no postal standard. You wrote in Objective C, and on the JS side you just. called and hoped. Hoped the method name was spelled identically on both sides. Hoped the argument order matched. Hoped nobody had renamed a parameter in the Java version and not the Objective C one. There was no envelope checking machine standing between the two countries, if the address was malformed, the letter didn't bounce, it just vanished, or arrived garbled, and you found out at 2am when a beta user's app crashed on a device you didn't have.

Codegen is that envelope checking machine. You write one TypeScript file, the spec, that says exactly what a native module looks like: its methods, their argument types, their return types. Nothing runs yet. But from that one file, a build time tool generates the Objective C++ protocol Swift must conform to, and the Java interface Kotlin must implement. If your Swift class is missing a method the spec demands, or has the wrong return type, the app fails to compile. Not "fails at runtime when a user hits that code path." Fails to build, on your machine, right now, with a red squiggle pointing at the exact problem.

That's the whole shift in one sentence: 2018 shipped you a runtime failure disguised as working code. 2026 ships you a compiler error before the code exists. Everything else in this lesson is detail on how that machine works, and, because there are now three competing machines with real tradeoffs, which one to point at a job like FIXD's.

What's actually happening.

The 2018 loop he actually lived (name it precisely).

Ben's Hera OnSite work at DWM (Feb 2018, June 2019) predates all of this. On the old bridge, adding a native method meant:
Write an Objective C header exposing the module (RCT EXPORT MODULE), and export each method by hand with, spelling out every argument's Objective C type.
Write the matching Java class, extending ReactContextBaseJavaModule, and annotate each method, spelling out Java types independently.
Nothing checked that the two matched. The only contract was the string name used at the JS call site (NativeModules.Calculator) and your memory of what you wrote on the other platform.
Every argument crossed the bridge as JSON, serialized on one side, parsed on the other, no matter what native type it started as. A NSNumber became a JSON number became a Java Double. Booleans, strings, and small objects were fine; anything bigger, or anything time sensitive, paid a serialization tax.
If you typo'd a method name in one language, or the argument counts drifted after a change on only one platform, you got a silent runtime failure, often just, thrown deep inside a callback, on a device on the other side of the bridge from your JS breakpoints.

That whole loop, hand written bridging headers, string keyed dispatch, JSON marshaling, and a contract that lived only in a person's head, is what died. React Native L08 covers why it died architecturally (JSI replacing the bridge's async message queue with direct, synchronous C++ bindings). This lesson is about what you now do with your hands, day to day, as the person authoring the module.

The 2026 loop: spec becomes Codegen becomes native implementation.

Step 1, write the spec. A TurboModule spec is a plain TypeScript file, named, that Codegen recognizes by that filename convention. It exports an interface extending TurboModule, and a call:

This file is the only place the contract is written down. Not in your head. Not in a wiki page that goes stale. In a file the build reads.

Step 2, Codegen generates native interfaces. At build time (as part of the iOS pod install / Gradle build), Codegen parses that TypeScript, and produces:
An Objective C++ protocol on iOS that your Swift class must conform to (Swift interop with the New Architecture's C++ core still goes through an Objective C shim class, you write Swift, but there's a thin generated Objective C bridge layer connecting it to the C++ TurboModule machinery).
A Java/Kotlin interface (NativeScanEngineSpec) on Android that your Kotlin class must implement.

You don't write either of those files. You implement against them.

Step 3, implement in Swift.

If you drop stopScan, or return a String where the spec says, this does not compile. Swift's NativeScanEngineSpec protocol conformance check catches it, in your editor, before you run anything.

Step 4, implement in Kotlin, against the generated NativeScanEngineSpec interface:

Same deal, mismatch, and Gradle refuses to build.

Step 5, confirm drift is structurally impossible, not just unlikely. This is the part worth saying explicitly in an interview: the guarantee isn't "we write careful tests that catch drift." It's "the type system makes drift a compile error." That's a categorically stronger guarantee than anything available on the 2018 bridge, where the two implementations were two independently typed files connected by nothing but a string and a developer's discipline.

The real architectural decision: three competing authoring APIs.

Here's the part that makes this a senior rung rather than a mechanical one. In 2018 there was one way to write a native module. In 2026 there are three, and picking among them is a real tradeoff a senior engineer is expected to own and defend, which is exactly the sentence in FIXD's posting: "Build and maintain our React Native SDK, including the native modules that bridge to our iOS and Android scanning code."

TurboModules (the framework primitive). What's shown above. Zero extra dependencies, it's the mechanism React Native itself is built on, so it's always available, in any RN project, New Architecture or Expo or bare. Codegen typed. The tradeoff is ergonomics: you're still writing an Objective C adjacent Swift shim and a Java flavored Kotlin interface, the ceremony DWM era engineers would half recognize, just now with a compiler backstop instead of a prayer. This is the right default when you want the fewest moving parts and the widest compatibility, or when C++ needs to sit directly in the implementation.

Expo Modules API (ergonomics first). A Swift/Kotlin DSL built specifically to feel native to each language, rather than to a shared spec format. No Codegen step, you don't write a separate TypeScript spec that generates an interface; you write the Swift or Kotlin module directly using a declarative builder, and TypeScript types are hand written to match afterward (so the compile time drift guarantee TurboModules gives you doesn't exist here, you're back to keeping two things in sync by discipline, just with dramatically less boilerplate on each side). A minimal Swift module:

Public reporting in 2026 describes Expo Modules API as having performance roughly on par with TurboModules for typical workloads (both sit on JSI, neither pays the old JSON serialization tax), with the real differentiator being developer velocity: less boilerplate, built in event emitters, first class Swift/Kotlin ergonomics instead of an Objective C/Java shaped compatibility layer. Multiple 2026 sources describe it as the default recommendation for most teams starting new native module work, specifically because of that velocity, with the explicit caveat that it lacks Codegen's structural type safety guarantee.

Nitro Modules (performance ceiling). A third party project (Margelo, maintained by Marc Rousavy) built directly on rather than the pattern TurboModules use for property and method access, a lower level, more direct binding with less per call overhead. Vendor published benchmarks (from Nitro's own maintainers, not an independent third party, treat them as a claim, not settled fact) report large multiples of speedup over both TurboModules and Expo Modules on tight numeric loops, on the order of 10 60x depending on the operation. That number is real for the specific micro benchmark it was measured on; it is not automatically "how much faster your BLE scanning code will feel," because most of what makes a scanning SDK feel slow or fast is I/O and radio timing, not JSI call overhead. The honest framing repeated across 2026 sources: start with Expo Modules API for velocity, and reach for Nitro specifically when you've measured a real performance ceiling, not preemptively. Nitro is genuinely newer and less battle tested than TurboModules (which ship inside React Native core) or Expo Modules API (which ships inside the Expo SDK); treat its maturity as "promising, actively used, third party" rather than "default safe," and say so plainly if it comes up.

What's genuinely new vs. renamed.
Genuinely new: the compile time contract itself. In 2018 there was no artifact that could fail to compile when JS and native drifted, the "contract" was social, not mechanical. Codegen (and its Nitro equivalent) turning that into a type checked build step is a real paradigm change, not a rename.
Genuinely new: having three competing authoring APIs with real tradeoffs, where in 2018 there was exactly one way to do this. That's a new decision a senior engineer now has to own.
Same idea, better tooling: you're still writing Swift and Kotlin implementations of native methods that JS calls. That part of the job, the part Ben's resume already claims with "Swift + SwiftUI, Kotlin + Compose", hasn't changed conceptually. He's not learning native development from zero; he's learning a new, better front door to native development he can already do.
Same idea, different plumbing under it: the actual wire format changed (JSI direct calls vs. bridge JSON serialization, see React Native L08), but from the module author's seat, the daily loop of "define a method signature, implement it twice" is recognizable. It's the checking of that signature that's new.

The workflow (copy this).
Define the contract first, as a TurboModule spec, even if you ultimately choose Expo Modules API for implementation, writing the spec forces you to think in typed method signatures before touching Swift or Kotlin.
Run Codegen ( on iOS regenerates it as part of the build; does the equivalent on Android) and inspect the generated protocol/interface file once, so you've seen what you're implementing against.
Implement the Swift side, conforming to the generated protocol. Let the compiler tell you what's missing.
Implement the Kotlin side, extending/implementing the generated spec class. Same discipline.
Deliberately break the contract once, delete a method from the Swift implementation, or change a Kotlin return type, and watch the build fail. This is the artifact of understanding step: you want to have seen the compile time guarantee fire, not just read about it.
Fix it, then call the method from a JS/TS screen and confirm the value round trips correctly.
Write the one page recommendation (see below) comparing TurboModules, Expo Modules API, and Nitro Modules for a scanning SDK specifically, citing what you just built as evidence for your reasoning, not just the vendor comparisons above.

Produce the artifact.

Build a tiny but real native module, spec to Swift to Kotlin, using the TurboModule/Codegen path (it's the one guaranteed to work with zero extra dependencies, so it's the fastest to get running this week):
In a fresh or existing bare React Native (New Architecture enabled) project, create NativeDeviceLabel.ts:
Implement it in Swift, returning something real from the device (e.g., UIDevice.current.name or a build config string).
Implement it in Kotlin, returning android.os.Build.MODEL or similar.
Call from a screen and render it.
Deliberately typo a method name in the Kotlin implementation, rebuild, and screenshot (or paste) the compiler error. That artifact, a real compile failure caused by contract drift, is more convincing in an interview than any amount of talking about type safety.
Write a short (under one page) native module authoring recommendation for a scanning SDK: which of the three APIs you'd default to for AppraisalPRO's OBD II bridge code, when you'd escalate to a different one, and why, grounded in the tradeoffs above, not the vendor marketing.

That recommendation doc, plus the working module and the screenshotted compile error, is the artifact for this lesson.

Pitfalls.
Reciting the Nitro benchmark numbers as fact. They're real numbers from a real benchmark, published by the people who built Nitro. Say "Margelo's own benchmarks report" or "vendor reported," not "Nitro is 15x faster than TurboModules," full stop, the second phrasing is the kind of unhedged claim that reads as bluffing to an engineer who's actually used both.
Assuming Expo Modules API has the same compile time guarantee as TurboModules. It doesn't, there's no Codegen step generating a checked interface from a spec; the TypeScript types are hand maintained. That's a real, nameable tradeoff, not a detail to gloss over.
Forgetting that Swift still goes through an Objective C shaped shim. New Architecture TurboModules on iOS are C++ underneath; Swift's interop with that layer is real but not as seamless as pure Swift Expo Modules. Don't imply Swift talks to JSI with zero intermediary, it doesn't, quite.
Picking a module API before there's a performance number to justify it. The house recommendation across current sources is Expo Modules API by default, TurboModules when you need dependency free/C++ adjacent primitives, Nitro only once you've measured a ceiling. Defaulting straight to Nitro because it benchmarks fastest is the kind of premature optimization a senior engineer is expected not to do.
Conflating this lesson with New Architecture theory. JSI, Fabric, the bridgeless runtime, that's React Native L08. This lesson assumes that's already understood and focuses on the authoring loop on top of it.

Terms used.
Codegen, the build time tool that parses a TypeScript (or Flow) spec file and generates the native interfaces (Objective C++ protocol on iOS, Java/Kotlin interface on Android) that a TurboModule implementation must conform to.
Spec file, the file that is the single source of truth for a TurboModule's shape; Codegen only recognizes files matching this naming convention.
TurboModuleRegistry, the JS side API  used to obtain a typed reference to a native TurboModule., the JSI primitive TurboModules use for exposing native methods/properties to JS; general purpose but pays a small per access indirection cost., the lower level JSI primitive Nitro Modules use instead, trading some generality for less per call overhead.
Expo Modules API, Expo's own Swift/Kotlin first module authoring DSL (Module, Function, AsyncFunction, Name), built for ergonomics over C++/Codegen ceremony; no generated type contract.
Nitro Modules, a third party (Margelo) JSI based module framework optimized for minimal call overhead, with its own codegen style type generation, positioned as the performance ceiling option.
Bridging header / shim, the thin Objective C(++) layer that lets Swift TurboModule implementations conform to Codegen generated Objective C protocols; still present in the New Architecture, just generated and checked instead of hand written.

Going deeper.
React Native L08, the full JSI/Fabric/TurboModule/bridgeless theory this lesson assumes.
L08 BLE, Permissions, and the Background Lifecycle, what happens once the module you just authored has to survive real world radio conditions.
L09 Greenfield Architecture and Shipping in 2026, where this authoring API decision gets written down as a real architecture doc.
React Native index, the general ladder this guide assumes as background.

Common misconception.
"Codegen makes native modules type safe end to end, automatically, no matter which authoring API I pick."

Only TurboModules (and Nitro, which does its own codegen equivalent) get that guarantee. Choosing Expo Modules API is choosing ergonomics over that specific guarantee, a real, defensible tradeoff for most teams, but not a free upgrade on every axis. Know which one you're getting before you pick.

Check yourself.

What specifically fails, and when, if a TurboModule's Swift implementation is missing a method the spec declares?

The build fails to compile, Swift's protocol conformance check for the Codegen generated protocol fails immediately, in the editor or at build time, before the app ever runs. This is different from the 2018 bridge, where a missing method surfaced as a runtime the first time JS called it.

Why doesn't the Expo Modules API get the same compile time drift guarantee as TurboModules?

Because there's no Codegen step generating a single checked native interface from a TypeScript spec, you write the Swift/Kotlin module directly with the Expo DSL, and hand write matching TypeScript types afterward. The two sides are kept in sync by developer discipline, the same mechanism (a person, not a compiler) that governed the 2018 bridge, just with far less boilerplate to keep in sync than the old Objective C/Java pattern.

Why should you be skeptical of "Nitro is 15 59x faster" as stated?

Those figures come from Nitro's own maintainers' benchmark on a specific micro benchmark (numeric operations like addNumbers), not an independent audit, and not a measurement of any particular real workload. Real modules, especially BLE scanning code, are usually bottlenecked by I/O and radio timing, not JSI call overhead, so the multiple that matters for a given SDK has to be measured on that SDK, not assumed from a vendor number.

What part of this rung is genuinely new to Ben, and what part does his resume already cover?

Genuinely new: the compile time spec to native contract (Codegen/TurboModules), and the three way authoring decision itself. Already covered: writing the actual Swift and Kotlin implementations, his resume already lists "Swift + SwiftUI, Kotlin + Compose," so the native language side of this isn't a gap, only the binding layer connecting it to JS is.

TL;DR.

The 2018 bridge connected Objective C and Java native modules to JS with nothing but a shared method name string and a prayer that both sides' hand written signatures matched, drift was a silent runtime crash. In 2026, you write one typed TypeScript spec, Codegen generates the native interfaces from it, and Swift/Kotlin implementations that drift from the contract fail to compile, not fail at 2am on a stranger's phone. There are now three real ways to author a module, TurboModules (dependency free, Codegen checked, more ceremony), Expo Modules API (ergonomic Swift/Kotlin DSL, no compile time contract, the 2026 default for most teams), and Nitro Modules (fastest, vendor benchmarked, newest and least proven), and picking among them for a real scanning SDK, with the tradeoffs named honestly rather than recited from marketing, is exactly the judgment call FIXD is hiring a senior RN engineer to make.


Part 12. Ble Permissions And The Background Lifecycle.

The Hard Part Nobody Warns You About, BLE, Permissions, and the Background Lifecycle.
BLE is not a phone call. It's shouting across a crowded room at someone who may have already left, and the OS decides, on its own schedule and for its own reasons, whether you're even allowed to keep shouting.

Tier: Advanced Lesson handle: can design a ble connection lifecycle that survives permissions backgrounding reconnection and partial failure on both platforms

Intuition.

Picture a crowded, noisy conference hall. You're trying to find one specific person, call her the OBD II dongle, who is standing somewhere in the room, periodically shouting her name and a few facts about herself ("I'm a Bosch OBD II adapter, firmware 4.2, here's my business card") to nobody in particular. That shouting is advertising. You are the phone, and you're standing at the door with your hands cupped around your ears, listening for her voice among a hundred others. That listening is scanning.

When you finally hear her and push through the crowd to reach her, you don't just start talking. You have to walk up, introduce yourself, and ask what she's willing to discuss, this is connecting, then discovering services and characteristics: she hands you a business card listing the topics she'll talk about (a "Vehicle Diagnostics" service) and, under each topic, the specific questions she'll answer or tell you about unprompted (characteristics, some you can read on demand, some she'll notify you about the moment something changes, like a stock ticker tapping you on the shoulder).

Now the venue's fire marshal, the OS, walks over and says: "Sir, you can't stand here shouting into a crowd without a permit, and if you leave this room, I'm going to mute you, and I might also physically remove you if the building gets crowded." That's the background lifecycle. In 2018, this whole scene didn't matter to Ben, because Hera OnSite never needed it, it was a request/response app talking to a Rails style backend over HTTP. At FIXD, the entire product is this conference hall. The OBD II sensor is the only reason AppraisalPRO exists. Getting this scene right, reliably, on two operating systems with two different fire marshals who have completely different rules, is the actual job.

What's actually happening.

The GATT model, briefly and precisely.

Bluetooth Low Energy communication is structured around GATT (Generic Attribute Profile). Two roles matter here:
Peripheral, the device that advertises and accepts connections. FIXD's OBD II sensor is the peripheral.
Central, the device that scans and initiates connections. The phone, running your RN app, is the central.

Once connected, a peripheral exposes a hierarchy:
Services, logical groupings of functionality, each identified by a UUID (e.g., a "Vehicle Diagnostics Service").
Characteristics, the actual data points inside a service (e.g., "current DTC codes," "battery voltage"), each with its own UUID and a set of allowed operations: read (you ask, it answers once), write (you send it a value), and notify/indicate (it pushes you an update whenever the value changes, without you having to ask again).

That notify mechanic is the important architectural fact for FIXD's use case. A live diagnostic scan is a stream, DTC codes arriving as they're read off the vehicle bus, connection quality metrics changing in real time, not a single request/response round trip. This is the first place a mobile engineer coming from web habits gets it wrong: you don't poll a characteristic in a loop the way you'd poll a REST endpoint. You subscribe once, and the peripheral pushes.

Why scanning and connecting are inherently unreliable.

Every step in the conference hall analogy can fail, silently, and the failure modes are different in kind from an HTTP request timing out:
The peripheral might not be advertising right now (asleep, out of range, someone else already connected to it, many BLE peripherals only accept one central connection at a time).
Scanning is a radio operation with no delivery guarantee. You might scan for ten seconds and hear nothing, not because the device isn't there, but because of RF interference, distance, or you handling advertisement packets during a duty cycle gap.
A connection attempt can time out, or the peripheral can accept the connection and then drop it moments later (low battery, moved out of range, its own firmware bug).
Service and characteristic discovery, the "business card handoff", is itself an asynchronous round trip that can fail independently of the connection succeeding.
The JS context can be killed while the native connection is still alive, or the native connection can drop while the JS layer still thinks it's subscribed. State on the JS side and state on the native/radio side are two separate sources of truth that can drift apart, and reconciling them is the whole game.

None of this maps onto. There is no single failure boundary. This is why senior BLE engineering is mostly about building an honest state machine rather than writing clever async code, you name every state the connection can actually be in, and you name every legal transition, including the ugly ones.

The 2018 baseline, for the delta.

In the Hera OnSite era, the honest baseline is: none of this existed in Ben's production experience. DWM's stack was HTTP + Twilio + a React Native UI over a C /SQL Server backend, a request/response world. There is no "old BLE approach" to contrast against here the way L02 contrasts class components against hooks. This lesson isn't a delta lesson. It's new terrain, and the honest framing for the interview is exactly that: "I haven't shipped BLE in production. Here's how I'd reason about it, and here's the lifecycle I'd design."

iOS: Core Bluetooth's background story.

iOS's BLE stack, Core Bluetooth, has two background relevant mechanisms that are easy to conflate but solve different problems:

Background execution modes. To do anything with Bluetooth while your app is backgrounded, you declare UIBackgroundModes in Info.plist, (to keep scanning/connected as a central while backgrounded) and/or (if your app also advertises, which AppraisalPRO's phone app would not typically do). Without this entitlement, the moment the user backgrounds the app, your central manager's world goes dark: no more scan results, and existing connections are suspended by the OS on its own schedule.

State preservation and restoration. This is the deeper mechanism, and it's the one that answers the actual hard question: what happens to a live BLE session when iOS kills your app to reclaim memory? Since iOS 7, CBCentralManager supports being initialized with a. Opt in, and the system remembers, on your app's behalf, even after full termination, which peripherals you were scanning for, connecting to, or already connected to, and which characteristics you were subscribed to. When a relevant Bluetooth event happens later (say, the OBD II sensor reconnects), iOS relaunches your app in the background and calls a restoration delegate method so you can pick the session back up.

This is not magic and it is not unconditional. A user who force quits the app (swipes it away in the app switcher) or turns Bluetooth off in Settings breaks the chain, the OS will not resurrect you from that. So the honest architecture accepts: state restoration buys you resilience against the OS's own memory pressure kills, not against the user's own explicit "no."

Also verify current at build time, because Apple's privacy requirements have tightened over the years: the app needs an NSBluetoothAlwaysUsageDescription string in Info.plist describing, in plain language, why it uses Bluetooth, this has been required since iOS 13 and remains required.

Android: the permission model that kept changing under everyone's feet.

This is the part of the platform story that's genuinely painful, and it's painful specifically because it changed shape three times across the exact years Ben was away from RN:
Android 6 (Marshmallow, 2015) onward, runtime permissions arrived. To get useful BLE scan results, apps needed ACCESS COARSE LOCATION, later tightened toward ACCESS FINE LOCATION. This coupling was never really about location, it existed because BLE scan results can be used to infer a user's physical position from nearby beacons, so Google folded BLE scanning under the location permission umbrella as a blunt instrument.
Android 10 (2019), background location access was split out as its own runtime prompt, adding another layer apps needed if they wanted scan results while backgrounded.
Android 12 (API level 31, 2021), this is the fix that matters most for a greenfield app in 2026. Google introduced two new runtime permissions specifically for Bluetooth: BLUETOOTH SCAN and BLUETOOTH CONNECT (plus BLUETOOTH ADVERTISE for peripheral role apps), decoupled from location entirely. If your BLUETOOTH SCAN declaration in the manifest carries, and you can honestly assert your app never derives physical location from scan results, you no longer need to request location permission at all just to find nearby BLE devices. For a diagnostics tool like AppraisalPRO, which cares about "is the sensor nearby and connectable," not "where is the user standing", this is exactly the right flag to use, and being able to say so, unprompted, in an interview is a strong senior signal.

The manifest declaration looks like this on modern Android:

The practical consequence for an architecture doc: you can no longer write "request location permission, then scan" as a single universal code path. You need to branch on API level (or rely on a library/native module that already does), because pre Android 12 devices still expect the old location coupled flow, and Android 12+ devices expect the new Bluetooth specific runtime permissions. This is a real, structural platform divergence, not a naming difference, and it's a good example of "genuinely new" rather than "renamed" for this lesson's honesty rule.

Why this is a native module problem, not a JS library problem.

Three structural facts push BLE work behind the SDK boundary rather than leaving it as ordinary JS application code:
The connection lifecycle outlives the JS context. A CBPeripheral connection or an Android BluetoothGatt session is native OS state. If the JS engine is torn down and recreated (which happens more often than app authors expect, backgrounding, memory pressure, a JS side crash and recovery), the native connection can still be alive, or the OS can be mid restoration on iOS. The source of truth for "are we actually connected" has to live natively and be reported into JS, not owned by JS.
Backgrounding rules are OS level, not JS level. UIBackgroundModes and Android's foreground service requirements for sustained background BLE work are declared in native project config and enforced by native OS scheduling. No amount of JS cleverness changes what the OS will and won't let a backgrounded process do with a radio.
Streaming sensor data wants an event emitter surface, not request/response. GATT notifications are a push model. The natural bridge for a stream of values arriving at unpredictable times, from native code into JS, is a native module that emits events (built on the same TurboModule/JSI callback machinery covered in L07), not a promise you await once.

This is precisely the shape of the FIXD SDK problem statement: "build and maintain our React Native SDK, including the native modules that bridge to our iOS and Android scanning code." The scanning code, GATT operations, permission requests, background session management, is written once per platform in Swift and Kotlin. The SDK's job is to expose a clean, typed, JS friendly surface over it: methods like startScan/ that return promises for one shot actions, and event subscriptions like onDataReceived for the notify stream, while keeping GATT UUIDs, retry policy, and platform permission quirks inside the native layer where they belong, not leaking into every screen that touches the sensor.

The ecosystem, briefly.

For teams that don't want to hand roll the entire native GATT layer, react native ble plx (maintained under the dotintent org) has long been the dominant community library, it wraps Core Bluetooth and Android's BLE APIs behind a single JS API with promise based scan/connect/read/write and observable based notify subscriptions. As of mid 2026 it's still receiving activity, but has real gaps: it does not cleanly support the newest Expo SDK releases or the newest React Native versions on the New Architecture, and a community fork exists specifically because of that lag, itself currently looking for maintainers.

The architectural point that matters more than any specific library's release notes: for a company whose product is its BLE integration, and who explicitly wants an engineer to "own the architecture" and write the native bridge, the real decision isn't "which library do we." It's what belongs behind the SDK's own boundary, built and owned in house, as TurboModules calling directly into Swift and Kotlin, versus what can lean on a community wrapper. A thin, well tested off the shelf library might be the right call for a first version; but a company built around 130M+ OBD scans is going to want fine grained control over retry policy, connection quality telemetry, and firmware specific quirks that a generic library was never designed to expose. Being able to articulate that tradeoff, not just name the library, is the senior signal FIXD is actually screening for.

The workflow (copy this).

When you sit down to design (or discuss) a BLE connection lifecycle for a product like AppraisalPRO, work through it in this order:
Name every state the connection can be in, as nouns, not verbs, Idle, PermissionRequired, Scanning, Connecting, DiscoveringServices, Subscribed, Degraded, Reconnecting, Disconnected. Resist the urge to represent connection status as a boolean.
For each state, name every legal transition out of it, including the ones nobody wants to admit exist, like "connected peripheral silently stops responding" or "user denies the permission prompt."
Assign each transition a trigger and an owner, is it triggered by a native OS callback (peripheral disconnected), a timeout you set yourself (no advertisement heard in N seconds), or a user action (tapped "cancel")? Native owned events and app owned timeouts need to be visually distinct in the diagram, because they fail differently.
Decide what crosses the SDK boundary into JS, and in what shape. One shot actions (connect, disconnect) are promises. The live data stream and state machine transitions themselves are emitted events, because JS is a subscriber to native BLE reality, never its owner.
Write the permission denial paths as first class states, not error branches bolted on afterward, PermissionRequired should be a state a user can sit in indefinitely (Android: denied BLUETOOTH SCAN; iOS: denied Bluetooth entirely in Settings), with an explicit, honest UI for it.
Only after the state machine is on paper, decide backgrounding policy per platform, what UIBackgroundModes you actually need, whether you're opting into Core Bluetooth state restoration, and whether Android needs a foreground service for any sustained background scan/connect work.

Produce the artifact.

Write out, on paper or in a markdown file, a full connection lifecycle state machine for a single OBD II sensor session. Concretely, this week, on your own machine:
Draw (ASCII, or a mermaid block, doesn't matter) the state machine with at minimum these states, plus a PermissionDenied state reachable from PermissionCheck.
For every arrow, write one line naming the trigger (e.g.; ).
Explicitly separate an iOS lane and an Android lane on backgrounding: what UIBackgroundModes value(s) would you declare, would you opt into, and on Android, at what point (if any) does sustained scanning require a foreground service versus being fine as a background operation.
Explicitly write the two Android permission branches side by side: pre Android 12 (location coupled) and Android 12+ (BLUETOOTH SCAN/BLUETOOTH CONNECT with neverForLocation), and one sentence on how your code decides which branch to take.
Write one paragraph naming what lives behind the native SDK boundary (Swift/Kotlin, TurboModule surface) versus what JS is allowed to see, using L07's vocabulary.

You now have a document you could put in front of Eric Pate on day one and say "here's how I'd think about the connection lifecycle", built from first principles, not memorized from a tutorial.

Pitfalls.
Treating "connected" as a boolean. A GATT connection can exist at the OS level while your JS layer has stale or wrong beliefs about it, especially across a JS context reload. Model it as a state machine or you will chase ghost bugs.
Polling a notify characteristic like a REST endpoint. If you find yourself writing a setInterval that calls read on a characteristic that supports notify, stop, you've reinvented push notifications badly and you're draining the peripheral's battery and the radio channel for no reason.
Requesting Android location permission unconditionally in 2026. If your app never derives physical location from scan results, requesting ACCESS FINE LOCATION anyway (out of habit, or because a five year old tutorial said to) is both an unnecessary privacy overreach and a worse App Store/Play Store review posture. Use neverForLocation on Android 12+ and branch for older OS versions.
Assuming iOS state restoration means "my app never really dies." It resurrects your central manager's native state after an OS initiated kill under specific conditions. It does not survive a user force quit, and it does not mean your JS side application state comes back, you still have to reconcile.
Building the whole GATT layer in JS "for speed," then discovering backgrounding doesn't work. Because backgrounding permissions and lifecycle are native OS concepts, a pure JS BLE implementation (even one riding on a JS Bluetooth Web API polyfill) will hit a wall the first time the app needs to survive being backgrounded. This needs a native module from day one, not as a later "port to native" migration.
Silently swallowing partial failures. A connection that succeeds but whose service discovery step fails, or a subscription that silently stops delivering notifications, needs its own named state (Degraded above), don't let it masquerade as Subscribed just because the initial handshake worked.
Bluffing BLE experience Ben doesn't have. The honest move in an interview is not to imply Hera OnSite touched Bluetooth (it didn't), it's to show up with exactly this kind of from scratch state machine and reasoning, and say plainly that this is new terrain he's built real understanding of, not claimed history. See L10 for how to say this out loud without hedging it into mush.

Terms used.
GATT (Generic Attribute Profile), the data organization model BLE peripherals expose their functionality through: services containing characteristics.
Peripheral / Central, peripheral advertises and is connected to; central scans and connects. The phone is always the central for AppraisalPRO's use case.
Service, a UUID identified logical grouping of related characteristics on a peripheral.
Characteristic, a UUID identified individual data point on a peripheral, supporting some combination of read, write, and notify/indicate.
Notify / Indicate, the peripheral pushes updated characteristic values to a subscribed central, rather than the central polling.
Advertising, a peripheral periodically broadcasting its presence and basic identifying data before any connection exists.
Core Bluetooth, Apple's iOS/macOS framework for BLE central and peripheral roles.
State preservation and restoration, Core Bluetooth's mechanism (opt in via ) for the OS to remember and later resurrect a BLE session across an OS initiated app termination.
UIBackgroundModes, the Info.plist declaration of which background execution categories (e.g., ) an iOS app is entitled to use.
BLUETOOTH SCAN / BLUETOOTH CONNECT / BLUETOOTH ADVERTISE, the Android 12+ (API 31+) runtime permissions for Bluetooth operations, decoupled from location when declared with neverForLocation.
neverForLocation, a manifest flag on BLUETOOTH SCAN asserting the app never derives physical location from BLE scan results, exempting it from the location permission requirement.
Foreground service (Android), an Android mechanism for running sustained background work (potentially including BLE operations) with a persistent, user visible notification, required in some circumstances for background restricted operations.
react native ble plx, the long standing community React Native BLE library wrapping Core Bluetooth and Android BLE behind a shared JS API.

Going deeper.
L07, Owning the SDK: TurboModules and Codegen, the native module mechanics this lesson's SDK boundary is built on.
L09, Greenfield Architecture and Shipping in 2026, where this connection lifecycle design slots into a full app architecture doc.
L10, The Honest Narrative, how to talk about this rung's real limits (no shipped BLE history) without either hiding it or over apologizing for it.
React Native, full ladder, general RN fundamentals this lesson assumes.
Mobile Release and App Store, background mode entitlements and permission strings also matter at App Store/Play Store review time; see that guide for the shipping side.
Apple's Core Bluetooth background processing documentation and Android's official Bluetooth permissions page are both living documents, re check them close to the interview rather than trusting this lesson's snapshot of them.
Common misconception
"I'll just use and the permission stuff is basically handled for me." A BLE library can request the right permissions for you, but it cannot decide your product's permission policy, whether you can honestly claim neverForLocation, what your background mode entitlement should be, how you reconnect after a Degraded state, or what belongs behind your own SDK boundary versus what's generic. Those are architecture decisions a senior engineer owns; the library is plumbing underneath them.

Check yourself.

Why can't you just poll a BLE characteristic on an interval instead of subscribing to notify?

You technically can for read only characteristics, but for anything that supports notify, polling wastes battery and radio bandwidth reproducing a push mechanism the peripheral already offers for free, and it introduces latency between when a value actually changes and when your poll happens to catch it. Subscribe once; let the peripheral tell you.

What's the practical difference between the pre Android 12 and Android 12+ permission models for BLE scanning?

Before Android 12, BLE scanning was folded under location permissions (ACCESS COARSE LOCATION/ACCESS FINE LOCATION) because scan results could reveal physical position. Android 12 introduced dedicated BLUETOOTH SCAN/BLUETOOTH CONNECT runtime permissions; declaring BLUETOOTH SCAN with lets an app that genuinely doesn't use scan results for location skip requesting location permission entirely. A production app supporting both OS eras needs to branch its permission request flow by API level.

Does iOS Core Bluetooth state restoration mean your app effectively never gets killed while connected to a BLE peripheral?

No. It means that if the system kills your app for memory reasons while it holds live Core Bluetooth state, the system can relaunch the app in the background and call a restoration delegate method to resume that state, provided you opted in with a restoration identifier and declared in UIBackgroundModes. It does not survive a user force quitting the app, and your JS side application state still needs to be reconciled on restoration, the native connection object being alive again is not the same as your UI knowing what to do with it.

Why does GATT communication push BLE handling behind a native module boundary rather than living as plain JS?

Three reasons: the connection's real state lives in native OS objects that can outlive or be inconsistent with the JS context; backgrounding permissions and execution modes are declared and enforced natively, not in JS; and the notify mechanic is a native push stream that maps onto a native module event emitter, not a request/response call. JS should be a subscriber to a native owned BLE reality, not its owner.

TL;DR.

BLE is fundamentally an asynchronous, failure prone, native OS owned process, a peripheral shouting into a room you may or may not be listening to, followed by a connection whose real state lives outside your JS context. Model it as an explicit state machine (, with permission denial as a first class state), not a boolean. iOS gives you Core Bluetooth's background modes and opt in state preservation/restoration, bounded by real limits (no survival across a user force quit). Android's permission model for BLE genuinely changed shape, location coupled before Android 12, dedicated BLUETOOTH SCAN/BLUETOOTH CONNECT with a neverForLocation escape hatch from Android 12 onward, and a real app has to branch for both eras. Because the connection lifecycle, backgrounding rules, and the notify push stream are all native concerns, this belongs behind a native module SDK boundary (TurboModules calling into Swift and Kotlin), exactly the shape of the SDK FIXD wants owned. Ben has no shipped BLE production history, this lesson exists to build the real reasoning from scratch, not to manufacture a claim he can't back up.


Part 13. Greenfield Architecture And Shipping.

Greenfield Architecture and Shipping in 2026.
Rungs 1, 8 gave you the vocabulary. This rung makes you write the document a Senior React Native Engineer actually produces on day one of a greenfield app.

Tier: Expert Lesson handle: can write the opening architecture doc for a greenfield rn app plus sdk and defend every decision including the ones he would revisit

Intuition.

Picture the difference between renovating a kitchen and building a house on an empty lot. When you renovate, most of your decisions are already made for you, the plumbing is where it is, the load bearing walls are load bearing, you're negotiating with what exists. That's most React Native jobs: you join a five year old codebase and work within its architecture.

A greenfield app is the empty lot. Nobody has poured a foundation. And FIXD isn't asking you to build a house, they're asking you to build a house and a specialized workshop bolted to the side of it (the SDK, with native modules that talk to BLE scanning hardware), and they want the plans for both before the first stud goes up.

In 2018, the empty lot decision tree was short, Redux or nothing, CocoaPods, and pray. In 2026 the tree is wider but the terrain is more settled, several forks that used to be genuine forks (bridge vs. no bridge, Expo vs. "real" React Native) have closed into a single road. Your job on day one isn't to explore every path; it's to know which forks are closed, walk those without ceremony, and spend your real judgment on the ones still open, because a CTO reading your architecture doc is grading you on whether you know the difference.

What's actually happening.

The forks that are closed now (you don't get to relitigate these).

New Architecture is not a choice. In 2018 there was one architecture: the bridge. By 2024, React Native 0.76 made the New Architecture (Fabric + TurboModules + JSI, see L03) the default for new projects, with the legacy bridge still available as an opt out. That optionality drained away fast: RN 0.81 and Expo SDK 54 were the last releases offering a legacy interop layer for apps that hadn't migrated. RN 0.82 removed the old bridge outright, setting became a no op. By RN 0.85 (April 2026) the legacy bridge code was deleted from the codebase entirely, and RN 0.86 (June 2026) ships every new project fully bridgeless by default. Verify the exact current release against the React Native releases page before you quote a number in an interview, this lesson is accurate as of mid 2026, but the train keeps moving. The point that won't go stale: for a greenfield app started today, there is no "should we adopt the New Architecture" conversation. It's the only architecture. Your ADR doesn't debate it, it states it as a given and moves on, which is itself a signal you're current.

Flipper is dead, not deprecated but usable. You shipped Hera OnSite in the pre Flipper era (Flipper launched in 2019, right around when you left DWM), so this one may not even feel like a loss to you, but say it correctly anyway. Flipper was deprecated as React Native's default debugger starting with 0.73, dropped from the default templates in 0.74, and the repository itself was archived (read only) on September 26, 2025. It is not "the old option you can still reach for on a legacy app", for a New Architecture app there's nothing left to reach for. React Native DevTools is what replaced it, shipping as the default, zero config debugger starting with RN 0.76. It's built directly on the Chrome DevTools Protocol against the Hermes engine, you get the familiar Chrome DevTools panels (Sources, Network, Console) plus the React DevTools Elements/Profiler tabs, natively, with no separate app to install and no URL scheme to babysit. If you're debugging a New Architecture app in 2026 and someone suggests Flipper, that's the tell they haven't touched RN since before you did the gap closing work in this guide.

Expo vs. "bare" React Native is a solved false binary, see L05 for the full argument. The one sentence recap you need for this rung: Expo with prebuild (Continuous Native Generation) gives you Expo's tooling and module ecosystem and full native code access, because regenerates and from your config on demand, you're never locked out of a Podfile or a Kotlin file. For FIXD specifically: you're not choosing Expo or custom native BLE code, you're choosing Expo with custom native BLE code, config plugin wrapped so the native project stays reproducible instead of hand edited and drifting.

The forks that are genuinely still open (this is where your judgment lives).

1. Module authoring API. L07 already walked you through the TurboModule spec to Codegen to Swift/Kotlin pipeline and the newer alternatives competing for the same job (Nitro Modules and friends). On day one of the ADR, you pick one and say why, for an SDK you're going to version and hand to other teams, weigh compile time type safety and community maturity against raw ergonomics. This is a real decision with real tradeoffs, not a formality.

2. The SDK/app boundary. This is the part that didn't exist in your 2018 job at all, Hera OnSite was one app, full stop. AppraisalPRO is described as an app plus an SDK that other things consume (their own app today, potentially dealer integration surfaces tomorrow). That means you're not just deciding component structure, you're deciding a public API surface with a version number:
What ships in the SDK package vs. what stays app only? (Rule of thumb: the BLE connection lifecycle, the native scanning bridge, and the data model for a scan result belong in the SDK; screens, navigation, and business specific UI don't.)
How is the SDK versioned and consumed, a private npm package in a monorepo, or a fully separate published package with semver? For a company at FIXD's stage (single app team, 10 engineers), a monorepo workspace package is almost certainly right; a separately published package is the kind of premature abstraction that costs you a release coordination tax you don't need yet. Say that in the doc, naming the simpler choice and why you didn't over engineer it is a senior signal, not a hedge.
What's the contract for breaking changes to the native module surface, given that a native module change means an app can't just and go, it needs a native rebuild?

3. Monorepo shape. Given an app + an SDK + (per the posting) a Rails backend, the realistic options are a single monorepo with workspace tooling (Yarn/npm/pnpm workspaces, possibly Nx or Turborepo for task orchestration) holding the RN app and the SDK package, with Rails as its own repo consumed over the network, not folded into the same JS workspace. Don't invent a polyrepo for everything story or a monorepo for everything story without naming the tradeoff: monorepo buys you atomic commits across app+SDK and easy local linking during early development; it costs you CI complexity you'll want to solve early rather than let compound.

4. TypeScript strictness. In 2018 you didn't have this decision, Hera OnSite predates RN's official TypeScript template (that shipped in 2019) and predates Hooks entirely (see L02). On a 2026 greenfield app, in tsconfig.json from commit one is close to a non decision, the cost of retrofitting strict mode onto a codebase later is far higher than the small daily friction of writing it strict from the start, and it matters more here than usual because your Codegen specs for TurboModules are themselves TypeScript that generates the native glue (per L07), loose types there don't just risk a runtime bug, they risk generating the wrong native interface. Where real judgment remains: how aggressively you type the BLE layer's async/error states (Result types vs. thrown exceptions vs. discriminated unions), that's a genuine style decision worth a paragraph in the doc, not a settled default.

The debugging and shipping delta, from your 2018 toolkit to now.

You shipped Hera OnSite with Jenkins doing the CI heavy lifting and, per your resume, manual builds into IIS adjacent infrastructure, mobile app store shipping wasn't Jenkins's problem in the same way, it was Xcode/Archive and Android Studio's assembleRelease, done by hand, on someone's machine, when it was time to ship. That workflow still technically works in 2026, but nobody building a production RN app does it that way anymore, and a CTO will notice if you describe it as your plan.

The replacement is EAS Build and EAS Submit, Expo's cloud build and store submission service, which works on Expo managed and bare projects alike (this isn't an Expo lock in argument, it's infrastructure you can adopt regardless of how far into "custom native code" you go). EAS Build compiles your iOS and Android binaries in the cloud, handles your signing credentials for you if you want it to, and integrates directly with EAS Submit to push the resulting binary to App Store Connect and Google Play. The mental delta from Jenkins: you're not maintaining build agents or Xcode version compatibility on your own hardware anymore, that's the vendor's job, and the build pipeline itself becomes declarative config (eas.json build profiles) rather than a shell script someone wrote in 2018 and everyone's afraid to touch.

This lesson does not re teach store shipping mechanics, signing, staged rollout, App Store/Play review. That's owned end to end by Mobile Release & App Store and by React Native L09 (debugging, profiling, production observability) and L10 (build/release pipeline and app architecture ownership). Go there for the full mechanics. What belongs here is naming the delta from what you actually did in 2018, and one 2026 specific wrinkle worth knowing cold: over the air (OTA) JS updates. You didn't have this at DWM, CodePush existed but wasn't part of your world there. In 2026, the OTA landscape itself just went through a shakeup worth being able to speak to: Microsoft retired App Center and CodePush on March 31, 2025, and open sourced a standalone CodePush server before shutting the hosted service down. Teams that depended on CodePush had to move, the two live options now are EAS Update (Expo's own OTA service, working over, with real 2026 investment: Hermes bytecode diffing, staged rollouts, and one click republish/rollback) or third party CodePush compatible replacements. For a greenfield app in 2026, defaulting to EAS Update rather than resurrecting CodePush is the current knowledge answer, but this is exactly the kind of fact that will keep shifting, so treat "which OTA vendor" as a decision you verify fresh at build time, not one you memorize now.

Using AI coding tools honestly, on unfamiliar but fast moving ground.

FIXD's posting lists "comfortable using AI coding tools to work efficiently" as a real skill, and this whole guide is itself evidence you can do that well, but there's a specific failure mode worth naming explicitly, because it's the one this guide exists to prevent you from walking into blind. An LLM's training data has a cutoff, and React Native's New Architecture, its debugging tools, its OTA landscape, and its default library layer (see L06) have all changed multiple times since any given model's cutoff. Ask an AI coding assistant "what's the default RN debugger" and depending on its training cutoff you may get "Flipper", confidently, fluently, wrong. The senior move isn't avoiding AI tools; it's knowing which category of fact needs verification before it goes in a PR or comes out of your mouth in an interview: version numbers, API names, "current default" claims, and anything framed as "as of today." Verify those against the current docs (reactnative.dev, docs.expo.dev) the way this lesson's writer verified every number in it against a live web search rather than memory, the same discipline you'll use on the job when Claude Code or Copilot hands you a plausible looking useNativeModule call that doesn't exist. Treat a fluent AI answer about a fast moving ecosystem as a draft to verify, not a fact to ship.

The workflow (copy this).

When you sit down to write a real greenfield architecture doc, for FIXD, for this artifact, or for any future job, work it in this order:
State the closed forks first, tersely. New Architecture: yes, not a debate. Expo with prebuild: yes, with the native escape hatch named explicitly. React Native DevTools: the debugger, Flipper is not mentioned except to say why it isn't. This section should be short, three or four sentences, because closed forks don't earn a debate, and a reviewer skims this part fast to confirm you know it's closed.
Write one ADR per open fork, in the standard shape: Context becomes Decision becomes Consequences becomes Alternatives considered. Cover at minimum: module authoring API, SDK/app boundary and versioning, monorepo shape, TypeScript strictness policy.
Name the SDK contract explicitly. What's in the package. What's app only. What a "breaking change" means for a native module and how you'd communicate it to a consuming team.
Address the build/release pipeline as one paragraph, not a rewrite of L09/L10. Say EAS Build + EAS Submit, say which OTA approach and why, then point at the dedicated guides for the mechanics rather than reproducing them.
Add a half page "things I'd revisit" section. This is the tell that separates a real architect from someone reciting a template, name at least one decision you're least confident in and what evidence would change your mind.

Produce the artifact.

Write a real, short greenfield Architecture Decision Record set, 4 to 6 ADRs plus the closed forks preamble, for a hypothetical "AppraisalPRO style" app: a React Native app plus a versioned SDK with native modules bridging to BLE scanning hardware on iOS and Android, backed by a Rails API. Use the standard ADR format (Context / Decision / Consequences / Alternatives considered) for each. Minimum required ADRs:
ADR 000: Preamble naming the closed forks (New Architecture, Expo+prebuild, React Native DevTools) in three sentences total.
ADR 001: Native module authoring API (TurboModules via Codegen vs. an alternative you name from L07) and why.
ADR 002: SDK/app boundary, what ships in the package, what doesn't, and the versioning scheme.
ADR 003: Monorepo shape, what's in the JS workspace, what's out (Rails), and what tool orchestrates it.
ADR 004: TypeScript strictness policy, including how it interacts with your Codegen specs.
ADR 005: Build/release pipeline in one paragraph (EAS Build/Submit + your OTA choice), with an explicit pointer to Mobile Release & App Store instead of restating its content.
A closing "Decisions I'd revisit" section, 3, 5 sentences, naming your actual least confident call.

Save it somewhere you can pull up cold in an interview, this is the artifact you'd screen share if FIXD asked you to talk through how you'd start.

Pitfalls.
Relitigating a closed fork as if it were live. Spending your ADR's word count debating "should we use the New Architecture" in 2026 reads as dated, not thorough, it's the equivalent of a 2026 web candidate debating whether to use jQuery.
Citing a version number you didn't verify this week. This ecosystem's cadence means anything you memorized six months ago about "the default since 0.76" may have shifted again by the time you're in the interview. Verify before you assert, every time, the way this lesson's author had to.
Treating Expo and "real native work" as opposites in the doc. If you write anything implying Expo prevents custom BLE native modules, you've just told FIXD you haven't done the L05 reading, prebuild's entire point is that this tension no longer exists.
Skipping the "what I'd revisit" section. A doc with zero acknowledged uncertainty reads as either inexperienced or performing confidence rather than having it. Naming your real uncertainty is what makes the rest of the doc credible.
Over scoping the SDK boundary on day one. Publishing a fully separate, semver'd npm package before there's a second consumer is solving a problem FIXD doesn't have yet, a monorepo workspace package is the right sized answer at their stage, and saying so (with the "not yet" reasoning) is stronger than defaulting to the more "enterprise looking" answer.
Reproducing L09/L10's or the release guide's content instead of linking it. The architecture doc should show you know where the boundary of this document is, a bloated ADR that re teaches App Store review timelines is a doc that doesn't respect the reader's time.

Common misconception.
"A greenfield architecture doc is where you get to show off every decision you know how to make."

No, it's where you show which decisions are still decisions. In 2018 nearly everything was open (bridge vs. not wasn't even a question yet, but Redux vs not, class vs functional adjacent patterns, CocoaPods vs manual linking all were). In 2026, several of those forks have closed into defaults everyone in the industry has already converged on. A doc that spends equal weight on "we chose the New Architecture" and "we chose our SDK's versioning scheme" signals you can't tell settled infrastructure from a live tradeoff, and that distinction, not raw decision making, is what a CTO is actually screening for on day one.

Terms used.
ADR (Architecture Decision Record): A short, standard shaped document, Context, Decision, Consequences, Alternatives, capturing one architectural choice and the reasoning behind it, written so a future engineer (including future you) can understand why without re litigating it.
Continuous Native Generation (CNG): Expo's model where and are generated on demand from your Expo config via, rather than committed and hand maintained, covered fully in L05.
React Native DevTools: The Chrome DevTools Protocol based debugger that shipped as RN's default, zero config debugging experience starting with 0.76, replacing Flipper.
EAS Build / EAS Submit: Expo's cloud build and app store submission services; work on both Expo managed and bare RN projects, replacing local/Jenkins driven build and upload workflows.
EAS Update: Expo's OTA (over the air) JS update service, the live and actively developed successor to the now retired CodePush for shipping non native code fixes without an app store review cycle.
Codegen: The build time tool that reads your TurboModule TypeScript spec and generates the native glue code for Swift/Kotlin, covered in depth in L07.

Going deeper.
React Native releases, verify current version and New Architecture status before quoting a number.
React Native DevTools docs, the debugger's actual feature set.
Expo EAS Build docs and EAS Submit docs.
Expo EAS Update, current OTA update mechanics and rollback story.
React Native L09, Debugging, Profiling, and Production Observability and L10, Build/Release Pipeline and App Architecture Ownership, the full mechanics this lesson deliberately doesn't repeat.
Mobile Release & App Store guide, signing, staged rollout, store review, owned end to end there.

Check yourself.

Which fork is closed and which is still genuinely open: "New Architecture vs. legacy bridge" or "TurboModules via Codegen vs. an alternative authoring API"?

New Architecture vs. legacy bridge is closed, for a greenfield app in 2026 there's no legacy bridge to opt into anymore (removed outright by RN 0.85). Module authoring API is still open, Codegen based TurboModules and newer alternatives are both live options with real tradeoffs, and your ADR should pick one and defend it, not just assert "New Architecture" and stop.

What replaced Flipper, and when did it become the default?

React Native DevTools, built on the Chrome DevTools Protocol, targeting Hermes, zero config, became the default debugging experience starting with React Native 0.76. Flipper itself was deprecated as the default starting 0.73, dropped from templates in 0.74, and its GitHub repo was archived (read only) on September 26, 2025.

Why is a monorepo workspace package usually the right call for the AppraisalPRO SDK, rather than a separately published npm package, at FIXD's current stage?

A separately published, semver'd package buys you consumer isolation and formal versioning, but it costs a release coordination tax (publish, bump, re install across consumers) that only pays off once there's a second real consumer. At FIXD's size (one app team, SDK not yet consumed elsewhere), that's solving a problem they don't have yet; a monorepo workspace package gets the same code sharing benefit with far less process overhead, and can graduate to a published package later if a second consumer actually appears.

What happened to CodePush, and what's the 2026 default OTA answer for a greenfield RN app?

Microsoft retired App Center and the hosted CodePush service on March 31, 2025 (open sourcing a standalone CodePush server first). For a 2026 greenfield app, EAS Update is the actively developed default OTA path, but this fact should be re verified at build time rather than memorized, since the OTA vendor landscape is exactly the kind of thing that keeps shifting.

TL;DR.

The 2018 you never had to make most of these decisions, Hera OnSite was one app, on the bridge, shipped by hand. The 2026 version of "start a greenfield RN app" means: treat New Architecture, Expo with prebuild, and React Native DevTools as closed forks you state and move past, then spend your real architectural judgment on the open ones, module authoring API, the SDK/app boundary and its versioning, monorepo shape, and TypeScript strictness. Build and release through EAS Build/Submit rather than a hand rolled Jenkins pipeline (mechanics owned by the dedicated release guide, not repeated here), pick your OTA update path deliberately given CodePush's 2025 retirement, and use AI coding tools as fast drafting help you verify against current docs, not as a source of truth for a fact this fast moving. Write the ADR set. Know which decisions you'd revisit. That combination, current on the settled stuff, opinionated on the live stuff, honest about your uncertainty, is what "own the architecture" actually looks like on day one.


Part 14. The Honest Narrative.

The Honest Narrative, Speaking About a Seven Year Gap Without Inflating It.
Assemble everything this ladder taught you into the artifact that actually gets used in a room: the real Hera OnSite story, an unhedged statement of what you have not shipped, and a live reflex for architecting FIXD's SDK on the spot.

Tier: Expert Lesson handle: can tell the real hera onsite story state the gap unhedged and architect their sdk live without a single inflated claim

Intuition.

Picture a pilot who flew forty hours seven years ago, in a plane with steam gauges, no glass cockpit, no autopilot, no synthetic vision. Then they stopped flying. Not because anything went wrong; life just took them somewhere else for a while. Now they're back at the airfield, applying to fly a modern aircraft with a full glass cockpit, and the interviewer flying the panel across from them wants to know: can this person handle the plane we actually have?

There are three ways this conversation can go. The bad way: the pilot talks like the last seven years didn't happen, describes the steam gauge panel as if it's still current, and gets caught the moment the interviewer asks about a system that didn't exist in 2019. The worse way: the pilot panics about the gap and tries to paper over it, drops jargon about glass cockpits they read about last week but have never actually touched, and gets caught even faster, because a real pilot's follow up questions expose secondhand knowledge in about one exchange. The good way, the only way that actually works, is the pilot who says, plainly, before being asked: "My hours are real, but they're old, and they're on a different panel than the one in front of you. Here's exactly what I flew, here's what changed since, and here's how I'd approach the new panel." That pilot is instantly more trustworthy than either of the other two, not because the gap disappeared, but because naming it precisely is the only thing that proves they understand where the line actually is.

You are that pilot. Hera OnSite was real, you designed and built it, you own that. It flew on the 2018 bridge, with class components, before Hooks were stable, years before Fabric or TurboModules or Hermes existed as anything but research notes at Facebook. You have not shipped React Native to production since June 2019. FIXD wants five plus years of production RN; you have about a year and a half, seven years stale. Rungs 1 through 9 of this ladder existed to make sure that when you say "here's what changed and here's how I'd approach the new panel," it's not secondhand, you've actually sat with JSI, actually written a TurboModule spec, actually thought through a BLE reconnection state machine. This rung is where all of that gets assembled into the three things you'll actually say out loud: the real story, the honest boundary, and the live reflex that proves the boundary doesn't mean you're guessing.

What's actually happening.

Three distinct moves live in this rung, and, same as the security assessment capstone this format is modeled on, they use the same raw material but require different discipline.

Move one: telling Hera OnSite as an owned decision, not a résumé bullet. "I built a React Native app for contractors" is a claim. It's true, but it's flat, it invites no follow up because it gives the listener nothing to grab onto. The agency spine version ("I saw becomes I chose becomes I did becomes the team executed becomes I owned the outcome") forces you to locate the actual decision inside the work: DWM needed contractors in the field to log job progress and generate billing without going back to an office desktop, that's what you saw. You chose to build it as a dedicated mobile app rather than a mobile responsive web page contractors would hit from a phone browser, because Ben: confirm the real reasoning, offline capability at a job site with unreliable signal, native camera/GPS access, or something else. You did the architecture, the UI, and the React Native implementation, integrating against backend systems you also maintained. Since you were one of two engineers on all of DWM's B2B work, "the team executed" is honestly closer to "I executed, with the other engineer covering different surface area", say it that way rather than implying a team you didn't have. You owned the outcome, whatever that outcome concretely was, which is one of the specific gaps below you need to fill in before this story is interview ready.

Move two: the unhedged boundary. This is the single hardest paragraph in the whole ladder to write correctly, because every instinct in your body will try to append a rescue clause to it. "I haven't shipped React Native since 2019, but I've been doing deep TypeScript work the whole time so it's basically the same" is not honesty, it's honesty wearing a disguise, and a competent interviewer hears the "but" coming a mile away and discounts everything before it. The rail here is absolute: state the boundary, stop, and trust the next paragraph, the strengths, to do its own work without leaning on the boundary paragraph for support. Say plainly: you have not shipped a production React Native app since June 2019. You have never shipped Fabric, TurboModules, or Codegen in production, everything you know about the New Architecture is from deliberate study (this ladder), not from shipping it. You do not have five years of production RN against FIXD's stated bar; you have roughly a year and a half, and it's seven years old. That's it. No "but." The sentence that follows this paragraph, in a real conversation, is a different sentence, said with a different breath.

Move three: the live reflex. This is where the ladder pays off in real time, in the room, on FIXD's actual system, not a rehearsed monologue but a short silent checklist you run the instant Eric Pate or another interviewer starts describing the AppraisalPRO SDK. Rung 7 taught you how a TurboModule's typed contract crosses the JS/native boundary through Codegen generated glue. Rung 8 taught you how BLE connection state has to survive permissions prompts, backgrounding, and a scanner that drops out mid scan. When someone describes "our SDK bridges to iOS and Android scanning code," you should be silently asking: where does the scanner's connection state live when the JS thread isn't looking, does native code own the BLE session across app backgrounding, or does JS? What crosses the boundary on every scan, a full DTC payload each time, or a lightweight event that JS then pulls detail for, and how often does that call happen, because BLE throughput is not free? What does the type contract actually promise, is a failed OBD read a typed error the JS layer can branch on, or does it come back as an untyped null the app has to defensively check everywhere? You don't recite these. You improvise them, live, off the actual thing they describe, because you've built the muscle on invented systems across eight rungs, and a real system is just one more input to the same muscle.

The thing tying all three moves together is the same insight the security assessment lesson names directly: an unprobed gap reads as hiding, and a named gap makes everything on the other side of the line credible. If you let FIXD discover on their own that your RN experience ends in 2019, it reads as concealment even if you never lied, silence about a gap that size, in a five plus year bar role, is itself a kind of claim. If you say it first, cleanly, the conversation changes shape entirely: now everything you say about JSI, about TurboModules, about BLE lifecycle, lands as "this person did real homework and knows exactly what they don't have live experience with" rather than "this person is hoping I don't ask a hard question."

The workflow (copy this).

Step 1, Pull the real facts, not your memory of them. Re read the DWM/Hera OnSite entries directly: Software Engineer, DWM Comprehensive Facility Solutions, Albany NY, Feb 2018, June 2019; one of two engineers responsible for all B2B projects company wide, architecture/design/system reliability; Hera OnSite, a React Native app that tracks and bills jobs for field contractors; the rest of DWM's stack was React, C.NET, ASP.NET MVC, SQL Server, Jenkins, IIS, Twilio. The existing draft in S11 of the story bank already has this half built with placeholders, use it as your source, don't re derive from memory, because memory is exactly where inflation creeps in.

Step 2, Name the actual decision, not the actual feature. "I built Hera OnSite" is a feature statement. The decision underneath it is something like "I chose to build a dedicated native mobile app instead of a mobile web page, because Ben: confirm, offline job site capability? native device access? something else." Find your one real, specific, defensible decision the same way Rung 4 of the security ladder tells you to: not the biggest sounding claim, the most owned one, the one you can explain by naming the alternative you rejected and why.

Step 3, Write the STAR/agency spine story in first person, spoken register. Situation: what DWM needed and why. Task: what you had to decide. Action: what you built and, critically, what you didn't choose to build instead. Result: what's actually true now, including if the honest result is "I don't know how many contractors ended up using it day to day" rather than a triumphant number you don't actually have.

Step 4, Write the unhedged boundary paragraph and read it out loud with no rescue clause. Draft it once with a "but" in it. Cross the "but" out. Read the two versions side by side, the second one should feel uncomfortably plain. That discomfort is the tell that it's working.

Step 5, Write the bridge back to strength paragraph as its own separate unit. This is not a continuation of the boundary paragraph, it stands on its own, after a pause, and it should lean only on things that are true right now: deep current TypeScript and React fluency; Swift+SwiftUI and Kotlin+Compose, meaning you can read and reason about both native platforms FIXD's SDK bridges to, which most RN only candidates cannot do; end to end ownership of production systems as one of two engineers, meaning you're used to owning architecture with no safety net; comfortable, current use of AI coding tools to work efficiently, which is a stated FIXD requirement you can speak to honestly and specifically.

Step 6, Build the three question live reflex and rehearse it on a system you did NOT design. Don't write a canned paragraph about AppraisalPRO's SDK, you don't actually know its internals yet. Write the three questions (state ownership across the JS/native boundary, what crosses that boundary and how often, what the type contract promises on failure) and practice running them cold on some other BLE adjacent or hardware adjacent product you can think of, until it's a reflex and not a script.

Step 7, Rehearse the whole thing out loud, once, start to finish, and time it. The STAR story should run under two minutes unprompted. The boundary paragraph should run under thirty seconds and should not speed up nervously at the end, nervous speed up at the end of an honesty statement is the audible version of the hedge you already cut in Step 4.

Produce the artifact.

Two files, same convention as the security assessment capstone this rung is modeled on, a story you can say and a checklist you can run live.

interview narrative hera onsite.md

live reflex drill.md, a short standing checklist, kept separate so it can be rehearsed on its own against systems you didn't design:

Pitfalls.

Letting "I owned the outcome" imply App Store distribution you can't confirm. If Hera OnSite was internal/enterprise distribution rather than a public App Store or Play Store listing, that is a materially different claim from what FIXD's "experience shipping to the App Store and Google Play" bullet is asking for. Do not let the sentence blur the two. Confirm the real distribution channel before this story goes anywhere near an interview.

Turning "I read the Fabric and TurboModule docs closely" into "I've worked with Fabric." You did real, disciplined study across Rungs 3, 4, and 7, that's genuinely worth something, and it's genuinely different from production experience. Keep the verb honest: "I've studied," "I understand," "I could implement," never "I've shipped" or "I've worked with" for anything after June 2019.

Writing the boundary paragraph and then softening it live under pressure. The paragraph on the page can be perfectly unhedged and still get a "but I do have." tacked onto the end verbally, in the room, because the silence after an honest boundary statement feels unbearable. Rehearse sitting in that silence. It is doing work. Let the interviewer ask the next question instead of racing to answer one they haven't asked.

Treating the live reflex as three questions to recite verbatim. If you deliver the exact three sentences above regardless of what FIXD actually describes, it reads as rehearsed the moment their system doesn't quite match the wording. The questions are a checklist for your own thinking, not a script for your mouth, let the actual phrasing come out different every time you run it.

Picking the "team executed" framing when there was no team. DWM was two engineers. If Hera OnSite was entirely yours with the second engineer covering unrelated surface area, say exactly that. Implying a mobile team that didn't exist is a small inflation that a single follow up question ("who else worked on it?") exposes instantly.

Fabricating usage numbers because "a lot of contractors used it" sounds better than "I don't actually know." If you don't remember or never tracked how many contractors used the app, the honest result is "I don't have a number, my visibility ended at shipping the app and the backend integration." That's a complete, credible sentence. An invented number is a landmine you're planting under your own feet for the follow up question.

Overcorrecting the boundary into false modesty about what you DO know now. Naming the gap honestly does not mean underselling nine rungs of real, current, deliberate study. You have not shipped the New Architecture, say that plainly. You also genuinely understand it at a level most people who haven't touched RN in years do not, say that plainly too, backed by the specific artifacts you built in Rungs 3 through 9.

Terms used.

Agency spine, the narrative structure this ladder's story bank uses: I saw (the situation) becomes I chose (the decision, first person) becomes I did (my execution) becomes the team executed (execution honestly attributed, singular if it was singular) becomes I owned the outcome (what's actually true now, stated plainly).

Unhedged boundary statement, a plain declaration of what you have not done, with no "but" or "however" rescue clause appended. The credibility comes from the statement standing alone.

Live reflex, a short, memorized checklist of questions, not a memorized answer, that you run against whatever a real system turns out to be, improvised in the room rather than recited.

Confirm placeholder, marking a fact this guide does not know and will not invent. A placeholder left in a rehearsal draft is an instruction to go find the real answer, not to fill it with something plausible.

Common misconception.
"If I name the gap first, I'm just handing the interviewer a reason to reject me, better to let my strong current skills speak for themselves and hope the RN recency question doesn't come up."

The opposite is true, and it's the whole reason this rung exists. A five plus year bar on a job posting is a stated filter, not a guaranteed hard stop, companies interview candidates who don't perfectly match the posted bar all the time, especially when other signals (architecture ownership, both native platforms, deliberate recent study of exactly the tech they use) are strong. What actually disqualifies a candidate in the room is not the gap, it's the discovery of a gap they tried to hide, because that reads as a character signal about everything else they said. Naming it first converts a landmine into a demonstration of judgment.

Check yourself.

Say the STAR/agency spine version of the Hera OnSite story out loud, unscripted, in under two minutes. Where did you slow down or reach for a placeholder you haven't actually filled in?

If you slowed down anywhere, that's the sentence that needs a real fact behind it before this goes near an interview, go find it (memory, old code if you still have it, a former DWM colleague) rather than smoothing over it with vaguer language.

Say the "what I have not shipped" paragraph out loud. Did your voice speed up, or did you add anything after the last sentence before pausing?

Speeding up or adding an unplanned coda is the nervous system version of a hedge. Practice sitting in the silence that follows the paragraph, let the interviewer ask the next question.

Pick a hardware adjacent app you didn't design (a smart lock app, a fitness tracker) and run the three question live reflex on it from observed behavior alone. Did all three questions apply cleanly, or did you have to force one?

If a question didn't fit, that's fine, the reflex is meant to adapt, not to apply identically everywhere. What matters is whether you could ask a sharper, more specific version of it about that particular system, live.

TL;DR.

Tell the real Hera OnSite story using the agency spine, grounded only in verified DWM facts, with every unknown honestly marked as a placeholder rather than invented. State the boundary, no production React Native since June 2019, no Fabric/TurboModules/Codegen shipped, roughly a year and a half against a five plus year bar, flatly, with no rescue clause. Bridge back to genuine current strength: deep TypeScript/React, both native platforms via Swift and Kotlin, real end to end ownership, current AI tooling fluency. Then run the live three question reflex, native state ownership, what crosses the boundary and how often, what the type contract promises on failure, as improvisation on whatever FIXD actually describes, not as a script. The named gap is what makes everything else credible.

Cross links: Interview Stories (S10 and S11 hold the source DWM/Hera OnSite material this rung builds on) Interview Tact (hedging vs. conviction, hard truths about yourself, real time tact under pressure all apply directly to delivering this narrative) Rubric


Part 15. Dictionary.

React Native Catch Up, From the 2018 Bridge to the 2026 New Architecture, DICTIONARY.
Every term Ben needs, defined in plain English, with a status marker so he never says a dead 2018 era term out
loud in an interview. When a term was replaced, the entry says explicitly what replaced it and roughly when.

How to read the markers:
Legacy, 2018 era, this is what Hera OnSite used. Real, historically accurate, but dead now. Fine to
reference as "that's what I shipped with in 2018," never fine to imply it's current.
Current, this is what a 2026 greenfield app uses today. Say this out loud.
Legacy becomes Current, a direct replacement pair. The entry names both halves and roughly when the handoff
happened, so Ben can hear either term and instantly know which era it belongs to.

Full spine: L01 L02
L03 L04
L05 L06
L07
L08
L09 L10

Group 1, The Architecture (bridge becomes JSI/Fabric/TurboModules).

Bridge, Legacy becomes Current: replaced by JSI, default cutover RN 0.76 (Oct 2024), old code fully deleted RN
0.85 (Apr 2026), The original React Native communication layer. JS and native (Java/Kotlin, Obj C/Swift) ran
in separate worlds and could never call each other directly; every call, a button tap, a native module method, a
UI update, was serialized to JSON, queued, and sent across an asynchronous "bridge" to the other side, then
deserialized. This is what Hera OnSite ran on in 2018 19. It caused real, felt lag: a noticeable delay between a
gesture and the native response, because everything paid a serialization tax. You'd have said "the bridge" in
2018; today the bridge doesn't exist in the codebase at all, RN 0.85 (April 2026) deleted it, so there's no
fallback, no compatibility shim, nothing to opt back into.

Bridgeless mode, Current, The end state where the app never instantiates the old bridge at all, not
even for legacy interop. As of RN 0.86 (June 2026), every new project starts fully bridgeless by default. It's the
practical proof that JSI's synchronous native calls have fully replaced the bridge's async message passing.

JSI (JavaScript Interface), Current, introduced 2021, became the default foundation with RN 0.76, A C++ layer that lets the JavaScript engine (Hermes) hold direct references to native C++/Java/Swift objects and
call their methods synchronously, in process, no serialization, no queue, no async round trip. JSI is the thing
that killed the bridge: everything else (Fabric, TurboModules) is built on top of it. Think of the bridge as
mailing letters between two buildings, and JSI as knocking down the wall between them.

Fabric, Current, default with RN 0.76, The new UI renderer, a from scratch rewrite of how React
Native turns your component tree into actual native views. It implements React's reconciler natively in C++ so
layout and rendering can happen synchronously and support concurrent rendering (the same model modern React uses
on the web). It replaced the old, bridge dependent UIManager rendering pipeline. You'd have said "the UI thread
was blocked by the bridge" in 2018; today you'd say "Fabric renders synchronously via JSI."

TurboModules, Legacy becomes Current: replaces NativeModules, default with RN 0.76, The new system for
writing native modules (the pieces of native code your JS calls into, camera access, Bluetooth, etc.). Unlike the
old NativeModules system, which eagerly loaded every registered native module at app startup (a real cost as an
app's native surface grew), TurboModules load lazily, only the first time JS actually calls into them, which
directly improves startup time. They're also strongly typed via Codegen instead of hand written bridging glue.
This is the mechanism the FIXD job means when it says "native modules that bridge to our iOS and Android scanning
code."

Codegen, Current, A build time tool that reads TypeScript (or Flow) type definitions for your native
module's interface and auto generates the native language glue code (C++/Java/Obj C boilerplate) needed to wire a
TurboModule or Fabric component together. It replaces hand written, error prone bridging boilerplate with
generated, type checked code, you write one TS interface, Codegen produces matching native scaffolding on both
platforms.

Interop layer, Legacy, now fully removed as of RN 0.85 (April 2026), A temporary compatibility shim
that let old style NativeModules and non Fabric UI components keep working during the multi year New Architecture
migration, even after Fabric/TurboModules became the default. It existed specifically so the ecosystem's huge
backlog of third party libraries had time to migrate. As of RN 0.85, this shim is gone entirely, a library that
hasn't migrated to the New Architecture simply does not run.

Shadow tree, Current, Fabric concept, Fabric's internal, off main thread representation of your UI
layout tree, computed by Yoga, that gets diffed and committed to the real native view hierarchy. It's the
mechanism that lets layout calculation happen on a background thread without blocking the UI.

Yoga, Current, existed since 2016 but its role changed, Meta's cross platform C++ layout engine that
implements Flexbox for React Native (and other frameworks). It computes where every box goes given your
props. It predates the New Architecture but is now invoked from within Fabric's shadow tree
computation rather than across the bridge.

Strict TypeScript API, Current, RN 0.86, June 2026, RN's newest core API surface where types are
generated directly from source via Codegen rather than hand maintained files, eliminating drift between
the actual native implementation and its TypeScript types.

Group 2, The JS Engine and Debugging.

Hermes, Current, became the default engine with RN 0.70, 2022, Meta's own JavaScript engine, built
specifically for React Native, replacing JavaScriptCore as the default. Its headline feature is bytecode
precompilation: JS source is compiled to bytecode at build time instead of parsed and JIT compiled on the device at
launch, which measurably improves cold start Time to Interactive, especially on lower end Android hardware.

Hermes V1, Current terminology, RN 0.76+, A later iteration of Hermes tuned specifically for the New
Architecture's bridgeless, JSI driven execution model.

Hades GC, Current, Hermes's garbage collector, designed to do most of its work concurrently on a
background thread so garbage collection pauses don't cause dropped frames or visible jank on the JS thread.

JavaScriptCore (JSC), Legacy, 2018 era default, replaced as RN's default by Hermes starting RN 0.70, Apple's JS engine (also used in Safari), which was React Native's original default engine on both platforms. It
JIT compiles JS at runtime rather than shipping precompiled bytecode, which is part of why Hermes overtook it for
mobile specific startup performance. This is what Hera OnSite ran on. You'd have said "JSC" in 2018; today the
default is Hermes.

Bytecode precompilation, Current, a Hermes feature, Compiling JavaScript into a lower level bytecode
format as part of the build step, so the device only has to load and execute bytecode at launch instead of
parsing and compiling raw JS source. This is Hermes's main lever on startup time.

Time to Interactive (TTI), Current, a metric, framing shifted, How long from process start until the
app is actually usable (JS bundle loaded, first meaningful screen rendered, touch handlers live). In the 2018
bridge era this was reasoned about mostly in terms of bridge/JSON overhead; today it's reasoned about in terms of
Hermes bytecode load time, bridgeless startup, and Fabric's initial render.

Metro, Current, existed since 2016, role largely unchanged, React Native's JavaScript bundler and
dev server. Still the default bundler; the term itself didn't change, but its plugin surface (Expo's Metro config,
tree shaking support) evolved alongside the rest of the toolchain.

React Native DevTools, Current, first stable in RN 0.76, The built in debugger that replaced Flipper.
It connects Chrome or Edge DevTools directly to the Hermes engine inside the running app (opened by pressing j
in the Metro terminal), no separate app to install, no plugin ecosystem to maintain. Gives you the familiar
Elements/Console/Network/Sources panels against your actual RN app.

Flipper, Legacy, 2018 ish era tool, deprecated starting RN 0.73 ( 2023), removed from new templates RN
0.74, effectively dead by 2026, Meta's standalone desktop debugging app for React Native (and native
Android/iOS) that gave you a plugin based inspector for network calls, layout, logs, and native module calls. It
required its own install and suffered chronic reliability problems. You'd have said "open Flipper" in 2018 2020;
today you'd say "open React Native DevTools."

Chrome DevTools Protocol, Current, The underlying protocol Chrome/Edge use to talk to a debuggable
JS runtime; React Native DevTools uses it to attach directly to Hermes, which is what makes the "just press j, no
install" experience possible.

Group 3, The Component Layer (class components becomes hooks/TS).

Hooks, Legacy becomes Current: introduced React 16.8, March 2019, literally three months after Hera OnSite
shipped, Functions (useState, useEffect, etc.) that let function components hold state and side effects
without ever writing a class. This is the single biggest mental model shift Ben missed by timing alone, see
L02 for the full rewrite exercise.

useEffect, Current, The hook for side effects (subscriptions, timers, native event listeners,
fetching) tied to a function component's render/dependency cycle, replacing the trio of componentDidMount /
componentDidUpdate / componentWillUnmount.

useMemo / useCallback, Current, Hooks that memoize a computed value (useMemo) or a function
reference (useCallback) across renders so children wrapped in React.memo don't re render unnecessarily. There
was no function component equivalent of this before hooks, class components leaned on shouldComponentUpdate or
PureComponent instead.

Custom hooks, Current, Your own function, named useSomething, that composes built in hooks to share
stateful logic between components. Replaced the two older sharing patterns below.

Higher Order Component (HOC), Legacy, 2018 era pattern, still occasionally seen but displaced by custom
hooks, A function that takes a component and returns a new, wrapped component with extra props/behavior
injected. Was the standard way to share logic across components before hooks
existed. You'd have written a HOC in 2018 to share, say, authentication state; today you'd write a custom hook.

Render props, Legacy, 2018 era pattern, displaced by custom hooks, A pattern where a component takes
a function as a prop (often named children or render) and calls it to determine what to render, as a way of
sharing stateful logic without a HOC's wrapper component overhead. Also displaced by custom hooks.

PropTypes, Legacy becomes Current: replaced by TypeScript, A runtime prop validation library
used to catch wrong typed props during development, since 2018 era RN projects
were typically plain JavaScript. Modern greenfield RN apps use TypeScript instead, which catches the same class of
error at compile time (and far more) instead of at runtime.

Class component lifecycle, Legacy, 2018 era, displaced by hooks, The named lifecycle methods
(componentDidMount, componentDidUpdate, componentWillUnmount, shouldComponentUpdate) that class components
used to hook into mount/update/unmount. This is exactly what Hera OnSite's components were built with. Today's
function components use useEffect and friends to cover the same moments.

Group 4, Toolchain and Greenfield (bare RN vs. Expo).

Expo Go, Current, but scoped down over time, A pre built, generic sandbox app you install from the
App Store/Play Store that can load and run pure JS Expo projects instantly, no native build required. Great for
quick prototyping; cannot run a project with any custom native code (like a BLE SDK), because it ships a fixed
native binary you don't control.

Development build, Current, A custom version of the "Expo Go" style dev client, built specifically
for your project, that includes your project's actual native modules (e.g., custom BLE code). This is what a
real Expo based app with native code uses instead of Expo Go once it needs anything beyond the generic sandbox.

Prebuild / Continuous Native Generation (CNG), Current, Expo's model where the and
native project folders are treated as generated build artifacts, not hand edited source, (re)generates them from your app.json/app.config plus config plugins. This is the mechanism that replaced the
old all or nothing "eject" decision (see below), you get native customization without permanently forking the
native folders.

Config plugin, Current, A small JS function that, at prebuild time, programmatically modifies the
generated native project (adds an entitlement, edits an Info.plist key, injects a Gradle dependency) so custom
native behavior survives being regenerated. This is how modern Expo projects add native capabilities without
manually hand editing native files that CNG would otherwise overwrite.

Inline native modules, Current, an Expo Modules API term, Writing a small piece of native module code
directly inside an Expo project (versus publishing it as a separate package), using the Expo Modules API's
simplified authoring pattern.

Ejecting (obsolete), Legacy, 2018 19 era Expo term, made obsolete by prebuild/CNG, The old, one way
Expo escape hatch: running converted a managed Expo project into a bare RN project by generating
/ folders that you then owned and hand maintained forever, there was no going back, and you lost
Expo's managed workflow benefits. Prebuild replaced this with a repeatable, reversible regeneration process. You'd
have said "we ejected" in 2018 19; today you'd say "we ran prebuild" or simply "we use a development build."

EAS Build, Current, Expo Application Services' cloud build system: it produces signed iOS/Android
binaries (including ones with custom native code) without you needing a local Xcode/Android Studio toolchain or a
Mac for iOS builds. Recent EAS Build also supports build caching that can cut rebuild time substantially.

EAS Submit, Current, The EAS command that uploads a built binary directly to App Store Connect / Google
Play, automating what used to be a manual Xcode/Play Console upload step.

EAS Update, Current, Expo's over the air update service: ships JS and asset only changes directly to
installed apps between store releases, without a new store review cycle. Cannot ship native code changes, those
still require a full build/submit/review cycle. See
mobile release and app store for the full OTA and store review
picture.

Expo Router, Current, Expo's file based routing system (folder structure = navigation structure,
Next.js style) for universal (iOS/Android/web) navigation. As of Expo SDK 56 (May 2026), Expo Router moved to its
own native navigation implementation and dropped its dependency on React Navigation.

Expo Modules API, Current, Expo's own, higher level authoring API for native modules, built on top of
JSI/TurboModules but with less boilerplate than hand rolled Codegen + native glue. One of several competing ways to
author a native module in 2026, alongside raw TurboModules and Nitro Modules (see below), L07 covers the tradeoffs Ben needs to be able to
defend.

Expo UI, Current, production ready as of Expo SDK 56, May 2026, Expo's library of native SwiftUI/
Jetpack Compose backed UI components exposed to React Native, for teams that want truly native rendered UI pieces
rather than JS rendered via Fabric views.

Group 5, Navigation, Animation, Lists, and State.

React Navigation, Current, v7 stable as of 2026, v8 in early development, The long standing,
most widely used navigation library for React Native (stack/tab/drawer navigators). Still current and still the
default outside of Expo Router only projects; Expo Router itself moved off it as an internal dependency in SDK 56,
but React Navigation remains a live, independently used library.

Nitro Modules, Current, an alternative to TurboModules, by Margelo, A third party native module
authoring framework built directly on JSI (bypassing Codegen's more general but slower path) that statically
generates C++/Swift/Kotlin bindings from a TypeScript interface via a tool called "Nitrogen." Benchmarked
significantly faster than both Expo Modules and TurboModules for performance critical native code. Worth knowing
by name for a role like FIXD's, where the SDK's native bridging performance matters, it's a real competing choice
to plain TurboModules, not just Expo's abstraction.

RCT EXPORT METHOD, Legacy, 2018 era Obj C macro for exposing a native method to the old bridge, The
macro used to mark an Objective C method as callable from JS across the old bridge. Still exists in
interop era codebases but is not how you expose methods in a Fabric/TurboModule authored native module today,
where Codegen generates the equivalent typed glue from your TS spec.

Bridging header, Current, but scoped differently, The Objective C header (YourProject Bridging
Header.h) that lets Swift code in an iOS project see Objective C APIs (and vice versa). Still a real iOS/Swift
concept, unrelated to the "bridge" that JSI replaced, same word, different meaning, worth not conflating in an
interview.

NativeEventEmitter, Current, The RN API a native module uses to emit events (e.g., "device connected,"
"characteristic changed") up to JS listeners. Still current in the New Architecture, though TurboModules can also
expose typed event emitters via Codegen.

Reanimated, Current, major version 4, requires the New Architecture, The dominant animation library
for React Native. Reanimated 4 runs animation logic on the UI thread via worklets so it isn't blocked by JS thread
work, and it now requires the New Architecture (no legacy bridge fallback).

Worklet, Current, A small JS function marked to run on a separate thread (typically the UI thread)
instead of the main JS thread, so animations and gesture handling stay smooth even if the JS thread is busy. This
is Reanimated's core primitive.

react native worklets, Current, actively developed through mid 2026, The standalone package that now
provides the worklet runtime Reanimated depends on; recent releases add experimental Hermes bytecode worklets and
a stabilized "Bundle Mode" as the recommended way to author worklets.

Gesture Handler, Current, the companion library that provides native
driven (not JS thread) gesture recognition (pan, pinch, tap, swipe), commonly paired with Reanimated for
gesture driven animations.

FlashList, Current, v2 requires the New Architecture, Shopify's high performance list component, a
drop in ish replacement for FlatList that recycles views instead of mounting/unmounting them, giving large lists a
big performance win. FlashList v2 is a ground up rewrite that auto sizes items and only runs on the New
Architecture.

FlatList, Current, still the RN core default, React Native's built in virtualized list component. Not
legacy, still fine and still current for lists under a few hundred items, but for large/complex lists FlashList
is the 2026 recommendation.

TanStack Query, Current, the modern default for server state, (Formerly React Query.) A library for
fetching, caching, and syncing server data, handling loading/error/refetch/cache invalidation concerns that used
to be hand rolled with useEffect + manual state, or stuffed into Redux.

Redux Thunk / Saga, Legacy, 2018 era default for async state, mostly displaced, The standard 2018 era
approach to handling async logic (API calls) inside Redux, via middleware (Thunk = plain async functions
dispatched as actions; Saga = generator function based side effect management). Displaced for most server state
use cases by TanStack Query, and for general client state by lighter tools like Zustand.

Zustand, Current, a common lightweight state default, A minimal, hook based global state library that
displaced a lot of Redux boilerplate for pure client side (non server) state, without Redux's action/reducer/
middleware ceremony.

Motion (formerly Framer Motion), Legacy becomes Current: renamed mid 2025, A popular animation library;
Framer Motion became an independent project and was renamed Motion in 2025, with the package renamed from
to motion and imports moving to. Primarily a web/React library, worth knowing the
naming history so Ben doesn't say the old name in an interview, but Reanimated (not Motion) is the RN native
animation default.

Group 6, Bluetooth Low Energy (BLE) and OBD II, core to the FIXD role.

BLE (Bluetooth Low Energy), Current, the wire protocol FIXD's OBD II scanner almost certainly uses, A low power Bluetooth variant designed for small, battery constrained peripherals (sensors, wearables, and, in
FIXD's case, a car plugged OBD II scanner) that send small amounts of data intermittently rather than streaming
continuously like classic Bluetooth (e.g. audio).

GATT (Generic Attribute Profile), Current, The standard structure BLE devices use to organize the
data they expose: a hierarchy of Services (a functional grouping) containing Characteristics (individual readable/
writable/notifiable data points). This is the vocabulary you'd use to describe how you'd read scan data off an
OBD II BLE peripheral.

Peripheral / Central, Current, BLE's two roles: the Peripheral advertises itself and holds data (the
OBD II dongle); the Central scans for and connects to peripherals (the phone running the RN app). Standard
terminology on both iOS (Core Bluetooth) and Android.

Characteristic, Current, A single named data value within a GATT Service, e.g., one characteristic
might hold the current diagnostic trouble code, another the connection status.

Notify (subscription), Current, A BLE mode where the Central subscribes to a Characteristic and the
Peripheral proactively pushes updates when the value changes, rather than the Central having to repeatedly poll by
reading. This is the typical pattern for a live sensor feed.

Core Bluetooth, Current, iOS specific, Apple's native BLE framework on iOS; a native module bridging
BLE on iOS ultimately wraps Core Bluetooth APIs in Swift/Obj C.

State restoration, Current, iOS specific BLE concept, Core Bluetooth's mechanism for letting iOS
relaunch your app in the background and hand back an active BLE connection/scan state after the OS has killed and
restarted the process (e.g., after a long backgrounding period), central to designing a BLE connection that
survives backgrounding, which L08 covers in
depth.

BLUETOOTH SCAN / BLUETOOTH CONNECT, Current, Android 12+ runtime permissions, The two Android
runtime permissions introduced in Android 12 that replaced the older blanket requirement of location permission
for any BLE scanning. BLUETOOTH SCAN covers discovering nearby devices; BLUETOOTH CONNECT covers connecting to
and communicating with an already paired/bonded device. Both must be explicitly requested from the user at
runtime, same as any other dangerous Android permission.

neverForLocation, Current, Android 12+ manifest flag, A manifest flag (android:usesPermissionFlags
="neverForLocation"BLUETOOTH SCAN to assert it never derives physical location
from BLE scan results, which lets the app scan for BLE devices (like an OBD II dongle) without also having to
request Android's location permission, as older Android versions required.

OBD II, Current, automotive standard, not RN specific, but core context for the FIXD role, The
On Board Diagnostics standard mandated on cars for reading engine/emissions diagnostic data and trouble codes. This
is what FIXD's hardware scanner plugs into and what AppraisalPRO's whole product is built around, the app's job
is to turn a BLE delivered OBD II read into a dealer facing repair cost estimate.

Group 7, Shipping and the Interview Artifact.

Over the air (OTA) update, Current, Pushing a JS/asset only update directly to installed apps without
going through app store review (via EAS Update or similar), as distinct from a full native binary release. See
mobile release and app store for the full mechanics, staged
rollout, and its real limits (no native code changes).

Architecture Decision Record (ADR), Current, general engineering practice, A short, dated written
record of a significant technical decision, the alternatives considered, and why one was chosen, the artifact
format L09 has Ben produce for the greenfield SDK
architecture exercise.

Agency spine, General interview narrative term, not RN specific, The through line of a STAR story that
foregrounds what you decided and did, not just what happened around you, see
interview stories for the full story bank technique.

STAR narrative, General interview narrative term, not RN specific, Situation / Task / Action / Result, the standard structure for behavioral interview answers. L10 is where
Ben builds the honest, unhedged version of the Hera OnSite story plus the "here's the gap and here's how I closed
it" narrative using this structure.

TL;DR, the fast lookup.

Sources consulted while verifying this dictionary (July 2026):
About the New Architecture, reactnative.dev
React Native 0.85: What the Bridge Removal Means, Ninetwothree
Expo Changelog, expo.dev
Expo SDK 54 changelog, expo.dev
react native reanimated releases, GitHub
react native worklets changelog, Software Mansion
React Navigation 8.0 progress report
Nitro Modules, nitro.margelo.com
React Native DevTools, reactnative.dev
Long Live Flipper, All Hail The New Debugger, Aswin S
FlashList, Shopify GitHub
Framer Motion is now independent, introducing Motion, motion.dev
Bluetooth permissions, Android Developers
