# Game Graphics & Rendering — From Triangles to Frames
## The CONCEPTS Ladder

This ladder maps the terrain from zero to mastery in game graphics and rendering. Each rung names a cluster of ideas that belong together, pairs that cluster with a proof artifact — the "handle" — that shows you have genuinely internalized the rung, and points to the matching lesson. The rungs build on each other in a strict order: the depth buffer only makes sense after you understand rasterization, shaders only make sense after you understand what they are computing, and performance judgment only makes sense after you understand the whole pipeline. You cannot skip rungs.

---

## Rung 1 · [Beginner] The Frame and the Loop

**Concept cluster:** frame, frames per second (FPS), refresh rate, the game loop (update then render), real-time vs offline rendering, redrawing the whole picture each frame, the screen as the final output, frame time in milliseconds

Every real-time game engine operates on a single relentless rhythm: measure elapsed time, update the world state (physics, input, AI, game logic), then render a complete new image to the screen, and repeat. This cycle is the game loop, and each pass through it produces one frame. A game running at 60 FPS completes this entire cycle roughly every 16.7 milliseconds. Unlike offline rendering — where a film studio might spend hours per frame — real-time rendering must finish in that tiny budget no matter what.

The key mental shift is accepting that the engine does not update the screen incrementally. It throws away the last picture entirely and paints a fresh one from scratch. This sounds wasteful, but it is the only practical way to reflect a world that changes continuously. The render step is the most expensive part of the loop, and every rung that follows is essentially answering the question: what does the render step actually do in those milliseconds? See **L1**.

**Handle:** Explain to a non-technical friend why a game throws away the picture and draws a brand-new one dozens of times per second, and sketch the update-then-render loop on paper.

---

## Rung 2 · [Beginner] Pixels, Color, and the 2D Canvas

**Concept cluster:** pixel, resolution, raster grid, RGB color channels, color depth/bits per channel, the framebuffer as a 2D array of colors, alpha/opacity, clearing the buffer, 2D blitting and sprites, painter's order (back-to-front drawing)

Before anything can appear on screen, you need to understand what the screen actually holds. A display is a rectangular grid of pixels, each pixel storing a color described by red, green, and blue intensity values. In a standard 8-bit-per-channel setup that is 256 steps per channel, giving over 16 million possible colors. The framebuffer is simply a 2D array of these color values living in memory — when rendering is done, the GPU hands this buffer to the display hardware to show.

Rendering into this buffer requires knowing what order to draw things. A sprite-based 2D engine draws the sky, then the ground, then the characters, each painting over whatever was there before. This back-to-front approach is called painter's order. It works well for 2D, but it breaks down in 3D when you cannot always sort objects cleanly — which is exactly the problem the depth buffer on Rung 5 was invented to solve. See **L2**.

**Handle:** Describe exactly what data a framebuffer holds, then hand-draw a tiny scene by stating which grid cells get which color and in what order they are painted.

---

## Rung 3 · [Novice] Triangles and Meshes: The Shape of Everything

**Concept cluster:** vertex, edge, triangle as the basic primitive, mesh, why GPUs prefer triangles (always planar and convex), vertex attributes (position, color, UV, normal), winding order, surface normal (introductory), index buffer / shared vertices, wireframe view

3D objects in games are not sculpted solids — they are hollow shells built from flat triangles stitched together. Each corner of a triangle is a vertex, carrying not just a position in 3D space but a bundle of attributes: UV coordinates for texture lookup, a normal vector describing which way the surface faces, and sometimes a color or other per-vertex data. The collection of vertices and triangles describing a shape is called a mesh.

GPUs are built around triangles for good mathematical reasons: a triangle is guaranteed to be perfectly flat (planar) and has no concave regions (convex), making it trivial to fill with pixels and easy to transform with matrix math. Quadrilaterals and polygons can always be decomposed into triangles, so the hardware only needs to handle one primitive. An index buffer lets multiple triangles share the same vertex data, avoiding redundant storage for vertices sitting at shared edges. See **L3**.

**Handle:** Model a simple solid (e.g., a cube) as an explicit list of vertices and triangles, and explain in plain English why hardware builds everything from triangles instead of richer shapes.

---

## Rung 4 · [Novice] From 3D Space to the Screen: Transforms and the Camera

**Concept cluster:** coordinate spaces (model, world, view, clip, screen), model transform, view/camera transform, projection (perspective vs orthographic), matrices as transforms (conceptual), the model-view-projection (MVP) chain, field of view, near and far clip planes, the vertex-processing stage

A mesh is defined in its own local coordinate space (model space). To appear in a scene it must be moved, rotated, and scaled into world space via the model transform. The camera then defines a view space by repositioning everything relative to the camera's perspective. Finally, a projection transform converts the 3D view-space coordinates into a 2D clip-space representation the GPU can turn into screen pixels. These three transforms compose into the model-view-projection matrix, or MVP, which the GPU applies to every vertex before any pixel is touched.

Perspective projection makes farther objects appear smaller, matching how eyes and lenses work. Orthographic projection preserves parallel lines with no foreshortening — useful for certain game styles and technical views. The near and far clip planes bound the visible depth range, and anything outside is discarded. This entire stage — transforming vertices and projecting them toward the screen — is the "vertex" half of the graphics pipeline, and it is where the first programmable stage (the vertex shader) lives. See **L4**.

**Handle:** Trace one vertex from its model-space coordinate all the way to a pixel on screen, naming each coordinate space it passes through and what each transform does to it.

---

## Rung 5 · [Intermediate] Rasterization and the Depth Buffer

**Concept cluster:** rasterization, fragment vs final pixel, the core pipeline stages (vertex → rasterize → fragment → output merge), attribute interpolation across a triangle, depth/Z-buffer, depth testing, hidden-surface removal without sorting, back-face culling, the GPU as massively parallel hardware

After vertices are projected onto the screen, the GPU determines which pixels each triangle covers — this is rasterization. For every covered pixel, it generates a fragment: a candidate pixel carrying interpolated values of all vertex attributes (UV coordinates, normals, color) smoothly blended across the triangle's surface. These fragments are then passed to the fragment (pixel) shader to determine their final color, and finally merged into the framebuffer.

The depth buffer is the elegant solution to painter's order. Alongside the framebuffer, the GPU maintains a matching grid of depth values. When a fragment arrives, its depth is compared to whatever depth was already stored for that pixel. If it is closer, it wins: its color and depth replace what was there. If it is farther, it is silently discarded. This means the GPU can draw triangles in any order — completely unsorted — and still produce a correct image where nearer surfaces hide farther ones. Back-face culling further reduces waste by discarding triangles whose winding order shows they are facing away from the camera. The GPU runs all of this in massive parallelism, processing thousands of fragments simultaneously. See **L5**.

**Handle:** Walk a single projected triangle through rasterization, then explain how the depth buffer lets the GPU draw objects in any order yet still show the nearest surface at each pixel.

---

## Rung 6 · [Intermediate] Textures and Materials: Painting the Surface

**Concept cluster:** texture and texel, UV coordinates and UV mapping, texture sampling, filtering (nearest, bilinear, trilinear), mipmaps and minification aliasing, wrapping/addressing modes, map types beyond color (normal, roughness, etc. — introductory), albedo/base color, a material as a bundle of textures plus parameters, texture atlas

A mesh covered only in a flat color looks plastic and lifeless. Textures are images applied to a surface to add detail without adding geometry. UV coordinates stored on each vertex act as a lookup address into the texture image: during rasterization the GPU interpolates UVs across the triangle, then samples the texture at each fragment's UV position to retrieve a color called the albedo or base color.

Sampling a texture at arbitrary UV positions introduces aliasing problems. When a surface is far from the camera, many texels map to a single pixel and the result shimmers or sparks. Mipmaps solve this: a chain of pre-filtered, downscaled versions of the texture stored alongside the original, from which the GPU picks the right resolution based on how small the surface appears. Bilinear and trilinear filtering interpolate smoothly between samples and mip levels. Beyond color, modern engines layer additional maps onto a surface — normal maps that encode tiny surface bumps, roughness maps that control specular spread — building up a material as a structured bundle of textures and parameters. A material is the data package a surface carries; shaders are the code that reads and acts on it. See **L6**.

**Handle:** Explain UV mapping using a concrete object, and justify why a textured wall seen at a distance needs mipmaps to stop it from shimmering and sparkling.

---

## Rung 7 · [Advanced] Shaders: The Programmable Pipeline

**Concept cluster:** shader, vertex shader vs fragment/pixel shader, programmable vs fixed-function pipeline, GPU parallel (SIMD-style) execution, inputs by frequency (uniforms vs per-vertex attributes vs interpolated varyings), shading languages (HLSL/GLSL/MSL/WGSL — API-agnostic concept), per-vertex vs per-fragment cost, the GPU thread executing once per vertex or per fragment

Early graphics APIs ran a fixed-function pipeline: the GPU performed a hardwired sequence of operations with limited configurability. Modern GPUs replaced most of that with programmable stages called shaders. A vertex shader is a small program the GPU runs once per vertex; a fragment shader runs once per fragment generated by rasterization. Both run in parallel — the GPU launches thousands of shader threads simultaneously.

Shader inputs fall into distinct frequency categories. Uniforms are values constant across an entire draw call (the MVP matrix, the time, a light position). Per-vertex attributes arrive from the vertex buffer (position, UV, normal). Interpolated varyings are outputs of the vertex shader that get blended across the triangle before landing in the fragment shader. Shading languages (HLSL for Direct3D, GLSL for OpenGL/WebGL, MSL for Metal, WGSL for WebGPU) differ in syntax but share this same conceptual model. The critical performance insight is cost asymmetry: vertex shaders run once per vertex (potentially thousands), fragment shaders run once per pixel covered (potentially millions). Moving computation from fragment to vertex, or baking it into a texture, is a classic optimization. See **L7**.

**Handle:** Write illustrative pseudocode for a paired vertex shader and fragment shader, and explain what each runs on, how often it runs, and why moving work between the two changes cost.

---

## Rung 8 · [Advanced] Lighting Models: Faking How Light Behaves

**Concept cluster:** surface normal (used properly), light types (directional, point, spot), diffuse/Lambert reflection, specular highlights, ambient term, Phong and Blinn-Phong, the rendering equation (conceptual only), physically based rendering (PBR) with albedo/metallic/roughness, energy conservation, linear vs gamma/sRGB color space (introductory), why all of this is an approximation

A surface looks the way it does because of how it interacts with incoming light. A fragment shader computes this interaction by combining the surface normal, the light direction, and the material properties. The simplest model — Lambertian diffuse — scatters light equally in all directions, brightening surfaces that face the light and darkening those that angle away. Adding a specular term creates highlights that shift as the viewer moves, approximating glossy surfaces. An ambient term provides a coarse approximation of indirect bounce light so shadows never go fully black. Together these form Phong and the slightly more efficient Blinn-Phong model.

Physically based rendering (PBR), the dominant approach in current engines and tools, replaces those ad-hoc terms with a model grounded in physics: energy conservation (a surface cannot reflect more light than it receives), the metallic/roughness parameterization, and the microfacet theory of specular reflection. PBR materials authored in one lighting environment look approximately correct in another, which is enormously practical. A critical and often overlooked foundation: lighting math must be done in linear light space, and the final result converted to sRGB/gamma for display — mixing these up produces muddy or blown-out results. All of this is still an approximation of the true rendering equation, which sums all incoming light from all directions — an integral too expensive to evaluate exactly in real time. See **L8**.

**Handle:** Explain why one object looks different across its surface and from different angles, and contrast a classic Blinn-Phong material with a PBR metallic/roughness material at a conceptual level.

---

## Rung 9 · [Expert] Shadows, Transparency, and Multi-Pass Rendering

**Concept cluster:** render target / offscreen buffer, shadow mapping, alpha blending and blend equations, the transparency sorting problem (and order-independent approaches, introductory), forward vs deferred rendering, the G-buffer, HDR and tone mapping, post-processing (bloom, anti-aliasing, SSAO), the multi-pass mental model

A single forward pass — render every mesh, shade every fragment, write to screen — cannot handle shadows, is strained by many lights, and has no place to add post-processing effects. The solution is multi-pass rendering: the frame is produced by a sequence of passes, each writing to its own render target (an offscreen texture) and consuming targets from earlier passes as inputs.

Shadow mapping exemplifies the pattern: render the scene from the light's perspective into a depth-only shadow map texture, then in the main pass sample that map to determine whether each fragment is in shadow. Deferred rendering takes this further: a first geometry pass writes surface properties (albedo, normals, depth, roughness) into a collection of offscreen textures called the G-buffer. A subsequent lighting pass reads those textures and computes lighting at full resolution, making it cheap to support many lights. After the lit scene is in an HDR (high dynamic range) render target, a tone-mapping pass compresses it into the displayable range, and further post passes add bloom, screen-space ambient occlusion, and anti-aliasing. Transparency breaks the depth-buffer approach because blending requires knowing what is behind a surface — a problem that generally requires sorting transparent geometry back-to-front, or using order-independent transparency techniques that are more expensive. See **L9**.

**Handle:** Design a multi-pass frame on paper: render a shadow map, render the lit scene into an HDR offscreen target, then run a bloom plus tone-mapping post pass to the screen — naming each target and why it exists.

---

## Rung 10 · [Master] The Frame as an Engineered Budget

**Concept cluster:** frame time budget (about 16.7 ms for 60 FPS), draw call and draw-call overhead, CPU-bound vs GPU-bound, batching and instancing, overdraw, fill-rate vs vertex-bound vs bandwidth-bound, frustum and occlusion culling, level of detail (LOD), profiling and frame capture, 2D vs 3D engine tradeoffs, choosing techniques for target hardware

Understanding the pipeline is necessary but not sufficient. A professional renderer must ship at framerate on target hardware, which means turning that understanding into measurement and judgment. Every technique in the rungs above has a cost, and those costs interact in non-obvious ways. A frame that misses its 16.7 ms budget must be diagnosed before it can be fixed: is the CPU spending too long recording draw calls and updating transforms (CPU-bound), or is the GPU overwhelmed with fragments, memory fetches, or bandwidth (GPU-bound)?

The tools here are frame profilers and GPU capture software (RenderDoc, Xcode GPU Frame Capture, PIX, vendor-specific tools). They reveal where time is actually spent, which is almost never where intuition predicts. Common interventions include batching many small draw calls into one (reducing CPU/driver overhead), using GPU instancing to draw thousands of identical objects in a single call, culling geometry before it reaches the GPU (frustum culling discards objects outside the camera volume; occlusion culling discards objects hidden behind others), and swapping high-detail meshes for lower-detail LOD variants at distance. Overdraw — drawing the same pixel multiple times because later opaque geometry covers earlier work — wastes fill rate and is cured by sorting front-to-back or using early-Z culling. The right technique always depends on the platform (mobile GPUs have different bandwidth and tile-based architectures than desktop discrete GPUs) and the scene's specific bottleneck. This final rung is not a checklist — it is judgment: knowing what each technique costs, when to reach for it, and what you are trading away. See **L10**.

**Handle:** Take a frame that misses its target budget, reason out whether it is CPU- or GPU-bound and which resource is the bottleneck, then propose targeted fixes and name what each one costs.
