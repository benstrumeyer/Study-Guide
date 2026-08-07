# Game Graphics & Rendering: Debugging at Staff Level

> When the frame is black, garbled, shimmering, or 8 ms over budget — the ordered moves that turn "it looks wrong" back into a root cause.

Debugging a renderer is unlike debugging almost anything else you will touch. There is no exception, no stack trace, no failing assertion pointing at a line — there is a *picture*, and the picture is wrong in a way your eyes register instantly but your tools do not report at all. The program ran to completion, every function returned success, the logs are clean, and the screen is black. The whole discipline of graphics debugging is compensating for that missing feedback: reconstructing what the invisible GPU machine did from the one artifact it leaves behind, the frame itself.

This playbook assumes you understand the pipeline in [concepts.md](./concepts.md) and can drive the instruments in [tools.md](./tools.md). What follows is judgment: the failure taxonomy specific to rendering, the order to look in, how to cut the search space, and — the mark of a staff engineer — when to stop root-causing and stabilize instead.

---

## How this layer fails

Rendering has its own catalog of characteristic failures. Naming them is half the battle, because each class has a signature and a home in the pipeline, and recognizing the class instantly narrows where to look.

**The black frame (nothing renders).** The most common and most demoralizing. Somewhere in the long chain — vertices, transforms, clipping, culling, depth test, blending, bound render target — one link silently dropped everything. The pipeline has a dozen independent ways to produce a black screen, and none of them errors: a mesh transformed off-screen by a wrong matrix, everything back-face culled by inverted winding order (Rung 3), every fragment failing the depth test because the depth buffer was not cleared, a shader that compiled but outputs zero, drawing into a render target that is never presented. Black is the pipeline's way of saying "something upstream ate the frame" without telling you which thing.

**The geometry-is-wrong frame.** The shapes are there but misplaced, warped, stretched to infinity, or flickering. This is almost always the vertex half of the pipeline (Rung 4): a broken model-view-projection chain, a transform applied in the wrong coordinate space, a projection matrix with a bad field of view or clip planes, or vertices in the wrong space entirely. Triangles smeared toward the horizon are the signature of a projection or w-divide problem.

**The wrong-color frame.** The shapes are right, the color is wrong — too dark, too bright, muddy, tinted, or flatly the wrong hue. This is the fragment/shading half (Rungs 6-8): a mis-bound texture, a normal that is not normalized, lighting math done in the wrong color space (the sRGB-versus-linear trap from Rung 8 that produces muddy or blown-out results), a material parameter wired wrong, or a UV that samples the wrong part of a texture.

**Z-fighting and depth artifacts.** Two surfaces flicker and fight for the same pixels, or things poke through each other. A depth-precision failure (Rung 5): the depth buffer cannot distinguish two nearly-coincident surfaces, usually because the near and far clip planes are spread so far apart that precision collapsed, or because coplanar geometry was authored without offset.

**Aliasing and shimmer.** Edges crawl, textures sparkle and shimmer in motion, thin geometry flickers in and out. A sampling failure (Rung 6): textures not using mipmaps, or minified surfaces stuck on the wrong mip level, or sub-pixel geometry with no anti-aliasing. It looks fine in a still and only betrays itself in motion.

**The transparency-order failure.** Transparent surfaces render in the wrong order — a window in front looks like it is behind, particles show hard rectangular edges, alpha-blended objects composite wrong. The transparency sorting problem from Rung 9: blending requires back-to-front order that the depth buffer cannot provide, so unsorted transparent geometry blends incorrectly.

**The budget failure.** Nothing is visually wrong at all — the frame is simply too slow, missing its 16.7 ms budget (Rung 10). A different animal entirely: correctness debugging tools will tell you nothing, because there is nothing incorrect. This is a *performance* fault and demands the profiler, not the capture.

**The platform-divergent failure.** Perfect on your GPU, garbage on another. The signature of undefined behavior: reading a resource before writing it, an unspecified texture format, a pipeline state left unset — something one driver forgives and another does not.

---

## The triage sequence

The first fifteen minutes decide whether you spend an hour or a day. The order below is not arbitrary; each step is chosen to eliminate the largest, cheapest-to-rule-out class of causes before the expensive ones.

**First: classify the failure — correctness or performance?** Before touching a tool, decide which universe you are in. Is the frame *wrong*, or is it *slow*? These share almost no debugging technique. A slow-but-correct frame sends you to the GPU/CPU profiler and the bound-ness question; a wrong frame sends you to the frame capture. Getting this fork wrong wastes the whole session — you cannot profile your way out of a black screen, and you cannot capture-and-scrub your way out of a 5 ms overrun. Answer this first, out loud.

**Second (correctness path): is it black/missing, mis-shaped, or mis-colored?** These three map cleanly onto three regions of the pipeline — the whole thing (black), the vertex half (mis-shaped), the fragment half (mis-colored). This one distinction, made with your eyes before any tool, cuts the pipeline into thirds and tells you where to point the capture. A mis-*colored* frame means geometry and transforms are *working*, so you can ignore the entire vertex half; a mis-*shaped* frame means the fragment shader is probably fine and the bug is upstream in transforms.

**Third: capture the frame and find the first divergence.** Now open the frame capture and scrub the render targets in pipeline order, asking one question at each pass: is the image still correct *here*? The instant a render target looks wrong, you have localized the bug to that pass and made everything downstream irrelevant. This is the highest-value single move in graphics debugging — it converts "somewhere in the whole pipeline" into "this one pass" in a couple of minutes.

**Fourth: within the guilty pass, check inputs before logic.** Once you know the pass, distrust its *inputs* before its *code*. Is the right texture bound? Is the render target the one you think? Are the uniforms — the MVP matrix, the light position, the time — actually the values you expect, in the space you expect? The overwhelming majority of rendering bugs are correct code fed wrong data: a buffer bound to the wrong slot, a matrix in the wrong space, a format mismatch. Verify the data flowing in before you read a line of shader logic.

The *why* of this order: each step is a coarse bisection that eliminates more of the search space per minute than the step after it. Classify (correctness/perf) splits the tooling universe in half for free. Classify (black/shape/color) splits the pipeline into thirds for free. Capture-and-scrub splits it down to one pass for two minutes of work. Inputs-before-logic splits *that* into "wrong data" versus "wrong math," which is usually the last split you need.

---

## Localizing the fault

Bisection is the soul of debugging, and rendering offers unusually powerful ways to cut the search space in half — because the pipeline is a sequence of stages and you can amputate or short-circuit any of them.

**Bisect down the pipeline with the capture.** The render-target filmstrip *is* a bisection: the frame is correct at the shadow pass and wrong at the lighting pass means the bug lives in exactly one pass between them. Every pass you confirm correct is half the remaining pipeline eliminated.

**Bisect the shader by forcing outputs.** When a fragment shader produces the wrong color, replace its output with a constant — flat white — and confirm the geometry is even reaching that shader. Then output raw intermediate values as color (the normal as RGB, the UV as red/green, the albedo alone, the diffuse term alone, the specular term alone) one at a time. Each visualization confirms or condemns one stage of the shading math. You are turning a shader with no breakpoints into a sequence of yes/no questions answered in color.

**Bisect the scene by subtraction.** When one object in a full scene renders wrong, cut the scene down — draw only the guilty object, or draw everything *except* it. If the bug survives in isolation, it is that object's data or material; if it only appears in the full scene, the bug is an *interaction* — a shared render state left dirty by a previous draw, a depth buffer polluted by a neighbor, a blend mode not reset.

**Bisect the timeline by rewinding builds.** When the frame was fine last week and is broken now, and the failure resists localization, bisect the commit history — a `git bisect` over builds converges on the exact change that introduced the artifact, and in rendering that is often faster than reasoning about the pixels, because the guilty commit frequently names the guilty subsystem in its diff.

**Bisect the platform by diffing captures.** For platform-divergent bugs, capture the identical frame on the good and bad platforms and diff the two captures resource by resource. The divergence — a format that resolved differently, a state that defaulted differently, a resource bound on one and not the other — is the bug, and the diff hands it to you directly.

---

## The hard bugs

Every domain has its nightmares — the bugs that resist the ordinary sequence. Here is how a staff engineer corners the classic ones in rendering.

**The uninitialized / uncleared render target.** A render target or depth buffer that is not cleared each frame accumulates garbage: last frame's contents bleed through, depth comparisons go haywire, and the artifact *depends on history* — it looks different depending on what was rendered before, which makes it maddeningly non-reproducible in a single capture. Corner it by looking for the *pattern of the ghost*: if the garbage resembles a previous frame or a previous object, suspect a missing clear. Force-clear everything to a garish color at frame start; if the bug changes character, you have found an initialization gap. The single-frame capture lies about this class because the poison is cross-frame — you have to reason about frame N-1.

**The precision heisenbug (z-fighting and depth collapse).** Surfaces that fight only at certain distances or camera angles, vanishing when you zoom in to look — the act of moving the camera to inspect changes the depth precision and hides the bug. Corner it not by staring at the geometry but by interrogating the *camera*: pull up the near and far clip plane values, because depth precision is dominated by the ratio between them, and a near plane set too close collapses precision everywhere. The bug that looks like it lives in the mesh usually lives in the camera configuration. Switch to the depth visualization and confirm the precision band is starved.

**The synchronization stall that masquerades as GPU cost.** The frame is slow, the GPU timeline looks busy, and you spend days optimizing shaders — but the GPU was not *working*, it was *waiting*, stalled on a fence or a resource the CPU had not finished uploading, and the profiler painted the wait as occupancy. Corner it by reading the CPU and GPU tracks *together*: a stall shows up as one processor idle while the other holds a resource, a bubble that no shader optimization will ever fill. The tell is that shrinking the shaders does nothing to frame time — because the shaders were never the wall.

**The shader that is correct on your hardware and wrong elsewhere.** Precision differences, undefined-behavior tolerance, and driver-specific defaults mean a shader can be genuinely correct on your GPU and produce garbage on another, with no error anywhere. Corner it with validation layers first (they catch the illegal usage your driver forgave), then by diffing captures across platforms, and by distrusting anything that relies on unspecified behavior — an uninitialized value, an assumed default, a format you never pinned down. The bug is real but invisible on the machine you develop on, which is why it survives to production.

**The temporal artifact that hides in stills.** Shimmer, crawl, and flicker that are invisible the moment you pause to capture a frame — the still is perfect and the motion is broken, so your single-frame tools are blind to it by construction. Corner it by reproducing it *in motion* under the debug view modes: the mip visualization exposes texture shimmer (wrong mip selection, Rung 6), the depth view exposes flicker (z-fighting). When a bug only exists in motion, stop capturing single frames and start watching the qualitative whole-frame views while the camera moves.

---

## False trails

Some symptoms in this domain reliably point people at the wrong cause. Knowing them saves you from confidently debugging the innocent.

**"The mesh is broken" — when it is the camera.** Z-fighting, geometry poking through, things vanishing at the wrong distance — the eye blames the geometry, but the cause is almost always the near/far clip planes and the depth precision they dictate. People re-export models and rebuild meshes for hours chasing a bug that a single near-plane value would have fixed.

**"The shader math is wrong" — when the inputs are wrong.** A surface is the wrong color and the instinct is to rewrite the lighting equation, but the equation is usually fine and being fed a un-normalized normal, a texture bound to the wrong slot, or values in the wrong color space. Distrust the inputs before you touch the math; most "shader bugs" are data bugs wearing a shader's clothes.

**"The GPU is the bottleneck" — when the CPU is.** A busy-looking GPU timeline seduces teams into optimizing fragment shaders when the frame is actually CPU-bound on draw-call submission, and the GPU is idle-waiting. The frame time will not budge no matter how lean the shaders get, because the wall was never the GPU. Read bound-ness before optimizing anything.

**"It's a rendering bug" — when it is a resource-lifetime bug.** Flickering, garbage, and intermittent corruption look like rendering faults but are often a buffer or texture freed or overwritten while still in use — a lifetime and synchronization problem masquerading as a graphics problem. The tell is intermittency and dependence on timing, which pure rendering logic does not have.

**"Anti-aliasing will fix the shimmer" — when it is a mip problem.** Texture shimmer looks like an edge-aliasing problem, so people reach for more MSAA samples and watch the shimmer survive — because sparkling *texture* surfaces are a minification/mip failure (Rung 6), not an edge-coverage failure, and no amount of edge anti-aliasing touches it. Mipmaps fix it; MSAA does not.

---

## When to stop debugging

The staff-level skill is not root-causing every bug — it is knowing when *not* to. When a rendering bug is blocking a milestone build, corrupting a live game for players, or eating a demo, the job is to stabilize first and understand later. Root cause is a luxury you buy with a stable system, not a debt you pay while it burns.

**Mitigate-first triggers.** Stop root-causing and stabilize when: the bug is in front of users or a hard deadline and the root cause is not within arm's reach; a recent change introduced it and you can revert that change faster than you can understand it; or the failure is performance and you can drop a setting (shadow resolution, a post-processing pass, an LOD bias from Rung 10) to claw back budget and buy time. Rendering is unusually forgiving here — you can almost always trade a little visual quality for a lot of stability, disabling the guilty pass and shipping a slightly plainer frame that *works*.

**How to stabilize.** Roll back the offending commit if the timeline points at one. Feature-flag or disable the guilty pass — a scene without bloom or without the fancy transparency mode is a scene that ships. Drop a quality setting to escape a budget overrun. The goal is a frame that is correct-and-shippable, even if it is not the frame you wanted.

**Preserve the evidence while you stabilize — this is the part people skip.** Before you roll back or disable anything, *capture the broken frame and save it.* A frame capture of the failing state, the golden capture from the working build to diff against, the exact camera/scene/platform that reproduces it, and the frame time numbers if it is a performance fault. The bug does not go away when you disable the pass — it goes into hiding, and if you did not preserve a capture you have thrown away your only witness. The discipline is: stabilize the ship *and* pocket the evidence in the same move, so that when the pressure is off you can reopen the saved capture and root-cause it in calm instead of re-triggering a fire to study it.

The judgment that separates staff from senior here is emotional as much as technical: the willingness to ship a slightly worse frame *now* and understand the bug *later*, rather than holding a release hostage to your need to know why. Correctness of understanding is not the deliverable; a frame on screen at framerate is.

---

## See also

- [tools.md](./tools.md) — the instruments this playbook wields: frame capture, profilers, shader debugger, debug views.
- [concepts.md](./concepts.md) — the pipeline model every failure mode above maps back onto.
- [L05: Rasterization and the Depth Buffer](./lessons/L05-rasterization-and-the-depth-buffer.md) — where z-fighting and depth-test failures live.
- [L09: Shadows, Transparency, and Multi-Pass Rendering](./lessons/L09-shadows-transparency-multipass.md) — the multi-pass targets you scrub during a capture.
- [L10: The Frame as an Engineered Budget](./lessons/L10-the-frame-as-an-engineered-budget.md) — the diagnosis half of every performance fault.
- Sibling guides: [Game Performance Optimization](../game-performance-optimization/_index.md), [Browser Rendering Pipeline](../browser-rendering-pipeline/_index.md), [Three.js](../three-js/_index.md).
