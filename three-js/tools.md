# Three.js — 3D on the Web: Tools
> The staff engineer's instrument panel for turning "nothing shows up" or "the tab is eating a gigabyte of VRAM" into a named object, a named GL call, and a named resource that failed to free — every tool below exists to answer *which layer between your scene graph and the GPU is lying to you*.

You already have the model. Rungs 1–10 gave you a mental simulator: a scene graph of `Object3D`s, composed transforms, materials compiled to shader programs, geometries and textures uploaded to GPU memory, all flushed to the screen by draw calls on a `requestAnimationFrame` cadence. Tools do not replace that model — they **confirm or correct** it. The apprentice sees a black canvas and starts randomly changing camera positions. The staff engineer says "black canvas with no error means the object is off-screen, unlit, or degenerate — let me prove which," reaches for one helper, and knows in thirty seconds because they already know the three shapes that failure takes.

This page is the instrument panel: what each tool sees, how a staff engineer actually drives it (not the tutorial button-tour), the one power move per tool, and — most important — the **blind spot**, the thing each instrument physically cannot show you. In Three.js the blind spots are unusually load-bearing, because the single most expensive class of bug — leaked GPU memory — is *invisible to the JavaScript heap profiler you'd instinctively reach for*. Knowing what a tool can't see is what stops you concluding "memory's fine" while VRAM climbs toward a context loss.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|---|---|---|
| **`renderer.info`** | How many draw calls, triangles, geometries, textures, and shader programs are live *this frame* — the scene's true GPU-side cost | The default first read for any "it's slow" or "memory keeps growing" complaint. Everything else is a follow-up to a number you saw here. |
| **stats.js panel** (FPS / MS / MB) | Is the frame budget being blown, and is the JS heap growing — a live heads-up, no recording needed | Always-on during development; the two-second read on "are we at 60 or 30?" before you commit to a recording. |
| **Three.js helpers** (`CameraHelper`, `AxesHelper`, `GridHelper`, `Box3Helper`, `VertexNormalsHelper`, `SkeletonHelper`, light helpers) | *Where is this thing in space, which way does it face, and is its geometry sane* — invisible math made visible | Any "nothing appears" / "shadow is wrong" / "normals look flipped" bug. The fastest way to see the world the camera sees. |
| **Spector.js** | For one captured frame: every WebGL call, the bound state, each draw call's shader/uniforms/textures — the raw GPU conversation | When the scene graph looks right but the pixels are wrong, and you need to drop below Three.js into the actual GL commands. |
| **Three.js DevTools / scene inspector** | The live scene-graph tree, each object's transform, material, and visibility — the structure without `console.log` | Auditing a *loaded* glTF hierarchy, confirming an object is actually parented/visible, spelunking a scene you didn't build. |
| **Chrome DevTools Performance panel + GPU track** | Where the frame's time went across the main thread *and* the GPU, and what JS task owned it | Distinguishing a CPU-bound draw-call storm from a GPU-bound fill-rate wall — the classification that decides the fix. |
| **lil-gui** (live parameter panel) | What value actually looks right — bind tone-mapping exposure, light intensity, shadow bias, material params to sliders | Tuning anything perceptual (shadows, PBR, post-processing) where the correct number is found by eye, not derived. |
| **`renderer.debug` (`checkShaderErrors` / `onShaderError`) + `renderer.compile()`** | Did my custom or patched shader actually compile, and what did the GLSL compiler say | Authoring `ShaderMaterial` / `onBeforeCompile` work, and precompiling before a scene goes live so shader errors surface early. |

## Core tools, deeply

### `renderer.info` — the meter on the GPU pipe

**What it is.** A live object hanging off the renderer that reports the frame's real cost: `render.calls` (draw calls submitted), `render.triangles`, `render.points`, `render.lines`, `render.frame` (a monotonic frame counter), and — the ones that catch leaks — `memory.geometries` and `memory.textures` (counts of geometry and texture objects currently uploaded to the GPU), plus `programs` (the array of compiled shader programs). It is the one instrument that reports Three.js's own accounting of what it has put on the GPU.

**How a staff engineer actually uses it.** Not as a number you glance at once. The move is *differential*: read it as a baseline, perform an action (open a menu, load a level, mount and unmount a scene), read it again, and interpret the **delta**. Draw calls jumped from 40 to 4,000 when the inventory opened? You just found an instancing opportunity, and you found it without a profiler. But the highest-value use is leak detection on `memory.geometries` / `memory.textures`: mount a scene, unmount it, and watch those counts. If they climb every cycle and never fall, you have a disposal bug — geometries and textures you allocated are still resident because nothing called `dispose()`. That climbing count is the earliest, cheapest possible warning of the VRAM leak that will eventually crash the tab, and it appears in a `console.log` line, not a profiler.

**The power move.** Log `renderer.info.memory` on a timer (or a keypress) across many mount/unmount cycles and watch for a *sawtooth that returns to baseline* versus a *staircase that only climbs*. The staircase is a leak, full stop — and because the numbers are object counts, you can often name *which* asset by the size of each step (one big texture atlas per step vs. dozens of small geometries). This is the definitive test for Rung 10's disposal discipline, and it needs no external tooling.

**Blind spot.** It counts *objects*, not *bytes*. It will tell you 200 textures are resident; it will not tell you that one of them is a 4096×4096 uncompressed RGBA monster eating 64 MB while the other 199 are tiny. It also can't see GPU memory allocated outside Three.js's bookkeeping, and it says nothing about *why* a draw call is expensive — only how many there are. It's a resource meter, not a performance profiler; a scene with few draw calls can still be GPU-bound on fill rate, and `renderer.info` will look innocent.

### stats.js — the always-on heartbeat

**What it is.** mrdoob's tiny corner panel that shows one of three live readouts you can cycle: **FPS** (frames per second), **MS** (milliseconds per frame — the honest one, because FPS clamps at your display's refresh and hides headroom loss), and **MB** (JavaScript heap size, where the browser exposes it).

**How a staff engineer actually uses it.** Pinned to the MS panel, not FPS. FPS reads "60" whether you're spending 4 ms or 16 ms per frame, so it hides the erosion of headroom that precedes the cliff; MS shows you drifting from 6 ms toward 16 ms *before* frames actually drop, which is the window where the fix is cheap. You keep it up during all development so a regression announces itself the moment you introduce it — the light you added, the post-processing pass you enabled — instead of being discovered later in a bug report.

**The power move.** Watch the MS panel while you toggle a single suspect (a light's `castShadow`, a post pass, a material swap). The instant jump in milliseconds when you flip one thing on is a controlled experiment that attributes cost to exactly that feature — a poor-man's A/B profiler that takes one click.

**Blind spot.** The MB panel is the *JavaScript heap only*. This is the trap that defines Three.js debugging: **GPU memory — geometries, textures, render targets — does not live in the JS heap and never appears here.** You can leak half a gigabyte of VRAM with a perfectly flat stats.js MB line. For that leak you need `renderer.info.memory`, not this. stats.js also tells you *that* a frame was slow, never *where* the time went.

### Three.js helpers — invisible math, made visible

**What it is.** A family of debug objects you add to the scene that draw the things you otherwise have to imagine: `AxesHelper` (origin + orientation), `GridHelper` (a ground plane for scale), `Box3Helper` / `BoxHelper` (an object's bounding box), `VertexNormalsHelper` (which way each normal points), `SkeletonHelper` (the bones of a rigged model), `CameraHelper` (a camera's frustum — including, critically, a light's *shadow* camera), and per-light helpers (`DirectionalLightHelper`, `SpotLightHelper`, `PointLightHelper`).

**How a staff engineer actually uses it.** To convert "nothing appears" — the beginner's black-canvas panic — into a *seen* answer instead of a guessed one. Add an `AxesHelper` and a `GridHelper`: now you can see whether the camera is even pointing at the origin, or whether your object loaded a thousand units away or at 0.001 scale. For the classic Rung 4 shadow bugs, `CameraHelper` on `light.shadow.camera` is the single most valuable tool in the whole guide: it draws the shadow camera's frustum as a wireframe box, so acne and peter-panning stop being mysteries — you *see* that your shadow frustum is enormous (wasting texel density) or that it doesn't actually contain the object casting the shadow. `VertexNormalsHelper` instantly settles "why is my lit model black or inside-out" — flipped or missing normals become visible spikes.

**The power move.** When a shadow looks wrong, add a `CameraHelper` on `light.shadow.camera` and *tighten the shadow camera's frustum bounds until the wireframe box just barely wraps the shadow-casting geometry*. You're not guessing at `bias` anymore; you're maximizing shadow-map texel density by eye, which fixes acne at its root instead of masking it. This is the difference between tuning shadows in five minutes and flailing for an hour.

**Blind spot.** Helpers show *geometry and orientation*, never *shading, color, or timing*. A `CameraHelper` proves the frustum is right; it says nothing about whether your shadow `bias` is still wrong. They also add their own draw calls, so they distort `renderer.info` while active — read your real counts with the helpers removed.

### Spector.js — the wiretap on the GPU conversation

**What it is.** A browser extension (and embeddable library) that captures a *single frame* of WebGL and lays out every GL command that produced it: every state change, every bound texture and buffer, and — per draw call — the exact shader program, the uniform values, the attributes, and the framebuffer it drew into. It is the layer *below* Three.js.

**How a staff engineer actually uses it.** When the scene graph looks correct but the pixels are wrong, and you've exhausted the Three.js-level explanations. Spector answers questions Three.js abstracts away: *is this draw call even happening? what texture is actually bound to this sampler? is the framebuffer I think I'm rendering into the one that's bound?* For a post-processing chain (Rung 9) that produces a black screen, Spector shows you the sequence of render-target writes and reads, so you can see the exact pass where the image went black — a missing input texture, a wrong buffer, a pass that never ran. It's how you debug an `EffectComposer` chain without guessing.

**The power move.** Capture a frame and inspect the draw calls in order to catch **wasted work the model hides**: hundreds of draw calls each touching the same tiny mesh (a missed instancing chance), or opaque objects drawn back-to-front defeating early-Z, or a full-screen pass running that nothing consumes. The raw call list makes redundant GPU work visible in a way `renderer.info`'s aggregate counts cannot.

**Blind spot.** It's a *single-frame snapshot*, so it's blind to anything temporal — a leak across frames, a stutter every few seconds, a bug that only appears after N frames. And it's overwhelming for high-level questions: if your problem is "the camera's in the wrong place," Spector's thousand-line GL trace is the wrong altitude entirely. Drop to Spector only after the Three.js-level tools have said the scene *should* be correct.

### Three.js DevTools / scene inspector — the tree without `console.log`

**What it is.** An inspector (the official Three.js DevTools browser extension, or an equivalent in-app scene panel) that shows the live scene-graph tree: every `Object3D`, its transform, its material, and whether it's actually visible. It's the DOM-inspector equivalent for your 3D world.

**How a staff engineer actually uses it.** Mostly to audit scenes you *didn't* hand-build — a loaded glTF, where the hierarchy, the mesh names, and the material assignments came from an artist's export and may not match your assumptions. When Rung 6's "traverse and recolor a sub-mesh by name" fails, the inspector shows you the *actual* node names and nesting, so you stop guessing at a string that doesn't exist. It's also the fastest way to confirm an object is truly in the scene and `visible`, versus present-but-parented-to-something-invisible — a distinction that's tedious to check by logging.

**The power move.** Open a freshly loaded glTF in the inspector *before writing any traversal code* and read the real node tree — names, depth, which meshes share a material. You write your `traverse()`/`getObjectByName()` against ground truth instead of against the names you hoped the exporter used, and you skip the whole round of "it's null and I don't know why."

**Blind spot.** It shows *structure and state*, not *cost or correctness of rendering*. An object can be present, visible, and correctly parented in the tree and still render wrong because of a shader or texture issue the tree can't express. It's for "is it there and where," not "why does it look like that."

### Chrome DevTools Performance panel + GPU track — the CPU-vs-GPU arbiter

**What it is.** The browser's timeline recorder, which for a WebGL app shows the main-thread JS work (your render loop, your update logic, matrix math) *and* a GPU track for the graphics work, aligned in time.

**How a staff engineer actually uses it.** To answer the one question that splits Rung 8's fixes into two disjoint camps: **are you CPU-bound or GPU-bound?** If the main thread is saturated submitting draw calls and updating matrices while the GPU track has idle gaps, you're CPU-bound — the fix is *fewer draw calls* (instancing, merging), and buying a faster GPU does nothing. If the main thread finishes early and waits on a busy GPU track, you're GPU-bound — the fix is *less pixel/vertex work* (smaller textures, cheaper shaders, LOD, less overdraw), and optimizing your JS does nothing. Reading which track is the bottleneck *before* choosing a fix is the entire discipline; the two mistakes cost days.

**The power move.** Record while resizing the window smaller and larger. If frame time scales with the *number of pixels* (worse when bigger, better when smaller), you're fragment/fill-rate bound — overdraw or an expensive fragment shader — and no amount of draw-call reduction will help. That single experiment localizes you to fill rate faster than any counter.

**Blind spot.** Browser GPU timing is coarse and driver-dependent; the GPU track tells you the GPU was busy, rarely the exact shader or pass that owned it (that's Spector's job). It also can't see *inside* a draw call. Treat it as a CPU-vs-GPU classifier and a long-task finder, not a per-shader profiler.

### lil-gui — the tuning knobs for everything perceptual

**What it is.** A tiny control panel (the maintained successor to dat.GUI) that binds live sliders, toggles, and color pickers to any object's properties.

**How a staff engineer actually uses it.** For every value in Three.js whose *correct setting is found by eye, not computed*: tone-mapping exposure, light intensity and color, shadow `bias` and `radius`, PBR `roughness`/`metalness`, fog density, bloom threshold and strength. Wiring these to sliders turns a recompile-and-reload guessing loop into a real-time search — you drag until it looks right, then read the number off the slider and hard-code it. The staff move is recognizing which parameters are perceptual (tune them live) versus structural (reason about them), and only spending GUI real estate on the former.

**The power move.** Build a *reusable debug panel* for the perceptual parameters you re-tune on every project — exposure, key-light intensity, shadow bias, environment-map intensity — so that grounding a new scene's lighting and color management (Rung 5's hardest, most eye-dependent work) is a two-minute slider session instead of a compile loop. The panel pays for itself the first time.

**Blind spot.** It only surfaces values you *bind*; it doesn't discover what's wrong. And live-tuning perceptual values can mask a structural bug — if your color looks off because a texture's color space is set wrong, no exposure slider will truly fix it, only hide it. Use it to find correct values, not to paper over incorrect pipelines.

### `renderer.debug` + `renderer.compile()` — the shader compiler's error channel

**What it is.** `renderer.debug.checkShaderErrors` (a boolean, on by default in development) makes the renderer check and report GLSL compile/link failures; `renderer.debug.onShaderError` is a callback that hands you the failing shader source and the driver's error log. `renderer.compile(scene, camera)` forces Three.js to compile the shader programs a scene will need *up front*, rather than lazily on the first frame each material appears.

**How a staff engineer actually uses it.** When authoring `ShaderMaterial`/`RawShaderMaterial` or injecting GLSL via `onBeforeCompile` (Rung 9), a shader that fails to compile produces a silent black or a fallback — no exception. `onShaderError` is how you get the *actual GLSL error with a line number* instead of staring at a black mesh. And `renderer.compile()` is the staff move for a different reason: calling it during a loading screen surfaces shader errors and pays the compile hitch *before* the user is interacting, so the first frame of gameplay doesn't stutter while a dozen programs compile on demand.

**The power move.** Precompile with `renderer.compile()` behind your loading screen so every material's shader program exists before the scene goes live — this both eliminates the first-appearance frame hitch *and* front-loads any shader error into a moment you're watching, instead of a moment the user is.

**Blind spot.** It catches *compile and link* failures, not *logic* errors. A shader that compiles cleanly but computes the wrong color — a swapped UV, a wrong matrix multiply, a normal in the wrong space — passes every check here and still renders garbage. For that you're back to Spector (to see the uniforms/inputs) and reasoning about the math.

## Choosing under pressure

The right first tool depends entirely on the *shape* of the complaint. Match the symptom to the instrument:

- **"Nothing appears — black canvas, no error."** Helpers first: `AxesHelper` + `GridHelper` to see if the camera even points at the origin, then a `Box3Helper` on the object to check it isn't at absurd scale or position. Check `renderer.info.render.calls` — zero draw calls means nothing's being submitted (empty scene, everything culled); non-zero means it's drawing but off-screen, unlit, or degenerate. This costs two lines and settles "where did it go" before you touch the camera.
- **"It's slow / the frame rate dropped."** stats.js on the MS panel to confirm and quantify, then `renderer.info` for the draw-call and triangle counts (a CPU-side story), then the Performance panel's GPU track to classify CPU-bound vs GPU-bound. Only after that classification do you pick between instancing (CPU) and LOD/smaller-textures (GPU) — choosing before you classify is the classic days-long mistake.
- **"Memory keeps climbing / the tab crashed after a while."** `renderer.info.memory` across mount/unmount cycles — watch for the staircase in `geometries` and `textures`. Do *not* start with the JS heap profiler; the leak is almost always GPU resources it can't see. The staircase names the disposal bug.
- **"The scene graph looks right but the pixels are wrong"** (a bad post-processing chain, a texture not showing, a shadow that won't render). Spector.js to capture the frame and read the actual GL calls — which texture is bound, which pass ran, which framebuffer got written. This is when you drop below Three.js because Three.js says everything's fine.

## Setup that pays rent

The staff move is that the incident is not the time to start instrumenting. Everything below is configured *before* you need it, so a regression is a number that moves rather than a mystery you scramble to reproduce.

- **Keep stats.js and a `renderer.info` readout on-screen in every dev build.** The MS panel and the live draw-call / memory counts should be visible from the first day of a project, gated behind a debug flag. Then the moment you add the light or the pass that costs you, the number jumps *as you do it* — you never have to bisect back to find which change caused the regression, because you watched it happen.
- **Instrument the mount/unmount leak test from day one.** Wire a keypress (or an automated cycle) that mounts and unmounts your heaviest scene and logs `renderer.info.memory`. Run it *before* you have a leak, so the baseline sawtooth is known and any future staircase is obvious. Retrofitting leak detection after VRAM is already climbing means guessing which of a hundred assets you forgot to dispose.
- **Establish disposal discipline as an architectural default, not a cleanup pass.** Rung 10's whole lesson is that geometries, materials, textures, and render targets are not garbage-collected — so bake `dispose()` into the teardown of every scene/component boundary *when you write it*, and pair every `new Texture`/`new BufferGeometry`/render target with its owner's disposal path. This is instrumentation of a kind: it makes the leak structurally impossible instead of something you hunt later.
- **Ship a reusable perceptual-tuning panel (lil-gui) with your renderer setup.** Exposure, key-light intensity, shadow bias, environment intensity, tone-mapping operator — the values you re-tune on every scene. Having the panel ready means grounding a new scene's lighting and color management is a slider session, not a recompile loop, and it doubles as live documentation of which knobs matter.
- **Turn on shader-error reporting and precompile behind your loading screen.** Keep `renderer.debug.onShaderError` wired to a visible log during development, and call `renderer.compile()` while assets load. Shader errors and first-frame compile hitches then surface during loading — a moment you control — instead of ambushing the user on first interaction.
- **Standardize a shadow-camera `CameraHelper` toggle.** Any project that uses shadows should be able to flip on a `CameraHelper` bound to `light.shadow.camera` with one key. The shadow-frustum box is the fastest cure for the acne/peter-panning bugs that otherwise eat an afternoon, and having it one keystroke away means you actually use it.

## See also

- [Debugging at Staff Level](./debug.md) — the playbook for when the scene is already misbehaving and you need to localize the fault fast.
- [Concepts](./concepts.md) — the ten-rung ladder these instruments are pointed at.
- [Dictionary](./dictionary.md) — every term the tools above assume you already own.
- [L08 — Performance: Draw Calls, Instancing, Culling, LOD](./lessons/L08-performance-draw-calls-instancing-culling-lod.md) — reading `renderer.info` and the profiler to find the real bottleneck, in depth.
- [L10 — Memory, Disposal, and Scene Architecture](./lessons/L10-memory-disposal-and-scene-architecture.md) — the leak-detection workflow `renderer.info.memory` powers.
- [../game-graphics-rendering/_index.md](../game-graphics-rendering/_index.md) — the broader real-time rendering discipline this sits inside.
- [../web-performance/_index.md](../web-performance/_index.md) — the frame-budget and profiling craft the WebGL layer shares with the rest of the page.
