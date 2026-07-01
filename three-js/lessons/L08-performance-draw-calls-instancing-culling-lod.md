# Performance: Draw Calls, Instancing, Culling, LOD
> **Measure first, optimize second**: a scene bottlenecked by 10,000 draw calls needs different surgery than one bottlenecked by 40 million triangles — and `renderer.info` tells you which.

**Tier:** Advanced  ·  **Lesson handle:** Take a scene that renders thousands of repeated objects naively and cut its draw calls dramatically with `InstancedMesh` (or merged geometry), add LOD swaps for distant objects, and verify the win by reading `renderer.info` and frame timing before and after — diagnosing whether the bottleneck is CPU draw-call bound, vertex bound, or fill-rate bound.

---

## Intuition

Picture a chef cooking 500 identical omelettes for a banquet. Option A: crack an egg, cook it, plate it, return to the kitchen — 500 trips. Option B: crack all eggs into a bowl, cook one giant batch, divide it. Option B wins not because the cooking takes less time, but because the overhead of each trip (walking, waiting for the pan to reheat, plating setup) dominated the total time. The omelettes themselves were never the bottleneck.

A draw call is that trip. Every time your CPU tells the GPU "draw *this* mesh with *this* material at *this* position," it issues a draw call. The GPU can process geometry at blistering speed, but the CPU has to set up state — binding buffers, uploading uniforms, validating shader programs — for every single call. That setup cost is nearly constant regardless of whether the mesh has 12 triangles or 12,000. So 10,000 separate trees rendered one at a time mean 10,000 trips, each paying the full setup tax, even if every tree is identical.

The fixes follow the same logic as the chef's Option B:

- **Instancing**: "Draw this one mesh 10,000 times with these 10,000 different transforms in a single call." One trip, 10,000 omelettes.
- **Geometry merging**: Bake all the separate meshes into one big buffer. One trip again, but with less per-instance flexibility than instancing.
- **Frustum culling**: Don't cook omelettes nobody ordered. Skip objects that aren't visible from the camera.
- **LOD (Level of Detail)**: Use a rough sketch instead of a sculpture for objects far away. You save triangles, not draw calls, but vertex processing is the *other* bottleneck you hit after draw calls are tamed.

The professional discipline underlying all of this is the same: read the instruments before pulling any lever.

---

## What's Actually Happening

### The draw call pipeline in detail

Each frame, Three.js walks the scene graph and emits one WebGL draw call per visible mesh per material. Before the GPU can do anything, the CPU must:

1. **Bind the vertex buffer** (VAO/VBO) for this mesh's geometry.
2. **Activate the shader program** — switching programs is especially expensive; the GPU driver may need to recompile or re-link state.
3. **Upload uniforms** — position, normal matrix, material properties, light data.
4. **Issue the draw command** (`gl.drawElements` or `gl.drawArrays`).

The GPU then runs the vertex shader for every vertex and the fragment shader for every covered pixel. Steps 1–3 are pure CPU-side overhead. On a mid-range desktop running at 60 fps you have roughly 16 ms per frame; driver overhead alone can consume a fraction of a millisecond per call, meaning draw-call counts in the thousands eat the entire budget before the GPU has painted a single pixel.

**The magic number is not fixed.** What the CPU can submit per frame depends on driver, platform, and complexity of state changes. On WebGL (which has a notoriously high per-call cost compared to Vulkan or Metal), aim for draw calls in the low hundreds to stay comfortably real-time. Verify against your actual target hardware.

### `renderer.info`

Three.js exposes a live counter at `renderer.info.render`:

```js
console.log(renderer.info.render);
// { frame: 412, calls: 3847, triangles: 2_140_000, points: 0, lines: 0 }
console.log(renderer.info.memory);
// { geometries: 14, textures: 23 }
console.log(renderer.info.programs.length); // compiled shader programs
```

- **`calls`** — draw calls issued this frame. This is your primary draw-call diagnostic.
- **`triangles`** — total triangles submitted. High here (>1–2 million on mobile, >10–20 million on mid desktop) suggests a vertex/geometry bottleneck.
- **`programs`** — compiled GLSL programs. Each unique material variant compiles to a separate program; program switches between draws are the most expensive state change.
- **`memory.geometries`** and **`memory.textures`** — GPU-side allocations. Useful for leak detection (see L10).

`renderer.info` resets each frame only if you call `renderer.info.reset()` before rendering, or Three.js may do it automatically depending on your version. Check the source if numbers look stale. Always verify current docs.

### InstancedMesh

`THREE.InstancedMesh` takes a single `BufferGeometry` and a single `Material` and renders it N times in **one draw call**. Each instance's transform is stored in a per-instance attribute buffer (`instanceMatrix`) uploaded to the GPU as a floating-point array. The vertex shader reads the instance's column of that matrix and applies it in addition to the camera/projection matrices.

```js
const mesh = new THREE.InstancedMesh(geometry, material, count);
```

You set individual transforms via:

```js
const m = new THREE.Matrix4();
m.compose(position, quaternion, scale);
mesh.setMatrixAt(i, m);
mesh.instanceMatrix.needsUpdate = true;
```

Per-instance color is also possible via `mesh.setColorAt(i, color)` and `mesh.instanceColor`.

The GPU uploads all 10,000 matrices as one attribute buffer; the vertex shader reads them in a single draw. One draw call, 10,000 objects. The CPU cost drops from 10,000 × setup to 1 × setup.

**Constraint**: every instance shares the same geometry and the same material. If instance A is red and instance B is blue, you either use `instanceColor`, encode a color in the matrix buffer yourself, or accept two separate `InstancedMesh` objects (still far fewer draw calls than 10,000 individual meshes).

### Geometry merging

When objects are not identical — different geometries, same material — you can merge them into one `BufferGeometry` using `BufferGeometryUtils.mergeGeometries()`. This bakes all vertex data into one buffer and issues a single draw call. You lose the ability to cull or transform individual pieces at runtime, so use it for truly static scenery.

```js
import { mergeGeometries } from 'three/addons/utils/BufferGeometryUtils.js';
const merged = mergeGeometries([geoA, geoB, geoC]);
const mesh = new THREE.Mesh(merged, sharedMaterial);
scene.add(mesh);
```

### Frustum culling

Three.js performs CPU-side frustum culling automatically for every `Mesh` whose `frustumCulled` property is `true` (the default). Before each draw call, it checks whether the mesh's bounding sphere intersects the camera frustum. If not, the draw call is skipped entirely.

This is free performance for large scenes with many objects — but only works well when bounding volumes are accurate. If you modify geometry in a shader or deform it at runtime, you must call `geometry.computeBoundingSphere()` to update the cached bound, or culling will be wrong.

`InstancedMesh` culling is coarser: Three.js checks the entire instance collection against the frustum, not individual instances. If even one instance is visible, all 10,000 are submitted. For very large instance sets spread across the map, this can be a problem. The fix is to split the `InstancedMesh` into spatial tiles, or to implement per-instance culling yourself by zeroing out off-screen instance matrices (setting their scale to zero, which collapses them to a point with zero area).

### Level of Detail (LOD)

`THREE.LOD` is a container that holds multiple meshes at registered distance thresholds and switches between them as the camera moves:

```js
const lod = new THREE.LOD();
lod.addLevel(highDetailMesh, 0);     // used when distance < 50
lod.addLevel(medDetailMesh, 50);     // used when distance 50–200
lod.addLevel(lowDetailMesh, 200);    // used when distance > 200
lod.addLevel(ghostMesh, 500);        // or simply null/invisible beyond 500
scene.add(lod);
```

Three.js calls `lod.update(camera)` automatically during `renderer.render()`. Each threshold is in world-space units.

LOD saves **triangles and vertex shader invocations**, not draw calls (each LOD level is still one draw call). That's the right tool once draw-call count is under control but triangle budgets are still blowing up.

### Overdraw and fill-rate

Fill-rate is the GPU's capacity to shade pixels. If many transparent or overlapping layers are drawn over the same pixel, the fragment shader runs multiple times per pixel. This is overdraw. On fill-rate-limited hardware (mobile GPUs especially), heavy overdraw can cap frame rates even when draw calls and triangle counts look reasonable.

Diagnose overdraw by rendering the scene with an additive blending debug material: bright spots mean many layers stacking. Mitigations: sort opaque objects front-to-back (Three.js does this automatically for opaque materials), reduce large transparent quads, and avoid unnecessary post-processing passes that re-shade the full screen.

### Texture and VRAM budgets

A 4096×4096 RGBA texture uncompressed takes 64 MB of GPU memory. Load ten of those and you have consumed 640 MB — more than many mobile GPUs offer. The symptom is stuttering as the driver evicts and re-uploads textures.

Mitigations:
- Use compressed texture formats (Basis Universal / KTX2, covered in L6) to reduce VRAM footprint by 4–8×.
- Generate mipmaps (`texture.generateMipmaps = true`, the default) so the GPU samples smaller mips for distant objects, improving both VRAM cache utilization and visual quality.
- Share textures across materials rather than duplicating them.
- Keep `renderer.info.memory.textures` in view while loading assets.

---

## The Workflow (copy this)

### Step 0 — Establish a baseline you can measure

Before touching a line of optimization code, build the naive version and record numbers. Without a baseline, "it's faster" is an opinion.

```js
// At the end of your render loop, log once every 60 frames:
if (renderer.info.render.frame % 60 === 0) {
  const { calls, triangles } = renderer.info.render;
  console.log(`calls: ${calls} | triangles: ${triangles}`);
}
```

Also use the browser's built-in performance tools:
- **Chrome DevTools > Performance tab**: record a few seconds, look at the "Frames" row. If frame time exceeds 16 ms (for 60 fps), expand to see whether the CPU or GPU is the bottleneck. Long JS tasks = CPU-bound. Short JS, long GPU = GPU-bound.
- **Chrome `chrome://gpu`**: confirms hardware acceleration is active.
- For WebGL-specific GPU timing, look into the `EXT_disjoint_timer_query_webgl2` extension (check browser support before using).

Record your baseline: draw calls, triangles, and frame time (ms). Write it down. Everything you do next gets compared to this.

### Step 1 — Identify the bottleneck type

| Symptom | Likely bottleneck | Tool to confirm |
|---|---|---|
| JS profiler shows long `render()` CPU time | Draw-call count | `renderer.info.render.calls` |
| GPU utilization high, few draw calls | Vertex bound (triangles) or fill-rate | `renderer.info.render.triangles`, overdraw test |
| Stuttering on load | VRAM pressure | `renderer.info.memory` |
| Hitching when camera moves fast | Shader compilation | `renderer.info.programs` growing |

Resist the urge to apply all optimizations at once. Apply one, measure, repeat.

### Step 2 — Replace repeated `Mesh` objects with `InstancedMesh`

Find every place you loop and create multiple meshes from the same geometry + material:

```js
// BEFORE — naive: one draw call per tree
for (let i = 0; i < TREE_COUNT; i++) {
  const mesh = new THREE.Mesh(treeGeo, treeMat);
  mesh.position.set(x, 0, z);
  scene.add(mesh);
}
```

Replace with:

```js
// AFTER — instanced: one draw call total
const trees = new THREE.InstancedMesh(treeGeo, treeMat, TREE_COUNT);
trees.castShadow = true;

const dummy = new THREE.Object3D();
for (let i = 0; i < TREE_COUNT; i++) {
  dummy.position.set(x, 0, z);
  dummy.rotation.y = Math.random() * Math.PI * 2;
  dummy.updateMatrix();
  trees.setMatrixAt(i, dummy.matrix);
}
trees.instanceMatrix.needsUpdate = true;
scene.add(trees);
```

Record new `renderer.info.render.calls`. You should see a collapse from thousands of calls down to a handful.

### Step 3 — Add LOD for distant objects

For any object type where high-poly detail is wasted at distance, create two or three geometry variants:

```js
// Prepare geometry at three detail levels
const geoHi  = new THREE.SphereGeometry(1, 32, 32);  // 2048 tris
const geoMid = new THREE.SphereGeometry(1, 12, 12);  //  264 tris
const geoLo  = new THREE.SphereGeometry(1,  4,  4);  //   16 tris

// Build an LOD node for each instance — or one LOD with instanced children if you need scale
const lod = new THREE.LOD();
lod.addLevel(new THREE.Mesh(geoHi,  mat), 0);
lod.addLevel(new THREE.Mesh(geoMid, mat), 30);
lod.addLevel(new THREE.Mesh(geoLo,  mat), 120);
scene.add(lod);
```

Note: combining LOD with `InstancedMesh` requires a custom approach (Three.js does not have a built-in `InstancedLOD`). One pattern is to maintain multiple `InstancedMesh` objects — one per LOD tier — and each frame sort instances into tiers by distance, updating the instance buffers. This is more code but achieves both instancing and LOD simultaneously.

### Step 4 — Merge static geometry

For purely static, non-interactive scenery that shares a material (ground decor, rubble, etc.):

```js
import { mergeGeometries } from 'three/addons/utils/BufferGeometryUtils.js';

const pieces = [];
for (const rock of rockData) {
  const g = rockGeo.clone();
  g.applyMatrix4(new THREE.Matrix4().setPosition(rock.x, 0, rock.z));
  pieces.push(g);
}
const merged = mergeGeometries(pieces, false);
scene.add(new THREE.Mesh(merged, rockMat));
```

### Step 5 — Verify frustum culling is working

Add a helper to visualize which objects are culled. A quick diagnostic: count objects whose `.visible` flag Three.js sets to `false` during the render loop. Alternatively, check that your bounding spheres are up to date after any deformation:

```js
geometry.computeBoundingBox();
geometry.computeBoundingSphere();
```

For `InstancedMesh`, if you want per-instance culling, set a given instance's scale to zero when it is behind the camera:

```js
dummy.scale.setScalar(0);  // effectively hides the instance
dummy.updateMatrix();
mesh.setMatrixAt(i, dummy.matrix);
mesh.instanceMatrix.needsUpdate = true;
```

### Step 6 — Record the after numbers and write them down

```
BEFORE:  calls=3847  triangles=2,140,000  frame=22ms (bottleneck: CPU draw-call bound)
AFTER:   calls=14    triangles=1,050,000  frame=7ms  (headroom restored)
```

If the improvement is less than expected, re-profile. The bottleneck may have shifted. Moving from 3000 draw calls to 14 might reveal that a shadow pass still issues its own draw calls (shadow maps render the scene a second time — see L4). Check `renderer.shadowMap.enabled` and `castShadow` on your `InstancedMesh`; shadow rendering respects instancing, so it should also collapse.

---

## Produce the Artifact

Build a scene with 5,000 floating cubes and measure the difference. Copy this skeleton, fill in the `// TODO` sections, and record your before/after numbers.

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8" />
  <style>
    body { margin: 0; }
    canvas { display: block; }
    #info {
      position: fixed; top: 10px; left: 10px;
      color: white; background: rgba(0,0,0,.5);
      font-family: monospace; font-size: 13px;
      padding: 8px 12px; border-radius: 4px;
    }
  </style>
</head>
<body>
<div id="info">Loading…</div>
<script type="module">
import * as THREE from 'https://cdn.jsdelivr.net/npm/three@latest/build/three.module.js';
import { OrbitControls } from 'https://cdn.jsdelivr.net/npm/three@latest/examples/jsm/controls/OrbitControls.js';
import { mergeGeometries } from 'https://cdn.jsdelivr.net/npm/three@latest/examples/jsm/utils/BufferGeometryUtils.js';

const COUNT = 5000;
const SPREAD = 300;
const USE_INSTANCING = true;   // TODO: toggle false to see the naive baseline

// ── Renderer ──────────────────────────────────────────────────────────────────
const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setPixelRatio(devicePixelRatio);
renderer.setSize(innerWidth, innerHeight);
document.body.appendChild(renderer.domElement);

// ── Scene + Camera ────────────────────────────────────────────────────────────
const scene = new THREE.Scene();
scene.background = new THREE.Color(0x1a1a2e);

const camera = new THREE.PerspectiveCamera(60, innerWidth / innerHeight, 0.1, 2000);
camera.position.set(0, 60, 120);

const controls = new OrbitControls(camera, renderer.domElement);
controls.enableDamping = true;

// ── Lighting ──────────────────────────────────────────────────────────────────
scene.add(new THREE.AmbientLight(0xffffff, 0.4));
const dir = new THREE.DirectionalLight(0xffffff, 1.2);
dir.position.set(50, 100, 50);
scene.add(dir);

// ── Geometry + Material ───────────────────────────────────────────────────────
const geo = new THREE.BoxGeometry(1, 1, 1);
const mat = new THREE.MeshStandardMaterial({ color: 0x4fc3f7 });

function randomPos() {
  return new THREE.Vector3(
    (Math.random() - 0.5) * SPREAD,
    (Math.random() - 0.5) * SPREAD * 0.5,
    (Math.random() - 0.5) * SPREAD,
  );
}

if (USE_INSTANCING) {
  // ── OPTIMIZED: InstancedMesh ────────────────────────────────────────────────
  const mesh = new THREE.InstancedMesh(geo, mat, COUNT);
  const dummy = new THREE.Object3D();

  for (let i = 0; i < COUNT; i++) {
    const p = randomPos();
    dummy.position.copy(p);
    dummy.rotation.set(
      Math.random() * Math.PI,
      Math.random() * Math.PI,
      Math.random() * Math.PI,
    );
    dummy.updateMatrix();
    mesh.setMatrixAt(i, dummy.matrix);
  }
  mesh.instanceMatrix.needsUpdate = true;
  scene.add(mesh);

} else {
  // ── NAIVE: one Mesh per cube ────────────────────────────────────────────────
  // TODO: run this first; record calls from renderer.info.render.calls
  for (let i = 0; i < COUNT; i++) {
    const m = new THREE.Mesh(geo, mat);
    m.position.copy(randomPos());
    m.rotation.set(
      Math.random() * Math.PI,
      Math.random() * Math.PI,
      Math.random() * Math.PI,
    );
    scene.add(m);
  }
}

// ── LOD Demo: add a central high-poly sphere with LOD ────────────────────────
const lod = new THREE.LOD();
[
  [new THREE.SphereGeometry(5, 64, 64), 0],
  [new THREE.SphereGeometry(5, 16, 16), 60],
  [new THREE.SphereGeometry(5,  6,  6), 150],
].forEach(([g, dist]) =>
  lod.addLevel(new THREE.Mesh(g, new THREE.MeshStandardMaterial({ color: 0xff7043 })), dist)
);
scene.add(lod);

// ── Resize ────────────────────────────────────────────────────────────────────
window.addEventListener('resize', () => {
  camera.aspect = innerWidth / innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(innerWidth, innerHeight);
});

// ── Render Loop ───────────────────────────────────────────────────────────────
const info = document.getElementById('info');
let lastTime = performance.now();
let frameCount = 0;
let fps = 0;

renderer.setAnimationLoop(() => {
  const now = performance.now();
  frameCount++;
  if (now - lastTime >= 500) {
    fps = Math.round(frameCount / ((now - lastTime) / 1000));
    frameCount = 0;
    lastTime = now;
  }

  controls.update();
  renderer.render(scene, camera);

  const { calls, triangles } = renderer.info.render;
  info.textContent =
    `Mode: ${USE_INSTANCING ? 'InstancedMesh' : 'Naive'}\n` +
    `FPS: ${fps}\n` +
    `Draw calls: ${calls}\n` +
    `Triangles: ${triangles.toLocaleString()}\n` +
    `Geometries: ${renderer.info.memory.geometries}\n` +
    `Textures: ${renderer.info.memory.textures}`;
});
</script>
</body>
</html>
```

**What to do:**

1. Set `USE_INSTANCING = false`. Open the page. Record FPS, draw calls, triangle count.
2. Set `USE_INSTANCING = true`. Reload. Record the same numbers.
3. Open DevTools > Performance. Record 3 seconds in each mode. Compare the CPU time consumed by the render loop.
4. In the instanced version, orbit the camera far from the central sphere. Watch `renderer.info.render.triangles` drop as the LOD swaps in lower-poly versions.
5. **Bonus**: modify the LOD thresholds (60, 150) and observe the visual pop. Find the minimum thresholds that look acceptable while maximizing triangle savings.

Your artifact is the before/after table: fill it in.

| Metric | Naive | Instanced | Delta |
|---|---|---|---|
| Draw calls | ? | ? | ? |
| Triangles | ? | ? | ? |
| Frame time (ms) | ? | ? | ? |
| Geometries in memory | ? | ? | ? |

---

## Pitfalls

### Pitfall 1 — Optimizing before measuring

**Mistake**: Instancing everything in a scene where draw calls are 50, and the real bottleneck is a 10,000-triangle uncompressed character model loaded 20 times.

**Fix**: Always read `renderer.info` first. If `calls` is under a few hundred and frame time is high, the bottleneck is elsewhere — vertex count, texture size, or fill-rate. Apply the right tool.

---

### Pitfall 2 — Forgetting `instanceMatrix.needsUpdate = true`

**Mistake**: You call `setMatrixAt()` to animate instance transforms every frame, but instances don't move.

**Fix**: After any call to `setMatrixAt()` or `setColorAt()`, you must flag the buffer dirty:

```js
mesh.instanceMatrix.needsUpdate = true;
// and for color:
mesh.instanceColor.needsUpdate = true;
```

Three.js will not re-upload the buffer to the GPU unless it is marked dirty. This is a deliberate performance optimization — uploading large buffers every frame when nothing changed is expensive.

---

### Pitfall 3 — Instancing with a material that uses object-unique uniforms

**Mistake**: You instance 1,000 objects but each needs a unique `emissiveIntensity`. You try to set it per-instance on the shared material — but it's a uniform; changing it affects all instances.

**Fix**: Encode per-instance variation as a vertex attribute. Three.js's `instanceColor` is the clearest example. For custom per-instance data, add a custom attribute to the `InstancedBufferGeometry` and read it in a custom shader. Alternatively, accept multiple `InstancedMesh` objects grouped by visual variant — even 10 instanced groups beats 1,000 individual meshes.

---

### Pitfall 4 — Shadow maps doubling your draw calls

**Mistake**: You reduce draw calls to 20 using instancing, but frame time barely improves because shadows are still being rendered naively.

**Fix**: Shadow maps render the scene from the light's perspective — another full render pass. `InstancedMesh` is shadow-aware when `castShadow = true` on the instanced mesh; Three.js handles it correctly in one shadow-pass draw call. If you are using merged geometry, shadows also merge. But if some objects are not participating in instancing, their shadow calls still accumulate. Check `calls` with `renderer.shadowMap.enabled = false` temporarily to isolate shadow pass cost.

---

### Pitfall 5 — LOD popping is jarring

**Mistake**: LOD thresholds too close to the camera cause visible geometry swaps ("popping") the player can see clearly.

**Fix**: 
- Push the threshold farther out where angular size is small enough that detail loss is imperceptible.
- Crossfade LODs using `lod.levels[i].object.material.opacity` or a dithering technique (requires a custom shader).
- Use Three.js's `LOD.autoUpdate` and `LOD.update()` to ensure LOD evaluates every frame; if `autoUpdate` is `false` and you forget to call `update()`, all instances show the same LOD level regardless of distance.

---

### Pitfall 6 — Merged geometry can't be partially culled

**Mistake**: You merge 500 rocks spread across a 1 km map. Their merged bounding sphere covers the whole map, so frustum culling never rejects the merged mesh — even when only 5 rocks are visible, the GPU processes all 500.

**Fix**: Split large merged meshes into spatial tiles (e.g., 8×8 grid of chunks). Each tile has a modest bounding sphere and is correctly culled when off-screen. This is the same strategy used by terrain systems and open-world engines.

---

### Pitfall 7 — `renderer.info.render.calls` includes the shadow pass

The `calls` counter accumulates across all render passes in a single frame, including shadow maps. When you see unexpectedly high call counts, disable shadows temporarily (`renderer.shadowMap.enabled = false`) to isolate scene-geometry draws from shadow draws.

---

### Pitfall 8 — Animating instance matrices every frame is expensive at scale

**Mistake**: You update `setMatrixAt()` for all 50,000 instances every frame, even those that aren't moving.

**Fix**: Only update dirty instances. Keep a `dirty` flag per instance and only call `setMatrixAt` for those that changed. Re-upload the buffer once at the end:

```js
let anyDirty = false;
for (let i = 0; i < COUNT; i++) {
  if (dirtyFlags[i]) {
    mesh.setMatrixAt(i, matrices[i]);
    dirtyFlags[i] = false;
    anyDirty = true;
  }
}
if (anyDirty) mesh.instanceMatrix.needsUpdate = true;
```

---

## Terms Used

**Draw call**
A single command from the CPU to the GPU to render a mesh. Carries setup overhead (buffer binding, uniform upload, state validation) that is largely constant regardless of mesh size. High draw-call count saturates the CPU command-submission pipeline.

**`renderer.info`**
A live diagnostic object on the Three.js `WebGLRenderer` that tracks per-frame counters: `render.calls` (draw calls), `render.triangles`, `render.frame`, and memory statistics like `memory.geometries` and `memory.textures`. Essential first read when diagnosing performance.

**`InstancedMesh`**
A Three.js object that renders one geometry N times in a single draw call by storing per-instance transform data in a GPU buffer attribute (`instanceMatrix`). Also supports per-instance color via `instanceColor`.

**`instanceMatrix`**
A `THREE.InstancedBufferAttribute` holding a 4×4 matrix per instance, stored as a flat Float32Array. Must be marked `.needsUpdate = true` after changes before Three.js re-uploads it.

**Geometry merging**
Combining multiple separate `BufferGeometry` objects into one, using `BufferGeometryUtils.mergeGeometries()`, so they can be rendered in a single draw call. Suited for static, non-individually-culled scenery.

**Frustum culling**
Skipping the draw call for any object whose bounding sphere does not intersect the camera's view frustum. Three.js performs this automatically per `Mesh` when `frustumCulled = true` (default). Saves CPU draw-call submission cost for off-screen objects.

**Bounding sphere / bounding box**
Geometric proxy volumes used for fast intersection tests. Must be recomputed (`geometry.computeBoundingSphere()`) after programmatic geometry modification, or culling produces incorrect results.

**LOD (Level of Detail)**
A technique that swaps a high-polygon mesh for a lower-polygon version at a registered distance threshold, reducing vertex shader work for distant objects. Three.js provides `THREE.LOD` which handles the swap automatically during `renderer.render()`.

**Overdraw**
Rendering multiple layers of fragment shader output on the same pixel, multiplying fill-rate cost. Common with transparent materials and large overlapping quads. Diagnosed with additive blending debug materials.

**Fill-rate**
The GPU's capacity to shade pixels per second. Fill-rate bottlenecks manifest as high GPU utilization with low triangle counts — typically from overdraw, heavy fragment shaders, or high resolution with MSAA.

**VRAM (Video RAM)**
GPU-side memory for textures, geometry buffers, framebuffers, and shader programs. Exhausting VRAM causes stuttering as assets are evicted and re-uploaded. Tracked via `renderer.info.memory`.

**Shader program**
A compiled GPU program consisting of a vertex and fragment shader. Program switches between draw calls are among the most expensive state changes. The number of active programs is visible via `renderer.info.programs.length`.

**`instanceMatrix.needsUpdate`**
A flag that tells Three.js the `InstancedBufferAttribute` content has changed and must be re-uploaded to the GPU. Setting it to `true` triggers a `gl.bufferData` or `gl.bufferSubData` call on next render. Essential for animated instanced scenes; forgetting it means transforms appear frozen.

**Spatial tiling / chunking**
Dividing a large scene into a grid of spatial cells, each renderable as a separate draw call with its own bounding volume. Enables per-chunk frustum culling where a single merged mesh would never be culled. Standard in open-world terrain rendering.

---

## Going Deeper

**Where to go next on draw calls**: Study the WebGL/WebGPU command buffer and how multi-draw extensions (when available) push the batching further. Look into three-mesh-bvh (by gkjohnson) for acceleration structures that speed up raycasting and can assist custom culling on large scenes.

**Texture compression**: L5 introduced textures; for large scenes, revisit KTX2 + Basis Universal and understand how it cuts VRAM by 4–8× without visible quality loss at distance.

**Profiling tools**: Explore Spector.js (a WebGL frame inspector) for GPU-level draw call inspection, and the Chrome GPU DevTools for frame timing breakdown. These give visibility below what `renderer.info` exposes.

**Shadow optimization**: L4 covered shadow maps at an introductory level. Now that you can measure shadow-pass cost separately, explore `CascadedShadowMaps` (a community add-on) and shadow distance clipping to reduce the per-frame shadow render cost.

**The bridge to L9**: Once draw calls, triangle counts, and VRAM are under control, the remaining gains come from custom render pipelines — post-processing passes, custom GLSL shaders, and render targets. L9 drops you below the Three.js material abstraction into direct GPU programming, where you control exactly what the fragment shader computes on every pixel.
