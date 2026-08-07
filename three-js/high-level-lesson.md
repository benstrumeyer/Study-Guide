# Three.js — 3D on the Web: The Complete Ladder

Three.js wraps the raw WebGL API into a workable scene graph, giving you cameras, lights, materials, loaders, and a post-processing pipeline without hand-writing GLSL for every triangle. This lesson takes you from "I can put a box on screen" to "I can architect a production-grade 3D application that doesn't leak VRAM" across ten levels. Each level builds directly on the ones before it: the render call from Level 1 never changes, you just feed it richer and richer scenes. By the end you will be able to set up a scene/camera/renderer correctly, build animated hierarchies, hand-author geometry, light and shadow a scene, wire up full PBR materials with image-based lighting, load and animate production glTF assets, make a scene interactive via raycasting, make a heavy scene fast via instancing/culling/LOD, write custom GLSL and post-processing, and — at the top — own the entire GPU memory lifecycle and make staff-level framework decisions.

## How to use this lesson

Read it top to bottom the first time — later levels assume you understand the vocabulary from earlier ones. After that, treat it as a reference: jump to a level, read its "Teaching" section, then use the "Prove it" line as a self-check. Ask me to quiz you, go deeper on any concept, or explain a pitfall again — this file is meant to be talked through, not just read.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Set up `WebGLRenderer` + `Scene` + `PerspectiveCamera`, size correctly, render one static frame |
| 2 | Beginner | Build `Object3D` hierarchies, drive a delta-time render loop, use `OrbitControls` |
| 3 | Novice | Hand-author `BufferGeometry`, distinguish unlit vs. lit materials |
| 4 | Novice | Light a scene with all five light types and tune the shadow-map pipeline |
| 5 | Intermediate | Build a full PBR texture stack with correct color management and IBL |
| 6 | Intermediate | Load compressed glTF and drive skeletal animation with crossfading |
| 7 | Advanced | Raycast for hover/click/drag interaction, and keep picking cheap |
| 8 | Advanced | Diagnose and fix draw-call, vertex, and fill-rate bottlenecks |
| 9 | Expert | Build multi-pass post-processing and author custom GLSL shaders |
| 10 | Master | Own the GPU resource lifecycle; make framework/architecture tradeoffs |

---

## Level 1 — The Holy Trinity: Scene, Camera, Renderer

**Capability:** Set up a `WebGLRenderer`, attach its `domElement` to the page, size it to the viewport with correct `devicePixelRatio`, create a `Scene` and a `PerspectiveCamera`, and call `renderer.render(scene, camera)` to produce a single frame. Understand NDC vs. world space and that the camera defines the transform between them.

**Concept cluster:** WebGLRenderer, Scene, PerspectiveCamera, the canvas element, NDC vs world space, the single-frame `render()` call, sizing to the viewport and devicePixelRatio.

### Teaching

Every Three.js app rests on exactly three objects, and it helps to think of them as a film shoot: the **Scene** is the set — a container that holds meshes, lights, and helpers with no opinion about how they'll be viewed. The **Camera** is the camera on set — it has a position, an orientation, and a lens (field of view), and it defines what portion of 3D space becomes visible in a shot. The **Renderer** is the entire crew and processing pipeline: it takes the set and the shot setup and produces pixels on a `<canvas>`. Critically, the renderer is stateless about your world — every call to `renderer.render(scene, camera)` re-projects the whole scene from scratch. There's no persistent "movie," just repeated snapshots.

Before touching code you need the coordinate pipeline: **World Space** (where you place objects) → **View Space** (world re-expressed relative to the camera, which sits at the origin) → **Clip Space** (after the projection matrix; a 4D homogeneous form) → **NDC**, Normalized Device Coordinates (after dividing by w, everything visible is squashed into the cube [-1, 1] on all axes — this is resolution-independent) → **Screen Space** (NDC mapped to actual canvas pixels). You rarely touch the middle steps directly, but bugs live in the gaps — especially the aspect-ratio step between clip space and NDC.

`THREE.PerspectiveCamera(fov, aspect, near, far)` takes four arguments. **fov** is the vertical lens angle in degrees (75° is a natural default; very high fov gives a fisheye look, very low gives a telephoto compression). **aspect** is canvas width/height — get this wrong (e.g. hardcode 1) and geometry stretches or squishes, because the NDC cube is always square but your canvas usually isn't. **near** and **far** define the view frustum, the truncated pyramid of visible space; keep the near/far *ratio* tight, since it affects Z-buffer precision and fighting z-fighting artifacts often comes down to this.

`THREE.WebGLRenderer` creates the WebGL context and issues the GPU draw calls. It creates its own `<canvas>` (`renderer.domElement`) that you must append to the DOM yourself — nothing happens automatically. Two sizing calls are mandatory: `renderer.setSize(width, height)` sets the CSS-pixel size, and `renderer.setPixelRatio(window.devicePixelRatio)` tells it how many physical pixels to render per CSS pixel. Skipping the pixel-ratio call produces blurry output on Retina/high-DPI screens because the browser upscales a low-res framebuffer. A `Mesh` combines a **Geometry** (shape — vertex positions, normals, UVs) and a **Material** (surface appearance). `MeshBasicMaterial` is the right choice for a first frame because it needs no lights — it renders flat color with zero lighting math.

### Pitfalls worth internalizing
The camera and mesh both default to position (0,0,0) — if you don't move the camera back, you're inside the geometry and see nothing. The camera looks toward -Z by default, so an object placed at positive Z behind the camera won't render either. Forgetting `camera.updateProjectionMatrix()` after changing `fov`/`aspect`/`near`/`far` leaves the cached projection matrix stale — the change silently does nothing. Forgetting to append `renderer.domElement` to the document means your code runs error-free but nothing appears anywhere.

**Prove it:** Instantiate a `WebGLRenderer` attached to a canvas, build a `Scene`, position a `PerspectiveCamera` so the object is visible, set aspect ratio and pixel ratio correctly, and call `renderer.render(scene, camera)` exactly once to render one static, correctly-sized, non-distorted mesh.

---

## Level 2 — The Scene Graph and the Render Loop

**Capability:** Build `Object3D` hierarchies with `Group`, understand local vs. world transforms, run a `requestAnimationFrame` loop driven by delta time (not frame count), and use `OrbitControls`.

**Concept cluster:** Object3D hierarchy, parent/child transforms, position/rotation/quaternion/scale, local vs. world matrices, Group, right-handed coordinate system, `requestAnimationFrame` + delta-time loop, OrbitControls.

### Teaching

Level 1 produced one frozen frame. The scene graph and render loop make it a living, navigable world. Think of a crib mobile: a central arm, shorter arms hanging from it, shapes hanging from those. Spin the central arm and everything moves with it; tilt one child arm and only its shapes move. Every object in Three.js — meshes, lights, cameras, groups — inherits from **Object3D**, a transform node carrying `position` (a Vector3, local to the parent), `rotation` (Euler angles, default order `'XYZ'`), `quaternion` (kept automatically in sync with rotation — pick one representation per object and stick to it, since writing to both in the same frame means the second write wins), `scale`, and two matrices: `matrix` (local transform) and `matrixWorld` (accumulated from the scene root down). You almost never touch the matrices directly; Three.js recomputes them automatically each frame via `matrixAutoUpdate`.

Three.js uses a **right-handed, Y-up coordinate system**: +X right, +Y up, +Z toward the viewer. When Three.js computes a child's `matrixWorld`, it does `child.matrixWorld = parent.matrixWorld × child.matrix` — the child's local position is offset from wherever the parent ended up in the world. Rotate the parent and every descendant swings with it, exactly like the mobile. `Group` is a subclass of `Object3D` with no geometry of its own — purely a named container so you can move a collection of objects as a unit. A **pivot** (informal term) is a Group placed at a center of rotation: put the orbiting object at an offset from the pivot, then rotate the pivot itself to sweep the child in a circle. For a solar system: sunMesh spins in place; planetOrbitPivot (at the scene origin) holds planetMesh at an offset — rotating the pivot orbits the planet; moonOrbitPivot is parented to *planetMesh itself* (not the scene) so the moon's orbit center tracks wherever the planet currently is.

The render loop uses `requestAnimationFrame(callback)`, a browser API that fires just before the next paint, synced to display refresh rate (~60Hz, ~120Hz — you don't control it). The callback receives a millisecond timestamp, the raw material for delta-time animation: `delta = (currentTime - previousTime) / 1000`. Multiplying all motion by delta guarantees frame-rate independence — a fast GPU at 120fps and a throttled phone at 30fps both complete the same orbit in the same wall-clock second. Clamp delta (e.g. `Math.min(rawDelta, 0.1)`) to avoid objects teleporting after the tab is backgrounded and resumes with a huge elapsed time. `OrbitControls` (not in Three.js core — lives in `examples/jsm/controls/`) attaches mouse/touch listeners and modifies the camera's position/lookAt each frame; you must call `controls.update()` inside the loop for damping (`enableDamping`) to apply.

### Pitfalls worth internalizing
Driving animation by frame count instead of delta time makes speed depend on display refresh rate. Forgetting `updateProjectionMatrix()` after a resize handler changes `camera.aspect` leaves the projection stale. Forgetting `controls.update()` breaks damping/auto-rotation. Parenting an orbit pivot to the scene instead of to the object it should follow decouples its motion from that object. Scaling a parent mesh also scales any child pivots attached to it, distorting their orbital radius unexpectedly.

**Prove it:** Build a parented sun/planet/moon hierarchy and animate it with a `requestAnimationFrame` loop that advances by delta time. Add `OrbitControls` to orbit the scene, and confirm child transforms compose correctly: rotating the parent carries children along while each child's local position stays constant in its own frame.

---

## Level 3 — Geometry and Material Basics

**Capability:** Create and inspect `BufferGeometry`, understand `position`/`normal`/`uv` attributes, distinguish indexed from non-indexed geometry, and choose between `MeshBasicMaterial` and `MeshStandardMaterial`.

**Concept cluster:** BufferGeometry, position/normal/uv attributes, indexed vs. non-indexed geometry, built-in primitives, MeshBasicMaterial vs. MeshStandardMaterial, wireframe, vertex normals, double-sided rendering, the geometry/material/Mesh relationship.

### Teaching

This level opens the mesh black-box. Think of a mesh as a hand-puppet: the **geometry** is the wire armature — pure numbers describing where corners sit and how they connect into triangles. The **material** is the fabric — color, shininess, texture. The **Mesh** is pulling fabric over the armature so they travel together. The GPU can only draw triangles; your job is describing those triangles in a flat array of numbers called a buffer.

A `BufferGeometry` holds a dictionary of **attributes**, each a `THREE.BufferAttribute` wrapping a typed array (`Float32Array` for positions/normals/UVs, `Uint16Array`/`Uint32Array` for indices) plus an **item size** — how many numbers make one logical element. Every lit mesh needs `position` (item size 3), `normal` (3, the outward unit vector at each vertex), and `uv` (2, texture coordinates). A separate **index buffer** lists vertex indices in triangle order — three consecutive indices define a triangle.

**Indexed vs. non-indexed:** a quad has 4 unique corners but 6 vertex entries if you list each triangle's vertices in full (non-indexed); with an index buffer you store 4 unique positions and reference them by 6 integers. For dense meshes, sharing can cut memory 30-50% and lets the GPU reuse transformed vertices via the **post-transform cache**. The tradeoff: every shared vertex must carry *identical* attributes. A hard crease — where two faces meeting at an edge need different normals — cannot share that vertex; it must be duplicated. This is why an exported cube has 24 vertices, not 8: each corner splits into 3 copies, one per face, each with a face-perpendicular normal.

A **vertex normal** is authored data (not derived at render time) — a unit vector encoding which way the surface faces there. The lighting shader computes roughly `diffuse = max(dot(N, L), 0) × lightColor × surfaceColor` — without normals this dot product is undefined. **Smooth normals** average the face normals of triangles sharing a vertex (produces curved-looking shading on faceted geometry); **flat normals** give every vertex in a triangle the same face normal (produces visible edges/facets, and forces non-indexed geometry since shared vertices can't have different normals). `geometry.computeVertexNormals()` computes smooth normals from position + index data — but it must be called *after* `setIndex()` and `setAttribute('position', ...)`, or it treats the data as non-indexed and produces flat-looking results.

`MeshBasicMaterial` ignores normals and lights entirely, outputting flat color — zero-cost, looks like a sticker, useful for debug/UI/wireframes. `MeshStandardMaterial` is PBR: it needs normals and at least one light (or environment map) or it renders solid black. The **Mesh binding** (`new THREE.Mesh(geometry, material)`) is deliberately a separable pair — the same geometry can serve multiple meshes with different materials and vice versa, mirroring how GPUs actually store vertex data (buffers) separately from material parameters (uniforms/textures).

**Winding order** matters: Three.js/WebGL cull back-facing triangles by default (counter-clockwise = front-facing). Get the vertex order wrong in hand-authored geometry and a face becomes invisible from the front; `material.side = THREE.DoubleSide` is a debug fix (roughly doubles fill-rate cost) rather than a permanent solution.

### Pitfalls worth internalizing
A black `MeshStandardMaterial` mesh with no console error almost always means no lights in the scene. `computeVertexNormals()` called before `setIndex()` produces wrong (flat instead of smooth, or vice versa) results. Modifying positions at runtime does not auto-update normals — you must recompute them. `Uint16Array` index buffers silently wrap around past 65,535 vertices; use `Uint32Array` for dense meshes. Sharing one `BufferGeometry` across meshes means mutating it (including calling `computeVertexNormals()`) affects every mesh using it — `clone()` when independence is needed.

**Prove it:** Build a custom `BufferGeometry` from raw typed arrays (positions + indices + normals), render it with both an unlit and a lit material, and explain why the unlit one looks flat while the lit one needs normals and a light to show form. Inspect vertex count and attribute layout via `geometry.attributes`.

---

## Level 4 — Lighting and the Shadow Model

**Capability:** Use all five light types with appropriate color/intensity, enable the shadow-map pipeline end-to-end, tune the shadow camera frustum and bias, and explain the cost and limits of real-time shadows.

**Concept cluster:** Ambient/Directional/Point/Spot/Hemisphere lights, light color and intensity, shadow-map pipeline (castShadow/receiveShadow, shadow camera frustum, map resolution, bias/acne/peter-panning), the cost of shadow-casting lights, limits of per-pixel lighting without global illumination.

### Teaching

Outside on a sunny day, every ray hitting you travels in nearly the same direction — that's a **DirectionalLight**: no real position, parallel rays, lights everything equally regardless of distance, uses an **orthographic** shadow camera (since parallel rays produce a box-shaped frustum, not a pyramid). A flashlight radiating from a point with distance falloff is a **PointLight** — it must look in all six directions for shadows (a cube map), making it the most expensive shadow-casting light by a wide margin (six depth passes instead of one). Narrow that flashlight to a cone and you get a **SpotLight**, using a perspective shadow frustum matching its cone angle. Bounced light filling a white room without a direct source is faked with **AmbientLight** (flat, no direction, no shadows) or **HemisphereLight** (two colors: sky-direction and ground-direction, a richer and cheaper fill than flat ambient).

The lighting equation per direct light is roughly `contribution = light_color × light_intensity × dot(N, L) × material_response` — surfaces facing away from the light (dot ≤ 0) get zero contribution; ambient bypasses this math entirely, adding a constant.

Shadows are expensive because the GPU has no innate notion of occlusion. Three.js fakes it with a **shadow map**: before the visible frame, it re-renders the *entire scene* from the light's point of view, recording depth into a texture (`light.shadow.map`). During the main pass, each fragment converts its position into the light's clip space, samples the stored depth, and compares — farther than stored means shadowed. By default Three.js applies **PCF** (Percentage-Closer Filtering): sampling several neighboring texels and averaging the binary test for softer edges (`PCFSoftShadowMap` is the quality-friendly default; `BasicShadowMap` is hard-edged; `VSMShadowMap` is variance-based). Each shadow-casting light means one more full render pass before the visible frame even starts — two lights, two extra passes; ten lights, ten extra passes.

The **shadow camera frustum must tightly bound the scene**. A DirectionalLight's shadow camera has `left`/`right`/`top`/`bottom`/`near`/`far` properties defining a box; if that box is far larger than your actual scene, most of the fixed-resolution shadow-map texels are wasted on empty space, and shadows look blocky. Tightening the frustum almost always beats raising `mapSize` for quality — and `mapSize` must be a power of two, with doubling it quadrupling memory and fill cost. Always call `updateProjectionMatrix()` on the shadow camera after changing its frustum properties, same discipline as the main camera.

**Shadow acne** — self-shadowing stipple on surfaces that should be lit — comes from floating-point precision: a fragment's depth as sampled from the shadow map differs slightly from what was stored, so the surface wrongly shadows itself. `light.shadow.bias` (typically -0.001 to -0.005 for directional lights) is a small negative offset that pushes the shadow comparison to fix this. Overcorrect and you get **peter-panning**: the shadow visibly detaches from its caster, looking like it's floating, because the bias pushed too far. `shadow.normalBias` offsets along the surface normal rather than light direction and is often more robust on sloped geometry. There's no universal correct bias value — it's iterative tuning per scene.

Real-time per-pixel lighting only accounts for direct illumination reaching a surface from each light — there is no secondary bounce (**global illumination**), so the underside of objects goes pure black without a fill light, and color bleeding (a red wall tinting a white ceiling) doesn't happen automatically. Standard workarounds: ambient/hemisphere fill lights, `RectAreaLight` for soft area lighting (no shadow support — there's no single point of view to render a shadow map from), and pre-baked lightmaps or environment maps (Level 5) to fake bounced light.

### Pitfalls worth internalizing
Forgetting `scene.add(sun.target)` on a DirectionalLight means moving the target has no effect — it's a plain Object3D whose world matrix only updates if it's in the scene graph. Leaving the shadow camera frustum at defaults (often oversized) produces blocky shadows that more resolution barely fixes. Forgetting `castShadow`/`receiveShadow` flags (opt-in per object and on the light) means shadows silently don't appear. Enabling PointLight shadows without realizing the 6x cost. Non-power-of-two `mapSize` values are unsafe on some platforms.

**Prove it:** Light a scene with a directional light plus a fill light, enable shadow maps, and tune the shadow camera frustum and bias until shadows are crisp without acne or peter-panning. Explain the per-light shadow cost and why the shadow camera must tightly bound the visible scene.

---

## Level 5 — Textures and Physically-Based Rendering

**Capability:** Load textures asynchronously, configure wrapping/filtering/anisotropy, get color space and tone mapping right, and wire up a full PBR material stack with environment-map IBL.

**Concept cluster:** Texture loading and TextureLoader, UV mapping, wrapping/repeat, filtering and mipmaps, anisotropy, color space (sRGB vs linear) and tone mapping, PBR metalness/roughness workflow, normal/AO/emissive/displacement maps, environment maps and IBL.

### Teaching

Two ways to fake a rusted bolt: hand-paint the lighting into a texture (old Phong/Blinn approach — looks right in one scene, flat in another because the lighting was baked by hand), or hand the GPU a dossier of physical properties — base color, which pixels are metal, how rough the surface is, micro-dents encoded as a normal map — and let it simulate light mathematically. That's **PBR**, and it stays correct across different lighting environments because it's using real light math rather than an artist's guess.

A **texture** is a 2D image mapped onto triangles via **UV coordinates** (0-1 floats per vertex). `TextureLoader.load()` is non-blocking — it returns a `Texture` immediately and populates it when the image arrives; use `loadAsync()` or `Promise.all()` so you know when everything is ready before adding meshes to the scene. **Wrapping** modes decide what happens when UVs leave [0,1]: `ClampToEdgeWrapping` stretches the edge pixel (good for decals), `RepeatWrapping` tiles, `MirroredRepeatWrapping` tiles with alternating flips to hide seams; `texture.repeat.set(x, y)` scales tile count.

**Mipmaps** are a precomputed pyramid of progressively halved texture copies, used to avoid shimmering aliasing when a textured surface is far from camera — the GPU picks the mip closest to a 1:1 texel-to-pixel ratio. Generated automatically for power-of-two textures; non-power-of-two textures can't mipmap and fall back to blurrier linear filtering. **Minification filter** (surface far away, texel smaller than pixel) defaults to trilinear (`LinearMipmapLinearFilter`); **magnification filter** (surface close, texel bigger than pixel) uses bilinear (`LinearFilter`) or blocky `NearestFilter` for pixel-art looks. **Anisotropic filtering** additionally sharpens textures viewed at steep angles (a floor stretching to the horizon) by sampling along the axis of greatest distortion — query `renderer.capabilities.getMaxAnisotropy()` rather than hardcoding a value.

The PBR **metalness/roughness workflow** (industry standard; what glTF and Substance Painter use) breaks a material into: **base color/albedo** (raw diffuse color, sRGB texture), **normal map** (tangent-space micro-geometry, linear), **roughness** (white=rough/scattered, black=smooth/mirror, linear, usually the green channel of an ORM atlas), **metalness** (white=metal, black=dielectric, linear, blue channel of ORM), **AO/ambient occlusion** (contact-shadow approximation in crevices, linear, red channel of ORM, reads from a *second* UV set `uv2`), **emissive** (self-illuminating regardless of scene lights, sRGB), and **displacement** (actually moves vertices along the normal, unlike normal mapping which is a shading trick — needs dense subdivision to show). **ORM packing** — Occlusion/Roughness/Metalness in the R/G/B channels of one image — is standard practice to cut three texture binds to one.

**Color space is the single most underrated pitfall.** The eye perceives brightness non-linearly; images are stored gamma-corrected in **sRGB**. Shaders do lighting math in **linear light** (so two lights added together double the brightness — a linear operation). Feed an sRGB texture straight into linear math without decoding it and colors get doubly-brightened — the result looks washed out and pale. The rule: color data humans authored (albedo, emissive) is sRGB and must decode to linear (`texture.colorSpace = THREE.SRGBColorSpace`); non-color data (normal, roughness, metalness, AO, displacement) is already linear and must NOT be decoded (`THREE.NoColorSpace`). On the output side, `renderer.outputColorSpace = THREE.SRGBColorSpace` re-encodes the final linear result back to sRGB for the display — skip it and the image looks dark and desaturated.

Even with correct color spaces, HDR image-based lighting can blow out highlights past the display's 0-1 range. **Tone mapping** compresses that range while preserving perceived contrast: `NoToneMapping` (raw, blows out), `LinearToneMapping`, `ReinhardToneMapping`, `ACESFilmicToneMapping` (the film-industry standard — usually the right default), `AgXToneMapping` (newer, handles saturated colors better). `toneMappingExposure` is a pre-tonemapping multiplier, like a camera's exposure dial.

**Environment maps / IBL** capture a full panoramic HDRI as an omnidirectional light source — the only practical way to get convincing reflections and ambient diffuse without expensive real-time global illumination. Load with `RGBELoader`, then run it through a `PMREMGenerator` (Pre-filtered Mip-mapped Radiance Environment Map) — a version pre-convolved at multiple roughness levels so rough surfaces sample a blurred version and smooth surfaces sample the sharp one, cheaply. `scene.environment = envMap` applies IBL to every PBR material with `envMapIntensity > 0`.

### Pitfalls worth internalizing
Washed-out pale colors: forgot `albedo.colorSpace = SRGBColorSpace`. Dark/flat/desaturated output: forgot `renderer.outputColorSpace = SRGBColorSpace`. Inverted normal map (dents look like bumps): DirectX vs OpenGL Y-axis convention mismatch — negate `normalScale`'s Y. AO map has no effect: geometry is missing `uv2` (aoMap reads uv2, not uv). Environment map loaded but no reflections visible: forgot `scene.environment = envMap` (setting only `scene.background` doesn't light anything), or metalness/roughness values suppress visible reflection. Non-power-of-two textures silently lose mipmaps. Too many separate texture binds per material — pack into ORM.

**Prove it:** Build a convincing PBR material stack — base color, normal, roughness, metalness, AO — on a model, add an environment map for IBL, and get color management right (sRGB decode on color textures, linear on data textures, correct renderer output color space, appropriate tone mapping) so the result is neither washed out nor crushed, in both a dark and bright scene.

---

## Level 6 — Loading glTF and Animating Rigged Models

**Capability:** Load a compressed rigged glTF model, play and crossfade animation clips through an AnimationMixer, and traverse the loaded hierarchy to inspect and modify it.

**Concept cluster:** Why glTF is the standard runtime format, GLTFLoader, Draco/Meshopt compression, KTX2/Basis texture compression, AnimationMixer/AnimationClip/AnimationAction, blending and crossfading, skinned meshes and skeletons, traversing a loaded scene graph.

### Teaching

Everything through Level 5 was hand-carved furniture — hand-authored geometry, hand-placed lights, hand-written materials. Nobody ships a game character by typing vertex coordinates by hand; production assets arrive as exported files. **glTF** (GL Transmission Format) won the standards war for web 3D delivery the way JPEG did for images: it's not an editor format, it's a *runtime delivery* format, designed to be as close to "what the GPU needs" as possible so parsing is cheap. It's an open Khronos standard: a `.gltf` file is JSON (scene structure, nodes, meshes, materials, animations) plus a `.bin` binary buffer; `.glb` packs both into one binary blob. Its base material model is metalness/roughness PBR — exactly what Level 5 taught — so materials round-trip faithfully.

Two compression extensions matter for web delivery. **Draco** (`KHR_draco_mesh_compression`, from Google) compresses mesh connectivity and attributes graph-theoretically, typically 5-10x smaller, at the cost of CPU decode time on load (not per-frame). **Meshopt** (`KHR_meshopt_compression`) decodes faster than Draco with a slightly worse ratio — better for meshes that must load quickly on weaker devices. **KTX2/Basis Universal** (`KHR_texture_basisu`) is a GPU-native texture container: normal JPEG/PNG must decode to raw RGBA and then get re-encoded by the GPU into its own compressed format; Basis Universal textures transcode *directly* into whatever format the current hardware supports, skipping that RGBA round-trip and cutting memory/upload time significantly.

Loading with all three requires a **loader chain**: `GLTFLoader` (the main loader) plus `DRACOLoader` (needs a WASM decoder at a path you configure), `KTX2Loader` (needs a WASM transcoder path *and* a reference to your renderer via `detectSupport(renderer)`, called before any load, so it knows the target GPU format), and `MeshoptDecoder` (a small WASM module attached directly). All three are configured on the `GLTFLoader` instance before calling `load()`.

The loaded `gltf` object exposes `.scene` (a `THREE.Group` — the root of the loaded hierarchy, add this to your scene), `.animations` (array of `AnimationClip`), `.cameras`, and `.asset` metadata. `gltf.scene` is a normal Object3D tree — traverse it with `.traverse()` or `getObjectByName()` exactly as you would any scene graph from Level 2.

A **SkinnedMesh** stores, per vertex, up to four bone indices and weights in addition to position/normal; the vertex shader blends bone transforms before computing final position — this GPU-side blending is "skinning." The **Skeleton** is a tree of `Bone` objects (each just an Object3D with a transform); you never manipulate bones directly unless writing inverse kinematics — the animation system does it. **AnimationClip** is a named recording containing `KeyframeTrack`s (timestamped property changes — a bone's quaternion over time, a morph-target weight). **AnimationMixer** is the playback engine bound to one root object; you call `mixer.update(deltaSeconds)` every frame (seconds, not milliseconds — a common bug is passing ms and getting animations that appear frozen at 1/1000 speed). **AnimationAction** is a handle to one clip playing on one mixer, obtained via `mixer.clipAction(clip)`, with `play()`, `stop()`, `fadeIn(duration)`, `fadeOut(duration)`, and `crossFadeTo(otherAction, duration, warp)` for smooth transitions. Multiple actions playing simultaneously blend additively weighted by their `weight` property — this is how crossfading avoids a hard snap between clips. Before crossfading to a previously-played, now-stopped action, call `.reset()` or it resumes from its stopped end-time rather than the beginning.

Because `GLTFLoader.load()` is asynchronous, all post-load setup (adding to scene, traversing, mixer setup, starting animations) must happen inside the success callback or via the promise-based `.loadAsync()`. Multiple meshes in a loaded hierarchy commonly share one `Material` instance — mutate `node.material.color` directly and you recolor every mesh using that material; clone first (`node.material = node.material.clone()`) if you intend a per-mesh change. Clip names come from the authoring tool and can be inconsistent (`"Idle"`, `"idle"`, `"CharacterArmature|Idle"`) — `AnimationClip.findByName()` is case-sensitive exact match, so log `gltf.animations.map(c => c.name)` before writing lookup code.

### Pitfalls worth internalizing
Forgetting to copy Draco/KTX2 decoder files to a served static path causes silent failures or cryptic 404s. Calling `load()` before `ktx2Loader.detectSupport(renderer)` breaks the transcoder. Wrong `renderer.outputColorSpace` makes glTF color textures look washed out even though GLTFLoader sets texture color spaces correctly internally. Passing milliseconds instead of seconds to `mixer.update()`. Skipping `castShadow`/`receiveShadow` traversal on loaded meshes (defaults to false). Disposing DRACOLoader/KTX2Loader mid-load rather than after all loads complete.

**Prove it:** Load a rigged, animated glTF model (ideally Draco-compressed with KTX2 textures), play and crossfade between two animation clips through an AnimationMixer driven by delta time, and traverse the loaded hierarchy to locate and recolor or swap a specific sub-mesh's material by name. Explain the difference between a SkinnedMesh driven by bones and a static mesh driven by morph targets, and when you'd reach for each.

---

## Level 7 — Raycasting and Interaction

**Capability:** Cast a ray from the camera through the pointer's NDC position to implement hover and click-select, then keep picking cheap on large scenes with layers and bounding-volume proxies.

**Concept cluster:** The Raycaster, converting pointer events to NDC, ray-vs-mesh intersection, picking the nearest hit, hover/click/drag interaction, intersection data (point, face, uv, distance), the cost of raycasting high-poly meshes, bounding-volume/layer mitigation.

### Teaching

Picture shining a laser pointer at a wall in a dark room — wherever it hits first is your selection. Your eye is the camera, the laser leaves from wherever your finger points on a glass panel (the screen), and it travels straight through the scene until striking something. `THREE.Raycaster` does exactly this: give it an origin (from the camera) and a direction (from mouse position), and it returns every mesh the ray passes through, nearest first.

The trick is that DOM pointer coordinates are pixels from the top-left, but the ray needs **NDC** (Normalized Device Coordinates): center `(0,0)`, top-right `(1,1)`, bottom-left `(-1,-1)`. The conversion — `ndcX = (pixelX/width)*2-1`, `ndcY = -(pixelY/height)*2+1` (Y is flipped: DOM grows down, NDC grows up) — is a two-line arithmetic step that trips up almost everyone the first time. Handed a `Vector2` NDC position via `raycaster.setFromCamera(ndc, camera)`, Three.js unprojects it through the camera's inverse projection matrix to find a near-plane world point, subtracts the camera position to get the ray direction, and normalizes. For a `PerspectiveCamera` rays fan out from a single origin (that's what perspective looks like from the inside); for `OrthographicCamera` all rays are parallel.

`raycaster.intersectObjects(objects, recursive)` tests each candidate mesh with a cheap-to-expensive cascade: **bounding sphere** check first (miss → skip entirely, no triangle math), then **bounding box (AABB)**, and only then **triangle-level** intersection against every face. Results are `Intersection` objects — `object`, `distance`, `point` (exact hit in world space), `face` (vertex indices + normal), `faceIndex`, `uv`, and `instanceId` for InstancedMesh — sorted nearest-first.

Because `pointermove` can fire far more often than `requestAnimationFrame` (potentially hundreds of times per second on a fast mouse), the standard pattern is: store the NDC position in the `pointermove` handler and do nothing else; re-cast once per frame inside the animation loop. This guarantees you never raycast more than once per rendered frame regardless of event frequency. **Hover** tracks a "currently hovered" reference and diffs it each frame; **click** casts once at the instant of `pointerdown`/`click`. **Drag** needs a hit *point* tracked across frames, not just an object: on `pointerdown`, cast against meshes to find the hit point and set up a reference `THREE.Plane`; on `pointermove`, cast against that *plane* instead of the meshes (`Plane.intersectRay()` is pure arithmetic, essentially free) to find the new world position, then move the object by the delta.

For expensive scenes, `raycaster.layers` filters candidates by bitmask before any geometry test runs at all — `layers.set(n)` replaces the active layer (clears others), `layers.enable(n)` adds without clearing; the raycaster's layer mask and the camera's rendering layer mask are independent bitmasks that are easy to confuse. Maintaining a dedicated `pickableObjects` array (rather than raycasting `scene.children`) is arguably the single most important optimization — it excludes terrain, skyboxes, particle systems, and helpers from ever being geometry-tested. For a genuinely high-poly mesh, add an invisible, low-poly **proxy mesh** at the same position and raycast against that instead, highlighting the real mesh on hit.

### Pitfalls worth internalizing
Raycasting inside the raw `pointermove` handler instead of once per frame causes CPU spikes correlated with mouse movement. Forgetting the negative sign in the Y NDC conversion registers hits in the wrong place. Using `scene.children` as the candidate list hits lights/helpers/floors unexpectedly and wastes cycles on huge geometry. Sharing one material object across meshes and mutating its color affects every mesh using it — clone per-mesh or swap between separate material instances instead. Passing `recursive: true` when pickable objects are flat meshes without relevant children tests unnecessary subtrees. Computing NDC relative to the window instead of `canvas.getBoundingClientRect()` breaks when the canvas is inset on the page. A layer mismatch between mesh and raycaster (or mesh and camera) silently produces zero hits.

**Prove it:** Implement hover-highlight and click-select by casting a ray from the camera through the pointer's NDC position, resolving the nearest intersection, and reacting to it. Then make picking efficient — restrict candidates via layers or bounding-sphere proxies rather than testing every triangle in the scene on every pointer-move — and measure the cost difference with `renderer.info`.

---

## Level 8 — Performance: Draw Calls, Instancing, Culling, LOD

**Capability:** Read `renderer.info` to diagnose whether a scene is draw-call bound, vertex bound, or fill-rate bound, then apply the matching fix: InstancedMesh, geometry merging, frustum culling, or LOD.

**Concept cluster:** What a draw call costs, geometry merging vs InstancedMesh, frustum culling, Level of Detail, overdraw and fill-rate, texture/VRAM budgets, reading `renderer.info` alongside a profiler.

### Teaching

Picture a chef cooking 500 identical omelettes: crack-cook-plate-return-repeat 500 times (Option A), versus crack all eggs into one bowl and cook one giant batch (Option B). Option B wins not because cooking is faster but because the *overhead per trip* — walking, waiting, plating setup — dominated. A **draw call** is that trip: every time the CPU tells the GPU "draw this mesh with this material at this position," it pays a largely fixed setup cost (bind vertex buffers, activate the shader program — switching programs is especially expensive — upload uniforms, issue the draw command) regardless of whether the mesh has 12 triangles or 12,000. Ten thousand separate identical trees rendered one at a time means ten thousand trips, each paying the full tax. On a mid-range desktop at 60fps you have ~16ms per frame; WebGL's per-call driver overhead alone can consume a meaningful fraction of a millisecond, so draw-call counts in the thousands can eat the entire budget before a single pixel is painted. There is no universally fixed "safe" number — it depends on driver/platform — but aiming for low hundreds is a reasonable target to verify against real hardware.

`renderer.info.render` exposes live counters: `calls` (draw calls this frame — the primary diagnostic), `triangles` (high values, e.g. >1-2M on mobile or >10-20M on mid desktop, suggest a vertex/geometry bottleneck instead), and `renderer.info.programs.length` (compiled shader variants — program switches are the most expensive state change). `renderer.info.memory.geometries`/`.textures` track GPU allocations, useful for leak detection (Level 10). **Always measure before optimizing** — instancing a scene that already has 50 draw calls while the real bottleneck is a 10,000-triangle model loaded 20 times wastes effort on the wrong lever.

**InstancedMesh** takes one `BufferGeometry` and one `Material` and renders N copies in a single draw call, storing each instance's transform in a per-instance GPU attribute (`instanceMatrix`) that the vertex shader reads. `mesh.setMatrixAt(i, matrix)` sets a transform; you must set `mesh.instanceMatrix.needsUpdate = true` afterward or Three.js won't re-upload the buffer (a very common "instances don't move" bug). All instances share geometry *and* material — different visual variants need `instanceColor`, a custom per-instance attribute, or separate InstancedMesh groups. **Geometry merging** (`BufferGeometryUtils.mergeGeometries()`) combines multiple different static geometries sharing one material into a single draw call — you lose the ability to individually cull or transform pieces, so reserve it for genuinely static scenery; and a merged mesh's bounding sphere covers the union of everything in it, so frustum culling can't reject the merged object even when only a fraction is visible — the fix is spatial tiling (splitting into chunks, each with its own modest bounding volume).

**Frustum culling** happens automatically per-`Mesh` when `frustumCulled = true` (default): Three.js checks the bounding sphere against the camera frustum before each draw call and skips objects entirely outside it — free performance, but it depends on bounding volumes being accurate, so runtime-deformed geometry needs `geometry.computeBoundingSphere()` recomputed. `InstancedMesh` culling is coarse — the entire instance collection is checked as one unit; if even one instance is visible, all are submitted, which becomes a problem for instances spread across a huge map (fix: spatial tiles, or manually zero out an instance's scale to functionally hide it).

**LOD** (`THREE.LOD`) holds multiple mesh variants at registered distance thresholds and swaps automatically (Three.js calls `lod.update(camera)` during render). It saves triangles/vertex-shader work, not draw calls — each LOD level is still one draw call — making it the right tool once draw-call count is already under control but triangle budgets remain the bottleneck. Combining LOD with instancing has no built-in helper; the common pattern is maintaining multiple InstancedMesh objects (one per tier) and sorting instances into tiers by distance each frame.

**Overdraw/fill-rate**: if many transparent or overlapping layers draw over the same pixel, the fragment shader runs multiple times per pixel — a bottleneck especially on mobile GPUs even when draw calls and triangle counts look fine. Diagnose with an additive-blending debug material (bright spots = many stacked layers); mitigate with front-to-back opaque sorting (Three.js does this automatically) and fewer large transparent overlays. **VRAM budgets**: an uncompressed 4096×4096 RGBA texture is 64MB; ten of those exceed many mobile GPU budgets. Compressed formats (KTX2/Basis, Level 6) cut this 4-8x; mipmaps additionally help both VRAM cache behavior and visual quality at distance.

### Pitfalls worth internalizing
Optimizing before measuring — applying instancing where draw calls were never the bottleneck. Forgetting `instanceMatrix.needsUpdate = true` after `setMatrixAt()`. Trying to vary a uniform per-instance on a shared material (uniforms are per-draw-call, not per-instance — encode variation as an attribute instead). Believing draw-call reduction improved shadow cost too — check whether the shadow pass is still issuing per-mesh calls separately from the main pass (`renderer.info.render.calls` sums *all* passes including shadows, so toggle `renderer.shadowMap.enabled` off temporarily to isolate). LOD thresholds placed too close causing visible "popping." Merged static geometry that can never be culled because its combined bounding volume spans the whole scene. Updating every instance's matrix every frame even when most aren't moving — track dirty instances instead.

**Prove it:** Take a scene rendering thousands of repeated objects naively and cut its draw calls dramatically with InstancedMesh (or merged geometry), add LOD swaps for distant objects, and verify the win by reading `renderer.info` (draw calls, triangle count, shader programs) and frame timing before and after. Articulate whether the remaining bottleneck is CPU draw-call submission, vertex throughput, or fragment fill-rate.

---

## Level 9 — Post-Processing and Custom GLSL Shaders

**Capability:** Build a multi-pass EffectComposer chain, author a custom ShaderMaterial with animated uniforms, and inject GLSL into a built-in material via `onBeforeCompile`.

**Concept cluster:** EffectComposer and the render-pass pipeline, render targets and offscreen buffers, common passes (bloom, SSAO, FXAA/SMAA, tone-mapping), the vertex/fragment shader stages, ShaderMaterial/RawShaderMaterial, uniforms/attributes/varyings, GLSL fundamentals, `onBeforeCompile`.

### Teaching

A film shoots raw footage, then passes it through color grading, then a lens-flare layer, then compression for streaming — each step reads the previous output and writes a new one; nobody re-touches the original actors. Three.js post-processing works identically: instead of drawing straight to the screen, you draw to an off-screen **render target** (a GPU texture), then run a sequence of **passes**, each reading that texture, applying a shader, and writing to the next target. The last pass writes to the actual canvas. **EffectComposer** manages this chain and its ping-pong render targets.

Every draw call runs two mandatory GPU programs. The **vertex shader** runs once per vertex, transforming object-space position into clip space (`gl_Position`) and optionally computing values that vary smoothly across the surface — UVs, transformed normals — passed to the fragment stage as **varyings** (the GPU interpolates them automatically via barycentric weights, which is why gradients look smooth with zero fragment-shader code). The **fragment shader** runs once per rasterized pixel, reading interpolated varyings plus **uniforms** (CPU-to-GPU constants, identical for every vertex/fragment in one draw call — matrices, colors, textures, time values) and must output a final `vec4` color. Data flows one direction only: CPU uploads uniforms → vertex shader reads attributes and writes varyings → fragment shader reads varyings and uniforms and writes color.

A `WebGLRenderTarget` is a GPU texture the renderer can write into instead of the canvas (`renderer.setRenderTarget(rt)`); its output texture can then be sampled by a full-screen-quad material — exactly what every post-processing pass does under the hood. Render targets cost real GPU memory (width × height × bytes-per-channel × channels); a five-pass chain at 1080p in RGBA16F can be tens of megabytes permanently allocated — this is the per-pass cost you reason about at this tier.

`EffectComposer` exposes `addPass(pass)`, `render(deltaTime)`, and `setSize(w,h)` (must be called on resize alongside `renderer.setSize`). Each pass receives the previous pass's output automatically in a `tDiffuse` uniform. **RenderPass** (always first) renders the scene/camera into the first target. **UnrealBloomPass** extracts bright regions above a luminance threshold, blurs them across a multi-resolution pyramid, and additively composites back — internally several sub-passes, so costlier than it looks; set the threshold too low and everything glows, not just intentionally-bright objects. **SMAAPass**/**FXAAPass** do screen-space antialiasing — SMAA (edge detection + two sub-passes) generally beats FXAA (single-pass approximation) at comparable cost, and both are cheaper than MSAA since they operate on pixels rather than geometry. **ShaderPass** is a generic wrapper taking any `{vertexShader, fragmentShader, uniforms}` object as a full-screen-quad effect — how you insert custom effects into the chain. **OutputPass**, added last, applies tone-mapping and sRGB encoding — required when using EffectComposer because the renderer's own final-output conversion is bypassed; skip it and colors look washed out or doubly-converted.

`ShaderMaterial` gives custom GLSL while Three.js still injects standard boilerplate (`projectionMatrix`, `modelViewMatrix`, `position`, `normal`, `uv`) — the right default for application shaders. `RawShaderMaterial` injects nothing; you declare everything yourself, useful for total control or porting GLSL from elsewhere but far more verbose. Uniforms are declared as `{ uTime: { value: 0.0 } }`; Three.js infers GLSL type from the JS type (`number`→`float`, `Color`→`vec3`, `Texture`→`sampler2D`, `Vector2`→`vec2`). To animate, mutate `.value` every frame — never reassign the uniform object itself, since the GPU binding holds a reference to the original object and a reassignment orphans it, silently freezing the visible value.

`onBeforeCompile` is the escape hatch for adding a small custom behavior to a built-in material — a displacement wave, an outline, a dissolve edge — without rewriting the whole material. It fires once, just before compilation, handing you `shader.vertexShader`/`fragmentShader`/`uniforms` strings to patch via `String.replace()` at known injection points like `#include <begin_vertex>`. Because this is string surgery, a mismatched or renamed `#include` token means `.replace()` silently does nothing (no error) — pin your Three.js version when relying on this pattern, and log the actual compiled source if a patch seems to have no effect.

### Pitfalls worth internalizing
Forgetting `OutputPass` (or double-applying tone mapping) washes out colors when using EffectComposer. Bloom threshold too low makes everything glow. Mixing up `ShaderMaterial`'s auto-injected uniforms with `RawShaderMaterial`'s expectation that you declare everything yourself. `onBeforeCompile` patches failing silently because the target `#include` token doesn't exist in the current Three.js version. Reassigning a uniform object instead of mutating `.value` freezes animation. Forgetting `composer.setSize()` on resize (only calling `renderer.setSize()`) leaves internal render targets at the wrong resolution. Long pass chains hit a fill-rate/bandwidth cliff — combine order-independent effects into one ShaderPass, and consider half-resolution targets for expensive passes like bloom. Passing a plain JS number where a `vec2`/`vec3` uniform is expected causes a GL type-mismatch error — use the matching `THREE.Vector2`/`Vector3`/`Color`.

**Prove it:** Build a multi-pass post-processing chain with EffectComposer (base render + selective bloom + antialiasing pass) and author a custom ShaderMaterial in GLSL with animated uniforms. Then inject custom GLSL into a built-in material via `onBeforeCompile` — modifying vertex positions or fragment color without duplicating the entire material source. Explain the per-pass render-target memory cost and the vertex-then-fragment data flow.

---

## Level 10 — Memory, Disposal, and Scene Architecture

**Capability:** Architect a long-running app that mounts/unmounts scenes without leaking VRAM, prove the absence of a leak empirically, and make informed framework/architecture tradeoffs.

**Concept cluster:** GPU resource lifecycle (geometries/materials/textures/render targets aren't garbage-collected), explicit `dispose()` and leak patterns, resource caching and reuse, WebGL context loss handling, asset streaming, the raw-Three.js vs react-three-fiber vs engine tradeoff.

### Teaching

Think of the GPU as a rented storage unit: every `new THREE.BoxGeometry()` or `new THREE.MeshStandardMaterial()` loads boxes into it. JavaScript's garbage collector cleans up the JS-land *wrapper* object in your heap, but the actual VRAM data is a raw allocation on the far side of the WebGL context, entirely outside GC's jurisdiction. The only way to empty it is to carry the boxes out yourself by calling `.dispose()`. A single-page app that mounts a scene, unmounts it, and mounts a new one without disposing isn't doing one storage lease — it's opening a new lease every time while never closing the old ones, and it crashes fifteen scene-switches later with an out-of-memory error or a forced WebGL context loss.

Four GPU resource types exist: **buffer objects** (typed-array geometry attribute data, one GPU buffer per `BufferAttribute`), **texture objects** (images, render targets, cubemaps — typically the single largest VRAM consumer; a 4096×4096 RGBA texture is 64MB before mipmaps, +~1/3 more with the full mip pyramid), **program objects** (compiled shaders, one per unique material variant, cached and reused across materials sharing a variant), and **framebuffer objects** (`WebGLRenderTarget`, holding at least one texture attachment plus optionally depth/stencil). `geometry.dispose()` deletes every attribute buffer; `material.dispose()` deletes the compiled shader program *if* no other material still uses that variant; `texture.dispose()` deletes the GPU texture; `renderTarget.dispose()` deletes the framebuffer and its attachments (including its own `.texture` — do not also dispose that texture separately, that's a double-free). None of this happens automatically on GC.

`renderer.info.memory.geometries` and `.textures` are the leak detector you already have: mount and unmount a scene ten times and if `.textures` after cycle 10 is ten times what it was after cycle 1, you have a texture leak — the simplest, most reliable test available. The single most common surprise in the dispose contract: **materials do not dispose their textures.** This is intentional — the same texture can be shared across many materials, so Three.js leaves that ownership decision to you; you must explicitly walk each material's texture slots and dispose them (or use a reference-counted texture cache when textures are genuinely shared, disposing only when the refcount hits zero).

**Context loss**: the browser can reclaim the WebGL context at any time (mobile backgrounding on low memory is the common case), invalidating all GPU resources instantly. Three.js fires `webglcontextlost` on the renderer's DOM element — listen for it, call `e.preventDefault()`, and stop the render loop (`renderer.setAnimationLoop(null)`); on `webglcontextrestored`, the simplest correct strategy is treating it as a full remount, rebuilding the scene from already-loaded JS-side asset data. Failing to handle this means an Android device reclaiming context silently breaks your app with per-frame WebGL errors.

**Memory budget arithmetic**: a rough starting rule is roughly half the GPU budget for textures, a quarter for geometry, a quarter headroom — verify against your actual target device distribution (mobile GPUs might share 1-4GB with system RAM; desktop GPUs commonly have 4-16GB dedicated). Compressed texture formats (KTX2/Basis, from Level 6) cutting VRAM 4-8x is almost always the single highest-leverage budget intervention available. A five-pass post-processing chain (Level 9) at 1080p RGBA16F can permanently hold ~80MB in render targets.

The staff-level tradeoff closing out the ladder: **raw Three.js** gives maximum control and zero abstraction overhead — right when the Three.js layer *is* the whole app, or fine-grained render-loop/multi-pass control is required, or the team is Three.js-specialist. **react-three-fiber** wraps Three.js in a React reconciler, declaring the scene graph as JSX; critically, it calls `dispose()` automatically when a component unmounts, eliminating a large class of disposal bugs — right when the 3D scene is embedded inside a React app and the team is React-native, at the cost of reconciler overhead and needing escape hatches (`useFrame`, refs) for imperative per-frame patterns like custom shader uniforms. **Game engines** (Babylon.js, PlayCanvas, Godot web export) bundle a scene editor, physics, audio, and animation graph — right when the app is genuinely game-like (complex physics, many entities, runtime scripting) or the team doesn't want to hand-assemble the toolchain, at the cost of opacity and bundle size. The deciding question: is Three.js the rendering *layer* inside a larger app, or is it the entire app?

A staff engineer documents this reasoning as an **Architecture Decision Record**: context, the GPU budget decision (with a basis of estimate per category), the asset pipeline decision (authoring format, compression targets, streaming strategy, CDN/caching), and the framework decision (with the counter-argument considered, not just the choice made) — the discipline of writing that down is itself a staff-level skill, distinct from but as important as the technical content.

### Pitfalls worth internalizing
Disposing a material without disposing its textures leaves the texture resident in VRAM. Disposing a texture shared across multiple materials breaks the other materials (black quad or GPU error) — needs reference counting. Double-disposing a render target's texture (it's already freed by `renderTarget.dispose()`). Disposing while the render loop is still running is undefined behavior — always `renderer.setAnimationLoop(null)` first. Assuming `GLTFLoader`'s loaded scene disposes cleanly by nulling the reference — you must traverse it explicitly and dispose every mesh's geometry, material, and each material's texture slots, since nothing does this for you. Watching `performance.memory` (JS heap) instead of `renderer.info.memory` (GPU VRAM) — these are unrelated; a GPU leak can grow steadily while the JS heap looks perfectly healthy. Believing `scene.remove(mesh); mesh = null` frees GPU memory — it only allows the JS wrapper to be GC'd; the GPU buffers persist until `dispose()` is called explicitly. Not handling `webglcontextlost` at all, even with a bare "reload the page" fallback.

**Prove it:** Architect a long-running app that mounts and unmounts scenes repeatedly without leaking VRAM: build a disposal discipline that explicitly frees every geometry, material, texture, and render target on teardown, and prove the absence of a leak by watching `renderer.info` stabilize across many mount/unmount cycles. Accompany this with a one-page ADR covering GPU budget constraints, asset pipeline choices, and the framework tradeoff — explaining the conditions under which raw Three.js, react-three-fiber, or a higher-level engine is the right call.

---

## Glossary

**AmbientLight** — Illuminates every object equally from all directions, no shadows; simulates bounced fill light. Use sparingly — too much flattens the sense of form.

**AnimationAction** — A controller from `AnimationMixer.clipAction(clip)` for playing/pausing/looping/crossfading one `AnimationClip` on a specific object.

**AnimationClip** — A reusable, named package of keyframe tracks describing how properties change over time; usually loaded from glTF.

**AnimationMixer** — The runtime engine that plays clips on a root object; call `mixer.update(deltaTime)` every frame.

**anisotropy** — Texture-filtering setting that sharpens textures viewed at oblique angles.

**AssetManager / LoadingManager** — Coordinator passed to loaders that fires progress/load/error callbacks across many simultaneous asset fetches.

**bloom** — Post-processing effect making bright areas bleed light into surrounding pixels, driven by a luminance threshold and blur strength.

**BufferAttribute** — A typed array plus metadata (item size, count) storing one per-vertex data channel; lives on a `BufferGeometry`, uploaded as a VBO.

**BufferGeometry** — The fundamental geometry container, holding one or more `BufferAttribute`s.

**camera near / far** — Distances defining the view frustum's clip boundaries; keeping the ratio tight preserves depth-buffer precision.

**canvas** — The `<canvas>` element `WebGLRenderer` draws into (`renderer.domElement`).

**castShadow / receiveShadow** — Per-object flags controlling shadow participation; both flags plus `light.castShadow` must all be set.

**clock (THREE.Clock)** — Wraps `performance.now()`, provides `.getDelta()` and `.getElapsedTime()` for delta-time animation.

**color space (sRGB vs linear)** — Human-authored images are sRGB (gamma-corrected); lighting math happens in linear space; Three.js converts via `texture.colorSpace`.

**CubeCamera / CubeRenderTarget** — Renders a scene into all six cube faces in one pass, producing a real-time environment map for dynamic reflections.

**delta time** — Elapsed seconds since the last frame; multiplying motion by it makes animation frame-rate independent.

**DirectionalLight** — Parallel-ray light simulating a distant source (the sun); uses an orthographic shadow camera.

**dispose()** — Releases GPU memory for geometries/materials/textures/render targets; not automatic, not GC-triggered.

**draw call** — A single GPU render command for one mesh+material; reducing draw-call count (instancing, merging, atlasing) is a primary performance lever.

**Draco compression** — Google's mesh geometry compression achieving 5-10x size reduction, decoded via `DRACOLoader`.

**EffectComposer** — Chains multiple post-processing `Pass` objects, ping-ponging render targets; replaces `renderer.render()` with `composer.render()`.

**environment map (IBL)** — A 360° HDR image used as an omnidirectional light source, set via `scene.environment`.

**envMapIntensity** — Multiplier scaling an environment map's contribution to reflections/ambient lighting.

**fragment shader** — GLSL program run once per pixel, outputting final color from interpolated varyings and uniforms.

**frustum** — The pyramid-shaped visible volume bounded by near/far/fov/aspect.

**frustum culling** — Skipping draw calls for objects whose bounds lie entirely outside the camera frustum.

**FXAA / SMAA** — Screen-space antialiasing passes; FXAA is cheaper/simpler, SMAA is higher quality.

**geometry merging** — Combining multiple `BufferGeometry` instances into one via `mergeGeometries()` for a single draw call; loses individual culling/transform.

**glTF / GLTFLoader** — The open standard runtime 3D delivery format; `GLTFLoader` returns `.scene`, `.animations`, `.cameras`, `.asset`.

**GLSL** — The C-like shading language for vertex/fragment programs.

**Group** — An `Object3D` subclass with no geometry, used purely as a transform container.

**HemisphereLight** — Two-color sky/ground ambient light; cheap, shadow-free, more natural than flat ambient.

**IBL** — See environment map.

**indexed geometry / InstancedMesh** — Geometry sharing vertices via an index buffer; `InstancedMesh` renders many copies of one geometry+material in a single draw call via per-instance transform data.

**KTX2 / Basis texture** — GPU-compressed texture container, transcoded at load time to the device's native format.

**Layer** — A bitmask (`object.layers.set(n)`) controlling which cameras render and which raycasters test an object.

**Level of Detail (LOD)** — Swaps a lower-poly mesh at distance thresholds; `THREE.LOD` handles it automatically.

**material side** — `FrontSide`/`BackSide`/`DoubleSide`; `DoubleSide` roughly doubles fragment work.

**MeshBasicMaterial / MeshStandardMaterial / MeshPhysicalMaterial** — Unlit flat material; primary PBR metalness/roughness material; extended PBR adding clearcoat/sheen/transmission/iridescence.

**mipmap** — Precomputed halved-copy texture pyramid preventing aliasing at distance.

**morph targets** — Per-vertex position/normal offsets blended at runtime to deform a mesh without a skeleton.

**normal map** — Tangent-space surface-direction texture faking fine detail; must stay linear color space.

**normalized device coordinates (NDC)** — Post-projection coordinate range [-1,1]; `Raycaster.setFromCamera()` takes NDC input.

**Object3D** — Base class for nearly everything in a scene; carries position/rotation/quaternion/scale/matrixWorld/children/parent.

**onBeforeCompile** — Hook receiving pre-compile shader source strings to inject custom GLSL into built-in materials.

**OrbitControls** — Mouse/touch camera-control helper; requires `controls.update()` each frame if damping is enabled.

**OrthographicCamera** — Projects without perspective foreshortening; parallel lines stay parallel.

**overdraw / fill-rate** — Repeated fragment shading of the same pixel from stacked geometry; fill-rate is the GPU's pixel-shading capacity.

**PBR metalness/roughness** — The physically-based workflow `MeshStandardMaterial` implements.

**PerspectiveCamera** — Projects with perspective foreshortening; `(fov, aspect, near, far)`.

**peter-panning** — Shadow-detachment artifact from an over-large `shadow.bias`.

**PointLight** — Radiates in all directions from a point; expensive cube-map shadows (six passes).

**post-processing** — Full-screen shader passes over a rendered image, via `EffectComposer`.

**RawShaderMaterial** — Zero-injection custom GLSL material; you declare everything.

**Raycaster** — Casts a ray and returns sorted intersections against a candidate object list.

**react-three-fiber (R3F)** — React renderer for Three.js; auto-disposes objects on component unmount.

**render pass / render target (WebGLRenderTarget)** — One step in an EffectComposer chain; an off-screen framebuffer texture.

**requestAnimationFrame** — Browser API scheduling a callback before the next paint, the basis of the render loop.

**Scene** — The root container for meshes, lights, cameras, helpers, fog.

**shadow bias / shadow map / shadow acne** — Depth offset preventing self-shadowing; the depth texture rendered from a light's POV; the self-shadowing stipple artifact from floating-point precision mismatch.

**ShaderMaterial** — Custom-GLSL material that still receives Three.js's injected matrix uniforms and includes.

**Skeleton / SkinnedMesh** — A `Bone` hierarchy with bind-pose inverse matrices; a mesh deformed by that skeleton via per-vertex bone weights.

**SpotLight** — Cone-shaped light with angle/penumbra/decay; perspective shadow camera.

**SSAO** — Screen-space ambient occlusion darkening creases based on nearby depth values.

**Texture / TextureLoader** — Wraps an image for GPU sampling (filtering, wrapping, color space); async loader returning a texture immediately, populated on arrival.

**tone mapping** — Compressing HDR linear range into displayable 0-1, e.g. `ACESFilmicToneMapping`.

**uniform / varying** — A per-draw-call GPU constant set from JS; a vertex-shader output interpolated across a triangle before the fragment shader reads it.

**UV coordinates** — Per-vertex 2D texture-mapping coordinates.

**vertex normals / vertex shader** — Per-vertex surface-direction vectors used in lighting; the GPU program transforming vertex position into clip space per vertex.

**VRAM budget** — Finite GPU memory for textures/geometry/render targets/programs; profiled via `renderer.info`.

**WebGLRenderer / renderer.info** — The main Three.js renderer translating scene graph into WebGL draw calls; its live diagnostic object reporting draw calls, triangles, and memory usage.

**WebGL context loss** — Browser-initiated reclamation of the GPU context; must be listened for and recovered from explicitly, Three.js does not do this automatically.
