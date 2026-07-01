# Three.js — 3D on the Web: Dictionary

> Exhaustive, alphabetically sorted glossary of Three.js terms of art. Each entry is defined plainly in 1–3 sentences, with a brief example where it helps clarity. Verify version-specific details against the current Three.js docs at threejs.org.

---

## A

**AmbientLight** — A light that illuminates every object in the scene equally from all directions, casting no shadows. It simulates the soft, directionless fill light present in a real environment (sky bounce, room ambient). Use it sparingly to lift shadows rather than as a primary light source; too much flattens the sense of form.

**AnimationAction** — A controller object returned by `AnimationMixer.clipAction(clip)` that lets you play, pause, stop, loop, and crossfade an `AnimationClip` on a specific object. You set properties like `loop`, `clampWhenFinished`, `timeScale`, and `weight` on the action before calling `.play()`.

**AnimationClip** — A reusable, named package of keyframe tracks that describes how one or more object properties (position, rotation, morph weights, etc.) change over time. Clips are usually loaded from a glTF file but can be authored in code with `KeyframeTrack` objects.

**AnimationMixer** — The runtime engine that plays `AnimationClip`s on a specific root object (or its subtree). You call `mixer.update(deltaTime)` every frame so it advances the playhead and writes interpolated values back into the scene graph.

**anisotropy** — A texture-filtering setting (`texture.anisotropy`) that sharpens textures viewed at oblique angles, at the cost of extra texture samples per fragment. Without anisotropic filtering, surfaces like roads or floors look blurry when seen from a low angle; setting anisotropy to the renderer's `capabilities.getMaxAnisotropy()` maximizes quality.

**AssetManager / LoadingManager** — Three.js's `LoadingManager` is a coordinator object passed to loaders that fires `onStart`, `onProgress`, `onLoad`, and `onError` callbacks as resources load. It lets you track overall loading progress across many simultaneous asset fetches.

---

## B

**bloom** — A post-processing effect (available in `three/examples/jsm/postprocessing/UnrealBloomPass`) that makes bright areas bleed light into surrounding pixels, simulating the way camera lenses and eyes perceive intense light sources. Bloom is driven by a luminance threshold and a blur strength/radius.

**BufferAttribute** — A typed array (e.g., `Float32Array`) plus metadata (item size, count) that stores one per-vertex data channel — positions, normals, UVs, colors, etc. It lives on a `BufferGeometry` and is uploaded directly to the GPU as a VBO.

**BufferGeometry** — The fundamental geometry container in Three.js, holding one or more `BufferAttribute`s that define vertex data. It replaced the old `Geometry` class and maps closely to how WebGL actually stores mesh data, making it more efficient.

---

## C

**camera near / far** — The distances from the camera at which the view frustum begins and ends; fragments outside this range are clipped. Keeping the near/far ratio as tight as possible (e.g., 0.1/1000 rather than 0.001/100000) preserves depth-buffer precision and reduces z-fighting.

**canvas** — The HTML `<canvas>` element that `WebGLRenderer` draws into. Three.js creates one automatically (accessible as `renderer.domElement`) unless you pass an existing canvas in the renderer options.

**castShadow / receiveShadow** — Per-object boolean flags that control shadow participation. `mesh.castShadow = true` means the object projects a shadow; `mesh.receiveShadow = true` means shadow maps are sampled on its surface. Both flags must be set correctly, and the light must also have `light.castShadow = true`.

**clock (THREE.Clock)** — A utility that wraps `performance.now()` and provides `.getDelta()` (time since last call) and `.getElapsedTime()`. Use it to drive delta-time–based animation so movement speed stays consistent regardless of frame rate.

**color space (sRGB vs linear)** — Human-readable colors and most image textures are stored in sRGB (gamma-corrected), while lighting math must happen in linear space. Three.js converts automatically when you set `texture.colorSpace = THREE.SRGBColorSpace` for color textures and leave data textures (normal maps, roughness maps) in linear space.

**CubeCamera** — A special camera that renders the scene into all six faces of a `WebGLCubeRenderTarget` in a single pass, producing a real-time environment map. Use it to create dynamic reflections on shiny objects that change as the scene changes.

**CubeRenderTarget** — A render target backed by a cube texture (six 2D textures arranged as a cube's faces). It is the output of `CubeCamera` and can be fed into a material as its `envMap`.

---

## D

**delta time** — The elapsed wall-clock time (in seconds) between the previous frame and the current frame. Multiplying velocities and animation rates by delta time makes motion frame-rate–independent: `position.x += speed * deltaTime`.

**DirectionalLight** — A light that emits parallel rays from a single direction, simulating a distant source like the sun. Its position sets the direction (from position toward the origin), and it supports shadow maps via an orthographic shadow camera.

**dispose()** — The method you call on geometries, materials, textures, and render targets to release their GPU memory (WebGL buffers and textures). Failing to call `dispose()` on objects you no longer need causes VRAM leaks; Three.js does not garbage-collect GPU resources automatically.

**draw call** — A single command sent to the GPU to render a batch of geometry with a given material. Each `Mesh` with a unique material typically generates one draw call per frame; reducing draw calls (via instancing, geometry merging, or atlasing) is a primary performance lever.

**Draco compression** — A geometry compression algorithm (from Google) that dramatically shrinks the size of mesh position and attribute data in glTF files. Requires loading the `DRACOLoader` alongside `GLTFLoader` and pointing it at the Draco decoder WASM/JS files.

---

## E

**EffectComposer** — A post-processing pipeline from `three/examples/jsm/postprocessing/EffectComposer` that chains multiple `Pass` objects, rendering each into an intermediate `WebGLRenderTarget` and feeding the result to the next. Replace your `renderer.render()` call with `composer.render()` when using post-processing.

**environment map (IBL — Image-Based Lighting)** — A 360° HDR image (equirectangular or cube) stored as a texture that represents the real-world lighting environment. When set on `scene.environment`, Three.js uses it for physically based reflections and ambient diffuse lighting on `MeshStandardMaterial` and `MeshPhysicalMaterial`.

**envMapIntensity** — A multiplier (on `MeshStandardMaterial` and `MeshPhysicalMaterial`) that scales the contribution of the environment map to reflections and ambient lighting. Lower values make the environment less dominant; higher values push reflections brighter than the source image.

---

## F

**fragment shader** — The GLSL program that runs once per rasterized pixel (fragment) and outputs a final color (and optionally depth). It receives interpolated `varying` values from the vertex shader and reads `uniform` data like textures and light parameters.

**frustum** — The pyramid-shaped volume of space visible to a perspective camera, bounded by six planes (near, far, left, right, top, bottom). Only objects (or portions of objects) inside the frustum appear on screen.

**frustum culling** — The process of skipping the draw call for any object whose bounding sphere or box lies entirely outside the camera frustum. Three.js performs frustum culling automatically on every `Mesh` that has `frustumCulled = true` (the default), saving GPU time for off-screen objects.

**FXAA / SMAA** — Fast Approximate Anti-Aliasing and Subpixel Morphological Anti-Aliasing are screen-space post-processing passes that smooth jagged edges without the GPU cost of native MSAA. `FXAAShader` is simpler and cheaper; `SMAAPass` produces higher quality results, especially on fine details and text.

---

## G

**geometry merging** — The technique of combining multiple `BufferGeometry` instances into one using `BufferGeometryUtils.mergeGeometries()`, so they render in a single draw call. Effective for large numbers of static, same-material objects (e.g., a tiled floor), but the merged object can no longer be individually transformed or culled.

**glTF (GL Transmission Format)** — The de-facto standard open format for 3D assets on the web, defined by Khronos. A `.gltf` file is JSON referencing separate `.bin` (geometry) and image files; a `.glb` file bundles everything into one binary blob. Three.js's `GLTFLoader` supports the full spec including animations, skins, morph targets, and PBR materials.

**GLTFLoader** — The Three.js loader for glTF/GLB files, found in `three/examples/jsm/loaders/GLTFLoader`. It returns a `gltf` object with `.scene` (a `Group`), `.animations`, `.cameras`, and `.asset`. Pair it with `DRACOLoader` and `KTX2Loader` for compressed variants.

**GLSL (OpenGL Shading Language)** — The C-like programming language used to write vertex and fragment shaders that run on the GPU. Three.js's built-in materials are written in GLSL; you interact with it directly via `ShaderMaterial` and `RawShaderMaterial`.

**Group** — A subclass of `Object3D` that has no geometry or material of its own but acts as a scene-graph node to parent and transform multiple child objects together. Translating or rotating a `Group` moves all its children in concert.

---

## H

**HemisphereLight** — A light that simulates outdoor sky lighting with two colors: one for rays coming from above (sky color) and one for rays from below (ground color). It provides a cheap, shadow-free ambient gradient that looks more natural than a flat `AmbientLight`.

---

## I

**IBL** — See *environment map (IBL)*.

**indexed geometry** — A `BufferGeometry` that uses an `index` `BufferAttribute` (an array of integers) to reference vertices by position, allowing vertices to be shared across multiple triangles. Non-indexed geometry duplicates vertex data for each triangle; indexed geometry saves memory and can improve GPU cache efficiency.

**InstancedMesh** — A subclass of `Mesh` that renders many copies of the same geometry and material in a single draw call by encoding a per-instance transformation matrix (and optional color) in a GPU buffer. Ideal for repeating objects like trees, particles, or bullets — far cheaper than one `Mesh` per copy.

---

## J

**JSONLoader / ObjectLoader** — Legacy loaders for Three.js's own `.json` scene format. The format is deprecated in favor of glTF; `ObjectLoader` still works for `scene.toJSON()` round-trips but should not be used for new asset pipelines.

---

## K

**KTX2 / Basis texture** — KTX2 is a container format for GPU-compressed textures (BC, ETC, ASTC) that can be transcoded at load time to the format the device's GPU natively supports. Basis Universal is the transcoding layer. Three.js provides `KTX2Loader` (backed by the `BasisTextureLoader`) to load these; they save VRAM and bandwidth versus PNG/JPEG.

---

## L

**Layer** — A bitmask system (`object.layers.set(n)`) that lets you control which cameras render which objects and which objects are tested by `Raycaster`. A camera only renders objects whose layer bitmask overlaps its own.

**Level of Detail (LOD)** — A technique where a distant object uses a simpler (lower-polygon) version of its mesh to save GPU work. Three.js has a built-in `LOD` class that automatically switches between child meshes based on the distance from the camera.

**LoadingManager** — See *AssetManager / LoadingManager*.

---

## M

**material side** — The `side` property on a material (`THREE.FrontSide`, `THREE.BackSide`, `THREE.DoubleSide`) controls which faces of a mesh are rendered. The default `FrontSide` is most efficient; `DoubleSide` doubles fragment-shader work.

**MeshBasicMaterial** — The simplest material: renders a flat color or texture with no lighting calculations. Useful for UI quads, wireframes, debug helpers, and objects that intentionally ignore lights (e.g., the sky).

**MeshPhysicalMaterial** — An extension of `MeshStandardMaterial` that adds physically accurate clearcoat, sheen, transmission (glass/water), iridescence, and anisotropy. It is the most realistic material but also the most expensive to shade.

**MeshStandardMaterial** — Three.js's primary PBR material, implementing a metalness/roughness workflow. It responds correctly to all Three.js light types and environment maps; the default choice for realistic surfaces.

**Mesh** — The most common visible object, combining a `BufferGeometry` (shape) with a `Material` (appearance). `new THREE.Mesh(geometry, material)` is the bread-and-butter of a Three.js scene.

**mipmap** — A pre-filtered series of progressively halved copies of a texture (1024 → 512 → 256 → … → 1×1), generated automatically when `texture.generateMipmaps = true`. The GPU picks the mip level that best matches the on-screen texel density, eliminating shimmering and reducing aliasing at distance.

**morph targets** — Per-vertex position (and optionally normal) offsets stored on a geometry that can be blended at runtime to deform a mesh without a skeleton. They are used for facial expressions, cloth simulation bakes, and shape-based animations; `AnimationClip` can drive them via `NumberKeyframeTrack`.

---

## N

**normal map** — A texture whose RGB channels encode surface normal directions in tangent space, giving the illusion of fine surface detail (bumps, scratches) without adding geometry. It is a data texture and must be kept in linear color space — do **not** set `colorSpace = SRGBColorSpace` on it.

**normalized device coordinates (NDC)** — The coordinate system the GPU uses after the vertex shader runs, where visible positions range from −1 to +1 on X and Y, and 0 to 1 (or −1 to 1, depending on convention) on Z. Three.js's `Raycaster.setFromCamera()` accepts a 2D NDC mouse position to cast a ray.

---

## O

**Object3D** — The base class for almost everything in a Three.js scene: cameras, lights, meshes, groups, and helpers all extend it. It provides `position`, `rotation`, `quaternion`, `scale`, `parent`, `children`, `matrixWorld`, `add()`, `remove()`, `traverse()`, and more.

**onBeforeCompile** — A callback on any `Material` that receives the shader program source strings just before Three.js compiles them. You can inject custom GLSL into the built-in shaders to extend them without writing a full `ShaderMaterial`, e.g., to add vertex displacement or a custom color effect.

**OrbitControls** — A camera-control helper from `three/examples/jsm/controls/OrbitControls` that lets the user rotate, pan, and zoom the camera around a target point with mouse/touch input. Call `controls.update()` each frame (mandatory if `enableDamping` is true).

**OrthographicCamera** — A camera that projects 3D space without perspective foreshortening — parallel lines remain parallel in the image. Defined by left, right, top, bottom, near, and far planes. Useful for 2D UIs, isometric games, and technical/architectural views.

**overdraw / fill-rate** — Overdraw is the condition where many fragments are shaded for the same screen pixel because opaque geometry is rendered back-to-front (or transparent geometry piles up). Fill-rate is the GPU's capacity to shade pixels per second; excessive overdraw exhausts it and tanks frame rate.

---

## P

**PBR metalness/roughness** — The physically based rendering workflow used by `MeshStandardMaterial`. `metalness` (0 = dielectric, 1 = metal) controls how the surface reflects color; `roughness` (0 = mirror, 1 = fully diffuse) controls how sharp or blurred reflections are. Combined with IBL and correct color spaces, they produce realistic materials across many lighting conditions.

**PerspectiveCamera** — The most common camera, which mimics a real camera lens by projecting farther objects smaller. Defined by field of view (FOV in degrees), aspect ratio, near plane, and far plane: `new THREE.PerspectiveCamera(75, width/height, 0.1, 1000)`.

**peter-panning** — A shadow artifact where an object's shadow appears disconnected from its base, making the object look like it is floating. Caused by `shadow.bias` being set too large (too positive). Reduce the bias toward zero until the shadow rejoins the object.

**PointLight** — A light that radiates in all directions from a single point in space, simulating a light bulb. It attenuates with distance (controlled by `decay` and `distance`), and can cast shadows via a cube shadow map (six-face render, which is expensive).

**post-processing** — Running one or more full-screen shader passes over the rendered image to add effects like bloom, depth of field, color grading, and anti-aliasing. In Three.js this is done via `EffectComposer` and a chain of `Pass` objects from `three/examples/jsm/postprocessing/`.

---

## R

**RawShaderMaterial** — Like `ShaderMaterial` but Three.js injects **nothing** into your GLSL — no built-in uniforms, no precision declarations, no includes. You write the complete shader from scratch. Necessary for maximum control but requires more boilerplate.

**Raycaster** — An object that casts a ray through the scene and returns an array of intersections (hit objects, distances, face indices, UV coordinates). `raycaster.setFromCamera(mouse, camera)` sets up the ray from a 2D screen point; `raycaster.intersectObjects(objects)` performs the test.

**react-three-fiber (R3F)** — A React renderer for Three.js (from the `@react-three/fiber` package) that lets you declare a Three.js scene with JSX components. It maps React component trees to Three.js objects, handles the render loop, and integrates with React's reconciler so you can manage 3D state the same way you manage UI state.

**render pass** — One step in an `EffectComposer` pipeline, implemented as a class extending `Pass`. The base `RenderPass` renders the scene into a texture; subsequent passes (like `BloomPass` or `ShaderPass`) process that texture and write their output. Each pass can read from and write to `WebGLRenderTarget`s.

**render target (WebGLRenderTarget)** — An off-screen framebuffer that `renderer.setRenderTarget(target)` redirects rendering into. The resulting texture can then be used as input for post-processing, reflections, shadow maps, or any other effect.

**requestAnimationFrame** — The browser API that schedules a callback just before the browser paints the next frame, typically at the display's refresh rate. The standard Three.js render loop calls `renderer.render(scene, camera)` inside a `requestAnimationFrame` callback, then re-schedules itself.

---

## S

**Scene** — The root container for everything you want to render: meshes, lights, cameras, helpers, and fog. `new THREE.Scene()` creates an empty scene; you add objects with `scene.add(object)`.

**shadow bias** — A small offset (`light.shadow.bias`) added to the shadow-map depth comparison to prevent self-shadowing artifacts (shadow acne), where a surface incorrectly shadows itself due to floating-point imprecision. Negative values push the shadow closer to the caster; values too large cause peter-panning.

**shadow map** — A depth texture rendered from the light's point of view, stored on `light.shadow.map`. During the main render pass, each fragment looks up the shadow map to determine if it is in shadow. `WebGLRenderer` supports `PCFSoftShadowMap` (smooth edges) and `VSMShadowMap` (variance-based, fewer artifacts on blurry shadows).

**ShaderMaterial** — A material where you supply your own GLSL `vertexShader` and `fragmentShader` strings, plus a `uniforms` object. Three.js still injects built-in uniforms (matrices, lights) and `#include` chunks, so you can mix custom code with Three.js's lighting math.

**Skeleton** — A hierarchy of `Bone` objects (which are `Object3D`s) that drives a `SkinnedMesh`. The skeleton stores the bind-pose inverse matrices used to compute skin deformation.

**SkinnedMesh** — A `Mesh` that deforms its geometry based on a `Skeleton`, enabling character animation with bones. Each vertex has `skinIndex` and `skinWeight` attributes specifying which bones influence it and by how much.

**SpotLight** — A light that emits a cone of light from a point toward a target, like a stage spotlight or flashlight. Configurable by angle (cone half-angle), penumbra (soft edge), and distance/decay. Supports shadow maps via a perspective shadow camera.

**SSAO (Screen-Space Ambient Occlusion)** — A post-processing effect that darkens creases and corners by estimating how much ambient light reaches each screen pixel based on nearby depth values. Three.js provides `SSAOPass` in the postprocessing examples; it greatly improves perceived depth and contact shadows.

**sRGB** — See *color space (sRGB vs linear)*.

---

## T

**Texture** — A `THREE.Texture` wraps an image (or canvas, video, data array) and controls how it is sampled on a surface: filtering (`minFilter`, `magFilter`), wrapping (`wrapS`, `wrapT`), repeat, offset, and color space. Textures are uploaded to the GPU the first time a material that uses them is rendered.

**TextureLoader** — A utility for asynchronously loading image files into `Texture` objects: `new THREE.TextureLoader().load('url', onLoad, onProgress, onError)`. Returns the texture synchronously (initially blank) and populates it when the image arrives.

**tone mapping** — The process of compressing a high-dynamic-range (HDR) linear render into the 0–1 range a display can show, while preserving the perception of bright and dark areas. Set via `renderer.toneMapping` (e.g., `THREE.ACESFilmicToneMapping`) and `renderer.toneMappingExposure`. Combine with `renderer.outputColorSpace = THREE.SRGBColorSpace` for correct output.

---

## U

**uniform** — A GLSL variable declared with the `uniform` keyword whose value is set once per draw call from JavaScript and is the same for every vertex and fragment in that call. Matrices, textures, colors, and time values are all typically passed as uniforms.

**UV coordinates** — Per-vertex 2D coordinates (U horizontal, V vertical, each typically 0–1) stored in a `BufferAttribute` named `uv` that tell the GPU which part of a texture maps to each vertex. Textures are stretched, tiled, or trimmed according to the UV layout baked into the geometry.

---

## V

**varying** — A GLSL variable declared with `varying` (or `out`/`in` in GLSL 3.x) that is written by the vertex shader and automatically interpolated across the triangle's surface before being read by the fragment shader. UV coordinates and vertex colors are typically passed this way.

**vertex normals** — Per-vertex `vec3` vectors perpendicular to the local surface, stored in the `normal` `BufferAttribute`. Lighting calculations (diffuse, specular, normal mapping) depend on accurate normals; `geometry.computeVertexNormals()` calculates smooth normals by averaging adjacent face normals.

**vertex shader** — The GLSL program that runs once per vertex and must output `gl_Position`, the clip-space position of that vertex. It can also compute and pass data (varyings) to the fragment shader — transformed normals, UVs, custom per-vertex values.

**VRAM budget** — The finite amount of GPU video memory available for textures, geometry buffers, render targets, and shader programs. Exceeding it forces the GPU to page data through slower system RAM or causes crashes. Profile with `renderer.info` and call `dispose()` on unused assets.

---

## W

**WebGLRenderer** — The main Three.js renderer that translates your scene graph into WebGL draw calls. Constructed with `new THREE.WebGLRenderer({ antialias: true })` and configured with properties like `setSize`, `setPixelRatio`, `shadowMap`, `toneMapping`, and `outputColorSpace`.

**WebGLRenderer.info** — A read-only diagnostic object (`renderer.info`) that reports per-frame statistics: `render.calls` (draw calls), `render.triangles`, `render.points`, `render.lines`, `memory.geometries`, and `memory.textures`. Invaluable for performance profiling and detecting memory leaks from un-disposed assets.

**WebGL context loss** — A browser event fired when the GPU reclaims the WebGL context (e.g., too many tabs, driver reset, mobile backgrounding). Listen for it via `renderer.domElement.addEventListener('webglcontextlost', handler)` and `webglcontextrestored` to rebuild GPU resources. Three.js does not restore contexts automatically.

---

*Last updated: 2026-06-13. Always cross-reference with the official Three.js documentation at [threejs.org/docs](https://threejs.org/docs) for the current API, as Three.js releases frequently and APIs evolve.*
