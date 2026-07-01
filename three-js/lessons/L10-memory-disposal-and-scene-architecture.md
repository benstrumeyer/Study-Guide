# L10 — Memory, Disposal, and Scene Architecture
> **Own the lifecycle**: GPU resources are not garbage-collected — you free them or they leak forever.

**Tier:** Master  ·  **Lesson handle:** Architect a long-running app that mounts and unmounts scenes repeatedly without leaking VRAM: build a disposal discipline that frees every geometry, material, texture, and render target on teardown, prove the absence of a leak by watching memory/renderer.info stabilize across many cycles, and write a one-page architecture decision record on the GPU budget, asset pipeline, and framework choice for the scene.

---

## Intuition

Think of your GPU as a rented storage unit. Every time you call `new THREE.BoxGeometry()` or `new THREE.MeshStandardMaterial()`, you are loading boxes into that unit. JavaScript's garbage collector handles the JavaScript-land wrapper sitting in your heap — but the actual data living inside the GPU's VRAM is not under the garbage collector's jurisdiction. It is a raw C-level allocation on the other side of a WebGL context. The only way to empty those boxes out of the storage unit is to carry them out yourself by calling `.dispose()`.

A single-page app that mounts a Three.js scene, unmounts it, and mounts a new one is not doing one lease on a storage unit — it is doing a new lease every time, and if you never clean up the old one, you are paying for every unit you ever rented simultaneously. Users do not notice until they switch scenes fifteen times, at which point the tab crashes with an out-of-memory error or the browser forcibly loses the WebGL context.

The discipline at this rung is not about clever tricks. It is about owning a mental model precise enough that you can walk away from a scene teardown and be certain nothing was left behind. That certainty comes from understanding exactly which Three.js objects hold GPU resources, having a system that tracks every one of them, and disposing them all in one deliberate pass.

The second half of this rung widens the lens to the whole stack. Once you own the lifecycle, you can make informed decisions: How big a GPU budget should this app claim? Should you use raw Three.js, react-three-fiber, or a higher-level engine? Where does the asset pipeline live — bundler, CDN, streaming loader? These are staff-level tradeoffs and this lesson will show you how to reason through them.

---

## What's Actually Happening

### The WebGL resource model

Every piece of data that the GPU needs to render lives in one of four resource types:

- **Buffer objects** — the raw typed-array data for geometry attributes (positions, normals, UVs, indices). Three.js wraps these as `BufferAttribute` objects stored on a `BufferGeometry`. Each attribute is uploaded as a separate GPU buffer via `gl.createBuffer()`.
- **Texture objects** — images (and image-like data: render targets, cubemaps, data textures) uploaded via `gl.createTexture()`. This is typically the single largest consumer of VRAM. A 4096×4096 RGBA texture at 8 bits per channel occupies 64 MB before mipmaps; the full mip pyramid adds roughly one-third more.
- **Program objects** — compiled shader programs created via `gl.createProgram()`. Three.js compiles one program per unique material variant. Programs live in the renderer's shader cache and are reused across materials that share the same variant, but they are still GPU-side allocations.
- **Framebuffer objects** — off-screen render surfaces created by `THREE.WebGLRenderTarget`. Each render target holds at least one texture attachment and sometimes a depth/stencil renderbuffer.

When you call `geometry.dispose()`, Three.js calls `gl.deleteBuffer()` for every attribute. When you call `material.dispose()`, Three.js deletes the compiled shader program from the cache (if no other material is using that variant). When you call `texture.dispose()`, Three.js calls `gl.deleteTexture()`. When you call `renderTarget.dispose()`, it deletes the framebuffer and its attachments.

None of these deletions happen automatically. The JavaScript object becomes unreachable and gets GC'd from the heap, but the GPU-side allocation persists until you call dispose, because Three.js does not track reference counts on GPU resources in a way that would let it automatically free them on GC.

### What renderer.info tells you

`renderer.info` is the leak detector you already have. Its key fields:

```
renderer.info.memory.geometries   // number of geometry buffers currently uploaded
renderer.info.memory.textures     // number of textures currently uploaded
renderer.info.render.calls        // draw calls per frame
renderer.info.render.triangles    // triangles per frame
renderer.info.programs            // array of compiled shader programs
```

If you mount and unmount a scene ten times and `renderer.info.memory.textures` is ten times larger than after the first mount, you have a texture leak. This is the simplest and most reliable leak test you can run.

### The dispose contract

Three.js objects and their disposal responsibilities:

| Object | What dispose() frees | What it does NOT free |
|---|---|---|
| `BufferGeometry` | All buffer attributes, index buffer | Nothing left |
| `Material` | Compiled shader program (if last user of that variant) | Textures assigned to the material — you must dispose those separately |
| `Texture` / `CubeTexture` / `DataTexture` | GPU texture object | The source `HTMLImageElement` or typed array — that is JS heap, GC handles it |
| `WebGLRenderTarget` | Framebuffer, depth renderbuffer, and the `.texture` attached to it | Nothing extra — the `.texture` IS disposed |
| `WebGLRenderer` | All GPU resources, the WebGL context itself | Nothing |

The most common surprise: **materials do not dispose their textures**. This is intentional — textures can be shared across many materials, so Three.js leaves ownership to you. You must dispose each texture that will no longer be used.

### Context loss

The browser can reclaim the WebGL context at any time — on mobile this happens when the tab is backgrounded on a low-memory device. When the context is lost, all GPU resources become invalid. Three.js fires a `webglcontextlost` event on the renderer's DOM element. When the context is restored (`webglcontextrestored`), Three.js needs to re-upload everything. The correct architecture:

1. Listen for `contextlost` on `renderer.domElement`.
2. On loss: pause the render loop, call `renderer.setAnimationLoop(null)`.
3. On restore: re-initialize the renderer or call `renderer.resetState()`, then re-upload resources. The simplest strategy is to treat context restore as a full remount — tear down the scene graph and rebuild it using your already-loaded JS-side asset data.

### Memory budget arithmetic

Before writing a single line of disposal code, know your target. A rough rule of thumb for interactive web apps:

- Budget roughly half the GPU memory for textures, one quarter for geometry, one quarter headroom.
- A mobile GPU typically has somewhere between 1–4 GB shared with system RAM. A desktop GPU has dedicated VRAM, often 4–16 GB for consumer hardware. Verify what your target audience actually has — the GPU tier distribution of your users (WebGL stats, device analytics) should drive this.
- Compressed texture formats (ASTC on mobile, BC/DXT on desktop, delivered via KTX2 as covered in L5) reduce VRAM consumption by 4–8× vs uncompressed. This is almost always the highest-leverage budget intervention.
- Render targets are expensive per-pixel. A full-screen HDR render target at 1920×1080 in RGBA16F is roughly 16 MB. A post-processing chain with five passes holds five of those — 80 MB — permanently allocated.

### Framework choice: raw Three.js vs react-three-fiber vs an engine

This is the staff-level tradeoff that shapes everything else.

**Raw Three.js** gives you maximum control and zero abstraction overhead. You manage the scene graph imperatively. This is the right choice when: the Three.js part of the app is the whole app, you need fine-grained control over the render loop and multi-pass rendering, or your team is Three.js-specialist.

**react-three-fiber (R3F)** wraps Three.js in a React reconciler. The scene graph is declared as JSX; R3F manages object creation and — critically for this lesson — **disposal**. When a component unmounts, R3F calls `dispose()` on the Three.js object it created. This removes a large class of disposal bugs. R3F also integrates the Drei helper library, which provides loaders, controls, post-processing integration, and other high-level components. The tradeoff: you are inside React's rendering model, which adds reconciler overhead and makes certain imperative patterns (custom shader uniforms updated every frame, granular render loop control) require escape hatches (`useFrame`, refs, `createPortal`). R3F is the right choice when: the Three.js scene is embedded in a React app and the team is React-native, or when you want R3F's disposal semantics to handle the lifecycle for you.

**Game engines (Babylon.js, PlayCanvas, Godot web export)** provide a scene editor, physics, audio, animation graph, and asset pipeline in a single package. The tradeoff is opacity — less control over the render loop and GPU budget — and bundle size. These are the right choice when: the app is genuinely game-like (complex physics, many entities, runtime scripting), or the team does not want to assemble the toolchain from scratch.

**The architectural question to answer before choosing**: Is Three.js the rendering layer inside a larger app (React, Vue, Svelte), or is it the entire app? If it is a layer, R3F's React integration usually wins. If it is the entire app and performance or custom rendering is paramount, raw Three.js wins.

---

## The Workflow (copy this)

This is the disposal discipline you will apply every time you build a scene that will be torn down.

### 1. Inventory before you build

Before writing any Three.js code, list every resource category your scene will use:

```
SCENE RESOURCE INVENTORY
- Geometries: [box, sphere, custom terrain mesh]
- Materials: [PBR material for terrain, unlit material for UI quads]
- Textures: [albedo map, normal map, roughness map, environment map]
- Render targets: [shadow map (managed by renderer), post-process HDR buffer]
- Loaders / external assets: [GLTF models, each containing embedded textures]
```

This list becomes your disposal checklist.

### 2. Centralize resource creation

Create a `SceneResources` object (or class) that holds references to everything it creates:

```js
function createSceneResources(renderer) {
  const resources = {
    geometries: [],
    materials: [],
    textures: [],
    renderTargets: [],
    // Populated by loaders:
    gltfAssets: [],
  };

  function trackGeometry(geo) {
    resources.geometries.push(geo);
    return geo;
  }

  function trackMaterial(mat) {
    resources.materials.push(mat);
    return mat;
  }

  function trackTexture(tex) {
    resources.textures.push(tex);
    return tex;
  }

  function trackRenderTarget(rt) {
    resources.renderTargets.push(rt);
    return rt;
  }

  // Example usage inside this same factory:
  const geo = trackGeometry(new THREE.BoxGeometry(1, 1, 1));
  const tex = trackTexture(new THREE.TextureLoader().load('/albedo.jpg'));
  const mat = trackMaterial(new THREE.MeshStandardMaterial({ map: tex }));

  return { resources, geo, mat, tex, trackGeometry, trackMaterial,
           trackTexture, trackRenderTarget };
}
```

Never create a geometry, material, or texture outside this factory without immediately tracking it.

### 3. Write the dispose function alongside the create function

The dispose function is written at the same time as the create function — not later. Deferred disposal is how leaks happen.

```js
function disposeSceneResources(resources) {
  for (const geo of resources.geometries)     geo.dispose();
  for (const mat of resources.materials)      mat.dispose();
  for (const tex of resources.textures)       tex.dispose();
  for (const rt  of resources.renderTargets)  rt.dispose();

  // GLTF assets: traverse the loaded scene graph and dispose everything
  for (const gltf of resources.gltfAssets) {
    gltf.scene.traverse((obj) => {
      if (obj.isMesh) {
        obj.geometry.dispose();
        const mats = Array.isArray(obj.material) ? obj.material : [obj.material];
        for (const mat of mats) {
          mat.dispose();
          // Dispose every texture slot the material references
          for (const key of Object.keys(mat)) {
            if (mat[key] && mat[key].isTexture) {
              mat[key].dispose();
            }
          }
        }
      }
    });
  }

  // Clear all arrays to release JS-side references too
  resources.geometries.length = 0;
  resources.materials.length  = 0;
  resources.textures.length   = 0;
  resources.renderTargets.length = 0;
  resources.gltfAssets.length    = 0;
}
```

### 4. Stop the render loop before disposal

Always stop rendering before you dispose:

```js
renderer.setAnimationLoop(null);   // stop the loop
disposeSceneResources(resources);  // dispose GPU resources
scene.clear();                     // remove all objects from the scene graph
```

Disposing a texture that is still being read by an in-flight draw call is undefined behavior and can cause driver errors.

### 5. Verify with renderer.info

After disposal, check that the counters returned to baseline:

```js
function logMemory(label) {
  console.log(label, {
    geometries: renderer.info.memory.geometries,
    textures:   renderer.info.memory.textures,
    programs:   renderer.info.programs.length,
  });
}

logMemory('before dispose');
disposeSceneResources(resources);
scene.clear();
// Force a render to flush the GPU command queue before reading info
renderer.render(scene, camera);
logMemory('after dispose');
```

The numbers should return to approximately what they were before the scene was created. "Approximately" because the renderer itself holds a few internal textures (the null texture, the LUT for PBR, etc.) that persist across scenes.

### 6. Cycle the test

Mount the scene, let it run for a few frames, dispose it, re-mount, dispose again — ten cycles. If the `after dispose` numbers are stable (not growing), you have no leak. If they grow by a fixed amount per cycle, one resource type is not being disposed; read the `before` and `after` to see which counter is climbing.

```js
async function stressTest(cycles = 10) {
  for (let i = 0; i < cycles; i++) {
    const { resources, scene: builtScene } =
      await buildScene(renderer);  // your factory
    renderer.setAnimationLoop((t) => renderer.render(builtScene, camera));
    await new Promise(r => setTimeout(r, 500));  // let it run

    renderer.setAnimationLoop(null);
    disposeSceneResources(resources);
    builtScene.clear();
    renderer.render(builtScene, camera);  // flush
    logMemory(`cycle ${i + 1} after dispose`);
  }
}
```

---

## Produce the Artifact

Below is a complete, runnable single-file example. It mounts a simple PBR scene (geometry + material + texture + render target for post-processing), runs it for one second, disposes everything, then repeats ten times. Open the browser console and verify that `textures` and `geometries` stabilize.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>L10 — Disposal Discipline</title>
  <style>
    body { margin: 0; background: #111; }
    canvas { display: block; }
    #hud {
      position: fixed; top: 12px; left: 12px;
      color: #0f0; font: 13px/1.5 monospace;
      background: rgba(0,0,0,.6); padding: 8px 12px; border-radius: 4px;
    }
  </style>
</head>
<body>
  <div id="hud">Loading…</div>
  <!-- Use the importmap or your own bundler setup for Three.js -->
  <script type="importmap">
    { "imports": { "three": "https://cdn.jsdelivr.net/npm/three/build/three.module.js" } }
  </script>
  <script type="module">
import * as THREE from 'three';

// ─── Renderer (created once, lives forever) ───────────────────────────────
const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setPixelRatio(devicePixelRatio);
renderer.setSize(innerWidth, innerHeight);
renderer.shadowMap.enabled = true;
document.body.appendChild(renderer.domElement);

const camera = new THREE.PerspectiveCamera(60, innerWidth / innerHeight, 0.1, 100);
camera.position.set(0, 2, 5);
camera.lookAt(0, 0, 0);

const hud = document.getElementById('hud');

// ─── Resource tracker ────────────────────────────────────────────────────
function createTracker() {
  const geometries = [], materials = [], textures = [], renderTargets = [];

  return {
    geo(g)  { geometries.push(g); return g; },
    mat(m)  { materials.push(m); return m; },
    tex(t)  { textures.push(t); return t; },
    rt(r)   { renderTargets.push(r); return r; },
    dispose() {
      for (const g of geometries)    g.dispose();
      for (const m of materials)     m.dispose();
      for (const t of textures)      t.dispose();
      for (const r of renderTargets) r.dispose();
      geometries.length = materials.length = textures.length = renderTargets.length = 0;
    },
  };
}

// ─── Scene factory ───────────────────────────────────────────────────────
function buildScene(track) {
  const scene = new THREE.Scene();
  scene.background = new THREE.Color(0x1a1a2e);

  // Geometry
  const geo = track.geo(new THREE.TorusKnotGeometry(1, 0.3, 128, 32));

  // Procedural texture (avoids network round-trip for the demo)
  const size = 256;
  const data = new Uint8Array(size * size * 4);
  for (let i = 0; i < data.length; i += 4) {
    const v = Math.random() * 255 | 0;
    data[i] = v; data[i+1] = v * 0.5 | 0; data[i+2] = 200; data[i+3] = 255;
  }
  const tex = track.tex(new THREE.DataTexture(data, size, size));
  tex.needsUpdate = true;

  // Material
  const mat = track.mat(new THREE.MeshStandardMaterial({
    map: tex,
    metalness: 0.4,
    roughness: 0.6,
  }));

  const mesh = new THREE.Mesh(geo, mat);
  scene.add(mesh);

  // Light
  const light = new THREE.DirectionalLight(0xffffff, 2);
  light.position.set(5, 10, 5);
  light.castShadow = true;
  scene.add(light);
  scene.add(new THREE.AmbientLight(0x404060, 1));

  // Render target (simulating a post-processing buffer)
  const rt = track.rt(new THREE.WebGLRenderTarget(innerWidth, innerHeight, {
    format: THREE.RGBAFormat,
    type: THREE.HalfFloatType,
  }));

  // Plane geometry for reading the RT back (just to exercise the path)
  const quadGeo = track.geo(new THREE.PlaneGeometry(2, 2));
  const quadMat = track.mat(new THREE.MeshBasicMaterial({ map: rt.texture }));
  // (Not added to the scene — just allocated to simulate a post pass)

  return { scene, mesh };
}

// ─── Stress test ─────────────────────────────────────────────────────────
function memSnapshot() {
  return {
    geometries: renderer.info.memory.geometries,
    textures:   renderer.info.memory.textures,
    programs:   renderer.info.programs.length,
  };
}

async function runCycle(index) {
  const track = createTracker();
  const { scene, mesh } = buildScene(track);

  // Render for 500ms
  await new Promise(resolve => {
    const start = performance.now();
    renderer.setAnimationLoop((t) => {
      mesh.rotation.y = t * 0.001;
      renderer.render(scene, camera);
      if (performance.now() - start > 500) {
        renderer.setAnimationLoop(null);
        resolve();
      }
    });
  });

  const before = memSnapshot();

  // Dispose
  track.dispose();
  scene.clear();
  // Force a render to flush any pending uploads/deletions
  renderer.render(scene, camera);

  const after = memSnapshot();

  hud.textContent =
    `Cycle ${index + 1}/10\n` +
    `Before: geo=${before.geometries} tex=${before.textures} prog=${before.programs}\n` +
    `After:  geo=${after.geometries}  tex=${after.textures}  prog=${after.programs}`;

  console.log(`Cycle ${index + 1}`, { before, after });
}

async function main() {
  for (let i = 0; i < 10; i++) {
    await runCycle(i);
    // Brief pause between cycles
    await new Promise(r => setTimeout(r, 100));
  }
  hud.textContent += '\n\nDone — check console for all snapshots.';
}

main();
  </script>
</body>
</html>
```

**What to look for**: In the console, every `after` snapshot should show the same (baseline) numbers regardless of cycle number. If `textures` keeps climbing, the `DataTexture` is not being tracked. If `geometries` climbs, one of the geometry allocations is missing from the tracker.

---

## The Architecture Decision Record

Part of the master rung is producing documentation that a team can act on. Below is a template ADR (Architecture Decision Record) for a Three.js application. Fill in the bracketed sections with your project's specifics.

---

**ADR-001: Three.js GPU Budget, Asset Pipeline, and Framework Choice**

**Date:** [date]  
**Status:** Accepted  
**Context:** [Describe the application: what it renders, how long sessions last, target devices, team composition.]

**Decision 1 — GPU memory budget**

We target a peak VRAM usage of [N] MB for the 3D layer, broken down as:

- Textures: [X] MB. Basis of estimate: [list major texture assets and their compressed sizes in KTX2 format, plus the IBL cubemap].
- Geometry: [Y] MB. Basis of estimate: [triangle counts for primary assets, average bytes per vertex].
- Render targets: [Z] MB. Basis of estimate: [number of passes × resolution × bits per channel].
- Headroom: 20% of total for driver overhead and Three.js internals.

We will monitor `renderer.info.memory` in production via a lightweight telemetry hook. If the 75th-percentile session exceeds budget by more than 10%, we will audit the texture pipeline first, then geometry LOD.

**Decision 2 — Asset pipeline**

Assets are authored in Blender/Maya and exported as glTF 2.0 binary (.glb). The CI pipeline runs `gltf-transform` to apply Draco mesh compression and KTX2 Basis Universal texture compression with separate quality targets for mobile (lower bitrate) and desktop. Assets are served from a CDN with far-future cache headers. The loader uses Three.js `GLTFLoader` with the `DRACOLoader` and `KTX2Loader` extensions.

Large scene assets are not loaded at startup. We use a streaming strategy: [describe — e.g., "assets are loaded when the camera is within N world units of the trigger volume, and disposed when it moves beyond M units"]. The maximum simultaneous in-flight load requests is capped at [N] to avoid saturating the connection.

**Decision 3 — Framework choice**

We choose [raw Three.js / react-three-fiber / Babylon.js] for the following reasons:

- [Reason 1: e.g., "The 3D scene is embedded in a React app and the team is React-native. R3F's automatic disposal on component unmount eliminates the class of leak bugs that rung 10 addresses at the raw API level. The Drei library provides ready-made environment, controls, and post-processing integration that would each require ~200 lines of plumbing in raw Three."]
- [Reason 2: e.g., "The render loop is not latency-sensitive; React reconciler overhead per frame is acceptable."]
- [Counter-argument considered: e.g., "Raw Three.js would give finer control over the multi-pass post FX chain. We accept this tradeoff because the Drei `<EffectComposer>` covers our current FX requirements."]

**Consequences:** [List what becomes easier and harder as a result of the framework choice. E.g., "custom GLSL uniforms updated per-frame require `useFrame` and refs in R3F rather than direct property assignment; this is a known ergonomic cost we accept."]

---

## Pitfalls

**Pitfall 1: Disposing a material without disposing its textures**

```js
// WRONG — the texture uploaded to the GPU persists
material.dispose();

// RIGHT — dispose every texture the material references
for (const key of Object.keys(material)) {
  if (material[key]?.isTexture) material[key].dispose();
}
material.dispose();
```

The fix: always walk the material's texture slots before calling `material.dispose()`, or use the centralized tracker pattern where you track textures independently of materials.

**Pitfall 2: Disposing a shared texture used by multiple materials**

If `textureA` is assigned to both `materialX` and `materialY`, and you dispose it when you dispose `materialX`, then `materialY` now references an invalid GPU texture. The symptom is a black quad or a GPU error.

The fix: use reference counting or a texture cache. In the simplest form:

```js
const textureCache = new Map();   // url -> { texture, refCount }

function acquireTexture(url, loader) {
  if (!textureCache.has(url)) {
    textureCache.set(url, { texture: loader.load(url), refCount: 0 });
  }
  const entry = textureCache.get(url);
  entry.refCount++;
  return entry.texture;
}

function releaseTexture(url) {
  const entry = textureCache.get(url);
  if (!entry) return;
  entry.refCount--;
  if (entry.refCount <= 0) {
    entry.texture.dispose();
    textureCache.delete(url);
  }
}
```

**Pitfall 3: Forgetting render target textures**

`renderTarget.dispose()` disposes the render target's texture attachment as part of itself. Do **not** also call `renderTarget.texture.dispose()` separately — that is a double-free. But if you assigned the render target's texture to another material (`mesh.material.map = rt.texture`), make sure you dispose that material before the render target.

**Pitfall 4: Disposing during the render loop**

Calling `dispose()` on a resource that is actively being rendered causes undefined behavior — at best a frame glitch, at worst a context error. Always call `renderer.setAnimationLoop(null)` before any disposal.

**Pitfall 5: Leaking GLTF assets**

`GLTFLoader.load()` gives you a `gltf.scene` (a `Group`), but the textures live inside the materials on the meshes inside that group. Simply removing `gltf.scene` from the scene graph and setting it to `null` does not dispose any GPU resources. You must traverse the scene graph explicitly and dispose each mesh's geometry and each material and each of the material's textures. The traversal pattern in the workflow above is the correct approach.

**Pitfall 6: Watching the wrong metric**

`performance.memory` (Chrome only) shows JavaScript heap size, which goes down when the GC runs — but that does not tell you about GPU VRAM. You can have a growing VRAM leak while the JS heap looks perfectly healthy. Always watch `renderer.info.memory`, not `performance.memory`, for GPU leak detection. For system-level VRAM in development, use the GPU section of Chrome DevTools' Memory panel or the browser's task manager (Chrome: Shift+Esc, look at the GPU Process memory).

**Pitfall 7: Trusting that "setting to null" is enough**

```js
// This does NOT free GPU memory:
scene.remove(mesh);
mesh = null;
```

Removing an object from the scene graph and nulling the JS reference allows the JavaScript wrapper to be GC'd, but as established, the GPU buffers live on. You must call dispose. Nulling without disposing is the most common source of "slow" leaks — the app works for minutes before crashing.

**Pitfall 8: context loss on mobile not being handled**

Failing to listen for `webglcontextlost` means that when a low-memory Android device reclaims the context, your app silently breaks — the render loop tries to use invalid GPU handles and throws WebGL errors every frame. Always add the handlers even if your restore logic is just a full page reload.

```js
renderer.domElement.addEventListener('webglcontextlost', (e) => {
  e.preventDefault();
  renderer.setAnimationLoop(null);
}, false);

renderer.domElement.addEventListener('webglcontextrestored', () => {
  // Simplest: full remount
  init();
}, false);
```

---

## Terms Used

**Buffer object** — A GPU-side memory allocation holding typed-array data for a geometry attribute (positions, normals, UVs, etc.), created via `gl.createBuffer()` and freed via `gl.deleteBuffer()`. Three.js manages one buffer per `BufferAttribute`.

**Dispose** — The explicit, manual act of freeing a GPU resource by calling `.dispose()` on a Three.js object. Not automatic; not triggered by JavaScript garbage collection.

**Framebuffer object (FBO)** — A GPU-side off-screen render surface. In Three.js this is `WebGLRenderTarget`. Holds texture and optionally depth/stencil attachments.

**GPU budget** — The maximum VRAM your application claims for all its GPU resources combined. Stated before development begins and monitored in production.

**KTX2** — A container format for GPU-compressed textures (using Basis Universal encoding) that is decoded directly on the GPU, avoiding the decompression step and reducing VRAM usage by 4–8× vs uncompressed textures.

**react-three-fiber (R3F)** — A React renderer for Three.js. It reconciles JSX declarations of Three.js objects into the scene graph and calls `dispose()` on objects when their corresponding components unmount.

**renderer.info** — A live snapshot of the renderer's GPU resource counts, accessible as `renderer.info.memory.geometries`, `.textures`, and `renderer.info.programs`. The primary tool for leak detection.

**Resource tracker** — A simple data structure (an object holding arrays of geometries, materials, textures, render targets) created alongside a scene build, used to ensure every allocated resource is disposed at teardown.

**Shader program** — A compiled GPU program consisting of a vertex shader and a fragment shader. Three.js compiles one per unique material variant and caches it. Freed via `material.dispose()` when the last material using that variant is disposed.

**Stress test (cycle test)** — A test that mounts and unmounts a scene N times in sequence and reads `renderer.info` after each disposal to verify that counters return to baseline, proving the absence of a leak.

**Texture cache** — A reference-counted map from asset URL to `THREE.Texture`. Prevents the same image from being uploaded to the GPU multiple times and ensures disposal happens only when no material references the texture.

**WebGL context** — The object returned by `canvas.getContext('webgl2')`. All GPU resource creation and destruction happens through this context. The context can be lost by the browser (out of memory, tab backgrounded) and must be listened for explicitly.

**VRAM** — Video RAM. The physical memory on the GPU (or the shared system memory allocated to the GPU on integrated / mobile hardware). The scarce resource that disposal discipline protects.

---

## Going Deeper

**Expand on context loss**: The MDN article on "WebGL best practices" and the Khronos WebGL wiki both cover context loss recovery in detail, including the `WEBGL_lose_context` extension which lets you simulate a context loss in development — an invaluable testing tool.

**Texture streaming**: Study how game engines implement asset streaming (distance-based LOD for textures, mip streaming) and how the same patterns translate to Three.js via `THREE.LOD` combined with loader queues and a dispose-on-evict cache.

**react-three-fiber in production**: The R3F documentation on disposal, the `@react-three/fiber` GitHub repository's issues around performance, and the Drei library's `useGLTF` hook (which implements the texture cache and dispose discipline from this lesson behind a clean API) are all worth studying if you commit to the R3F path.

**GPU profiling tools**: Chrome DevTools' "WebGL Inspector" (via the Spector.js extension), RenderDoc (for native capture from a WebGL context via the browser extension), and Firefox's WebGL profiler all let you inspect GPU allocations at a lower level than `renderer.info`.

**ADR culture**: Documenting architecture decisions is a staff engineering skill as important as the technical knowledge itself. Read Michael Nygard's original ADR proposal and the MADR (Markdown ADR) format for lightweight, team-friendly ADR templates.

This is the final rung of the Three.js curriculum. You have traveled from a blank canvas with a single cube to owning the entire GPU lifecycle and making framework-level tradeoffs. The skills from all ten rungs compose: the scene graph (L2) determines your traversal strategy for disposal; geometry internals (L3) tell you what `geometry.dispose()` actually frees; texture knowledge (L5) explains why textures are the largest budget item; the glTF pipeline (L6) reveals why GLTF assets need explicit traversal on teardown; and performance measurement (L8) gives you `renderer.info` as your leak detector. The architect has to hold all of it at once. Now you do.
