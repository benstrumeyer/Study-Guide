# L09 — Shadows, Transparency, and Multi-Pass Rendering: Building a Frame From Several Frames

> **One frame is rarely one render:** every shadow, glow, and atmospheric haze in a modern game is the product of multiple distinct rendering passes stitched together — and understanding that assembly line is the difference between knowing how to draw and knowing how to *engineer* a frame.

**Tier:** Expert  ·  **Lesson handle:** Design a multi-pass frame on paper: render a shadow map, render the lit scene into an HDR offscreen target, then run a bloom plus tone-mapping post pass to the screen — naming each target and why it exists.

---

## Intuition

Imagine you are a film director shooting a movie on location. You do not shoot every scene in one continuous take with a single camera. Instead, you shoot the establishing wide shot, then the close-up, then the cutaway of the clock on the wall, and in post-production an editor assembles those clips into the single experience the audience watches. Each intermediate clip is a "render" in its own right — stored on tape, composited later.

The GPU works the same way. A single beautiful frame is almost never the output of a single rasterization pass. It is the output of a *pipeline of passes*, each one writing its results into a temporary texture — an offscreen buffer — that the next pass reads as input. The shadow on the floor is not computed while the floor is being drawn. It was computed in a completely separate pass, from the light's point of view, before the main scene was ever touched. The bloom glow around a lamp was computed after the main scene, in a separate pass that reads the main scene as a texture and smears bright pixels outward. Tone mapping — the step that squashes an astronomical range of light values down to what a monitor can display — happens last, as yet another pass.

Think of it this way: the final image you see is like a print made from several photographic negatives layered in the darkroom. Each negative was captured under different conditions. Only when you expose the paper through all of them at once do you get the full scene. A render target is the GPU's equivalent of one of those negatives.

Once you truly internalize the "pipeline of frames" mental model, the architecture of almost every modern rendering technique — deferred shading, screen-space ambient occlusion, temporal anti-aliasing, reflections, depth of field — will fall into place naturally, because they are all just variations on the same idea: render something useful into an offscreen buffer, then use that buffer as a texture in a later pass.

---

## What's Actually Happening

### Render Targets and Offscreen Buffers

At the hardware level, a *render target* is just a texture that the GPU is allowed to write to during a draw call. Normally you render to the *swapchain* — the pair (or triple) of framebuffers managed by the windowing system that actually appear on screen. But the GPU can be told, "for this draw call, write your output to this other texture instead." That texture lives in GPU memory, exactly like any other texture, and you can sample it in a subsequent draw call.

In API terms:
- **OpenGL** calls these framebuffer objects (FBOs). You attach a texture as a color attachment (and optionally a depth attachment), bind the FBO, and subsequent draws go there.
- **DirectX 11/12** calls the writing side a *render target view* (RTV) and the reading side a *shader resource view* (SRV) — two views into the same underlying texture resource.
- **Vulkan / Metal** describe this through render passes and attachments in a more explicit way, but the concept is identical.

A single render target can carry multiple data channels. A standard RGBA8 target gives you red, green, blue, and alpha, each as an 8-bit unsigned integer. But you can also use floating-point formats: RGBA16F (16-bit float per channel) or RGBA32F (32-bit float per channel). Floating-point targets are essential for HDR rendering, which we will cover shortly.

The *depth buffer* is a special render target too — it stores the depth value for every pixel and is used by the depth test to determine whether a fragment should overwrite what is already there. Many post-processing techniques read the depth buffer as a texture to reconstruct world-space positions or to apply depth-of-field effects.

### Shadow Mapping

Shadow mapping is the dominant real-time shadow technique in game rendering. It is ingeniously simple once you see the idea, and fiendishly tricky to get right in practice.

**The idea in one sentence:** render the scene from the light's point of view, saving only depth values into a texture; then, when rendering the main scene from the camera's point of view, compare each pixel's distance to the light against what the depth texture says — if the pixel is farther away than the depth texture says the closest surface is, it must be in shadow.

Here is the full procedure:

**Pass 1 — the shadow map pass.** Set the light as the camera. For a directional sun-like light, you use an orthographic projection covering the scene. For a point or spot light, you use a perspective projection from the light's position. Draw all shadow-casting geometry with an extremely simple shader that does nothing except let the depth buffer do its job. No lighting, no textures, no color output — just depth. The resulting depth texture is the *shadow map*. Typical resolutions are 1024×1024, 2048×2048, or 4096×4096 depending on quality budget.

**Pass 2 — the main render pass.** For each fragment being shaded, you need to answer: "Is this point visible from the light, or is something blocking it?" To do this, transform the world-space position of the fragment into the light's clip space (using the same view-projection matrix you used in Pass 1). That gives you texture coordinates to look up in the shadow map, plus a reference depth value. Sample the shadow map at those coordinates to get the stored depth — the depth of the *nearest surface* from the light's perspective. If the fragment's depth (distance from the light) is greater than the stored depth plus a small bias, the fragment is in shadow; multiply its lighting contribution by zero (or a soft shadow factor). Otherwise, it is lit normally.

**The bias problem.** Floating-point precision causes the stored depth and the computed depth to disagree by a tiny amount even for surfaces that should be self-lit. Without a bias offset, you get *shadow acne* — a flickering moire pattern across surfaces. Too much bias and shadows detach from their casters (*peter-panning*). Good bias values are usually tuned per-project and often made slope-dependent (surfaces at a grazing angle to the light need a larger bias).

**Softness and PCF.** A single depth sample gives you a binary in-shadow or not-in-shadow value, producing hard-edged shadows. Real shadows have penumbras — soft edges where the light source is only partially occluded. The simplest technique for softening is *Percentage Closer Filtering (PCF)*: instead of sampling the shadow map once, sample it in a grid (say 3×3 or 5×5 neighbors) and average the binary results. This produces smooth shadow edges without blurring the depth values themselves (blurring depth values would be wrong and produces incorrect results). More sophisticated techniques like *PCSS (Percentage Closer Soft Shadows)* vary the filter kernel size based on the distance from the caster to the receiver, producing shadows that are sharp near contacts and soft at distance — exactly like real penumbras.

**Cascaded shadow maps (CSM).** A single shadow map cannot cover the full depth range of a game scene without severe resolution loss. The classic solution is to divide the camera's view frustum into slices — cascades — and render a separate shadow map for each. Close objects use a high-resolution, tightly-fitted map; distant objects use a low-resolution map that covers a vast area but only needs coarse shadows anyway. Virtually every AAA game uses CSM for directional lighting.

### Alpha Blending and Blend Equations

Transparency on the GPU is handled through *alpha blending*. After the fragment shader produces an output color, instead of simply replacing what is in the render target, the GPU can blend the new value with the existing value according to a configurable equation.

The standard over-compositing blend equation is:

```
output = src_color * src_alpha + dst_color * (1 - src_alpha)
```

Where `src` is the incoming fragment and `dst` is what is already in the target. This is exactly the "painter's algorithm" composite: a semi-transparent surface with alpha 0.5 lets half of the background through and contributes half of its own color.

The blend equation is configurable. You specify:
- The source factor (what multiplies the incoming fragment color)
- The destination factor (what multiplies the existing target color)
- The blend operation (add, subtract, reverse-subtract, min, max)

Common presets:
- **Alpha blending:** src_factor = SRC_ALPHA, dst_factor = ONE_MINUS_SRC_ALPHA, op = ADD
- **Additive blending:** src_factor = ONE, dst_factor = ONE, op = ADD (used for particle fire, sparks — bright values just accumulate)
- **Multiplicative blending:** src_factor = DST_COLOR, dst_factor = ZERO (darkens whatever is underneath — used for shadows in 2D)
- **Premultiplied alpha:** src_factor = ONE, dst_factor = ONE_MINUS_SRC_ALPHA (the texture's RGB channels have already been multiplied by alpha; avoids dark halos on semi-transparent edges)

### The Transparency Sorting Problem

Here is where things get uncomfortable. Standard depth testing does not compose correctly with alpha blending. The depth test works by discarding fragments that are *behind* whatever was drawn last. If a semi-transparent object is drawn before an opaque object behind it, the opaque object will fail the depth test and never get drawn — you will see through your transparent surface into the void, not into the opaque scene behind it.

The classic solution is:
1. Draw all opaque geometry first, with depth writing enabled. This populates the depth buffer correctly.
2. Sort all transparent objects from back to front (farthest to nearest, relative to the camera).
3. Draw transparent geometry with depth *writing* disabled (depth testing still on, so transparent objects do not draw on top of each other incorrectly relative to opaque objects) and blending enabled.

This mostly works but has two failure modes. First, per-object sorting is wrong for overlapping transparent objects — two semitransparent meshes that interpenetrate will be sorted as a unit but their individual triangles are in the wrong order. Second, any dynamic scene where transparent objects move forces a re-sort every frame.

**Order-Independent Transparency (OIT).** Several techniques attempt to solve the sorting problem without sorting:

- *Depth peeling*: render the scene multiple times, each pass "peeling off" the nearest transparent layer. Correct but expensive — N layers require N passes.
- *Weighted blended OIT* (McGuire & Bavoil 2013): a hardware-friendly approximation that accumulates weighted colors and alphas in a single pass, then resolves them. Fast and works in forward rendering, but it is an approximation — it can produce errors for high-contrast overlapping transparency.
- *Per-pixel linked lists* (DirectX 11+): use UAVs (unordered access views) to build a per-pixel list of all transparent fragments, then sort and composite in a resolve pass. Correct but has high memory overhead and variable performance.

For most games, back-to-front sorting of transparent objects plus a cheap OIT approximation for edge cases is the practical answer.

### Forward vs. Deferred Rendering

**Forward rendering** is the straightforward approach: for each object, run its vertex shader and fragment shader, and in the fragment shader compute the full lighting contribution from all lights. The cost is O(objects × lights): for N lights and M surfaces visible at a pixel, the pixel might be shaded M×N times across all the geometry that touches it.

For scenes with many lights — a city with hundreds of streetlights and vehicle headlights — forward rendering's light loop gets expensive. If a pixel has 50 lights that could touch it, and the pixel is behind a closer surface (so it gets depth-tested away), you have wasted 50 lighting calculations that were discarded by the depth test.

**Deferred rendering** solves this by splitting shading into two passes. In the first pass (the *geometry pass*), you draw all opaque geometry but your fragment shader does not compute lighting — it just writes raw geometric data (position, normal, albedo, roughness, metalness, etc.) into a set of render targets called the **G-buffer** (geometry buffer). After this pass, every pixel of the G-buffer contains the surface properties of whatever is visible at that pixel, after the depth test has already resolved every occlusion. You have spent zero time lighting anything.

In the second pass (the *lighting pass*), you draw light volumes (spheres for point lights, cones for spotlights, full-screen quads for directional lights) and in the fragment shader sample the G-buffer at the current pixel to get the surface properties, then compute lighting. Crucially, by this point the depth test has already thrown away all hidden surfaces — you are only lighting pixels that are actually visible. The cost is now O(lights × affected pixels) rather than O(objects × lights × overdraw).

**G-buffer layout.** A typical G-buffer for a PBR pipeline might look like this:

| Target | Format | Contents |
|---|---|---|
| GBuffer0 | RGBA8 | Albedo (RGB) + ambient occlusion (A) |
| GBuffer1 | RGBA16F | World-space normal (RGB) + unused (A) |
| GBuffer2 | RGBA8 | Metalness (R) + roughness (G) + emissive mask (B) + unused (A) |
| Depth | D24S8 | Depth + stencil |

The normals require some care: a world-space normal has three components, each in [-1, 1], and you need more precision than 8 bits per channel provides to avoid visible shading artifacts. Hence RGBA16F or a packed encoding like oct-encoding (which maps a unit vector to a 2D point in [0,1]² losslessly representable in two 16-bit channels).

**Tradeoffs.** Deferred rendering has a significant weakness: the G-buffer has a fixed layout, so you cannot easily have different materials with radically different shading models in the same frame without adding complexity (stencil masks to select shading paths, multiple G-buffer variants). Transparency is also a problem: the G-buffer only stores the nearest surface per pixel, so you cannot defer transparent geometry — transparent objects must be rendered in a separate forward pass after deferred lighting.

*Clustered forward rendering* is a popular modern alternative that partitions the view frustum into a 3D grid of cells, bins lights into those cells on the CPU, and then in the forward fragment shader only iterates over lights in the current fragment's cell. It combines the simplicity of forward rendering with much-reduced per-fragment light costs, and it handles transparency and varying material shading models naturally.

### HDR and Tone Mapping

Every lighting calculation we have discussed so far in this guide produces linear-space colors. If you illuminate a surface with a light of intensity 1.0, you get a contribution of 1.0. If you then illuminate it with a light of intensity 10.0, you get 10.0. If you add specular highlights that are physically correct, they can easily reach 100.0 or 1000.0 for sharp reflections of bright lights.

But a standard RGBA8 render target clips everything to [0.0, 1.0]. Any value above 1.0 is clamped. You lose all the information in those bright highlights. The frame looks washed out and blown-out.

**High dynamic range (HDR) rendering** solves this by keeping your main scene render target in a floating-point format — typically RGBA16F — that can represent values far above 1.0. You render your entire lit scene into this HDR target without clamping. Now a specular highlight can be 400.0, a shadowed crevice can be 0.001, and all of that information is preserved.

But a monitor can only display values in roughly [0.0, 1.0] (even HDR monitors have a limited dynamic range compared to the mathematical range of a lit scene). You need a **tone mapping** step to compress the HDR range into a displayable range while preserving perceptual correctness.

A tone mapping operator is a mathematical function that maps [0, ∞) to [0, 1). The simplest is Reinhard:

```
mapped = hdr_color / (hdr_color + 1.0)
```

This smoothly compresses all values: 0.5 maps to 0.333, 1.0 maps to 0.5, 10.0 maps to 0.909, and infinity maps to 1.0. It preserves relative brightness in the midtones but saturates very bright values.

More sophisticated operators used in production:

- **ACES (Academy Color Encoding System) filmic tone mapping**: a fitted S-curve developed for the film industry, used extensively in games (Unreal Engine exposed a simplified ACES approximation). Produces a characteristic "filmic" look with lifted shadows and desaturated highlights.
- **Hable's Uncharted 2 tone mapper**: a hand-tuned S-curve by John Hable that gives more control over shoulder and toe. Widely referenced in game graphics talks.
- **AgX**: a newer operator (popularized in Blender) designed around scene-linear color science, producing very accurate hue preservation under extreme exposure. Increasingly appearing in real-time pipelines.

Tone mapping always happens as the very last step before output — after all post-processing, after bloom, after everything — because those effects operate in linear HDR space and would produce wrong results on non-linear tone-mapped values.

**Gamma correction.** Separate from tone mapping, monitors have a nonlinear response: they display a stored value of 0.5 at roughly (0.5)^2.2 ≈ 0.218 of peak brightness. If you store a physically-correct linear-space color and just display it, the image looks dark and washed out. You must apply gamma correction (raise values to the power 1/2.2 ≈ 0.4545) or write to an sRGB-encoded target. In a modern pipeline, you render everything in linear space and the GPU auto-converts to sRGB at output. Every texture that represents a physical color (albedo maps) must be sampled with sRGB correction; data textures (normal maps, roughness maps) must not.

### Post-Processing: Bloom, Anti-Aliasing, and SSAO

Post-processing effects are full-screen passes that read the rendered image (or ancillary buffers like depth and normals) as textures and produce modified images. They are the "color grading suite" of real-time rendering.

**Bloom.** In real life, very bright lights cause a glow visible around them — a physical effect of light scattering through the lens system of your eye (and camera lenses). Bloom simulates this.

The canonical implementation:
1. *Thresholding:* sample the HDR render target and extract only pixels whose brightness exceeds a threshold (e.g., luminance > 1.0). Write these to a smaller render target. This is the "bright pass."
2. *Blur:* apply a large Gaussian blur (or, more efficiently, several iterations of progressively-downsampled blurs) to the bright-pass target. The multiple-scale approach produces a natural wide bloom rather than a single-radius glow and is how implementations like the "dual-kawase" bloom or the popular "13-tap blur" work in engines like Unreal.
3. *Composite:* add the blurred bright-pass result back on top of the HDR scene buffer before tone mapping. Because both are in linear HDR space, the addition is physically correct.

Running bloom before tone mapping is important: if you tone-map first and then add bloom, you are adding values in a nonlinear perceptual space and the bright halos will look dimmer and incorrect.

**Anti-aliasing.** The aliasing problem — jagged edges on geometry — is a consequence of sampling the scene at discrete pixel positions. Several techniques exist:

- *MSAA (Multisample Anti-Aliasing)*: the GPU evaluates coverage and depth at multiple sub-pixel sample positions per pixel, but runs the fragment shader fewer times. It handles geometric edges well but does not help with shader aliasing (temporal variation in specular highlights) and has high bandwidth costs in deferred pipelines because you must resolve all G-buffer channels.
- *FXAA (Fast Approximate Anti-Aliasing)*: a post-processing filter that detects edges by looking at luminance contrast in the final image and blurs along them. Very cheap, works in a single pass, but blurs the entire image slightly and can miss features that don't produce luminance contrast.
- *TAA (Temporal Anti-Aliasing)*: accumulates information across multiple frames. Each frame renders with a sub-pixel jitter offset, and the results of many frames are blended together using motion vectors (from the velocity buffer) to reproject previous frames onto the current camera position. TAA is very effective — it is the dominant technique in AAA games — but introduces ghosting artifacts when motion vectors are incorrect and requires careful handling for transparent and skinned objects.
- *DLSS / FSR / XeSS*: machine-learning or spatial upscaling techniques that render at a lower resolution and intelligently reconstruct a higher-resolution image. These are becoming standard; they effectively combine upscaling with anti-aliasing and can dramatically reduce the rendering cost of a frame.

**SSAO (Screen-Space Ambient Occlusion).** Ambient occlusion captures how much of the ambient (indirect) light is blocked at a surface by nearby geometry — crevices and corners should be darker than open surfaces. Computing true AO requires ray tracing or expensive precomputation.

SSAO approximates it in screen space using only the depth buffer (and optionally the normal buffer). The algorithm:
1. For each pixel, sample depth values at N random positions in a hemisphere around the pixel's reconstructed world position.
2. Count how many of those sample positions are inside geometry (their depth is greater than what the depth buffer records at that screen-space location).
3. The ratio of occluded samples is the AO factor — multiply it into the ambient lighting term.

SSAO is fast and dynamic (works on any geometry, updates every frame) but has characteristic artifacts: halos around objects at depth discontinuities, and missing occlusion from off-screen geometry (it can only see what the camera sees). *HBAO (Horizon-Based AO)* and *GTAO (Ground Truth AO)* are improved variants with better physical accuracy and fewer artifacts.

---

## The Multi-Pass Mental Model

At this point, you should be seeing a pattern. Every technique described in this lesson follows the same structure:

1. **Declare a render target** — a texture to write into.
2. **Issue draw calls** with that target bound, writing specific data into it.
3. **Bind that target as a texture** in a subsequent pass and use its data.
4. **Repeat** until you have produced the final image.

The final image is the terminal sink — it gets written to the swapchain (the screen's back buffer) and presented.

Here is what a typical modern frame looks like, start to finish, at a high level:

```
Shadow map pass (per light cascade)
  → writes: ShadowMap_0, ShadowMap_1, ShadowMap_2 (depth-only targets)

Geometry pass (deferred)
  → reads: scene meshes, textures
  → writes: GBuffer_Albedo, GBuffer_Normal, GBuffer_Material, GBuffer_Depth

SSAO pass
  → reads: GBuffer_Depth, GBuffer_Normal
  → writes: SSAO_Target (R8 single-channel)

Lighting pass
  → reads: GBuffer_Albedo, GBuffer_Normal, GBuffer_Material, GBuffer_Depth,
           SSAO_Target, ShadowMap_0/1/2, sky/IBL probes
  → writes: HDR_Color (RGBA16F)

Transparent geometry pass (forward)
  → reads: HDR_Color, GBuffer_Depth
  → writes: HDR_Color (blended on top)

Bloom bright-pass
  → reads: HDR_Color
  → writes: Bloom_Bright (RGBA16F, half resolution)

Bloom blur (multiple iterations at decreasing resolution)
  → reads: Bloom_Bright, Bloom_Mip1, Bloom_Mip2, ...
  → writes: Bloom_Mip1, Bloom_Mip2, Bloom_Result

TAA resolve
  → reads: HDR_Color, History_Buffer (previous frame), Velocity_Buffer
  → writes: TAA_Output (RGBA16F)

Tone mapping + gamma + final composite
  → reads: TAA_Output, Bloom_Result (added before tone map)
  → writes: Swapchain_BackBuffer (final output to screen)
```

```mermaid
flowchart TD
    Shadow["Shadow map pass<br/>writes ShadowDepth"] --> Lighting
    Geometry["Geometry pass<br/>writes GBuffer Albedo, Normal, Material, Depth"] --> SSAO
    Geometry --> Lighting
    SSAO["SSAO pass<br/>writes SSAO_Target"] --> Lighting
    Lighting["Lighting pass<br/>writes HDR_Color"] --> Transparent
    Transparent["Transparent pass<br/>blends onto HDR_Color"] --> Bloom
    Transparent --> TAA
    Bloom["Bloom bright-pass + blur<br/>writes Bloom_Result"] --> Tonemap
    TAA["TAA resolve<br/>writes TAA_Output"] --> Tonemap
    Tonemap["Tone map + composite"] --> Swapchain["Swapchain back buffer"]
```
*The same pipeline as a dependency graph: each pass is a node, each arrow a render target flowing from producer to consumer.*

Every arrow is "the output of this becomes the input of that." The frame is a directed graph of render passes, and each node in that graph has a clearly defined purpose and format.

---

## The Workflow (copy this)

Use this procedure whenever you are designing a new rendering feature or auditing an existing frame:

1. **Name every render target you need.** For each one, ask: What data does this store? What pixel format does it need? What resolution? (Full-screen? Half? Quarter? Fixed texture size?)

2. **Identify the producer pass for each target.** Who writes to this texture, and when? What draw calls are issued? What shader runs?

3. **Identify the consumer passes for each target.** Who reads this texture, and in what subsequent pass? Make sure the producer always runs before its consumers.

4. **Check format compatibility.** A shadow map needs a depth format (D16, D24, D32F). An HDR color target needs a floating-point format (RGBA16F). A G-buffer normal needs enough precision (RGBA16F or packed encoding). An SSAO factor is a single channel (R8 or R16F). Match the format to the data.

5. **Track bandwidth and memory.** Every render target you add costs memory bandwidth (writing and reading it) and GPU memory. At full resolution, an RGBA16F target is 8 bytes per pixel — 15.0 MB for a 1440p frame. A G-buffer with four such targets is 60 MB just for the pixel data, plus depth. Ask whether each target is earning its keep.

6. **Check for feedback loops.** A pass cannot read from and write to the same texture simultaneously (the GPU forbids this; the results are undefined). If you need a blur that reads from texture A and writes to texture A, you need a ping-pong pair (A and B, alternating read/write roles each iteration).

7. **Verify the order-of-passes dependency chain.** Draw it as a directed acyclic graph. If you find a cycle, you have a design problem.

8. **Profile before optimizing.** GPU frame capture tools (RenderDoc, PIX on Windows, Xcode GPU Frame Debugger on Apple platforms, NSight on NVIDIA) let you step through every pass in a frame and see the content of every render target at every stage. Use them. Do not guess where the bottleneck is.

---

## Produce the Artifact

Your lesson handle is: **Design a multi-pass frame on paper that renders a shadow map, renders the lit scene into an HDR offscreen target, and runs a bloom plus tone-mapping post pass to the screen — naming each target and why it exists.**

Do this now. Get a piece of paper (or open a text file) and draw a box for each pass, with arrows showing which targets flow between them.

**Step 1: The shadow map pass.**

Draw a box labeled "Shadow Map Pass." It writes to one target. Name it `ShadowDepth` and note:
- Format: D32F (32-bit float depth, or D16 if memory is tight)
- Resolution: 2048×2048 (or 4096×4096 for high quality)
- Why it exists: Stores the depth of every surface as seen from the directional light. The main lighting shader will sample this to determine whether each pixel is in shadow.

**Step 2: The lit scene pass.**

Draw a box labeled "Main Scene Pass." It reads from `ShadowDepth`. It writes to two targets. Name them:
- `HDR_Color` — Format: RGBA16F. Resolution: screen resolution (e.g., 1920×1080). Why it exists: Holds the physically-computed, linearly-lit color of each pixel. Floating-point format is required because lighting values can greatly exceed 1.0 and we must not lose that information before tone mapping.
- `SceneDepth` — Format: D24 (shared depth/stencil). Resolution: screen resolution. Why it exists: Used by the depth test to ensure correct overdraw ordering. Also potentially readable in later post passes (SSAO, depth of field, etc.).

Write a note on the Main Scene Pass box: "Full lighting computation per pixel, including shadow lookup into ShadowDepth, PBR BRDF, sky lighting."

**Step 3: The bloom pass.**

Draw two boxes: "Bloom Bright-Pass" and "Bloom Blur."

Bloom Bright-Pass:
- Reads: `HDR_Color`
- Writes: `Bloom_Bright` — Format: RGBA16F, resolution half-screen (960×540). Why it exists: Extracts only the pixels that exceed a brightness threshold. Running bloom on the full image would be too slow; working at half-resolution is a common compromise that is barely perceptible.

Bloom Blur (you may draw this as one box or several for the mip chain):
- Reads: `Bloom_Bright`
- Writes: `Bloom_Result` — Format: RGBA16F, same or varying resolution. Why it exists: The blurred bright pixels are what create the visible glow halo around bright light sources. The blur must happen in linear HDR space.

**Step 4: The tone mapping and final composite pass.**

Draw a box labeled "Tone Map + Composite." It reads from `HDR_Color` and `Bloom_Result`. It writes to `Swapchain_BackBuffer` (the screen).
- Why HDR_Color + Bloom_Result? First the bloom is additively composited onto the HDR scene: `final_hdr = HDR_Color + Bloom_Result`. Then the ACES (or Reinhard, or Hable) tone mapping operator compresses that value into [0,1]. Then gamma/sRGB correction is applied. Then the result is written to the swapchain back buffer.
- Why does this happen last? Because tone mapping is a nonlinear operation — once you apply it, you cannot correctly apply additive bloom or linear-space math afterward. Everything in HDR linear space first; tone map once, at the very end.

**Check your diagram.** You should have four named targets (`ShadowDepth`, `HDR_Color`, `SceneDepth`, `Bloom_Bright`, `Bloom_Result`) and four passes. Every arrow should point from an earlier pass to a later one — no cycles. Each target should have a clearly stated format and reason for existing.

If you can explain *why* each target must exist in the format you chose — not just what it contains but *why floating-point*, *why that resolution*, *why that bit depth* — you have genuinely understood the lesson.

---

## Pitfalls

**1. Rendering transparent objects into the deferred G-buffer.**
Deferred rendering only stores one surface per pixel. Semi-transparent geometry cannot be deferred — the G-buffer cannot hold both the transparent surface and the opaque surface behind it.
*Fix:* Render transparent objects in a separate forward pass after the deferred lighting pass, compositing them on top of the HDR_Color target with alpha blending.

**2. Applying tone mapping before bloom.**
If you tone-map the scene first and then add bloom, the values you add are in a nonlinear, already-clamped space. The glow will look dim and the math will be wrong.
*Fix:* Composite bloom (additively) onto the HDR target first, then apply the tone mapping operator once on the combined result.

**3. Ignoring shadow map bias, leading to acne or peter-panning.**
A fixed bias value that works for one light angle or scene scale will break in others.
*Fix:* Use a slope-scale bias (DirectX: `DepthBias` + `SlopeScaledDepthBias`; OpenGL: `glPolygonOffset`) that automatically scales bias with the surface's angle to the light. Tune per scene, and consider receiver-side normal offset biasing (push the shadow comparison point slightly in the normal direction of the receiver surface) for the cleanest results.

**4. Blurring the shadow map itself (rather than using PCF).**
Some beginners try to soften shadows by blurring the depth values in the shadow map texture. This is wrong — comparing a blurred depth value against a real depth value produces incorrect results.
*Fix:* Keep the shadow map depth values sharp. Soften by averaging multiple binary shadow comparisons (PCF) or use a dedicated technique like VSM (Variance Shadow Maps), which stores depth moments rather than depth values and allows linear filtering.

**5. Using an 8-bit render target for HDR color accumulation.**
If you accumulate lighting into an RGBA8 target, you clip anything above 1.0 and introduce 8-bit quantization errors throughout the lighting math.
*Fix:* Use RGBA16F for any render target that stores lighting results. The memory cost is 2× an RGBA8 target but the quality difference is massive.

**6. Reading from and writing to the same render target in one pass (feedback loops).**
This is undefined behavior — the GPU may use cached reads that haven't received the latest writes, or vice versa.
*Fix:* Use a ping-pong pair of textures for iterative operations like blurs. Write to texture B while reading from A, then swap references.

**7. Forgetting to clear render targets before use.**
If you reuse render targets frame to frame (which you should, to avoid allocating every frame), last frame's data lingers in the target.
*Fix:* Issue a clear command before each pass that uses a target, or verify that the pass writes every pixel (a full-screen quad always covers everything). Depth targets especially need clearing to 1.0 (or 0.0 in reverse-Z configurations) before each frame.

**8. Sorting transparent objects by object origin rather than by nearest/farthest point.**
Large transparent meshes — curtains, smoke volumes — have origin points that don't represent their extent. Sorting by origin puts them in the wrong order.
*Fix:* Sort by the depth of the farthest point of the bounding box from the camera (for back-to-front), or use a screen-space OIT technique that doesn't require sorting.

---

## Terms Used

- **Render target:** A GPU texture configured to receive the output of draw calls. Can be used as a regular texture (shader resource) in subsequent passes.

- **Offscreen buffer:** A render target that is not the display framebuffer — used as an intermediate computation step.

- **Swapchain:** The pair (or more) of framebuffers that are alternately rendered to and displayed, managed by the windowing/display system. Presenting the swapchain puts the rendered image on screen.

- **Framebuffer object (FBO):** OpenGL's API object for configuring which textures serve as color and depth attachments for draw calls.

- **Render target view (RTV) / Shader resource view (SRV):** DirectX concepts — two different ways to access the same texture resource, as a write-target or as a read-only sampled texture respectively.

- **Shadow map:** A depth texture rendered from the light's point of view, used to determine which pixels are in shadow during the main render pass.

- **Shadow acne:** Self-shadowing artifacts caused by floating-point precision mismatches in shadow map comparisons; fixed with depth bias.

- **Peter-panning:** Shadows that visually detach from their casters, caused by excessive depth bias.

- **PCF (Percentage Closer Filtering):** A shadow softening technique that averages multiple binary shadow comparisons in a neighborhood, producing smooth penumbras without blurring depth values.

- **CSM (Cascaded Shadow Maps):** A technique that renders multiple shadow maps at different resolutions covering different depth ranges of the camera frustum, balancing shadow quality across near and far distances.

- **Alpha blending:** GPU operation that composites an incoming fragment over the existing render target value using a configurable blend equation.

- **Premultiplied alpha:** A texture encoding where RGB channels have already been multiplied by the alpha channel. Avoids dark halos on semi-transparent edges when used with the correct blend equation.

- **OIT (Order-Independent Transparency):** Any transparency technique that produces correct results without sorting geometry back-to-front.

- **Weighted blended OIT:** A fast approximate OIT technique that accumulates weighted colors in a single pass; correct for low-contrast cases but approximate.

- **Forward rendering:** A rendering approach where lighting is computed per-object in the fragment shader during the main geometry pass.

- **Deferred rendering:** A two-pass approach: geometry data is written to a G-buffer in the first pass, and lighting is computed per-pixel from that G-buffer in the second pass, after depth culling has resolved all overdraw.

- **G-buffer (Geometry buffer):** The set of render targets used in the deferred geometry pass to store surface properties (albedo, normal, roughness, metalness, depth) for later shading.

- **HDR (High Dynamic Range) rendering:** Rendering into floating-point targets that preserve light values above 1.0, enabling physically-accurate bright highlights and shadow detail.

- **Tone mapping:** A post-process step that compresses the full dynamic range of HDR linear light values into the [0, 1] range suitable for display.

- **ACES:** Academy Color Encoding System; a standardized color pipeline and widely-used filmic tone mapping curve.

- **Gamma correction / sRGB:** The process of converting linear-space light values into the nonlinear encoding expected by standard monitors.

- **Bloom:** A post-processing effect that blurs bright pixels and additively composites the result, simulating light scattering in lenses and eyes.

- **Bright-pass:** The first step of bloom, which extracts pixels above a luminance threshold.

- **FXAA:** Fast Approximate Anti-Aliasing; a post-process edge-detection filter that smooths jagged geometry edges in a single cheap pass.

- **MSAA:** Multisample Anti-Aliasing; a hardware technique that evaluates coverage and depth at multiple sub-pixel positions, reducing geometric edge aliasing.

- **TAA (Temporal Anti-Aliasing):** Accumulates sub-pixel samples across multiple frames using motion vectors, producing very high-quality results but requiring robust ghosting mitigation.

- **SSAO (Screen-Space Ambient Occlusion):** A post-process technique that approximates ambient occlusion by sampling depth values in a hemisphere around each pixel.

- **Post-processing:** Any rendering pass that reads the completed (or partially completed) rendered image as a texture and produces a modified image — bloom, AO, TAA, tone mapping, color grading.

- **Ping-pong buffers:** A pair of render targets used alternately as read-source and write-destination across multiple iterations of a pass (e.g., blur iterations) to avoid feedback loops.

- **Bandwidth:** The rate of data transfer to and from GPU memory. Render targets impose bandwidth costs when written and when read; large G-buffers and many full-screen passes are significant bandwidth consumers.

- **Clustered forward rendering:** A forward rendering variant that bins lights into a 3D screen-space grid, limiting the per-fragment light iteration to only lights in the current cell.

---

## Going Deeper

Before moving to the final rung, practice these:

- **Implement a minimal shadow mapping pipeline** in any API or engine. Tune the bias until you eliminate acne without peter-panning. Then add PCF and watch the edges soften. Nothing will make shadow mapping click faster than having tuned it by hand.

- **Use a GPU frame capture tool** (RenderDoc is free and works with OpenGL, Vulkan, and DirectX; PIX is the DirectX/Xbox tool; Xcode's GPU debugger covers Metal) to walk through a real game's frame. Watch how the G-buffer fills up in the geometry pass. Count the render targets. Look at what bloom looks like before and after blurring. Seeing the real passes is far more instructive than any diagram.

- **Experiment with tone mapping curves.** Drop the Reinhard, ACES, and Hable formulas into a shader and compare them side by side on an HDR render. Notice how they handle highlights, midtones, and shadows differently. Understand *why* you might choose one over another for a given art style.

- **Read John Hable's "Filmic Tonemapping for Real Games" blog post** — it remains one of the clearest explanations of the practical decisions involved in tone mapping for games.

- **Read Morgan McGuire and Louis Bavoil's "Weighted Blended Order-Independent Transparency" paper** — it is readable, short, and explains exactly why sorting fails and how their approximation works.

- **In your engine of choice, enable and disable deferred rendering** and observe the frame structure change in a GPU capture tool. Notice what happens to transparent objects. This is one of the most educational experiments you can do as an intermediate graphics programmer.

---

You now understand that a rendered frame is not a single computation but a carefully orchestrated graph of passes, each writing into a temporary buffer that the next reads. Shadows require their own pass from the light's viewpoint. Physically-accurate lighting requires HDR targets that preserve values far above what a monitor can display. Bloom works in that linear HDR space before tone mapping compresses it for display. Deferred rendering restructures the whole frame to separate geometry data capture from lighting computation. Every feature exists in its specific slot in the pipeline for a reason, and every render target earns its bandwidth cost.

The next rung — **The Frame as an Engineered Budget** — takes this assembly-line view and asks: how much does each pass actually cost, and how do you make decisions when you have sixteen milliseconds to produce a frame and nineteen milliseconds worth of effects? You will learn to think in draw call counts, fill rate, vertex throughput, bandwidth ceilings, and GPU pipeline stages — the engineering vocabulary that turns knowledge of techniques into the ability to ship a game at 60 fps. Everything you have built in this lesson becomes material for the budget conversation: shadow cascades cost shadow map passes; SSAO costs a full-screen depth-read pass; deferred rendering costs G-buffer bandwidth. Understanding what you built in L09 makes you ready to decide *when it is worth building it at all*.
