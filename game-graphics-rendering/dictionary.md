# Game Graphics & Rendering — From Triangles to Frames — Dictionary

A plain-English reference for every term you will meet climbing the ten rungs of the Game Graphics & Rendering ladder, from raw pixels to engineered frame budgets.

---

## A

**Albedo** — The base color of a surface before any lighting is applied, representing how much light the surface reflects at each wavelength. In PBR workflows it replaces the old "diffuse color" and should contain no lighting or shadow information baked in.

**Alpha / Opacity** — A per-pixel value (usually 0–1 or 0–255) that controls how transparent a surface or sprite is. An alpha of 0 is fully transparent; 1 is fully opaque. Alpha is the fourth channel alongside R, G, B.

**Alpha Blending** — The arithmetic of mixing a semi-transparent fragment's color with whatever color is already in the framebuffer. The most common equation is `result = src_color * src_alpha + dst_color * (1 - src_alpha)`, producing see-through glass, smoke, and water effects.

**Ambient Term** — A constant, non-directional light contribution added to every surface to approximate indirect light that has bounced around the scene. It prevents unlit surfaces from going completely black and is a crude stand-in for global illumination.

**Anti-Aliasing (AA)** — A family of techniques that reduce the "jagged staircase" edge artifact (aliasing) caused by representing a continuous scene on a discrete pixel grid. Common approaches include MSAA (multisample), TAA (temporal), and FXAA (a screen-space filter).

**Attribute Interpolation** — When a triangle is rasterized, the GPU smoothly blends vertex attributes (color, UV coordinates, normals) across all covered fragments using barycentric interpolation. Each fragment receives values computed from the weighted contributions of the three surrounding vertices.

---

## B

**Back-Face Culling** — Discarding triangles whose winding order indicates they are facing away from the camera. Because the inside of a closed mesh is never visible, skipping these triangles roughly halves the number of triangles sent to the rasterizer at no visual cost.

**Bandwidth-Bound** — A GPU bottleneck where the pipeline is limited by memory bandwidth — the rate at which data (textures, framebuffers, geometry) can be moved between VRAM and the GPU's compute units — rather than by raw compute or vertex throughput.

**Batching** — Combining multiple draw calls into fewer, larger ones to reduce CPU-side overhead. Objects that share the same material and mesh data can often be drawn in a single call, dramatically lowering the per-draw-call cost.

**Bilinear Filtering** — A texture sampling mode that blends the four nearest texels surrounding a UV coordinate to produce a smooth result. It eliminates the "blocky" look of nearest-neighbor sampling at the cost of a small amount of blur.

**Bits per Channel** — The number of binary digits used to store each color component (R, G, or B) per pixel. Common values are 8 bits (256 levels, standard sRGB), 10 bits (HDR displays), and 16/32 bits (floating-point HDR framebuffers).

**Blend Equation** — The configurable mathematical formula used during alpha blending to combine the incoming fragment color with the destination framebuffer color. Different equations produce different visual effects: additive blending creates glow and fire; standard alpha blending creates transparency.

**Blinn-Phong** — A refinement of the Phong lighting model that replaces the reflection vector computation with a cheaper "halfway vector" between the light direction and the view direction. Widely used in real-time rendering for decades; still found in many legacy pipelines and stylized games.

**Bloom** — A post-processing effect that makes bright areas of the image bleed light into surrounding pixels, mimicking the optical behavior of lenses and the human eye. Implemented by extracting pixels above a brightness threshold, blurring them, and adding the result back over the full image.

**Buffer Clearing** — Resetting the framebuffer (and depth buffer) to a known default color and depth before drawing the next frame. Skipping this causes the previous frame's content to show through wherever nothing new is drawn.

---

## C

**Clip Planes (Near / Far)** — Two planes perpendicular to the camera's view direction that define the visible depth range. Geometry closer than the near plane or farther than the far plane is clipped and discarded. Setting these values too widely apart reduces depth-buffer precision.

**Clip Space** — The coordinate space produced after the projection matrix is applied. Geometry is represented as 4D homogeneous coordinates; the GPU clips triangles that fall outside the canonical view volume (−w to +w on each axis) before perspective division converts them to NDC.

**Color Depth** — The total number of bits used to represent a single pixel's color, typically the sum of bits across all channels. A 24-bit image uses 8 bits each for R, G, B; adding an 8-bit alpha gives 32-bit color.

**Coordinate Space** — A reference frame that defines position and orientation. Game rendering pipelines move geometry through several spaces in sequence: model space → world space → view/camera space → clip space → screen space.

**CPU-Bound** — A situation where the GPU is idle waiting for the CPU to finish preparing work (processing game logic, issuing draw calls, setting up state). Reducing draw-call count, using batching, or offloading work to the GPU relieves CPU bottlenecks.

**Culling** — Any technique that discards geometry or objects before they are fully processed, saving both CPU and GPU work. The two most common kinds are frustum culling (objects outside the camera's view) and occlusion culling (objects hidden behind other objects).

---

## D

**Deferred Rendering** — A multi-pass rendering architecture that decouples geometry processing from lighting. In the first pass, scene geometry writes surface data (position, normal, albedo, etc.) into a set of textures called the G-buffer. Lighting passes then run per-light on those full-screen textures, making it cheap to support hundreds of dynamic lights. The tradeoff is high memory bandwidth and poor transparency support.

**Depth Buffer (Z-Buffer)** — A full-screen buffer that stores the depth value of the closest surface drawn so far at each pixel. When a new fragment is processed, its depth is compared to the stored value; if it is closer, it overwrites both the color buffer and the depth buffer, ensuring correct hidden-surface removal without sorting.

**Depth Testing** — The per-fragment comparison between the incoming fragment's depth and the current depth-buffer value. The GPU discards the fragment if it fails the test (e.g., it is behind an already-drawn surface), implementing hidden-surface removal automatically.

**Diffuse Reflection (Lambert)** — The component of lighting that scatters equally in all directions from a surface, producing a matte appearance. Its intensity depends only on the angle between the surface normal and the light direction (Lambert's cosine law), not on the viewer's position.

**Directional Light** — A light source treated as infinitely far away, so all its rays are parallel and uniform across the entire scene. It models sunlight or moonlight. A directional light has a direction and color but no position or falloff.

**Draw Call** — A single command issued from the CPU to the GPU instructing it to render a batch of geometry using the current pipeline state (shader, textures, render target, etc.). Each draw call carries non-trivial CPU overhead, so minimizing their count is a key real-time performance concern.

---

## E

**Edge** — A line segment connecting two vertices in a mesh. In a triangle mesh every edge is shared by at most two triangles.

**Energy Conservation** — The physical principle, respected by PBR shading models, that a surface cannot reflect more light than it receives. Surfaces that are highly specular must be less diffuse, and vice versa, so that total reflected energy never exceeds incoming energy.

---

## F

**Field of View (FOV)** — The angle that defines how wide the camera's frustum is, typically measured vertically or horizontally. A wider FOV shows more of the scene and creates a fish-eye distortion; a narrower FOV zooms in and flattens perspective.

**Fill Rate** — The number of pixels (or fragments) the GPU can shade per second. A fill-rate bottleneck occurs when there are too many fragments to shade, often due to high resolution, heavy overdraw, or expensive fragment shaders.

**Forward Rendering** — The traditional rendering approach where each object is drawn once (or once per light) and lighting is computed directly in the fragment shader. Simpler than deferred rendering and handles transparency naturally, but scales poorly with many dynamic lights.

**Fragment** — A candidate pixel produced during rasterization. A fragment carries interpolated attributes (UV, normal, depth, etc.) and is processed by the fragment shader. It becomes a final pixel only if it passes depth and stencil tests.

**Fragment Shader (Pixel Shader)** — A GPU program that runs once per fragment produced during rasterization. It computes the output color (and optionally depth) for that fragment, performing texture sampling, lighting calculations, and any per-pixel effects. Called "pixel shader" in Direct3D terminology.

**Frame** — One complete still image produced by the game and displayed on screen. A smooth game produces many frames per second; each frame represents a snapshot of the game world at a particular moment in time.

**Framebuffer** — The block of GPU memory that holds the pixels of the image being built for display. It typically includes a color buffer and a depth buffer. When rendering is complete, the framebuffer is presented (or flipped) to the display.

**Frame Capture** — The act of recording a single frame's entire GPU command stream for offline inspection using a profiling tool (RenderDoc, PIX, Xcode GPU Frame Debugger, etc.). Frame capture lets you inspect draw calls, shader state, textures, and timing to diagnose rendering bugs and performance problems.

**Frame Time** — The wall-clock duration required to produce one frame, measured in milliseconds. At 60 FPS each frame must complete within approximately 16.7 ms; at 30 FPS the budget is ~33.3 ms. Frame time is the raw performance metric; FPS is derived from it.

**Frame Time Budget** — The maximum number of milliseconds available per frame at a target frame rate. All CPU and GPU work — game logic, physics, draw calls, shading, post-processing — must fit within this budget. Exceeding it causes a frame drop or stutter.

**Frames per Second (FPS)** — The number of frames produced and displayed each second. FPS = 1000 / frame_time_ms. Higher FPS means smoother motion; common targets are 30, 60, and 120 FPS. FPS is an output metric, not a budget tool.

**Frustum** — The truncated-pyramid volume of space visible to the camera, bounded by the near plane, far plane, and four side planes derived from the field of view. Only geometry inside the frustum needs to be rendered.

**Frustum Culling** — Discarding objects whose bounding volumes lie entirely outside the camera frustum before they are submitted for rendering. This is a CPU-side optimization that reduces the number of draw calls and geometry sent to the GPU.

---

## G

**G-Buffer (Geometry Buffer)** — A set of full-screen textures used in deferred rendering to store per-pixel surface data from the geometry pass: typically albedo, world-space normal, roughness/metallic, and depth. Lighting passes read from the G-buffer rather than re-processing geometry.

**Game Loop** — The central repeated cycle of a real-time game: (1) process input and update game state, then (2) render the current state to produce a frame. This loop runs continuously — often hundreds of times per second — for the lifetime of the application.

**GPU (Graphics Processing Unit)** — A massively parallel processor optimized for the kind of independent, data-parallel arithmetic that rendering requires. A modern GPU contains thousands of small shader cores that process vertices and fragments simultaneously, making it orders of magnitude faster than a CPU for these tasks.

**GPU-Bound** — A situation where the CPU has finished preparing work and is waiting for the GPU to finish processing it. GPU bottlenecks are addressed by reducing fragment complexity, lowering resolution, using LOD, culling more aggressively, or choosing simpler shaders.

---

## H

**HDR (High Dynamic Range)** — Rendering and storing color values with a range far exceeding the 0–1 sRGB gamut, so that very bright highlights and subtle shadows can coexist in one frame without clipping. HDR framebuffers use floating-point formats. Before display, a tone-mapping step compresses the HDR range into what the monitor can show.

**Hidden-Surface Removal** — Any technique that ensures only the frontmost visible surface at each pixel ends up in the final image. The depth buffer provides automatic hidden-surface removal without any sorting of geometry.

**HLSL (High-Level Shading Language)** — Microsoft's shading language, used with Direct3D (DirectX). Conceptually similar to GLSL; compiles to GPU bytecode (DXBC or DXIL) that runs on the GPU.

---

## I

**Index Buffer** — A GPU buffer that stores indices into the vertex buffer, allowing vertices to be shared among multiple triangles. Without an index buffer, every triangle needs three unique vertex definitions; with one, a vertex at a shared edge or corner is stored once and referenced many times, saving memory and bandwidth.

**Instancing** — A GPU feature that lets you issue a single draw call that renders many copies of the same mesh with per-instance variation (different transforms, colors, etc.). It dramatically reduces draw-call count for repeated objects like trees, rocks, or particles.

---

## L

**Level of Detail (LOD)** — The practice of swapping out high-detail meshes and textures for lower-detail versions as an object moves farther from the camera, where fine detail is invisible anyway. LOD reduces vertex and fragment workload for distant objects without noticeable quality loss.

**Light Types** — The categories of analytical light sources used in real-time rendering: directional lights (infinite distance, parallel rays), point lights (emit equally in all directions from a position), and spot lights (a cone-shaped beam from a position in a direction). Each has different shadow and attenuation characteristics.

**Linear Color Space** — The mathematical color space where values are proportional to physical light energy. Shading math (blending, lighting) must be performed in linear space to be physically correct; the result is then converted to gamma/sRGB for display.

---

## M

**Material** — A data bundle that describes how a surface responds to light, combining textures (albedo, normal, roughness, etc.) with numeric parameters and a reference to the shader that interprets them. A single mesh can be rendered differently by swapping its material.

**Matrix (Transform Matrix)** — A rectangular array of numbers used to encode a linear transformation (rotation, scale, translation, projection) that can be applied to 3D positions and directions by matrix multiplication. In the rendering pipeline, matrices chain together to move geometry from model space to screen space.

**Mesh** — A 3D shape defined as a collection of vertices connected into triangles (or other polygons). A mesh describes the geometry of an object; a material describes how it looks.

**Metallic (PBR parameter)** — A 0–1 value in PBR workflows that indicates whether a surface behaves as a metal or a dielectric (non-metal). Metals have no diffuse reflection and tinted specular; dielectrics have diffuse reflection and achromatic specular highlights.

**Mipmap** — A pre-computed sequence of progressively smaller, pre-filtered versions of a texture (each half the dimensions of the previous). When a surface is far away and its texels map to less than one screen pixel, the GPU samples from an appropriately sized mip level, preventing flickering aliasing. The full pyramid is generated from the original texture and stored alongside it.

**Model Space (Object Space)** — The local coordinate system of a single 3D object, with its origin at a convenient reference point (often the object's center or base). Vertex positions are defined in model space and transformed into world space by the model matrix.

**Model Transform (Model Matrix)** — The matrix that moves and orients an object from its local model space into world space. It encodes the object's position, rotation, and scale within the scene.

**Model-View-Projection (MVP)** — The concatenated matrix product `M * V * P` applied to each vertex to move it from model space all the way to clip space in one multiplication. `M` is the model matrix, `V` is the view matrix, `P` is the projection matrix.

**MSAA (Multisample Anti-Aliasing)** — An anti-aliasing technique built into the rasterizer that evaluates coverage and depth at multiple sub-pixel sample points per pixel but runs the fragment shader only once per pixel. It smooths geometric edges with moderate cost compared to supersampling.

**MSL (Metal Shading Language)** — Apple's shading language for the Metal graphics API, used on iOS, macOS, and tvOS. Syntactically based on C++14.

---

## N

**Normal Map** — A texture that encodes per-texel surface normal directions, allowing a low-polygon mesh to fake the high-frequency surface detail of a high-polygon mesh in the lighting calculation. Normals are stored as RGB colors where each channel encodes an axis direction.

**Normal (Surface Normal)** — A unit vector perpendicular to a surface at a given point. Normals are central to lighting calculations: the angle between the normal and the light direction determines diffuse brightness, and the angle between the normal and the view vector determines specular reflection.

---

## O

**Occlusion Culling** — Discarding objects that are fully hidden behind other opaque geometry before they are drawn. Unlike frustum culling (which checks the camera volume), occlusion culling accounts for objects blocking each other. It is more expensive to compute but can save significant GPU work in dense environments.

**Offscreen Buffer / Render Target** — A texture (or set of textures) that the GPU renders into instead of the screen's backbuffer. The result can then be used as an input texture in subsequent passes. Essential for shadow mapping, deferred rendering, and post-processing.

**Order-Independent Transparency (OIT)** — A family of algorithms that correctly composite multiple transparent surfaces without requiring them to be sorted back-to-front. Approaches include depth peeling, weighted blended OIT, and per-pixel linked lists. All involve significant complexity or cost compared to sorted alpha blending.

**Orthographic Projection** — A projection mode where objects appear the same size regardless of depth; parallel lines remain parallel. Used for 2D games, CAD, technical diagrams, and isometric views. Contrasts with perspective projection.

**Overdraw** — The condition where the same screen pixel is shaded by multiple fragments (because geometry overlaps). Each shading pass costs fill rate; excessive overdraw is a common cause of GPU fill-rate bottlenecks, especially with transparent objects and complex particle systems.

---

## P

**Painter's Order (Back-to-Front Drawing)** — A 2D rendering strategy (analogous to a painter covering earlier marks) where objects are drawn from farthest to nearest so that closer objects visually cover farther ones. Sufficient for 2D but impractical for arbitrary 3D scenes, which use depth buffering instead.

**PBR (Physically Based Rendering)** — A family of shading models that approximate real-world light physics by obeying energy conservation and using material parameters grounded in measurable surface properties (albedo, metallic, roughness). PBR produces more consistent, realistic results across different lighting conditions than ad-hoc models like Phong.

**Perspective Projection** — The projection mode that makes objects farther from the camera appear smaller, matching human vision and camera optics. Defined by the field of view, aspect ratio, and near/far clip planes.

**Phong Shading** — A lighting model that computes per-fragment color using ambient + diffuse (Lambert) + specular (using the reflection of the light ray around the surface normal) terms. The specular term uses the angle between the reflected ray and the view direction raised to a shininess exponent.

**Pixel** — The smallest addressable unit of a raster display or framebuffer. "Pixel" stands for "picture element." Each pixel stores one color value (typically R, G, B, and optionally alpha).

**Point Light** — A light source that emits equally in all directions from a single point in 3D space, like a bare light bulb. Its intensity falls off with distance (typically by the square of the distance). Point lights require shadow cubemaps and are more expensive to shadow than directional lights.

**Post-Processing** — Image-space effects applied to the fully rendered frame (stored in an offscreen texture) before it is displayed. Examples include bloom, tone mapping, color grading, depth of field, motion blur, SSAO, and screen-space anti-aliasing. Post-processing adds visual polish without re-rendering geometry.

**Profiling** — Measuring where time is actually spent during a frame, using GPU timing queries or platform profiling tools (RenderDoc, Xcode Instruments, NSight, etc.). Profiling is the only reliable way to identify whether a bottleneck is CPU-bound or GPU-bound and which passes or shaders are the worst offenders.

**Projection Matrix** — The matrix that transforms from camera/view space to clip space. It encodes the perspective divide (or orthographic transform), field of view, aspect ratio, and near/far clip planes.

---

## R

**Raster Grid** — The regular two-dimensional array of pixels that makes up a display or framebuffer. All raster images are ultimately represented on this grid, and the job of the rasterizer is to determine which pixels a triangle covers.

**Rasterization** — The process of converting vector geometry (triangles defined by vertices) into a grid of discrete fragments. For each triangle, the rasterizer determines which pixels it covers, interpolates per-vertex attributes across those pixels, and emits one fragment per covered sample.

**Real-Time Rendering** — Generating images fast enough to appear interactive, typically at 30–120+ frames per second. Every technique is a compromise between accuracy and speed. Contrasted with offline rendering, which may take seconds to hours per frame but can achieve near-perfect physical accuracy.

**Refresh Rate** — The number of times per second a display updates its output, measured in hertz (Hz). Common values are 60 Hz, 120 Hz, and 144 Hz. If the game's FPS matches or exceeds the refresh rate, motion appears fully smooth; mismatches cause tearing or stuttering.

**Rendering Equation** — The integral equation, introduced by Kajiya (1986), that describes how light leaving a surface point in a given direction equals the emitted light plus the integral of incoming light from all directions multiplied by the BRDF. It is the physical ground truth that all real-time approximations are trying to cheaply approximate.

**Render Target** — See *Offscreen Buffer*.

**Resolution** — The dimensions of the framebuffer or display in pixels, stated as width × height (e.g., 1920×1080). Higher resolution shows more detail but requires more fill-rate budget and memory.

**RGB Color Channels** — The three components (Red, Green, Blue) that together define a color. Each channel represents the intensity of that primary color. Mixing all three at maximum produces white; all at zero produces black.

**Roughness (PBR parameter)** — A 0–1 value in PBR workflows that controls how microscopically rough a surface is. Rough surfaces scatter specular highlights broadly (blurry reflections); smooth surfaces concentrate them sharply (mirror-like reflections).

---

## S

**Screen Space** — The 2D coordinate space of the output image after all projection and viewport mapping. Coordinates are in pixels. Screen-space techniques (SSAO, screen-space reflections, FXAA) operate on the 2D image rather than on 3D geometry.

**Shadow Mapping** — The standard real-time shadow technique. A depth map is rendered from the light's point of view (the shadow map). During the main pass, each fragment's world position is projected into the light's space and its depth is compared to the shadow map; if it is farther than the stored depth, it is in shadow.

**Shader** — A small GPU program that runs at a specific stage of the graphics pipeline. The two essential programmable stages in real-time rendering are the vertex shader and the fragment (pixel) shader. Shaders are written in shading languages (GLSL, HLSL, MSL, WGSL) and compiled to GPU machine code.

**Shading Language** — A C-like programming language designed for writing GPU shaders. Key languages include GLSL (OpenGL/Vulkan/WebGL), HLSL (Direct3D), MSL (Metal), and WGSL (WebGPU). They share similar concepts but differ in syntax and API integration.

**SIMD (Single Instruction, Multiple Data)** — A parallel execution model where one instruction operates on many data elements simultaneously. GPU shader cores operate similarly: the same shader program runs across thousands of vertices or fragments at once, each with its own data, enabling massive throughput.

**Specular Highlight** — The bright spot of reflected light visible on shiny surfaces when the viewer is near the angle of reflection. Its size and intensity depend on surface roughness and the angle between the viewer and the reflected light ray.

**Sprite** — A 2D image (often with transparency) drawn directly onto the screen, commonly used for characters, UI elements, and effects in 2D games. Sprites are blitted onto the framebuffer at a given position, potentially in a defined painter's order.

**sRGB / Gamma** — The display-encoding color space where values are gamma-corrected (~2.2 power curve) to match the non-linear response of displays and human perception. Textures are typically stored in sRGB; the GPU must linearize them before lighting math and re-apply gamma before display. Mixing linear and sRGB incorrectly produces washed-out or overly dark results.

**SSAO (Screen-Space Ambient Occlusion)** — A post-processing effect that approximates local ambient occlusion (darkening in crevices where indirect light is blocked) using only the depth buffer and screen-space samples. Cheaper than geometry-based AO but limited to what is visible on screen.

**Spot Light** — A light source that emits a cone of light from a position toward a direction, like a flashlight or stage spotlight. It has both the position-based falloff of a point light and an angular falloff based on the cone angle.

**Surface Normal** — See *Normal*.

---

## T

**TAA (Temporal Anti-Aliasing)** — An anti-aliasing technique that accumulates samples across multiple frames, blending the current frame with reprojected previous frames to smooth edges and reduce noise. Produces very clean results at low per-frame cost but can introduce ghosting or blur on fast-moving objects.

**Texel** — A single element (pixel) of a texture map. Analogous to a pixel but in texture space rather than screen space.

**Texture** — An image (1D, 2D, 3D, or cubemap) stored on the GPU and sampled during rendering to add surface detail such as color, roughness, normal variation, or emissive light to a mesh.

**Texture Atlas** — A single large texture containing many smaller sub-images packed together. Using one atlas instead of many small textures reduces texture bind changes (draw-call state changes) and can improve cache coherence, lowering both CPU and GPU overhead.

**Texture Filtering** — The method used to compute a texture color when a UV coordinate falls between texel centers (magnification) or maps to less than one texel per pixel (minification). See also: nearest-neighbor, bilinear, trilinear, anisotropic filtering.

**Texture Sampling** — The act of reading a color value from a texture at a given UV coordinate during shader execution. The GPU hardware texture sampler performs filtering, mip selection, and address-mode wrapping automatically.

**Tone Mapping** — The process of compressing a wide HDR color range into the 0–1 range that a standard display can show. Tone mapping operators (Reinhard, ACES, Uncharted 2, etc.) control how bright highlights roll off and how shadow detail is preserved.

**Triangle** — The fundamental rendering primitive. Every surface in a 3D game is ultimately decomposed into triangles before being sent to the GPU. Triangles are always flat (planar) and convex, making rasterization, normal computation, and attribute interpolation simple and deterministic.

**Trilinear Filtering** — An extension of bilinear filtering that also blends between two adjacent mip levels, eliminating the visible "pop" line where the GPU switches from one mip to another. Slightly more expensive than bilinear but almost always worth it.

---

## U

**Uniform** — A shader input variable that is constant across all vertices or fragments in a single draw call — for example, the MVP matrix, a light position, or a texture sampler. Uniforms are set by the CPU and read identically by every GPU thread in that draw.

**UV Coordinates** — A 2D coordinate pair (U horizontal, V vertical) in the 0–1 range that defines how a texture maps onto a mesh's surface. UV coordinates are vertex attributes, and the GPU interpolates them across triangles so the fragment shader can look up the correct texel for each fragment.

**UV Mapping** — The process (done by an artist or tool) of unwrapping a 3D mesh's surface into 2D and assigning UV coordinates to each vertex, determining how textures are applied to the model.

---

## V

**Varying** — A shader value that is output from the vertex shader and interpolated across the triangle before being passed to the fragment shader. In GLSL older terminology these are called "varyings"; in modern GLSL/HLSL they are declared as `out`/`in` variables between stages.

**Vertex** — A point in 3D space that is a corner of a triangle. Each vertex carries attributes: at minimum a position, but often also a normal, UV coordinates, and vertex color.

**Vertex Attributes** — Per-vertex data stored in vertex buffers and read by the vertex shader. Common attributes include position (XYZ), normal (XYZ), UV coordinates (UV), tangent, and vertex color.

**Vertex Buffer** — A GPU buffer holding an array of vertex data. The GPU reads from this buffer during the vertex-processing stage to feed the vertex shader.

**Vertex Shader** — The programmable GPU stage that processes each vertex independently. Its primary job is to transform vertex positions from model space to clip space (by applying the MVP matrix), though it can also compute per-vertex lighting, animate skinned meshes, or pass data to later stages.

**View Space (Camera Space)** — The coordinate system where the camera is at the origin, looking down the negative Z axis (by convention). The view matrix transforms world-space positions into view space, making camera-relative calculations straightforward.

**View Transform (View Matrix)** — The matrix that moves geometry from world space into view/camera space. It is the inverse of the camera's world-space transform: if the camera moves right, the world effectively moves left.

**Viewport** — The rectangular region of the render target that the clip-space output maps onto. Typically the full window or screen, but can be a sub-region for split-screen, picture-in-picture, or texture rendering.

**Viewport Transform** — The final mapping from Normalized Device Coordinates (NDC, −1 to +1) to pixel coordinates in the viewport. This is a fixed-function step the GPU applies automatically.

---

## W

**Wireframe View** — A debug rendering mode that draws only the edges of triangles, making the mesh topology and polygon count visible. Useful for inspecting geometry, diagnosing LOD transitions, and checking UV seams.

**Winding Order** — The clockwise or counter-clockwise sequence in which a triangle's vertices are listed. The GPU uses winding order to determine which side of the triangle is the front face and which is the back face, enabling back-face culling. The convention (CW vs CCW for front) varies by graphics API.

**World Space** — The global coordinate system shared by all objects in a scene. Every object's model-space geometry is placed into world space by its model matrix, establishing its position and orientation relative to all other objects.

**WGSL (WebGPU Shading Language)** — The shading language specified for the WebGPU API (modern GPU access in browsers). Syntactically different from GLSL and HLSL but shares the same conceptual pipeline stages.

---

## Z

**Z-Buffer** — See *Depth Buffer*.

**Z-Fighting** — A visual artifact where two surfaces at nearly the same depth value flicker or intermingle because the depth buffer lacks the precision to consistently distinguish them. Common causes are two coplanar surfaces (e.g., decals placed directly on another mesh) or a badly tuned near/far clip range that compresses depth precision.
