# L06 — Loading glTF and Animating Rigged Models
> **From scratch to production assets**: Load compressed glTF, play skeletal animations, crossfade between clips, and inspect the loaded scene graph.

**Tier:** Intermediate  ·  **Lesson handle:** Load a rigged, animated glTF model (Draco-compressed with KTX2 textures), play and crossfade between two animation clips through an AnimationMixer driven by delta time, and traverse the loaded hierarchy to recolor a specific sub-mesh's material.

---

## Intuition

Imagine you've been building furniture by carving each piece from raw wood — that's what the last three lessons were: hand-authoring BufferGeometry, placing lights, writing materials by hand. It works, and understanding it is essential. But nobody ships a game character by typing vertex coordinates.

Real production assets arrive as files — exported from Blender, Maya, or Houdini, compressed for the web, and loaded at runtime. The file format that won the standards war for the web is **glTF** (GL Transmission Format). Think of glTF the way you think of JPEG for images: it is not an editor format, it is a *runtime delivery* format. It is deliberately designed to be as close to "what the GPU needs" as possible, so parsing it is cheap.

Now add **animation**. A rigged character is like a puppet: it has a mesh (the skin), a skeleton of bones (the rig), and keyframe data that moves the bones through time. Three.js has a full animation system — `AnimationMixer`, `AnimationClip`, `AnimationAction` — that reads this keyframe data and moves skeleton joints on every frame. You drive it with delta time, exactly as you learned in L02.

The concrete analogy: an `AnimationClip` is a recording of a performance (an actor doing a walk cycle). An `AnimationMixer` is the playback deck for a single actor. An `AnimationAction` is pressing Play on one specific recording in that deck — and you can have multiple recordings playing at different volumes at the same time, which is how blending works.

By the end of this lesson, you will:
- Understand why glTF plus Draco/Meshopt compression and KTX2/Basis texture compression is the standard delivery pipeline for the web.
- Load a glTF model with the correct loader chain (including decoders).
- Traverse the resulting scene graph to find and modify a specific sub-mesh.
- Play animations through an `AnimationMixer`, drive it with delta time, and crossfade between two clips.
- Know the pitfalls that trip up nearly every first-time glTF user.

---

## What's Actually Happening

### Why glTF?

glTF solves a specific problem: 3D content needs to cross the gap from authoring tools to runtime renderers with zero ambiguity and minimal parsing cost. Before glTF, every engine had its own binary format (FBX, OBJ, COLLADA, proprietary blobs) and converters were lossy and fragile.

glTF 2.0 is an open Khronos standard. Its design goals:
- **JSON descriptor + binary blob.** The `.gltf` file is plain JSON describing scene structure, nodes, meshes, materials, and animations. The `.bin` file is a raw binary buffer containing all vertex data and keyframes. The GPU-side layout is described so explicitly that Three.js can map the buffer almost directly to a WebGL buffer object without re-parsing it.
- **PBR by default.** The base material model is metalness/roughness PBR (exactly what you learned in L05), so materials round-trip faithfully.
- **Extension system.** Compression, transmission formats, and special material types live in versioned extensions, so the core format stays stable.

The two most important extensions for web delivery:

**KHR_draco_mesh_compression (Draco):** Google's geometry compression. It encodes mesh connectivity and attributes using graph-theoretic compression, typically achieving 5–10× size reduction on a triangle mesh. The tradeoff is decode CPU cost — Draco decompression runs on load, not on every frame.

**KHR_meshopt_compression (Meshopt):** A newer alternative from zeux (author of meshoptimizer). It is faster to decode than Draco and slightly worse compression ratio, making it better for meshes that must load quickly on lower-powered devices. glTF can carry both; Three.js supports both.

**KHR_texture_basisu (KTX2/Basis Universal):** Normal image formats (JPEG, PNG) must be decoded to raw RGBA and then re-encoded by the GPU into its own compressed format (BC, ASTC, ETC — hardware-dependent). Basis Universal textures transcode directly into whatever GPU format the current hardware supports, skipping the intermediate RGBA step. This reduces texture memory and upload time significantly. KTX2 is the container format; Basis Universal is the codec inside it.

### The Loader Chain

To load a glTF with these extensions you need:
1. `GLTFLoader` — the main loader. Lives in `three/examples/jsm/loaders/GLTFLoader.js`.
2. `DRACOLoader` — decodes Draco geometry. Needs a WASM/JS decoder, which you point at a directory of decoder files.
3. `KTX2Loader` — decodes KTX2/Basis textures. Also needs a WASM transcoder, and it needs a reference to your WebGL renderer to know which GPU texture format to target.
4. `MeshoptDecoder` — decodes Meshopt-compressed buffers. A small WASM module you import and attach.

You configure DRACOLoader, KTX2Loader, and MeshoptDecoder on the GLTFLoader instance before calling `load()`.

### The glTF Scene Graph

When `GLTFLoader.load()` completes, its callback receives a `gltf` object:

```
gltf.scene        — a THREE.Group (the root of the loaded scene)
gltf.scenes       — array of all scenes in the file (usually just one)
gltf.animations   — array of THREE.AnimationClip objects
gltf.cameras      — array of cameras defined in the file (often empty)
gltf.asset        — metadata (generator, version string)
```

`gltf.scene` is a normal Three.js `Object3D` tree. Every node in the glTF becomes a `THREE.Object3D`, `THREE.Mesh`, `THREE.Bone`, or `THREE.SkinnedMesh` depending on what it is. You traverse it exactly as you would any scene graph (L02), with `traverse()` or `getObjectByName()`.

### Skinned Meshes and Skeletons

A **SkinnedMesh** is a regular mesh where each vertex stores, in addition to position and normal, up to four bone indices and four corresponding weights. The vertex shader blends the bone transforms before computing the final position — this is the "skinning" computation that runs on the GPU every frame.

The skeleton is a tree of `THREE.Bone` objects. Each `Bone` is an `Object3D` with a transform. The `AnimationMixer` updates bone transforms; the GPU reads them via a uniform texture (a "bone texture") and applies them per-vertex.

You do not manually manipulate bones unless you are writing inverse kinematics. The animation system does this for you.

### AnimationMixer, AnimationClip, AnimationAction

`AnimationClip` — a named, self-contained recording. It contains `KeyframeTracks`, one per animated property. A `KeyframeTracks` stores timestamps and values for things like `"mixamorigSpine.quaternion"` (the rotation of a specific bone over time) or `"Mesh.morphTargetInfluences[0]"` (a shape key weight).

```js
// Simplified shape of one KeyframeTrack inside an AnimationClip
{
  name: 'mixamorigSpine.quaternion',
  times: [0, 0.5, 1.0],                        // seconds
  values: [0,0,0,1, 0.02,0,0,0.99, 0,0,0,1],   // flattened quaternions, one per keyframe
}
```

`AnimationMixer` — the playback engine for one object (usually `gltf.scene`). It updates all active actions when you call `mixer.update(delta)`. You must call this every frame with the elapsed time in seconds (not milliseconds).

`AnimationAction` — a handle to one clip playing on one mixer. You get one by calling `mixer.clipAction(clip)`. The action has state: weight, time scale, loop mode, enabled flag. Important methods:
- `action.play()` — starts playback (or resumes if paused)
- `action.stop()` — stops and resets
- `action.fadeIn(duration)` — ramps weight from 0 to 1 over `duration` seconds
- `action.fadeOut(duration)` — ramps weight from 1 to 0 over `duration` seconds
- `action.crossFadeTo(otherAction, duration, warp)` — convenience: fades this action out while fading the other in, optionally warping time scales to match

When multiple actions are playing simultaneously, their effects are blended additively weighted by their current `weight`. This is how you get smooth transitions — you don't snap between animations, you crossfade.

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Walk: crossFadeTo walkAction<br/>weight ramps 1 to 0 / 0 to 1
    Walk --> Idle: crossFadeTo idleAction<br/>weight ramps 1 to 0 / 0 to 1
```
*The character is always driven by exactly one dominant action; crossFadeTo ramps the outgoing and incoming weights over the fade duration.*

### The Update Loop

Nothing moves until you call `mixer.update(deltaSeconds)` every frame. This is the same delta time pattern from L02. The mixer accumulates time, advances each active action's internal clock, evaluates all KeyframeTracks at the current time, and writes the results to the affected objects' properties.

---

## The Workflow (Copy This)

**1. Install and import the correct loaders.**

```bash
npm install three
```

Three.js ships its loaders under `three/examples/jsm/`. No separate install needed — they are part of the three package. You also need the Draco decoder files (WASM + JS) served statically, and the KTX2 transcoder files similarly. Both ship inside the `three` npm package under `three/examples/jsm/libs/draco/` and `three/examples/jsm/libs/basis/`. Copy them to your public/static directory so your dev server can serve them.

```js
import * as THREE from 'three';
import { GLTFLoader }     from 'three/examples/jsm/loaders/GLTFLoader.js';
import { DRACOLoader }    from 'three/examples/jsm/loaders/DRACOLoader.js';
import { KTX2Loader }     from 'three/examples/jsm/loaders/KTX2Loader.js';
import { MeshoptDecoder } from 'three/examples/jsm/libs/meshopt_decoder.module.js';
```

**2. Set up the renderer (required before KTX2Loader).**

KTX2Loader needs the renderer to detect GPU capabilities, so set up your renderer first (as in L01).

```js
const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setPixelRatio(window.devicePixelRatio);
renderer.setSize(window.innerWidth, window.innerHeight);
renderer.outputColorSpace = THREE.SRGBColorSpace;
document.body.appendChild(renderer.domElement);
```

**3. Configure the loader chain.**

```js
const dracoLoader = new DRACOLoader();
dracoLoader.setDecoderPath('/draco/');   // path to your copied decoder files

const ktx2Loader = new KTX2Loader();
ktx2Loader.setTranscoderPath('/basis/'); // path to your copied transcoder files
ktx2Loader.detectSupport(renderer);      // must call before loading

const loader = new GLTFLoader();
loader.setDRACOLoader(dracoLoader);
loader.setKTX2Loader(ktx2Loader);
loader.setMeshoptDecoder(MeshoptDecoder);
```

**4. Load the model.**

```js
let mixer;
let idleAction, walkAction, currentAction;

loader.load(
  '/models/character.glb',
  (gltf) => {
    const model = gltf.scene;
    scene.add(model);

    // Step 5 — inspect and modify the scene graph
    inspectAndModify(model);

    // Step 6 — set up animation
    mixer = new THREE.AnimationMixer(model);
    const clips = gltf.animations;

    // Find clips by name (names come from the authoring tool)
    const idleClip = THREE.AnimationClip.findByName(clips, 'Idle');
    const walkClip = THREE.AnimationClip.findByName(clips, 'Walk');

    idleAction = mixer.clipAction(idleClip);
    walkAction = mixer.clipAction(walkClip);

    // Start with idle playing at full weight
    idleAction.play();
    currentAction = idleAction;
  },
  (progress) => {
    console.log(`Loading: ${(progress.loaded / progress.total * 100).toFixed(1)}%`);
  },
  (error) => {
    console.error('GLTFLoader error:', error);
  }
);
```

**5. Traverse the loaded scene graph.**

```js
function inspectAndModify(model) {
  model.traverse((node) => {
    // Log every node for inspection
    console.log(node.type, node.name);

    // Make every mesh cast and receive shadows
    if (node.isMesh) {
      node.castShadow    = true;
      node.receiveShadow = true;
    }

    // Target a specific sub-mesh by name and swap its material color
    if (node.isMesh && node.name === 'Jacket') {
      // Clone the material so we don't affect other meshes sharing it
      node.material = node.material.clone();
      node.material.color.set(0x1a73e8); // blue jacket
    }
  });
}
```

**6. Drive the mixer in the render loop.**

```js
const clock = new THREE.Clock();

function animate() {
  requestAnimationFrame(animate);
  const delta = clock.getDelta(); // seconds since last frame

  if (mixer) mixer.update(delta);

  renderer.render(scene, camera);
}
animate();
```

**7. Implement a crossfade transition.**

```js
function crossFadeTo(toAction, duration = 0.5) {
  if (currentAction === toAction) return;

  toAction.reset();           // rewind the target clip to its start
  toAction.play();            // start it (at weight 0)
  currentAction.crossFadeTo(toAction, duration, true); // warp=true syncs time scale
  currentAction = toAction;
}

// Example: switch to walk on keypress
window.addEventListener('keydown', (e) => {
  if (e.key === 'w') crossFadeTo(walkAction);
  if (e.key === 'i') crossFadeTo(idleAction);
});
```

---

## Produce the Artifact

Below is the complete minimal example. It assumes:
- A `.glb` file at `/models/character.glb` with two animation clips named `"Idle"` and `"Walk"`.
- Draco decoder files copied to `/public/draco/`.
- KTX2 transcoder files copied to `/public/basis/`.
- A Vite or similar dev server that serves `/public` statically.

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8" />
  <title>L06 — glTF Animation</title>
  <style>
    body { margin: 0; overflow: hidden; background: #111; }
    #info {
      position: fixed; top: 12px; left: 12px;
      color: #fff; font: 14px/1.6 monospace;
      background: rgba(0,0,0,0.5); padding: 8px 12px; border-radius: 6px;
    }
  </style>
</head>
<body>
<div id="info">W = Walk &nbsp; I = Idle</div>
<script type="module">
import * as THREE from 'three';
import { OrbitControls } from 'three/examples/jsm/controls/OrbitControls.js';
import { GLTFLoader }    from 'three/examples/jsm/loaders/GLTFLoader.js';
import { DRACOLoader }   from 'three/examples/jsm/loaders/DRACOLoader.js';
import { KTX2Loader }    from 'three/examples/jsm/loaders/KTX2Loader.js';
import { MeshoptDecoder } from 'three/examples/jsm/libs/meshopt_decoder.module.js';

// ── Renderer ──────────────────────────────────────────────────────────────────
const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setPixelRatio(window.devicePixelRatio);
renderer.setSize(window.innerWidth, window.innerHeight);
renderer.shadowMap.enabled = true;
renderer.outputColorSpace = THREE.SRGBColorSpace;
document.body.appendChild(renderer.domElement);

// ── Scene + Camera ────────────────────────────────────────────────────────────
const scene = new THREE.Scene();
scene.background = new THREE.Color(0x222222);
scene.fog = new THREE.Fog(0x222222, 10, 40);

const camera = new THREE.PerspectiveCamera(
  45, window.innerWidth / window.innerHeight, 0.1, 100
);
camera.position.set(0, 1.6, 4);

// ── Controls ──────────────────────────────────────────────────────────────────
const controls = new OrbitControls(camera, renderer.domElement);
controls.target.set(0, 1, 0);
controls.update();

// ── Lights ────────────────────────────────────────────────────────────────────
const ambient = new THREE.AmbientLight(0xffffff, 0.4);
scene.add(ambient);

const sun = new THREE.DirectionalLight(0xffffff, 1.2);
sun.position.set(3, 8, 5);
sun.castShadow = true;
sun.shadow.mapSize.set(1024, 1024);
scene.add(sun);

// ── Ground ────────────────────────────────────────────────────────────────────
const ground = new THREE.Mesh(
  new THREE.PlaneGeometry(20, 20),
  new THREE.MeshStandardMaterial({ color: 0x444444, roughness: 0.9 })
);
ground.rotation.x = -Math.PI / 2;
ground.receiveShadow = true;
scene.add(ground);

// ── Loader Chain ──────────────────────────────────────────────────────────────
const dracoLoader = new DRACOLoader();
dracoLoader.setDecoderPath('/draco/');

const ktx2Loader = new KTX2Loader();
ktx2Loader.setTranscoderPath('/basis/');
ktx2Loader.detectSupport(renderer);

const gltfLoader = new GLTFLoader();
gltfLoader.setDRACOLoader(dracoLoader);
gltfLoader.setKTX2Loader(ktx2Loader);
gltfLoader.setMeshoptDecoder(MeshoptDecoder);

// ── Animation State ───────────────────────────────────────────────────────────
let mixer = null;
let currentAction = null;
let idleAction = null;
let walkAction = null;

function crossFadeTo(toAction, duration = 0.4) {
  if (!toAction || currentAction === toAction) return;
  toAction.reset().play();
  if (currentAction) currentAction.crossFadeTo(toAction, duration, true);
  currentAction = toAction;
}

// ── Load Model ────────────────────────────────────────────────────────────────
gltfLoader.load(
  '/models/character.glb',
  (gltf) => {
    const model = gltf.scene;

    // Traverse: shadows + material override on a named mesh
    model.traverse((node) => {
      if (!node.isMesh) return;
      node.castShadow    = true;
      node.receiveShadow = true;

      if (node.name === 'Jacket') {
        node.material = node.material.clone();
        node.material.color.set(0x1a73e8);
      }
    });

    scene.add(model);

    // Set up mixer
    mixer = new THREE.AnimationMixer(model);
    const clips = gltf.animations;

    console.log('Available clips:', clips.map(c => c.name));

    const idleClip = THREE.AnimationClip.findByName(clips, 'Idle');
    const walkClip = THREE.AnimationClip.findByName(clips, 'Walk');

    if (idleClip) {
      idleAction = mixer.clipAction(idleClip);
      idleAction.play();
      currentAction = idleAction;
    }

    if (walkClip) {
      walkAction = mixer.clipAction(walkClip);
    }
  },
  undefined,
  (err) => console.error('Load error:', err)
);

// ── Input ─────────────────────────────────────────────────────────────────────
window.addEventListener('keydown', (e) => {
  if (e.key === 'w' || e.key === 'W') crossFadeTo(walkAction);
  if (e.key === 'i' || e.key === 'I') crossFadeTo(idleAction);
});

// ── Resize ────────────────────────────────────────────────────────────────────
window.addEventListener('resize', () => {
  camera.aspect = window.innerWidth / window.innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(window.innerWidth, window.innerHeight);
});

// ── Render Loop ───────────────────────────────────────────────────────────────
const clock = new THREE.Clock();

(function animate() {
  requestAnimationFrame(animate);
  const delta = clock.getDelta();
  if (mixer) mixer.update(delta);
  controls.update();
  renderer.render(scene, camera);
})();
</script>
</body>
</html>
```

### Where to get a test model

The **Khronos glTF Sample Models** repository (on GitHub: KhronosGroup/glTF-Sample-Models) contains dozens of reference models including animated characters. The **Mixamo** service (Adobe) provides free rigged, animated humanoid characters that export as glTF. The **ReadyPlayerMe** avatars export as glTF with standard bone naming.

For a Draco-compressed GLB, you can compress any existing GLB using the **glTF-Transform** CLI tool:

```bash
npm install -g @gltf-transform/cli
gltf-transform draco input.glb output-draco.glb
gltf-transform etc1s input.glb output-ktx2.glb  # KTX2/Basis texture compression
```

Inspect any glTF file visually at **gltf.report** or in the **Babylon.js Sandbox** — both are free online tools that show the scene hierarchy, mesh names, and animation clip names, which you need to know before writing your loader code.

---

## Pitfalls

### 1. Forgetting to copy the decoder/transcoder files

`DRACOLoader` and `KTX2Loader` both need WASM binaries served at the path you specify. If you set `setDecoderPath('/draco/')` but your build tool does not copy those files to `/public/draco/`, you get a silent failure or a cryptic 404. Fix: manually copy the contents of `node_modules/three/examples/jsm/libs/draco/` and `node_modules/three/examples/jsm/libs/basis/` to your public directory, or write a build plugin to do it automatically.

### 2. Not calling `ktx2Loader.detectSupport(renderer)` before loading

KTX2Loader must query the renderer for WebGL extension support to know which GPU texture format to transcode into. If you call `load()` before `detectSupport()`, the transcoder does not know the target format and will error. Always call `detectSupport(renderer)` immediately after constructing the loader.

### 3. Wrong `outputColorSpace` on the renderer

glTF textures that represent color (baseColorMap, emissiveMap) are in sRGB. If your renderer's `outputColorSpace` is not `THREE.SRGBColorSpace`, these textures will look washed out. This is the same pitfall from L05 but it is especially visible on loaded models. GLTFLoader sets texture color spaces correctly internally, but the renderer must also be configured to output in sRGB. Check this first if your model looks wrong.

### 4. Calling `mixer.update()` with milliseconds instead of seconds

`clock.getDelta()` returns seconds. If you accidentally pass milliseconds (e.g., from `performance.now()` differences), your animations will run at 1/1000 of normal speed — they will appear completely frozen. The fix is always to use `THREE.Clock` and its `getDelta()` method, which already returns seconds.

### 5. Not calling `toAction.reset()` before `crossFadeTo`

If you call `crossFadeTo(walkAction)` and `walkAction` has already played to its end and stopped, its internal time is at the clip's duration and its `enabled` flag is `false`. Calling `play()` on it without `reset()` first means it starts from the end, not the beginning. Always call `action.reset()` before starting a crossfade to a previously-played action.

### 6. Sharing materials across sub-meshes without cloning

When GLTFLoader loads a model, multiple `Mesh` objects in the hierarchy may share the same `Material` instance (because the glTF file has one material used by many primitives). If you do `node.material.color.set(...)` without cloning, you recolor every mesh that uses that material. The fix is `node.material = node.material.clone()` before modifying — as shown in the workflow above.

### 7. Searching for clip names without inspecting first

Clip names come from the authoring tool — they could be `"Idle"`, `"idle"`, `"CharacterArmature|Idle"`, or `"Take 001"`. `THREE.AnimationClip.findByName()` does a case-sensitive exact match. Log `gltf.animations.map(c => c.name)` in your load callback before writing any clip-lookup code, so you know exactly what strings to search for.

### 8. Adding the model to the scene before the loader callback fires

`GLTFLoader.load()` is asynchronous. If you try to add `gltf.scene` to your scene outside the callback — before the load completes — you get nothing or undefined. All post-load setup (add to scene, traverse, set up mixer, start animations) must happen inside the success callback or in an `async/await` equivalent using the promise-based `.loadAsync()` method.

### 9. Skipping shadow setup on SkinnedMesh

SkinnedMesh shadows require extra care. By default, `castShadow` is `false` on loaded meshes. You must traverse and set `castShadow = true` on every `SkinnedMesh` and `Mesh` in the loaded hierarchy (as shown in the workflow). Also note that skinned mesh shadows can be more expensive — each skinned shadow caster re-runs the skinning shader during the shadow pass.

### 10. Disposing decoders at the wrong time

`DRACOLoader` and `KTX2Loader` hold WASM workers. If you are done loading and want to free those resources, call `dracoLoader.dispose()` and `ktx2Loader.dispose()` after all loads complete. Do not dispose them mid-load or before the GLTFLoader is done using them.

---

## Terms Used

**glTF (GL Transmission Format):** An open Khronos standard for runtime 3D content delivery. The `.glb` variant is a binary-packed single file combining the JSON descriptor and binary buffer.

**GLTFLoader:** Three.js's loader for `.gltf` and `.glb` files. Lives in `three/examples/jsm/loaders/GLTFLoader.js`. Returns a `gltf` object containing `.scene`, `.animations`, `.cameras`, and `.asset`.

**Draco compression (KHR_draco_mesh_compression):** A geometry compression algorithm by Google. Reduces mesh file size 5–10× at the cost of a one-time decode on load. Requires `DRACOLoader` and WASM decoder files.

**Meshopt compression (KHR_meshopt_compression):** An alternative geometry compression algorithm. Faster decode than Draco, slightly lower compression ratio. Requires `MeshoptDecoder`.

**KTX2 / Basis Universal (KHR_texture_basisu):** A GPU-native texture compression format. The KTX2 container holds Basis Universal encoded data that transcodes directly into the GPU's native compressed format (BC7, ASTC, ETC2, etc.) at load time, avoiding the RGBA round-trip. Requires `KTX2Loader` and WASM transcoder files.

**SkinnedMesh:** A `THREE.Mesh` subclass where vertex positions are computed by blending bone transforms in the vertex shader. Has a `.skeleton` property that holds the bone hierarchy.

**Bone:** A `THREE.Object3D` representing a joint in a skeleton. Transformed by the animation system; its matrix is passed to the skinning shader.

**Skeleton:** The collection of `Bone` objects that deform a `SkinnedMesh`, together with their bind-pose (rest-pose) inverse matrices.

**AnimationClip:** A named, self-contained recording of keyframe data. Contains an array of `KeyframeTrack` objects, each describing how one property (e.g., a bone's quaternion) changes over time.

**KeyframeTrack:** A time-series of property values — timestamps and corresponding values — for one animated property.

**AnimationMixer:** The playback engine bound to one root object. Updated via `mixer.update(deltaSeconds)` every frame. Evaluates all active actions and writes results to the scene graph.

**AnimationAction:** A handle representing one `AnimationClip` playing on one `AnimationMixer`. Exposes `play()`, `stop()`, `fadeIn()`, `fadeOut()`, `crossFadeTo()`, `weight`, `timeScale`, and loop configuration.

**Crossfade:** The technique of simultaneously fading one action's weight from 1→0 and another's from 0→1, producing a smooth transition between two animation clips.

**Bind pose (rest pose):** The pose the skeleton is in when the mesh was rigged — the reference pose from which bone transforms are computed.

**Weight (animation action weight):** A 0–1 scalar on an `AnimationAction`. When multiple actions are playing, their contributions to each bone transform are blended proportionally to their weights.

**gltf.scene:** The `THREE.Group` at the root of the loaded model's node hierarchy. Add this to your scene.

**traverse():** A method on `THREE.Object3D` that calls a callback on every node in the subtree, depth-first. The standard way to inspect or modify a loaded hierarchy.

**glTF-Transform:** A CLI and library tool for processing glTF files: compressing, resizing textures, optimizing, and converting. Not part of Three.js; a separate open-source project.

---

## Going Deeper

**On the glTF format itself:** Read the glTF 2.0 specification on the Khronos website. Understanding the JSON structure — especially how nodes, meshes, primitives, accessors, and buffer views relate — makes you a much better debugger when your model loads incorrectly. The gltf-transform documentation is also excellent for understanding what optimizations are possible and why.

**On the animation system:** Three.js's `AnimationMixer` supports additive animations (playing a "breathing" layer on top of a "walking" layer, each on its own `AnimationAction`). It also supports morphTarget animations (shape keys / blend shapes), which animate mesh geometry rather than bones. The same `AnimationMixer` handles both.

**On inverse kinematics:** The animation system delivers keyframe-driven motion. For procedural motion — a hand that reaches toward a target that moves at runtime — you need IK. Three.js does not include an IK solver; common choices are `three-ik` and `CCDIKSolver` (in the Three.js examples).

**On performance with skinned meshes:** Skinned meshes are more expensive than static meshes because skinning runs in the vertex shader on every frame. Instancing static props is easy (L08); instancing skinned characters is harder and requires either GPU instancing with custom skinning or baking animations to texture (vertex animation textures, VAT). L08 covers the instancing foundation.

**Bridge to the next rung — L07 Raycasting and Interaction:** You now have a rich, animated scene populated with real assets. The next problem is making it *interactive* — when the user clicks on a character, how does Three.js know which one was hit? L07 answers that by casting a ray from the camera through the pointer's NDC coordinates and intersecting it against the scene geometry.

---

*Lesson L06 of 10 — Three.js: 3D on the Web*
