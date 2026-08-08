# L08 — Shipping It: Platforms, Builds, and Licensing

> **The finish line is further than you think**: getting your game running in the editor is maybe thirty percent of the work — the other seventy is wrestling it onto devices people actually own, at a file size they'll tolerate, under legal terms you can afford.

**Tier:** Advanced  ·  **Lesson handle:** Outline what it takes to ship the same game to PC, mobile, and web in each engine, and summarize each engine's licensing posture in plain terms with an explicit 'this changes — verify it' caveat.

---

## Intuition

Imagine you've written a play. The script is done; rehearsals went well. Now you have to actually stage it. And the twist is: you need to stage it simultaneously in a Broadway theater (PC), a small black-box venue (mobile), and as a live stream for people watching from home (web). Each venue has a different stage size, different lighting rigs, different union rules, and a different ticket-pricing model. The script doesn't change, but almost everything around it does.

That's the build-and-deploy problem in game development. Your game logic — the scenes, the scripts, the assets — is the script. The engine's build pipeline is the production company that adapts it to each venue. And licensing is the contract you signed with the production company before you ever wrote a single scene.

The analogy stretches further: some production companies charge a percentage of ticket sales (royalty model), some charge a monthly subscription regardless of revenue, and one gives you the keys to the whole operation for free because they want you to help them improve the theater itself (open source). Choosing wrong — or failing to read the fine print — can cost you real money once you're actually selling tickets.

---

## What's Actually Happening

### The Build Pipeline: From Source to Executable

When you hit "Build" in a game engine, you are triggering a multi-stage pipeline that most developers treat as a black box until something goes wrong. Understanding it is what separates developers who ship from developers who stay stuck.

**Stage 1: Asset compilation**
Raw assets — .png textures, .wav audio files, .glb models — are rarely shipped as-is. The engine's asset pipeline compresses, transcodes, or bakes them into platform-specific formats. A texture might be converted to DXT (a GPU format supported on desktop Windows/Linux) for PC builds, ASTC or ETC2 for mobile, and uncompressed or WebP for web. The same source asset, four different binary outputs.

**Stage 2: Script compilation**
Your game logic has to run on the target platform. In Unity, C# scripts are compiled to CIL (Common Intermediate Language) bytecode, then further compiled to native machine code by IL2CPP or left as Mono bytecode depending on your backend choice. In Unreal, C++ is compiled directly to native machine code; Blueprints are compiled to bytecode that runs on Unreal's virtual machine. In Godot, GDScript is compiled at runtime, but C# (via .NET) compiles ahead-of-time, and Godot's native scripting layer (GDExtension) compiles to native machine code.

**Stage 3: Linking and packaging**
The compiled scripts, compiled assets, engine runtime, and any third-party libraries are linked together and packaged into the platform's expected format. On Windows that's a .exe plus supporting DLLs and data folders. On Android it's an .apk or .aab (Android App Bundle). On iOS it's an .ipa. On the web it's a collection of HTML, JavaScript, and WebAssembly files. On consoles it's a proprietary format that the platform holder's SDK defines and that you are under NDA not to describe in public.

**Stage 4: Code signing and notarization**
Most platforms require your build to be cryptographically signed by a developer certificate. On macOS you need both signing and Apple's notarization process. On iOS you need a provisioning profile tied to your Apple Developer account. On Android you need a keystore file. On consoles, the platform holder's SDK handles this. Forgetting any of these steps produces a build that the platform refuses to run.

```mermaid
flowchart TD
    A[Asset compilation] --> B[Script compilation]
    B --> C[Linking and packaging]
    C --> D["Code signing<br/>(and notarization)"]
    D --> E[Platform-ready build]
```
*The four stages every engine's build pipeline runs through before you get a runnable artifact.*

### Export Templates: The Engine's Platform Runtimes

Engines don't bundle every platform's runtime into the editor. Instead they distribute *export templates* (Godot's term) or platform-specific build modules that you install separately. This keeps the editor lean. The practical consequence: before you can build for a new platform, you have to download and install the right module, which can be several gigabytes.

In **Godot**, export templates are official binary downloads from the Godot website. You tell the editor where to find them, configure an export preset per platform, and export. The whole process is self-contained within the engine — no separate build system required for desktop and web targets.

In **Unity**, each platform is a separately installed module through Unity Hub. Want to build for iOS? Install the iOS Build Support module. Want WebGL? Install that module. The modules include the necessary cross-compilers and supporting binaries. Some platforms also require you to separately install the platform's own SDK (Android requires Android SDK and NDK; iOS requires Xcode on a Mac).

In **Unreal Engine**, the situation is more complex. The Epic Games Launcher lets you install support for each platform, but Unreal's build system (UnrealBuildTool) is significantly more involved than the other two. For most desktop targets you're compiling actual C++ through a full toolchain. Building for a platform you haven't set up before often involves installing multiple dependencies outside of Epic's control.

### Platform SDKs: The Third Party at Every Party

No engine can ship you onto a platform without that platform's blessing, because the platform holder controls the runtime environment. This creates a layer of dependency the engine can't fully abstract away.

**Android**: You need the Android SDK (for building and packaging), the Android NDK (for native code compilation), and a Java Development Kit. Unity and Godot can download and manage these for you if you let them. Unreal expects you to have them installed and pointed to by environment variables.

**iOS**: You must build on a Mac. This is not optional — Apple's toolchain (Xcode, the iOS SDK, `xcodebuild`) runs only on macOS. Unity generates an Xcode project that you then open and submit from. Godot does the same. Unreal integrates with Xcode more directly. If your development machine is Windows or Linux, you need a Mac somewhere in your pipeline for iOS.

**Web (WebAssembly/WebGL)**: The web target in all three engines compiles your game to WebAssembly via Emscripten, a toolchain that translates C/C++ to WASM. Unity calls its web target "WebGL" but modern versions output WebAssembly. Godot has a mature web export that produces HTML + WASM. Unreal's web export is less polished and officially unsupported for commercial use in some versions — verify the current status before banking on it.

**Consoles (PlayStation, Xbox, Nintendo Switch)**: This is where the road gets very selective. To build for any console:
1. You must be an approved developer with the platform holder (Sony, Microsoft, Nintendo). This involves an application process.
2. You receive a confidential SDK under NDA. The SDK is not publicly distributed.
3. Unity, Unreal, and Godot all have console export paths, but the console-specific SDKs are not bundled in normal distributions. For Unity and Unreal, console support is integrated but requires you to supply the SDK and have the right developer status. For Godot, console ports are handled by third-party porting houses (W4 Games being a notable example) because distributing console SDKs through an open-source project would violate NDAs.

The practical summary: **desktop and web are relatively open**. **Mobile requires SDKs but they're free**. **Console requires formal business relationships with platform holders**.

### Build Size and Optimization

File size is not just an aesthetic concern. Mobile platforms punish large downloads with abandon rates. Web games above a certain size lose players during the loading screen. Even on desktop, a 4GB download for a casual game creates friction.

**What inflates build size:**
- Uncompressed or lightly-compressed textures. A single 4K uncompressed texture is 64MB.
- Audio files in lossless formats (WAV, AIFF) instead of compressed formats (Ogg Vorbis, MP3, AAC).
- Including all assets when only some are needed at launch (not using streaming/addressables).
- The engine runtime itself, which can range from a few megabytes to hundreds.
- Debug symbols and development-mode code paths that weren't stripped.

**How each engine approaches size reduction:**

*Unity* has a feature called "il2cpp" (which is required for iOS and recommended for performance everywhere) that strips unused code during compilation — this is called "managed stripping." Unity also has Addressables, a system for loading assets on demand from a remote server rather than bundling everything. The WebGL build size can be significantly reduced by enabling Brotli compression on the server side and by using the "Size" optimization setting in the build configuration.

*Unreal* ships with a lot of engine features enabled by default. Learning which engine plugins to disable is one of the primary size-reduction strategies. The "Platforms" menu in Project Settings lets you strip rendering features you don't use. Unreal's Pak file system bundles assets efficiently, and chunking allows you to split the game into downloadable pieces.

*Godot* tends to produce smaller builds than Unity and Unreal for comparable games, partly because its runtime is smaller. The export dialog has per-platform options for stripping debug info and omitting unused engine features. GDScript being interpreted means no separate compilation step, but it also means the interpreter has to ship with the build. Using GDScript exclusively for scripting versus C# affects runtime size somewhat.

### Licensing and Pricing Models

This is the part developers most often get wrong, and where getting it wrong costs real money. The business terms you agree to when you use an engine determine what percentage of your revenue you keep, what you're allowed to do with the engine's source code, and what happens if you switch engines later. These terms change over time — companies update their licenses, court cases create new interpretations, and competitive pressure forces policy revisions. Everything in this section reflects the landscape as understood at writing time. **Verify current terms directly with each engine's official legal pages before making business decisions.**

#### Unity's Licensing Posture

Unity has had a turbulent few years on pricing. Historically, Unity operated on a freemium model: the Personal tier was free below a revenue/funding threshold, and paid tiers (Plus, Pro, Enterprise) added features and removed branding requirements. The Personal tier had an annual revenue cap — once you exceeded it, you were expected to move to a paid plan.

In late 2023, Unity controversially announced a "Runtime Fee" — a per-install charge that would have applied retroactively to existing games. The announcement triggered a significant backlash from the development community. Unity subsequently walked back key parts of that policy and revised the model, but the episode permanently damaged trust among indie developers and created uncertainty about long-term pricing stability.

As of this writing, Unity's licensing is broadly: a subscription model with a free tier for smaller developers, and revenue or funding thresholds that require moving to paid plans. The paid plans offer features like advanced profiling tools, cloud build services, and priority support. The engine runtime itself can be embedded in your game without per-unit fees under the current terms — but again, verify this against the current EULA.

Key concern with Unity: proprietary engine. You don't get access to engine source code at the free tier. Pro users get access to source for debugging purposes. You cannot fork and redistribute the engine.

#### Unreal Engine's Licensing Posture

Epic Games made Unreal Engine free to download and use, with a royalty model: you owe Epic a percentage of gross revenue above a threshold per game per quarter. The royalty percentage has been five percent historically, but Epic has periodically offered promotions, first-dollar deals, and revenue-share arrangements with publishers and platforms that affect what you actually pay. There is no subscription fee — you pay nothing until you're making money, and then you pay a cut.

There is also a notable exception: revenue earned through the Epic Games Store has, at various points, been royalty-exempt, which is Epic's way of incentivizing distribution through their platform.

Unreal provides full C++ source code access on GitHub to all registered developers. This is a significant advantage: you can debug engine internals, patch issues yourself, and understand exactly why something renders the way it does. The license does not allow you to distribute a modified engine to others as a competing engine product, but it does allow you to distribute your game (including modified engine code) as a shipped product.

Key concern with Unreal: the royalty model means your relationship with Epic has financial implications that scale with success. A hit game on Unreal can mean substantial royalty payments. Some studios negotiate custom deals. Know your numbers before you sign.

#### Godot's Licensing Posture

Godot is MIT licensed. Full stop. There is no royalty. There is no subscription. There is no revenue threshold. There is no per-seat cost. You can use Godot commercially, modify the source, and redistribute your modifications. The only requirement the MIT license imposes is that you include the original copyright notice somewhere — in practice, a line in your game's credits or about screen.

Godot is developed by a non-profit foundation (the Godot Foundation) and funded by donations and corporate sponsors. This structure means there is no commercial entity with a financial incentive to change the licensing terms for revenue reasons. That said, MIT means the community could, theoretically, fork the project — but there's no mechanism for the Foundation to retroactively change the terms of MIT-licensed code you already have.

The tradeoff for "free forever": Godot has historically had fewer enterprise features, smaller platform AAA support, and more limited official console export paths than Unity and Unreal. These gaps are closing rapidly, but they're real.

#### How to Think About License Cost Across a Project's Life

The cost question is not "what does the engine cost today" but "what will the engine cost at the point in my project's life when costs matter most — at scale?"

A bootstrapped indie making a small game:
- Godot costs nothing at any scale.
- Unity costs nothing below revenue thresholds; verify current thresholds.
- Unreal costs nothing until you're profitable, then takes a cut of revenue above a threshold.

A mid-size studio with an established game making mid-range revenue:
- Godot still costs nothing.
- Unity requires a paid subscription for the studio size; weigh it against features needed.
- Unreal's royalty starts to matter; crunch the numbers on whether it's competitive with Unity's subscription.

A large studio shipping a console title:
- Godot's console path requires third-party help which has its own costs.
- Unity and Unreal both have enterprise tier negotiations.
- At this scale, the engine license is rarely the primary cost driver — team size and platform certification are.

The meta-lesson: at small scale, all three engines are practically free. The cost curves diverge as revenue scales. The legal flexibility (source access, redistribution rights) matters more the deeper you get into custom engine work.

---

## The Workflow (copy this)

This procedure assumes you've finished your game in the editor and are ready to target PC, mobile, and web simultaneously.

**Step 1: Inventory your assets for size**
Before building, run a build report (in Unity: the Build Report Tool or the Editor Log after a build; in Unreal: Size Map in the Asset Manager; in Godot: examine the exported PCK). Identify your largest assets. Address any obviously oversized items — a lossless WAV file that should be Ogg Vorbis, a texture using RGBA32 that should be DXT5.

**Step 2: Install platform support modules**
- Unity Hub: go to Installs, click your Unity version, add modules for PC (if not already), Android, iOS, and WebGL.
- Godot: download the export templates for your engine version from the official Godot website; in the editor, go to Editor > Export Templates and install the downloaded file.
- Unreal: via the Epic Games Launcher, install the Android and iOS platform components for your engine version.

**Step 3: Install external SDKs**
- Android: install Android Studio, accept SDK licenses, confirm NDK is installed. Point your engine to the SDK/NDK paths in its preferences.
- iOS: on a Mac, install Xcode from the App Store, open it once to accept the license.
- Web: Emscripten is managed for you by Unity and Godot. Unreal may require manual Emscripten setup — check the current documentation.

**Step 4: Configure export presets**
Create a separate export preset (Unity: Build Settings with target platform selected; Godot: Project > Export, add a preset per platform; Unreal: platforms configured in Project Settings and the "Platforms" tab in Packaging settings) for each target platform. Set:

```ini
; Godot export_presets.cfg — one preset per platform
[preset.0]
name="Web"
platform="Web"
export_filter="all_resources"
export_path="build/web/index.html"

[preset.0.options]
vram_texture_compression/for_desktop=true
vram_texture_compression/for_mobile=false
```
- Architecture (x64 for desktop, arm64 for modern mobile, WASM for web)
- Compression method (LZ4 for fast loading; LZMA for smaller size)
- Scripting backend (Unity: IL2CPP for iOS/Android; Mono for desktop debug builds; Godot C#: choose .NET runtime type)
- Stripping level (strip unused code and engine features)

**Step 5: Build in order — desktop first**
Desktop is the fastest to build and the easiest to test locally. Build, run, verify basic gameplay. Fix any build-time errors before moving to more complex platforms.

**Step 6: Build for web and test in a local server**
Do not open the web build by double-clicking the HTML file — browsers block SharedArrayBuffer and other APIs on file:// URLs due to security policies. Run a local web server (Python's `python -m http.server`, Unity's built-in "Build and Run", or Godot's built-in web server preview). Verify loading, audio (browsers often block audio before user interaction), and input.

**Step 7: Build for Android and test on a device**
Enable developer mode and USB debugging on your Android device. Use the engine's "Build and Run" feature to deploy directly to the device over USB. Test touch controls, check memory usage, verify frame rate on a mid-range device (don't only test on your flagship phone).

**Step 8: Build for iOS on a Mac**
In Unity and Godot, the build step produces an Xcode project; you then open that project in Xcode, select your signing certificate and provisioning profile, and build from there. For testing on your own device you need a free Apple Developer account. For App Store submission you need a paid account ($99/year as of writing — verify current pricing).

**Step 9: Test memory and performance on lowest-spec targets**
The test machine that matters is not the one in front of you — it's the minimum-spec device your players have. Set a performance budget per platform and profile against it before calling the build done.

**Step 10: Prepare platform store listings in parallel**
App store submissions require screenshots, descriptions, content ratings, and metadata that take more time than you expect. Start this work while the final build is stabilizing.

---

## Produce the Artifact

The lesson handle is: *Outline what it takes to ship the same game to PC, mobile, and web in each engine, and summarize each engine's licensing posture in plain terms with an explicit 'this changes — verify it' caveat.*

Write the following document for yourself. It should fit on two pages. Keep it plain — this is a reference card, not an essay.

---

**Cross-Platform Shipping Outline**

*Game: [your hypothetical or real game title]*

---

**Unity — PC, Mobile, Web**

PC:
- Install Windows/Mac/Linux Build Support module via Unity Hub
- Build Settings > target platform > Build
- Output: .exe (Windows), .app (macOS), or Linux binary + data folder
- Signing: Windows Authenticode optional for store distribution; macOS requires Apple Developer cert + notarization

Mobile (Android):
- Install Android Build Support, Android SDK, NDK via Unity Hub or manually
- Configure keystore for signing in Player Settings
- Build Settings > Android > switch platform > Build
- Deploy .apk directly or .aab for Google Play

Mobile (iOS):
- Must be on macOS; install iOS Build Support module
- Build Settings > iOS > Build generates an Xcode project
- Open in Xcode, set signing team, build to device or archive for App Store
- Requires Apple Developer account ($99/year — verify)

Web:
- Install WebGL Build Support module
- Build Settings > WebGL > Build
- Output: HTML + WASM + data files; serve from a web server with COOP/COEP headers for full SharedArrayBuffer support

---

**Unreal Engine — PC, Mobile, Web**

PC:
- Package Project > Windows (or Mac/Linux)
- UnrealBuildTool compiles C++ + packages assets
- Output: a folder with executable + PAK files
- Signing: same as Unity for distribution channels

Mobile (Android):
- Install Android NDK/SDK; set paths in Project Settings > Android SDK
- Configure signing keystore
- Platforms > Android > Package in editor
- Unreal's Android support is mature and well-documented

Mobile (iOS):
- Must build on macOS; Unreal integrates with Xcode
- Set up provisioning profile in Unreal's iOS settings
- Generates an IPA for Ad Hoc or App Store

Web:
- Unreal's HTML5/web export has been experimental and inconsistently supported across versions
- Verify the current state in Epic's official documentation before relying on it — this is the most fragile of the three for web

---

**Godot — PC, Mobile, Web**

PC:
- Project > Export; add a Windows/Mac/Linux preset
- Install export templates from the Godot website (Editor > Export Templates)
- Output: a single executable + PCK data file, or a self-contained executable
- Signing: same platform-level requirements as above

Mobile (Android):
- Install Android SDK and NDK; point Godot to them in Editor Settings
- Configure a debug or release keystore in the Export dialog
- One-click export to .apk or .aab

Mobile (iOS):
- Must export on macOS
- Godot produces an Xcode project; open and build from Xcode
- Requires Apple Developer account

Web:
- Godot's web export is polished and officially supported
- Export preset for Web produces HTML + WASM + supporting files
- Use Godot's built-in "Run in Browser" for local testing; use a server with correct headers for production

---

**Licensing Posture Summary**

| Engine | Model | Cost at Zero Revenue | Cost at Meaningful Revenue | Source Access |
|---|---|---|---|---|
| Unity | Subscription + tiers | Free below thresholds (verify) | Subscription fee; no royalty under current terms (verify) | No (source for debugging on Pro) |
| Unreal | Royalty above threshold | Free | ~5% of gross above threshold per quarter (verify) | Yes, full C++ source on GitHub |
| Godot | MIT / free | Free | Free forever | Yes, full engine source, any use |

**CAVEAT — THIS CHANGES: Licensing terms, pricing tiers, revenue thresholds, royalty percentages, and platform policies change without notice. The Unity Runtime Fee episode (2023) is a concrete example of how quickly terms can shift. Before making any business or investment decision based on engine costs, read the current EULA and pricing pages on each engine's official website. Do not rely on this document, any tutorial, or any forum post for binding legal or financial guidance.**

---

## Pitfalls

1. **Assuming "it works in the editor" means "it works in the build."**
The editor runs in a privileged environment with full filesystem access, hot-reload, and development-only code paths. The exported build is a much more constrained runtime. Missing asset references, hard-coded development paths, and editor-only APIs all become bugs at build time.
*Fix:* Run a full playthrough of the game in a built binary — not just the editor — before any public release. Do this early and often, not just at the end.

2. **Forgetting to test on a real device, not a simulator.**
Simulators and emulators do not replicate GPU behavior, memory constraints, thermal throttling, or touch latency accurately. A game that runs at 120fps in the Android emulator may run at 18fps on a mid-range physical device.
*Fix:* Budget for a minimum-spec test device for each mobile platform. Test on it weekly during the last phase of development, not just at launch.

3. **Treating iOS and Android build pipelines identically.**
They look similar but behave differently. iOS requires a Mac in the pipeline, uses a completely different signing infrastructure (provisioning profiles vs keystores), and has a stricter App Store review process. Android allows sideloading and direct distribution; iOS requires TestFlight or the App Store for real-device testing by others.
*Fix:* Map out each platform's submission flow in week one of the project, not week eleven. Submission lead times (especially Apple's review process) affect your ship date.

4. **Not understanding what "free" means in web builds.**
Godot's and Unity's web exports are free to create, but hosting is not. A WebAssembly binary can be 20-50 MB compressed. Serving it at scale means CDN costs, bandwidth costs, and correctly configured response headers (Cross-Origin-Opener-Policy and Cross-Origin-Embedder-Policy are required for SharedArrayBuffer, which threading depends on).
*Fix:* Test your web build on a real hosting provider (itch.io handles the headers automatically; GitHub Pages requires additional configuration) before assuming the export "just works."

5. **Ignoring build size until it's a problem.**
It's far easier to establish asset size budgets at the start of a project than to diet-down an overweight build at the end. A texture that's been in the pipeline for a year has dependencies throughout; changing its compression format can break visual quality in ways that are hard to spot without careful review.
*Fix:* Set per-category size budgets (textures: X MB, audio: Y MB, etc.) in the first week and enforce them with build reports throughout development.

6. **Misreading the license and making a business decision based on it.**
Licenses are legal documents. Engine documentation summaries, forum posts, and even this lesson are informal paraphrases. The actual binding text is the EULA or license file you agree to when you install the software.
*Fix:* Read the actual EULA for your primary engine before you sign any publishing deal, accept any funding, or make revenue projections. If the stakes are high, have a lawyer read it.

7. **Forgetting that console porting is a separate undertaking.**
You cannot add console support to a finished game the week before launch. Console certification (the "lotcheck" or "TCR/TRC" process) requires meeting hundreds of technical requirements — save data behavior, controller button mapping, suspend/resume handling, trophy/achievement integration — that affect core game architecture. The process takes weeks and usually requires at least one failed submission and resubmission cycle.
*Fix:* If console is a target, identify a porting house or console platform specialist early. Budget four to six months minimum for the port and certification, even for a simple game.

---

## Terms Used

- **Export template**: A pre-compiled engine runtime binary for a specific target platform, installed separately from the editor and used during the build process.
- **IL2CPP**: "Intermediate Language to C++." Unity's backend that converts .NET bytecode to C++ and then to native machine code; required for iOS, improves performance on Android and consoles.
- **Mono**: The open-source .NET runtime that Unity uses as an alternative scripting backend to IL2CPP; faster iteration times, larger build size, lower runtime performance.
- **NDK**: Native Development Kit. The Android toolchain for compiling C/C++ code to ARM native code. Required by both Unity and Godot for Android builds.
- **SDK**: Software Development Kit. A platform's official collection of APIs, tools, and documentation. Android SDK, iOS SDK, console SDKs — each platform has one.
- **WebAssembly (WASM)**: A binary instruction format that browsers can execute near-natively. Modern game engine web exports compile to WASM via Emscripten.
- **Emscripten**: A compiler toolchain that translates C/C++ code to WebAssembly. Used under the hood by Unity, Godot, and Unreal for web targets.
- **PAK file / PCK file**: A packaged archive of game assets. Unreal calls them PAK files; Godot calls them PCK files. They bundle textures, audio, scenes, and other data into a single distributable file.
- **Addressables** (Unity): A Unity system for loading and managing assets asynchronously, including downloading them from a remote server rather than bundling them in the initial build.
- **Royalty model**: A licensing arrangement where you pay the licensor a percentage of revenue generated by the product.
- **MIT license**: A permissive open-source software license that allows use, modification, and redistribution with minimal restrictions — primarily, you must retain the original copyright notice.
- **Provisioning profile** (iOS): An Apple-issued credential that links your app, your signing certificate, and a set of approved devices, allowing the app to run on real hardware outside the App Store.
- **Keystore** (Android): A file containing cryptographic keys used to sign Android APKs and AABs, proving the release comes from you.
- **EULA**: End User License Agreement. The legal contract governing how you may use software.
- **Managed stripping**: The process of removing unused .NET code from a compiled Unity build, reducing binary size.
- **UnrealBuildTool (UBT)**: Unreal's custom build system that orchestrates compilation of C++ engine and game code across platforms.
- **COOP/COEP headers**: Cross-Origin-Opener-Policy and Cross-Origin-Embedder-Policy. HTTP response headers required to enable SharedArrayBuffer in browsers, which web game builds use for threading.
- **TCR/TRC/Lotcheck**: Console platform holder certification processes (TCR is Xbox Technical Certification Requirements; TRC is PlayStation Technical Requirements Checklist; Lotcheck is Nintendo's equivalent). Games must pass these before being listed on console stores.
- **GDExtension**: Godot's native plugin interface, allowing C or C++ libraries to be used as engine extensions. Compiles to native machine code and ships as a binary alongside the game.

---

## Going Deeper

**Practice before L09:**

1. Take any small project you've made (or make a simple one — a single scene with a moving object) and export it to at least two platforms. Don't just click "Build" once; read the build report, identify the largest assets, and try to reduce build size by ten percent. The process of doing this once is worth more than reading about it ten times.

2. Pull up the actual EULA or license text for whichever engine you're most serious about. Read it. Find the clause about revenue royalties or thresholds. Find the clause about what you can and cannot do with engine source code. Find the clause about what happens if the license terms change. You don't need to understand every legal word — but you need to know where the important clauses live.

3. Draw a diagram of what happens between your editor "Build" click and the binary running on a user's device. Include: asset compilation, script compilation, linking, signing, and distribution. If there's a step you can't describe, look it up. The gaps in your diagram are the gaps where things go wrong at 2am before a launch.

4. Look up one game that publicly changed engines mid-development, or publicly credited engine licensing as a factor in their choice. Game Developer Conference talks, postmortems on the GDC Vault (many are free), and developer interviews are good sources.

**The bridge to L09:**

Everything in this lesson — build complexity, platform support, size constraints, licensing cost — feeds directly into the decision of which engine to choose in the first place. You now know the full terrain: what an engine provides (L01 through L07, from the scene graph up through rendering and physics), and what shipping that engine's output actually requires (this lesson). In L09, you'll synthesize all of it into a framework for making the engine choice deliberately — not by defaulting to whatever's most popular, not by following a tutorial that used Unity, but by mapping your project's actual constraints to each engine's actual strengths and costs. You'll also look at the edge case where none of the major engines is the right answer — and what it means to go engine-less or to write your own. That edge case is rarer than forums suggest, but understanding when it applies is the mark of someone who has genuinely internalized the whole stack.
