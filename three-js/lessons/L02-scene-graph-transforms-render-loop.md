# The Scene Graph and the Render Loop
> **From one frozen frame to a living, navigable world**: understand how Three.js organizes objects in space and how to drive animation with time, not frame count.

**Tier:** Beginner  ·  **Lesson handle:** Build a small hierarchy (sun / planet / moon) and animate it with a delta-time `requestAnimationFrame` loop; add OrbitControls to orbit the scene.

---

## Intuition

In L01 you produced a single frozen frame — a snapshot. Nothing moved, nothing responded. The scene was technically correct but inert.

Now think about a mobile hanging over a baby's crib. There is a central arm bolted to the ceiling. Dangling from that arm are shorter arms. From each shorter arm hangs a little painted shape — a star, a moon, a fish. When you spin the central arm, every child arm and every shape spins with it. When you tilt one child arm independently, only its shapes move. The whole thing is a tree: each piece knows its position *relative to its parent*, not relative to the room.

Three.js works exactly this way. The structure is called the **scene graph**, and the root of the tree is your `Scene`. Every object you add to the scene becomes a direct child. Any object you attach to *that* object becomes a grandchild, and so on. Each node stores its own **local transform** — where it sits, how it is rotated, how it is scaled — relative to its parent. When Three.js renders a frame it walks the tree, multiplying transforms from the root downward, so every object ends up positioned correctly in the final world.

The second concept — the **render loop** — is the heartbeat. Instead of drawing one frame and stopping, you ask the browser for a callback on each display refresh and draw again and again. The key discipline is measuring *how much real time has elapsed* since the last frame, and advancing your simulation by that duration. If a cheap GPU renders at 120 fps and an old phone renders at 30 fps, both should see the planet complete the same orbit in the same wall-clock second. That only happens if motion is driven by elapsed time (delta-time), not by frame count.

---

## What's actually happening

### Object3D — the universal node

Every visible and invisible thing in Three.js — meshes, lights, cameras, groups, even the scene itself — inherits from `Object3D`. That class is a **transform node** that carries:

- `position` — a `Vector3` in the parent's local space
- `rotation` — an `Euler` angle triple (order matters: default is `'XYZ'`)
- `quaternion` — the same orientation expressed as a quaternion; Three.js keeps `rotation` and `quaternion` in sync automatically, so prefer whichever is more natural for your calculation
- `scale` — a `Vector3` defaulting to `(1, 1, 1)`
- `matrix` — the 4×4 local transform matrix derived from the above three
- `matrixWorld` — the 4×4 world-space matrix, computed by multiplying `matrix` up through every ancestor to the scene root

You rarely touch `matrix` or `matrixWorld` directly; Three.js recomputes them automatically before each render (the `matrixAutoUpdate` flag controls this). You set `position`, `rotation` (or `quaternion`), and `scale`, and let the library do the matrix math.

### The coordinate system

Three.js uses a **right-handed, Y-up coordinate system**. Point your right hand's fingers along +X, curl them toward +Y, and your thumb points along +Z — toward you out of the screen. This matters when you try to place objects or define light directions: "up" is positive Y, and the camera's default look direction is along negative Z (into the screen).

### Parent–child transforms compose

When Three.js computes `matrixWorld` for a child, it does:

```
child.matrixWorld = parent.matrixWorld × child.matrix
```

That multiplication means the child's local position is *offset from wherever the parent ended up in the world*. If the parent rotates, the child rotates around the parent's origin. This is exactly the mobile: spinning the central arm swings every child shape with it.

### Group — a transform-only container

`Group` is a subclass of `Object3D` with no geometry of its own. Its only job is to be a named container so you can move, rotate, or scale a collection of objects as a unit. You could use a plain `Object3D` for the same purpose; `Group` is just a semantic marker that communicates intent.

### requestAnimationFrame and the animation loop

`requestAnimationFrame(callback)` is a browser API that tells the browser: "call this function just before you paint the next frame." It is display-sync-aware — on a 60 Hz monitor the callback fires ~60 times per second; on a 120 Hz monitor ~120 times. You do not control the rate. Critically, the callback receives a **timestamp** in milliseconds measured from the page load — that timestamp is the raw material for delta-time animation.

The loop pattern is:

```
let previousTime = 0;

function animate(currentTime) {
  requestAnimationFrame(animate);          // schedule the next call
  const delta = (currentTime - previousTime) / 1000; // seconds
  previousTime = currentTime;

  // advance simulation by `delta` seconds
  renderer.render(scene, camera);
}

requestAnimationFrame(animate);
```

On the first call `previousTime` is 0 and `currentTime` might be something like 12 ms; `delta` ≈ 0.012 s. On subsequent calls the delta is typically between 0.008 and 0.020 s depending on the display. By multiplying all movement by `delta`, you guarantee frame-rate independence.

One practical safety measure: clamp `delta` to something like 0.1 s. If the tab goes into the background and comes back, `delta` could be several seconds, causing objects to teleport.

### OrbitControls

`OrbitControls` is not in the core Three.js bundle — it lives in the `examples/jsm/controls/` directory (or, in npm usage, imported from `three/addons/controls/OrbitControls.js`). It attaches mouse and touch listeners to the renderer's DOM element and modifies the camera's position and `lookAt` target each frame. You must call `controls.update()` inside your animation loop for damping and auto-rotation to work correctly. Without that call the camera will still orbit but inertia-based damping will not apply.

---

## The workflow (copy this)

1. **Re-use your L01 setup.** You already have a scene, camera, renderer, and a `renderer.setPixelRatio` / `renderer.setSize` call. Keep all of that.

2. **Design your hierarchy on paper first.** Decide what is a parent of what. For a solar system: scene → sunPivot → sun mesh; sunPivot → planetPivot (at sun's radius) → planet mesh; planetPivot → moonPivot (at planet's radius) → moon mesh.

```mermaid
flowchart TD
    Scene --> SunPivot["sunPivot"]
    SunPivot --> SunMesh["sun mesh"]
    SunPivot --> PlanetPivot["planetPivot<br/>at sun's radius"]
    PlanetPivot --> PlanetMesh["planet mesh"]
    PlanetPivot --> MoonPivot["moonPivot<br/>at planet's radius"]
    MoonPivot --> MoonMesh["moon mesh"]
```
*The parent-child plan sketched before writing any code — rotating a pivot sweeps every descendant with it.*

3. **Create pivot Groups.** A pivot is a `Group` placed at the center of rotation. You attach the orbiting object at an offset from the pivot center, then rotate the pivot itself. The pivot's position stays fixed in its parent's space; rotating the pivot sweeps the child in a circle.

4. **Build meshes, attach them to pivots, attach pivots to their parents.**

5. **Replace your one-shot `renderer.render` call with an `animate` function** that captures `previousTime`, computes `delta`, increments rotation angles by `delta * speed`, then calls `renderer.render`.

6. **Import and instantiate `OrbitControls`**, passing the camera and `renderer.domElement`. Call `controls.update()` inside `animate`. Optionally enable `controls.enableDamping = true` for a smoother feel.

7. **Add a resize handler** so the camera aspect ratio and renderer size stay correct when the window resizes. This is the same fix from L01 but now lives outside the loop:

   ```js
   window.addEventListener('resize', () => {
     camera.aspect = window.innerWidth / window.innerHeight;
     camera.updateProjectionMatrix();
     renderer.setSize(window.innerWidth, window.innerHeight);
   });
   ```

8. **Test frame-rate independence** by opening the browser's performance throttle (DevTools → Performance → CPU throttle) and confirming the animation speed does not change.

---

## Produce the artifact

Below is a complete, self-contained example you can drop into an HTML file alongside Three.js loaded from a CDN import-map. Read every comment; each one corresponds to a concept above.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>L02 — Scene Graph & Render Loop</title>
  <style>
    body { margin: 0; overflow: hidden; background: #000; }
    canvas { display: block; }
  </style>
  <!-- Import map so bare specifiers like "three" and "three/addons/..." resolve -->
  <script type="importmap">
  {
    "imports": {
      "three": "https://unpkg.com/three/build/three.module.js",
      "three/addons/": "https://unpkg.com/three/examples/jsm/"
    }
  }
  </script>
</head>
<body>
<script type="module">
import * as THREE from 'three';
import { OrbitControls } from 'three/addons/controls/OrbitControls.js';

// ─── SCENE, CAMERA, RENDERER (from L01) ────────────────────────────────────

const scene = new THREE.Scene();
scene.background = new THREE.Color(0x0a0a1a);   // deep space blue-black

const camera = new THREE.PerspectiveCamera(
  50,                                            // field of view (degrees)
  window.innerWidth / window.innerHeight,        // aspect ratio
  0.1,                                           // near clip
  500                                            // far clip
);
camera.position.set(0, 20, 50);                  // above and back so we see the plane
camera.lookAt(0, 0, 0);

const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setPixelRatio(window.devicePixelRatio);
renderer.setSize(window.innerWidth, window.innerHeight);
document.body.appendChild(renderer.domElement);

// ─── LIGHTS ────────────────────────────────────────────────────────────────
// We need at least ambient light so MeshLambertMaterial is visible.
// A point light at the sun position adds a nice warm glow falloff.
// (Lighting gets a full treatment in L04.)

const ambient = new THREE.AmbientLight(0xffffff, 0.2);
scene.add(ambient);

const sunLight = new THREE.PointLight(0xffdd88, 2, 200);
// sunLight lives at the origin (where the sun is) — default position (0,0,0)
scene.add(sunLight);

// ─── MATERIALS ─────────────────────────────────────────────────────────────

const sunMat    = new THREE.MeshBasicMaterial({ color: 0xffcc00 }); // emissive, unlit
const planetMat = new THREE.MeshLambertMaterial({ color: 0x3399ff });
const moonMat   = new THREE.MeshLambertMaterial({ color: 0xaaaaaa });

// ─── GEOMETRIES ────────────────────────────────────────────────────────────

const sunGeo    = new THREE.SphereGeometry(3, 32, 32);
const planetGeo = new THREE.SphereGeometry(1, 24, 24);
const moonGeo   = new THREE.SphereGeometry(0.35, 16, 16);

// ─── THE HIERARCHY ─────────────────────────────────────────────────────────
//
// scene
//  └─ sunPivot (Group, stays at origin, rotates to spin the sun on its axis)
//      └─ sunMesh  (at offset 0 — sits at the pivot center)
//      └─ planetPivot (Group, offset 0 in sunPivot's space — orbits the sun
//                      by rotating the sunPivot? No: we need an independent
//                      orbit speed. So we give planetPivot its own parent.)
//
// Better design: keep each body's axial spin and its orbit as separate pivots.
//
// scene
//  ├─ sunMesh          (no orbit; just axial spin — rotated directly)
//  ├─ planetOrbitPivot (Group at origin; rotating this moves planet in a circle)
//  │    └─ planetMesh  (positioned at orbital radius along X)
//  │    └─ moonOrbitPivot (Group at planet's position; rotating this moves moon)
//  │         └─ moonMesh  (positioned at moon's orbital radius along X)
//
// This is the cleanest model: each pivot's rotation is independent.

// Sun — just a mesh, no orbit pivot needed
const sunMesh = new THREE.Mesh(sunGeo, sunMat);
scene.add(sunMesh);

// Planet orbit pivot — at scene origin; child positions are in its local space
const planetOrbitPivot = new THREE.Group();
scene.add(planetOrbitPivot);

const planetMesh = new THREE.Mesh(planetGeo, planetMat);
planetMesh.position.x = 14;                      // orbital radius
planetOrbitPivot.add(planetMesh);

// Moon orbit pivot — must move WITH the planet, so parent it to planetMesh
const moonOrbitPivot = new THREE.Group();
// moonOrbitPivot sits at (0,0,0) in planetMesh's local space, i.e. at the planet center
planetMesh.add(moonOrbitPivot);

const moonMesh = new THREE.Mesh(moonGeo, moonMat);
moonMesh.position.x = 3;                         // moon orbital radius (in planet-local space)
moonOrbitPivot.add(moonMesh);

// ─── ORBIT CONTROLS ────────────────────────────────────────────────────────

const controls = new OrbitControls(camera, renderer.domElement);
controls.enableDamping = true;        // smooth inertia on release
controls.dampingFactor = 0.08;
controls.minDistance = 10;
controls.maxDistance = 200;

// ─── RESIZE HANDLER ────────────────────────────────────────────────────────

window.addEventListener('resize', () => {
  camera.aspect = window.innerWidth / window.innerHeight;
  camera.updateProjectionMatrix();            // must call after changing aspect
  renderer.setSize(window.innerWidth, window.innerHeight);
});

// ─── ANIMATION LOOP ────────────────────────────────────────────────────────
//
// Rotation speeds are in radians per second.
// Multiplying by delta (seconds since last frame) gives frame-rate independence.

const SUN_SPIN    = 0.2;    // radians/s axial rotation of sun
const PLANET_ORBIT = 0.4;   // radians/s around the sun
const MOON_ORBIT  = 1.8;    // radians/s around the planet

let previousTime = 0;

function animate(currentTime) {
  requestAnimationFrame(animate);

  // Convert ms → s, clamp to avoid time-warp on tab-blur resume
  const rawDelta = (currentTime - previousTime) / 1000;
  const delta = Math.min(rawDelta, 0.1);        // cap at 100 ms
  previousTime = currentTime;

  // Advance rotations
  sunMesh.rotation.y           += SUN_SPIN     * delta;
  planetOrbitPivot.rotation.y  += PLANET_ORBIT * delta;
  moonOrbitPivot.rotation.y    += MOON_ORBIT   * delta;

  // OrbitControls damping requires an update call each frame
  controls.update();

  renderer.render(scene, camera);
}

requestAnimationFrame(animate);
</script>
</body>
</html>
```

### What you should see

A glowing yellow sun at the center. A blue planet orbiting it slowly. A grey moon orbiting the planet much faster. OrbitControls lets you click-drag to rotate the view, scroll to zoom, and right-click-drag to pan. Notice that when the planet is on the far side of the sun, the moon faithfully orbits around that far-away position — because `moonOrbitPivot` is parented to `planetMesh` and inherits its world position.

### Confirm the hierarchy works

Open the browser console and inspect the chain:

```js
// In DevTools console after the page loads:
// (assuming you exposed the objects — add `window.moonMesh = moonMesh;` in your script)
moonMesh.parent;           // → moonOrbitPivot
moonMesh.parent.parent;    // → planetMesh
moonMesh.parent.parent.parent; // → planetOrbitPivot
moonMesh.parent.parent.parent.parent; // → scene
```

Call `moonMesh.getWorldPosition(new THREE.Vector3())` at a couple of moments and you will see the world position changing even though `moonMesh.position` is always `(3, 0, 0)` in its local space.

---

## Pitfalls

### 1. Using frame count instead of delta time

**Mistake:**
```js
let frame = 0;
function animate() {
  requestAnimationFrame(animate);
  frame++;
  planetOrbitPivot.rotation.y = frame * 0.01; // breaks at high frame rates
}
```

**Why it breaks:** On a 120 Hz display `frame` increments twice as fast as on 60 Hz, so the planet orbits twice as fast. On a throttled mobile it orbits slower.

**Fix:** Always multiply by `delta` in seconds, as shown in the artifact.

---

### 2. Forgetting `camera.updateProjectionMatrix()` after changing `aspect`

**Mistake:**
```js
window.addEventListener('resize', () => {
  camera.aspect = window.innerWidth / window.innerHeight;
  // forgot updateProjectionMatrix()
  renderer.setSize(window.innerWidth, window.innerHeight);
});
```

**Why it breaks:** The projection matrix is pre-computed. Changing `camera.aspect` updates the property but not the GPU-side matrix until you explicitly call `updateProjectionMatrix()`. The scene will appear distorted after a resize.

**Fix:** Always call `camera.updateProjectionMatrix()` after changing any camera property (`fov`, `aspect`, `near`, `far`).

---

### 3. Not calling `controls.update()` in the loop

**Mistake:**
```js
const controls = new OrbitControls(camera, renderer.domElement);
controls.enableDamping = true;
// ... and then never calling controls.update() inside animate
```

**Why it breaks:** OrbitControls applies damping and auto-rotation incrementally on each `update()` call. Without it the camera moves only on discrete mouse events and damping never resolves — the camera may drift or feel sticky.

**Fix:** Put `controls.update()` inside `animate` before `renderer.render`.

---

### 4. Parenting to the wrong object

**Mistake:** Adding `moonOrbitPivot` to the scene instead of to `planetMesh`.

```js
scene.add(moonOrbitPivot); // moon now orbits the scene origin, not the planet
```

**Why it breaks:** `moonOrbitPivot` is now a direct child of the scene. Its rotation still works but its position does not track the planet. The moon will orbit the sun's position, independent of where the planet is.

**Fix:** Think about which object the child should "stick to" and parent it there. The rule: if an object must follow another, it must be a descendant of that other.

---

### 5. Mixing `rotation` and `quaternion` without knowing the sync rule

**Mistake:**
```js
mesh.rotation.y = Math.PI / 2;
mesh.quaternion.set(0, 0, 0, 1); // resetting quaternion also resets rotation
```

**Why it breaks:** Three.js keeps `rotation` and `quaternion` in sync: writing to one updates the other. If you write to `rotation` and then write to `quaternion` in the same frame, the second write wins and discards the first.

**Fix:** Pick one representation and stick to it for a given object. For incremental animation (`+= delta * speed`), `rotation` is natural. For blending or constraints, `quaternion` is safer.

---

### 6. Huge or zero delta on first frame

On the very first call to `animate`, `previousTime` is `0` and `currentTime` may be several hundred milliseconds (the time since page load). This produces a large initial delta that can cause objects to snap to a wrong position.

**Fix:** The clamp (`Math.min(rawDelta, 0.1)`) catches this. Alternatively, skip the first frame:

```js
let previousTime = null;
function animate(currentTime) {
  requestAnimationFrame(animate);
  if (previousTime === null) { previousTime = currentTime; return; }
  const delta = (currentTime - previousTime) / 1000;
  previousTime = currentTime;
  // ...
}
```

---

### 7. Scale on a parent unexpectedly scaling children

If you do `planetMesh.scale.set(2, 2, 2)` to make the planet bigger, the moon orbit pivot — which is a *child of* `planetMesh` — will also be scaled. The moon will appear at twice the intended orbital radius.

**Fix:** Keep orbit pivots as siblings, not children, when the parent's scale changes. Or correct the moon's position by dividing by the parent scale. In general, be deliberate about what carries scale and whether children should inherit it.

---

## Terms used

**Scene graph**
The tree of `Object3D` nodes that Three.js maintains. The root is the `Scene`. Every `add()` call makes one node a child of another, and transforms compose from root to leaf at render time.

**Object3D**
The base class for everything in a Three.js scene. Carries `position`, `rotation`, `quaternion`, `scale`, `matrix`, and `matrixWorld`, plus `children` and `parent` links.

**Local transform**
The position, rotation, and scale of an object expressed *relative to its parent's coordinate space*. A child at `position.x = 5` is 5 units along its parent's X axis, wherever that axis ends up in the world.

**World transform / matrixWorld**
The accumulated transform from the scene root down to the object. This is the object's actual position, rotation, and scale in world space. Computed automatically by Three.js before rendering.

**Group**
A subclass of `Object3D` with no geometry. Used as a named container and transform node. Semantically signals "these objects move together."

**Pivot**
An informal term for a `Group` (or `Object3D`) placed at a center of rotation. You put the orbiting object at an offset from the pivot, then rotate the pivot itself to sweep the child in a circle.

**Right-handed coordinate system**
The orientation convention Three.js uses. +X is right, +Y is up, +Z is toward the viewer (out of the screen). A right-handed system means rotating from +X toward +Y uses the right-hand rule to determine the +Z direction.

**requestAnimationFrame (rAF)**
The browser API for scheduling callbacks synchronized to the display refresh. The callback receives a high-resolution timestamp in milliseconds. You re-register on each call to create a continuous loop.

**Delta time (delta)**
The elapsed time in seconds between the current frame and the previous frame. Multiplying all motion by delta makes the simulation frame-rate independent.

**Euler angles**
A representation of orientation as three rotations around sequential axes (e.g., X then Y then Z). The order matters — `'XYZ'` and `'ZYX'` produce different results for the same angle values. Three.js uses Euler for the human-friendly `rotation` property.

**Quaternion**
A four-component number that represents orientation without the ambiguity or gimbal-lock of Euler angles. Three.js keeps `rotation` and `quaternion` in sync on each `Object3D`.

**matrixAutoUpdate**
A flag on `Object3D` (default `true`) that tells Three.js to recompute the local `matrix` from `position`, `rotation`, and `scale` before each render. Set it to `false` and manage `matrix` manually only in performance-critical scenarios.

**OrbitControls**
A helper (not in core Three.js) that maps mouse/touch input to camera movement: left-drag to orbit, scroll to zoom, right-drag to pan. Must be updated each frame with `controls.update()` for damping to work.

**enableDamping / dampingFactor**
OrbitControls options that add inertia — the camera coasts to a stop rather than stopping instantly on mouse release. Requires `controls.update()` every frame.

---

## Going deeper

You now have a living scene: objects orbit, the camera responds to input, and the simulation advances at the same rate regardless of frame rate. The next natural question is: what exactly is a mesh, and how does the GPU know what shape to draw?

**L03 — Geometry and Material Basics** opens the hood on `BufferGeometry`: the typed arrays of vertex positions, normals, and UV coordinates that get uploaded to the GPU, and the material that decides how the GPU shades each fragment. You will hand-author a small custom geometry, which will make every future `BoxGeometry` or `SphereGeometry` feel concrete rather than magical.

Before then, spend time with the orbit controls and the hierarchy:

- Try adding a second planet at a different orbital radius and speed, with its own moon. Notice how little code you add.
- Add a faint `GridHelper` or `AxesHelper` (`new THREE.AxesHelper(10)`) to make the coordinate system visible — the three colored axes are X (red), Y (green), Z (blue).
- Call `moonMesh.getWorldPosition(new THREE.Vector3())` on each frame and `console.log` it for a few seconds. Watch the numbers change as the hierarchy animates. This is the fastest way to internalize the difference between local and world space.

The deeper you understand L02's concepts, the less mysterious everything that follows will be. Every camera, every light, every interactive object, every animation clip — all of it is Object3D nodes, local transforms, and a loop that advances by time.
