# Game Graphics & Rendering — From Triangles to Frames

This is a complete mini-course on how real-time 3D graphics work, from the first flicker of a pixel to the engineering judgment that ships a AAA game at 60 frames per second. It climbs ten levels, each building strictly on the last: you cannot understand the depth buffer before rasterization, shaders before you know what they're computing, or performance budgeting before you understand the whole pipeline. By the end of Level 10 you will be able to explain — from scratch, to a peer, without notes — how a triangle becomes a lit, textured, shadowed pixel on screen, and how a professional renderer is diagnosed and tuned to hit a millisecond budget every single frame, forever.

**How to use this lesson:** Read it top to bottom once for the shape of the whole arc, then treat each Level as a standalone deep-dive you can return to and interrogate out loud. Every level ends with a "Prove it" line — a concrete, hands-on way to check you actually own the material, not just recognize the words. Ask me to quiz you, to explain any concept back in your own words, or to go deeper on anything that feels thin.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Describe a game as a loop — update, then render, repeat — and explain frame/FPS/refresh rate |
| 2 | Beginner | Explain the framebuffer as a grid of pixel colors and 2D painter's-order drawing |
| 3 | Novice | Model 3D shapes as vertices and triangles; explain why hardware demands triangles |
| 4 | Novice | Trace a vertex through model → world → view → clip → screen space |
| 5 | Intermediate | Explain rasterization and the depth buffer as the mechanism for hidden-surface removal |
| 6 | Intermediate | Explain UV mapping, texture filtering, and mipmaps; describe a material as a map bundle |
| 7 | Advanced | Write a vertex/fragment shader pair and reason about GPU parallel execution cost |
| 8 | Advanced | Explain diffuse/specular lighting and contrast Blinn-Phong with PBR |
| 9 | Expert | Design a multi-pass frame: shadow maps, HDR, deferred rendering, post-processing |
| 10 | Master | Diagnose CPU vs GPU bottlenecks and prescribe the right performance fix |

---

## Level 1 · [Beginner] The Frame and the Loop

**Concept cluster:** frame, frames per second (FPS), refresh rate, the game loop (update then render), real-time vs offline rendering, redrawing the whole picture each frame, the screen as the final output, frame time in milliseconds

**Teaching**

A monitor is a grid of lights that scans through its pixels at a fixed hardware cadence — the **refresh rate**, in Hz (60, 120, 144...). It does not wait for anything interesting to happen; it just relentlessly redisplays whatever is in the framebuffer. Motion is an illusion the same way a flip-book is an illusion: a **frame** is one complete still image, and a game produces frame after frame, handing each to the display. **Frames per second (FPS)** is how many of those stills the game manages to produce each second. Perception thresholds matter here — under ~15 FPS reads as a slideshow, 30 FPS is playable but soft, 60 FPS is the standard for crisp response, 120+ is a smoother but more subtle improvement. Crucially, refresh rate (a fixed hardware property) and FPS (a variable software output) are different things that merely interact — a 45 FPS game on a 60 Hz screen just means some frames get shown twice.

Developers reason in **frame time** (milliseconds), not FPS, because time is what you actually spend: 60 FPS = 16.67 ms per frame, 30 FPS = 33.33 ms, 120 FPS = 8.33 ms. This is a budget you allocate across physics, AI, and rendering — "16 ms is a hard wall" is the mental model that governs the entire discipline, and it's why FPS is a nonlinear feeling: going from 120→60 costs 8.33 ms (a doubling), and 60→30 costs another 16.67 ms (another doubling) — the pain is symmetric in time, not in the FPS numbers.

**Real-time rendering** (games, 30+ FPS, must react to input) is fundamentally different from **offline rendering** (film, hours per frame, nobody waiting) — real-time's hard deadline is the creative constraint that forces every approximation and hack in this entire field (mipmaps, shadow maps, LOD — all invented because the "correct" answer was too slow).

The **game loop** is the structural answer: `while running: process_input(); update(delta_time); render();` — update advances world state (physics, AI, input, animation) without touching pixels; render reads that state and turns it into pixels without touching world state. Keeping this separation strict is what lets you later isolate whether a slowdown is a logic problem or a drawing problem. **Delta time** (`dt`, elapsed seconds since last frame) must multiply every velocity and physics quantity so the game runs at the same real-world speed regardless of frame rate — skip this and your game runs faster on faster hardware, a classic old-game bug.

Each frame, the engine **throws away the entire previous picture** and redraws everything from scratch (dirty-rectangle/incremental rendering exists but is impractical for 3D) — because almost everything changes every frame (lighting, shadows, camera) and because GPUs are architected as massively parallel wholesale-redraw machines, not incremental patchers. **Screen tearing** happens when a new frame is written mid-scan, showing two frames at once; **vsync** locks presentation to the refresh cycle to prevent it, at the cost of some latency.

The deepest point of this level: everything downstream — physics, lighting, shadows — exists only to produce colored pixels on a flat rectangle. There is no "real" 3D space the player touches. A fake that looks right and runs fast beats an accurate computation that's slow. That is real-time rendering's founding philosophy.

**Prove it:** Explain to a non-technical friend why a game throws away the picture and draws a brand-new one dozens of times per second, and sketch the update-then-render loop on paper.

---

## Level 2 · [Beginner] Pixels, Color, and the 2D Canvas

**Concept cluster:** pixel, resolution, raster grid, RGB color channels, color depth/bits per channel, the framebuffer as a 2D array of colors, alpha/opacity, clearing the buffer, 2D blitting and sprites, painter's order (back-to-front drawing)

**Teaching**

A display is a **raster** — a grid of **pixels** ("picture elements"), each holding one color at a time. **Resolution** is the pixel count (1920×1080 = ~2 million pixels), distinct from physical screen size and from **pixel density (PPI)**. The **framebuffer** is the block of memory holding those color values, logically `framebuffer[row*width+col]` → color, physically handed to the display at the refresh rate. Real systems **double-buffer**: a front buffer displays while a back buffer is drawn into, then they swap — this prevents showing a half-finished frame.

Color is represented as **RGB** — Red, Green, Blue — because human cone cells respond to roughly these three wavelength bands, and because light mixes *additively* (all three maxed = white; this is the opposite of paint, which mixes subtractively). The standard format is 8 bits per channel (**bpc**), giving 256 steps per channel and ~16.7 million colors (**RGBA8** / "True Color"), with a fourth channel, **alpha**, encoding opacity 0–255. Alpha is not a display-level property — the monitor doesn't know what "transparent" means — it only matters during **compositing**, when the GPU blends a new fragment's color into what's already in the buffer: `output = src.rgb*src.alpha + dst.rgb*(1-src.alpha)`. Lower bpc causes visible **banding** in gradients; HDR pipelines use 10 or 16 bpc for extra headroom (this returns at Level 9).

Before drawing a frame you **clear** the buffer — flood-fill it to a background color — because leftover pixels from the last frame would otherwise smear through wherever nothing new is drawn this frame.

2D rendering works by **blitting**: copying rectangular image blocks (**sprites**, often packed into a **sprite sheet / texture atlas** to avoid expensive texture switches) into the framebuffer, respecting alpha. Overlapping sprites are resolved by **painter's order / the painter's algorithm**: draw farthest-to-nearest so nearer objects naturally overwrite farther ones (sky, then ground, then characters, then UI last). This is sufficient for 2D but breaks in 3D when objects can't be globally sorted (A in front of B, B in front of C, C in front of A) — the problem the depth buffer (Level 5) exists to solve. Coordinate conventions also matter and vary: many 2D/graphics APIs put (0,0) at top-left with Y increasing downward; math-oriented systems put it bottom-left with Y increasing upward — know your framework's convention or sprites appear flipped/misplaced.

**Prove it:** Describe exactly what data a framebuffer holds, then hand-draw a tiny scene by stating which grid cells get which color and in what order they are painted.

---

## Level 3 · [Novice] Triangles and Meshes: The Shape of Everything

**Concept cluster:** vertex, edge, triangle as the basic primitive, mesh, why GPUs prefer triangles (always planar and convex), vertex attributes (position, color, UV, normal), winding order, surface normal (introductory), index buffer / shared vertices, wireframe view

**Teaching**

Every 3D object is a hollow shell of flat **triangles**. A **vertex** is a point in 3D space carrying a bundle of **vertex attributes**: position (X,Y,Z) always, plus usually **UV coordinates** (a 2D texture lookup address), a **normal** (perpendicular-to-surface direction, used for lighting), and sometimes vertex color. An **edge** connects two vertices but isn't stored explicitly — it's implied by which triangles share it. A **mesh** is the full collection of vertices + triangles describing a shape's geometry (no color or shading — that's a material's job, Level 6).

Triangles are the universal GPU primitive for concrete engineering reasons, not aesthetic ones: **any three points define a unique flat plane** (planarity — a guarantee quads and other polygons don't have, since a fourth point can drift out of plane, especially after animation deforms a mesh, forcing an arbitrary triangulation choice at runtime if you don't do it at export). Triangles are also always **convex** (no interior dents), so the rasterizer's edge-walking algorithm works in one simple pass without needing to clip concave regions first. The fixed vertex count (always exactly three) lets hardware pipelines be wired without branching. And any interior point of a triangle can be described via **barycentric coordinates** — weights on the three corners that sum to 1 — enabling clean, hardware-accelerated interpolation of any attribute across the surface. Quads and n-gons always get triangulated before the GPU ever sees them.

**Winding order** — the clockwise or counterclockwise sequence vertices are listed in — determines which face is "front" (OpenGL/Vulkan convention: counterclockwise-from-outside = front; Direct3D defaults the other way). This enables **back-face culling**: discarding triangles facing away from the camera, since the inside of a closed solid is never visible — a free ~50% reduction in triangle workload. The **surface normal** can be computed geometrically from winding via cross product (`normal = normalize(cross(P1-P0, P2-P0))`), and this geometric normal is the ground truth for culling, even though stored per-vertex normals (used for smooth shading) may differ and be averaged across adjacent faces.

An **index buffer** solves the redundancy of naive "triangle soup": rather than storing full vertex data for every triangle corner, you store each unique vertex once in a **vertex buffer** and reference it by integer index — a cube needs only 8 unique positions instead of 36 duplicated ones (though hard edges/creases need duplicate vertices with different normals, since a shared vertex can only hold one normal). A **wireframe** view — drawing only triangle edges — is the standard debug tool for inspecting mesh topology, catching flipped normals, and diagnosing broken geometry.

**Prove it:** Model a simple solid (e.g., a cube) as an explicit list of vertices and triangles, and explain in plain English why hardware builds everything from triangles instead of richer shapes.

---

## Level 4 · [Novice] From 3D Space to the Screen: Transforms and the Camera

**Concept cluster:** coordinate spaces (model, world, view, clip, screen), model transform, view/camera transform, projection (perspective vs orthographic), matrices as transforms (conceptual), the model-view-projection (MVP) chain, field of view, near and far clip planes, the vertex-processing stage

**Teaching**

A vertex travels through five **coordinate spaces** on its way to a pixel. **Model space** (object/local space) is the mesh's own private coordinate system as authored — a sword tip might be at (0,1,0) regardless of where the sword ends up in the game. The **model transform** (model/world matrix — encoding translation, rotation, scale) places it into **world space**, the single shared coordinate system every object in the scene lives in.

The **view transform** (view/camera matrix) then repositions the *entire world* so the camera sits at the origin looking down a fixed axis — the GPU has no native concept of a "moving camera"; instead it moves everything else relative to a camera fixed at the origin. The view matrix is mathematically the *inverse* of the camera's own model matrix (a common bug is passing the camera's model matrix directly instead of its inverse, which mirrors/inverts the whole world). This produces **view space** (camera/eye space).

The **projection matrix** then does two things at once: applies perspective or orthographic rules, and maps the visible **view frustum** (bounded by **near and far clip planes** and the field-of-view-derived side planes) into a canonical box called **clip space**. **Perspective projection** makes far objects appear smaller (matching real optics) and is controlled by **field of view (FOV)** — narrow FOV feels telephoto/zoomed, wide feels immersive/fisheye — plus aspect ratio. **Orthographic projection** preserves size regardless of depth (no foreshortening) — ideal for UI, 2D games, isometric/CAD views, and shadow maps. The near/far plane *ratio* critically affects depth-buffer precision (foreshadowing Level 5) — pushing the near plane too close to zero or the far plane too far starves precision in the middle of your scene, causing flicker.

After the vertex shader outputs a clip-space position (a 4-component **homogeneous coordinate**, x,y,z,w — the 4th component lets translation live in the same matrix as rotation/scale), hardware performs the **perspective divide**: dividing x,y,z by w to produce **Normalized Device Coordinates (NDC)**, range -1 to +1 (OpenGL) — this divide is literally what makes distant objects shrink. Finally the **viewport transform** maps NDC to actual pixel coordinates — **screen space**.

In practice the three matrices are pre-multiplied on the CPU into one **MVP (Model-View-Projection) matrix**: `gl_Position = projection * view * model * position`. Order matters absolutely — matrix multiplication is not commutative, and reversing it is the single most common setup bug (usually manifesting as nothing rendering, or wildly wrong object placement). This whole chain executes in the vertex shader, the **vertex-processing stage** — the first programmable stop in the pipeline.

**Prove it:** Trace one vertex from its model-space coordinate all the way to a pixel on screen, naming each coordinate space it passes through and what each transform does to it.

---

## Level 5 · [Intermediate] Rasterization and the Depth Buffer

**Concept cluster:** rasterization, fragment vs final pixel, the core pipeline stages (vertex → rasterize → fragment → output merge), attribute interpolation across a triangle, depth/Z-buffer, depth testing, hidden-surface removal without sorting, back-face culling, the GPU as massively parallel hardware

**Teaching**

After the viewport transform, **rasterization** determines which pixels a triangle covers, using the **edge function test** (a 2D cross-product sign test per edge — a point is inside the triangle iff it's on the "inside" half-plane of all three edges). Each covered pixel produces a **fragment** — a *candidate* pixel, not a final one, carrying interpolated position, depth, and every vertex attribute (UV, normal, color) blended via **barycentric coordinates**. Because straight linear interpolation in screen space distorts under perspective, hardware automatically applies **perspective-correct interpolation** (dividing through by interpolated 1/w) so textures and gradients don't warp on large, angled polygons.

The full pipeline from here: **rasterize → fragment shade → output merge**. The **depth buffer (Z-buffer)** is the elegant answer to "which surface wins at each pixel without sorting anything": a same-resolution grid of depth values, cleared to maximum at frame start. When a fragment arrives, its interpolated depth is compared against what's stored (the **depth test**, typically `LESS` — closer wins); if it passes, it overwrites both color and depth; if not, it's silently discarded. This gives correct **hidden-surface removal** for triangles submitted in *any order whatsoever* — a landmark 1974 insight (Catmull/Straßer) that underlies all real-time 3D rendering.

Depth precision is finite and *non-uniformly distributed* — the perspective divide compresses depth nonlinearly, concentrating precision near the camera and starving it near the far plane. **Z-fighting** — flickering when two surfaces sit at nearly the same depth — results from exceeding this precision (common with decals or badly tuned near/far ratios); fixes include polygon offset or **reverse-Z** (flip the range so near=1.0/far=0.0 with a `GREATER` test, which pairs with floating-point depth buffers to distribute precision much better).

**Back-face culling** discards triangles whose winding order (Level 3) shows them facing away from the camera — computed from the sign of the projected triangle's area — cutting rasterization/shading work roughly in half for closed meshes at zero visual cost (disable it only for genuinely double-sided thin geometry like leaves or paper).

None of this would be fast without the **GPU's massively parallel architecture**: thousands of shader cores process fragments simultaneously in lockstep groups (rasterization itself is fixed-function, non-programmable hardware — you configure it, you don't write it). A related optimization, the **depth pre-pass** (draw depth-only first, then full-shaded with an `EQUAL` test), ensures expensive fragment shaders only run on pixels that will actually survive — and **early-Z rejection** lets hardware skip whole tiles proven-occluded before the fragment shader even runs (broken if the shader writes a custom depth value).

**Prove it:** Walk a single projected triangle through rasterization, then explain how the depth buffer lets the GPU draw objects in any order yet still show the nearest surface at each pixel.

---

## Level 6 · [Intermediate] Textures and Materials: Painting the Surface

**Concept cluster:** texture and texel, UV coordinates and UV mapping, texture sampling, filtering (nearest, bilinear, trilinear), mipmaps and minification aliasing, wrapping/addressing modes, map types beyond color (normal, roughness, etc.), albedo/base color, a material as a bundle of textures plus parameters, texture atlas

**Teaching**

A **texture** is an image stored on the GPU; each cell is a **texel** (distinct from a screen pixel until it's been sampled and shaded). **UV coordinates**, stored per vertex in the normalized 0–1 range, are the lookup key connecting 3D surface points to 2D texture positions — **UV mapping** is the (often artist-driven) process of "unwrapping" a mesh's surface into flat UV space, cutting **seams** where needed, producing a **UV layout** of **UV islands**. During rasterization, UVs are interpolated across the triangle like any other attribute, and the GPU **samples** the texture at each fragment's interpolated UV.

Because sample coordinates rarely land exactly on a texel center, a **filter mode** decides how to combine neighbors: **nearest-neighbor** (round to closest texel — blocky, used deliberately for pixel art), **bilinear** (blend the 4 nearest texels — smooth, standard for magnification), **trilinear** (bilinear across two adjacent mip levels, blended together — eliminates the visible seam where mip levels switch), and **anisotropic filtering** (samples along an elongated footprint for surfaces viewed at a steep angle, like a road receding into the distance — the single biggest quality win for angled surfaces).

**Mipmaps** solve **minification aliasing**: when a surface is far away, many texels map to one screen pixel, and naive sampling picks one texel almost at random per frame, causing violent shimmer as sub-pixel alignment shifts frame to frame. The fix is a pre-computed pyramid of progressively half-sized, pre-filtered texture versions (the **mipmap chain** — costing about 1/3 extra storage); the GPU selects the level where texel density roughly matches pixel density, using UV partial derivatives computed automatically in hardware. A downsampled texel is already an average, so its color is stable frame to frame — no shimmer, and better cache behavior as a bonus.

**Addressing/wrap modes** define behavior when UVs exceed 0–1: **Repeat/Tile** (for seamless tiling surfaces), **Clamp to Edge** (for textures that should appear exactly once, like decals), **Mirror**, and **Border**.

A **material** bundles multiple texture maps plus scalar parameters into a recipe a shader consumes. **Albedo/base color** is raw surface pigment with *no* baked-in lighting or shadows (baking lighting into albedo breaks correctness the moment a real-time light moves). A **normal map** encodes fine surface bumps as an (R,G,B)-disguised direction vector, faking geometric detail without adding triangles (must be imported as non-color/linear data, not sRGB, or lighting breaks). **Roughness** controls specular spread (0=mirror, 1=fully diffuse; some pipelines invert this as glossiness/smoothness). **Metallic** distinguishes conductors from dielectrics (previewed here, detailed in Level 8). **Ambient occlusion (AO)** pre-bakes how much ambient light reaches a point, darkening crevices. **Emission** adds glow independent of scene lighting. **Height/displacement** maps can offset UVs (parallax mapping) or actually push geometry.

A **texture atlas** — many small images packed into one large texture — reduces the draw-call/state-change overhead of binding a separate texture per object, at the cost of needing padding between regions to prevent mip-level bleed.

**Prove it:** Explain UV mapping using a concrete object, and justify why a textured wall seen at a distance needs mipmaps to stop it from shimmering and sparkling.

---

## Level 7 · [Advanced] Shaders: The Programmable Pipeline

**Concept cluster:** shader, vertex shader vs fragment/pixel shader, programmable vs fixed-function pipeline, GPU parallel (SIMD-style) execution, inputs by frequency (uniforms vs per-vertex attributes vs interpolated varyings), shading languages (HLSL/GLSL/MSL/WGSL), per-vertex vs per-fragment cost, the GPU thread executing once per vertex or per fragment

**Teaching**

Early GPUs ran a **fixed-function pipeline** — hard-wired operations you could only parameterize, never rewrite. The **programmable pipeline** (2000s onward) replaced this with **shaders** — small programs the GPU compiles and runs at massive scale. The **vertex shader** runs once per vertex, mandatory job: output a clip-space position (the MVP transform from Level 4). The **fragment shader** (a.k.a. pixel shader in D3D terms) runs once per fragment produced by rasterization, mandatory job: output a final color. Between them sits the fixed-function rasterizer (Level 5) — not programmable, but configurable.

Think of GPU execution as thousands of identical workers at identical desks, all handed the same instruction sheet (your shader) simultaneously, each with a different "seat number" (vertex/fragment index) producing different results from the same code — this is **data-parallel (SIMD-style)** execution. Threads are grouped into **warps** (NVIDIA, 32 threads) or **wavefronts** (AMD, 64) that execute in lockstep; if threads within a group take different branches (**warp divergence**), the hardware executes *both* paths serially for the whole group, wasting capacity — the reason shader-performance guidance discourages runtime branching in favor of compiled shader variants. **Occupancy** (ratio of active warps to hardware max) drives **latency hiding** — while one warp waits on a texture fetch, another runs, hiding memory latency; using too many registers or too much per-thread local memory hurts this.

Shader inputs split into three frequency tiers: **uniforms** (same value for the entire draw call — an MVP matrix, a light position, time; cheap because every thread reads the identical address, a perfect broadcast cache pattern), **per-vertex attributes** (differ per vertex, streamed from the vertex buffer), and **varyings** (values the vertex shader outputs that the rasterizer interpolates and delivers to the fragment shader — the mechanism that turns three corner colors into a smooth gradient, or three corner UVs into a continuously sampled texture). Shading languages — **GLSL** (OpenGL/Vulkan), **HLSL** (DirectX), **MSL** (Metal, C++14-based), **WGSL** (WebGPU) — differ in syntax but share this identical conceptual model; Vulkan compiles through the SPIR-V intermediate representation.

The single most important cost lesson: **fragments vastly outnumber vertices** for typical screen-filling geometry (a 10,000-vertex mesh might generate millions of fragments), so **moving computation from the fragment shader to the vertex shader** (when the result interpolates acceptably — the classic Gouraud vs. Phong shading tradeoff) or **baking a computation into a precomputed texture** are the two highest-leverage optimizations available. The compiler (targeting PTX/SASS for NVIDIA, GCN/RDNA ISA for AMD, Metal IR for Apple) does real optimization work under the hood — inlining, vectorizing, register allocation — meaning source code doesn't map 1:1 to hardware cost; profiling tools (RenderDoc, NSight, PIX, Xcode Metal debugger) reveal true compiled cost.

**Prove it:** Write illustrative pseudocode for a paired vertex shader and fragment shader, and explain what each runs on, how often it runs, and why moving work between the two changes cost.

---

## Level 8 · [Advanced] Lighting Models: Faking How Light Behaves

**Concept cluster:** surface normal (used properly), light types (directional, point, spot), diffuse/Lambert reflection, specular highlights, ambient term, Phong and Blinn-Phong, the rendering equation (conceptual only), physically based rendering (PBR) with albedo/metallic/roughness, energy conservation, linear vs gamma/sRGB color space, why all of this is an approximation

**Teaching**

Lighting is computed per-fragment from the **surface normal**, the direction to a light, and the direction to the camera. **Lambert's cosine law** grounds the whole field: `diffuse = max(0, dot(N, L))` — light contribution is proportional to the cosine of the angle between surface normal and light direction, clamped at zero for back-facing surfaces. This is **diffuse reflection**: view-independent, scattering equally in all directions, giving matte surfaces their shading gradient. **Specular reflection**, by contrast, is view-dependent — a bright highlight visible only near the mirror-reflection angle.

**Light types**: **directional** (parallel rays, models the sun, cheapest since L is constant everywhere), **point** (radiates from a position, L varies per surface point, intensity attenuates with distance), **spot** (a point light constrained to a cone via inner/outer angle falloff).

The classic **Phong model** (1975) sums three terms: **ambient** (a flat constant faking indirect bounce light so shadows aren't pure black — physically nonsensical but cheap and effective), **diffuse** (the Lambert term above), and **specular** (reflect L about N, then raise `dot(R,V)` to a shininess exponent — tight exponent = sharp chrome-like highlight, low exponent = broad soft highlight). **Blinn-Phong** (1977) swaps the explicit reflection vector for the cheaper **halfway vector** `H = normalize(L+V)`, using `dot(N,H)^shininess` — computationally cheaper and better-behaved at grazing angles, and it was the dominant real-time model for decades (still common in mobile/stylized work).

The fatal flaw of both: their parameters (K_a, K_d, K_s, shininess) have **no physical meaning** — an artist tweaks until it "looks right" for one lighting setup, and the same object looks wrong under different lighting because the model does not respect **energy conservation** (a surface cannot reflect more light than it receives).

**Physically Based Rendering (PBR)**, the modern default, replaces ad hoc knobs with the **metallic/roughness** parameterization: **albedo** (raw pigment, no baked lighting), **metallic** (0=dielectric with white specular + colored diffuse, 1=conductor with colored specular + zero diffuse — intermediate values represent worn/oxidized transitions, not "kind of shiny plastic"), and **roughness** (0=mirror, 1=fully diffuse, controlling the spread of the **GGX/Trowbridge-Reitz microfacet distribution** — treating the surface as countless tiny mirrors with a statistical orientation spread). PBR also builds in the **Fresnel effect** (reflectivity rises toward 100% at grazing angles for every material, approximated cheaply via the **Schlick approximation**, with base reflectivity **F0** ≈0.04 for dielectrics and derived from albedo for metals). GGX + Schlick Fresnel + a geometric shadowing-masking term together form the **Cook-Torrance BRDF**, the default in most PBR pipelines. The payoff: a PBR asset looks correct across radically different lighting environments without re-tweaking, because the model enforces the physical relationship between diffuse and specular rather than letting an artist set them independently.

All of this — Phong, Blinn-Phong, PBR alike — is an approximation of the **rendering equation** (Kajiya, 1986): light leaving a point equals emitted light plus the integral, over every incoming direction, of the **BRDF** (Bidirectional Reflectance Distribution Function) times incoming light times the cosine falloff. This integral is too expensive to evaluate exactly in real time — every shading trick in this field is a strategy for cheaply estimating pieces of it.

A last, easy-to-miss foundation: lighting math must happen in **linear color space** (values proportional to physical light energy), while stored color textures are typically **sRGB**-encoded (gamma ≈2.2, perceptually weighted toward dark tones). Sample sRGB textures, auto-linearize via hardware, do all lighting math in linear, then **gamma-correct** back to sRGB for display. Data textures (normal maps, roughness, metallic, AO) must never be treated as sRGB — they're not perceptual color, and gamma-correcting them corrupts the values. Rule of thumb: **color/albedo → sRGB; everything else → linear.**

**Prove it:** Explain why one object looks different across its surface and from different angles, and contrast a classic Blinn-Phong material with a PBR metallic/roughness material at a conceptual level.

---

## Level 9 · [Expert] Shadows, Transparency, and Multi-Pass Rendering

**Concept cluster:** render target / offscreen buffer, shadow mapping, alpha blending and blend equations, the transparency sorting problem (and order-independent approaches), forward vs deferred rendering, the G-buffer, HDR and tone mapping, post-processing (bloom, anti-aliasing, SSAO), the multi-pass mental model

**Teaching**

A single forward pass can't do shadows, strains under many lights, and has nowhere to hook post-processing. The fix is **multi-pass rendering**: a **render target** (offscreen buffer/texture, e.g. OpenGL's FBO, D3D's RTV/SRV pair) is written by one pass and read as an input texture by the next — the whole frame becomes a directed graph of passes, each producing a texture the next consumes, terminating at the swapchain (screen back buffer).

**Shadow mapping** is the canonical example: Pass 1 renders the scene from the light's viewpoint, storing *only depth* into a **shadow map** texture (orthographic projection for directional lights, perspective for point/spot). Pass 2, the main render, transforms each fragment's world position into the light's clip space, compares its depth against the stored shadow-map depth — farther means occluded, means in shadow. Precision mismatches cause **shadow acne** (fixed with a depth bias, ideally slope-scaled); too much bias causes **peter-panning** (shadow detaches from its caster). Hard, binary shadow edges are softened via **PCF (Percentage Closer Filtering)** — averaging several binary comparisons in a neighborhood (never blur the depth values themselves — only the binary comparison results). **Cascaded Shadow Maps (CSM)** split the camera frustum into near/far slices, each with its own shadow map, so near geometry gets high resolution and far geometry doesn't need it.

**Alpha blending** composites a fragment over existing framebuffer content via a configurable **blend equation** (standard "over": `src*src_alpha + dst*(1-src_alpha)`; additive for fire/sparks; premultiplied alpha to avoid dark edge halos). This creates the **transparency sorting problem**: the depth buffer discards rather than blends, so transparent geometry generally must render back-to-front, after all opaques, with depth *writes* off but depth *testing* on — and this fails for interpenetrating or overlapping transparent meshes. **Order-Independent Transparency (OIT)** techniques (depth peeling, weighted blended OIT, per-pixel linked lists) attempt to avoid sorting entirely, at real cost/complexity tradeoffs.

**Forward rendering** shades lighting directly per-object in the fragment shader — cost scales as objects × lights, which gets expensive with many dynamic lights (wasted work on pixels later depth-tested away). **Deferred rendering** splits this: a geometry pass writes surface properties (albedo, normal, roughness, metallic, depth) into a set of full-screen textures called the **G-buffer**, with zero lighting computed yet; a subsequent lighting pass reads the G-buffer per-pixel and computes lighting only for pixels that survived occlusion — cost becomes lights × visible-pixels rather than objects × lights × overdraw. The catch: transparent objects can't be deferred (G-buffer holds only one surface per pixel) and must render forward afterward; G-buffers also cost significant memory bandwidth. **Clustered forward rendering** is a popular middle path — bin lights into a 3D screen-space grid so forward shaders only iterate nearby lights.

**HDR (High Dynamic Range)** rendering keeps the scene in a floating-point target (RGBA16F) so lighting values above 1.0 (bright highlights, sharp reflections) aren't clipped — then **tone mapping** (Reinhard's simple `x/(x+1)`, or production operators like ACES, Hable/Uncharted 2, AgX) compresses that unbounded range into displayable [0,1] as the very last step, since it's a nonlinear operation that must happen after all linear-space math (including bloom) is done.

**Post-processing** reads the rendered image (plus depth/normal buffers) as textures to produce full-screen effects: **bloom** (threshold bright pixels → blur → additively composite back before tone mapping, simulating lens glow), **anti-aliasing** (MSAA samples coverage at sub-pixel positions but runs the shader once per pixel; FXAA is a cheap single-pass edge-detecting blur; TAA accumulates jittered samples across frames via motion vectors — the AAA default, though prone to ghosting; DLSS/FSR/XeSS combine upscaling with AA using ML or spatial reconstruction), and **SSAO (Screen-Space Ambient Occlusion)** — approximating crevice-darkening ambient occlusion using only the depth buffer, sampling a hemisphere of nearby depths per pixel and counting occluded samples (fast and dynamic, but limited to on-screen geometry and prone to depth-discontinuity halos).

The unifying **multi-pass mental model**: name every render target, its format and resolution; identify its producer pass and consumer pass(es); never let a pass read and write the same texture in the same operation (use ping-pong buffer pairs for iterative blurs); verify the pass dependency graph has no cycles; profile with a GPU frame-capture tool (RenderDoc, PIX, Xcode GPU debugger) rather than guessing.

**Prove it:** Design a multi-pass frame on paper: render a shadow map, render the lit scene into an HDR offscreen target, then run a bloom plus tone-mapping post pass to the screen — naming each target and why it exists.

---

## Level 10 · [Master] The Frame as an Engineered Budget

**Concept cluster:** frame time budget (~16.7 ms for 60 FPS), draw call and draw-call overhead, CPU-bound vs GPU-bound, batching and instancing, overdraw, fill-rate vs vertex-bound vs bandwidth-bound, frustum and occlusion culling, level of detail (LOD), profiling and frame capture, 2D vs 3D engine tradeoffs, choosing techniques for target hardware

**Teaching**

Every frame is a fixed spending plan: 16.67 ms at 60 FPS, 33.33 ms at 30 FPS, minus overhead and safety margin (a realistic working target might be 12–14 ms GPU + 8–10 ms CPU render-thread time). The CPU and GPU run pipelined in parallel, so the bottleneck is whichever side takes *longer* — they don't add. This makes diagnosis, not guessing, the entire discipline: is the frame **CPU-bound** (GPU idle, waiting on draw-call submission, culling, or state sorting) or **GPU-bound** (CPU idle, waiting on the GPU to finish)? A profiler with simultaneous CPU/GPU timelines (RenderDoc, PIX, Xcode Instruments, engine-native profilers) answers this directly; quick field tests include halving resolution (if much faster, you were fill-rate/bandwidth bound) or removing all scene content (if still slow, the overhead is structural).

On the CPU side, the **draw call** is the fundamental unit of cost — the command telling the GPU what to render with what state. **Draw call overhead** was severe in older APIs (10–100 microseconds each in the driver); modern low-overhead APIs (Vulkan, D3D12, Metal) reduced but didn't eliminate this. **Batching** (merging multiple objects sharing the same render state into one draw call — static batching for objects that never move, dynamic batching for small movable geometry when the merge cost is less than the call overhead saved) and **GPU instancing** (one draw call rendering a mesh N times with per-instance data — ideal for trees, grass, crowds, particles) are the standard fixes; **GPU-driven rendering** pushes this further, letting the GPU generate its own draw commands from a visibility buffer via indirect draws, minimizing CPU involvement entirely.

On the GPU side, any pipeline stage can be the bottleneck: **vertex-bound** (too many vertices or expensive vertex shaders), **fill-rate/fragment-bound** (too many pixels shaded, worsened dramatically by **overdraw** — shading the same pixel multiple times because later opaque geometry covers earlier work, cured by front-to-back opaque sorting for early-Z rejection or a depth pre-pass), **bandwidth-bound** (memory bus saturated moving textures/render-targets/vertex data — texture compression like BC/ASTC and correct mip usage are the standard fixes, and this is often the *silent* killer since the GPU looks busy while actually stalled), and **compute/ALU-bound** or **texture-sampler-bound** (heavy shader math or excessive/incoherent texture fetches saturating dedicated units). Different passes within one frame can have different bottlenecks — diagnose each pass separately.

**Culling** avoids wasted work before it reaches the GPU: **frustum culling** discards objects whose bounding volume misses the camera's view frustum (cheap, universal); **occlusion culling** goes further, discarding objects hidden behind others (harder — software pre-rasterized occluders, hardware occlusion queries with a frame or two of latency, or GPU-side Hierarchical-Z techniques that avoid the readback delay). **Level of Detail (LOD)** swaps in lower-polygon mesh/material variants as objects recede and cover fewer screen pixels, trading authoring cost and potential **LOD popping** for reduced vertex/bandwidth cost; Unreal's **Nanite** virtualizes this entirely via streamed micro-triangles.

2D and 3D engines have different cost models: 2D's bottleneck is almost always fill-rate or draw-call overhead (never vertex processing), and **sprite atlasing** is 2D's version of batching. Mobile GPUs typically use **tile-based deferred rendering (TBDR)**, rasterizing each tile in fast on-chip memory before writing to DRAM — this makes techniques standard on desktop (like full deferred shading reading mid-frame render targets) potentially architecture-hostile on mobile, favoring forward+/clustered forward instead. Choosing techniques always means matching them to the target hardware's draw-call ceiling, fill-rate, bandwidth, GPU architecture (tile-based vs immediate-mode), and available compressed texture formats.

The core professional workflow: capture a frame in a release/profile build (never debug — validation layers and debug overlays distort measurements, and vsync should be disabled while measuring); read the GPU timeline first to find the largest pass; determine CPU-bound vs GPU-bound; drill into the specific resource type at fault (halve resolution to test fill-rate/bandwidth; strip shader code to test ALU; halve vertex count to test vertex-bound; check draw-call counts and culling time on the CPU side); apply one targeted fix at a time and re-measure, because fixing one bottleneck always reveals the next one waiting underneath. This is not a checklist to memorize — it is judgment: knowing what each technique costs, when it's worth reaching for, and what you're trading away to get it.

**Prove it:** Take a frame that misses its target budget, reason out whether it is CPU- or GPU-bound and which resource is the bottleneck, then propose targeted fixes and name what each one costs.

---

## Glossary

**Albedo** — Base surface color before lighting; in PBR, raw pigment with no baked shadows/lighting.

**Alpha / Opacity** — A per-pixel value (0–1 or 0–255) controlling transparency; the 4th channel alongside R,G,B.

**Alpha Blending** — Mixing a semi-transparent fragment's color with the existing framebuffer color: `result = src*src_alpha + dst*(1-src_alpha)`.

**Ambient Term** — A constant, non-directional light contribution approximating indirect bounce light so nothing goes pure black.

**Anti-Aliasing (AA)** — Techniques (MSAA, TAA, FXAA) reducing jagged edges from discrete pixel sampling.

**Attribute Interpolation** — Smoothly blending vertex attributes across a rasterized triangle via barycentric weights.

**Back-Face Culling** — Discarding triangles facing away from the camera based on winding order; roughly halves triangle workload for closed meshes.

**Bandwidth-Bound** — A GPU bottleneck limited by memory bandwidth rather than raw compute.

**Banding** — Visible stepped gradients from insufficient color depth.

**Barycentric Coordinates** — Weights (α,β,γ, summing to 1) describing any point inside a triangle as a blend of its three vertices.

**Batching** — Combining multiple draw calls sharing render state into fewer, larger ones.

**Bilinear / Trilinear Filtering** — Blending the 4 nearest texels (bilinear) or additionally blending between two mip levels (trilinear) for smooth sampling.

**Bits per Channel (bpc)** — Bits used per color component; 8 bpc is standard, higher (10/16) reduces banding and supports HDR.

**Blend Equation** — The configurable formula combining incoming and existing framebuffer color during blending.

**Blinn-Phong** — A cheaper, better-behaved variant of Phong using the halfway vector H instead of the reflection vector.

**Bloom** — Post-process that blurs and re-adds bright pixels to simulate lens/eye light scattering.

**BRDF** — Bidirectional Reflectance Distribution Function; describes how a surface scatters light between any incoming and outgoing direction.

**Clip Space / Clip Planes** — The 4D homogeneous coordinate space output by the vertex shader / the near-far bounds of the visible depth range.

**Color Depth** — Total bits representing a pixel's color.

**CPU-Bound / GPU-Bound** — Frame bottlenecked by CPU command submission vs by GPU execution.

**Culling (Frustum / Occlusion)** — Discarding geometry outside the camera frustum, or hidden behind other geometry, before full processing.

**Deferred Rendering** — Splitting geometry data capture (G-buffer) from lighting computation into two passes for cheap many-light scaling.

**Depth Buffer (Z-Buffer)** — Per-pixel grid of nearest-surface depth values enabling order-independent hidden-surface removal.

**Depth Testing** — Comparing an incoming fragment's depth to the stored value; only the winner writes.

**Diffuse Reflection (Lambert)** — View-independent light scattering proportional to cos(angle between normal and light direction).

**Directional / Point / Spot Light** — Parallel-ray (sun-like) / radiating-from-a-point / cone-constrained light types.

**Draw Call** — A single CPU-to-GPU render command; each carries overhead, so count matters.

**Edge / Vertex / Triangle** — A line between two vertices / a 3D point with attributes / the flat, convex, 3-vertex rendering primitive.

**Energy Conservation** — A surface cannot reflect more light than it receives; enforced in PBR, violated by naive Blinn-Phong.

**Field of View (FOV)** — The angular width of the camera's frustum.

**Fill Rate** — Pixels/fragments a GPU can shade per second; bottlenecked by overdraw or high resolution.

**Forward Rendering** — Computing lighting directly per-object in the fragment shader during the main pass.

**Fragment** — A candidate pixel from rasterization, carrying interpolated attributes; may lose the depth test and never become a real pixel.

**Fragment / Vertex Shader** — Programs run once per fragment / once per vertex on the GPU.

**Frame / FPS / Refresh Rate / Frame Time** — One rendered image / images produced per second / the display's fixed update cadence / milliseconds available per frame (1000/FPS).

**Framebuffer** — Memory holding the pixel colors of the frame being displayed.

**Fresnel Effect** — Reflectivity increasing toward grazing viewing angles; approximated via the Schlick formula.

**G-Buffer** — The set of full-screen textures (albedo, normal, roughness, depth, etc.) written by deferred rendering's geometry pass.

**Game Loop** — update-then-render, repeated continuously.

**GGX / Microfacet Model** — The dominant PBR specular distribution, treating a surface as countless tiny oriented mirrors.

**GPU Instancing** — One draw call rendering many copies of a mesh with per-instance data.

**HDR (High Dynamic Range)** — Rendering with floating-point targets that preserve values above 1.0, later compressed by tone mapping.

**Index Buffer** — Integer references into a vertex buffer, allowing vertices to be shared across triangles.

**Level of Detail (LOD)** — Swapping in simpler mesh/material variants for distant objects.

**Linear Color Space / sRGB / Gamma Correction** — Physically proportional light values (required for lighting math) vs. the perceptually-encoded display format; the conversion between them.

**Material** — A bundle of texture maps and parameters that a shader interprets to produce a surface's final appearance.

**Matrix (Model / View / Projection / MVP)** — 4×4 transforms moving vertices between coordinate spaces; MVP is their combined product.

**Mesh** — Vertices and triangles describing a 3D shape's geometry.

**Metallic (PBR)** — 0–1 parameter distinguishing dielectric from conductive surfaces.

**Mipmap** — A precomputed pyramid of downsampled texture versions preventing minification shimmer/aliasing.

**Normal (Surface Normal) / Normal Map** — A perpendicular-to-surface direction vector used in lighting / a texture encoding fine per-texel normal variation.

**NDC (Normalized Device Coordinates)** — The -1..+1 (or 0..1 for Z) cube after the perspective divide.

**Overdraw** — Shading the same pixel multiple times due to overlapping geometry, wasting fill rate.

**Painter's Order / Algorithm** — Back-to-front 2D draw ordering; breaks down for arbitrary 3D scenes.

**PBR (Physically Based Rendering)** — Metallic/roughness/albedo-based shading enforcing energy conservation and cross-lighting consistency.

**PCF (Percentage Closer Filtering)** — Averaging multiple shadow-map comparisons to soften shadow edges.

**Perspective / Orthographic Projection** — Depth-scaled (realistic) vs depth-independent (technical/2D) projection modes.

**Phong Shading** — Ambient + diffuse + specular (via reflection vector) classic lighting model.

**Post-Processing** — Full-screen passes (bloom, tone mapping, SSAO, AA) operating on an already-rendered image.

**Rasterization** — Converting a triangle into covered-pixel fragments.

**Real-Time / Offline Rendering** — Time-constrained interactive rendering vs. unconstrained (film) rendering.

**Rendering Equation** — Kajiya's integral describing all light transport; the ground truth every real-time model approximates.

**Roughness (PBR)** — 0–1 parameter controlling microsurface scatter/specular spread.

**Shader** — A small GPU program run per-vertex, per-fragment, or per-compute-thread.

**Shadow Mapping** — Rendering scene depth from the light's viewpoint to determine per-fragment shadowing in the main pass.

**Specular Highlight** — View-dependent bright reflection spot.

**Tone Mapping** — Compressing HDR values into the displayable [0,1] range as the final linear-space step.

**Transparency Sorting Problem** — Depth buffer's discard-not-blend behavior forcing back-to-front ordering of transparent geometry.

**UV Coordinates / UV Mapping** — 2D texture lookup addresses per vertex / the process of assigning them.

**Uniform / Varying** — Shader input constant across a draw call / a vertex-shader output interpolated across a triangle for the fragment shader.

**Vertex Buffer** — GPU memory holding per-vertex data.

**View Frustum** — The truncated-pyramid visible volume bounded by near/far planes and FOV.

**Warp / Wavefront / Warp Divergence** — A lockstep GPU thread group / branching that forces both paths to execute serially within a group.

**Winding Order** — The vertex listing direction (CW/CCW) determining a triangle's front face.

**Wireframe** — A debug view showing only triangle edges.
