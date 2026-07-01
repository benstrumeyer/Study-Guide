---
title: "Three.js — 3D on the Web: CONCEPTS Ladder"
tags: [three-js, webgl, 3d, concepts]
---

# Three.js — 3D on the Web: CONCEPTS Ladder

Three.js is a JavaScript library that wraps the raw WebGL API into a workable scene graph, giving you cameras, lights, materials, loaders, and a post-processing pipeline without having to hand-write GLSL for every triangle. The ten rungs below trace the path from "I can put a box on screen" to "I can architect a production-grade 3D application that doesn't leak VRAM." Each rung names the concept cluster and a concrete handle — the thing you can actually build or explain to prove you own that rung before climbing.

---

## Rung 1 — [Beginner] The Holy Trinity: Scene, Camera, Renderer

**Cluster:** WebGLRenderer, Scene, PerspectiveCamera, the canvas element, NDC vs world space, the single-frame render() call, sizing to the viewport and handling devicePixelRatio.

**Handle:** Render one static, correctly-sized, non-distorted mesh. Instantiate a `WebGLRenderer` attached to a canvas, build a `Scene`, position a `PerspectiveCamera` so the object is visible, set the aspect ratio and pixel ratio, and call `renderer.render(scene, camera)` exactly once. Prove you understand why nothing appears if the camera sits inside the object or the aspect ratio is wrong — and why skipping `setPixelRatio` produces blurry output on high-DPI screens.

---

## Rung 2 — [Beginner] The Scene Graph and the Render Loop

**Cluster:** Object3D hierarchy, parent/child transforms, position/rotation/quaternion/scale, local vs world matrices, Group, the right-handed coordinate system, `requestAnimationFrame` and a delta-time-driven loop, OrbitControls for inspection.

**Handle:** Build a small hierarchy (e.g. a parented sun/planet/moon or an articulated arm) and animate it with a `requestAnimationFrame` loop that advances by delta time — not frame count — so motion is frame-rate independent. Add OrbitControls to orbit the scene and confirm that child transforms compose correctly from their parents: rotating the parent should carry children along, but the child's local position should stay constant in its own frame.

---

## Rung 3 — [Novice] Geometry and Material Basics

**Cluster:** BufferGeometry, position/normal/uv attributes, indexed vs non-indexed geometry, built-in primitive geometries, MeshBasicMaterial vs MeshStandardMaterial, wireframe, vertex normals, double-sided rendering, the relationship between a geometry, a material, and the Mesh that binds them.

**Handle:** Build a custom `BufferGeometry` from raw typed arrays (positions + indices + normals) for a simple shape, render it with both an unlit and a lit material, and explain why the unlit one looks flat and the lit one needs normals and a light source to show form. Inspect vertex count and attribute layout in the geometry's `attributes` map to understand what is actually sent to the GPU.

---

## Rung 4 — [Novice] Lighting and the Shadow Model

**Cluster:** Ambient / Directional / Point / Spot / Hemisphere lights, light color and intensity, the shadow-map pipeline (`castShadow` / `receiveShadow`, shadow camera frustum, map resolution, bias / shadow acne / peter-panning), why real-time shadows are expensive, and the limits of per-pixel lighting without global illumination.

**Handle:** Light a scene with a directional light plus a fill light, enable shadow maps, and tune the shadow camera frustum and `bias` until shadows are crisp without acne or peter-panning. Explain the cost of each shadow-casting light (one depth-map render pass per light), why the shadow camera must tightly bound the visible scene to preserve shadow-map texel density, and what you lose by faking it with ambient light alone.

---

## Rung 5 — [Intermediate] Textures and Physically-Based Rendering

**Cluster:** Texture loading and the async TextureLoader, UV mapping, wrapping / repeat, filtering and mipmaps, anisotropy, color space (sRGB vs linear) and tone mapping, the PBR metalness/roughness workflow, normal / AO / emissive / displacement maps, environment maps and image-based lighting (IBL) for realistic reflections.

**Handle:** Build a convincing PBR material stack — base color, normal, roughness, metalness, ambient occlusion — on a model, add an environment map for image-based lighting, and get color management right: sRGB textures decoded into linear light correctly, the correct output color space set on the renderer, and an appropriate tone mapping operator applied so the result is neither washed out nor crushed. Verify in both a dark and bright scene.

---

## Rung 6 — [Intermediate] Loading glTF and Animating Rigged Models

**Cluster:** Why glTF is the standard runtime 3D format, GLTFLoader, Draco and Meshopt compression, KTX2 / Basis texture compression, the AnimationMixer / AnimationClip / AnimationAction system, blending and crossfading clips, skinned meshes and skeletons, traversing and inspecting a loaded scene graph.

**Handle:** Load a rigged, animated glTF model (ideally Draco-compressed with KTX2 textures), play and crossfade between two animation clips through an `AnimationMixer` driven by delta time, and traverse the loaded hierarchy to locate and recolor or swap a specific sub-mesh's material by name. Explain the difference between a SkinnedMesh driven by bones and a static mesh driven by morph targets, and when you'd reach for each.

---

## Rung 7 — [Advanced] Raycasting and Interaction

**Cluster:** The Raycaster, converting pointer events to normalized device coordinates (NDC), ray-vs-mesh intersection, picking the nearest hit, hover / click / drag interaction, intersection data (point, face, uv, distance), the cost of raycasting against high-poly meshes, and bounding-volume / layer strategies to keep picking cheap.

**Handle:** Implement hover-highlight and click-select on objects in a scene by casting a ray from the camera through the pointer's NDC position, resolving the nearest intersection, and reacting to it. Then make picking efficient: restrict the candidate set with Three.js layers or by raycasting against bounding-sphere proxies rather than testing every triangle in the scene every pointer-move event. Measure the cost difference with `renderer.info`.

---

## Rung 8 — [Advanced] Performance: Draw Calls, Instancing, Culling, LOD

**Cluster:** What a draw call costs and why CPU-side draw-call count dominates many scenes, geometry merging vs `InstancedMesh` for repeated objects, frustum culling, Level of Detail (LOD), overdraw and fill-rate limits, texture and VRAM budgets, and reading `renderer.info` alongside a browser profiler to find the actual bottleneck.

**Handle:** Take a scene that renders thousands of repeated objects naively and cut its draw calls dramatically with `InstancedMesh` (or merged geometry), add `LOD` swaps for distant objects, and verify the win by reading `renderer.info` (draw calls, triangle count, shader programs) and frame timing before and after. Articulate whether the remaining bottleneck is CPU draw-call submission, vertex throughput, or fragment fill-rate — because the fix differs in each case.

---

## Rung 9 — [Expert] Post-Processing and Custom GLSL Shaders

**Cluster:** EffectComposer and the render-pass pipeline, render targets and offscreen buffers, common passes (bloom, SSAO, FXAA / SMAA, tone-mapping pass), the GPU pipeline and vertex / fragment shader stages, ShaderMaterial and RawShaderMaterial, uniforms / attributes / varyings, GLSL fundamentals, and `onBeforeCompile` to patch built-in materials without forking them.

**Handle:** Build a multi-pass post-processing chain with EffectComposer (e.g. base render + selective bloom + antialiasing pass) and also author a custom `ShaderMaterial` in GLSL with animated uniforms. Then go one step further by injecting custom GLSL into a built-in material via `onBeforeCompile` — modifying vertex positions or fragment color without duplicating the entire material source. Explain the per-pass render-target memory cost and the vertex-then-fragment data flow that ties it all together.

---

## Rung 10 — [Master] Memory, Disposal, and Scene Architecture

**Cluster:** GPU resource lifecycle (geometries, materials, textures, and render targets are not garbage-collected by the JS runtime), explicit `dispose()` and the leak patterns that crash long-lived single-page apps, resource caching and reuse, WebGL context loss handling, asset streaming and load budgets, and the staff-level tradeoff between raw Three.js, react-three-fiber, and a purpose-built engine.

**Handle:** Architect a long-running app that mounts and unmounts scenes repeatedly without leaking VRAM: build a disposal discipline that explicitly frees every geometry, material, texture, and render target on teardown, and prove the absence of a leak by watching memory and `renderer.info` stabilize across many mount/unmount cycles. Accompany this with a one-page architecture decision record covering GPU budget constraints, asset pipeline choices (format, compression, streaming strategy), and the framework tradeoff — explaining the conditions under which raw Three.js, react-three-fiber, or a higher-level engine is the right call.
