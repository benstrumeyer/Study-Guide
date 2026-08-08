Three Js. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/three-js/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/three-js/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/three-js/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/three-js/high-level-lesson.md)
5. [Scene Camera Renderer First Frame](https://github.com/benstrumeyer/Study-Guide/blob/main/three-js/lessons/L01-scene-camera-renderer-first-frame.md)
6. [Scene Graph Transforms Render Loop](https://github.com/benstrumeyer/Study-Guide/blob/main/three-js/lessons/L02-scene-graph-transforms-render-loop.md)
7. [Geometry And Material Basics](https://github.com/benstrumeyer/Study-Guide/blob/main/three-js/lessons/L03-geometry-and-material-basics.md)
8. [Lighting And The Shadow Model](https://github.com/benstrumeyer/Study-Guide/blob/main/three-js/lessons/L04-lighting-and-the-shadow-model.md)
9. [Textures And Pbr Materials](https://github.com/benstrumeyer/Study-Guide/blob/main/three-js/lessons/L05-textures-and-pbr-materials.md)
10. [Loading Gltf And Skeletal Animation](https://github.com/benstrumeyer/Study-Guide/blob/main/three-js/lessons/L06-loading-gltf-and-skeletal-animation.md)
11. [Raycasting And Interaction](https://github.com/benstrumeyer/Study-Guide/blob/main/three-js/lessons/L07-raycasting-and-interaction.md)
12. [Performance Draw Calls Instancing Culling Lod](https://github.com/benstrumeyer/Study-Guide/blob/main/three-js/lessons/L08-performance-draw-calls-instancing-culling-lod.md)
13. [Post Processing And Custom Shaders](https://github.com/benstrumeyer/Study-Guide/blob/main/three-js/lessons/L09-post-processing-and-custom-shaders.md)
14. [Memory Disposal And Scene Architecture](https://github.com/benstrumeyer/Study-Guide/blob/main/three-js/lessons/L10-memory-disposal-and-scene-architecture.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/three-js/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/three-js/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/three-js/dictionary.md)


Part 1. Index.

Three.js, 3D on the Web.
From "I rendered a spinning cube" to "I architect performant 3D scenes and know the GPU budget."

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: scene camera renderer first frame
L02: scene graph transforms render loop
L03: geometry and material basics
L04: lighting and the shadow model
L05: textures and pbr materials
L06: loading gltf and skeletal animation
L07: raycasting and interaction
L08: performance draw calls instancing culling lod
L09: post processing and custom shaders
L10: memory disposal and scene architecture


Part 2. Rubric.

Three.js, 3D on the Web: Self Assessment Rubric (1, 10).

Three.js has a deceptively gentle on ramp and a very deep floor. The first two levels get you pixels on screen; by level five you are reasoning about the GPU pipeline; by level ten you are making architectural decisions that determine whether a product survives production. Use this rubric honestly, most working developers who "know Three.js" sit somewhere between 4 and 6. Verify any version specific details (API names, default values, extension support) against the current Three.js docs and migration guide before shipping.

How to use this rubric: Pick the highest level where every bullet in the description feels genuinely solid, not just recognizable. If level 6 feels comfortable but level 7 has gaps, call yourself a 6. Gaps at your claimed level will surface in debugging and performance work, better to know now.
Note: Three.js evolves quickly. API names, default values, and extension support change across minor versions. Always cross reference against the official Three.js docs and the migration guide for your target version before shipping.


Part 3. Concepts.

Three.js, 3D on the Web: CONCEPTS Ladder.

Three.js is a JavaScript library that wraps the raw WebGL API into a workable scene graph, giving you cameras, lights, materials, loaders, and a post processing pipeline without having to hand write GLSL for every triangle. The ten rungs below trace the path from "I can put a box on screen" to "I can architect a production grade 3D application that doesn't leak VRAM." Each rung names the concept cluster and a concrete handle, the thing you can actually build or explain to prove you own that rung before climbing.

Rung 1, Beginner The Holy Trinity: Scene, Camera, Renderer.

Cluster: WebGLRenderer, Scene, PerspectiveCamera, the canvas element, NDC vs world space, the single frame render call, sizing to the viewport and handling devicePixelRatio.

Handle: Render one static, correctly sized, non distorted mesh. Instantiate a WebGLRenderer attached to a canvas, build a Scene, position a PerspectiveCamera so the object is visible, set the aspect ratio and pixel ratio, and call exactly once. Prove you understand why nothing appears if the camera sits inside the object or the aspect ratio is wrong, and why skipping setPixelRatio produces blurry output on high DPI screens.

Rung 2, Beginner The Scene Graph and the Render Loop.

Cluster: Object3D hierarchy, parent/child transforms, position/rotation/quaternion/scale, local vs world matrices, Group, the right handed coordinate system, requestAnimationFrame and a delta time driven loop, OrbitControls for inspection.

Handle: Build a small hierarchy (e.g. a parented sun/planet/moon or an articulated arm) and animate it with a requestAnimationFrame loop that advances by delta time, not frame count, so motion is frame rate independent. Add OrbitControls to orbit the scene and confirm that child transforms compose correctly from their parents: rotating the parent should carry children along, but the child's local position should stay constant in its own frame.

Rung 3, Novice Geometry and Material Basics.

Cluster: BufferGeometry, position/normal/uv attributes, indexed vs non indexed geometry, built in primitive geometries, MeshBasicMaterial vs MeshStandardMaterial, wireframe, vertex normals, double sided rendering, the relationship between a geometry, a material, and the Mesh that binds them.

Handle: Build a custom BufferGeometry from raw typed arrays (positions + indices + normals) for a simple shape, render it with both an unlit and a lit material, and explain why the unlit one looks flat and the lit one needs normals and a light source to show form. Inspect vertex count and attribute layout in the geometry's attributes map to understand what is actually sent to the GPU.

Rung 4, Novice Lighting and the Shadow Model.

Cluster: Ambient / Directional / Point / Spot / Hemisphere lights, light color and intensity, the shadow map pipeline (castShadow / receiveShadow, shadow camera frustum, map resolution, bias / shadow acne / peter panning), why real time shadows are expensive, and the limits of per pixel lighting without global illumination.

Handle: Light a scene with a directional light plus a fill light, enable shadow maps, and tune the shadow camera frustum and bias until shadows are crisp without acne or peter panning. Explain the cost of each shadow casting light (one depth map render pass per light), why the shadow camera must tightly bound the visible scene to preserve shadow map texel density, and what you lose by faking it with ambient light alone.

Rung 5, Intermediate Textures and Physically Based Rendering.

Cluster: Texture loading and the async TextureLoader, UV mapping, wrapping / repeat, filtering and mipmaps, anisotropy, color space (sRGB vs linear) and tone mapping, the PBR metalness/roughness workflow, normal / AO / emissive / displacement maps, environment maps and image based lighting (IBL) for realistic reflections.

Handle: Build a convincing PBR material stack, base color, normal, roughness, metalness, ambient occlusion, on a model, add an environment map for image based lighting, and get color management right: sRGB textures decoded into linear light correctly, the correct output color space set on the renderer, and an appropriate tone mapping operator applied so the result is neither washed out nor crushed. Verify in both a dark and bright scene.

Rung 6, Intermediate Loading glTF and Animating Rigged Models.

Cluster: Why glTF is the standard runtime 3D format, GLTFLoader, Draco and Meshopt compression, KTX2 / Basis texture compression, the AnimationMixer / AnimationClip / AnimationAction system, blending and crossfading clips, skinned meshes and skeletons, traversing and inspecting a loaded scene graph.

Handle: Load a rigged, animated glTF model (ideally Draco compressed with KTX2 textures), play and crossfade between two animation clips through an AnimationMixer driven by delta time, and traverse the loaded hierarchy to locate and recolor or swap a specific sub mesh's material by name. Explain the difference between a SkinnedMesh driven by bones and a static mesh driven by morph targets, and when you'd reach for each.

Rung 7, Advanced Raycasting and Interaction.

Cluster: The Raycaster, converting pointer events to normalized device coordinates (NDC), ray vs mesh intersection, picking the nearest hit, hover / click / drag interaction, intersection data (point, face, uv, distance), the cost of raycasting against high poly meshes, and bounding volume / layer strategies to keep picking cheap.

Handle: Implement hover highlight and click select on objects in a scene by casting a ray from the camera through the pointer's NDC position, resolving the nearest intersection, and reacting to it. Then make picking efficient: restrict the candidate set with Three.js layers or by raycasting against bounding sphere proxies rather than testing every triangle in the scene every pointer move event. Measure the cost difference with renderer.info.

Rung 8, Advanced Performance: Draw Calls, Instancing, Culling, LOD.

Cluster: What a draw call costs and why CPU side draw call count dominates many scenes, geometry merging vs InstancedMesh for repeated objects, frustum culling, Level of Detail (LOD), overdraw and fill rate limits, texture and VRAM budgets, and reading renderer.info alongside a browser profiler to find the actual bottleneck.

Handle: Take a scene that renders thousands of repeated objects naively and cut its draw calls dramatically with InstancedMesh (or merged geometry), add LOD swaps for distant objects, and verify the win by reading renderer.info (draw calls, triangle count, shader programs) and frame timing before and after. Articulate whether the remaining bottleneck is CPU draw call submission, vertex throughput, or fragment fill rate, because the fix differs in each case.

Rung 9, Expert Post Processing and Custom GLSL Shaders.

Cluster: EffectComposer and the render pass pipeline, render targets and offscreen buffers, common passes (bloom, SSAO, FXAA / SMAA, tone mapping pass), the GPU pipeline and vertex / fragment shader stages, ShaderMaterial and RawShaderMaterial, uniforms / attributes / varyings, GLSL fundamentals, and onBeforeCompile to patch built in materials without forking them.

Handle: Build a multi pass post processing chain with EffectComposer (e.g. base render + selective bloom + antialiasing pass) and also author a custom ShaderMaterial in GLSL with animated uniforms. Then go one step further by injecting custom GLSL into a built in material via onBeforeCompile, modifying vertex positions or fragment color without duplicating the entire material source. Explain the per pass render target memory cost and the vertex then fragment data flow that ties it all together.

Rung 10, Master Memory, Disposal, and Scene Architecture.

Cluster: GPU resource lifecycle (geometries, materials, textures, and render targets are not garbage collected by the JS runtime), explicit dispose and the leak patterns that crash long lived single page apps, resource caching and reuse, WebGL context loss handling, asset streaming and load budgets, and the staff level tradeoff between raw Three.js, react three fiber, and a purpose built engine.

Handle: Architect a long running app that mounts and unmounts scenes repeatedly without leaking VRAM: build a disposal discipline that explicitly frees every geometry, material, texture, and render target on teardown, and prove the absence of a leak by watching memory and renderer.info stabilize across many mount/unmount cycles. Accompany this with a one page architecture decision record covering GPU budget constraints, asset pipeline choices (format, compression, streaming strategy), and the framework tradeoff, explaining the conditions under which raw Three.js, react three fiber, or a higher level engine is the right call.


Part 4. High Level Lesson.

Three.js, 3D on the Web: The Complete Ladder.

Three.js wraps the raw WebGL API into a workable scene graph, giving you cameras, lights, materials, loaders, and a post processing pipeline without hand writing GLSL for every triangle. This lesson takes you from "I can put a box on screen" to "I can architect a production grade 3D application that doesn't leak VRAM" across ten levels. Each level builds directly on the ones before it: the render call from Level 1 never changes, you just feed it richer and richer scenes. By the end you will be able to set up a scene/camera/renderer correctly, build animated hierarchies, hand author geometry, light and shadow a scene, wire up full PBR materials with image based lighting, load and animate production glTF assets, make a scene interactive via raycasting, make a heavy scene fast via instancing/culling/LOD, write custom GLSL and post processing, and, at the top, own the entire GPU memory lifecycle and make staff level framework decisions.

How to use this lesson.

Read it top to bottom the first time, later levels assume you understand the vocabulary from earlier ones. After that, treat it as a reference: jump to a level, read its "Teaching" section, then use the "Prove it" line as a self check. Ask me to quiz you, go deeper on any concept, or explain a pitfall again, this file is meant to be talked through, not just read.

The 10 Level Map.

Level 1, The Holy Trinity: Scene, Camera, Renderer.

Capability: Set up a WebGLRenderer, attach its domElement to the page, size it to the viewport with correct devicePixelRatio, create a Scene and a PerspectiveCamera, and call to produce a single frame. Understand NDC vs. world space and that the camera defines the transform between them.

Concept cluster: WebGLRenderer, Scene, PerspectiveCamera, the canvas element, NDC vs world space, the single frame render call, sizing to the viewport and devicePixelRatio.

Teaching.

Every Three.js app rests on exactly three objects, and it helps to think of them as a film shoot: the Scene is the set, a container that holds meshes, lights, and helpers with no opinion about how they'll be viewed. The Camera is the camera on set, it has a position, an orientation, and a lens (field of view), and it defines what portion of 3D space becomes visible in a shot. The Renderer is the entire crew and processing pipeline: it takes the set and the shot setup and produces pixels on a. Critically, the renderer is stateless about your world, every call to re projects the whole scene from scratch. There's no persistent "movie," just repeated snapshots.

Before touching code you need the coordinate pipeline: World Space (where you place objects) becomes View Space (world re expressed relative to the camera, which sits at the origin) becomes Clip Space (after the projection matrix; a 4D homogeneous form) becomes NDC, Normalized Device Coordinates (after dividing by w, everything visible is squashed into the cube 1, 1 on all axes, this is resolution independent) becomes Screen Space (NDC mapped to actual canvas pixels). You rarely touch the middle steps directly, but bugs live in the gaps, especially the aspect ratio step between clip space and NDC.

takes four arguments. fov is the vertical lens angle in degrees (75° is a natural default; very high fov gives a fisheye look, very low gives a telephoto compression). aspect is canvas width/height, get this wrong (e.g. hardcode 1) and geometry stretches or squishes, because the NDC cube is always square but your canvas usually isn't. near and far define the view frustum, the truncated pyramid of visible space; keep the near/far ratio tight, since it affects Z buffer precision and fighting z fighting artifacts often comes down to this.

THREE.WebGLRenderer creates the WebGL context and issues the GPU draw calls. It creates its own (renderer.domElement) that you must append to the DOM yourself, nothing happens automatically. Two sizing calls are mandatory: sets the CSS pixel size, and tells it how many physical pixels to render per CSS pixel. Skipping the pixel ratio call produces blurry output on Retina/high DPI screens because the browser upscales a low res framebuffer. A Mesh combines a Geometry (shape, vertex positions, normals, UVs) and a Material (surface appearance). MeshBasicMaterial is the right choice for a first frame because it needs no lights, it renders flat color with zero lighting math.

Pitfalls worth internalizing.

The camera and mesh both default to position (0,0,0), if you don't move the camera back, you're inside the geometry and see nothing. The camera looks toward Z by default, so an object placed at positive Z behind the camera won't render either. Forgetting after changing fov/aspect/near/far leaves the cached projection matrix stale, the change silently does nothing. Forgetting to append renderer.domElement to the document means your code runs error free but nothing appears anywhere.

Prove it: Instantiate a WebGLRenderer attached to a canvas, build a Scene, position a PerspectiveCamera so the object is visible, set aspect ratio and pixel ratio correctly, and call exactly once to render one static, correctly sized, non distorted mesh.

Level 2, The Scene Graph and the Render Loop.

Capability: Build Object3D hierarchies with Group, understand local vs. world transforms, run a requestAnimationFrame loop driven by delta time (not frame count), and use OrbitControls.

Concept cluster: Object3D hierarchy, parent/child transforms, position/rotation/quaternion/scale, local vs. world matrices, Group, right handed coordinate system, requestAnimationFrame + delta time loop, OrbitControls.

Teaching.

Level 1 produced one frozen frame. The scene graph and render loop make it a living, navigable world. Think of a crib mobile: a central arm, shorter arms hanging from it, shapes hanging from those. Spin the central arm and everything moves with it; tilt one child arm and only its shapes move. Every object in Three.js, meshes, lights, cameras, groups, inherits from Object3D, a transform node carrying position (a Vector3, local to the parent), rotation (Euler angles, default order ), quaternion (kept automatically in sync with rotation, pick one representation per object and stick to it, since writing to both in the same frame means the second write wins), scale, and two matrices: matrix (local transform) and matrixWorld (accumulated from the scene root down). You almost never touch the matrices directly; Three.js recomputes them automatically each frame via matrixAutoUpdate.

Three.js uses a right handed, Y up coordinate system: +X right, +Y up, +Z toward the viewer. When Three.js computes a child's matrixWorld, it does, the child's local position is offset from wherever the parent ended up in the world. Rotate the parent and every descendant swings with it, exactly like the mobile. Group is a subclass of Object3D with no geometry of its own, purely a named container so you can move a collection of objects as a unit. A pivot (informal term) is a Group placed at a center of rotation: put the orbiting object at an offset from the pivot, then rotate the pivot itself to sweep the child in a circle. For a solar system: sunMesh spins in place; planetOrbitPivot (at the scene origin) holds planetMesh at an offset, rotating the pivot orbits the planet; moonOrbitPivot is parented to planetMesh itself (not the scene) so the moon's orbit center tracks wherever the planet currently is.

The render loop uses, a browser API that fires just before the next paint, synced to display refresh rate ( 60Hz, 120Hz, you don't control it). The callback receives a millisecond timestamp, the raw material for delta time animation. Multiplying all motion by delta guarantees frame rate independence, a fast GPU at 120fps and a throttled phone at 30fps both complete the same orbit in the same wall clock second. Clamp delta (e.g. ) to avoid objects teleporting after the tab is backgrounded and resumes with a huge elapsed time. OrbitControls (not in Three.js core, lives in ) attaches mouse/touch listeners and modifies the camera's position/lookAt each frame; you must call inside the loop for damping (enableDamping) to apply.

Pitfalls worth internalizing.

Driving animation by frame count instead of delta time makes speed depend on display refresh rate. Forgetting updateProjectionMatrix after a resize handler changes camera.aspect leaves the projection stale. Forgetting breaks damping/auto rotation. Parenting an orbit pivot to the scene instead of to the object it should follow decouples its motion from that object. Scaling a parent mesh also scales any child pivots attached to it, distorting their orbital radius unexpectedly.

Prove it: Build a parented sun/planet/moon hierarchy and animate it with a requestAnimationFrame loop that advances by delta time. Add OrbitControls to orbit the scene, and confirm child transforms compose correctly: rotating the parent carries children along while each child's local position stays constant in its own frame.

Level 3, Geometry and Material Basics.

Capability: Create and inspect BufferGeometry, understand position/normal/uv attributes, distinguish indexed from non indexed geometry, and choose between MeshBasicMaterial and MeshStandardMaterial.

Concept cluster: BufferGeometry, position/normal/uv attributes, indexed vs. non indexed geometry, built in primitives, MeshBasicMaterial vs. MeshStandardMaterial, wireframe, vertex normals, double sided rendering, the geometry/material/Mesh relationship.

Teaching.

This level opens the mesh black box. Think of a mesh as a hand puppet: the geometry is the wire armature, pure numbers describing where corners sit and how they connect into triangles. The material is the fabric, color, shininess, texture. The Mesh is pulling fabric over the armature so they travel together. The GPU can only draw triangles; your job is describing those triangles in a flat array of numbers called a buffer.

A BufferGeometry holds a dictionary of attributes, each a THREE.BufferAttribute wrapping a typed array (Float32Array for positions/normals/UVs, Uint16Array/Uint32Array for indices) plus an item size, how many numbers make one logical element. Every lit mesh needs position (item size 3), normal (3, the outward unit vector at each vertex), and uv (2, texture coordinates). A separate index buffer lists vertex indices in triangle order, three consecutive indices define a triangle.

Indexed vs. non indexed: a quad has 4 unique corners but 6 vertex entries if you list each triangle's vertices in full (non indexed); with an index buffer you store 4 unique positions and reference them by 6 integers. For dense meshes, sharing can cut memory 30 50% and lets the GPU reuse transformed vertices via the post transform cache. The tradeoff: every shared vertex must carry identical attributes. A hard crease, where two faces meeting at an edge need different normals, cannot share that vertex; it must be duplicated. This is why an exported cube has 24 vertices, not 8: each corner splits into 3 copies, one per face, each with a face perpendicular normal.

A vertex normal is authored data (not derived at render time), a unit vector encoding which way the surface faces there. The lighting shader computes roughly, without normals this dot product is undefined. Smooth normals average the face normals of triangles sharing a vertex (produces curved looking shading on faceted geometry); flat normals give every vertex in a triangle the same face normal (produces visible edges/facets, and forces non indexed geometry since shared vertices can't have different normals). computes smooth normals from position + index data, but it must be called after setIndex and, or it treats the data as non indexed and produces flat looking results.

MeshBasicMaterial ignores normals and lights entirely, outputting flat color, zero cost, looks like a sticker, useful for debug/UI/wireframes. MeshStandardMaterial is PBR: it needs normals and at least one light (or environment map) or it renders solid black. The Mesh binding  is deliberately a separable pair, the same geometry can serve multiple meshes with different materials and vice versa, mirroring how GPUs actually store vertex data (buffers) separately from material parameters (uniforms/textures).

Winding order matters: Three.js/WebGL cull back facing triangles by default (counter clockwise = front facing). Get the vertex order wrong in hand authored geometry and a face becomes invisible from the front; is a debug fix (roughly doubles fill rate cost) rather than a permanent solution.

Pitfalls worth internalizing.

A black MeshStandardMaterial mesh with no console error almost always means no lights in the scene. computeVertexNormals called before setIndex produces wrong (flat instead of smooth, or vice versa) results. Modifying positions at runtime does not auto update normals, you must recompute them. Uint16Array index buffers silently wrap around past 65,535 vertices; use Uint32Array for dense meshes. Sharing one BufferGeometry across meshes means mutating it (including calling computeVertexNormals) affects every mesh using it, clone when independence is needed.

Prove it: Build a custom BufferGeometry from raw typed arrays (positions + indices + normals), render it with both an unlit and a lit material, and explain why the unlit one looks flat while the lit one needs normals and a light to show form. Inspect vertex count and attribute layout via geometry.attributes.

Level 4, Lighting and the Shadow Model.

Capability: Use all five light types with appropriate color/intensity, enable the shadow map pipeline end to end, tune the shadow camera frustum and bias, and explain the cost and limits of real time shadows.

Concept cluster: Ambient/Directional/Point/Spot/Hemisphere lights, light color and intensity, shadow map pipeline (castShadow/receiveShadow, shadow camera frustum, map resolution, bias/acne/peter panning), the cost of shadow casting lights, limits of per pixel lighting without global illumination.

Teaching.

Outside on a sunny day, every ray hitting you travels in nearly the same direction, that's a DirectionalLight: no real position, parallel rays, lights everything equally regardless of distance, uses an orthographic shadow camera (since parallel rays produce a box shaped frustum, not a pyramid). A flashlight radiating from a point with distance falloff is a PointLight, it must look in all six directions for shadows (a cube map), making it the most expensive shadow casting light by a wide margin (six depth passes instead of one). Narrow that flashlight to a cone and you get a SpotLight, using a perspective shadow frustum matching its cone angle. Bounced light filling a white room without a direct source is faked with AmbientLight (flat, no direction, no shadows) or HemisphereLight (two colors: sky direction and ground direction, a richer and cheaper fill than flat ambient).

The lighting equation per direct light is roughly, surfaces facing away from the light (dot ≤ 0) get zero contribution; ambient bypasses this math entirely, adding a constant.

Shadows are expensive because the GPU has no innate notion of occlusion. Three.js fakes it with a shadow map: before the visible frame, it re renders the entire scene from the light's point of view, recording depth into a texture (light.shadow.map). During the main pass, each fragment converts its position into the light's clip space, samples the stored depth, and compares, farther than stored means shadowed. By default Three.js applies PCF (Percentage Closer Filtering): sampling several neighboring texels and averaging the binary test for softer edges (PCFSoftShadowMap is the quality friendly default; BasicShadowMap is hard edged; VSMShadowMap is variance based). Each shadow casting light means one more full render pass before the visible frame even starts, two lights, two extra passes; ten lights, ten extra passes.

The shadow camera frustum must tightly bound the scene. A DirectionalLight's shadow camera has left/right/top/bottom/near/far properties defining a box; if that box is far larger than your actual scene, most of the fixed resolution shadow map texels are wasted on empty space, and shadows look blocky. Tightening the frustum almost always beats raising mapSize for quality, and mapSize must be a power of two, with doubling it quadrupling memory and fill cost. Always call updateProjectionMatrix on the shadow camera after changing its frustum properties, same discipline as the main camera.

Shadow acne, self shadowing stipple on surfaces that should be lit, comes from floating point precision: a fragment's depth as sampled from the shadow map differs slightly from what was stored, so the surface wrongly shadows itself. light.shadow.bias (typically 0.001 to 0.005 for directional lights) is a small negative offset that pushes the shadow comparison to fix this. Overcorrect and you get peter panning: the shadow visibly detaches from its caster, looking like it's floating, because the bias pushed too far. shadow.normalBias offsets along the surface normal rather than light direction and is often more robust on sloped geometry. There's no universal correct bias value, it's iterative tuning per scene.

Real time per pixel lighting only accounts for direct illumination reaching a surface from each light, there is no secondary bounce (global illumination), so the underside of objects goes pure black without a fill light, and color bleeding (a red wall tinting a white ceiling) doesn't happen automatically. Standard workarounds: ambient/hemisphere fill lights, RectAreaLight for soft area lighting (no shadow support, there's no single point of view to render a shadow map from), and pre baked lightmaps or environment maps (Level 5) to fake bounced light.

Pitfalls worth internalizing.

Forgetting on a DirectionalLight means moving the target has no effect, it's a plain Object3D whose world matrix only updates if it's in the scene graph. Leaving the shadow camera frustum at defaults (often oversized) produces blocky shadows that more resolution barely fixes. Forgetting castShadow/receiveShadow flags (opt in per object and on the light) means shadows silently don't appear. Enabling PointLight shadows without realizing the 6x cost. Non power of two mapSize values are unsafe on some platforms.

Prove it: Light a scene with a directional light plus a fill light, enable shadow maps, and tune the shadow camera frustum and bias until shadows are crisp without acne or peter panning. Explain the per light shadow cost and why the shadow camera must tightly bound the visible scene.

Level 5, Textures and Physically Based Rendering.

Capability: Load textures asynchronously, configure wrapping/filtering/anisotropy, get color space and tone mapping right, and wire up a full PBR material stack with environment map IBL.

Concept cluster: Texture loading and TextureLoader, UV mapping, wrapping/repeat, filtering and mipmaps, anisotropy, color space (sRGB vs linear) and tone mapping, PBR metalness/roughness workflow, normal/AO/emissive/displacement maps, environment maps and IBL.

Teaching.

Two ways to fake a rusted bolt: hand paint the lighting into a texture (old Phong/Blinn approach, looks right in one scene, flat in another because the lighting was baked by hand), or hand the GPU a dossier of physical properties, base color, which pixels are metal, how rough the surface is, micro dents encoded as a normal map, and let it simulate light mathematically. That's PBR, and it stays correct across different lighting environments because it's using real light math rather than an artist's guess.

A texture is a 2D image mapped onto triangles via UV coordinates (0 1 floats per vertex). is non blocking, it returns a Texture immediately and populates it when the image arrives; use loadAsync or so you know when everything is ready before adding meshes to the scene. Wrapping modes decide what happens when UVs leave 0,1: ClampToEdgeWrapping stretches the edge pixel (good for decals), RepeatWrapping tiles, MirroredRepeatWrapping tiles with alternating flips to hide seams; scales tile count.

Mipmaps are a precomputed pyramid of progressively halved texture copies, used to avoid shimmering aliasing when a textured surface is far from camera, the GPU picks the mip closest to a 1:1 texel to pixel ratio. Generated automatically for power of two textures; non power of two textures can't mipmap and fall back to blurrier linear filtering. Minification filter (surface far away, texel smaller than pixel) defaults to trilinear (LinearMipmapLinearFilter); magnification filter (surface close, texel bigger than pixel) uses bilinear (LinearFilter) or blocky NearestFilter for pixel art looks. Anisotropic filtering additionally sharpens textures viewed at steep angles (a floor stretching to the horizon) by sampling along the axis of greatest distortion, query rather than hardcoding a value.

The PBR metalness/roughness workflow (industry standard; what glTF and Substance Painter use) breaks a material into: base color/albedo (raw diffuse color, sRGB texture), normal map (tangent space micro geometry, linear), roughness (white=rough/scattered, black=smooth/mirror, linear, usually the green channel of an ORM atlas), metalness (white=metal, black=dielectric, linear, blue channel of ORM), AO/ambient occlusion (contact shadow approximation in crevices, linear, red channel of ORM, reads from a second UV set uv2), emissive (self illuminating regardless of scene lights, sRGB), and displacement (actually moves vertices along the normal, unlike normal mapping which is a shading trick, needs dense subdivision to show). ORM packing, Occlusion/Roughness/Metalness in the R/G/B channels of one image, is standard practice to cut three texture binds to one.

Color space is the single most underrated pitfall. The eye perceives brightness non linearly; images are stored gamma corrected in sRGB. Shaders do lighting math in linear light (so two lights added together double the brightness, a linear operation). Feed an sRGB texture straight into linear math without decoding it and colors get doubly brightened, the result looks washed out and pale. The rule: color data humans authored (albedo, emissive) is sRGB and must decode to linear; non color data (normal, roughness, metalness, AO, displacement) is already linear and must NOT be decoded (THREE.NoColorSpace). On the output side, re encodes the final linear result back to sRGB for the display, skip it and the image looks dark and desaturated.

Even with correct color spaces, HDR image based lighting can blow out highlights past the display's 0 1 range. Tone mapping compresses that range while preserving perceived contrast: NoToneMapping (raw, blows out), LinearToneMapping, ReinhardToneMapping, ACESFilmicToneMapping (the film industry standard, usually the right default), AgXToneMapping (newer, handles saturated colors better). toneMappingExposure is a pre tonemapping multiplier, like a camera's exposure dial.

Environment maps / IBL capture a full panoramic HDRI as an omnidirectional light source, the only practical way to get convincing reflections and ambient diffuse without expensive real time global illumination. Load with RGBELoader, then run it through a PMREMGenerator (Pre filtered Mip mapped Radiance Environment Map), a version pre convolved at multiple roughness levels so rough surfaces sample a blurred version and smooth surfaces sample the sharp one, cheaply. applies IBL to every PBR material with.

Pitfalls worth internalizing.

Washed out pale colors: forgot. Dark/flat/desaturated output: forgot. Inverted normal map (dents look like bumps): DirectX vs OpenGL Y axis convention mismatch, negate normalScale's Y. AO map has no effect: geometry is missing uv2 (aoMap reads uv2, not uv). Environment map loaded but no reflections visible: forgot (setting only scene.background doesn't light anything), or metalness/roughness values suppress visible reflection. Non power of two textures silently lose mipmaps. Too many separate texture binds per material, pack into ORM.

Prove it: Build a convincing PBR material stack, base color, normal, roughness, metalness, AO, on a model, add an environment map for IBL, and get color management right (sRGB decode on color textures, linear on data textures, correct renderer output color space, appropriate tone mapping) so the result is neither washed out nor crushed, in both a dark and bright scene.

Level 6, Loading glTF and Animating Rigged Models.

Capability: Load a compressed rigged glTF model, play and crossfade animation clips through an AnimationMixer, and traverse the loaded hierarchy to inspect and modify it.

Concept cluster: Why glTF is the standard runtime format, GLTFLoader, Draco/Meshopt compression, KTX2/Basis texture compression, AnimationMixer/AnimationClip/AnimationAction, blending and crossfading, skinned meshes and skeletons, traversing a loaded scene graph.

Teaching.

Everything through Level 5 was hand carved furniture, hand authored geometry, hand placed lights, hand written materials. Nobody ships a game character by typing vertex coordinates by hand; production assets arrive as exported files. glTF (GL Transmission Format) won the standards war for web 3D delivery the way JPEG did for images: it's not an editor format, it's a runtime delivery format, designed to be as close to "what the GPU needs" as possible so parsing is cheap. It's an open Khronos standard: a file is JSON (scene structure, nodes, meshes, materials, animations) plus a binary buffer; packs both into one binary blob. Its base material model is metalness/roughness PBR, exactly what Level 5 taught, so materials round trip faithfully.

Two compression extensions matter for web delivery. Draco (KHR draco mesh compression, from Google) compresses mesh connectivity and attributes graph theoretically, typically 5 10x smaller, at the cost of CPU decode time on load (not per frame). Meshopt (KHR meshopt compression) decodes faster than Draco with a slightly worse ratio, better for meshes that must load quickly on weaker devices. KTX2/Basis Universal (KHR texture basisu) is a GPU native texture container: normal JPEG/PNG must decode to raw RGBA and then get re encoded by the GPU into its own compressed format; Basis Universal textures transcode directly into whatever format the current hardware supports, skipping that RGBA round trip and cutting memory/upload time significantly.

Loading with all three requires a loader chain: GLTFLoader (the main loader) plus DRACOLoader (needs a WASM decoder at a path you configure), KTX2Loader (needs a WASM transcoder path and a reference to your renderer via, called before any load, so it knows the target GPU format), and MeshoptDecoder (a small WASM module attached directly). All three are configured on the GLTFLoader instance before calling load.

The loaded gltf object exposes (a THREE.Group, the root of the loaded hierarchy, add this to your scene), (array of AnimationClip), and metadata. gltf.scene is a normal Object3D tree, traverse it with or getObjectByName exactly as you would any scene graph from Level 2.

A SkinnedMesh stores, per vertex, up to four bone indices and weights in addition to position/normal; the vertex shader blends bone transforms before computing final position, this GPU side blending is "skinning." The Skeleton is a tree of Bone objects (each just an Object3D with a transform); you never manipulate bones directly unless writing inverse kinematics, the animation system does it. AnimationClip is a named recording containing KeyframeTracks (timestamped property changes, a bone's quaternion over time, a morph target weight). AnimationMixer is the playback engine bound to one root object; you call every frame (seconds, not milliseconds, a common bug is passing ms and getting animations that appear frozen at 1/1000 speed). AnimationAction is a handle to one clip playing on one mixer, obtained via, with play, stop, and for smooth transitions. Multiple actions playing simultaneously blend additively weighted by their weight property, this is how crossfading avoids a hard snap between clips. Before crossfading to a previously played, now stopped action, call or it resumes from its stopped end time rather than the beginning.

Because is asynchronous, all post load setup (adding to scene, traversing, mixer setup, starting animations) must happen inside the success callback or via the promise based. Multiple meshes in a loaded hierarchy commonly share one Material instance, mutate node.material.color directly and you recolor every mesh using that material; clone first  if you intend a per mesh change. Clip names come from the authoring tool and can be inconsistent (, ), is case sensitive exact match, so log before writing lookup code.

Pitfalls worth internalizing.

Forgetting to copy Draco/KTX2 decoder files to a served static path causes silent failures or cryptic 404s. Calling load before breaks the transcoder. Wrong renderer.outputColorSpace makes glTF color textures look washed out even though GLTFLoader sets texture color spaces correctly internally. Passing milliseconds instead of seconds to. Skipping castShadow/receiveShadow traversal on loaded meshes (defaults to false). Disposing DRACOLoader/KTX2Loader mid load rather than after all loads complete.

Prove it: Load a rigged, animated glTF model (ideally Draco compressed with KTX2 textures), play and crossfade between two animation clips through an AnimationMixer driven by delta time, and traverse the loaded hierarchy to locate and recolor or swap a specific sub mesh's material by name. Explain the difference between a SkinnedMesh driven by bones and a static mesh driven by morph targets, and when you'd reach for each.

Level 7, Raycasting and Interaction.

Capability: Cast a ray from the camera through the pointer's NDC position to implement hover and click select, then keep picking cheap on large scenes with layers and bounding volume proxies.

Concept cluster: The Raycaster, converting pointer events to NDC, ray vs mesh intersection, picking the nearest hit, hover/click/drag interaction, intersection data (point, face, uv, distance), the cost of raycasting high poly meshes, bounding volume/layer mitigation.

Teaching.

Picture shining a laser pointer at a wall in a dark room, wherever it hits first is your selection. Your eye is the camera, the laser leaves from wherever your finger points on a glass panel (the screen), and it travels straight through the scene until striking something. THREE.Raycaster does exactly this: give it an origin (from the camera) and a direction (from mouse position), and it returns every mesh the ray passes through, nearest first.

The trick is that DOM pointer coordinates are pixels from the top left, but the ray needs NDC (Normalized Device Coordinates): center, top right, bottom left. The conversion, (Y is flipped: DOM grows down, NDC grows up), is a two line arithmetic step that trips up almost everyone the first time. Handed a Vector2 NDC position via, Three.js unprojects it through the camera's inverse projection matrix to find a near plane world point, subtracts the camera position to get the ray direction, and normalizes. For a PerspectiveCamera rays fan out from a single origin (that's what perspective looks like from the inside); for OrthographicCamera all rays are parallel.

tests each candidate mesh with a cheap to expensive cascade: bounding sphere check first (miss becomes skip entirely, no triangle math), then bounding box (AABB), and only then triangle level intersection against every face. Results are Intersection objects, object, distance, point (exact hit in world space), face (vertex indices + normal), faceIndex, uv, and instanceId for InstancedMesh, sorted nearest first.

Because pointermove can fire far more often than requestAnimationFrame (potentially hundreds of times per second on a fast mouse), the standard pattern is: store the NDC position in the pointermove handler and do nothing else; re cast once per frame inside the animation loop. This guarantees you never raycast more than once per rendered frame regardless of event frequency. Hover tracks a "currently hovered" reference and diffs it each frame; click casts once at the instant of pointerdown/click. Drag needs a hit point tracked across frames, not just an object: on pointerdown, cast against meshes to find the hit point and set up a reference THREE.Plane; on pointermove, cast against that plane instead of the meshes ( is pure arithmetic, essentially free) to find the new world position, then move the object by the delta.

For expensive scenes, raycaster.layers filters candidates by bitmask before any geometry test runs at all, replaces the active layer (clears others), adds without clearing; the raycaster's layer mask and the camera's rendering layer mask are independent bitmasks that are easy to confuse. Maintaining a dedicated pickableObjects array (rather than raycasting scene.children) is arguably the single most important optimization, it excludes terrain, skyboxes, particle systems, and helpers from ever being geometry tested. For a genuinely high poly mesh, add an invisible, low poly proxy mesh at the same position and raycast against that instead, highlighting the real mesh on hit.

Pitfalls worth internalizing.

Raycasting inside the raw pointermove handler instead of once per frame causes CPU spikes correlated with mouse movement. Forgetting the negative sign in the Y NDC conversion registers hits in the wrong place. Using scene.children as the candidate list hits lights/helpers/floors unexpectedly and wastes cycles on huge geometry. Sharing one material object across meshes and mutating its color affects every mesh using it, clone per mesh or swap between separate material instances instead. Passing when pickable objects are flat meshes without relevant children tests unnecessary subtrees. Computing NDC relative to the window instead of breaks when the canvas is inset on the page. A layer mismatch between mesh and raycaster (or mesh and camera) silently produces zero hits.

Prove it: Implement hover highlight and click select by casting a ray from the camera through the pointer's NDC position, resolving the nearest intersection, and reacting to it. Then make picking efficient, restrict candidates via layers or bounding sphere proxies rather than testing every triangle in the scene on every pointer move, and measure the cost difference with renderer.info.

Level 8, Performance: Draw Calls, Instancing, Culling, LOD.

Capability: Read renderer.info to diagnose whether a scene is draw call bound, vertex bound, or fill rate bound, then apply the matching fix: InstancedMesh, geometry merging, frustum culling, or LOD.

Concept cluster: What a draw call costs, geometry merging vs InstancedMesh, frustum culling, Level of Detail, overdraw and fill rate, texture/VRAM budgets, reading renderer.info alongside a profiler.

Teaching.

Picture a chef cooking 500 identical omelettes: crack cook plate return repeat 500 times (Option A), versus crack all eggs into one bowl and cook one giant batch (Option B). Option B wins not because cooking is faster but because the overhead per trip, walking, waiting, plating setup, dominated. A draw call is that trip: every time the CPU tells the GPU "draw this mesh with this material at this position," it pays a largely fixed setup cost (bind vertex buffers, activate the shader program, switching programs is especially expensive, upload uniforms, issue the draw command) regardless of whether the mesh has 12 triangles or 12,000. Ten thousand separate identical trees rendered one at a time means ten thousand trips, each paying the full tax. On a mid range desktop at 60fps you have 16ms per frame; WebGL's per call driver overhead alone can consume a meaningful fraction of a millisecond, so draw call counts in the thousands can eat the entire budget before a single pixel is painted. There is no universally fixed "safe" number, it depends on driver/platform, but aiming for low hundreds is a reasonable target to verify against real hardware.

renderer.info.render exposes live counters: calls (draw calls this frame, the primary diagnostic), triangles (high values, e.g. 1 2M on mobile or 10 20M on mid desktop, suggest a vertex/geometry bottleneck instead), and renderer.info.programs.length (compiled shader variants, program switches are the most expensive state change). renderer.info.memory.geometries/ track GPU allocations, useful for leak detection (Level 10). Always measure before optimizing, instancing a scene that already has 50 draw calls while the real bottleneck is a 10,000 triangle model loaded 20 times wastes effort on the wrong lever.

InstancedMesh takes one BufferGeometry and one Material and renders N copies in a single draw call, storing each instance's transform in a per instance GPU attribute (instanceMatrix) that the vertex shader reads. sets a transform; you must set afterward or Three.js won't re upload the buffer (a very common "instances don't move" bug). All instances share geometry and material, different visual variants need instanceColor, a custom per instance attribute, or separate InstancedMesh groups. Geometry merging  combines multiple different static geometries sharing one material into a single draw call, you lose the ability to individually cull or transform pieces, so reserve it for genuinely static scenery; and a merged mesh's bounding sphere covers the union of everything in it, so frustum culling can't reject the merged object even when only a fraction is visible, the fix is spatial tiling (splitting into chunks, each with its own modest bounding volume).

Frustum culling happens automatically per Mesh when (default): Three.js checks the bounding sphere against the camera frustum before each draw call and skips objects entirely outside it, free performance, but it depends on bounding volumes being accurate, so runtime deformed geometry needs recomputed. InstancedMesh culling is coarse, the entire instance collection is checked as one unit; if even one instance is visible, all are submitted, which becomes a problem for instances spread across a huge map (fix: spatial tiles, or manually zero out an instance's scale to functionally hide it).

LOD (THREE.LOD) holds multiple mesh variants at registered distance thresholds and swaps automatically (Three.js calls during render). It saves triangles/vertex shader work, not draw calls, each LOD level is still one draw call, making it the right tool once draw call count is already under control but triangle budgets remain the bottleneck. Combining LOD with instancing has no built in helper; the common pattern is maintaining multiple InstancedMesh objects (one per tier) and sorting instances into tiers by distance each frame.

Overdraw/fill rate: if many transparent or overlapping layers draw over the same pixel, the fragment shader runs multiple times per pixel, a bottleneck especially on mobile GPUs even when draw calls and triangle counts look fine. Diagnose with an additive blending debug material (bright spots = many stacked layers); mitigate with front to back opaque sorting (Three.js does this automatically) and fewer large transparent overlays. VRAM budgets: an uncompressed 4096 no 4096 RGBA texture is 64MB; ten of those exceed many mobile GPU budgets. Compressed formats (KTX2/Basis, Level 6) cut this 4 8x; mipmaps additionally help both VRAM cache behavior and visual quality at distance.

Pitfalls worth internalizing.

Optimizing before measuring, applying instancing where draw calls were never the bottleneck. Forgetting after setMatrixAt. Trying to vary a uniform per instance on a shared material (uniforms are per draw call, not per instance, encode variation as an attribute instead). Believing draw call reduction improved shadow cost too, check whether the shadow pass is still issuing per mesh calls separately from the main pass (renderer.info.render.calls sums all passes including shadows, so toggle renderer.shadowMap.enabled off temporarily to isolate). LOD thresholds placed too close causing visible "popping." Merged static geometry that can never be culled because its combined bounding volume spans the whole scene. Updating every instance's matrix every frame even when most aren't moving, track dirty instances instead.

Prove it: Take a scene rendering thousands of repeated objects naively and cut its draw calls dramatically with InstancedMesh (or merged geometry), add LOD swaps for distant objects, and verify the win by reading renderer.info (draw calls, triangle count, shader programs) and frame timing before and after. Articulate whether the remaining bottleneck is CPU draw call submission, vertex throughput, or fragment fill rate.

Level 9, Post Processing and Custom GLSL Shaders.

Capability: Build a multi pass EffectComposer chain, author a custom ShaderMaterial with animated uniforms, and inject GLSL into a built in material via onBeforeCompile.

Concept cluster: EffectComposer and the render pass pipeline, render targets and offscreen buffers, common passes (bloom, SSAO, FXAA/SMAA, tone mapping), the vertex/fragment shader stages, ShaderMaterial/RawShaderMaterial, uniforms/attributes/varyings, GLSL fundamentals, onBeforeCompile.

Teaching.

A film shoots raw footage, then passes it through color grading, then a lens flare layer, then compression for streaming, each step reads the previous output and writes a new one; nobody re touches the original actors. Three.js post processing works identically: instead of drawing straight to the screen, you draw to an off screen render target (a GPU texture), then run a sequence of passes, each reading that texture, applying a shader, and writing to the next target. The last pass writes to the actual canvas. EffectComposer manages this chain and its ping pong render targets.

Every draw call runs two mandatory GPU programs. The vertex shader runs once per vertex, transforming object space position into clip space (gl Position) and optionally computing values that vary smoothly across the surface, UVs, transformed normals, passed to the fragment stage as varyings (the GPU interpolates them automatically via barycentric weights, which is why gradients look smooth with zero fragment shader code). The fragment shader runs once per rasterized pixel, reading interpolated varyings plus uniforms (CPU to GPU constants, identical for every vertex/fragment in one draw call, matrices, colors, textures, time values) and must output a final vec4 color. Data flows one direction only: CPU uploads uniforms becomes vertex shader reads attributes and writes varyings becomes fragment shader reads varyings and uniforms and writes color.

A WebGLRenderTarget is a GPU texture the renderer can write into instead of the canvas; its output texture can then be sampled by a full screen quad material, exactly what every post processing pass does under the hood. Render targets cost real GPU memory (width no height no bytes per channel no channels); a five pass chain at 1080p in RGBA16F can be tens of megabytes permanently allocated, this is the per pass cost you reason about at this tier.

EffectComposer exposes, and (must be called on resize alongside renderer.setSize). Each pass receives the previous pass's output automatically in a tDiffuse uniform. RenderPass (always first) renders the scene/camera into the first target. UnrealBloomPass extracts bright regions above a luminance threshold, blurs them across a multi resolution pyramid, and additively composites back, internally several sub passes, so costlier than it looks; set the threshold too low and everything glows, not just intentionally bright objects. SMAAPass/FXAAPass do screen space antialiasing, SMAA (edge detection + two sub passes) generally beats FXAA (single pass approximation) at comparable cost, and both are cheaper than MSAA since they operate on pixels rather than geometry. ShaderPass is a generic wrapper taking any object as a full screen quad effect, how you insert custom effects into the chain. OutputPass, added last, applies tone mapping and sRGB encoding, required when using EffectComposer because the renderer's own final output conversion is bypassed; skip it and colors look washed out or doubly converted.

ShaderMaterial gives custom GLSL while Three.js still injects standard boilerplate (projectionMatrix, modelViewMatrix, position, normal, uv), the right default for application shaders. RawShaderMaterial injects nothing; you declare everything yourself, useful for total control or porting GLSL from elsewhere but far more verbose. Uniforms are declared as; Three.js infers GLSL type from the JS type (number becomes float, Color becomes vec3, Texture becomes sampler2D, Vector2 becomes vec2). To animate, mutate every frame, never reassign the uniform object itself, since the GPU binding holds a reference to the original object and a reassignment orphans it, silently freezing the visible value.

onBeforeCompile is the escape hatch for adding a small custom behavior to a built in material, a displacement wave, an outline, a dissolve edge, without rewriting the whole material. It fires once, just before compilation, handing you shader.vertexShader/fragmentShader/uniforms strings to patch via at known injection points like. Because this is string surgery, a mismatched or renamed token means silently does nothing (no error), pin your Three.js version when relying on this pattern, and log the actual compiled source if a patch seems to have no effect.

Pitfalls worth internalizing.

Forgetting OutputPass (or double applying tone mapping) washes out colors when using EffectComposer. Bloom threshold too low makes everything glow. Mixing up ShaderMaterial's auto injected uniforms with RawShaderMaterial's expectation that you declare everything yourself. onBeforeCompile patches failing silently because the target token doesn't exist in the current Three.js version. Reassigning a uniform object instead of mutating freezes animation. Forgetting on resize (only calling ) leaves internal render targets at the wrong resolution. Long pass chains hit a fill rate/bandwidth cliff, combine order independent effects into one ShaderPass, and consider half resolution targets for expensive passes like bloom. Passing a plain JS number where a vec2/vec3 uniform is expected causes a GL type mismatch error, use the matching THREE.Vector2/Vector3/Color.

Prove it: Build a multi pass post processing chain with EffectComposer (base render + selective bloom + antialiasing pass) and author a custom ShaderMaterial in GLSL with animated uniforms. Then inject custom GLSL into a built in material via onBeforeCompile, modifying vertex positions or fragment color without duplicating the entire material source. Explain the per pass render target memory cost and the vertex then fragment data flow.

Level 10, Memory, Disposal, and Scene Architecture.

Capability: Architect a long running app that mounts/unmounts scenes without leaking VRAM, prove the absence of a leak empirically, and make informed framework/architecture tradeoffs.

Concept cluster: GPU resource lifecycle (geometries/materials/textures/render targets aren't garbage collected), explicit dispose and leak patterns, resource caching and reuse, WebGL context loss handling, asset streaming, the raw Three.js vs react three fiber vs engine tradeoff.

Teaching.

Think of the GPU as a rented storage unit: every or loads boxes into it. JavaScript's garbage collector cleans up the JS land wrapper object in your heap, but the actual VRAM data is a raw allocation on the far side of the WebGL context, entirely outside GC's jurisdiction. The only way to empty it is to carry the boxes out yourself by calling. A single page app that mounts a scene, unmounts it, and mounts a new one without disposing isn't doing one storage lease, it's opening a new lease every time while never closing the old ones, and it crashes fifteen scene switches later with an out of memory error or a forced WebGL context loss.

Four GPU resource types exist: buffer objects (typed array geometry attribute data, one GPU buffer per BufferAttribute), texture objects (images, render targets, cubemaps, typically the single largest VRAM consumer; a 4096 no 4096 RGBA texture is 64MB before mipmaps, + 1/3 more with the full mip pyramid), program objects (compiled shaders, one per unique material variant, cached and reused across materials sharing a variant), and framebuffer objects (WebGLRenderTarget, holding at least one texture attachment plus optionally depth/stencil). deletes every attribute buffer; deletes the compiled shader program if no other material still uses that variant; deletes the GPU texture; deletes the framebuffer and its attachments (including its own, do not also dispose that texture separately, that's a double free). None of this happens automatically on GC.

renderer.info.memory.geometries and are the leak detector you already have: mount and unmount a scene ten times and if after cycle 10 is ten times what it was after cycle 1, you have a texture leak, the simplest, most reliable test available. The single most common surprise in the dispose contract: materials do not dispose their textures. This is intentional, the same texture can be shared across many materials, so Three.js leaves that ownership decision to you; you must explicitly walk each material's texture slots and dispose them (or use a reference counted texture cache when textures are genuinely shared, disposing only when the refcount hits zero).

Context loss: the browser can reclaim the WebGL context at any time (mobile backgrounding on low memory is the common case), invalidating all GPU resources instantly. Three.js fires webglcontextlost on the renderer's DOM element, listen for it, call, and stop the render loop; on webglcontextrestored, the simplest correct strategy is treating it as a full remount, rebuilding the scene from already loaded JS side asset data. Failing to handle this means an Android device reclaiming context silently breaks your app with per frame WebGL errors.

Memory budget arithmetic: a rough starting rule is roughly half the GPU budget for textures, a quarter for geometry, a quarter headroom, verify against your actual target device distribution (mobile GPUs might share 1 4GB with system RAM; desktop GPUs commonly have 4 16GB dedicated). Compressed texture formats (KTX2/Basis, from Level 6) cutting VRAM 4 8x is almost always the single highest leverage budget intervention available. A five pass post processing chain (Level 9) at 1080p RGBA16F can permanently hold 80MB in render targets.

The staff level tradeoff closing out the ladder: raw Three.js gives maximum control and zero abstraction overhead, right when the Three.js layer is the whole app, or fine grained render loop/multi pass control is required, or the team is Three.js specialist. react three fiber wraps Three.js in a React reconciler, declaring the scene graph as JSX; critically, it calls dispose automatically when a component unmounts, eliminating a large class of disposal bugs, right when the 3D scene is embedded inside a React app and the team is React native, at the cost of reconciler overhead and needing escape hatches (useFrame, refs) for imperative per frame patterns like custom shader uniforms. Game engines (Babylon.js, PlayCanvas, Godot web export) bundle a scene editor, physics, audio, and animation graph, right when the app is genuinely game like (complex physics, many entities, runtime scripting) or the team doesn't want to hand assemble the toolchain, at the cost of opacity and bundle size. The deciding question: is Three.js the rendering layer inside a larger app, or is it the entire app?

A staff engineer documents this reasoning as an Architecture Decision Record: context, the GPU budget decision (with a basis of estimate per category), the asset pipeline decision (authoring format, compression targets, streaming strategy, CDN/caching), and the framework decision (with the counter argument considered, not just the choice made), the discipline of writing that down is itself a staff level skill, distinct from but as important as the technical content.

Pitfalls worth internalizing.

Disposing a material without disposing its textures leaves the texture resident in VRAM. Disposing a texture shared across multiple materials breaks the other materials (black quad or GPU error), needs reference counting. Double disposing a render target's texture (it's already freed by ). Disposing while the render loop is still running is undefined behavior, always first. Assuming GLTFLoader's loaded scene disposes cleanly by nulling the reference, you must traverse it explicitly and dispose every mesh's geometry, material, and each material's texture slots, since nothing does this for you. Watching performance.memory (JS heap) instead of renderer.info.memory (GPU VRAM), these are unrelated; a GPU leak can grow steadily while the JS heap looks perfectly healthy. Believing frees GPU memory, it only allows the JS wrapper to be GC'd; the GPU buffers persist until dispose is called explicitly. Not handling webglcontextlost at all, even with a bare "reload the page" fallback.

Prove it: Architect a long running app that mounts and unmounts scenes repeatedly without leaking VRAM: build a disposal discipline that explicitly frees every geometry, material, texture, and render target on teardown, and prove the absence of a leak by watching renderer.info stabilize across many mount/unmount cycles. Accompany this with a one page ADR covering GPU budget constraints, asset pipeline choices, and the framework tradeoff, explaining the conditions under which raw Three.js, react three fiber, or a higher level engine is the right call.

Glossary.

AmbientLight, Illuminates every object equally from all directions, no shadows; simulates bounced fill light. Use sparingly, too much flattens the sense of form.

AnimationAction, A controller from for playing/pausing/looping/crossfading one AnimationClip on a specific object.

AnimationClip, A reusable, named package of keyframe tracks describing how properties change over time; usually loaded from glTF.

AnimationMixer, The runtime engine that plays clips on a root object; call every frame.

anisotropy, Texture filtering setting that sharpens textures viewed at oblique angles.

AssetManager / LoadingManager, Coordinator passed to loaders that fires progress/load/error callbacks across many simultaneous asset fetches.

bloom, Post processing effect making bright areas bleed light into surrounding pixels, driven by a luminance threshold and blur strength.

BufferAttribute, A typed array plus metadata (item size, count) storing one per vertex data channel; lives on a BufferGeometry, uploaded as a VBO.

BufferGeometry, The fundamental geometry container, holding one or more BufferAttributes.

camera near / far, Distances defining the view frustum's clip boundaries; keeping the ratio tight preserves depth buffer precision.

canvas, The element WebGLRenderer draws into (renderer.domElement).

castShadow / receiveShadow, Per object flags controlling shadow participation; both flags plus light.castShadow must all be set.

clock (THREE.Clock), Wraps, provides and for delta time animation.

color space (sRGB vs linear), Human authored images are sRGB (gamma corrected); lighting math happens in linear space; Three.js converts via texture.colorSpace.

CubeCamera / CubeRenderTarget, Renders a scene into all six cube faces in one pass, producing a real time environment map for dynamic reflections.

delta time, Elapsed seconds since the last frame; multiplying motion by it makes animation frame rate independent.

DirectionalLight, Parallel ray light simulating a distant source (the sun); uses an orthographic shadow camera.

dispose, Releases GPU memory for geometries/materials/textures/render targets; not automatic, not GC triggered.

draw call, A single GPU render command for one mesh+material; reducing draw call count (instancing, merging, atlasing) is a primary performance lever.

Draco compression, Google's mesh geometry compression achieving 5 10x size reduction, decoded via DRACOLoader.

EffectComposer, Chains multiple post processing Pass objects, ping ponging render targets; replaces with.

environment map (IBL), A 360° HDR image used as an omnidirectional light source, set via scene.environment.

envMapIntensity, Multiplier scaling an environment map's contribution to reflections/ambient lighting.

fragment shader, GLSL program run once per pixel, outputting final color from interpolated varyings and uniforms.

frustum, The pyramid shaped visible volume bounded by near/far/fov/aspect.

frustum culling, Skipping draw calls for objects whose bounds lie entirely outside the camera frustum.

FXAA / SMAA, Screen space antialiasing passes; FXAA is cheaper/simpler, SMAA is higher quality.

geometry merging, Combining multiple BufferGeometry instances into one via mergeGeometries for a single draw call; loses individual culling/transform.

glTF / GLTFLoader, The open standard runtime 3D delivery format; GLTFLoader returns.

GLSL, The C like shading language for vertex/fragment programs.

Group, An Object3D subclass with no geometry, used purely as a transform container.

HemisphereLight, Two color sky/ground ambient light; cheap, shadow free, more natural than flat ambient.

IBL, See environment map.

indexed geometry / InstancedMesh, Geometry sharing vertices via an index buffer; InstancedMesh renders many copies of one geometry+material in a single draw call via per instance transform data.

KTX2 / Basis texture, GPU compressed texture container, transcoded at load time to the device's native format.

Layer, A bitmask  controlling which cameras render and which raycasters test an object.

Level of Detail (LOD), Swaps a lower poly mesh at distance thresholds; THREE.LOD handles it automatically.

material side, FrontSide/BackSide/DoubleSide; DoubleSide roughly doubles fragment work.

MeshBasicMaterial / MeshStandardMaterial / MeshPhysicalMaterial, Unlit flat material; primary PBR metalness/roughness material; extended PBR adding clearcoat/sheen/transmission/iridescence.

mipmap, Precomputed halved copy texture pyramid preventing aliasing at distance.

morph targets, Per vertex position/normal offsets blended at runtime to deform a mesh without a skeleton.

normal map, Tangent space surface direction texture faking fine detail; must stay linear color space.

normalized device coordinates (NDC), Post projection coordinate range 1,1; takes NDC input.

Object3D, Base class for nearly everything in a scene; carries position/rotation/quaternion/scale/matrixWorld/children/parent.

onBeforeCompile, Hook receiving pre compile shader source strings to inject custom GLSL into built in materials.

OrbitControls, Mouse/touch camera control helper; requires each frame if damping is enabled.

OrthographicCamera, Projects without perspective foreshortening; parallel lines stay parallel.

overdraw / fill rate, Repeated fragment shading of the same pixel from stacked geometry; fill rate is the GPU's pixel shading capacity.

PBR metalness/roughness, The physically based workflow MeshStandardMaterial implements.

PerspectiveCamera, Projects with perspective foreshortening.

peter panning, Shadow detachment artifact from an over large shadow.bias.

PointLight, Radiates in all directions from a point; expensive cube map shadows (six passes).

post processing, Full screen shader passes over a rendered image, via EffectComposer.

RawShaderMaterial, Zero injection custom GLSL material; you declare everything.

Raycaster, Casts a ray and returns sorted intersections against a candidate object list.

react three fiber (R3F), React renderer for Three.js; auto disposes objects on component unmount.

render pass / render target (WebGLRenderTarget), One step in an EffectComposer chain; an off screen framebuffer texture.

requestAnimationFrame, Browser API scheduling a callback before the next paint, the basis of the render loop.

Scene, The root container for meshes, lights, cameras, helpers, fog.

shadow bias / shadow map / shadow acne, Depth offset preventing self shadowing; the depth texture rendered from a light's POV; the self shadowing stipple artifact from floating point precision mismatch.

ShaderMaterial, Custom GLSL material that still receives Three.js's injected matrix uniforms and includes.

Skeleton / SkinnedMesh, A Bone hierarchy with bind pose inverse matrices; a mesh deformed by that skeleton via per vertex bone weights.

SpotLight, Cone shaped light with angle/penumbra/decay; perspective shadow camera.

SSAO, Screen space ambient occlusion darkening creases based on nearby depth values.

Texture / TextureLoader, Wraps an image for GPU sampling (filtering, wrapping, color space); async loader returning a texture immediately, populated on arrival.

tone mapping, Compressing HDR linear range into displayable 0 1, e.g. ACESFilmicToneMapping.

uniform / varying, A per draw call GPU constant set from JS; a vertex shader output interpolated across a triangle before the fragment shader reads it.

UV coordinates, Per vertex 2D texture mapping coordinates.

vertex normals / vertex shader, Per vertex surface direction vectors used in lighting; the GPU program transforming vertex position into clip space per vertex.

VRAM budget, Finite GPU memory for textures/geometry/render targets/programs; profiled via renderer.info.

WebGLRenderer / renderer.info, The main Three.js renderer translating scene graph into WebGL draw calls; its live diagnostic object reporting draw calls, triangles, and memory usage.

WebGL context loss, Browser initiated reclamation of the GPU context; must be listened for and recovered from explicitly, Three.js does not do this automatically.


Part 5. Scene Camera Renderer First Frame.

The Holy Trinity: Scene, Camera, Renderer.
One frame, three objects: Every Three.js application is built on exactly three objects, the Scene that holds your world, the Camera that defines your view into it, and the Renderer that projects that view onto the screen.

Tier: Beginner Lesson handle: Render one static, correctly sized, non distorted mesh attached to a canvas.

Intuition.

Imagine you are filming a movie set.

The Scene is the set itself, the stage where everything lives. Props, furniture, lighting rigs, actors. The scene does not care about cameras. It just holds things and organizes them in space.

The Camera is, well, the camera. It sits somewhere on the set, points in some direction, and has a particular lens on it. A wide angle lens captures more of the set; a telephoto lens compresses depth. The camera defines what portion of the three dimensional world will be visible in any given shot.

The Renderer is the entire film crew and processing pipeline. It takes the set (Scene) and the shot setup (Camera) and produces the actual image, in our case, pixels on a element in the browser.

Here is the crucial insight: the Renderer does not store any world state. It is stateless except for its GPU context. Every time you call, it re projects the entire scene through the camera's lens onto the canvas from scratch. There is no magic, just math, executed by your GPU, on demand.

That single call, is the heartbeat of every Three.js application. In this lesson you will call it exactly once, produce one correct frame, and understand every line that makes it work.

What's Actually Happening.

The coordinate systems.

Before touching any code, you need a mental map of coordinate spaces. Three.js works in a right handed coordinate system by default:
X points right
Y points up
Z points toward you (out of the screen)

This is the world space. When you write, you are placing the mesh at world coordinates (1, 2, 0).

When the Renderer draws a frame, it transforms every vertex through a pipeline:
World Space: where your objects live, as you defined them.
View Space (Camera Space): world coordinates re expressed relative to the camera. The camera is at the origin; everything else shifts accordingly.
Clip Space: after the projection matrix is applied. Coordinates are now in a 4D homogeneous form and objects outside the view frustum are clipped away.
NDC (Normalized Device Coordinates): after dividing by the w component, all visible geometry is squashed into the cube on all three axes. X = 1 is left, X = 1 is right, Y = 1 is bottom, Y = 1 is top. This space is resolution independent.
Screen Space: NDC coordinates are mapped to actual pixel positions on your canvas.

The vertex transform pipeline every mesh passes through before a pixel is drawn.

You almost never interact with these intermediate spaces directly. But you need to know they exist, because several common bugs live in the gaps between them, particularly in the clip to NDC step, which is where the aspect ratio lives.

The PerspectiveCamera and the frustum.

THREE.PerspectiveCamera takes four arguments:
fov (field of view): the vertical angle of the camera lens in degrees. 75° is a common default, wide enough to feel natural, narrow enough not to distort. A 10° fov looks like a telephoto lens; a 120° fov looks like a fisheye.
aspect: the ratio of canvas width to canvas height. This is the argument most beginners get wrong. If you set it incorrectly, your scene will look stretched or squished, because the NDC cube is always square but your canvas is not.
near: the closest distance the camera can see. Geometry closer than this is clipped. Keep this as large as your scene allows, fighting Z fighting artifacts often comes down to the near/far ratio.
far: the farthest distance the camera can see. Geometry beyond this is also clipped.

Together, near and far define the view frustum, the truncated pyramid of space that the camera can see. Think of it as the camera's field of vision carved out of 3D space. Everything inside the frustum will potentially appear on screen; everything outside is discarded.

WebGLRenderer and the canvas.

THREE.WebGLRenderer creates a WebGL2 context (falling back to WebGL1 on older devices) and manages all the GPU machinery: compiling shaders, uploading buffers, issuing draw calls.

By default, calling creates a new element for you. You can also pass in an existing one:

Two sizing calls you must always make:

setSize tells the renderer (and the canvas) how large to be in CSS pixels. setPixelRatio tells it how many physical pixels to render per CSS pixel. On a Retina or high DPI display, window.devicePixelRatio is 2 or higher, meaning the actual framebuffer will be 2x larger in each dimension than the CSS size. If you skip setPixelRatio, text and edges will look blurry on high DPI screens because the browser is upscaling a low res framebuffer.

One subtle point: by default also sets canvas.style.width and canvas.style.height as CSS properties. If you want to control sizing purely via CSS and only set the render resolution, pass false as the third argument:

The Scene and the Mesh.

THREE.Scene is just a container, a root node of the scene graph (the topic of L02). You add objects to it with.

The most common object is a THREE.Mesh, which combines:
A Geometry (the shape, vertex positions, normals, UVs): THREE.BoxGeometry, THREE.SphereGeometry, etc.
A Material (the surface appearance, color, shininess, texture): THREE.MeshBasicMaterial, THREE.MeshStandardMaterial, etc.

MeshBasicMaterial is the right choice for this lesson because it does not require lights. It just renders a flat color or wireframe. Once you add lighting (L04), you will switch to MeshStandardMaterial.

The Workflow (copy this).

Follow these steps in order every time you start a new Three.js scene from scratch.

1. Import Three.js

Use the ES module CDN or install via npm. With the CDN:

Or with npm:

2. Create the Renderer

enables multi sample anti aliasing (MSAA), smooth edges rather than jaggies. It has a small GPU cost, but at the beginner stage it is always worth it.

renderer.domElement is the element the renderer created. You add it to the DOM yourself, the renderer does not assume where you want it.

3. Create the Scene

4. Create the Camera

The camera starts at position (0, 0, 0), which is the same as the default mesh position. If you do not move it, you will be inside your geometry and see nothing. Moving it to z = 5 puts it 5 world units in front of the origin.

5. Build a Mesh and add it to the Scene

6. Render exactly one frame

That is it. One call. The GPU does the rest.

Produce the Artifact.

Below is the complete, self contained file. Create index.html and main.js in the same folder, open index.html in a browser, and you should see a green cube centered on a dark background.

index.html

main.js

What you should see: A solid green square (the front face of the cube) centered on a dark navy background, filling the browser window with clean, non blurry edges. It will not animate, that comes in L02.

Now verify your understanding line by line. Ask yourself:
What happens if I change to? (You end up inside the cube and see nothing, the near clip plane eats the geometry.)
What happens if I change the aspect ratio to instead of? (The cube will be distorted, stretched vertically on a wide screen, squished on a tall one.)
What happens if I remove? (On a Retina display, the canvas becomes blurry. On a standard screen, no visible difference.)
What happens if I call before? (The cube will not appear, the renderer only draws what is in the scene at the moment of the call.)

Try each one. Break it deliberately. Then fix it. This is how you own the mental model rather than just copy it.

Pitfalls.

The camera is inside the object, nothing renders.

Symptom: Black or background colored canvas, no geometry visible.

Cause: The camera defaults to position (0, 0, 0). Your mesh also defaults to (0, 0, 0). The camera is inside the geometry.

Fix: Move the camera back on the Z axis.

As a rule: if the scene is empty when you expect geometry, the very first thing you check is whether the camera can actually see the object. Is the object within the near far range? Is it inside the frustum? Is the camera inside it?

The aspect ratio is wrong, geometry looks stretched.

Symptom: A cube renders as a rectangle. Circles look like ovals.

Cause: You passed the wrong aspect ratio to PerspectiveCamera. Common mistakes: hard coding, passing instead of, or forgetting to update the camera when the window resizes.

Fix: Always compute aspect from the actual canvas dimensions at the moment of construction, and update it on resize.

The call to is easy to forget. The camera caches its projection matrix internally. If you change fov, aspect, near, or far after construction, you must call this method or the change will not take effect.

The canvas is blurry on high DPI displays.

Symptom: The scene looks fine on a standard monitor but blurry or soft on a Retina/HiDPI screen.

Cause: Missing.

Fix: Call it once, right after creating the renderer. The renderer will allocate a framebuffer that is devicePixelRatio times larger in each dimension than the CSS size, giving you crisp physical pixels.

Note: Some developers cap this at 2 to avoid the large framebuffers that come with devicePixelRatio values of 3 on some phones:

This is a valid performance tradeoff on mobile. At the beginner stage, using the raw window.devicePixelRatio is fine.

renderer.domElement is not added to the DOM.

Symptom: Your JavaScript runs without errors, but you see nothing in the browser. The canvas does not appear anywhere on the page.

Cause: You created the renderer but never appended renderer.domElement to the document.

Fix:

Or target a specific container:

The object is behind the camera.

Symptom: Black canvas even though the camera is not inside the object.

Cause: The object is at a positive Z position and the camera is also at a positive Z position, but the camera is looking toward negative Z by default. If the object's Z is greater than the camera's Z, the object is behind the camera.

Fix: Either move the object to a position in front of the camera, or use to point it at the object.

Colors look washed out or wrong.

Symptom: Your material color (red) renders as a dull or slightly orange ish hue, or HDR colors look blown out.

Cause: Color management. Three.js defaults to linear color space for rendering but most monitors expect sRGB output. In recent Three.js versions, you should set the output color space on the renderer.

Fix:

This is more relevant when you start using PBR materials and textures (L05). With MeshBasicMaterial and a simple hex color, the difference is subtle but worth knowing about. Check the current docs for the correct property name, it changed between major versions.

Forgetting to call render.

This sounds obvious, but it happens: you set up the scene, add objects, configure the camera, and then. the canvas is blank because you never called. The renderer does nothing until told to. It has no implicit run loop.

Terms Used.

Scene, THREE.Scene. The root container for all objects, lights, and cameras in your 3D world. Adding an object to the scene makes it eligible to be rendered.

Camera, in this lesson, THREE.PerspectiveCamera. Defines the observer's position and lens in the world. The camera is not automatically added to the scene (though it can be, for transform inheritance, see L02).

Renderer, THREE.WebGLRenderer. The stateless machine that projects the scene through the camera onto the canvas. Issues GPU draw calls. Creates and owns a element (renderer.domElement).

Canvas, the HTML element that receives the rendered pixels. The renderer's internal WebGL context is bound to this element.

Scene Graph, the tree of Object3D nodes that make up the scene. Covered in depth in L02.

Mesh, THREE.Mesh. Combines a Geometry (shape data) and a Material (appearance data). The fundamental renderable unit.

Geometry, THREE.BufferGeometry. Holds vertex positions, normals, UVs, and indices as typed arrays. The CPU side description of a shape; Three.js uploads this to the GPU as vertex buffer objects.

Material, THREE.Material and its subclasses. Describes how a surface should be shaded. MeshBasicMaterial ignores lights; MeshStandardMaterial is PBR and requires lights.

Frustum, the truncated pyramid of 3D space visible through a perspective camera, bounded by the near plane, far plane, and the four sides defined by the fov and aspect ratio. Geometry outside the frustum is clipped.

Field of View (fov), the vertical angle (in degrees) of the camera's view cone. Higher values produce a wider, more distorted view; lower values produce a narrower, more telephoto view.

Aspect Ratio, width divided by height of the render target. The camera needs this to correctly map the frustum onto a non square canvas without distortion.

Near / Far clip planes, the minimum and maximum distances from the camera that are rendered. Geometry outside this range is clipped (discarded). The ratio of far/near affects Z buffer precision.

NDC (Normalized Device Coordinates), the coordinate space after the projection and perspective divide, where all visible geometry lives in the cube on each axis. Resolution independent; the same regardless of canvas size.

World Space, the global coordinate system where your objects live. When you set, you are working in world space.

View Space / Camera Space, world coordinates re expressed relative to the camera's position and orientation. The camera sits at the origin of view space.

devicePixelRatio, the ratio of physical pixels to CSS pixels on the display. Value of 1 on standard screens, 2 on most Retina/HiDPI screens, up to 3 on some mobile devices., the call that triggers one frame. Projects every visible mesh in the scene through the camera and rasterizes the result to the canvas., must be called after changing any camera parameter (fov, aspect, near, far) so the internal projection matrix is recomputed. Easy to forget; causes subtle, baffling bugs.

renderer.domElement, the element owned by the renderer. Must be appended to the DOM manually.

Going Deeper.

Experiment 1, Change the fov. Try values from 30° to 120° and observe how the perspective distortion changes. A very high fov produces the "fisheye" distortion used in architectural visualization and VR; a very low fov compresses depth like a telephoto lens.

Experiment 2, Move the camera in 3D. Try and then call to aim it back at the origin. Observe that lookAt recomputes the camera's orientation automatically. This is the pattern used for any fixed viewpoint camera.

Experiment 3, Change the mesh color. Swap MeshBasicMaterial for MeshNormalMaterial (no arguments needed). Normal materials color each face by the direction its surface is pointing, red for X, green for Y, blue for Z. You will see that the "square" cube front is actually three dimensional, because the side faces show different colors. This is your first glimpse of normals, which L03 covers.

Experiment 4, Add a second mesh. Instantiate another geometry and material, create a second Mesh, call, position it somewhere different (e.g., ), and re render. Notice you added one object to the scene and got it for free in the render call, the renderer iterates the entire scene graph.

What comes next, L02: The Scene Graph and the Render Loop

L01 produced one still frame. L02 makes it move. You will add requestAnimationFrame to call on every screen refresh, learn how to drive animation with delta time so it runs at the same speed regardless of frame rate, and build your first parent child transform hierarchy, rotating a child object around a parent without manually computing the math.

The bridge concept: everything in L02 is just calling repeatedly. The scene changes between calls; the render machinery does not. You already understand the machine. L02 teaches you how to drive it.


Part 6. Scene Graph Transforms Render Loop.

The Scene Graph and the Render Loop.
From one frozen frame to a living, navigable world: understand how Three.js organizes objects in space and how to drive animation with time, not frame count.

Tier: Beginner Lesson handle: Build a small hierarchy (sun / planet / moon) and animate it with a delta time requestAnimationFrame loop; add OrbitControls to orbit the scene.

Intuition.

In L01 you produced a single frozen frame, a snapshot. Nothing moved, nothing responded. The scene was technically correct but inert.

Now think about a mobile hanging over a baby's crib. There is a central arm bolted to the ceiling. Dangling from that arm are shorter arms. From each shorter arm hangs a little painted shape, a star, a moon, a fish. When you spin the central arm, every child arm and every shape spins with it. When you tilt one child arm independently, only its shapes move. The whole thing is a tree: each piece knows its position relative to its parent, not relative to the room.

Three.js works exactly this way. The structure is called the scene graph, and the root of the tree is your Scene. Every object you add to the scene becomes a direct child. Any object you attach to that object becomes a grandchild, and so on. Each node stores its own local transform, where it sits, how it is rotated, how it is scaled, relative to its parent. When Three.js renders a frame it walks the tree, multiplying transforms from the root downward, so every object ends up positioned correctly in the final world.

The second concept, the render loop, is the heartbeat. Instead of drawing one frame and stopping, you ask the browser for a callback on each display refresh and draw again and again. The key discipline is measuring how much real time has elapsed since the last frame, and advancing your simulation by that duration. If a cheap GPU renders at 120 fps and an old phone renders at 30 fps, both should see the planet complete the same orbit in the same wall clock second. That only happens if motion is driven by elapsed time (delta time), not by frame count.

What's actually happening.

Object3D, the universal node.

Every visible and invisible thing in Three.js, meshes, lights, cameras, groups, even the scene itself, inherits from Object3D. That class is a transform node that carries:
position, a Vector3 in the parent's local space
rotation, an Euler angle triple (order matters: default is )
quaternion, the same orientation expressed as a quaternion; Three.js keeps rotation and quaternion in sync automatically, so prefer whichever is more natural for your calculation
scale, a Vector3 defaulting to
matrix, the 4 no 4 local transform matrix derived from the above three
matrixWorld, the 4 no 4 world space matrix, computed by multiplying matrix up through every ancestor to the scene root

You rarely touch matrix or matrixWorld directly; Three.js recomputes them automatically before each render (the matrixAutoUpdate flag controls this). You set position, rotation (or quaternion), and scale, and let the library do the matrix math.

The coordinate system.

Three.js uses a right handed, Y up coordinate system. Point your right hand's fingers along +X, curl them toward +Y, and your thumb points along +Z, toward you out of the screen. This matters when you try to place objects or define light directions: "up" is positive Y, and the camera's default look direction is along negative Z (into the screen).

Parent, child transforms compose.

When Three.js computes matrixWorld for a child, it does:

That multiplication means the child's local position is offset from wherever the parent ended up in the world. If the parent rotates, the child rotates around the parent's origin. This is exactly the mobile: spinning the central arm swings every child shape with it.

Group, a transform only container.

Group is a subclass of Object3D with no geometry of its own. Its only job is to be a named container so you can move, rotate, or scale a collection of objects as a unit. You could use a plain Object3D for the same purpose; Group is just a semantic marker that communicates intent.

requestAnimationFrame and the animation loop.

is a browser API that tells the browser: "call this function just before you paint the next frame." It is display sync aware, on a 60 Hz monitor the callback fires 60 times per second; on a 120 Hz monitor 120 times. You do not control the rate. Critically, the callback receives a timestamp in milliseconds measured from the page load, that timestamp is the raw material for delta time animation.

The loop pattern is:

On the first call previousTime is 0 and currentTime might be something like 12 ms; delta ≈ 0.012 s. On subsequent calls the delta is typically between 0.008 and 0.020 s depending on the display. By multiplying all movement by delta, you guarantee frame rate independence.

One practical safety measure: clamp delta to something like 0.1 s. If the tab goes into the background and comes back, delta could be several seconds, causing objects to teleport.

OrbitControls.

OrbitControls is not in the core Three.js bundle, it lives in the directory (or, in npm usage, imported from ). It attaches mouse and touch listeners to the renderer's DOM element and modifies the camera's position and lookAt target each frame. You must call inside your animation loop for damping and auto rotation to work correctly. Without that call the camera will still orbit but inertia based damping will not apply.

The workflow (copy this).
Re use your L01 setup. You already have a scene, camera, renderer, and a renderer.setPixelRatio / renderer.setSize call. Keep all of that.
Design your hierarchy on paper first. Decide what is a parent of what. For a solar system: scene becomes sunPivot becomes sun mesh; sunPivot becomes planetPivot (at sun's radius) becomes planet mesh; planetPivot becomes moonPivot (at planet's radius) becomes moon mesh.

The parent child plan sketched before writing any code, rotating a pivot sweeps every descendant with it.
Create pivot Groups. A pivot is a Group placed at the center of rotation. You attach the orbiting object at an offset from the pivot center, then rotate the pivot itself. The pivot's position stays fixed in its parent's space; rotating the pivot sweeps the child in a circle.
Build meshes, attach them to pivots, attach pivots to their parents.
Replace your one shot renderer.render call with an animate function that captures previousTime, computes delta, increments rotation angles by, then calls renderer.render.
Import and instantiate OrbitControls, passing the camera and renderer.domElement. Call inside animate. Optionally enable for a smoother feel.
Add a resize handler so the camera aspect ratio and renderer size stay correct when the window resizes. This is the same fix from L01 but now lives outside the loop:
Test frame rate independence by opening the browser's performance throttle (DevTools becomes Performance becomes CPU throttle) and confirming the animation speed does not change.

Produce the artifact.

Below is a complete, self contained example you can drop into an HTML file alongside Three.js loaded from a CDN import map. Read every comment; each one corresponds to a concept above.

What you should see.

A glowing yellow sun at the center. A blue planet orbiting it slowly. A grey moon orbiting the planet much faster. OrbitControls lets you click drag to rotate the view, scroll to zoom, and right click drag to pan. Notice that when the planet is on the far side of the sun, the moon faithfully orbits around that far away position, because moonOrbitPivot is parented to planetMesh and inherits its world position.

Confirm the hierarchy works.

Open the browser console and inspect the chain:

Call at a couple of moments and you will see the world position changing even though moonMesh.position is always in its local space.

Pitfalls.
Using frame count instead of delta time.

Mistake:

Why it breaks: On a 120 Hz display frame increments twice as fast as on 60 Hz, so the planet orbits twice as fast. On a throttled mobile it orbits slower.

Fix: Always multiply by delta in seconds, as shown in the artifact.
Forgetting after changing aspect.

Mistake:

Why it breaks: The projection matrix is pre computed. Changing camera.aspect updates the property but not the GPU side matrix until you explicitly call updateProjectionMatrix. The scene will appear distorted after a resize.

Fix: Always call after changing any camera property (fov, aspect, near, far).
Not calling in the loop.

Mistake:

Why it breaks: OrbitControls applies damping and auto rotation incrementally on each update call. Without it the camera moves only on discrete mouse events and damping never resolves, the camera may drift or feel sticky.

Fix: Put inside animate before renderer.render.
Parenting to the wrong object.

Mistake: Adding moonOrbitPivot to the scene instead of to planetMesh.

Why it breaks: moonOrbitPivot is now a direct child of the scene. Its rotation still works but its position does not track the planet. The moon will orbit the sun's position, independent of where the planet is.

Fix: Think about which object the child should "stick to" and parent it there. The rule: if an object must follow another, it must be a descendant of that other.
Mixing rotation and quaternion without knowing the sync rule.

Mistake:

Why it breaks: Three.js keeps rotation and quaternion in sync: writing to one updates the other. If you write to rotation and then write to quaternion in the same frame, the second write wins and discards the first.

Fix: Pick one representation and stick to it for a given object. For incremental animation, rotation is natural. For blending or constraints, quaternion is safer.
Huge or zero delta on first frame.

On the very first call to animate, previousTime is and currentTime may be several hundred milliseconds (the time since page load). This produces a large initial delta that can cause objects to snap to a wrong position.

Fix: The clamp  catches this. Alternatively, skip the first frame:
Scale on a parent unexpectedly scaling children.

If you do to make the planet bigger, the moon orbit pivot, which is a child of planetMesh, will also be scaled. The moon will appear at twice the intended orbital radius.

Fix: Keep orbit pivots as siblings, not children, when the parent's scale changes. Or correct the moon's position by dividing by the parent scale. In general, be deliberate about what carries scale and whether children should inherit it.

Terms used.

Scene graph
The tree of Object3D nodes that Three.js maintains. The root is the Scene. Every add call makes one node a child of another, and transforms compose from root to leaf at render time.

Object3D
The base class for everything in a Three.js scene. Carries position, rotation, quaternion, scale, matrix, and matrixWorld, plus children and parent links.

Local transform
The position, rotation, and scale of an object expressed relative to its parent's coordinate space. A child at is 5 units along its parent's X axis, wherever that axis ends up in the world.

World transform / matrixWorld
The accumulated transform from the scene root down to the object. This is the object's actual position, rotation, and scale in world space. Computed automatically by Three.js before rendering.

Group
A subclass of Object3D with no geometry. Used as a named container and transform node. Semantically signals "these objects move together."

Pivot
An informal term for a Group (or Object3D) placed at a center of rotation. You put the orbiting object at an offset from the pivot, then rotate the pivot itself to sweep the child in a circle.

Right handed coordinate system
The orientation convention Three.js uses. +X is right, +Y is up, +Z is toward the viewer (out of the screen). A right handed system means rotating from +X toward +Y uses the right hand rule to determine the +Z direction.

requestAnimationFrame (rAF)
The browser API for scheduling callbacks synchronized to the display refresh. The callback receives a high resolution timestamp in milliseconds. You re register on each call to create a continuous loop.

Delta time (delta)
The elapsed time in seconds between the current frame and the previous frame. Multiplying all motion by delta makes the simulation frame rate independent.

Euler angles
A representation of orientation as three rotations around sequential axes (e.g., X then Y then Z). The order matters, and produce different results for the same angle values. Three.js uses Euler for the human friendly rotation property.

Quaternion
A four component number that represents orientation without the ambiguity or gimbal lock of Euler angles. Three.js keeps rotation and quaternion in sync on each Object3D.

matrixAutoUpdate
A flag on Object3D (default true) that tells Three.js to recompute the local matrix from position, rotation, and scale before each render. Set it to false and manage matrix manually only in performance critical scenarios.

OrbitControls
A helper (not in core Three.js) that maps mouse/touch input to camera movement: left drag to orbit, scroll to zoom, right drag to pan. Must be updated each frame with for damping to work.

enableDamping / dampingFactor
OrbitControls options that add inertia, the camera coasts to a stop rather than stopping instantly on mouse release. Requires every frame.

Going deeper.

You now have a living scene: objects orbit, the camera responds to input, and the simulation advances at the same rate regardless of frame rate. The next natural question is: what exactly is a mesh, and how does the GPU know what shape to draw?

L03, Geometry and Material Basics opens the hood on BufferGeometry: the typed arrays of vertex positions, normals, and UV coordinates that get uploaded to the GPU, and the material that decides how the GPU shades each fragment. You will hand author a small custom geometry, which will make every future BoxGeometry or SphereGeometry feel concrete rather than magical.

Before then, spend time with the orbit controls and the hierarchy:
Try adding a second planet at a different orbital radius and speed, with its own moon. Notice how little code you add.
Add a faint GridHelper or AxesHelper  to make the coordinate system visible, the three colored axes are X (red), Y (green), Z (blue).
Call on each frame and console.log it for a few seconds. Watch the numbers change as the hierarchy animates. This is the fastest way to internalize the difference between local and world space.

The deeper you understand L02's concepts, the less mysterious everything that follows will be. Every camera, every light, every interactive object, every animation clip, all of it is Object3D nodes, local transforms, and a loop that advances by time.


Part 7. Geometry And Material Basics.

Geometry and Material Basics.
Opening the hood: A mesh is typed array attributes uploaded to the GPU plus a material that decides how they shade.

Tier: Novice Lesson handle: Build a custom BufferGeometry from raw typed arrays (positions + indices + normals), render it with both an unlit and a lit material, and explain why the unlit one looks flat and the lit one needs normals and a light to show form. Inspect vertex count and attribute layout.

Intuition.

In L01 you learned that Three.js needs a Scene, a Camera, and a Renderer. In L02 you learned how objects live in a transform hierarchy and how the render loop drives animation. Both lessons treated a mesh as a black box, something you create with and hand to without thinking about what's inside.

This lesson opens that box.

Think of a mesh like a hand puppet. The geometry is the wire armature under the fabric, it defines the shape in pure numbers: where each corner sits in 3D space, how corners connect into triangles, and which direction each surface faces. The material is the fabric itself, it defines what the surface looks like: its color, how it reacts to light, whether it's shiny or matte. The mesh is the act of pulling the fabric over the armature so they travel together as one object.

Without a material the armature has no appearance. Without an armature the fabric has no shape to wrap around. You always need both, and Three.js always keeps them separate so you can swap either one independently.

The armature analogy goes deeper. Real armatures are made of discrete rods meeting at joints. GPU geometry is made of discrete triangles meeting at vertices. Everything you see in a 3D app, a character, a planet, a coffee cup, is an illusion built from flat triangles. The GPU can only draw triangles. Your job as a developer is to describe those triangles in a format the GPU understands, and that format is a flat array of numbers called a buffer.

What's actually happening.

The GPU's data model.

When you call, Three.js issues WebGL draw calls. WebGL is a thin JavaScript binding over OpenGL ES. At its core, a draw call says: "here is an array of vertex data in GPU memory; draw triangles from it."

The GPU has its own memory (VRAM), separate from the JavaScript heap. Before drawing anything, Three.js must upload your geometry data from the CPU into VRAM. A BufferGeometry is Three.js's representation of that data on the CPU side before (and after) the upload. Once it is on the GPU, the CPU copy is technically redundant, the GPU works from its own copy.

BufferAttribute: one typed array, one semantic.

A BufferGeometry holds a dictionary of attributes. Each attribute is a THREE.BufferAttribute wrapping a typed array (almost always a Float32Array for positions/normals/UVs, or a Uint16Array/Uint32Array for indices). The attribute also carries an item size, how many numbers constitute one logical element.

The three attributes every lit mesh needs:

There is also a special index buffer that is not an attribute but a separate list of integers. Each integer references a vertex by its position in the attribute arrays. Three consecutive indices define one triangle.

Indexed vs. non indexed geometry.

Imagine a quad (two triangles sharing an edge). It has 4 unique corner positions but 6 vertex entries if you list each triangle's vertices in order:

With an index buffer you store each unique position only once and reference it by number:

For a quad the savings are modest. For a dense sphere mesh with tens of thousands of triangles, shared vertices can cut memory and GPU fetch cost by 30, 50%. More importantly, indexed geometry enables the GPU's post transform cache: if two triangles share vertex index 42, the GPU may reuse the already transformed result rather than recomputing it.

The tradeoff: every vertex must carry identical attributes at the shared point. If you need a hard crease, where two faces meeting at an edge have different normals, you cannot share that vertex. You must duplicate it with different normal values. This is why a cube exported from a DCC tool may have 24 vertices rather than 8: each corner is split into 3 copies, one per face, each with a face perpendicular normal.

What a normal actually is.

A vertex normal is a unit vector (length exactly 1.0) pointing away from the surface at that vertex. It is not derived from the geometry at render time, it is authored data, part of the buffer you upload.

The lighting model inside the fragment shader does this, roughly:

is highest (1.0) when the surface faces the light head on, zero when it's perpendicular, and clamped to zero when it faces away. Without normals that dot product is undefined, the shader has no idea which way the surface faces. MeshBasicMaterial sidesteps this entirely by ignoring normals and lighting; MeshStandardMaterial requires them.

Smooth shading vs. flat shading comes down to what normals you store:
Smooth normals: average the face normals of all triangles sharing a vertex. The result is a normal pointing "between" those faces. The shader interpolates it across the triangle, creating the illusion of a curved surface even though the geometry is faceted.
Flat normals: every vertex in a triangle gets the same normal, the geometric face normal of that triangle. At a shared edge two triangles will have different normals, so you cannot share those vertices; you must duplicate them. The result looks faceted because the shading snaps at each edge.

calculates smooth normals for you from the position data. Understanding why it produces the results it does, including why it sometimes looks wrong at hard creases, is the payoff of this lesson.

MeshBasicMaterial vs. MeshStandardMaterial.

MeshBasicMaterial is the simplest possible material. Its fragment shader outputs a flat color (or texture sample) with no lighting calculation whatsoever. It does not need normals, does not respond to lights, and is effectively zero cost in lighting terms. It looks like a cartoon sticker pasted onto geometry, useful for debug visualization, UI elements, or stylized art, but it gives no sense of volume.

MeshStandardMaterial is Three.js's physically based rendering (PBR) material. It implements a metalness/roughness workflow based on the same math used in film and game production. It does need normals. It does need lights (or an environment map) to produce anything other than black. When properly set up it produces realistic variation in brightness across a surface, highlights, shadows between creases, and color that shifts with viewing angle on metallic surfaces. The full PBR story is L05; here you use it just enough to see the difference normals make.

The Mesh binding.

creates a scene object that carries references to both. Three.js passes both to the WebGL program at draw time. Crucially:
The same geometry can be shared by multiple meshes with different materials.
The same material can be shared by multiple meshes with different geometries.
Both are mutable after construction, you can swap mesh.material at runtime.

This separation is not just conceptual elegance; it maps directly to how GPUs work. Geometry data lives in vertex buffers; material parameters live in uniform variables or textures. They are uploaded through different mechanisms and cached differently.

The workflow (copy this).
Plan your shape on paper. Draw the vertices and label them 0, 1, 2. Number each triangle and write its three vertex indices.
Allocate your Float32Arrays. positions needs entries. normals needs the same. uvs needs. The index array needs entries (Uint16Array is fine for fewer than 65,535 vertices; use Uint32Array beyond that).
Fill the arrays. Populate positions first. Compute or hand author normals. Fill UVs if you need textures.
Create the BufferGeometry. Wrap each array in a THREE.BufferAttribute with its item size, then set them on the geometry:
Add a light if you plan to use a lit material. MeshStandardMaterial without a light renders solid black.
Create both materials and two meshes side by side. Position them so you can compare. Unlit on the left, lit on the right.
Inspect the geometry. Log geometry.attributes and geometry.index to the console. Check vertex count with geometry.attributes.position.count.
Call computeVertexNormals as an experiment. On your hand authored normals shape, call it and watch the lighting change. Understand why.
Toggle wireframe. Set on one mesh to see the triangle structure.

Produce the artifact.

The deliverable is a complete, self contained HTML file you can open in a browser. It creates a diamond shape (an octahedron like quad diamond) from raw typed arrays, renders it twice, once unlit, once lit, and logs geometry internals to the console. Read every comment; the comments are the lesson.

What you should see.

When you open this file in a browser, you will have two diamonds rotating side by side:
Left (unlit, MeshBasicMaterial): A flat, uniform cyan shape. Every pixel on the surface is the same color. As it rotates you can tell it is spinning, but you cannot perceive the curvature or depth, it looks like a sticker. This is because MeshBasicMaterial outputs the raw color value with no modification from geometry or lights.
Right (lit, MeshStandardMaterial): The same shape with visibly different brightness on each face. Faces pointing toward the sun are bright; faces turning away darken. You can see volume, the shape reads as a 3D object. This difference is entirely the work of the normal vectors and the lighting equation.

The translucent white wireframe overlaid on the right mesh shows the triangle topology, eight triangles, six vertices.

Open the browser console and inspect the logged output, six unique positions in the buffer., twenty four index values divided by three., computeVertexNormals created the normal attribute automatically., six vertices times three floats., same size; one normal vector per vertex., eight triangles times three indices.

Experiment 1: flip to wireframe.

Change to on unlitMaterial. The left diamond becomes a wire cage. This is the most direct way to see triangle topology, and it works even without a normal or a light, because MeshBasicMaterial is just outputting the fragment color on every rasterized pixel regardless.

Experiment 2: enable flat normals.

Uncomment the block. A third diamond appears. Compare its shading to the smooth normal version. Notice that:
The edges between faces are sharp, each face has a distinct, uniform brightness.
The flat normal version has entries in its position array (non indexed), versus 6 in the indexed smooth version.
Both look correct for their intended purpose. Which you choose depends on whether the surface is meant to read as smooth or faceted.

Experiment 3: remove the lights.

Comment out the and lines. The unlitMesh is completely unchanged, it never needed lights. The litMesh goes black. This makes viscerally clear why materials and lights are inseparable concepts: the material's shader has a lighting equation that takes light data as input. No input, no output.

Experiment 4: examine a built in primitive.

After your custom geometry, add:

A box has 6 faces no 4 vertices = 24 vertices (not 8). Those extra 16 are duplicates at the edges, each carrying a different face normal. Three.js's built in geometries handle this split automatically, but now you understand why a box needs more than 8 vertices even though it only has 8 corners.

Pitfalls.
Black lit mesh, no error.

Symptom: MeshStandardMaterial mesh is solid black, no console errors.

Cause: No lights in the scene (or lights added after the first render frame, which is fine, but zero lights = zero illumination).

Fix: Add at least one AmbientLight or DirectionalLight. As a quick debug sanity check, temporarily swap to MeshBasicMaterial, if that shows color, the geometry is fine and the issue is lighting.
Wrong winding order, faces appear invisible.

Symptom: Some faces of your hand authored geometry seem missing. Rotating the object reveals they are visible from the inside but not the outside.

Cause: Three.js (and WebGL) defaults to back face culling. Triangles whose vertices appear clockwise from the camera's point of view are discarded as "back facing." If you accidentally wind a triangle the wrong way, it vanishes from the front.

Fix: Either correct the vertex order in your index array (counter clockwise = front facing by default), or temporarily set to render both sides. DoubleSide costs roughly double the fill rate for those triangles, so it is a debug tool rather than a permanent solution for most geometry.
computeVertexNormals called before setIndex.

Symptom: Normals look wrong, the mesh looks smoothed when it should be faceted, or vice versa.

Cause: computeVertexNormals uses the index buffer to determine which faces share each vertex. If called before setIndex, it operates on a non indexed interpretation of the position array, treating each set of three consecutive positions as a separate triangle with no shared vertices. The resulting normals will be flat per triangle rather than smoothed.

Fix: Always call setIndex and before calling computeVertexNormals.
Normals not re computed after modifying positions.

Symptom: You animate or modify vertex positions (e.g., morphing), but lighting looks wrong, normals no longer match the deformed surface.

Cause: Normals are pre computed data, not derived at draw time. Moving positions does not automatically update normals.

Fix: After modifying geometry.attributes.position.array, set, then call again (which also sets internally). Note that this is a CPU operation every frame, for real time morphing, consider doing normal computation in a shader.
Uint16Array overflow.

Symptom: Geometry looks corrupted or missing faces on dense meshes.

Cause: Uint16Array can only store values 0, 65,535. A geometry with more than 65,535 vertices and a Uint16Array index buffer will silently wrap around, producing garbage triangles.

Fix: Use Uint32Array for index buffers on meshes with more than 65,535 vertices. Three.js will accept either; WebGL requires the OES element index uint extension for 32 bit indices, which is universally supported in modern browsers but worth knowing about.
Forgetting itemSize on BufferAttribute.

Symptom: Geometry renders scrambled or the console throws "attribute 'position' has wrong itemSize."

Cause, the second argument is mandatory and must match the semantic. Positions are 3, normals are 3, UVs are 2. If you pass the wrong value Three.js will interpret the array incorrectly, treating float groups as different logical records.

Fix: Double check the item size: 3 for any XYZ vector, 2 for UV pairs, 1 for the index buffer.
Shared geometry mutated unexpectedly.

Symptom: You change a property on one mesh's geometry and another mesh changes too.

Cause: Both meshes share the same BufferGeometry instance. Mutations, including computeVertexNormals, modify the underlying typed arrays in place.

Fix: If you need independent copies, call before assigning to the second mesh. If sharing is intentional (to save memory), be deliberate about which mutations are safe.

Terms used.

BufferGeometry, Three.js's GPU facing geometry container. Holds a dictionary of BufferAttributes and an optional index buffer. Corresponds directly to WebGL vertex buffer objects (VBOs).

BufferAttribute, A Float32Array (or similar typed array) plus metadata: item size, normalized flag, draw mode. Wraps one semantic channel of vertex data.

Attribute, A named data channel associated with each vertex. The three canonical attributes for lit geometry are position, normal, and uv. Custom attributes (e.g., color, tangent, skinWeight) extend this list.

Index buffer, An array of integers (typically Uint16Array or Uint32Array) listing vertex indices in triangle order. Enables indexed geometry, which shares vertices across triangles.

Indexed geometry, Geometry where vertices are defined once and referenced by index. More memory efficient than non indexed when vertices are shared between triangles.

Non indexed geometry, Geometry with no index buffer. Each group of three entries in the position array defines one triangle with no sharing. Required when adjacent faces need different normal values at their shared edge.

Vertex normal, A unit vector (length = 1.0) stored per vertex, encoding which direction the surface "faces" at that point. Used by lighting shaders to compute diffuse and specular contributions.

Smooth normals, Normals computed by averaging the face normals of all triangles sharing each vertex. Produces a shading that reads as a curved, continuous surface.

Flat normals, Normals equal to the geometric face normal of the triangle, the same for all three vertices of that triangle. Produces faceted, polygonal shading with visible seams at edges.

Winding order, The order (clockwise or counter clockwise) in which a triangle's vertices are listed, as seen from the camera. Three.js and WebGL use counter clockwise = front facing by default.

Back face culling, The GPU optimization of discarding triangles whose winding order indicates they face away from the camera. Normally desirable (halves the fragment work for closed meshes); can cause surprises with hand authored geometry or two sided surfaces.

MeshBasicMaterial, An unlit material. Outputs a flat color or texture sample with no lighting calculation. Does not read normals.

MeshStandardMaterial, A physically based, lit material using a metalness/roughness workflow. Requires vertex normals and at least one scene light (or environment map) to produce meaningful output.

Wireframe, A rendering mode that draws only the edges of triangles, not filled faces. Useful for visualizing topology and vertex count.

computeVertexNormals, A BufferGeometry method that derives smooth vertex normals from position and index data by averaging face normals. Modifies or creates the normal attribute in place.

Face normal, The geometric normal of a triangle: the cross product of two of its edge vectors, normalized. Perpendicular to the triangle's plane.

Post transform cache, A GPU optimization that caches the result of vertex shader execution keyed on vertex index. Allows shared indexed vertices to be transformed only once rather than redundantly for each triangle that references them.

Going deeper.

You can now hand author geometry and explain every number in the buffer. The natural next question is: how do surfaces get color, texture, and realistic variation in how they reflect light? That is the domain of lighting types and shadow maps.

Next up, L04: Lighting and the Shadow Model. Three.js ships five light types, each simulating a different physical source. More importantly, real time shadows are not a free byproduct of lighting, they require a separate render pass from the light's point of view, writing a depth map that the main pass consults. L04 teaches you how to configure that pipeline, debug the classic artifacts (shadow acne, peter panning, hard shadow edges), and understand why every shadow casting light multiplies your render workload.

If you want to go sideways before proceeding: explore Three.js's built in geometry classes (SphereGeometry, TorusKnotGeometry, LatheGeometry) and inspect their attribute layout in the console using the same technique you used here. Notice how SphereGeometry's vertex count scales with its widthSegments and heightSegments parameters, that is the polygon density tradeoff you will encounter in every real project.


Part 8. Lighting And The Shadow Model.

L04, Lighting and the Shadow Model.
Light is free; shadows cost a render pass: every shadow casting light re renders the entire scene from its own point of view, so understand what you're buying before you turn shadows on.

Tier: Novice Lesson handle: Light a scene with a directional light plus fill, enable shadow maps, and tune the shadow camera frustum and bias until shadows are crisp without acne or peter panning. Explain the cost of each shadow casting light and why the shadow camera must tightly bound the scene.

Intuition.

Stand outside on a sunny day. The sun is so far away that every ray of light hitting you is traveling in almost exactly the same direction, parallel, wall to wall. That is a directional light: it has a direction but no position in the ordinary sense, and it lights everything in the scene equally regardless of distance. Your shadow on the pavement is sharp and consistent because the light source is effectively infinite.

Now hold a flashlight. The light radiates outward from a point, dimming with distance. That is a point light. Angle the flashlight so it only illuminates a cone in front of you, now it is a spot light. Finally, walk into a room painted white: even without a direct light source, diffuse bounced light fills the room from all directions. Three.js cannot compute that bounce cheaply in real time, so it fakes it with an ambient light or a hemisphere light, a constant (or sky/ground gradient) term added to every surface regardless of angle.

Shadows are where the illusion gets expensive. Your eye knows a shadow exists because light physically cannot reach a surface occluded by another object. The GPU has no such physical knowledge. Three.js fakes it with a shadow map: before drawing the scene you see on screen, it renders the entire scene one more time from the light's point of view, recording depth values (how far each visible fragment is from the light) into a texture. When the main render happens, every fragment checks: "is the distance from me to the light greater than what the shadow map says the light could see at this angle?" If yes, the fragment is in shadow.

That one extra render from the light perspective is the core cost. Two shadow casting lights means two extra render passes. Ten lights means ten extra passes before your real frame even begins.

What's actually happening.

The lighting equation.

Three.js uses a per fragment Phong/Blinn Phong or PBR (physically based) lighting model depending on the material. Each direct light contributes to the final color by evaluating:

where N is the surface normal and L is the direction toward the light. Surfaces facing away from the light (dot product ≤ 0) receive zero contribution from that light. The ambient term bypasses this math and simply adds a constant color to everything, it represents indirect light that has bounced so many times it arrives from all directions at roughly equal intensity.

Light types and their shadow cameras.

DirectionalLight uses an orthographic shadow camera because its rays are parallel, the frustum is a box, not a pyramid. SpotLight uses a perspective frustum matching its cone angle. PointLight must look in all six directions (a cube map), which means six depth render passes instead of one, it is the most expensive shadow casting light by a wide margin.

The shadow map pipeline in detail.
Depth pre pass from the light: Three.js temporarily sets the renderer's camera to the light's shadow camera, renders all objects with using a simple depth material, and writes the resulting depth values into light.shadow.map (a WebGLRenderTarget containing a depth texture).
Main render pass: The fragment shader for each lit material samples the shadow map. It converts the current fragment's world position into the light's clip space, reads the stored depth at that UV coordinate, and compares. If the fragment is farther from the light than the stored depth (plus a small bias), it is shadowed.
PCF filtering (Percentage Closer Filtering): By default Three.js samples the shadow map multiple times at neighboring texels and averages the binary shadow test, producing soft shadow edges without a full penumbra calculation. The renderer's shadowMap.type property controls this (PCFSoftShadowMap is the quality friendly default; BasicShadowMap is hard edged; VSMShadowMap is variance based).

Two render passes per shadow casting light: one to record depth from the light, one to compare against it.

Shadow camera frustum and why it must be tight.

The shadow camera does not see the whole world, it only sees what fits inside its frustum. For a DirectionalLight:

This frustum maps onto the shadow map texture. If the frustum is enormous (say, left/right = ±500) but your scene only occupies a 10 unit cube at the center, you are wasting most of the shadow map's texels on empty space. Each texel now represents a large region of the world, and shadows will appear blocky, the classic "low resolution shadow" artifact.

The fix is to tightly bound the frustum to the scene. Measure your scene's extent and set the frustum just large enough to contain every shadow casting object. The tighter the frustum, the more texels per world unit, the crisper the shadow.

Shadow map resolution.

light.shadow.mapSize.width and light.shadow.mapSize.height control the pixel dimensions of the depth texture (must be powers of two, verify current Three.js docs for exact caps). Doubling the resolution quadruples the texture memory and increases the depth pass fill cost. A tight frustum is almost always a better first investment than a higher resolution, because it improves quality without touching memory or fill rate.

Shadow acne and the bias fix.

Shadow acne (also called "self shadowing") appears as dark bands or stippling on surfaces that should be lit. It happens because of floating point precision: a fragment's depth from the light, when sampled from the shadow map, is slightly different from the depth stored during the shadow pass. The surface sees itself as "behind" its own depth value and incorrectly considers itself shadowed.

The fix is light.shadow.bias, a small offset subtracted from the stored depth before comparison, effectively pushing the shadow slightly away from surfaces. A typical starting value is to for a directional light. Too large and you get the opposite problem.

Peter panning.

Peter panning is the artifact where shadows detach from their casters, the shadow of a box floats visibly above the floor as if the object is hovering. This is the over correction: the bias is too large, pushing the shadow so far back that it separates from the contact point. The fix is to reduce the bias. Tune it as the minimum value that eliminates acne without producing peter panning. This is a manual iterative process; there is no universal correct value.

light.shadow.normalBias is a complementary control that offsets the comparison along the surface normal rather than along the light direction, it is more geometrically principled and sometimes lets you use a smaller bias value.

Why global illumination is not free.

Real light bounces off every surface and illuminates every other surface. In a physically correct renderer this is called global illumination (GI). Three.js cannot compute GI in real time, the per pixel lighting model only accounts for direct light reaching a surface from each light source. The consequence:
The underside of objects is completely black unless you add fill lights or an ambient term.
Color bleeding (a red wall casting red light onto a white ceiling) does not happen automatically.
Soft area shadows from large light sources require workarounds.

The standard Three.js workarounds are: ambient/hemisphere light for the flat fill, RectAreaLight for soft area lighting (no shadows), and pre baked lightmaps or environment maps (L05) for the illusion of bounced light.

The workflow (copy this).

Follow these steps in order. Each step has a verification checkpoint before you move on.

1. Set up the renderer for shadows

Do this once, before the render loop. Verify: no console errors.

2. Add a directional light and position it

Verify: your scene is visibly lit from one direction.

3. Add a fill light (no shadows)

A fill light is typically an ambient or hemisphere light at low intensity that prevents the shadow side from going pure black.

Sky color (top/lit direction) and ground color (bottom/unlit direction) let you tint the ambient gradient to match your environment, blue sky above, warm earth below. Verify: shadowed surfaces have a non black color.

4. Enable shadow casting and receiving

All three flags must be set. Verify: a shadow appears on the floor beneath the mesh.

5. Tune the shadow camera frustum

Add a CameraHelper to visualize it while debugging:

Verify: the shadow camera frustum tightly wraps your scene. The helper box should not be much larger than the area where shadow casters live.

6. Set shadow map resolution

Start at 1024 no 1024 for development. Increase only if you still see blocky shadows after tightening the frustum. Verify: shadow edges are smooth or acceptably sharp.

7. Tune bias to eliminate acne and peter panning

Test with both a flat floor (easy) and sloped geometry (harder). Verify: no stippling on lit surfaces; shadow makes contact with the caster's base.

8. Confirm cost with renderer.info

Each shadow casting light adds render calls. Check the number before and after enabling castShadow on the light to see the impact. Verify: you understand what the extra passes cost.

Produce the artifact.

Below is a complete, runnable scene that demonstrates all the concepts above. Drop this into an HTML file with a tag, or into a Vite/webpack project.

What to observe and tweak.
Comment out and watch the call count drop, you can see the removed depth pass.
Deliberately inflate the shadow camera frustum to ±50 and see shadow quality degrade without touching mapSize.
Set and look for acne on the pillar's vertical face and the floor near the box.
Set and watch the box shadow detach (peter panning).
Change renderer.shadowMap.type to THREE.BasicShadowMap to see hard shadow edges; compare with PCFSoftShadowMap.
Add a second DirectionalLight with and watch renderer.info.render.calls jump by the same amount it jumped the first time, confirming the linear cost.

Pitfalls.
Forgetting.

Symptom: Moving the light's target programmatically has no effect; the shadow direction does not change.

Why: sun.target is a plain Object3D. Three.js only updates its world matrix if it is in the scene graph. Without, the target stays at the origin with a stale matrix.

Fix: Always after creating a DirectionalLight.
Shadow camera frustum left at defaults.

Symptom: Shadows are blocky even at 2048 no 2048. Increasing resolution helps only a little.

Why: The default directional light shadow camera frustum is often quite large. A large frustum spreads the fixed shadow map texels over a huge area.

Fix: Add a CameraHelper, visualize the frustum, and shrink it until it just contains your scene. This almost always produces a bigger quality gain than doubling the map resolution.
castShadow / receiveShadow flags not set.

Symptom: Shadows either do not appear at all, or objects do not receive them.

Why: Three.js does not add objects to the shadow pass unless explicitly told to. This is a performance opt in, not a default.

Fix: Set on every mesh that should block light, on every surface that should show a shadow, and on the light.
updateProjectionMatrix not called after frustum changes.

Symptom: You change sun.shadow.camera.left but the shadow map does not change.

Why: The projection matrix is cached. Changing properties on the camera object does not automatically recompute it.

Fix: Call after any frustum property change.
Using PointLight shadows by default.

Symptom: Performance tanks with two or three lights enabled for shadows.

Why: A point light casts shadows in all six directions, requiring six depth render passes per frame, six times the cost of a directional light shadow. It also uses a cube shadow map, which is more memory intensive.

Fix: Ask whether you actually need omnidirectional shadows. A spot light with a wide cone gives you one pass instead of six. A directional light is best when the light source is distant.
mapSize not a power of two.

Symptom: Artifacts or warnings in some WebGL implementations.

Why: Shadow map textures are traditionally expected to be powers of two (128, 256, 512, 1024, 2048, 4096). Non power of two sizes may work on modern hardware but are not universally safe.

Fix: Always use power of two dimensions. Check current Three.js docs for any platform specific caps.
Acne on transparent or double sided materials.

Symptom: Transparent objects (alpha 1) show severe shadow acne, or the back face of a double sided material acnes.

Why: The shadow depth pass writes depth for the front face. When the main pass tests the back face of a double sided material, it compares against the wrong depth value.

Fix: For double sided materials, use normalBias aggressively. For transparent objects, consider whether they should cast shadows at all ( for glass). There is no perfect fix, it is a fundamental limitation of the shadow map technique.
Lights left at full intensity without fills.

Symptom: One side of every object is lit correctly; the other side is pure black, which looks physically wrong.

Why: Real time lighting only computes direct illumination. There is no bounce.

Fix: Add a HemisphereLight or AmbientLight at low intensity (0.2, 0.5) as a fill. Think of it as faking the indirect bounce that would exist in reality.

Terms used.

Ambient light, A light that contributes a constant color to every surface regardless of angle or distance. It approximates the overall indirect illumination in an environment without computing actual bounced light.

Hemisphere light, An ambient style light with two colors: one applied to surfaces facing "up" (sky direction), one to surfaces facing "down" (ground direction). Produces a richer fill than a flat ambient.

Directional light, A light with parallel rays and no position, modeled after a distant source like the sun. Uses an orthographic shadow camera.

Point light, A light radiating in all directions from a position in space, with optional distance based attenuation. Shadow maps require six passes (a cube map).

Spot light, A light emanating in a cone from a position, with inner and outer cone angles and attenuation. Uses a perspective shadow camera matching the cone.

Shadow map, A depth texture rendered from the light's point of view. Used during the main render pass to determine which fragments are in shadow.

Shadow camera, The camera Three.js uses internally during the shadow depth pass. Its frustum determines the region of the scene captured in the shadow map.

Shadow frustum, The volume of space the shadow camera can see. Objects outside it cannot cast or receive shadows correctly.

castShadow, Per object flag that opts a mesh into the shadow depth pass. Also the flag on a light that enables shadow map generation.

receiveShadow, Per object flag that opts a mesh into shadow testing during the main render pass.

Shadow acne, Self shadowing artifact appearing as stippled dark bands on lit surfaces, caused by floating point precision mismatch between the depth pass and the main pass.

Peter panning, Artifact where a shadow detaches from its caster's contact point, caused by an over large shadow bias.

shadow.bias, A scalar offset applied to shadow depth comparisons to reduce acne. Negative values push the shadow away from the surface.

shadow.normalBias, A bias applied along the surface normal rather than the light direction; often more robust than bias alone for sloped geometry.

PCF (Percentage Closer Filtering), A technique that samples the shadow map at multiple neighboring texels and averages the binary shadow test, producing softer shadow edges without a full physical penumbra.

mapSize, The pixel dimensions of the shadow map texture. Higher values give more shadow detail at the cost of more GPU memory and fill time.

renderer.info.render.calls, A live counter of draw calls issued per frame, useful for measuring the cost of shadow passes.

Global illumination (GI), Light that has bounced off surfaces and illuminates other surfaces indirectly. Not computed in real time by Three.js; approximated with ambient lights, lightmaps, and environment maps.

Attenuation, The falloff of light intensity with distance, applicable to point and spot lights. Directional lights have no attenuation.

CameraHelper, A Three.js debug utility that draws a wireframe representation of any camera's frustum into the scene, including the shadow camera.

Going deeper.

You now understand how Three.js lights the scene and how shadow maps work under the hood. A few natural next investigations:

Experiment with RectAreaLight. It produces soft, realistic area lighting with no shadow support. See the Three.js RectAreaLightHelper and RectAreaLightUniformsLib. Understanding why it cannot cast shadows (there is no single point of view to render from) reinforces the shadow map mental model.

Study VSMShadowMap. Variance shadow maps store depth mean and variance, allowing true texture filtering and smoother shadows, but they have their own artifacts (light bleeding). Switching renderer.shadowMap.type lets you compare directly.

Read about lightmaps. For static geometry, baking indirect illumination and contact shadows into a UV unwrapped texture sidesteps the real time cost entirely. Tools like Blender's bake system produce these. They are sampled in Three.js via material.lightMap.

Profile with the browser's GPU performance tools. Open Chrome DevTools, go to Performance Enable hardware acceleration, and use WebGL inspector extensions to see shadow pass duration independently. This concretizes what "one extra render pass" actually costs on your target hardware.

Bridge to L05, Textures and PBR. The next lesson replaces flat colored MeshStandardMaterial with texture maps (albedo, normal, roughness, metalness) and adds image based lighting (IBL) via an environment map. IBL is the highest quality, cheapest to run approximation of global illumination in Three.js, and understanding the lighting model from this lesson is exactly the foundation you need to reason about why IBL looks better than ambient while still being a pre computed approximation.


Part 9. Textures And Pbr Materials.

Textures and Physically Based Rendering.
Surface truth: A convincing material tells the GPU exactly what a surface is made of, not just what color it is.

Tier: Intermediate Lesson handle: Build a convincing PBR material stack, base color, normal, roughness, metalness, AO, on a model, add an environment map for image based lighting, and get color management right so the result is neither washed out nor crushed.

Intuition.

Imagine you are trying to fake a rusted iron bolt sitting on a wooden table. You have two options.

Option A: You paint it yourself. You mix the colors, you decide where the sheen goes, you manually decide which pixels look metallic and which look matte. That is the old fashioned Phong/Blinn approach: the artist bakes the lighting into the texture and the shader follows simple formulas.

Option B: You hand the GPU a dossier on the material's physical properties and let it simulate light mathematically. You say: "The base color of this bolt is rust orange. These pixels are metallic, these are not. The surface is rough here, smooth there. There are microscopic dents here that I encoded as a normal map." The GPU does the rest, it figures out how a specific light from a specific angle would behave on that specific surface. That is PBR: Physically Based Rendering.

The power of Option B is that it stays correct across different lighting environments. The same PBR iron bolt will look wrong in the dark and convincing in the sun, because it is using real light math. The same Phong bolt will look great in one scene and completely flat in another, because the lighting was baked in by the artist's hand.

Textures are the data delivery mechanism for that dossier. Each texture channel answers a different physical question about the surface. Your job in this lesson is to assemble that dossier correctly and tell Three.js how to interpret each piece of it.

What's Actually Happening.

Textures: Pixels Mapped to Geometry.

A texture is a 2D image whose pixels get stretched, compressed, and projected onto the triangles of a mesh. The mapping is defined by UV coordinates, a pair of floats per vertex, ranging from to, that say "this vertex corresponds to this point in the image." When the rasterizer fills in a triangle between vertices, it interpolates UVs across the surface and samples the texture at each pixel.

TextureLoader is Three.js's async image loader. It returns a Texture object that acts as a GPU side reference. The actual image data is uploaded to VRAM as a texture unit the first time the renderer encounters it.

load is non blocking, it fires off the image fetch and returns a Texture immediately. The scene will render with a black placeholder until the image arrives. For guaranteed load order, use the callback form or loadAsync.

UV Wrapping and Repeat.

Out of the box, UVs are expected to stay in. If they go outside that range, the wrapping mode decides what happens:
THREE.ClampToEdgeWrapping, stretches the edge pixel infinitely. Good for decals.
THREE.RepeatWrapping, tiles the texture. A UV of maps to the start of the second tile. Good for surfaces like wood planks or brick.
THREE.MirroredRepeatWrapping, tiles but flips every other tile. Hides the seam.

You can also set to scale how many times the image tiles across the mesh.

wrapS controls horizontal wrapping (the U axis), wrapT controls vertical (the V axis).

Filtering and Mipmaps.

When a textured surface is far from the camera, many texels map to the same screen pixel. Without mitigation, you get shimmering aliasing as the camera moves, the GPU is sampling a different texel each frame. The fix is mipmaps: a precomputed pyramid of progressively halved copies of the texture (full becomes half becomes quarter becomes eighth.). The GPU picks the mip level that is closest to a 1:1 texel to pixel ratio.

Three.js generates mipmaps automatically for power of two textures when (the default). Non power of two textures cannot have mipmaps and fall back to linear filtering, which can look blurry.

Minification filter (texture.minFilter), used when a texel is smaller than a pixel (surface is far away):
THREE.LinearMipmapLinearFilter, trilinear filtering, samples two mip levels and blends. Default and recommended.
THREE.NearestFilter, no blending. Pixel art look, or use when you deliberately want crisp aliasing.

Magnification filter (texture.magFilter), used when a texel is larger than a pixel (surface is very close):
THREE.LinearFilter, bilinear interpolation between adjacent texels. Smooth.
THREE.NearestFilter, nearest texel, blocky and sharp.

Anisotropic Filtering.

Trilinear filtering still blurs textures that are viewed at a steep angle, think a brick floor stretching to the horizon. Anisotropic filtering samples the texture along the axis of greatest perspective distortion, dramatically sharpening those surfaces. The anisotropy property controls how many samples are taken along that axis. Higher is sharper but costs more.

Always query the renderer for the hardware maximum rather than hardcoding a number.

The PBR Maps.

MeshStandardMaterial is Three.js's PBR implementation. It uses the metalness/roughness workflow, which is the industry standard (glTF uses it, Substance Painter defaults to it). Here is what each map does:

ORM packing (Occlusion / Roughness / Metalness in R/G/B channels of a single image) is a common texture atlas optimization, one GPU texture fetch instead of three.

Color Space: The Most Underrated Pitfall.

This is where most beginners lose hours. The core problem: the human eye is not linear. We perceive brightness on a curve. Display manufacturers account for this with gamma encoding: images stored on disk (JPEGs, PNGs from Photoshop) are encoded in sRGB, which is a gamma corrected color space that looks correct on screens.

But shaders do math in linear light, because adding two lights should double the brightness, a linear operation. If you feed an sRGB texture directly into a linear shader without decoding it first, the colors are doubly brightened: the texture was already brightened for display, and then the shader applies its own linear math on top. The result looks washed out and pale.

The rule:
Color data that humans authored (albedo, emissive) is sRGB and must be decoded to linear before lighting math.
Non color data (normal, roughness, metalness, AO, displacement) was authored in linear space and must NOT be decoded.

In Three.js (r152 and later), color management defaults are tuned correctly. You declare the color space on a per texture basis:

On the output side, you need the renderer to re encode linear results back to sRGB before writing to the screen:

Without this, the final image will look dark and desaturated, you are sending linear values to a display that expects sRGB.

Tone Mapping.

Even with correct color spaces, HDR lighting (image based lighting where environment maps contain light intensities beyond 0, 1) will blow out highlights, pixels will clip to white. Tone mapping is a curve that compresses the full HDR range down to the 0, 1 range a display can show.

Three.js ships with several tone mapping operators:
NoToneMapping, raw linear output, blows out highlights.
LinearToneMapping, a simple scale, better than nothing.
ReinhardToneMapping, physically derived, rolls off highlights softly.
ACESFilmicToneMapping, the film industry standard; adds a filmic S curve that enhances contrast and saturation. This is usually the right choice.
AgXToneMapping, newer, handles highly saturated colors better than ACES.

toneMappingExposure is a pre tonemapping multiplier. Think of it as the camera's exposure setting. is neutral, doubles the brightness before the curve.

Environment Maps and Image Based Lighting (IBL).

Point lights and directional lights can only simulate simple, direct illumination. Real environments have light bouncing from every surface, a chrome ball in a forest reflects the trees, the sky, the ground. Image based lighting (IBL) captures a full panoramic photo of a real environment (or a rendered one) and uses it as an omnidirectional light source.

The environment map format Three.js uses is an HDRI (High Dynamic Range Image), typically loaded as a or file using RGBELoader (for ) from. The image is then converted to a PMREMGenerator (Pre filtered Mip mapped Radiance Environment Map), a version of the cubemap pre convolved for different roughness levels. Rough surfaces need a blurred version of the environment; smooth surfaces need the sharp version. PMREM precomputes these blurred mips so the shader can sample them cheaply.

scene.environment is the shortcut that applies the IBL to every material in the scene that has. You can override per material with material.envMap.

The Workflow (Copy This).
Set up the renderer output before anything else:
Load the environment map and assign it to scene.environment. Without IBL, PBR materials look flat even if technically correct.
Load each texture with TextureLoader, using loadAsync or so you know when everything is ready:
Set color spaces immediately after loading, before assigning to the material:
Set anisotropy on any texture that will be seen at glancing angles (especially floor/ground textures):
Construct the material and wire up all maps:

When using a packed ORM texture, Three.js reads the correct channel for each map automatically: AO from red, roughness from green, metalness from blue.
Check that geometry has UV2 for the AO map. aoMap reads from the second UV set (uv2). Most loaders handle this, but hand built geometry needs it explicitly:
Tune exposure and material scalars visually. roughness and metalness are multipliers, setting them to means "trust the map fully." Dialing them down lets you globally darken or lighten the effect.

Produce the Artifact.

Below is a self contained scene that places a sphere with a full PBR stack in an IBL environment. Fill in your own texture paths. The sphere is a good test subject because its continuous curvature exercises every map simultaneously.

What to verify:
The sphere should show environment reflections on smooth/metallic areas.
Rough areas should show a blurred version of the environment.
Crevices in the AO map should appear darker even where no direct light hits.
Normal map should show surface micro detail that reads as 3D bumps under the IBL.
Remove temporarily, the scene should visibly darken. That is the bug you are protecting against.
Remove tone mapping, bright reflection highlights should blow out to white. That is what ACES is fixing.

Pitfalls.

Washed out / pale colors.

Cause: You forgot. The texture was sRGB encoded, but the shader treated it as linear, so it applied a second gamma lift on top of the one already baked in. The result is too bright and desaturated.

Fix: Always tag albedo and emissive textures with THREE.SRGBColorSpace immediately after loading.

Dark, flat, desaturated output.

Cause: renderer.outputColorSpace is not set to THREE.SRGBColorSpace. The renderer is outputting linear values to a display that expects sRGB, so the display applies a gamma curve that darkens everything.

Fix: Set once when constructing the renderer.

Normal map looks inverted (dents look like bumps).

Cause: Normal map was baked for DirectX convention (Y axis inverted relative to OpenGL/WebGL). Three.js uses OpenGL convention.

Fix: Negate the Y component. Or re export the texture with the correct convention from your baking tool.

AO map has no visible effect.

Cause: The geometry does not have a second UV set (uv2). aoMap reads from uv2, not uv.

Fix: for simple cases, or ensure your exporter bakes a second UV channel. Check that.

Environment map is loaded but materials look flat (no reflections).

Cause 1: You forgot. Adding an envmap texture to the scene's background does not automatically use it for lighting.

Cause 2: metalness is and roughness is. A fully rough, non metallic material will not show sharp reflections, it will show a diffuse IBL contribution which is subtle. Test with to see a mirror like reflection, then tune toward your target values.

Mipmaps not generating / blurry at distance.

Cause: You are using a non power of two texture (e.g., 1000 no 1000 instead of 1024 no 1024). WebGL 2 supports NPOT textures but with restrictions, mipmaps may not generate correctly.

Fix: Use power of two dimensions for all textures (512, 1024, 2048, 4096). Resize in Photoshop/GIMP before export.

Performance: too many texture units.

Cause: Each map (albedo, normal, roughness, metalness, AO) is a separate texture bind. On a scene with many different materials, you can hit the hardware limit on simultaneous texture units per draw call.

Fix: Pack maps into channels as ORM (Occlusion/Roughness/Metalness) to reduce three binds to one. This is standard practice and why most texture sets ship an ORM atlas.

The scene renders black until textures load.

Cause: is fire and forget; the mesh is added before textures arrive.

Fix: Use with await, or the callback form of load, so you add the mesh only after the material is fully populated. Three.js will re use the same Texture object once it arrives, so the material updates automatically, but the object must exist in the scene by then to be rendered.

toneMappingExposure has no effect.

Cause: renderer.toneMapping is set to THREE.NoToneMapping. Exposure is only applied when a tone mapping operator is active.

Fix: Set any tone mapping operator (e.g., ACESFilmicToneMapping) before adjusting exposure.

Terms Used.

Albedo / Base Color
The raw diffuse color of a surface under neutral white light with no shadows baked in. "Albedo" and "base color" are used interchangeably in PBR workflows.

Anisotropic Filtering
A texture sampling technique that takes multiple samples along the axis of greatest perspective distortion to sharpen textures seen at glancing angles.

AO Map (Ambient Occlusion Map)
A grayscale texture that stores precomputed contact shadow approximations, dark in crevices, bright on exposed surfaces. Applied as a multiplier on ambient/indirect light.

Color Space
A specification of how numeric values in a file or buffer map to physical light intensities. The two key ones: sRGB (gamma encoded, for human authored images) and linear (raw light intensity, for shader math).

Displacement Map
A grayscale texture that physically offsets vertices along the surface normal. Unlike normal maps, displacement actually changes the geometry and requires dense subdivision to be visible.

IBL (Image Based Lighting)
Using a panoramic environment image (typically HDRI) as an omnidirectional light source. Captures the full complex lighting of a real or rendered environment.

Metalness
A PBR parameter (0, 1) describing whether a surface behaves as a metal (high) or dielectric/non metal (low). Metals have no diffuse and highly colored reflections; dielectrics have diffuse color and near white reflections.

Mipmap
A precomputed set of progressively halved copies of a texture, used by the GPU to avoid aliasing when a surface is far from the camera.

Normal Map
A texture encoding surface micro geometry as XYZ tangent space directions. The shader uses these to compute per pixel lighting as if the surface had actual bumps, without adding geometry.

ORM Texture
A texture atlas packing Occlusion (R channel), Roughness (G channel), and Metalness (B channel) into a single image to minimize texture fetches.

PBR (Physically Based Rendering)
A shading model that approximates real world light physics. Materials describe physical properties (roughness, metalness) rather than artistic lighting choices.

PMREM (Pre filtered Mip mapped Radiance Environment Map)
A version of a cubemap pre convolved at multiple roughness levels, so PBR materials can sample the correct blurriness for any roughness value without expensive per frame convolution.

Roughness
A PBR parameter (0, 1) describing microscopic surface irregularity. Rough surfaces scatter reflections broadly (matte); smooth surfaces concentrate them (glossy/mirror).

sRGB
A gamma encoded color space standard used by monitors, cameras, and most image files. Values are perceptually linearized, small dark values have high precision, large bright values have lower precision.

Texel
A pixel in a texture (as opposed to a pixel on screen). The GPU maps texels to screen pixels during rasterization.

Tone Mapping
A function that compresses a high dynamic range (HDR) linear image into the 0, 1 range a display can show, while preserving the perception of both shadow detail and bright highlights.

UV Coordinates
Per vertex 2D coordinates in space that define how a 2D texture is projected onto a 3D mesh.

Going Deeper.

Immediate next topics from this lesson:
KTX2 / Basis Universal compressed textures, GPU native compressed formats that stay compressed in VRAM (unlike JPEG/PNG which decompress fully). Three.js's KTX2Loader combined with MeshoptDecoder enables this. If you are loading large PBR texture sets, this is the single biggest memory and load time win available to you.
The MeshPhysicalMaterial, Three.js's extended PBR material adds clearcoat (lacquered wood, car paint), sheen (velvet, fabric), transmission/refraction (glass, water), and iridescence. These are layered on top of MeshStandardMaterial's foundation.
Texture atlases and UV lightmaps, When baking global illumination offline and loading it as a lightmap, you need a second non overlapping UV set. Understanding how to set up and use uv2 for more than just AO maps is the natural extension of this lesson.

Bridge to L06, Loading glTF and Animating Rigged Models:

Everything in this lesson was built by hand: hand loaded textures, manually assembled material properties. In practice, artists deliver files where textures are embedded, PBR properties are declared, and UV sets are already correct. Lesson 6 shows you how to load that asset with GLTFLoader, trust its material declarations (which map directly to what you just learned), and then go further, driving the skeletal animation system that lives alongside the geometry. You will recognize every material property you wired manually here when you inspect gltf.scene in the debugger.


Part 10. Loading Gltf And Skeletal Animation.

L06, Loading glTF and Animating Rigged Models.
From scratch to production assets: Load compressed glTF, play skeletal animations, crossfade between clips, and inspect the loaded scene graph.

Tier: Intermediate Lesson handle: Load a rigged, animated glTF model (Draco compressed with KTX2 textures), play and crossfade between two animation clips through an AnimationMixer driven by delta time, and traverse the loaded hierarchy to recolor a specific sub mesh's material.

Intuition.

Imagine you've been building furniture by carving each piece from raw wood, that's what the last three lessons were: hand authoring BufferGeometry, placing lights, writing materials by hand. It works, and understanding it is essential. But nobody ships a game character by typing vertex coordinates.

Real production assets arrive as files, exported from Blender, Maya, or Houdini, compressed for the web, and loaded at runtime. The file format that won the standards war for the web is glTF (GL Transmission Format). Think of glTF the way you think of JPEG for images: it is not an editor format, it is a runtime delivery format. It is deliberately designed to be as close to "what the GPU needs" as possible, so parsing it is cheap.

Now add animation. A rigged character is like a puppet: it has a mesh (the skin), a skeleton of bones (the rig), and keyframe data that moves the bones through time. Three.js has a full animation system, AnimationMixer, AnimationClip, AnimationAction, that reads this keyframe data and moves skeleton joints on every frame. You drive it with delta time, exactly as you learned in L02.

The concrete analogy: an AnimationClip is a recording of a performance (an actor doing a walk cycle). An AnimationMixer is the playback deck for a single actor. An AnimationAction is pressing Play on one specific recording in that deck, and you can have multiple recordings playing at different volumes at the same time, which is how blending works.

By the end of this lesson, you will:
Understand why glTF plus Draco/Meshopt compression and KTX2/Basis texture compression is the standard delivery pipeline for the web.
Load a glTF model with the correct loader chain (including decoders).
Traverse the resulting scene graph to find and modify a specific sub mesh.
Play animations through an AnimationMixer, drive it with delta time, and crossfade between two clips.
Know the pitfalls that trip up nearly every first time glTF user.

What's Actually Happening.

Why glTF?.

glTF solves a specific problem: 3D content needs to cross the gap from authoring tools to runtime renderers with zero ambiguity and minimal parsing cost. Before glTF, every engine had its own binary format (FBX, OBJ, COLLADA, proprietary blobs) and converters were lossy and fragile.

glTF 2.0 is an open Khronos standard. Its design goals:
JSON descriptor + binary blob. The file is plain JSON describing scene structure, nodes, meshes, materials, and animations. The file is a raw binary buffer containing all vertex data and keyframes. The GPU side layout is described so explicitly that Three.js can map the buffer almost directly to a WebGL buffer object without re parsing it.
PBR by default. The base material model is metalness/roughness PBR (exactly what you learned in L05), so materials round trip faithfully.
Extension system. Compression, transmission formats, and special material types live in versioned extensions, so the core format stays stable.

The two most important extensions for web delivery:

KHR draco mesh compression (Draco): Google's geometry compression. It encodes mesh connectivity and attributes using graph theoretic compression, typically achieving 5, 10 no size reduction on a triangle mesh. The tradeoff is decode CPU cost, Draco decompression runs on load, not on every frame.

KHR meshopt compression (Meshopt): A newer alternative from zeux (author of meshoptimizer). It is faster to decode than Draco and slightly worse compression ratio, making it better for meshes that must load quickly on lower powered devices. glTF can carry both; Three.js supports both.

KHR texture basisu (KTX2/Basis Universal): Normal image formats (JPEG, PNG) must be decoded to raw RGBA and then re encoded by the GPU into its own compressed format (BC, ASTC, ETC, hardware dependent). Basis Universal textures transcode directly into whatever GPU format the current hardware supports, skipping the intermediate RGBA step. This reduces texture memory and upload time significantly. KTX2 is the container format; Basis Universal is the codec inside it.

The Loader Chain.

To load a glTF with these extensions you need:
GLTFLoader, the main loader. Lives in.
DRACOLoader, decodes Draco geometry. Needs a WASM/JS decoder, which you point at a directory of decoder files.
KTX2Loader, decodes KTX2/Basis textures. Also needs a WASM transcoder, and it needs a reference to your WebGL renderer to know which GPU texture format to target.
MeshoptDecoder, decodes Meshopt compressed buffers. A small WASM module you import and attach.

You configure DRACOLoader, KTX2Loader, and MeshoptDecoder on the GLTFLoader instance before calling load.

The glTF Scene Graph.

When completes, its callback receives a gltf object:

gltf.scene is a normal Three.js Object3D tree. Every node in the glTF becomes a THREE.Object3D, THREE.Mesh, THREE.Bone, or THREE.SkinnedMesh depending on what it is. You traverse it exactly as you would any scene graph (L02), with traverse or getObjectByName.

Skinned Meshes and Skeletons.

A SkinnedMesh is a regular mesh where each vertex stores, in addition to position and normal, up to four bone indices and four corresponding weights. The vertex shader blends the bone transforms before computing the final position, this is the "skinning" computation that runs on the GPU every frame.

The skeleton is a tree of THREE.Bone objects. Each Bone is an Object3D with a transform. The AnimationMixer updates bone transforms; the GPU reads them via a uniform texture (a "bone texture") and applies them per vertex.

You do not manually manipulate bones unless you are writing inverse kinematics. The animation system does this for you.

AnimationMixer, AnimationClip, AnimationAction.

AnimationClip, a named, self contained recording. It contains KeyframeTracks, one per animated property. A KeyframeTracks stores timestamps and values for things like (the rotation of a specific bone over time) or (a shape key weight).

AnimationMixer, the playback engine for one object (usually gltf.scene). It updates all active actions when you call. You must call this every frame with the elapsed time in seconds (not milliseconds).

AnimationAction, a handle to one clip playing on one mixer. You get one by calling. The action has state: weight, time scale, loop mode, enabled flag. Important methods, starts playback (or resumes if paused), stops and resets, ramps weight from 0 to 1 over duration seconds, ramps weight from 1 to 0 over duration seconds, convenience: fades this action out while fading the other in, optionally warping time scales to match

When multiple actions are playing simultaneously, their effects are blended additively weighted by their current weight. This is how you get smooth transitions, you don't snap between animations, you crossfade.

The character is always driven by exactly one dominant action; crossFadeTo ramps the outgoing and incoming weights over the fade duration.

The Update Loop.

Nothing moves until you call every frame. This is the same delta time pattern from L02. The mixer accumulates time, advances each active action's internal clock, evaluates all KeyframeTracks at the current time, and writes the results to the affected objects' properties.

The Workflow (Copy This).

1. Install and import the correct loaders.

Three.js ships its loaders under. No separate install needed, they are part of the three package. You also need the Draco decoder files (WASM + JS) served statically, and the KTX2 transcoder files similarly. Both ship inside the three npm package under and. Copy them to your public/static directory so your dev server can serve them.

2. Set up the renderer (required before KTX2Loader).

KTX2Loader needs the renderer to detect GPU capabilities, so set up your renderer first (as in L01).

3. Configure the loader chain.

4. Load the model.

5. Traverse the loaded scene graph.

6. Drive the mixer in the render loop.

7. Implement a crossfade transition.

Produce the Artifact.

Below is the complete minimal example. It assumes:
A file at with two animation clips named and.
Draco decoder files copied to.
KTX2 transcoder files copied to.
A Vite or similar dev server that serves statically.

Where to get a test model.

The Khronos glTF Sample Models repository (on GitHub: KhronosGroup/glTF Sample Models) contains dozens of reference models including animated characters. The Mixamo service (Adobe) provides free rigged, animated humanoid characters that export as glTF. The ReadyPlayerMe avatars export as glTF with standard bone naming.

For a Draco compressed GLB, you can compress any existing GLB using the glTF Transform CLI tool:

Inspect any glTF file visually at gltf.report or in the Babylon.js Sandbox, both are free online tools that show the scene hierarchy, mesh names, and animation clip names, which you need to know before writing your loader code.

Pitfalls.
Forgetting to copy the decoder/transcoder files.

DRACOLoader and KTX2Loader both need WASM binaries served at the path you specify. If you set but your build tool does not copy those files to, you get a silent failure or a cryptic 404. Fix: manually copy the contents of and to your public directory, or write a build plugin to do it automatically.
Not calling before loading.

KTX2Loader must query the renderer for WebGL extension support to know which GPU texture format to transcode into. If you call load before detectSupport, the transcoder does not know the target format and will error. Always call immediately after constructing the loader.
Wrong outputColorSpace on the renderer.

glTF textures that represent color (baseColorMap, emissiveMap) are in sRGB. If your renderer's outputColorSpace is not THREE.SRGBColorSpace, these textures will look washed out. This is the same pitfall from L05 but it is especially visible on loaded models. GLTFLoader sets texture color spaces correctly internally, but the renderer must also be configured to output in sRGB. Check this first if your model looks wrong.
Calling with milliseconds instead of seconds.

returns seconds. If you accidentally pass milliseconds (e.g., from differences), your animations will run at 1/1000 of normal speed, they will appear completely frozen. The fix is always to use THREE.Clock and its getDelta method, which already returns seconds.
Not calling before crossFadeTo.

If you call and walkAction has already played to its end and stopped, its internal time is at the clip's duration and its enabled flag is false. Calling play on it without reset first means it starts from the end, not the beginning. Always call before starting a crossfade to a previously played action.
Sharing materials across sub meshes without cloning.

When GLTFLoader loads a model, multiple Mesh objects in the hierarchy may share the same Material instance (because the glTF file has one material used by many primitives). If you do without cloning, you recolor every mesh that uses that material. The fix is before modifying, as shown in the workflow above.
Searching for clip names without inspecting first.

Clip names come from the authoring tool, they could be, or. does a case sensitive exact match. Log in your load callback before writing any clip lookup code, so you know exactly what strings to search for.
Adding the model to the scene before the loader callback fires.

is asynchronous. If you try to add gltf.scene to your scene outside the callback, before the load completes, you get nothing or undefined. All post load setup (add to scene, traverse, set up mixer, start animations) must happen inside the success callback or in an equivalent using the promise based method.
Skipping shadow setup on SkinnedMesh.

SkinnedMesh shadows require extra care. By default, castShadow is false on loaded meshes. You must traverse and set on every SkinnedMesh and Mesh in the loaded hierarchy (as shown in the workflow). Also note that skinned mesh shadows can be more expensive, each skinned shadow caster re runs the skinning shader during the shadow pass.
Disposing decoders at the wrong time.

DRACOLoader and KTX2Loader hold WASM workers. If you are done loading and want to free those resources, call and after all loads complete. Do not dispose them mid load or before the GLTFLoader is done using them.

Terms Used.

glTF (GL Transmission Format): An open Khronos standard for runtime 3D content delivery. The variant is a binary packed single file combining the JSON descriptor and binary buffer.

GLTFLoader: Three.js's loader for and files. Lives in. Returns a gltf object containing, and.

Draco compression (KHR draco mesh compression): A geometry compression algorithm by Google. Reduces mesh file size 5, 10 no at the cost of a one time decode on load. Requires DRACOLoader and WASM decoder files.

Meshopt compression (KHR meshopt compression): An alternative geometry compression algorithm. Faster decode than Draco, slightly lower compression ratio. Requires MeshoptDecoder.

KTX2 / Basis Universal (KHR texture basisu): A GPU native texture compression format. The KTX2 container holds Basis Universal encoded data that transcodes directly into the GPU's native compressed format (BC7, ASTC, ETC2, etc.) at load time, avoiding the RGBA round trip. Requires KTX2Loader and WASM transcoder files.

SkinnedMesh: A THREE.Mesh subclass where vertex positions are computed by blending bone transforms in the vertex shader. Has a property that holds the bone hierarchy.

Bone: A THREE.Object3D representing a joint in a skeleton. Transformed by the animation system; its matrix is passed to the skinning shader.

Skeleton: The collection of Bone objects that deform a SkinnedMesh, together with their bind pose (rest pose) inverse matrices.

AnimationClip: A named, self contained recording of keyframe data. Contains an array of KeyframeTrack objects, each describing how one property (e.g., a bone's quaternion) changes over time.

KeyframeTrack: A time series of property values, timestamps and corresponding values, for one animated property.

AnimationMixer: The playback engine bound to one root object. Updated via every frame. Evaluates all active actions and writes results to the scene graph.

AnimationAction: A handle representing one AnimationClip playing on one AnimationMixer. Exposes play, stop, fadeIn, fadeOut, crossFadeTo, weight, timeScale, and loop configuration.

Crossfade: The technique of simultaneously fading one action's weight from 1 becomes 0 and another's from 0 becomes 1, producing a smooth transition between two animation clips.

Bind pose (rest pose): The pose the skeleton is in when the mesh was rigged, the reference pose from which bone transforms are computed.

Weight (animation action weight): A 0, 1 scalar on an AnimationAction. When multiple actions are playing, their contributions to each bone transform are blended proportionally to their weights.

gltf.scene: The THREE.Group at the root of the loaded model's node hierarchy. Add this to your scene.

traverse: A method on THREE.Object3D that calls a callback on every node in the subtree, depth first. The standard way to inspect or modify a loaded hierarchy.

glTF Transform: A CLI and library tool for processing glTF files: compressing, resizing textures, optimizing, and converting. Not part of Three.js; a separate open source project.

Going Deeper.

On the glTF format itself: Read the glTF 2.0 specification on the Khronos website. Understanding the JSON structure, especially how nodes, meshes, primitives, accessors, and buffer views relate, makes you a much better debugger when your model loads incorrectly. The gltf transform documentation is also excellent for understanding what optimizations are possible and why.

On the animation system: Three.js's AnimationMixer supports additive animations (playing a "breathing" layer on top of a "walking" layer, each on its own AnimationAction). It also supports morphTarget animations (shape keys / blend shapes), which animate mesh geometry rather than bones. The same AnimationMixer handles both.

On inverse kinematics: The animation system delivers keyframe driven motion. For procedural motion, a hand that reaches toward a target that moves at runtime, you need IK. Three.js does not include an IK solver; common choices are and CCDIKSolver (in the Three.js examples).

On performance with skinned meshes: Skinned meshes are more expensive than static meshes because skinning runs in the vertex shader on every frame. Instancing static props is easy (L08); instancing skinned characters is harder and requires either GPU instancing with custom skinning or baking animations to texture (vertex animation textures, VAT). L08 covers the instancing foundation.

Bridge to the next rung, L07 Raycasting and Interaction: You now have a rich, animated scene populated with real assets. The next problem is making it interactive, when the user clicks on a character, how does Three.js know which one was hit? L07 answers that by casting a ray from the camera through the pointer's NDC coordinates and intersecting it against the scene geometry.

Lesson L06 of 10, Three.js: 3D on the Web


Part 11. Raycasting And Interaction.

Raycasting and Interaction.
Touching the scene: Map 2D pointer input back into 3D space through ray intersection, then keep picking cheap on large scenes.

Tier: Advanced Lesson handle: Implement hover highlight and click select on objects in a scene by casting a ray from the camera through the pointer's NDC position, resolving the nearest intersection, and reacting to it. Then make picking efficient, restrict the candidate set with layers or bounding volumes rather than raycasting the whole scene every move.

Intuition.

Imagine standing in a dark room and shining a laser pointer at the wall. Wherever the laser hits first, that is your selection. Your eye is the camera, the laser leaves from wherever your finger points on a glass panel in front of you (the screen), and the beam travels straight through the room until it strikes something.

That is exactly what Three.js Raycaster does. You give it two things: an origin point (derived from the camera position) and a direction (derived from where your mouse is on the canvas). It fires a mathematical ray into the 3D scene and returns every mesh the ray passes through, sorted from nearest to farthest. You read the first entry, the nearest hit, and that is the object under the cursor.

The glass panel analogy is important for one specific reason: pointer coordinates on the DOM are measured in pixels from the top left corner, but the ray has to be expressed in a coordinate system the camera understands. That coordinate system is called Normalized Device Coordinates (NDC), and converting between them is a two line arithmetic step that trips up almost every beginner. Once you internalize that step, the rest of the API is straightforward.

The advanced part of this lesson is about cost. Every call to is a CPU loop over every mesh in the candidate list, testing the ray against every triangle. For a scene with tens of thousands of triangles, doing that on every mousemove event (which can fire 60+ times per second) is a quick path to a janky app. The second half of this lesson shows you how to reason about that cost and bound it with layers and bounding volume checks.

What's Actually Happening.

The coordinate pipeline, top to bottom.

Before the ray is fired, Three.js needs the pointer position in NDC space, a coordinate system where the center of the canvas is, the top right corner is, and the bottom left is. Your DOM gives you pixel coordinates measured from the top left in event.clientX / event.clientY. The conversion is:

These two numbers are stored in a THREE.Vector2 and handed to. Internally, Three.js does the following:
Unprojects the NDC point through the camera's inverse projection matrix to find a point on the near plane in world space.
Subtracts the camera's world position from that point to get the ray direction.
Normalizes the direction to unit length.
Stores ray.origin (the camera position) and ray.direction.

For a PerspectiveCamera, rays from different NDC positions fan out from a single origin, that is what perspective projection looks like from the inside. For an OrthographicCamera, all rays are parallel; the origin shifts but the direction is constant.

What intersectObjects actually tests.

iterates the list and, for each mesh:
Performs a bounding sphere check first. If the ray misses the sphere, the mesh is skipped entirely, no triangle math.
If the sphere is hit, performs a bounding box (AABB) check.
Only if the box is hit does it proceed to triangle level intersection, testing the ray against every face in the geometry.

The result is an array of Intersection objects, each containing:

The array is sorted by distance ascending, so is always the nearest hit.

The event loop and when to cast.

mousemove fires continuously while the pointer moves, potentially hundreds of times per second on a high DPI display with a fast mouse. Firing a full scene raycast inside the raw DOM handler is wasteful. The standard pattern is:
Store the NDC position in mousemove.
Re cast inside requestAnimationFrame, once per frame, from the stored position.

This means you never raycast more than once per rendered frame, regardless of how many mousemove events fired between frames.

Hover vs. click.

Hover is maintained with a reference to the "currently hovered" object. On each frame:
If the nearest hit is different from the stored hover target, un highlight the old one and highlight the new one.
If there is no hit, clear the hover target.

Click is simpler: listen for pointerdown (or click), cast once at that instant, and react to the nearest hit.

Drag.

Drag requires tracking a hit point across frames, not just a hit object. The typical approach is:
On pointerdown, cast and store the intersection point and a reference plane (a THREE.Plane aligned to the camera or world).
On pointermove, cast against the plane (not the meshes) to find the new world position.
Move the dragged object by the delta between the new and old positions.

Casting against a plane is nearly free because is pure arithmetic, no triangle iteration.

The Workflow (copy this).

Setup, do once:
Create a THREE.Raycaster instance at module scope.
Create a THREE.Vector2 at module scope to hold the current NDC position.
Add a pointermove listener on the renderer's domElement. Inside it, compute NDC and store it, do nothing else.
Add a click listener on the renderer's domElement for click select.

Per frame, do inside requestAnimationFrame:
Call to rebuild the ray from the stored NDC.
Call, pass only the objects you actually want to be pickable.
Read if the array is non empty.
Compare to the currently hovered object. Apply or remove the highlight material accordingly.
Render the scene as normal.

Optimization, apply when needed:
Use raycaster.layers to filter which objects participate in raycasting at all, objects on non matching layers are skipped before any geometry test.
Keep a dedicated pickableObjects array rather than passing the full scene; skip terrain, skyboxes, particle systems, and anything else that should never be selected.
For high poly meshes, add simplified invisible "proxy" meshes at the same position and assign them to the pick layer; cast against the proxy, highlight the real mesh.
Use (check current docs for availability) to bail after the first hit rather than testing all candidates.

Produce the Artifact.

The complete interactive demo below covers hover highlight, click select, and a drag example. Read every comment, they are load bearing.

Save this as and open it in a browser (or serve it with ). You should see five blue boxes. Hover any box, it turns light blue. Click it, it turns orange and you can drag it across the floor. Click empty space to deselect.

What to study in this artifact.
The pointermove handler stores coordinates only. The raycast is in animate.
Each mesh has userData.originalMaterial so material restoration is reliable regardless of how many state changes occurred.
The pickableObjects array excludes the floor. The floor is never a candidate, so its geometry is never tested, even though it is much larger than the boxes.
The drag plane cast (ray.intersectPlane) is arithmetic only. No geometry loop.
Selected state takes priority over hover state in the material logic. The ordering of the if guards enforces this.

Pitfalls.
Raycasting inside pointermove instead of the animation loop.

Symptom: The app feels slow and stuttery even with few objects. CPU spikes visible in the performance profiler correlating with mouse movement.

Cause: pointermove can fire much more frequently than requestAnimationFrame. If you call intersectObjects inside the handler, you may cast dozens of times between rendered frames, computing results that are immediately overwritten.

Fix: Store the NDC coordinates in pointermove. Cast in animate, once per frame. The fix is two lines.
Forgetting to flip the Y axis when computing NDC.

Symptom: Hover and click register in the wrong place, the highlight appears on the wrong object, or on an object below the cursor instead of above it.

Cause: The DOM measures Y from the top of the element downward. NDC Y grows upward. The signs are opposite.

Fix: The Y conversion is, with a leading negative. Double check this line every time you write it from scratch.
Using scene.children as the candidate list.

Symptom: Raycasting hits lights, cameras, helpers, or the floor unexpectedly. Or the selection is slower than expected because giant geometry is always tested.

Cause: scene.children includes everything in the scene, DirectionalLight, AmbientLight, GridHelper, terrain meshes, etc. Lights and helpers have no geometry, but terrain and floor meshes do, and they add to the triangle count.

Fix: Maintain a dedicated pickableObjects array and populate it deliberately. Only push meshes that should actually be selectable. This is arguably more important than any other optimization.
Sharing a material across meshes and mutating it.

Symptom: Hovering one box changes the color of all boxes. Clicking one box turns all of them orange.

Cause: assigns the same material object to every mesh. When you do, you are mutating the shared object, which affects every mesh that references it.

Fix: Either call when assigning to each mesh (so each has its own instance), or swap between separate material objects  rather than mutating or in place. The demo uses the swap approach because it is cleaner and avoids allocation during the animation loop.
when you do not need it.

Symptom: Picking works correctly but is unexpectedly slow on a scene with many grouped objects.

Cause: traverses the full subtree of every object in the list. If your objects list contains groups that themselves contain hundreds of child meshes, every child is tested.

Fix: Pass false for the recursive flag whenever your pickable objects are flat meshes without relevant children. Only use true when you genuinely need to pick into a glTF model's node hierarchy (such as selecting individual parts of a car model). Even then, be aware of the cost.
The drag offset is missing, the object snaps to the cursor center.

Symptom: When you start dragging, the object jumps so that its origin is exactly under the cursor, rather than staying where you grabbed it.

Cause: You moved the object to the plane intersection point directly, without subtracting the offset between the cursor hit and the object center.

Fix: At pointerdown, compute. On pointermove, set. The demo shows this pattern exactly.
Raycasting against a high poly mesh every frame.

Symptom: The scene has a 500k triangle character model. Adding hover to it drops the frame rate significantly even though the character is the only pickable object.

Cause: Triangle level intersection is O(n) in the number of faces. At 500k triangles with a near miss (the ray hits the bounding sphere but misses the bounding box, or hits the box but misses all faces), Three.js still iterates a large fraction of the triangles.

Fix (preferred): Create a low poly invisible proxy mesh, a box, capsule, or convex hull, that roughly covers the character. Add the proxy to the pickable list instead of the character. When the proxy is hit, highlight the character. The proxy might have a few dozen triangles versus hundreds of thousands.

Fix (alternative): Use a THREE.Box3 or THREE.Sphere and manually test before delegating to intersectObjects. This gives you a coarse early out without authoring a proxy mesh.
NDC computed relative to the window instead of the canvas element.

Symptom: Picking works perfectly when the canvas fills the entire window, but breaks when the canvas is inset, inside a panel, or does not start at (0, 0) of the page.

Cause: Using instead of normalizing relative to the canvas element's bounding rect.

Fix: Always call and subtract rect.left / rect.top before dividing by rect.width / rect.height. This works regardless of where the canvas lives on the page.
Raycaster layer mismatch, objects exist but are never hit.

Symptom: You added objects to a specific layer with and set, but intersectObjects returns an empty array.

Cause: By default, every Object3D is on layer 0. Calling replaces the active layer, it does not add to it. If you set the mesh to layer 2 but the camera is still on layer 0, the camera culls the mesh from rendering. Conversely, if the raycaster is set to layer 2 but the mesh is on layer 0, the raycaster ignores it.

Fix: Understand that layers is a bitmask. enables only bit n and clears all others. adds bit n without clearing others. For the raycaster, means "only test objects on layer 2." Make sure the mesh uses the matching bit. The camera's layer mask controls rendering visibility separately from raycasting, they are independent bitmasks.

Terms Used.

NDC (Normalized Device Coordinates)
A coordinate system where the visible canvas maps to the range on both X and Y. Center is. Used as the universal intermediate step between pixel space and the 3D world.

Raycaster
A Three.js utility that constructs a mathematical ray from a camera and an NDC position, then tests that ray for intersection against a list of 3D objects. Lives in THREE.Raycaster.

Ray
A mathematical construct: an origin point plus a normalized direction vector. Extends infinitely in the direction from the origin. The ray underlying a Raycaster is accessible as raycaster.ray.

Intersection
An object returned by intersectObjects. Contains object, distance, point, face, faceIndex, uv, and (for instanced meshes) instanceId. The array is sorted by distance ascending.

Bounding Sphere / Bounding Box (AABB)
Coarse volumes that enclose a mesh. Raycasting tests these first as cheap early outs before iterating triangles. Raycaster uses them automatically; you can test them manually via Sphere.intersectsRay or Box3.intersectsRay for custom pipelines.

Picking
The act of selecting or identifying a 3D object through user input, typically a pointer event. "Object picking" and "raycasting" are often used interchangeably in the Three.js community.

Proxy Mesh
A simplified, typically invisible mesh placed at the same location as a complex mesh. Raycasting is performed against the proxy; the result is used to highlight or interact with the real mesh. Dramatically reduces per frame pick cost on high poly assets.

Drag Plane
A THREE.Plane defined at runtime to support drag operations. The pointer is cast against the plane (cheap arithmetic) each frame during a drag, rather than against scene geometry (expensive triangle test).

Layer (Object3D.layers)
A bitmask (0, 31) controlling which cameras render an object and which raycasters test it. Setting raycaster.layers to match specific bits restricts picking to only the objects on those layers, providing a coarse but essentially free filter before any geometry test.

firstHitOnly
A property on Raycaster (check current docs for availability and exact behavior) that tells the raycaster to stop testing after the first hit rather than collecting all intersections. Saves triangle test work when you only ever care about the nearest result.

userData
A plain object on every Object3D, reserved for application level data. Nothing in Three.js reads or writes userData by default. Used here to store each mesh's original material reference so it can be restored after hover/select.

Going Deeper.

From here, where to look:
OrbitControls + raycasting: Three.js's OrbitControls and custom pointer handlers compete for the same events. Study how to conditionally suppress OrbitControls when a drag is in progress ( during drag, re enable on pointerup).
DragControls: Three.js examples include DragControls, a higher level utility that handles the drag plane logic for you. Read its source after building your own drag, you will understand every line.
Instanced picking: InstancedMesh hit testing returns intersection.instanceId. Study how to read and write the per instance color or transform matrix for hover/select on instanced geometry, it is a different pattern from per mesh material swapping.
BVH acceleration: The library (community) replaces Three.js's default triangle iteration with a Bounding Volume Hierarchy. For large meshes or many pickable objects, it can make raycasting orders of magnitude faster. Well worth understanding conceptually.
Touch and pointer events: The demo uses pointermove / pointerdown, which unify mouse and touch. Test on a touch device, the NDC calculation is identical but multi touch introduces new state management challenges.

Bridge to L08: You now know how to measure and react to what's in the scene interactively. The next rung asks: what happens when the scene itself gets large? L08, Performance: Draw Calls, Instancing, Culling, LOD, teaches you to measure where the GPU/CPU budget is actually going using renderer.info, and to apply instancing, frustum culling, and level of detail strategies to hit a frame budget. Raycasting cost (covered here) is one line item in that budget; the next lesson gives you the full accounting system.


Part 12. Performance Draw Calls Instancing Culling Lod.

Performance: Draw Calls, Instancing, Culling, LOD.
Measure first, optimize second: a scene bottlenecked by 10,000 draw calls needs different surgery than one bottlenecked by 40 million triangles, and renderer.info tells you which.

Tier: Advanced Lesson handle: Take a scene that renders thousands of repeated objects naively and cut its draw calls dramatically with InstancedMesh (or merged geometry), add LOD swaps for distant objects, and verify the win by reading renderer.info and frame timing before and after, diagnosing whether the bottleneck is CPU draw call bound, vertex bound, or fill rate bound.

Intuition.

Picture a chef cooking 500 identical omelettes for a banquet. Option A: crack an egg, cook it, plate it, return to the kitchen, 500 trips. Option B: crack all eggs into a bowl, cook one giant batch, divide it. Option B wins not because the cooking takes less time, but because the overhead of each trip (walking, waiting for the pan to reheat, plating setup) dominated the total time. The omelettes themselves were never the bottleneck.

A draw call is that trip. Every time your CPU tells the GPU "draw this mesh with this material at this position," it issues a draw call. The GPU can process geometry at blistering speed, but the CPU has to set up state, binding buffers, uploading uniforms, validating shader programs, for every single call. That setup cost is nearly constant regardless of whether the mesh has 12 triangles or 12,000. So 10,000 separate trees rendered one at a time mean 10,000 trips, each paying the full setup tax, even if every tree is identical.

The fixes follow the same logic as the chef's Option B:
Instancing: "Draw this one mesh 10,000 times with these 10,000 different transforms in a single call." One trip, 10,000 omelettes.
Geometry merging: Bake all the separate meshes into one big buffer. One trip again, but with less per instance flexibility than instancing.
Frustum culling: Don't cook omelettes nobody ordered. Skip objects that aren't visible from the camera.
LOD (Level of Detail): Use a rough sketch instead of a sculpture for objects far away. You save triangles, not draw calls, but vertex processing is the other bottleneck you hit after draw calls are tamed.

The professional discipline underlying all of this is the same: read the instruments before pulling any lever.

What's Actually Happening.

The draw call pipeline in detail.

Each frame, Three.js walks the scene graph and emits one WebGL draw call per visible mesh per material. Before the GPU can do anything, the CPU must:
Bind the vertex buffer (VAO/VBO) for this mesh's geometry.
Activate the shader program, switching programs is especially expensive; the GPU driver may need to recompile or re link state.
Upload uniforms, position, normal matrix, material properties, light data.
Issue the draw command (gl.drawElements or gl.drawArrays).

The GPU then runs the vertex shader for every vertex and the fragment shader for every covered pixel. Steps 1, 3 are pure CPU side overhead. On a mid range desktop running at 60 fps you have roughly 16 ms per frame; driver overhead alone can consume a fraction of a millisecond per call, meaning draw call counts in the thousands eat the entire budget before the GPU has painted a single pixel.

The magic number is not fixed. What the CPU can submit per frame depends on driver, platform, and complexity of state changes. On WebGL (which has a notoriously high per call cost compared to Vulkan or Metal), aim for draw calls in the low hundreds to stay comfortably real time. Verify against your actual target hardware.

renderer.info.

Three.js exposes a live counter at renderer.info.render:
calls, draw calls issued this frame. This is your primary draw call diagnostic.
triangles, total triangles submitted. High here ( 1, 2 million on mobile, 10, 20 million on mid desktop) suggests a vertex/geometry bottleneck.
programs, compiled GLSL programs. Each unique material variant compiles to a separate program; program switches between draws are the most expensive state change.
memory.geometries and memory.textures, GPU side allocations. Useful for leak detection (see L10).

renderer.info resets each frame only if you call before rendering, or Three.js may do it automatically depending on your version. Check the source if numbers look stale. Always verify current docs.

InstancedMesh.

THREE.InstancedMesh takes a single BufferGeometry and a single Material and renders it N times in one draw call. Each instance's transform is stored in a per instance attribute buffer (instanceMatrix) uploaded to the GPU as a floating point array. The vertex shader reads the instance's column of that matrix and applies it in addition to the camera/projection matrices.

You set individual transforms via:

Per instance color is also possible via and mesh.instanceColor.

The GPU uploads all 10,000 matrices as one attribute buffer; the vertex shader reads them in a single draw. One draw call, 10,000 objects. The CPU cost drops from 10,000 no setup to 1 no setup.

Constraint: every instance shares the same geometry and the same material. If instance A is red and instance B is blue, you either use instanceColor, encode a color in the matrix buffer yourself, or accept two separate InstancedMesh objects (still far fewer draw calls than 10,000 individual meshes).

Geometry merging.

When objects are not identical, different geometries, same material, you can merge them into one BufferGeometry using. This bakes all vertex data into one buffer and issues a single draw call. You lose the ability to cull or transform individual pieces at runtime, so use it for truly static scenery.

Frustum culling.

Three.js performs CPU side frustum culling automatically for every Mesh whose frustumCulled property is true (the default). Before each draw call, it checks whether the mesh's bounding sphere intersects the camera frustum. If not, the draw call is skipped entirely.

This is free performance for large scenes with many objects, but only works well when bounding volumes are accurate. If you modify geometry in a shader or deform it at runtime, you must call to update the cached bound, or culling will be wrong.

InstancedMesh culling is coarser: Three.js checks the entire instance collection against the frustum, not individual instances. If even one instance is visible, all 10,000 are submitted. For very large instance sets spread across the map, this can be a problem. The fix is to split the InstancedMesh into spatial tiles, or to implement per instance culling yourself by zeroing out off screen instance matrices (setting their scale to zero, which collapses them to a point with zero area).

Level of Detail (LOD).

THREE.LOD is a container that holds multiple meshes at registered distance thresholds and switches between them as the camera moves:

Three.js calls automatically during. Each threshold is in world space units.

LOD saves triangles and vertex shader invocations, not draw calls (each LOD level is still one draw call). That's the right tool once draw call count is under control but triangle budgets are still blowing up.

Overdraw and fill rate.

Fill rate is the GPU's capacity to shade pixels. If many transparent or overlapping layers are drawn over the same pixel, the fragment shader runs multiple times per pixel. This is overdraw. On fill rate limited hardware (mobile GPUs especially), heavy overdraw can cap frame rates even when draw calls and triangle counts look reasonable.

Diagnose overdraw by rendering the scene with an additive blending debug material: bright spots mean many layers stacking. Mitigations: sort opaque objects front to back (Three.js does this automatically for opaque materials), reduce large transparent quads, and avoid unnecessary post processing passes that re shade the full screen.

Texture and VRAM budgets.

A 4096 no 4096 RGBA texture uncompressed takes 64 MB of GPU memory. Load ten of those and you have consumed 640 MB, more than many mobile GPUs offer. The symptom is stuttering as the driver evicts and re uploads textures.

Mitigations:
Use compressed texture formats (Basis Universal / KTX2, covered in L6) to reduce VRAM footprint by 4, 8 no.
Generate mipmaps (, the default) so the GPU samples smaller mips for distant objects, improving both VRAM cache utilization and visual quality.
Share textures across materials rather than duplicating them.
Keep renderer.info.memory.textures in view while loading assets.

The Workflow (copy this).

Step 0, Establish a baseline you can measure.

Before touching a line of optimization code, build the naive version and record numbers. Without a baseline, "it's faster" is an opinion.

Also use the browser's built in performance tools:
Chrome DevTools Performance tab: record a few seconds, look at the "Frames" row. If frame time exceeds 16 ms (for 60 fps), expand to see whether the CPU or GPU is the bottleneck. Long JS tasks = CPU bound. Short JS, long GPU = GPU bound.
Chrome: confirms hardware acceleration is active.
For WebGL specific GPU timing, look into the EXT disjoint timer query webgl2 extension (check browser support before using).

Record your baseline: draw calls, triangles, and frame time (ms). Write it down. Everything you do next gets compared to this.

Step 1, Identify the bottleneck type.

Resist the urge to apply all optimizations at once. Apply one, measure, repeat.

Step 2, Replace repeated Mesh objects with InstancedMesh.

Find every place you loop and create multiple meshes from the same geometry + material:

Replace with:

Record new renderer.info.render.calls. You should see a collapse from thousands of calls down to a handful.

Step 3, Add LOD for distant objects.

For any object type where high poly detail is wasted at distance, create two or three geometry variants:

Note: combining LOD with InstancedMesh requires a custom approach (Three.js does not have a built in InstancedLOD). One pattern is to maintain multiple InstancedMesh objects, one per LOD tier, and each frame sort instances into tiers by distance, updating the instance buffers. This is more code but achieves both instancing and LOD simultaneously.

Step 4, Merge static geometry.

For purely static, non interactive scenery that shares a material (ground decor, rubble, etc.):

Step 5, Verify frustum culling is working.

Add a helper to visualize which objects are culled. A quick diagnostic: count objects whose flag Three.js sets to false during the render loop. Alternatively, check that your bounding spheres are up to date after any deformation:

For InstancedMesh, if you want per instance culling, set a given instance's scale to zero when it is behind the camera:

Step 6, Record the after numbers and write them down.

If the improvement is less than expected, re profile. The bottleneck may have shifted. Moving from 3000 draw calls to 14 might reveal that a shadow pass still issues its own draw calls (shadow maps render the scene a second time, see L4). Check renderer.shadowMap.enabled and castShadow on your InstancedMesh; shadow rendering respects instancing, so it should also collapse.

Produce the Artifact.

Build a scene with 5,000 floating cubes and measure the difference. Copy this skeleton, fill in the sections, and record your before/after numbers.

What to do:
Set. Open the page. Record FPS, draw calls, triangle count.
Set. Reload. Record the same numbers.
Open DevTools Performance. Record 3 seconds in each mode. Compare the CPU time consumed by the render loop.
In the instanced version, orbit the camera far from the central sphere. Watch renderer.info.render.triangles drop as the LOD swaps in lower poly versions.
Bonus: modify the LOD thresholds (60, 150) and observe the visual pop. Find the minimum thresholds that look acceptable while maximizing triangle savings.

Your artifact is the before/after table: fill it in.

Pitfalls.

Pitfall 1, Optimizing before measuring.

Mistake: Instancing everything in a scene where draw calls are 50, and the real bottleneck is a 10,000 triangle uncompressed character model loaded 20 times.

Fix: Always read renderer.info first. If calls is under a few hundred and frame time is high, the bottleneck is elsewhere, vertex count, texture size, or fill rate. Apply the right tool.

Pitfall 2, Forgetting.

Mistake: You call setMatrixAt to animate instance transforms every frame, but instances don't move.

Fix: After any call to setMatrixAt or setColorAt, you must flag the buffer dirty:

Three.js will not re upload the buffer to the GPU unless it is marked dirty. This is a deliberate performance optimization, uploading large buffers every frame when nothing changed is expensive.

Pitfall 3, Instancing with a material that uses object unique uniforms.

Mistake: You instance 1,000 objects but each needs a unique emissiveIntensity. You try to set it per instance on the shared material, but it's a uniform; changing it affects all instances.

Fix: Encode per instance variation as a vertex attribute. Three.js's instanceColor is the clearest example. For custom per instance data, add a custom attribute to the InstancedBufferGeometry and read it in a custom shader. Alternatively, accept multiple InstancedMesh objects grouped by visual variant, even 10 instanced groups beats 1,000 individual meshes.

Pitfall 4, Shadow maps doubling your draw calls.

Mistake: You reduce draw calls to 20 using instancing, but frame time barely improves because shadows are still being rendered naively.

Fix: Shadow maps render the scene from the light's perspective, another full render pass. InstancedMesh is shadow aware when on the instanced mesh; Three.js handles it correctly in one shadow pass draw call. If you are using merged geometry, shadows also merge. But if some objects are not participating in instancing, their shadow calls still accumulate. Check calls with temporarily to isolate shadow pass cost.

Pitfall 5, LOD popping is jarring.

Mistake: LOD thresholds too close to the camera cause visible geometry swaps ("popping") the player can see clearly.

Fix:
Push the threshold farther out where angular size is small enough that detail loss is imperceptible.
Crossfade LODs using or a dithering technique (requires a custom shader).
Use Three.js's LOD.autoUpdate and to ensure LOD evaluates every frame; if autoUpdate is false and you forget to call update, all instances show the same LOD level regardless of distance.

Pitfall 6, Merged geometry can't be partially culled.

Mistake: You merge 500 rocks spread across a 1 km map. Their merged bounding sphere covers the whole map, so frustum culling never rejects the merged mesh, even when only 5 rocks are visible, the GPU processes all 500.

Fix: Split large merged meshes into spatial tiles (e.g., 8 no 8 grid of chunks). Each tile has a modest bounding sphere and is correctly culled when off screen. This is the same strategy used by terrain systems and open world engines.

Pitfall 7, renderer.info.render.calls includes the shadow pass.

The calls counter accumulates across all render passes in a single frame, including shadow maps. When you see unexpectedly high call counts, disable shadows temporarily  to isolate scene geometry draws from shadow draws.

Pitfall 8, Animating instance matrices every frame is expensive at scale.

Mistake: You update setMatrixAt for all 50,000 instances every frame, even those that aren't moving.

Fix: Only update dirty instances. Keep a dirty flag per instance and only call setMatrixAt for those that changed. Re upload the buffer once at the end:

Terms Used.

Draw call
A single command from the CPU to the GPU to render a mesh. Carries setup overhead (buffer binding, uniform upload, state validation) that is largely constant regardless of mesh size. High draw call count saturates the CPU command submission pipeline.

renderer.info
A live diagnostic object on the Three.js WebGLRenderer that tracks per frame counters: render.calls (draw calls), render.triangles, render.frame, and memory statistics like memory.geometries and memory.textures. Essential first read when diagnosing performance.

InstancedMesh
A Three.js object that renders one geometry N times in a single draw call by storing per instance transform data in a GPU buffer attribute (instanceMatrix). Also supports per instance color via instanceColor.

instanceMatrix
A THREE.InstancedBufferAttribute holding a 4 no 4 matrix per instance, stored as a flat Float32Array. Must be marked after changes before Three.js re uploads it.

Geometry merging
Combining multiple separate BufferGeometry objects into one, using, so they can be rendered in a single draw call. Suited for static, non individually culled scenery.

Frustum culling
Skipping the draw call for any object whose bounding sphere does not intersect the camera's view frustum. Three.js performs this automatically per Mesh when (default). Saves CPU draw call submission cost for off screen objects.

Bounding sphere / bounding box
Geometric proxy volumes used for fast intersection tests. Must be recomputed  after programmatic geometry modification, or culling produces incorrect results.

LOD (Level of Detail)
A technique that swaps a high polygon mesh for a lower polygon version at a registered distance threshold, reducing vertex shader work for distant objects. Three.js provides THREE.LOD which handles the swap automatically during.

Overdraw
Rendering multiple layers of fragment shader output on the same pixel, multiplying fill rate cost. Common with transparent materials and large overlapping quads. Diagnosed with additive blending debug materials.

Fill rate
The GPU's capacity to shade pixels per second. Fill rate bottlenecks manifest as high GPU utilization with low triangle counts, typically from overdraw, heavy fragment shaders, or high resolution with MSAA.

VRAM (Video RAM)
GPU side memory for textures, geometry buffers, framebuffers, and shader programs. Exhausting VRAM causes stuttering as assets are evicted and re uploaded. Tracked via renderer.info.memory.

Shader program
A compiled GPU program consisting of a vertex and fragment shader. Program switches between draw calls are among the most expensive state changes. The number of active programs is visible via renderer.info.programs.length.

instanceMatrix.needsUpdate
A flag that tells Three.js the InstancedBufferAttribute content has changed and must be re uploaded to the GPU. Setting it to true triggers a gl.bufferData or gl.bufferSubData call on next render. Essential for animated instanced scenes; forgetting it means transforms appear frozen.

Spatial tiling / chunking
Dividing a large scene into a grid of spatial cells, each renderable as a separate draw call with its own bounding volume. Enables per chunk frustum culling where a single merged mesh would never be culled. Standard in open world terrain rendering.

Going Deeper.

Where to go next on draw calls: Study the WebGL/WebGPU command buffer and how multi draw extensions (when available) push the batching further. Look into three mesh bvh (by gkjohnson) for acceleration structures that speed up raycasting and can assist custom culling on large scenes.

Texture compression: L5 introduced textures; for large scenes, revisit KTX2 + Basis Universal and understand how it cuts VRAM by 4, 8 no without visible quality loss at distance.

Profiling tools: Explore Spector.js (a WebGL frame inspector) for GPU level draw call inspection, and the Chrome GPU DevTools for frame timing breakdown. These give visibility below what renderer.info exposes.

Shadow optimization: L4 covered shadow maps at an introductory level. Now that you can measure shadow pass cost separately, explore CascadedShadowMaps (a community add on) and shadow distance clipping to reduce the per frame shadow render cost.

The bridge to L9: Once draw calls, triangle counts, and VRAM are under control, the remaining gains come from custom render pipelines, post processing passes, custom GLSL shaders, and render targets. L9 drops you below the Three.js material abstraction into direct GPU programming, where you control exactly what the fragment shader computes on every pixel.


Part 13. Post Processing And Custom Shaders.

L09, Post Processing and Custom GLSL Shaders.
Below the API: Multi pass compositing through render targets and hand written GLSL shaders.

Tier: Expert Lesson handle: Build a multi pass EffectComposer chain (base render + bloom + antialiasing) AND author a custom ShaderMaterial with animated uniforms, then inject custom GLSL into a built in material via onBeforeCompile.

Intuition.

Picture a Hollywood film that shoots footage on set (the raw 3D render), then passes that footage through a colour grade suite, then adds a lens flare layer, then compresses for streaming. Each step reads the previous output as its input image and writes a new one. Nobody touches the original actors again, everything downstream is pixel manipulation.

Three.js post processing works exactly that way. Instead of drawing straight to the screen, you draw to an off screen texture called a render target. You then run a series of passes, each of which reads that texture, applies a pixel shader, and writes to the next render target in the chain. The last pass writes to the actual canvas. The chain is managed by EffectComposer.

Now picture writing your own lens. Instead of choosing from a catalogue of Hollywood filters, you write a short program that runs once per pixel and says "I want this pixel to be the colour red, offset by 0.03 UV units to the left, multiplied by a sine wave of elapsed time." That program is a GLSL fragment shader, the GPU runs it in parallel across every pixel simultaneously.

These two ideas, compositing passes and custom shaders, live at the same level of the stack. A post processing pass is just a full screen quad with a shader on it. A ShaderMaterial is just a shader attached to a regular mesh. Once you understand the vertex then fragment pipeline, both become the same tool used in two different contexts.

What's Actually Happening.

The GPU Pipeline in One Pass.

Every draw call runs two mandatory programs on the GPU.

Vertex shader, runs once per vertex. Its job is to transform the vertex's 3D position (in object space) into clip space (the normalized −1.+1 cube the GPU understands). It can also compute anything that needs to vary smoothly across the surface, UV coordinates, normals transformed into world or view space, custom per vertex values, and ship those values to the fragment shader via varyings.

Fragment shader, runs once per fragment (roughly: once per pixel covered by a triangle). It receives the interpolated varyings from the surrounding vertices and must output a final vec4 colour (RGBA). The GPU interpolates varyings automatically using barycentric weights, which is why a colour gradient across a triangle appears smooth without any code in the fragment shader.

The data flow in one direction only: CPU uploads uniforms (global constants shared by all vertices/fragments), vertex shader reads attributes and writes varyings, fragment shader reads varyings and uniforms and writes the colour. There is no back channel.

Render Targets.

A WebGLRenderTarget is a texture that lives on the GPU and can be written to by the renderer. When you call and then, the output goes into rt.texture instead of the canvas. You can then bind that texture to a material and draw a full screen quad with it, which is exactly what every post processing pass does.

Render targets cost GPU memory (width no height no bytes per channel no channels). A chain of five passes at 1920 no 1080 in RGBA16F uses tens of megabytes per target and may need two (ping pong) for some effects. This is the "per pass cost" you must reason about at the expert tier.

EffectComposer.

EffectComposer  manages the ping pong render targets and the ordered list of passes. It exposes, appends a pass to the chain, executes the chain in order and writes to the canvas, resizes all internal render targets (call on window resize)

Each pass receives the previous pass's output in tDiffuse (a uniform automatically set by EffectComposer). Built in passes like RenderPass, UnrealBloomPass, SMAAPass, and ShaderPass are provided as addons.

RenderPass, renders the scene and camera into the first render target. Always the first pass.

UnrealBloomPass, extracts bright regions, blurs them with a multi resolution pyramid, and additively composites them back. Internally runs several sub passes, so its cost is higher than it looks.

SMAAPass / FXAAPass, anti aliasing in screen space. SMAA uses edge detection and blending weights across two sub passes; FXAA is a single pass approximation. Both are cheaper than MSAA post processing because they work on pixels, not geometry.

ShaderPass, a generic wrapper that takes any object and wraps it in a full screen quad. This is how you insert custom effects into the chain.

ShaderMaterial vs RawShaderMaterial.

ShaderMaterial gives you custom GLSL but still injects Three.js boilerplate: projectionMatrix, modelViewMatrix, position, normal, uv, and a handful of chunks. You can use them without declaring them.

RawShaderMaterial gives you a completely blank canvas, you write every precision, attribute, uniform, and line yourself. More verbose, but useful when you need total control over precision or want to port GLSL from another context.

For most application work, prefer ShaderMaterial, the boilerplate it injects matches what built in materials inject, and mistakes are easier to spot.

Uniforms.

Uniforms are variables uploaded from JavaScript to the GPU once per draw call. They are read only inside the shader. In Three.js they are declared as a plain object:

Three.js inspects the JavaScript type and maps it to the correct GLSL type automatically (number becomes float, Color becomes vec3, Texture becomes sampler2D, Vector2 becomes vec2, etc.). To animate, write inside your render loop, never re assign the uniforms object itself, only mutate.

onBeforeCompile.

Sometimes you want a small custom behaviour on top of a built in material, a displacement wave on a standard PBR surface, an outline glow based on the normal, a dissolve edge, without rewriting the entire material from scratch.

is a hook that fires once, before Three.js compiles the GLSL strings. The shader argument gives you access to shader.vertexShader, shader.fragmentShader, and shader.uniforms. You inject your own uniforms into shader.uniforms and use to splice your GLSL into the built in code at known injection points like or.

The key discipline: you are patching strings, so the injection must land at exactly the right token. If Three.js renames or moves an include in a library update, your patch silently breaks. Pin your Three.js version when you rely on this pattern.

The Workflow (Copy This).

Phase 1, Wire Up EffectComposer.

1. Install the addons. EffectComposer and its passes ship in the package tree, not three core. Import from there:

2. Replace with the composer. After creating your scene and camera:

EffectComposer wraps the renderer, so it inherits its pixel ratio and size.

3. Add bloom. UnrealBloomPass takes:

4. Add antialiasing. SMAA is generally higher quality than FXAA for the same cost:

5. Add an OutputPass (handles tone mapping and sRGB encoding; required in recent Three.js versions when using EffectComposer):

6. Swap your render loop. Replace with.

7. Handle resize. Both the renderer and composer need updating:

Phase 2, Write a Custom ShaderMaterial.

8. Author the GLSL strings. Vertex and fragment shaders are plain JavaScript template literals:

The comment before the template literal is a convention that enables syntax highlighting in editors with GLSL extensions, it has no runtime effect.

9. Create the material and mesh:

10. Animate the uniform in your render loop:

Phase 3, Inject Custom GLSL via onBeforeCompile.

11. Start with a standard MeshStandardMaterial:

12. Add your own uniform storage. onBeforeCompile patches shader.uniforms, but you need a stable reference to update the value each frame. Store it on the material itself:

13. Write the hook:

14. Animate from the render loop:

Because the hook runs once at compile time, the uniform reference is baked in, updating each frame is all that's needed.

Produce the Artifact.

Below is a complete, self contained scene you can paste into an HTML file with an importmap or a Vite project. It combines all three phases.

What you get: two spheres side by side. The left sphere has a fully custom ShaderMaterial with animated wave rings, bright enough to trigger bloom. The right sphere uses MeshStandardMaterial with displacement injected via onBeforeCompile, creating a rippling organic surface. Both are composed through bloom, a custom chromatic aberration ShaderPass, SMAA antialiasing, and OutputPass.

Pitfalls.
Forgetting OutputPass (or applying tone mapping twice).

Symptom: Scene looks washed out, or colours are obviously wrong, often too bright or incorrectly gamma corrected.

Cause: When you use EffectComposer, the renderer no longer handles tone mapping and sRGB conversion on the final output. OutputPass does it. Without it, or if you also set renderer.toneMapping without understanding the interaction, you get double conversion.

Fix: Add OutputPass as the last pass. If your colours still look wrong, set and let OutputPass handle everything.
Bloom eating the whole scene.

Symptom: Everything glows, not just the bright emissive objects.

Cause: UnrealBloomPass threshold is too low (close to 0) or renderer.toneMappingExposure is high enough that most surfaces exceed the threshold.

Fix: Raise the threshold. Alternatively, use the "selective bloom" pattern: render the scene twice, once with only emissive objects to a separate render target, bloom that target, then composite. This is a more complex architecture but gives precise control.
ShaderMaterial missing projectionMatrix / modelViewMatrix.

Symptom: TypeErrors or the geometry appears at the origin, stretched, or invisible.

Cause: You used RawShaderMaterial but forgot to declare those uniforms yourself, or you copied a RawShaderMaterial snippet into a ShaderMaterial which injects them, causing duplicate declarations.

Fix: Use ShaderMaterial for application layer shaders (three.js injects the matrix uniforms). Use RawShaderMaterial only when you want zero injection and have declared everything yourself.
onBeforeCompile patch silently failing.

Symptom: The built in material renders correctly, but your custom displacement or colour injection has no effect.

Cause: The token you searched for doesn't exist in the version of Three.js you're using, or it was renamed. returns the original string unchanged if no match is found, no error, just nothing happens.

Fix: inside onBeforeCompile to inspect the actual compiled source. Find the real token, update your call. Consider adding a check.
Uniform not updating (mutating the object reference).

Symptom: The animated value appears frozen at the initial value.

Cause: Code like replaces the entire object each frame. The GPU binding holds a reference to the original object, which is now orphaned.

Fix: Always mutate. Never re assign the property itself.
Render target size mismatch after resize.

Symptom: Bloom halos appear at the wrong scale, or SMAA shows a blurry seam, after a window resize.

Cause: was not called, so internal render targets remain at the original resolution.

Fix: In your resize handler, call both and. Also recreate the SMAAPass if its constructor was given explicit pixel dimensions (some versions require this).
Performance cliff from too many passes.

Symptom: Frame rate drops significantly compared to the direct path, even with simple scenes.

Cause: Each additional pass adds a full screen read write of the render target. At 4K with a long chain, memory bandwidth becomes the bottleneck. Three.js also creates intermediate render targets for each pass.

Fix: Profile with browser dev tools. Combine multiple small effects into a single ShaderPass fragment shader whenever the effects are order independent. Remove passes you're not actively using. Consider lower resolution targets for expensive passes (e.g. bloom at half resolution is nearly indistinguishable and significantly cheaper).
GLSL type mismatch, passing a JavaScript number to a vec uniform.

Symptom: WebGL console error: or the shader refuses to compile.

Cause: Uniform value is a plain JavaScript number but the GLSL type is vec2, vec3, etc.

Fix: Use the matching Three.js object: for vec2, or for vec3, for vec4. Three.js maps these to the correct GL type.

Terms Used.

Render Target (WebGLRenderTarget), A GPU texture that can receive the output of a render call instead of the canvas. The foundation of all multi pass compositing.

EffectComposer, Three.js helper that manages a sequence of render passes, routing output from one into the input of the next via ping pong render targets.

Pass, A single step in the EffectComposer chain. Each pass is a full screen quad with a shader. RenderPass renders the scene; ShaderPass applies a custom shader.

Vertex Shader, A GPU program that runs once per vertex, transforming positions into clip space and computing varyings to send to the fragment stage.

Fragment Shader, A GPU program that runs once per covered pixel, reading interpolated varyings and uniforms to output a final colour.

Varying, A value written by the vertex shader that the GPU linearly interpolates across the triangle before handing it to the fragment shader.

Uniform, A CPU to GPU constant, identical for every vertex and fragment in a single draw call. Updated each frame via mutations.

Clip Space, The normalized coordinate space (−1 to +1 on each axis) that the GPU expects after the vertex shader runs. gl Position must be in clip space.

ShaderMaterial, A Three.js material that accepts custom vertex and fragment GLSL while still injecting standard uniforms (matrices, fog, etc.).

RawShaderMaterial, A Three.js material for fully custom GLSL with no injections. You must declare every attribute, uniform, and precision yourself.

onBeforeCompile, A hook on any Three.js material that fires once before the GLSL is compiled, allowing you to inject custom uniforms and patch the shader source.

UnrealBloomPass, A multi pass bloom effect that extracts bright regions and blurs them across multiple resolution levels before compositing back.

SMAAPass, Subpixel Morphological Anti Aliasing. A two pass screen space AA technique that is higher quality than FXAA at comparable cost.

OutputPass, A Three.js pass that applies tone mapping and sRGB output encoding, replacing the conversion that the renderer normally applies at the end of.

Ping Pong Render Targets, Two alternating render targets: one is read while the other is written, then they swap. EffectComposer uses this pattern internally.

Chromatic Aberration, An optical artefact (and popular post processing effect) where colour channels are offset slightly, mimicking lens distortion.

tDiffuse, The conventional name for the uniform that EffectComposer sets automatically to pass each pass's input texture to the next pass's fragment shader.

Going Deeper.

Post processing beyond Three.js addons, The postprocessing library (npm: postprocessing) by vanruesc is a high performance alternative with a different architecture: it batches passes more aggressively and uses half float render targets by default. Worth exploring once you understand EffectComposer's model.

GLSL deeper dives, The Book of Shaders (thebookofshaders.com) covers noise functions, domain warping, and generative patterns that can plug directly into the fragment shader you wrote here. Inigo Quilez's articles cover SDF based ray marching, the next level of custom geometry.

Compute shaders / WebGPU, WebGL 2 has no compute shaders. THREE.WebGPURenderer (experimental as of recent Three.js versions) targets WebGPU and unlocks compute pipelines, which open techniques like GPU particle systems and physics that are impractical with draw call based GLSL.

Custom render pipelines, At the master tier (L10), you will own the entire GPU resource lifecycle. The render targets you allocated this lesson are exactly the kind of resource that must be tracked and disposed. Understanding what composer.renderTarget1 and composer.renderTarget2 hold, and that calling is your responsibility, is the bridge to the next rung.
Bridge to L10: Every WebGLRenderTarget, ShaderMaterial, and compiled shader program you created this lesson lives on the GPU until explicitly freed. The master rung is about owning that lifecycle, knowing what to dispose, when, and how to architect a long lived app so it doesn't slowly exhaust GPU memory.


Part 14. Memory Disposal And Scene Architecture.

L10, Memory, Disposal, and Scene Architecture.
Own the lifecycle: GPU resources are not garbage collected, you free them or they leak forever.

Tier: Master Lesson handle: Architect a long running app that mounts and unmounts scenes repeatedly without leaking VRAM: build a disposal discipline that frees every geometry, material, texture, and render target on teardown, prove the absence of a leak by watching memory/renderer.info stabilize across many cycles, and write a one page architecture decision record on the GPU budget, asset pipeline, and framework choice for the scene.

Intuition.

Think of your GPU as a rented storage unit. Every time you call or, you are loading boxes into that unit. JavaScript's garbage collector handles the JavaScript land wrapper sitting in your heap, but the actual data living inside the GPU's VRAM is not under the garbage collector's jurisdiction. It is a raw C level allocation on the other side of a WebGL context. The only way to empty those boxes out of the storage unit is to carry them out yourself by calling.

A single page app that mounts a Three.js scene, unmounts it, and mounts a new one is not doing one lease on a storage unit, it is doing a new lease every time, and if you never clean up the old one, you are paying for every unit you ever rented simultaneously. Users do not notice until they switch scenes fifteen times, at which point the tab crashes with an out of memory error or the browser forcibly loses the WebGL context.

The discipline at this rung is not about clever tricks. It is about owning a mental model precise enough that you can walk away from a scene teardown and be certain nothing was left behind. That certainty comes from understanding exactly which Three.js objects hold GPU resources, having a system that tracks every one of them, and disposing them all in one deliberate pass.

The second half of this rung widens the lens to the whole stack. Once you own the lifecycle, you can make informed decisions: How big a GPU budget should this app claim? Should you use raw Three.js, react three fiber, or a higher level engine? Where does the asset pipeline live, bundler, CDN, streaming loader? These are staff level tradeoffs and this lesson will show you how to reason through them.

What's Actually Happening.

The WebGL resource model.

Every piece of data that the GPU needs to render lives in one of four resource types:
Buffer objects, the raw typed array data for geometry attributes (positions, normals, UVs, indices). Three.js wraps these as BufferAttribute objects stored on a BufferGeometry. Each attribute is uploaded as a separate GPU buffer via.
Texture objects, images (and image like data: render targets, cubemaps, data textures) uploaded via. This is typically the single largest consumer of VRAM. A 4096 no 4096 RGBA texture at 8 bits per channel occupies 64 MB before mipmaps; the full mip pyramid adds roughly one third more.
Program objects, compiled shader programs created via. Three.js compiles one program per unique material variant. Programs live in the renderer's shader cache and are reused across materials that share the same variant, but they are still GPU side allocations.
Framebuffer objects, off screen render surfaces created by THREE.WebGLRenderTarget. Each render target holds at least one texture attachment and sometimes a depth/stencil renderbuffer.

When you call, Three.js calls for every attribute. When you call, Three.js deletes the compiled shader program from the cache (if no other material is using that variant). When you call, Three.js calls. When you call, it deletes the framebuffer and its attachments.

None of these deletions happen automatically. The JavaScript object becomes unreachable and gets GC'd from the heap, but the GPU side allocation persists until you call dispose, because Three.js does not track reference counts on GPU resources in a way that would let it automatically free them on GC.

What renderer.info tells you.

renderer.info is the leak detector you already have. Its key fields:

If you mount and unmount a scene ten times and renderer.info.memory.textures is ten times larger than after the first mount, you have a texture leak. This is the simplest and most reliable leak test you can run.

The dispose contract.

Three.js objects and their disposal responsibilities:

The most common surprise: materials do not dispose their textures. This is intentional, textures can be shared across many materials, so Three.js leaves ownership to you. You must dispose each texture that will no longer be used.

Context loss.

The browser can reclaim the WebGL context at any time, on mobile this happens when the tab is backgrounded on a low memory device. When the context is lost, all GPU resources become invalid. Three.js fires a webglcontextlost event on the renderer's DOM element. When the context is restored (webglcontextrestored), Three.js needs to re upload everything. The correct architecture:
Listen for contextlost on renderer.domElement.
On loss: pause the render loop, call.
On restore: re initialize the renderer or call, then re upload resources. The simplest strategy is to treat context restore as a full remount, tear down the scene graph and rebuild it using your already loaded JS side asset data.

Memory budget arithmetic.

Before writing a single line of disposal code, know your target. A rough rule of thumb for interactive web apps:
Budget roughly half the GPU memory for textures, one quarter for geometry, one quarter headroom.
A mobile GPU typically has somewhere between 1, 4 GB shared with system RAM. A desktop GPU has dedicated VRAM, often 4, 16 GB for consumer hardware. Verify what your target audience actually has, the GPU tier distribution of your users (WebGL stats, device analytics) should drive this.
Compressed texture formats (ASTC on mobile, BC/DXT on desktop, delivered via KTX2 as covered in L5) reduce VRAM consumption by 4, 8 no vs uncompressed. This is almost always the highest leverage budget intervention.
Render targets are expensive per pixel. A full screen HDR render target at 1920 no 1080 in RGBA16F is roughly 16 MB. A post processing chain with five passes holds five of those, 80 MB, permanently allocated.

Framework choice: raw Three.js vs react three fiber vs an engine.

This is the staff level tradeoff that shapes everything else.

Raw Three.js gives you maximum control and zero abstraction overhead. You manage the scene graph imperatively. This is the right choice when: the Three.js part of the app is the whole app, you need fine grained control over the render loop and multi pass rendering, or your team is Three.js specialist.

react three fiber (R3F) wraps Three.js in a React reconciler. The scene graph is declared as JSX; R3F manages object creation and, critically for this lesson, disposal. When a component unmounts, R3F calls dispose on the Three.js object it created. This removes a large class of disposal bugs. R3F also integrates the Drei helper library, which provides loaders, controls, post processing integration, and other high level components. The tradeoff: you are inside React's rendering model, which adds reconciler overhead and makes certain imperative patterns (custom shader uniforms updated every frame, granular render loop control) require escape hatches (useFrame, refs, createPortal). R3F is the right choice when: the Three.js scene is embedded in a React app and the team is React native, or when you want R3F's disposal semantics to handle the lifecycle for you.

Game engines (Babylon.js, PlayCanvas, Godot web export) provide a scene editor, physics, audio, animation graph, and asset pipeline in a single package. The tradeoff is opacity, less control over the render loop and GPU budget, and bundle size. These are the right choice when: the app is genuinely game like (complex physics, many entities, runtime scripting), or the team does not want to assemble the toolchain from scratch.

The architectural question to answer before choosing: Is Three.js the rendering layer inside a larger app (React, Vue, Svelte), or is it the entire app? If it is a layer, R3F's React integration usually wins. If it is the entire app and performance or custom rendering is paramount, raw Three.js wins.

The Workflow (copy this).

This is the disposal discipline you will apply every time you build a scene that will be torn down.
Inventory before you build.

Before writing any Three.js code, list every resource category your scene will use:

This list becomes your disposal checklist.
Centralize resource creation.

Create a SceneResources object (or class) that holds references to everything it creates:

Never create a geometry, material, or texture outside this factory without immediately tracking it.
Write the dispose function alongside the create function.

The dispose function is written at the same time as the create function, not later. Deferred disposal is how leaks happen.
Stop the render loop before disposal.

Always stop rendering before you dispose:

Disposing a texture that is still being read by an in flight draw call is undefined behavior and can cause driver errors.
Verify with renderer.info.

After disposal, check that the counters returned to baseline:

The numbers should return to approximately what they were before the scene was created. "Approximately" because the renderer itself holds a few internal textures (the null texture, the LUT for PBR, etc.) that persist across scenes.
Cycle the test.

Mount the scene, let it run for a few frames, dispose it, re mount, dispose again, ten cycles. If the numbers are stable (not growing), you have no leak. If they grow by a fixed amount per cycle, one resource type is not being disposed; read the before and after to see which counter is climbing.

Produce the Artifact.

Below is a complete, runnable single file example. It mounts a simple PBR scene (geometry + material + texture + render target for post processing), runs it for one second, disposes everything, then repeats ten times. Open the browser console and verify that textures and geometries stabilize.

What to look for: In the console, every after snapshot should show the same (baseline) numbers regardless of cycle number. If textures keeps climbing, the DataTexture is not being tracked. If geometries climbs, one of the geometry allocations is missing from the tracker.

The Architecture Decision Record.

Part of the master rung is producing documentation that a team can act on. Below is a template ADR (Architecture Decision Record) for a Three.js application. Fill in the bracketed sections with your project's specifics.

ADR 001: Three.js GPU Budget, Asset Pipeline, and Framework Choice

Date: date
Status: Accepted
Context: Describe the application: what it renders, how long sessions last, target devices, team composition.

Decision 1, GPU memory budget

We target a peak VRAM usage of N MB for the 3D layer, broken down as:
Textures: X MB. Basis of estimate: list major texture assets and their compressed sizes in KTX2 format, plus the IBL cubemap.
Geometry: Y MB. Basis of estimate: triangle counts for primary assets, average bytes per vertex.
Render targets: Z MB. Basis of estimate: number of passes no resolution no bits per channel.
Headroom: 20% of total for driver overhead and Three.js internals.

We will monitor renderer.info.memory in production via a lightweight telemetry hook. If the 75th percentile session exceeds budget by more than 10%, we will audit the texture pipeline first, then geometry LOD.

Decision 2, Asset pipeline

Assets are authored in Blender/Maya and exported as glTF 2.0 binary (.glb). The CI pipeline runs to apply Draco mesh compression and KTX2 Basis Universal texture compression with separate quality targets for mobile (lower bitrate) and desktop. Assets are served from a CDN with far future cache headers. The loader uses Three.js GLTFLoader with the DRACOLoader and KTX2Loader extensions.

Large scene assets are not loaded at startup. We use a streaming strategy: describe, e.g., "assets are loaded when the camera is within N world units of the trigger volume, and disposed when it moves beyond M units". The maximum simultaneous in flight load requests is capped at N to avoid saturating the connection.

Decision 3, Framework choice

We choose raw Three.js / react three fiber / Babylon.js for the following reasons:
Reason 1: e.g., "The 3D scene is embedded in a React app and the team is React native. R3F's automatic disposal on component unmount eliminates the class of leak bugs that rung 10 addresses at the raw API level. The Drei library provides ready made environment, controls, and post processing integration that would each require 200 lines of plumbing in raw Three."
Reason 2: e.g., "The render loop is not latency sensitive; React reconciler overhead per frame is acceptable."
Counter argument considered: e.g., "Raw Three.js would give finer control over the multi pass post FX chain. We accept this tradeoff because the Drei covers our current FX requirements."

Consequences: List what becomes easier and harder as a result of the framework choice. E.g., "custom GLSL uniforms updated per frame require useFrame and refs in R3F rather than direct property assignment; this is a known ergonomic cost we accept."

Pitfalls.

Pitfall 1: Disposing a material without disposing its textures

The fix: always walk the material's texture slots before calling, or use the centralized tracker pattern where you track textures independently of materials.

Pitfall 2: Disposing a shared texture used by multiple materials

If textureA is assigned to both materialX and materialY, and you dispose it when you dispose materialX, then materialY now references an invalid GPU texture. The symptom is a black quad or a GPU error.

The fix: use reference counting or a texture cache. In the simplest form:

Pitfall 3: Forgetting render target textures

disposes the render target's texture attachment as part of itself. Do not also call separately, that is a double free. But if you assigned the render target's texture to another material, make sure you dispose that material before the render target.

Pitfall 4: Disposing during the render loop

Calling dispose on a resource that is actively being rendered causes undefined behavior, at best a frame glitch, at worst a context error. Always call before any disposal.

Pitfall 5: Leaking GLTF assets

gives you a gltf.scene (a Group), but the textures live inside the materials on the meshes inside that group. Simply removing gltf.scene from the scene graph and setting it to null does not dispose any GPU resources. You must traverse the scene graph explicitly and dispose each mesh's geometry and each material and each of the material's textures. The traversal pattern in the workflow above is the correct approach.

Pitfall 6: Watching the wrong metric

performance.memory (Chrome only) shows JavaScript heap size, which goes down when the GC runs, but that does not tell you about GPU VRAM. You can have a growing VRAM leak while the JS heap looks perfectly healthy. Always watch renderer.info.memory, not performance.memory, for GPU leak detection. For system level VRAM in development, use the GPU section of Chrome DevTools' Memory panel or the browser's task manager (Chrome: Shift+Esc, look at the GPU Process memory).

Pitfall 7: Trusting that "setting to null" is enough

Removing an object from the scene graph and nulling the JS reference allows the JavaScript wrapper to be GC'd, but as established, the GPU buffers live on. You must call dispose. Nulling without disposing is the most common source of "slow" leaks, the app works for minutes before crashing.

Pitfall 8: context loss on mobile not being handled

Failing to listen for webglcontextlost means that when a low memory Android device reclaims the context, your app silently breaks, the render loop tries to use invalid GPU handles and throws WebGL errors every frame. Always add the handlers even if your restore logic is just a full page reload.

Terms Used.

Buffer object, A GPU side memory allocation holding typed array data for a geometry attribute (positions, normals, UVs, etc.), created via and freed via. Three.js manages one buffer per BufferAttribute.

Dispose, The explicit, manual act of freeing a GPU resource by calling on a Three.js object. Not automatic; not triggered by JavaScript garbage collection.

Framebuffer object (FBO), A GPU side off screen render surface. In Three.js this is WebGLRenderTarget. Holds texture and optionally depth/stencil attachments.

GPU budget, The maximum VRAM your application claims for all its GPU resources combined. Stated before development begins and monitored in production.

KTX2, A container format for GPU compressed textures (using Basis Universal encoding) that is decoded directly on the GPU, avoiding the decompression step and reducing VRAM usage by 4, 8 no vs uncompressed textures.

react three fiber (R3F), A React renderer for Three.js. It reconciles JSX declarations of Three.js objects into the scene graph and calls dispose on objects when their corresponding components unmount.

renderer.info, A live snapshot of the renderer's GPU resource counts, accessible as renderer.info.memory.geometries, and renderer.info.programs. The primary tool for leak detection.

Resource tracker, A simple data structure (an object holding arrays of geometries, materials, textures, render targets) created alongside a scene build, used to ensure every allocated resource is disposed at teardown.

Shader program, A compiled GPU program consisting of a vertex shader and a fragment shader. Three.js compiles one per unique material variant and caches it. Freed via when the last material using that variant is disposed.

Stress test (cycle test), A test that mounts and unmounts a scene N times in sequence and reads renderer.info after each disposal to verify that counters return to baseline, proving the absence of a leak.

Texture cache, A reference counted map from asset URL to THREE.Texture. Prevents the same image from being uploaded to the GPU multiple times and ensures disposal happens only when no material references the texture.

WebGL context, The object returned by. All GPU resource creation and destruction happens through this context. The context can be lost by the browser (out of memory, tab backgrounded) and must be listened for explicitly.

VRAM, Video RAM. The physical memory on the GPU (or the shared system memory allocated to the GPU on integrated / mobile hardware). The scarce resource that disposal discipline protects.

Going Deeper.

Expand on context loss: The MDN article on "WebGL best practices" and the Khronos WebGL wiki both cover context loss recovery in detail, including the WEBGL lose context extension which lets you simulate a context loss in development, an invaluable testing tool.

Texture streaming: Study how game engines implement asset streaming (distance based LOD for textures, mip streaming) and how the same patterns translate to Three.js via THREE.LOD combined with loader queues and a dispose on evict cache.

react three fiber in production: The R3F documentation on disposal, the GitHub repository's issues around performance, and the Drei library's useGLTF hook (which implements the texture cache and dispose discipline from this lesson behind a clean API) are all worth studying if you commit to the R3F path.

GPU profiling tools: Chrome DevTools' "WebGL Inspector" (via the Spector.js extension), RenderDoc (for native capture from a WebGL context via the browser extension), and Firefox's WebGL profiler all let you inspect GPU allocations at a lower level than renderer.info.

ADR culture: Documenting architecture decisions is a staff engineering skill as important as the technical knowledge itself. Read Michael Nygard's original ADR proposal and the MADR (Markdown ADR) format for lightweight, team friendly ADR templates.

This is the final rung of the Three.js curriculum. You have traveled from a blank canvas with a single cube to owning the entire GPU lifecycle and making framework level tradeoffs. The skills from all ten rungs compose: the scene graph (L2) determines your traversal strategy for disposal; geometry internals (L3) tell you what actually frees; texture knowledge (L5) explains why textures are the largest budget item; the glTF pipeline (L6) reveals why GLTF assets need explicit traversal on teardown; and performance measurement (L8) gives you renderer.info as your leak detector. The architect has to hold all of it at once. Now you do.


Part 15. Debug.

Three.js, 3D on the Web: Debugging at Staff Level.
A playbook for when the scene graph stops becoming correct pixels on time, how a WebGL app actually fails, the order you look at things, how you cut the search space in half, and when a staff engineer stops root causing and stabilizes instead.

Debugging Three.js is different from debugging application logic. A logic bug is deterministic and loud: the function returns the wrong value, it usually throws, you find the branch, you fix it. A Three.js bug is frequently silent, the canvas is black, the model is invisible, the shadow is subtly wrong, VRAM climbs for ten minutes and then the context is lost, and there is no stack trace, because putting an object off screen or forgetting to dispose a texture is not an error, it's just a scene that renders nothing or a resource that never frees. The GPU doesn't throw when you feed it a degenerate mesh; it just draws nothing and moves on.

So the discipline here is not "find the throw." It's localize the failure to a layer: is it the camera/transform math (the object is somewhere you're not looking), the material/lighting (it's there but shaded to invisibility), the resource lifecycle (it uploaded but leaked, or never uploaded), or the GPU pipeline itself (the draw calls happen but produce wrong pixels). Every move below serves that one goal, because once you know which layer, the fix is nearly decided. The house rule from the concepts ladder governs everything: the model tells you where to look; the tool tells you what happened; when they disagree, the tool wins and you patch your model.

How this layer fails.

Three.js has a small, memorizable taxonomy of characteristic failures. Naming the failure mode is 80% of choosing the fix, because each mode lives in a different layer with a disjoint remedy.
The invisible object (camera/transform). The mesh exists, is drawn, and produces zero visible pixels because it's outside the camera frustum, behind the near/far planes, at a scale of 0.001 or 10000, inside another object, or the camera is inside it. No error, black or empty canvas. This is the number one beginner bug and it never fully goes away, it just gets subtler (a loaded model whose export units put it a kilometer from origin).
The unlit / mis shaded object (material + lighting). The object is in view but shaded to invisibility or wrongness: a MeshStandardMaterial with no light in the scene renders black; missing or flipped normals make a lit surface black or inside out; a single sided material shows nothing when you're looking at back faces; a wrong side or transparent material with bad depth sorting vanishes.
The color space / tone mapping wrongness (Rung 5). Everything renders, but washed out, too dark, or oversaturated because sRGB textures were decoded as linear (or vice versa), the renderer's output color space is wrong, or no tone mapping operator is applied. It looks like a lighting bug but it's a color management bug, a completely different layer.
The shadow pathology (Rung 4). Shadow acne (self shadowing stripes), peter panning (the shadow detached from the caster's feet), or no shadow at all, traced to a bias that's wrong, a shadow camera frustum that doesn't contain the caster, too low shadow map resolution, or castShadow/receiveShadow not set.
The VRAM leak (Rung 10). Geometries, materials, textures, and render targets are not garbage collected by the JS runtime. Mount and unmount a scene without calling dispose and every asset stays resident on the GPU. Symptom: renderer.info.memory climbs monotonically across mount/unmount cycles, the tab gets slower, and eventually the WebGL context is lost. The JS heap can look perfectly flat the whole time, that's the trap.
The context loss. The GPU driver resets, the tab was backgrounded too long, or you exhausted GPU memory, and the WebGL context is lost, every geometry, texture, and program is gone. If you didn't handle webglcontextlost/webglcontextrestored, the app is now a frozen black rectangle with no error that explains it.
The draw call storm (CPU bound perf). Thousands of individually drawn meshes saturate the main thread submitting draw calls; the GPU sits half idle. Symptom: high renderer.info.render.calls, a busy main thread, a bottleneck that a faster GPU wouldn't touch. The fix is instancing/merging.
The fill rate / overdraw wall (GPU bound perf). Few draw calls, but enormous textures, expensive fragment shaders, huge blurs, or heavy transparent overdraw saturate the GPU. Symptom: frame time scales with resolution, the GPU track is pegged, the main thread waits. The fix is smaller textures / cheaper shaders / LOD, the opposite corner from the draw call storm.
The animation timing bug (Rung 2/6). Motion driven by frame count instead of delta time runs at the wrong speed on different refresh rates; an AnimationMixer not advanced by real delta time drifts or stutters; a setTimeout driven loop desyncs from the display's refresh.
The shader that silently fails (Rung 9). A ShaderMaterial or an onBeforeCompile injection whose GLSL fails to compile renders black with no exception, the failure is on the driver's error channel, not the JS console, unless you're listening for it.

The triage sequence, the first fifteen minutes.

Order matters because each step cheaply rules out whole layers, so you never waste a deep investigation on the wrong hypothesis.
Read the console and renderer.info before touching anything. Is there a WebGL warning or a shader compile error already printed? Is renderer.info.render.calls zero or non zero? Zero draw calls means nothing is being submitted, an empty scene, or everything culled, which is a completely different investigation than non zero calls producing wrong pixels. This is a five second read that forks the entire search.
Name the failure's shape out loud from the model, then predict the layer. "Black canvas, non zero draw calls, no error becomes it's drawing something I can't see becomes probably camera/transform (off screen) or material (unlit)." "Renders fine but washed out becomes color space/tone mapping, not lighting." "Was fine, degrades over minutes becomes resource leak." Saying the predicted layer before opening a tool is what turns this into investigation instead of random walking; the tool's job is to confirm or destroy that prediction.
Take the free visual read with helpers. For any "can't see it" bug, add an AxesHelper and GridHelper and a Box3Helper on the object, in two lines you learn whether the camera points at the origin and whether the object is at sane scale and position. For a shadow bug, add a CameraHelper on light.shadow.camera and see whether the frustum contains the caster. This costs nothing and often names the culprit before you've set up anything careful.
Bisect by layer with the cheapest possible swap. Suspect material vs. transform? Swap the object's material to a MeshBasicMaterial (unlit, needs no lights, no normals). If it now appears, your bug was lighting/normals/shading; if it's still invisible, the bug is transform/camera and lighting was a red herring. One material swap has just cut the search space in half. (The full bisection catalog is the next section.)
Only now drill into the named layer. Transform becomes check the object's world position and the camera frustum. Material becomes check lights, normals, side, color space. Leak becomes run the mount/unmount renderer.info.memory test. Perf becomes classify CPU bound vs GPU bound on the Performance panel's GPU track before choosing instancing vs. LOD. You're matching the tool's answer to your step 2 prediction; a mismatch means your model of the code is wrong and that's the finding.

The logic of the order: cheap and broad before expensive and narrow. The console read (free) and the layer prediction (free) filter before the helper overlay (two lines) filters before the material swap bisection (one line) filters before the deep drill (minutes). And the CPU vs GPU classification comes before any perf fix because it's the one call that most often sends people optimizing the wrong corner entirely.

Localizing the fault, cutting the search space in half.

The whole game is bisection: every move should roughly halve the space of possible causes.
Bisect by layer with a MeshBasicMaterial swap. The single most powerful cut for "I can't see it." MeshBasicMaterial is unlit and needs no lights and no normals, so if the object appears under it, you've eliminated the entire transform/camera layer and localized to lighting/normals/shading. If it stays invisible, you've eliminated the entire material/lighting layer and localized to transform/camera. Half the world gone in one line.
Bisect the transform by walking up the parent chain. An object invisible because of a bad transform might be fine locally but wrong because a parent is scaled to zero, positioned far away, or has. Check the object's world matrix/position, not its local one, and walk up the scene graph, the guilty node is often three parents up, not the mesh itself.
Bisect CPU vs GPU by resizing the window. For any perf bug, this is the definitive cut. If frame time gets dramatically worse as the window grows and better as it shrinks, the cost scales with pixels, you're fragment/fill rate bound (GPU), and draw call reduction is wasted effort. If frame time is roughly flat across resolution, the cost is per object, you're draw call/CPU bound, and instancing is the fix. One resize separates the two disjoint perf remedies.
Bisect the leak by disposing half the assets. Watching renderer.info.memory climb but don't know which asset? Comment out the disposal (or the allocation) of half your resources, re run the mount/unmount cycle, and see if the staircase halves. Binary search the asset list until one texture or geometry owns the climb.
Bisect the post processing chain by shortening it. A black or wrong EffectComposer output: remove passes from the end until the image comes back, then add them one at a time. The pass whose addition breaks it is the culprit, usually a render target misconfigured or an input texture not wired. Spector.js confirms why by showing which framebuffer that pass read and wrote.
Bisect the shader by neutralizing the injection. For an onBeforeCompile or ShaderMaterial bug, replace the suspect fragment/vertex code with a passthrough (output a constant color, use position unchanged) and add complexity back incrementally. The line whose reintroduction turns the mesh black is the failing GLSL, and renderer.debug.onShaderError gives you the compiler's message for it.
Bisect color problems by checking one known swatch. Wash out/darkness bugs: put a pure white and pure mid gray reference material in the scene. If those look wrong, it's the renderer's output color space or tone mapping (global); if only your textured material looks wrong, it's that texture's color space flag (local). Separates the global pipeline bug from the per asset bug.

The hard bugs, the nightmares and how to corner each.

1. The VRAM leak the heap profiler can't see. A single page app mounts and unmounts 3D scenes for ten minutes and then dies, WebGL context lost, or the tab crawling. You open the Chrome memory profiler, take heap snapshots, and the JS heap is flat. That's the trap: geometries, textures, and render targets live in GPU memory, which the JS heap profiler does not measure. The corner: ignore the heap entirely and watch renderer.info.memory.geometries and across many mount/unmount cycles. A staircase that only climbs is the leak, and the step size names the asset class. The fix is disposal discipline, explicitly dispose every geometry, material, texture, and render target on teardown (materials and textures need it individually; traversing the unmounted subtree and disposing each is the pattern), and the proof is watching the staircase turn back into a sawtooth that returns to baseline.

2. The bug that only exists on the user's GPU. It's flawless on your workstation and broken on a report you can't reproduce, because their integrated GPU has different precision, a lower max texture size, a missing extension, or hits a memory ceiling yours never approaches. The corner: stop trying to feel it locally. Check renderer.capabilities (max texture size, precision, supported features) against what the scene demands, test on genuinely lower tier hardware or an emulated constrained profile, and add context loss handling so the worst case degrades instead of freezing. Precision dependent shader math (a highp assumption that's mediump on mobile) is a classic here, it computes fine on desktop and banks/artifacts on a phone.

3. The context loss with no handler. The tab was backgrounded, or GPU memory ran out, and the WebGL context was lost, every resource on the GPU is gone. Without a webglcontextlost/webglcontextrestored handler, the app is a frozen black rectangle and the console gives you almost nothing to explain it. The corner: this is one you design against, not debug after, listen for webglcontextlost (and preventDefault it), rebuild resources on webglcontextrestored. When it's already happening in the field, the tell is "black and frozen after backgrounding / after long runtime / on low end devices," which points you at either the leak (memory exhaustion caused the loss) or missing lifecycle handling.

4. Emergent perf collapse from a slow leak of small allocations. Frame rate is fine at launch and degrades over the session, but there's no single expensive frame to catch, because something in the render loop allocates each frame (a new Vector3, a new material, a new geometry in an update) and either leaks GPU memory or thrashes the garbage collector. The corner: watch both renderer.info.memory (for a GPU staircase, a new geometry/texture per frame) and stats.js MB (for a JS heap sawtooth from per frame object churn triggering GC pauses). The fix is to hoist allocations out of the loop, reuse scratch Vector3/Matrix4 objects and never create geometries/materials/textures inside requestAnimationFrame.

5. The shadow bug that looks like a lighting bug. Shadows are absent, striped (acne), or floating (peter panning), and people chase light intensity and position for an hour. The corner: shadows are a separate depth render pipeline, not part of the main light math. Add a CameraHelper on light.shadow.camera and look: if the frustum box doesn't tightly contain the caster, that's your acne (too little texel density spread over too big a frustum) or missing shadow (caster outside frustum), tighten the bounds first. Only then touch bias (for residual acne) and shadow.mapSize (for resolution). Reasoning about the shadow camera as its own camera is what collapses this from an hour to five minutes.

False trails, symptoms that reliably point at the wrong cause.
"The model is invisible, so the loader failed." Usually the load succeeded and the model is off screen, at 0.001 scale, or a kilometer from origin because of export units, or it loaded fine but has no light and a MeshStandardMaterial, so it's black. Confirm the load actually failed (check the loader's error/console) before rewriting loading code; a Box3Helper and a MeshBasicMaterial swap settle "loaded but hidden" vs. "didn't load" in ten seconds.
"It's washed out / too dark, so the lighting is wrong." This is the color management trap. Wrong output color space or a missing/incorrect tone mapping operator or a texture flagged with the wrong color space produces exactly the look of a lighting problem, and no amount of moving lights or changing intensity fixes it, because the bug is in the sRGB and linear pipeline, a different layer entirely. Check a plain white/gray reference swatch before you touch a single light.
"Memory is fine, the JS heap is flat." The most dangerous false trail in the whole domain. The JS heap profiler cannot see GPU memory; a flat heap coexists with a half gigabyte VRAM leak. "Fine" here means you were looking through the one instrument structurally blind to the actual leak. Only renderer.info.memory (or the eventual context loss) tells the truth.
"It's slow, so I need to reduce draw calls / add instancing." Only true if you're CPU bound. If the real bottleneck is fill rate (huge textures, overdraw, an expensive fragment shader), instancing does nothing and you'll spend a day merging geometry for zero gain. The resize the window test tells you which corner you're in before you commit to a fix; skipping it is the most expensive shortcut in Three.js performance work.
"The shadow is broken, so let me adjust the light." The shadow map is a separate render from a separate (shadow) camera. Acne and peter panning are shadow camera and bias problems, not light position problems; chasing the light leaves the real cause, a loose shadow frustum, untouched.
"The animation stutters, so the animation code is wrong." Often the animation is the victim of a per frame allocation, a GC pause, or a competing long task starving the render loop, the visible stutter is just whatever was moving when the main thread choked. And an animation running at the wrong speed (not stuttering) is usually a delta time bug (frame count driven motion), not broken animation logic. The symptom points at the wrong file.

When to stop debugging, mitigate first, root cause later.

A staff engineer knows root causing and stabilizing are different jobs, and that in an active incident the second comes first. You stop digging and stabilize when:
Users are actively hitting a broken or crashing experience and a safe reversal exists. If a deploy introduced the VRAM leak that's crashing tabs, or the shader change that's blacking out the scene on a class of GPUs, roll it back or flag off the feature now. A frozen black canvas or a crashed tab is total loss for that user; every minute of live investigation is paid in real breakage. Root cause on the restored good build, not on the bleeding one.
The failure is a context loss or a GPU memory ceiling you can't fix in the moment. If low end devices are losing the WebGL context, the immediate mitigation is to reduce the load they hit, smaller textures, fewer lights/shadows, a lower detail asset tier, or a capability check that routes weak GPUs to a lighter scene, and to ensure context restore handling exists so the worst case recovers instead of freezing. Stabilize the experience against the constraint; do the full memory budget root cause afterward.
You're past diminishing returns under time pressure and a mitigation exists. If the scene is unusable right now and you have a stopgap, cap the draw calls with aggressive culling/LOD, drop the post processing chain that's blowing the GPU budget, disable the shadow pass that's tanking a device class, ship the mitigation and root cause with a clear head. A shipped mitigation that restores usable frames beats a perfect root cause that lands an hour later.

Preserving evidence while you stabilize is the discipline that makes this safe. Before you roll back or flag off, the very act that makes the bug unreproducible, capture it: export a Performance profile of the bad state (with the GPU track), record the renderer.info snapshot showing the draw call storm or the memory staircase, capture a Spector.js frame if the pixels were wrong, and note the device/GPU class and renderer.capabilities where it reproduced. A rollback with no saved trace trades a live bug for a mystery you can no longer investigate. The staff move is to stabilize and walk away holding everything you need to root cause on the calm, restored build, then feed the lesson back into a design default (disposal discipline baked into component teardown, a texture size budget, a capability gated detail tier, context loss handling as standard scaffolding) so the failure class dies, not just this instance.

See also.
Tools, the instrument panel every localization move above drives.
Concepts, the ten rung model each bisection step is cutting against.
Dictionary, every term these failure modes assume.
L04, Lighting and the Shadow Model, the shadow camera reasoning that corners the acne/peter panning nightmares.
L08, Performance: Draw Calls, Instancing, Culling, LOD, the CPU vs GPU classification the perf bisection depends on.
L10, Memory, Disposal, and Scene Architecture, the disposal discipline that kills the VRAM leak class at the source./game graphics rendering/ index.md, the broader real time rendering discipline these failures live inside./debugging/ index.md, the general systematic debugging craft this page specializes for WebGL./web performance/ index.md, the frame budget and profiling craft the GPU pipeline shares with the rest of the page.


Part 16. Tools.

Three.js, 3D on the Web: Tools.
The staff engineer's instrument panel for turning "nothing shows up" or "the tab is eating a gigabyte of VRAM" into a named object, a named GL call, and a named resource that failed to free, every tool below exists to answer which layer between your scene graph and the GPU is lying to you.

You already have the model. Rungs 1, 10 gave you a mental simulator: a scene graph of Object3Ds, composed transforms, materials compiled to shader programs, geometries and textures uploaded to GPU memory, all flushed to the screen by draw calls on a requestAnimationFrame cadence. Tools do not replace that model, they confirm or correct it. The apprentice sees a black canvas and starts randomly changing camera positions. The staff engineer says "black canvas with no error means the object is off screen, unlit, or degenerate, let me prove which," reaches for one helper, and knows in thirty seconds because they already know the three shapes that failure takes.

This page is the instrument panel: what each tool sees, how a staff engineer actually drives it (not the tutorial button tour), the one power move per tool, and, most important, the blind spot, the thing each instrument physically cannot show you. In Three.js the blind spots are unusually load bearing, because the single most expensive class of bug, leaked GPU memory, is invisible to the JavaScript heap profiler you'd instinctively reach for. Knowing what a tool can't see is what stops you concluding "memory's fine" while VRAM climbs toward a context loss.

The toolbox at a glance.

Core tools, deeply.

renderer.info, the meter on the GPU pipe.

What it is. A live object hanging off the renderer that reports the frame's real cost: render.calls (draw calls submitted), render.triangles, render.points, render.lines, render.frame (a monotonic frame counter), and, the ones that catch leaks, memory.geometries and memory.textures (counts of geometry and texture objects currently uploaded to the GPU), plus programs (the array of compiled shader programs). It is the one instrument that reports Three.js's own accounting of what it has put on the GPU.

How a staff engineer actually uses it. Not as a number you glance at once. The move is differential: read it as a baseline, perform an action (open a menu, load a level, mount and unmount a scene), read it again, and interpret the delta. Draw calls jumped from 40 to 4,000 when the inventory opened? You just found an instancing opportunity, and you found it without a profiler. But the highest value use is leak detection on memory.geometries / memory.textures: mount a scene, unmount it, and watch those counts. If they climb every cycle and never fall, you have a disposal bug, geometries and textures you allocated are still resident because nothing called dispose. That climbing count is the earliest, cheapest possible warning of the VRAM leak that will eventually crash the tab, and it appears in a console.log line, not a profiler.

The power move. Log renderer.info.memory on a timer (or a keypress) across many mount/unmount cycles and watch for a sawtooth that returns to baseline versus a staircase that only climbs. The staircase is a leak, full stop, and because the numbers are object counts, you can often name which asset by the size of each step (one big texture atlas per step vs. dozens of small geometries). This is the definitive test for Rung 10's disposal discipline, and it needs no external tooling.

Blind spot. It counts objects, not bytes. It will tell you 200 textures are resident; it will not tell you that one of them is a 4096 no 4096 uncompressed RGBA monster eating 64 MB while the other 199 are tiny. It also can't see GPU memory allocated outside Three.js's bookkeeping, and it says nothing about why a draw call is expensive, only how many there are. It's a resource meter, not a performance profiler; a scene with few draw calls can still be GPU bound on fill rate, and renderer.info will look innocent.

stats.js, the always on heartbeat.

What it is. mrdoob's tiny corner panel that shows one of three live readouts you can cycle: FPS (frames per second), MS (milliseconds per frame, the honest one, because FPS clamps at your display's refresh and hides headroom loss), and MB (JavaScript heap size, where the browser exposes it).

How a staff engineer actually uses it. Pinned to the MS panel, not FPS. FPS reads "60" whether you're spending 4 ms or 16 ms per frame, so it hides the erosion of headroom that precedes the cliff; MS shows you drifting from 6 ms toward 16 ms before frames actually drop, which is the window where the fix is cheap. You keep it up during all development so a regression announces itself the moment you introduce it, the light you added, the post processing pass you enabled, instead of being discovered later in a bug report.

The power move. Watch the MS panel while you toggle a single suspect (a light's castShadow, a post pass, a material swap). The instant jump in milliseconds when you flip one thing on is a controlled experiment that attributes cost to exactly that feature, a poor man's A/B profiler that takes one click.

Blind spot. The MB panel is the JavaScript heap only. This is the trap that defines Three.js debugging: GPU memory, geometries, textures, render targets, does not live in the JS heap and never appears here. You can leak half a gigabyte of VRAM with a perfectly flat stats.js MB line. For that leak you need renderer.info.memory, not this. stats.js also tells you that a frame was slow, never where the time went.

Three.js helpers, invisible math, made visible.

What it is. A family of debug objects you add to the scene that draw the things you otherwise have to imagine: AxesHelper (origin + orientation), GridHelper (a ground plane for scale), Box3Helper / BoxHelper (an object's bounding box), VertexNormalsHelper (which way each normal points), SkeletonHelper (the bones of a rigged model), CameraHelper (a camera's frustum, including, critically, a light's shadow camera), and per light helpers (DirectionalLightHelper, SpotLightHelper, PointLightHelper).

How a staff engineer actually uses it. To convert "nothing appears", the beginner's black canvas panic, into a seen answer instead of a guessed one. Add an AxesHelper and a GridHelper: now you can see whether the camera is even pointing at the origin, or whether your object loaded a thousand units away or at 0.001 scale. For the classic Rung 4 shadow bugs, CameraHelper on light.shadow.camera is the single most valuable tool in the whole guide: it draws the shadow camera's frustum as a wireframe box, so acne and peter panning stop being mysteries, you see that your shadow frustum is enormous (wasting texel density) or that it doesn't actually contain the object casting the shadow. VertexNormalsHelper instantly settles "why is my lit model black or inside out", flipped or missing normals become visible spikes.

The power move. When a shadow looks wrong, add a CameraHelper on light.shadow.camera and tighten the shadow camera's frustum bounds until the wireframe box just barely wraps the shadow casting geometry. You're not guessing at bias anymore; you're maximizing shadow map texel density by eye, which fixes acne at its root instead of masking it. This is the difference between tuning shadows in five minutes and flailing for an hour.

Blind spot. Helpers show geometry and orientation, never shading, color, or timing. A CameraHelper proves the frustum is right; it says nothing about whether your shadow bias is still wrong. They also add their own draw calls, so they distort renderer.info while active, read your real counts with the helpers removed.

Spector.js, the wiretap on the GPU conversation.

What it is. A browser extension (and embeddable library) that captures a single frame of WebGL and lays out every GL command that produced it: every state change, every bound texture and buffer, and, per draw call, the exact shader program, the uniform values, the attributes, and the framebuffer it drew into. It is the layer below Three.js.

How a staff engineer actually uses it. When the scene graph looks correct but the pixels are wrong, and you've exhausted the Three.js level explanations. Spector answers questions Three.js abstracts away: is this draw call even happening? what texture is actually bound to this sampler? is the framebuffer I think I'm rendering into the one that's bound? For a post processing chain (Rung 9) that produces a black screen, Spector shows you the sequence of render target writes and reads, so you can see the exact pass where the image went black, a missing input texture, a wrong buffer, a pass that never ran. It's how you debug an EffectComposer chain without guessing.

The power move. Capture a frame and inspect the draw calls in order to catch wasted work the model hides: hundreds of draw calls each touching the same tiny mesh (a missed instancing chance), or opaque objects drawn back to front defeating early Z, or a full screen pass running that nothing consumes. The raw call list makes redundant GPU work visible in a way renderer.info's aggregate counts cannot.

Blind spot. It's a single frame snapshot, so it's blind to anything temporal, a leak across frames, a stutter every few seconds, a bug that only appears after N frames. And it's overwhelming for high level questions: if your problem is "the camera's in the wrong place," Spector's thousand line GL trace is the wrong altitude entirely. Drop to Spector only after the Three.js level tools have said the scene should be correct.

Three.js DevTools / scene inspector, the tree without console.log.

What it is. An inspector (the official Three.js DevTools browser extension, or an equivalent in app scene panel) that shows the live scene graph tree: every Object3D, its transform, its material, and whether it's actually visible. It's the DOM inspector equivalent for your 3D world.

How a staff engineer actually uses it. Mostly to audit scenes you didn't hand build, a loaded glTF, where the hierarchy, the mesh names, and the material assignments came from an artist's export and may not match your assumptions. When Rung 6's "traverse and recolor a sub mesh by name" fails, the inspector shows you the actual node names and nesting, so you stop guessing at a string that doesn't exist. It's also the fastest way to confirm an object is truly in the scene and visible, versus present but parented to something invisible, a distinction that's tedious to check by logging.

The power move. Open a freshly loaded glTF in the inspector before writing any traversal code and read the real node tree, names, depth, which meshes share a material. You write your traverse/getObjectByName against ground truth instead of against the names you hoped the exporter used, and you skip the whole round of "it's null and I don't know why."

Blind spot. It shows structure and state, not cost or correctness of rendering. An object can be present, visible, and correctly parented in the tree and still render wrong because of a shader or texture issue the tree can't express. It's for "is it there and where," not "why does it look like that."

Chrome DevTools Performance panel + GPU track, the CPU vs GPU arbiter.

What it is. The browser's timeline recorder, which for a WebGL app shows the main thread JS work (your render loop, your update logic, matrix math) and a GPU track for the graphics work, aligned in time.

How a staff engineer actually uses it. To answer the one question that splits Rung 8's fixes into two disjoint camps: are you CPU bound or GPU bound? If the main thread is saturated submitting draw calls and updating matrices while the GPU track has idle gaps, you're CPU bound, the fix is fewer draw calls (instancing, merging), and buying a faster GPU does nothing. If the main thread finishes early and waits on a busy GPU track, you're GPU bound, the fix is less pixel/vertex work (smaller textures, cheaper shaders, LOD, less overdraw), and optimizing your JS does nothing. Reading which track is the bottleneck before choosing a fix is the entire discipline; the two mistakes cost days.

The power move. Record while resizing the window smaller and larger. If frame time scales with the number of pixels (worse when bigger, better when smaller), you're fragment/fill rate bound, overdraw or an expensive fragment shader, and no amount of draw call reduction will help. That single experiment localizes you to fill rate faster than any counter.

Blind spot. Browser GPU timing is coarse and driver dependent; the GPU track tells you the GPU was busy, rarely the exact shader or pass that owned it (that's Spector's job). It also can't see inside a draw call. Treat it as a CPU vs GPU classifier and a long task finder, not a per shader profiler.

lil gui, the tuning knobs for everything perceptual.

What it is. A tiny control panel (the maintained successor to dat.GUI) that binds live sliders, toggles, and color pickers to any object's properties.

How a staff engineer actually uses it. For every value in Three.js whose correct setting is found by eye, not computed: tone mapping exposure, light intensity and color, shadow bias and radius, PBR roughness/metalness, fog density, bloom threshold and strength. Wiring these to sliders turns a recompile and reload guessing loop into a real time search, you drag until it looks right, then read the number off the slider and hard code it. The staff move is recognizing which parameters are perceptual (tune them live) versus structural (reason about them), and only spending GUI real estate on the former.

The power move. Build a reusable debug panel for the perceptual parameters you re tune on every project, exposure, key light intensity, shadow bias, environment map intensity, so that grounding a new scene's lighting and color management (Rung 5's hardest, most eye dependent work) is a two minute slider session instead of a compile loop. The panel pays for itself the first time.

Blind spot. It only surfaces values you bind; it doesn't discover what's wrong. And live tuning perceptual values can mask a structural bug, if your color looks off because a texture's color space is set wrong, no exposure slider will truly fix it, only hide it. Use it to find correct values, not to paper over incorrect pipelines.

renderer.debug +, the shader compiler's error channel.

What it is. renderer.debug.checkShaderErrors (a boolean, on by default in development) makes the renderer check and report GLSL compile/link failures; renderer.debug.onShaderError is a callback that hands you the failing shader source and the driver's error log. forces Three.js to compile the shader programs a scene will need up front, rather than lazily on the first frame each material appears.

How a staff engineer actually uses it. When authoring ShaderMaterial/RawShaderMaterial or injecting GLSL via onBeforeCompile (Rung 9), a shader that fails to compile produces a silent black or a fallback, no exception. onShaderError is how you get the actual GLSL error with a line number instead of staring at a black mesh. And is the staff move for a different reason: calling it during a loading screen surfaces shader errors and pays the compile hitch before the user is interacting, so the first frame of gameplay doesn't stutter while a dozen programs compile on demand.

The power move. Precompile with behind your loading screen so every material's shader program exists before the scene goes live, this both eliminates the first appearance frame hitch and front loads any shader error into a moment you're watching, instead of a moment the user is.

Blind spot. It catches compile and link failures, not logic errors. A shader that compiles cleanly but computes the wrong color, a swapped UV, a wrong matrix multiply, a normal in the wrong space, passes every check here and still renders garbage. For that you're back to Spector (to see the uniforms/inputs) and reasoning about the math.

Choosing under pressure.

The right first tool depends entirely on the shape of the complaint. Match the symptom to the instrument:
"Nothing appears, black canvas, no error." Helpers first: AxesHelper + GridHelper to see if the camera even points at the origin, then a Box3Helper on the object to check it isn't at absurd scale or position. Check renderer.info.render.calls, zero draw calls means nothing's being submitted (empty scene, everything culled); non zero means it's drawing but off screen, unlit, or degenerate. This costs two lines and settles "where did it go" before you touch the camera.
"It's slow / the frame rate dropped." stats.js on the MS panel to confirm and quantify, then renderer.info for the draw call and triangle counts (a CPU side story), then the Performance panel's GPU track to classify CPU bound vs GPU bound. Only after that classification do you pick between instancing (CPU) and LOD/smaller textures (GPU), choosing before you classify is the classic days long mistake.
"Memory keeps climbing / the tab crashed after a while." renderer.info.memory across mount/unmount cycles, watch for the staircase in geometries and textures. Do not start with the JS heap profiler; the leak is almost always GPU resources it can't see. The staircase names the disposal bug.
"The scene graph looks right but the pixels are wrong" (a bad post processing chain, a texture not showing, a shadow that won't render). Spector.js to capture the frame and read the actual GL calls, which texture is bound, which pass ran, which framebuffer got written. This is when you drop below Three.js because Three.js says everything's fine.

Setup that pays rent.

The staff move is that the incident is not the time to start instrumenting. Everything below is configured before you need it, so a regression is a number that moves rather than a mystery you scramble to reproduce.
Keep stats.js and a renderer.info readout on screen in every dev build. The MS panel and the live draw call / memory counts should be visible from the first day of a project, gated behind a debug flag. Then the moment you add the light or the pass that costs you, the number jumps as you do it, you never have to bisect back to find which change caused the regression, because you watched it happen.
Instrument the mount/unmount leak test from day one. Wire a keypress (or an automated cycle) that mounts and unmounts your heaviest scene and logs renderer.info.memory. Run it before you have a leak, so the baseline sawtooth is known and any future staircase is obvious. Retrofitting leak detection after VRAM is already climbing means guessing which of a hundred assets you forgot to dispose.
Establish disposal discipline as an architectural default, not a cleanup pass. Rung 10's whole lesson is that geometries, materials, textures, and render targets are not garbage collected, so bake dispose into the teardown of every scene/component boundary when you write it, and pair every //render target with its owner's disposal path. This is instrumentation of a kind: it makes the leak structurally impossible instead of something you hunt later.
Ship a reusable perceptual tuning panel (lil gui) with your renderer setup. Exposure, key light intensity, shadow bias, environment intensity, tone mapping operator, the values you re tune on every scene. Having the panel ready means grounding a new scene's lighting and color management is a slider session, not a recompile loop, and it doubles as live documentation of which knobs matter.
Turn on shader error reporting and precompile behind your loading screen. Keep renderer.debug.onShaderError wired to a visible log during development, and call while assets load. Shader errors and first frame compile hitches then surface during loading, a moment you control, instead of ambushing the user on first interaction.
Standardize a shadow camera CameraHelper toggle. Any project that uses shadows should be able to flip on a CameraHelper bound to light.shadow.camera with one key. The shadow frustum box is the fastest cure for the acne/peter panning bugs that otherwise eat an afternoon, and having it one keystroke away means you actually use it.

See also.
Debugging at Staff Level, the playbook for when the scene is already misbehaving and you need to localize the fault fast.
Concepts, the ten rung ladder these instruments are pointed at.
Dictionary, every term the tools above assume you already own.
L08, Performance: Draw Calls, Instancing, Culling, LOD, reading renderer.info and the profiler to find the real bottleneck, in depth.
L10, Memory, Disposal, and Scene Architecture, the leak detection workflow renderer.info.memory powers./game graphics rendering/ index.md, the broader real time rendering discipline this sits inside./web performance/ index.md, the frame budget and profiling craft the WebGL layer shares with the rest of the page.


Part 17. Dictionary.

Three.js, 3D on the Web: Dictionary.
Exhaustive, alphabetically sorted glossary of Three.js terms of art. Each entry is defined plainly in 1, 3 sentences, with a brief example where it helps clarity. Verify version specific details against the current Three.js docs at threejs.org.

A.

AmbientLight, A light that illuminates every object in the scene equally from all directions, casting no shadows. It simulates the soft, directionless fill light present in a real environment (sky bounce, room ambient). Use it sparingly to lift shadows rather than as a primary light source; too much flattens the sense of form.

AnimationAction, A controller object returned by that lets you play, pause, stop, loop, and crossfade an AnimationClip on a specific object. You set properties like loop, clampWhenFinished, timeScale, and weight on the action before calling.

AnimationClip, A reusable, named package of keyframe tracks that describes how one or more object properties (position, rotation, morph weights, etc.) change over time. Clips are usually loaded from a glTF file but can be authored in code with KeyframeTrack objects.

AnimationMixer, The runtime engine that plays AnimationClips on a specific root object (or its subtree). You call every frame so it advances the playhead and writes interpolated values back into the scene graph.

anisotropy, A texture filtering setting (texture.anisotropy) that sharpens textures viewed at oblique angles, at the cost of extra texture samples per fragment. Without anisotropic filtering, surfaces like roads or floors look blurry when seen from a low angle; setting anisotropy to the renderer's maximizes quality.

AssetManager / LoadingManager, Three.js's LoadingManager is a coordinator object passed to loaders that fires onStart, onProgress, onLoad, and onError callbacks as resources load. It lets you track overall loading progress across many simultaneous asset fetches.

B.

bloom, A post processing effect (available in ) that makes bright areas bleed light into surrounding pixels, simulating the way camera lenses and eyes perceive intense light sources. Bloom is driven by a luminance threshold and a blur strength/radius.

BufferAttribute, A typed array (e.g., Float32Array) plus metadata (item size, count) that stores one per vertex data channel, positions, normals, UVs, colors, etc. It lives on a BufferGeometry and is uploaded directly to the GPU as a VBO.

BufferGeometry, The fundamental geometry container in Three.js, holding one or more BufferAttributes that define vertex data. It replaced the old Geometry class and maps closely to how WebGL actually stores mesh data, making it more efficient.

C.

camera near / far, The distances from the camera at which the view frustum begins and ends; fragments outside this range are clipped. Keeping the near/far ratio as tight as possible (e.g., 0.1/1000 rather than 0.001/100000) preserves depth buffer precision and reduces z fighting.

canvas, The HTML element that WebGLRenderer draws into. Three.js creates one automatically (accessible as renderer.domElement) unless you pass an existing canvas in the renderer options.

castShadow / receiveShadow, Per object boolean flags that control shadow participation. means the object projects a shadow; means shadow maps are sampled on its surface. Both flags must be set correctly, and the light must also have.

clock (THREE.Clock), A utility that wraps and provides (time since last call) and. Use it to drive delta time, based animation so movement speed stays consistent regardless of frame rate.

color space (sRGB vs linear), Human readable colors and most image textures are stored in sRGB (gamma corrected), while lighting math must happen in linear space. Three.js converts automatically when you set for color textures and leave data textures (normal maps, roughness maps) in linear space.

CubeCamera, A special camera that renders the scene into all six faces of a WebGLCubeRenderTarget in a single pass, producing a real time environment map. Use it to create dynamic reflections on shiny objects that change as the scene changes.

CubeRenderTarget, A render target backed by a cube texture (six 2D textures arranged as a cube's faces). It is the output of CubeCamera and can be fed into a material as its envMap.

D.

delta time, The elapsed wall clock time (in seconds) between the previous frame and the current frame. Multiplying velocities and animation rates by delta time makes motion frame rate, independent.

DirectionalLight, A light that emits parallel rays from a single direction, simulating a distant source like the sun. Its position sets the direction (from position toward the origin), and it supports shadow maps via an orthographic shadow camera.

dispose, The method you call on geometries, materials, textures, and render targets to release their GPU memory (WebGL buffers and textures). Failing to call dispose on objects you no longer need causes VRAM leaks; Three.js does not garbage collect GPU resources automatically.

draw call, A single command sent to the GPU to render a batch of geometry with a given material. Each Mesh with a unique material typically generates one draw call per frame; reducing draw calls (via instancing, geometry merging, or atlasing) is a primary performance lever.

Draco compression, A geometry compression algorithm (from Google) that dramatically shrinks the size of mesh position and attribute data in glTF files. Requires loading the DRACOLoader alongside GLTFLoader and pointing it at the Draco decoder WASM/JS files.

E.

EffectComposer, A post processing pipeline from that chains multiple Pass objects, rendering each into an intermediate WebGLRenderTarget and feeding the result to the next. Replace your call with when using post processing.

environment map (IBL, Image Based Lighting), A 360° HDR image (equirectangular or cube) stored as a texture that represents the real world lighting environment. When set on scene.environment, Three.js uses it for physically based reflections and ambient diffuse lighting on MeshStandardMaterial and MeshPhysicalMaterial.

envMapIntensity, A multiplier (on MeshStandardMaterial and MeshPhysicalMaterial) that scales the contribution of the environment map to reflections and ambient lighting. Lower values make the environment less dominant; higher values push reflections brighter than the source image.

F.

fragment shader, The GLSL program that runs once per rasterized pixel (fragment) and outputs a final color (and optionally depth). It receives interpolated varying values from the vertex shader and reads uniform data like textures and light parameters.

frustum, The pyramid shaped volume of space visible to a perspective camera, bounded by six planes (near, far, left, right, top, bottom). Only objects (or portions of objects) inside the frustum appear on screen.

frustum culling, The process of skipping the draw call for any object whose bounding sphere or box lies entirely outside the camera frustum. Three.js performs frustum culling automatically on every Mesh that has (the default), saving GPU time for off screen objects.

FXAA / SMAA, Fast Approximate Anti Aliasing and Subpixel Morphological Anti Aliasing are screen space post processing passes that smooth jagged edges without the GPU cost of native MSAA. FXAAShader is simpler and cheaper; SMAAPass produces higher quality results, especially on fine details and text.

G.

geometry merging, The technique of combining multiple BufferGeometry instances into one using, so they render in a single draw call. Effective for large numbers of static, same material objects (e.g., a tiled floor), but the merged object can no longer be individually transformed or culled.

glTF (GL Transmission Format), The de facto standard open format for 3D assets on the web, defined by Khronos. A file is JSON referencing separate (geometry) and image files; a file bundles everything into one binary blob. Three.js's GLTFLoader supports the full spec including animations, skins, morph targets, and PBR materials.

GLTFLoader, The Three.js loader for glTF/GLB files, found in. It returns a gltf object with (a Group), and. Pair it with DRACOLoader and KTX2Loader for compressed variants.

GLSL (OpenGL Shading Language), The C like programming language used to write vertex and fragment shaders that run on the GPU. Three.js's built in materials are written in GLSL; you interact with it directly via ShaderMaterial and RawShaderMaterial.

Group, A subclass of Object3D that has no geometry or material of its own but acts as a scene graph node to parent and transform multiple child objects together. Translating or rotating a Group moves all its children in concert.

H.

HemisphereLight, A light that simulates outdoor sky lighting with two colors: one for rays coming from above (sky color) and one for rays from below (ground color). It provides a cheap, shadow free ambient gradient that looks more natural than a flat AmbientLight.

I.

IBL, See environment map (IBL).

indexed geometry, A BufferGeometry that uses an index BufferAttribute (an array of integers) to reference vertices by position, allowing vertices to be shared across multiple triangles. Non indexed geometry duplicates vertex data for each triangle; indexed geometry saves memory and can improve GPU cache efficiency.

InstancedMesh, A subclass of Mesh that renders many copies of the same geometry and material in a single draw call by encoding a per instance transformation matrix (and optional color) in a GPU buffer. Ideal for repeating objects like trees, particles, or bullets, far cheaper than one Mesh per copy.

J.

JSONLoader / ObjectLoader, Legacy loaders for Three.js's own scene format. The format is deprecated in favor of glTF; ObjectLoader still works for round trips but should not be used for new asset pipelines.

K.

KTX2 / Basis texture, KTX2 is a container format for GPU compressed textures (BC, ETC, ASTC) that can be transcoded at load time to the format the device's GPU natively supports. Basis Universal is the transcoding layer. Three.js provides KTX2Loader (backed by the BasisTextureLoader) to load these; they save VRAM and bandwidth versus PNG/JPEG.

L.

Layer, A bitmask system  that lets you control which cameras render which objects and which objects are tested by Raycaster. A camera only renders objects whose layer bitmask overlaps its own.

Level of Detail (LOD), A technique where a distant object uses a simpler (lower polygon) version of its mesh to save GPU work. Three.js has a built in LOD class that automatically switches between child meshes based on the distance from the camera.

LoadingManager, See AssetManager / LoadingManager.

M.

material side, The side property on a material (THREE.FrontSide, THREE.BackSide, THREE.DoubleSide) controls which faces of a mesh are rendered. The default FrontSide is most efficient; DoubleSide doubles fragment shader work.

MeshBasicMaterial, The simplest material: renders a flat color or texture with no lighting calculations. Useful for UI quads, wireframes, debug helpers, and objects that intentionally ignore lights (e.g., the sky).

MeshPhysicalMaterial, An extension of MeshStandardMaterial that adds physically accurate clearcoat, sheen, transmission (glass/water), iridescence, and anisotropy. It is the most realistic material but also the most expensive to shade.

MeshStandardMaterial, Three.js's primary PBR material, implementing a metalness/roughness workflow. It responds correctly to all Three.js light types and environment maps; the default choice for realistic surfaces.

Mesh, The most common visible object, combining a BufferGeometry (shape) with a Material (appearance). is the bread and butter of a Three.js scene.

mipmap, A pre filtered series of progressively halved copies of a texture (1024 becomes 512 becomes 256 becomes. becomes 1 no 1), generated automatically when. The GPU picks the mip level that best matches the on screen texel density, eliminating shimmering and reducing aliasing at distance.

morph targets, Per vertex position (and optionally normal) offsets stored on a geometry that can be blended at runtime to deform a mesh without a skeleton. They are used for facial expressions, cloth simulation bakes, and shape based animations; AnimationClip can drive them via NumberKeyframeTrack.

N.

normal map, A texture whose RGB channels encode surface normal directions in tangent space, giving the illusion of fine surface detail (bumps, scratches) without adding geometry. It is a data texture and must be kept in linear color space, do not set on it.

normalized device coordinates (NDC), The coordinate system the GPU uses after the vertex shader runs, where visible positions range from −1 to +1 on X and Y, and 0 to 1 (or −1 to 1, depending on convention) on Z. Three.js's accepts a 2D NDC mouse position to cast a ray.

O.

Object3D, The base class for almost everything in a Three.js scene: cameras, lights, meshes, groups, and helpers all extend it. It provides position, rotation, quaternion, scale, parent, children, matrixWorld, add, remove, traverse, and more.

onBeforeCompile, A callback on any Material that receives the shader program source strings just before Three.js compiles them. You can inject custom GLSL into the built in shaders to extend them without writing a full ShaderMaterial, e.g., to add vertex displacement or a custom color effect.

OrbitControls, A camera control helper from that lets the user rotate, pan, and zoom the camera around a target point with mouse/touch input. Call each frame (mandatory if enableDamping is true).

OrthographicCamera, A camera that projects 3D space without perspective foreshortening, parallel lines remain parallel in the image. Defined by left, right, top, bottom, near, and far planes. Useful for 2D UIs, isometric games, and technical/architectural views.

overdraw / fill rate, Overdraw is the condition where many fragments are shaded for the same screen pixel because opaque geometry is rendered back to front (or transparent geometry piles up). Fill rate is the GPU's capacity to shade pixels per second; excessive overdraw exhausts it and tanks frame rate.

P.

PBR metalness/roughness, The physically based rendering workflow used by MeshStandardMaterial. metalness (0 = dielectric, 1 = metal) controls how the surface reflects color; roughness (0 = mirror, 1 = fully diffuse) controls how sharp or blurred reflections are. Combined with IBL and correct color spaces, they produce realistic materials across many lighting conditions.

PerspectiveCamera, The most common camera, which mimics a real camera lens by projecting farther objects smaller. Defined by field of view (FOV in degrees), aspect ratio, near plane, and far plane.

peter panning, A shadow artifact where an object's shadow appears disconnected from its base, making the object look like it is floating. Caused by shadow.bias being set too large (too positive). Reduce the bias toward zero until the shadow rejoins the object.

PointLight, A light that radiates in all directions from a single point in space, simulating a light bulb. It attenuates with distance (controlled by decay and distance), and can cast shadows via a cube shadow map (six face render, which is expensive).

post processing, Running one or more full screen shader passes over the rendered image to add effects like bloom, depth of field, color grading, and anti aliasing. In Three.js this is done via EffectComposer and a chain of Pass objects from.

R.

RawShaderMaterial, Like ShaderMaterial but Three.js injects nothing into your GLSL, no built in uniforms, no precision declarations, no includes. You write the complete shader from scratch. Necessary for maximum control but requires more boilerplate.

Raycaster, An object that casts a ray through the scene and returns an array of intersections (hit objects, distances, face indices, UV coordinates). sets up the ray from a 2D screen point; performs the test.

react three fiber (R3F), A React renderer for Three.js (from the package) that lets you declare a Three.js scene with JSX components. It maps React component trees to Three.js objects, handles the render loop, and integrates with React's reconciler so you can manage 3D state the same way you manage UI state.

render pass, One step in an EffectComposer pipeline, implemented as a class extending Pass. The base RenderPass renders the scene into a texture; subsequent passes (like BloomPass or ShaderPass) process that texture and write their output. Each pass can read from and write to WebGLRenderTargets.

render target (WebGLRenderTarget), An off screen framebuffer that redirects rendering into. The resulting texture can then be used as input for post processing, reflections, shadow maps, or any other effect.

requestAnimationFrame, The browser API that schedules a callback just before the browser paints the next frame, typically at the display's refresh rate. The standard Three.js render loop calls inside a requestAnimationFrame callback, then re schedules itself.

S.

Scene, The root container for everything you want to render: meshes, lights, cameras, helpers, and fog. creates an empty scene; you add objects with.

shadow bias, A small offset (light.shadow.bias) added to the shadow map depth comparison to prevent self shadowing artifacts (shadow acne), where a surface incorrectly shadows itself due to floating point imprecision. Negative values push the shadow closer to the caster; values too large cause peter panning.

shadow map, A depth texture rendered from the light's point of view, stored on light.shadow.map. During the main render pass, each fragment looks up the shadow map to determine if it is in shadow. WebGLRenderer supports PCFSoftShadowMap (smooth edges) and VSMShadowMap (variance based, fewer artifacts on blurry shadows).

ShaderMaterial, A material where you supply your own GLSL vertexShader and fragmentShader strings, plus a uniforms object. Three.js still injects built in uniforms (matrices, lights) and chunks, so you can mix custom code with Three.js's lighting math.

Skeleton, A hierarchy of Bone objects (which are Object3Ds) that drives a SkinnedMesh. The skeleton stores the bind pose inverse matrices used to compute skin deformation.

SkinnedMesh, A Mesh that deforms its geometry based on a Skeleton, enabling character animation with bones. Each vertex has skinIndex and skinWeight attributes specifying which bones influence it and by how much.

SpotLight, A light that emits a cone of light from a point toward a target, like a stage spotlight or flashlight. Configurable by angle (cone half angle), penumbra (soft edge), and distance/decay. Supports shadow maps via a perspective shadow camera.

SSAO (Screen Space Ambient Occlusion), A post processing effect that darkens creases and corners by estimating how much ambient light reaches each screen pixel based on nearby depth values. Three.js provides SSAOPass in the postprocessing examples; it greatly improves perceived depth and contact shadows.

sRGB, See color space (sRGB vs linear).

T.

Texture, A THREE.Texture wraps an image (or canvas, video, data array) and controls how it is sampled on a surface: filtering (minFilter, magFilter), wrapping (wrapS, wrapT), repeat, offset, and color space. Textures are uploaded to the GPU the first time a material that uses them is rendered.

TextureLoader, A utility for asynchronously loading image files into Texture objects. Returns the texture synchronously (initially blank) and populates it when the image arrives.

tone mapping, The process of compressing a high dynamic range (HDR) linear render into the 0, 1 range a display can show, while preserving the perception of bright and dark areas. Set via renderer.toneMapping (e.g., THREE.ACESFilmicToneMapping) and renderer.toneMappingExposure. Combine with for correct output.

U.

uniform, A GLSL variable declared with the uniform keyword whose value is set once per draw call from JavaScript and is the same for every vertex and fragment in that call. Matrices, textures, colors, and time values are all typically passed as uniforms.

UV coordinates, Per vertex 2D coordinates (U horizontal, V vertical, each typically 0, 1) stored in a BufferAttribute named uv that tell the GPU which part of a texture maps to each vertex. Textures are stretched, tiled, or trimmed according to the UV layout baked into the geometry.

V.

varying, A GLSL variable declared with varying (or out/in in GLSL 3.x) that is written by the vertex shader and automatically interpolated across the triangle's surface before being read by the fragment shader. UV coordinates and vertex colors are typically passed this way.

vertex normals, Per vertex vec3 vectors perpendicular to the local surface, stored in the normal BufferAttribute. Lighting calculations (diffuse, specular, normal mapping) depend on accurate normals; calculates smooth normals by averaging adjacent face normals.

vertex shader, The GLSL program that runs once per vertex and must output gl Position, the clip space position of that vertex. It can also compute and pass data (varyings) to the fragment shader, transformed normals, UVs, custom per vertex values.

VRAM budget, The finite amount of GPU video memory available for textures, geometry buffers, render targets, and shader programs. Exceeding it forces the GPU to page data through slower system RAM or causes crashes. Profile with renderer.info and call dispose on unused assets.

W.

WebGLRenderer, The main Three.js renderer that translates your scene graph into WebGL draw calls. Constructed with and configured with properties like setSize, setPixelRatio, shadowMap, toneMapping, and outputColorSpace.

WebGLRenderer.info, A read only diagnostic object (renderer.info) that reports per frame statistics: render.calls (draw calls), render.triangles, render.points, render.lines, memory.geometries, and memory.textures. Invaluable for performance profiling and detecting memory leaks from un disposed assets.

WebGL context loss, A browser event fired when the GPU reclaims the WebGL context (e.g., too many tabs, driver reset, mobile backgrounding). Listen for it via and webglcontextrestored to rebuild GPU resources. Three.js does not restore contexts automatically.

Last updated: 2026 06 13. Always cross reference with the official Three.js documentation at threejs.org/docs for the current API, as Three.js releases frequently and APIs evolve.
