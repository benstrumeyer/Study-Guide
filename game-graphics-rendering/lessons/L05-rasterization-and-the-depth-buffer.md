# L05 — Rasterization and the Depth Buffer: Turning Triangles Into Pixels That Know Their Place

> **The GPU's most fundamental trick**: converting math (triangles floating in clip space) into colored squares on a screen, then using a second grid of numbers to ensure that whichever object is closest always wins — no sorting required.

**Tier:** Intermediate  ·  **Lesson handle:** Walk a single projected triangle through rasterization, then explain how the depth buffer lets the GPU draw objects in any order yet still show the nearest surface at each pixel.

---

## Intuition

Imagine you are a mapmaker given a stack of transparent acetate sheets, each one painted with part of a landscape. Mountains on one sheet, trees on another, a river on a third. You want to produce a single finished map showing the correct overlap — whatever is in front should hide whatever is behind.

The naive approach: sort the sheets from furthest to nearest, then lay them on top of each other. Problem: that only works if the sheets do not overlap in depth. If the mountain base is behind the river but the mountain peak is in front of it, no single ordering of whole sheets is correct. Sorting triangles has the same flaw. Partial overlaps in depth — triangles that interpenetrate — cannot be resolved by sorting alone.

Now imagine a different strategy. You set aside the stack entirely and instead grab a fresh sheet of paper. You write the number 999 in every single square of a grid drawn over the paper — representing "the furthest possible distance." Then you go through every shape on every acetate sheet, one patch of color at a time, and ask: is this patch of color closer than whatever number I currently have in this grid square? If yes, paint the color, and update the number. If no, discard the patch and move on.

When you are done, every square holds the color of the nearest thing that covered it, automatically, with no sorting. That sheet of numbers is the depth buffer. The patch-by-patch process of deciding which squares a shape covers is rasterization.

This lesson is about how those two things work together and why the GPU is built specifically to do them at enormous scale.

---

## What's Actually Happening

### The Pipeline So Far

By the end of L04, you understand that the vertex shader has transformed every vertex of every triangle from its local coordinate system through world space, view space, and finally into clip space. The hardware then performs the perspective divide, converting clip-space positions into Normalized Device Coordinates (NDC): a cube where X and Y run from −1 to +1, and Z runs from 0 to 1 (in Direct3D/Vulkan/Metal conventions) or −1 to +1 (in OpenGL conventions before remapping).

The viewport transform then maps NDC into window coordinates — actual pixel positions on the screen. After that handoff, rasterization begins.

The four major stages that follow vertex shading, in order, are:

1. **Rasterization** — determine which pixels a triangle covers and generate a fragment for each
2. **Fragment shading** (also called pixel shading in some APIs) — compute the color of each fragment
3. **Output merge** (also called the render output stage, ROP stage, or blending stage) — decide whether each fragment survives and write the winner into the framebuffer

The depth buffer is primarily a tool of the output merge stage, though depth information is produced during rasterization and carried through by each fragment.

### What Is a Fragment?

A **fragment** is a candidate for a pixel. The word "candidate" is important. The rasterizer generates one fragment for every pixel that a triangle overlaps. But multiple triangles might overlap the same pixel, generating multiple fragments for it. Only one fragment ultimately writes its color to that pixel's slot in the color buffer. The others are discarded. The depth test is what decides which one wins.

Think of fragments as pending job tickets. Each ticket says: "I want to write a color to pixel (213, 407). My color is this, and my depth is that." The output merge stage processes all the tickets for a given pixel and accepts only the one from the nearest surface.

### How the Rasterizer Covers a Triangle

After the viewport transform, the rasterizer knows three 2D points — the screen-space positions of the triangle's three vertices. Its job is to find every pixel whose center falls inside (or on the shared edge of) that triangle.

The standard approach used in GPU hardware is the **edge function test**, sometimes called the half-space test or the Pineda algorithm (after its 1988 inventor Juan Pineda). Here is the idea:

Each of the three edges of a triangle divides the infinite screen plane into two half-planes — one "inside" the triangle, one "outside." A point is inside the triangle if and only if it is on the inside half-plane of all three edges simultaneously.

For an edge from vertex A to vertex B, the edge function at a point P is:

```
E(P) = (B.x - A.x) * (P.y - A.y) - (B.y - A.y) * (P.x - A.x)
```

This is the cross product of the edge direction vector with the vector from A to P. Its sign tells you which side of the edge P is on. If you evaluate this for all three edges and all signs match (all positive for a counter-clockwise triangle), the point is inside.

The GPU doesn't test every pixel on screen — it first computes a bounding box around the triangle, then tests only the pixels inside that box. For a small triangle this bounding box is tight. For a large fullscreen quad, it covers most of the screen.

Modern GPUs process pixels in small square tiles (commonly 2×2 or 4×4 pixels at a time, called a **quad**) because doing so allows them to compute partial derivatives — how quickly a value changes across neighboring pixels — which is needed later for things like texture level-of-detail selection.

### Attribute Interpolation: Colors Don't Live at Corners

Vertices carry data: position, but also texture coordinates, normals, colors, and any other values your vertex shader outputs. When the rasterizer generates a fragment at some point inside the triangle, it needs values for all those attributes at that interior point. The vertices only defined values at the corners.

The solution is **barycentric interpolation**. Every interior point of a triangle can be expressed as a weighted combination of its three vertices:

```
P = α * V0 + β * V1 + γ * V2
  where α + β + γ = 1, and α, β, γ ≥ 0
```

The weights α, β, γ are called **barycentric coordinates**. They have an elegant geometric meaning: α is the fraction of the triangle's total area that lies in the sub-triangle formed by P, V1, and V2 (i.e., the sub-triangle opposite V0). The weight is highest near the vertex it belongs to and fades to zero at the opposite edge.

Any per-vertex attribute — say, a texture coordinate (u, v) — can be interpolated across the triangle's surface the same way:

```
uv_at_P = α * uv0 + β * uv1 + γ * uv2
```

This is what makes smooth color gradients, smooth normals for lighting, and continuous texture mapping possible. The rasterizer computes barycentric coordinates for every fragment and the hardware uses them automatically to interpolate every `varying` (GLSL) or interpolated input (HLSL) from your vertex shader output into your fragment shader input.

**Important wrinkle — perspective-correct interpolation**: Barycentric coordinates computed in 2D screen space are not quite right for 3D scenes. A straight railroad track stretching into the distance should have evenly spaced ties when viewed in 3D, but if you naively interpolate in screen space the ties bunch up near the horizon because perspective compression is not accounted for. GPUs automatically perform **perspective-correct interpolation** by dividing through by the interpolated reciprocal of the clip-space W component. You almost never have to think about this — the hardware handles it — but knowing it exists explains why older software renderers (like early Quake on the CPU) had warping textures on large polygons when they took shortcuts.

### The Depth Buffer

The depth buffer (also called the Z-buffer) is a 2D array of floating-point or fixed-point values, one per pixel, matching the resolution of your color buffer. Before rendering begins, it is cleared to the maximum depth value (1.0 in [0,1] conventions, representing the far plane). During rendering, every fragment carries a depth value interpolated from the triangle's vertices, just like any other attribute.

When a fragment arrives at the output merge stage, the GPU performs the **depth test**:

1. Read the current depth value stored at this pixel's slot in the depth buffer.
2. Compare the fragment's depth against the stored value using the **depth comparison function** (by default: `LESS` — the fragment passes if its depth is less than what's stored, meaning it's closer to the camera).
3. If the fragment passes: write its color to the color buffer and update the depth buffer with the fragment's depth value.
4. If the fragment fails: discard the fragment. The color buffer is not touched.

That's it. The rule is simple: only the nearest survivor writes. Because the depth buffer is updated as rendering proceeds, later-drawn geometry automatically competes with whatever was already there.

The profound consequence: **you can draw triangles in any order**. There is no need to sort by depth. A triangle drawn first will correctly be hidden by a closer triangle drawn later, because the closer triangle's fragment will have a smaller depth value and will pass the `LESS` test, overwriting both the color buffer and the depth buffer. A fragment that arrives from a farther-away surface after a closer one was already written will fail the test and be discarded silently.

This is one of the landmark algorithmic insights of real-time computer graphics. The Z-buffer was independently invented by Wolfgang Straßer and Edwin Catmull around 1974 and has been the dominant hidden-surface removal algorithm in real-time rendering ever since.

### Depth Precision and Z-Fighting

Depth values are stored with limited precision. In older hardware this was typically a 16-bit integer; modern hardware uses 24-bit fixed-point (packed with an 8-bit stencil buffer in the common `D24S8` format) or 32-bit floating-point.

The distribution of precision across the depth range is not uniform when using the standard perspective projection matrix. The perspective divide compresses a large range of real-world depths into the [0, 1] NDC range in a nonlinear way: there is relatively high precision near the near plane and very little precision near the far plane. This is why setting your near plane to a very small value (say, 0.001 units) is dangerous — it starves the precision away from the middle of your scene.

**Z-fighting** is the visual artifact that occurs when two surfaces are at nearly the same depth. The depth buffer does not have enough precision to consistently pick a winner, so different pixels, or the same pixel on different frames, flip between the two surfaces. The result is a shimmering, flickering pattern. The fix is to keep surfaces geometrically separated or use polygon offset to nudge one surface slightly.

**Reverse-Z** is a technique used in modern engines (Unreal Engine uses it by default, for example) that flips the depth range so 1.0 is at the near plane and 0.0 is at the far plane, using a `GREATER` comparison function. Combined with 32-bit floating-point depth buffers, this dramatically improves precision distribution because floating-point numbers have more precision near zero, and with reverse-Z, near-camera geometry maps to values near zero.

### Back-Face Culling

Before a triangle even reaches the rasterizer, the GPU can discard it entirely if it is facing away from the camera. This is **back-face culling**.

Recall that we define triangle vertex winding order — typically counter-clockwise for front-facing triangles in OpenGL and Vulkan; clockwise in some D3D conventions. After the viewport transform, the rasterizer can compute the signed area of the projected triangle. A positive signed area indicates the winding is counter-clockwise (front-facing); negative indicates clockwise (back-facing). If back-face culling is enabled and the triangle is back-facing, it is discarded before any fragments are generated.

This is a significant win: for a typical closed solid mesh, exactly half the triangles face away from the camera at any given moment. Culling them halves the rasterization and fragment shading work for free.

Back-face culling works because the interior of a closed solid is never visible. A sphere's back hemisphere would always be occluded by its front hemisphere. The depth buffer would catch those back-facing fragments anyway, but culling them earlier is cheaper than generating, shading, and then depth-testing thousands of doomed fragments.

When you should turn back-face culling off: double-sided surfaces (a piece of paper that you can flip over and read from both sides), thin sheets of geometry like leaves or cloth where both sides should be visible.

### The GPU as a Massively Parallel Rasterization Machine

A modern GPU is architecturally designed for exactly this workload. Where a CPU has a handful of powerful cores optimized for sequential, branchy code, a GPU has thousands of small shader processors organized into groups (NVIDIA calls them warps of 32 threads; AMD calls them wavefronts of 64; the sizes vary by architecture). All threads in a group execute the same instruction in lockstep.

This maps perfectly to fragment shading: every fragment for a triangle is running the same shader program (your fragment shader), just with different input values. The GPU dispatches potentially thousands of fragments simultaneously, all running the same code in parallel. The depth test at the end is similarly parallelized — each pixel's test is independent of every other pixel's test.

The rasterizer itself is fixed-function hardware, not programmable. It is a dedicated circuit wired to compute edge functions and interpolate attributes extremely fast. You do not write code for it — you configure it (triangle topology, winding order, fill mode, scissor rect, viewport bounds) and feed it vertices. The programmable part is the vertex shader (before) and the fragment shader (after).

The depth test and color write are also largely fixed-function (handled by the ROP — Render Output Unit — hardware), though you configure the comparison function, write masks, and blending parameters through API state.

This specialization is why the GPU is so much faster at rendering than the CPU: the fixed-function rasterizer generates fragments faster than any general-purpose processor could, and the massively parallel shader cores process them all simultaneously.

### Early-Z and Depth Pre-Passes

An optimization that falls naturally out of the depth buffer concept is the **depth pre-pass** (also called a z-prepass). Instead of drawing all geometry once with full shading, you draw it twice:

1. First pass: draw all geometry with the cheapest possible shader (no texture sampling, no lighting — just output the depth). This populates the depth buffer with correct values for the entire scene.
2. Second pass: draw all geometry with full shading, but change the depth test function to `EQUAL` (or configure it to not write depth, only test). Now any fragment whose depth does not exactly match what was established in the first pass is discarded before the expensive fragment shader runs.

The benefit: the expensive fragment shader only runs for fragments that will actually survive and contribute to the final image. Fragments occluded behind other geometry are killed early — at the depth test — rather than after you have paid for a full lighting calculation.

**Early-Z rejection** is a related hardware feature that some GPUs support even without an explicit pre-pass. If the GPU can determine from the depth buffer that an entire tile of pixels is already fully covered by closer geometry, it can reject the entire tile of incoming fragments before they even reach the fragment shader. This requires that the fragment shader does not modify the depth value (a shader that writes `gl_FragDepth` manually breaks early-Z because the hardware cannot know the final depth before running the shader).

---

## The Workflow (copy this)

Follow these steps when working through rasterization concepts or debugging a rendering problem:

1. **Confirm the input triangle is in screen space.** The rasterizer works in window coordinates (pixels). Before worrying about rasterization, verify that your transforms are correct through clip space, NDC, and viewport mapping (L04 material).

2. **Compute the bounding box.** Find the minimum and maximum X and Y of the three screen-space vertices. Only pixels within this box are candidates.

3. **Evaluate edge functions for candidate pixels.** For each pixel center in the bounding box, compute the three edge functions. Check their signs. If all three match the expected sign for the winding order, the pixel is inside the triangle and becomes a fragment.

4. **Compute barycentric coordinates.** Normalize the edge function values by the total signed area of the triangle. These are your α, β, γ weights.

5. **Interpolate attributes.** Multiply each vertex attribute by its barycentric weight and sum. For depth: `depth = α * z0 + β * z1 + γ * z2`. Apply perspective correction (divide by interpolated 1/W).

6. **Run the fragment shader.** Each fragment runs your shader with the interpolated inputs. The shader outputs a color (and optionally a modified depth).

7. **Depth test at the output merge stage.** Compare the fragment's depth against the depth buffer value at that pixel. If it passes (e.g., `fragment_depth < stored_depth`), write the color to the color buffer and the new depth to the depth buffer. Otherwise, discard.

8. **Repeat for all triangles.** Because the depth buffer persists across all draws, order does not matter for correctness.

---

## Produce the Artifact

Work through this exercise on paper or in a simple spreadsheet. The goal is to internalize the mechanism, not produce production code.

**Setup:** Suppose you have a single triangle with three vertices at these screen-space positions (after all transforms). The screen is 800×600.

```
V0 = (100, 200)  depth = 0.3
V1 = (300, 100)  depth = 0.5
V2 = (200, 400)  depth = 0.2
```

**Step 1 — Bounding box:**
Min X = 100, Max X = 300. Min Y = 100, Max Y = 400.
You will test all pixels with centers in X ∈ [100, 300], Y ∈ [100, 400].

**Step 2 — Pick a test pixel:**
Try P = (200, 250). Is it inside the triangle?

Compute the three edge functions:
```
E01(P) = (V1.x - V0.x)*(P.y - V0.y) - (V1.y - V0.y)*(P.x - V0.x)
       = (300-100)*(250-200) - (100-200)*(200-100)
       = 200*50 - (-100)*100
       = 10000 + 10000 = 20000   (positive)

E12(P) = (V2.x - V1.x)*(P.y - V1.y) - (V2.y - V1.y)*(P.x - V1.x)
       = (200-300)*(250-100) - (400-100)*(200-300)
       = (-100)*150 - 300*(-100)
       = -15000 + 30000 = 15000  (positive)

E20(P) = (V0.x - V2.x)*(P.y - V2.y) - (V0.y - V2.y)*(P.x - V2.x)
       = (100-200)*(250-400) - (200-400)*(200-200)
       = (-100)*(-150) - (-200)*0
       = 15000 - 0 = 15000       (positive)
```
All three are positive — P = (200, 250) is inside the triangle. It becomes a fragment.

**Step 3 — Compute barycentric coordinates:**
The total signed area can be computed as half of E evaluated at any vertex for the opposite edge, or conveniently as:
```
Total = E01 evaluated at V2:
      = (300-100)*(400-200) - (100-200)*(200-100)
      = 200*200 - (-100)*100
      = 40000 + 10000 = 50000
```
(This is twice the triangle's area. We use it as the normalizer.)

```
α (weight of V0) = E12(P) / Total = 15000 / 50000 = 0.30
β (weight of V1) = E20(P) / Total = 15000 / 50000 = 0.30
γ (weight of V2) = E01(P) / Total = 20000 / 50000 = 0.40
```
Check: 0.30 + 0.30 + 0.40 = 1.00. Good.

**Step 4 — Interpolate depth:**
```
depth_at_P = α * depth0 + β * depth1 + γ * depth2
           = 0.30 * 0.3 + 0.30 * 0.5 + 0.40 * 0.2
           = 0.09 + 0.15 + 0.08
           = 0.32
```
This fragment arrives at the output merge stage claiming depth 0.32.

**Step 5 — Depth test:**
Suppose pixel (200, 250) currently holds 1.0 in the depth buffer (it was cleared to maximum). The test is `0.32 < 1.0` — true. The fragment passes. The color buffer gets this triangle's color at (200, 250), and the depth buffer is updated to 0.32.

Now suppose a second triangle also generates a fragment at (200, 250) with depth 0.45. The test is `0.45 < 0.32` — false. This fragment is discarded. The first triangle's color remains.

Now try a third triangle with depth 0.15 at the same pixel. `0.15 < 0.32` — true. This third triangle is closer. It writes its color and updates the depth buffer to 0.15. Order did not matter — the nearest one always ends up on screen.

**Self-check questions:**
- What would happen if you set the depth comparison to `LESS_EQUAL` instead of `LESS`? (Hint: think about what happens when you redraw the exact same geometry twice.)
- Why would a fragment at depth 0.0 always win against everything? What geometric position does depth 0.0 correspond to?
- Pick the pixel (50, 300) and show it falls outside the bounding box and would never even be tested.

---

## Pitfalls

1. **Near plane too close to zero.**
Setting `zNear` to something like 0.001 compresses almost all of the depth buffer's precision into a thin sliver near the camera. The vast majority of your scene operates with almost no depth precision, causing severe Z-fighting on any surfaces that are not right in front of the camera.
*Fix:* Set `zNear` to the smallest value that keeps the camera's lens geometry (if any) off-screen — typically 0.1 to 1.0 units for human-scale scenes. Use reverse-Z with a floating-point depth buffer for very large scenes.

2. **Far plane set absurdly large.**
The ratio `zFar / zNear` determines how much precision is available. A `zFar` of 1,000,000 with a `zNear` of 0.1 gives a ratio of 10 million — almost no usable depth precision remains at typical viewing distances.
*Fix:* Set `zFar` only as far as you actually need. Fog and culling systems help limit the draw distance so you do not need an enormous far plane.

3. **Z-fighting on coplanar surfaces.**
Decals, road markings, and overlaid geometry placed exactly on top of another surface will fight with it at the subpixel level.
*Fix:* Use polygon offset (OpenGL: `glPolygonOffset`; Vulkan: depth bias parameters in the rasterization state) to nudge the overlaid surface's depth slightly toward the camera. A small constant offset combined with a slope-scaled offset handles angled surfaces correctly.

4. **Forgetting to clear the depth buffer.**
If you do not clear the depth buffer at the start of a frame, it contains the depth values from the previous frame. Objects from last frame that are no longer present will ghost-block new geometry.
*Fix:* Always clear both the color buffer and the depth buffer at the start of each frame (or sub-pass). The API call varies: `glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT)` in OpenGL; `VkRenderPassBeginInfo` load ops in Vulkan; `MTLRenderPassDescriptor` in Metal.

5. **Disabling depth write but expecting correct occlusion.**
Transparent objects are often rendered with depth writes turned off (so they don't occlude other transparent objects behind them), but if you forget to re-enable depth writes for opaque geometry afterward, opaque objects will not update the depth buffer and the scene will render incorrectly.
*Fix:* Use separate render passes or pipeline states. Draw opaque geometry first with depth write on, then transparent geometry with depth write off but depth test on.

6. **Writing `gl_FragDepth` (or `SV_Depth`) unnecessarily.**
Manually writing the depth output in a fragment shader disables early-Z rejection on most hardware, because the GPU cannot know the actual depth value until the shader runs. This can cause a significant performance regression for depth-heavy scenes.
*Fix:* Only write `gl_FragDepth` when you actually need non-interpolated depth (e.g., for certain particle or impostor effects). Let the hardware handle it by default.

7. **Incorrect winding order breaking back-face culling.**
If your mesh exporter or your coordinate-space transform accidentally flips triangle winding, your geometry will render back-to-front. Faces facing the camera will be culled, and back faces will be rendered — and often appear inside-out (normals pointing the wrong way for lighting).
*Fix:* Confirm your winding convention matches your API's expectation. In OpenGL, front-facing is counter-clockwise by default. Check with `glFrontFace(GL_CW)` or `GL_CCW`. Visualize normals in your DCC tool (Blender, Maya) to catch flipped normals before export.

---

## Terms Used

- **Rasterization** — The process of converting a geometric primitive (triangle) defined by vertices into a set of discrete pixels (fragments), one per pixel center that falls inside the primitive.

- **Fragment** — A candidate pixel produced by the rasterizer. It carries interpolated position, depth, and all per-vertex attributes. Multiple fragments may be generated for the same pixel if multiple triangles overlap it; only one will survive the depth test.

- **Edge function** — A mathematical test (a 2D cross product) that determines which side of a triangle's edge a given point lies on. Used in hardware rasterizers to classify pixels as inside or outside a triangle.

- **Bounding box** — The smallest axis-aligned rectangle that encloses a triangle in screen space. The rasterizer tests only pixels within this box for potential coverage, avoiding testing the entire screen.

- **Barycentric coordinates** — A triple of weights (α, β, γ) that sum to 1 and describe any point inside a triangle as a weighted blend of its three vertices. Used to interpolate per-vertex attributes across the triangle's surface.

- **Perspective-correct interpolation** — A correction applied during attribute interpolation to account for the nonlinear effect of the perspective divide. Without it, linearly interpolated screen-space values do not correctly represent linearly varying 3D quantities (e.g., texture coordinates appear to warp on large polygons). GPUs perform this automatically.

- **Depth buffer (Z-buffer)** — A full-screen grid of depth values (one per pixel) that records the depth of the nearest fragment that has passed the depth test so far. Initialized to maximum depth at the start of a frame.

- **Depth test** — A comparison performed at the output merge stage between an incoming fragment's depth and the value already in the depth buffer at that pixel. Only fragments that pass the comparison write to the color buffer and update the depth buffer.

- **Depth comparison function** — The operator used in the depth test. Common values: `LESS` (nearer wins), `LESS_EQUAL`, `EQUAL`, `GREATER` (used in reverse-Z). Configurable per draw call in all graphics APIs.

- **Hidden-surface removal** — Any technique for ensuring that occluded geometry does not appear in the final image. The depth buffer performs this automatically without requiring sorted draw order.

- **Back-face culling** — Discarding triangles that face away from the camera before they are rasterized. Determined by the sign of the projected triangle's area (i.e., the winding order of vertices in screen space).

- **Winding order** — The sequence (clockwise or counter-clockwise) in which a triangle's vertices are listed. Used to define which face is the front face for back-face culling purposes.

- **Quad** — A 2×2 block of pixels processed together by the GPU's rasterizer. Quads are the minimum granularity of fragment dispatch; even a triangle that covers a single pixel spawns a full 2×2 quad of fragments (the others are masked out).

- **Output merge stage (ROP stage)** — The final fixed-function stage of the graphics pipeline, responsible for performing the depth test, stencil test, and blending, and writing surviving fragment colors and depths to the framebuffer.

- **ROP (Render Output Unit)** — The hardware block responsible for the output merge stage. Modern GPUs have multiple ROPs operating in parallel.

- **Z-fighting** — A visual flickering artifact caused by two surfaces at nearly identical depths exceeding the depth buffer's precision to distinguish them. The nearest surface flickers randomly between the two.

- **Reverse-Z** — A depth buffer convention that maps the near plane to depth 1.0 and the far plane to depth 0.0, using a `GREATER` comparison. Combined with floating-point depth buffers, it dramatically improves depth precision distribution across the scene.

- **Depth pre-pass (Z-prepass)** — A rendering optimization that draws all geometry once cheaply to populate the depth buffer, then draws again with full shading and a `EQUAL` depth test, ensuring the expensive shader runs only for visible fragments.

- **Early-Z rejection** — A GPU optimization that discards entire tiles of fragments before the fragment shader runs, when the depth buffer can prove they would fail the depth test. Disabled when the fragment shader writes a custom depth value.

- **Vertex shader** — The programmable stage that transforms individual vertices, executing once per vertex. Produces the clip-space position and any per-vertex outputs to be interpolated across the triangle.

- **Fragment shader (pixel shader)** — The programmable stage that runs once per fragment, receiving interpolated attribute values and producing a color (and optionally a depth) to be submitted to the output merge stage.

- **Viewport transform** — The fixed-function operation that maps NDC coordinates into window (pixel) coordinates by scaling and translating using the defined viewport dimensions and depth range.

---

## Going Deeper

**Practice before moving on:**

1. **Write a software rasterizer.** Seriously — even a minimal one in Python or JavaScript that draws a shaded triangle into a pixel array teaches more than reading about it. Implement the edge function test, the bounding box, barycentric interpolation, and a depth buffer. Render two overlapping triangles in both draw orders and confirm you get the same image. This exercise cements the concepts in a way that reading cannot.

2. **Experiment with depth settings.** In any game engine or framework you have handy, deliberately set an extreme near/far ratio (zNear = 0.001, zFar = 100000) on a scene with surfaces at various distances. Observe Z-fighting. Then tighten the ratio to something sensible. Watch the artifacts disappear.

3. **Toggle back-face culling.** In Unity, set a material's Cull mode to Off, Back, and Front in a StandardShader. Observe what happens to a sphere or cube at each setting. Then look at the shader source — find the `Cull` line in the SubShader block.

4. **Profile a draw call with and without a depth pre-pass.** If you have access to GPU profiling tools (RenderDoc, NSight, Xcode GPU frame debugger), capture a frame from a scene with heavy overdraw. Look at how many fragment shader invocations occur versus how many pixels exist. Then add a simple depth pre-pass and compare. The reduction in wasted shader work can be dramatic in dense scenes.

5. **Read about the original Z-buffer paper** and Catmull's early work on hidden-surface removal if history interests you. The simplicity of the solution, given how long the problem had seemed intractable, is genuinely exciting.

**Bridging to L06 — Textures and Materials:**

Everything this lesson covered — rasterization, interpolation, the depth buffer — describes a pipeline that currently produces triangles filled with flat interpolated colors. That is useful for debugging but looks nothing like a real game. The missing ingredient is texture mapping: the ability to look up a color (or roughness, or normal direction, or any other surface property) from a 2D image stored in memory, sampled at the precise UV coordinate interpolated across the triangle for each fragment.

L06 will show you how texture sampling works, why texture coordinates are just another interpolated attribute, how the GPU picks the right level of detail in a mipmap chain (and why those 2×2 quads from the rasterizer are critical for that calculation), and how a material system stacks multiple texture lookups to produce the physically based shading models you see in modern games. The fragment shader, which barely appeared in this lesson, will take center stage.

The depth buffer gave the GPU permission to ignore draw order for *occlusion*. Textures and materials will give each triangle a unique surface identity — the difference between a metal helmet and a leather boot starts in the fragment shader.
