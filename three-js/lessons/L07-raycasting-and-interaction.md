# Raycasting and Interaction
> **Touching the scene**: Map 2D pointer input back into 3D space through ray intersection, then keep picking cheap on large scenes.

**Tier:** Advanced  ·  **Lesson handle:** Implement hover-highlight and click-select on objects in a scene by casting a ray from the camera through the pointer's NDC position, resolving the nearest intersection, and reacting to it. Then make picking efficient — restrict the candidate set with layers or bounding volumes rather than raycasting the whole scene every move.

---

## Intuition

Imagine standing in a dark room and shining a laser pointer at the wall. Wherever the laser hits first, that is your selection. Your eye is the camera, the laser leaves from wherever your finger points on a glass panel in front of you (the screen), and the beam travels straight through the room until it strikes something.

That is exactly what Three.js `Raycaster` does. You give it two things: an origin point (derived from the camera position) and a direction (derived from where your mouse is on the canvas). It fires a mathematical ray into the 3D scene and returns every mesh the ray passes through, sorted from nearest to farthest. You read the first entry — the nearest hit — and that is the object under the cursor.

The glass panel analogy is important for one specific reason: pointer coordinates on the DOM are measured in pixels from the top-left corner, but the ray has to be expressed in a coordinate system the camera understands. That coordinate system is called **Normalized Device Coordinates (NDC)**, and converting between them is a two-line arithmetic step that trips up almost every beginner. Once you internalize that step, the rest of the API is straightforward.

The advanced part of this lesson is about cost. Every call to `raycaster.intersectObjects()` is a CPU loop over every mesh in the candidate list, testing the ray against every triangle. For a scene with tens of thousands of triangles, doing that on every `mousemove` event (which can fire 60+ times per second) is a quick path to a janky app. The second half of this lesson shows you how to reason about that cost and bound it with layers and bounding-volume checks.

---

## What's Actually Happening

### The coordinate pipeline, top to bottom

Before the ray is fired, Three.js needs the pointer position in **NDC space** — a coordinate system where the center of the canvas is `(0, 0)`, the top-right corner is `(1, 1)`, and the bottom-left is `(-1, -1)`. Your DOM gives you pixel coordinates measured from the top-left in `event.clientX` / `event.clientY`. The conversion is:

```
ndcX =  (pixelX / canvasWidth)  * 2 - 1
ndcY = -(pixelY / canvasHeight) * 2 + 1   // Y is flipped: DOM grows down, NDC grows up
```

These two numbers are stored in a `THREE.Vector2` and handed to `raycaster.setFromCamera(ndc, camera)`. Internally, Three.js does the following:

1. **Unprojects** the NDC point through the camera's inverse projection matrix to find a point on the near plane in world space.
2. Subtracts the camera's world position from that point to get the ray **direction**.
3. Normalizes the direction to unit length.
4. Stores `ray.origin` (the camera position) and `ray.direction`.

For a `PerspectiveCamera`, rays from different NDC positions fan out from a single origin — that is what perspective projection looks like from the inside. For an `OrthographicCamera`, all rays are parallel; the origin shifts but the direction is constant.

### What `intersectObjects` actually tests

`raycaster.intersectObjects(objects, recursive)` iterates the list and, for each mesh:

1. Performs a **bounding sphere** check first. If the ray misses the sphere, the mesh is skipped entirely — no triangle math.
2. If the sphere is hit, performs a **bounding box** (AABB) check.
3. Only if the box is hit does it proceed to **triangle-level** intersection, testing the ray against every face in the geometry.

The result is an array of `Intersection` objects, each containing:

| Field | What it is |
|---|---|
| `object` | The `Mesh` (or other Object3D) that was hit |
| `distance` | Distance from the ray origin to the hit point |
| `point` | The exact hit point in world space (`THREE.Vector3`) |
| `face` | The `Face` descriptor — indices of the three vertices, plus the face normal |
| `faceIndex` | Index into the geometry's face list |
| `uv` | Interpolated UV coordinate at the hit point (if the geometry has UVs) |
| `instanceId` | For `InstancedMesh`, which instance was hit |

The array is sorted by `distance` ascending, so `intersections[0]` is always the nearest hit.

```js
// intersections[0] after raycaster.intersectObjects(pickableObjects, false)
{
  object: Mesh,                              // the box that was hit
  distance: 6.42,
  point: Vector3 { x: 1.2, y: 0.6, z: 3.1 },
  face: { a: 0, b: 1, c: 2, normal: Vector3 { x: 0, y: 0, z: 1 } },
  faceIndex: 4,
  uv: Vector2 { x: 0.5, y: 0.5 },
}
```

### The event loop and when to cast

`mousemove` fires continuously while the pointer moves — potentially hundreds of times per second on a high-DPI display with a fast mouse. Firing a full scene raycast inside the raw DOM handler is wasteful. The standard pattern is:

1. Store the NDC position in `mousemove`.
2. Re-cast inside `requestAnimationFrame`, once per frame, from the stored position.

This means you never raycast more than once per rendered frame, regardless of how many `mousemove` events fired between frames.

### Hover vs. click

Hover is maintained with a reference to the "currently hovered" object. On each frame:
- If the nearest hit is different from the stored hover target, un-highlight the old one and highlight the new one.
- If there is no hit, clear the hover target.

Click is simpler: listen for `pointerdown` (or `click`), cast once at that instant, and react to the nearest hit.

### Drag

Drag requires tracking a hit point across frames, not just a hit object. The typical approach is:

1. On `pointerdown`, cast and store the intersection `point` and a reference plane (a `THREE.Plane` aligned to the camera or world).
2. On `pointermove`, cast against the plane (not the meshes) to find the new world position.
3. Move the dragged object by the delta between the new and old positions.

Casting against a plane is nearly free because `Plane.intersectRay()` is pure arithmetic — no triangle iteration.

---

## The Workflow (copy this)

**Setup — do once:**

1. Create a `THREE.Raycaster` instance at module scope.
2. Create a `THREE.Vector2` at module scope to hold the current NDC position.
3. Add a `pointermove` listener on the renderer's `domElement`. Inside it, compute NDC and store it — do nothing else.
4. Add a `click` listener on the renderer's `domElement` for click-select.

**Per frame — do inside `requestAnimationFrame`:**

5. Call `raycaster.setFromCamera(pointer, camera)` to rebuild the ray from the stored NDC.
6. Call `raycaster.intersectObjects(pickableObjects, false)` — pass only the objects you actually want to be pickable.
7. Read `intersections[0]` if the array is non-empty.
8. Compare to the currently hovered object. Apply or remove the highlight material accordingly.
9. Render the scene as normal.

**Optimization — apply when needed:**

10. Use `raycaster.layers` to filter which objects participate in raycasting at all — objects on non-matching layers are skipped before any geometry test.
11. Keep a dedicated `pickableObjects` array rather than passing the full scene; skip terrain, skyboxes, particle systems, and anything else that should never be selected.
12. For high-poly meshes, add simplified invisible "proxy" meshes at the same position and assign them to the pick layer; cast against the proxy, highlight the real mesh.
13. Use `raycaster.firstHitOnly = true` (check current docs for availability) to bail after the first hit rather than testing all candidates.

---

## Produce the Artifact

The complete interactive demo below covers hover-highlight, click-select, and a drag example. Read every comment — they are load-bearing.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>L07 — Raycasting and Interaction</title>
  <style>
    body { margin: 0; background: #111; overflow: hidden; }
    canvas { display: block; }
    #info {
      position: absolute; top: 12px; left: 12px;
      color: #eee; font: 14px/1.6 monospace;
      background: rgba(0,0,0,0.5); padding: 8px 12px; border-radius: 4px;
    }
  </style>
</head>
<body>
<div id="info">Hover to highlight · Click to select · Drag selected object</div>
<script type="module">
import * as THREE from 'https://cdn.jsdelivr.net/npm/three@latest/build/three.module.js';

// ─── Scene setup (from L01) ────────────────────────────────────────────────
const scene    = new THREE.Scene();
const camera   = new THREE.PerspectiveCamera(60, innerWidth / innerHeight, 0.1, 100);
camera.position.set(0, 3, 8);
camera.lookAt(0, 0, 0);

const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setSize(innerWidth, innerHeight);
renderer.setPixelRatio(devicePixelRatio);
document.body.appendChild(renderer.domElement);

// ─── Lighting ──────────────────────────────────────────────────────────────
scene.add(new THREE.AmbientLight(0xffffff, 0.4));
const sun = new THREE.DirectionalLight(0xffffff, 1.2);
sun.position.set(5, 8, 4);
scene.add(sun);

// ─── Pickable objects ──────────────────────────────────────────────────────
// We keep a dedicated array instead of using scene.children directly.
// This lets us exclude the floor, lights, helpers, etc. from raycasting.
const pickableObjects = [];

// Materials — we store originals so we can restore them after hover/select.
const MAT_DEFAULT  = new THREE.MeshStandardMaterial({ color: 0x4488ff });
const MAT_HOVER    = new THREE.MeshStandardMaterial({ color: 0x88ccff, emissive: 0x224488 });
const MAT_SELECTED = new THREE.MeshStandardMaterial({ color: 0xff8844, emissive: 0x441100 });

function makeBox(x, y, z) {
  const mesh = new THREE.Mesh(
    new THREE.BoxGeometry(1.2, 1.2, 1.2),
    MAT_DEFAULT.clone()   // each object gets its own material instance so we can change it independently
  );
  mesh.position.set(x, y, z);
  mesh.userData.originalMaterial = mesh.material; // save for restore
  scene.add(mesh);
  pickableObjects.push(mesh);
  return mesh;
}

makeBox(-3, 0.6, 0);
makeBox( 0, 0.6, 0);
makeBox( 3, 0.6, 0);
makeBox(-1.5, 0.6, -2);
makeBox( 1.5, 0.6, -2);

// Floor — NOT added to pickableObjects, so it is never picked.
const floor = new THREE.Mesh(
  new THREE.PlaneGeometry(20, 20),
  new THREE.MeshStandardMaterial({ color: 0x222222 })
);
floor.rotation.x = -Math.PI / 2;
scene.add(floor);

// ─── Raycaster and NDC pointer ─────────────────────────────────────────────
const raycaster = new THREE.Raycaster();
const pointer   = new THREE.Vector2(); // NDC position, updated on pointermove

// ─── Interaction state ─────────────────────────────────────────────────────
let hoveredObject  = null;  // object currently under the cursor
let selectedObject = null;  // object that was clicked
let isDragging     = false;

// For drag: we cast against a horizontal plane at the selected object's Y level.
const dragPlane      = new THREE.Plane();
const dragOffset     = new THREE.Vector3(); // cursor-to-object-center offset in world space
const dragHitPoint   = new THREE.Vector3(); // reused each frame

// ─── DOM event handlers ────────────────────────────────────────────────────
// ONLY store the NDC position here — do NOT raycast inside this handler.
// Raycasting happens once per frame inside the animation loop.
renderer.domElement.addEventListener('pointermove', (e) => {
  const rect = renderer.domElement.getBoundingClientRect();
  pointer.x =  ((e.clientX - rect.left) / rect.width)  * 2 - 1;
  pointer.y = -((e.clientY - rect.top)  / rect.height) * 2 + 1;

  if (isDragging && selectedObject) {
    // During a drag we cast against the plane, not the meshes — essentially free.
    raycaster.setFromCamera(pointer, camera);
    if (raycaster.ray.intersectPlane(dragPlane, dragHitPoint)) {
      selectedObject.position.copy(dragHitPoint).sub(dragOffset);
    }
  }
});

renderer.domElement.addEventListener('pointerdown', (e) => {
  // Cast synchronously on click — once-off, not performance-critical.
  raycaster.setFromCamera(pointer, camera);
  const hits = raycaster.intersectObjects(pickableObjects, false);

  if (hits.length > 0) {
    const hit = hits[0]; // nearest

    // Deselect old selection
    if (selectedObject && selectedObject !== hit.object) {
      selectedObject.material = selectedObject.userData.originalMaterial;
    }

    selectedObject = hit.object;
    selectedObject.material = MAT_SELECTED;

    // Set up the drag plane: horizontal at the object's Y, facing up.
    dragPlane.setFromNormalAndCoplanarPoint(
      new THREE.Vector3(0, 1, 0),
      selectedObject.position
    );

    // Compute the offset from hit point to object center so the object
    // doesn't teleport its center to the cursor on first move.
    raycaster.ray.intersectPlane(dragPlane, dragHitPoint);
    dragOffset.subVectors(dragHitPoint, selectedObject.position);

    isDragging = true;
  } else {
    // Clicked empty space — deselect
    if (selectedObject) {
      selectedObject.material = selectedObject.userData.originalMaterial;
      selectedObject = null;
    }
    isDragging = false;
  }
});

renderer.domElement.addEventListener('pointerup', () => {
  isDragging = false;
});

// Keep canvas and camera in sync with window size.
window.addEventListener('resize', () => {
  camera.aspect = innerWidth / innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(innerWidth, innerHeight);
});

// ─── Animation loop ────────────────────────────────────────────────────────
function animate() {
  requestAnimationFrame(animate);

  // Hover pass — cast once per frame, not once per pointermove event.
  if (!isDragging) {
    raycaster.setFromCamera(pointer, camera);
    const hits = raycaster.intersectObjects(pickableObjects, false);

    const newHover = hits.length > 0 ? hits[0].object : null;

    if (newHover !== hoveredObject) {
      // Un-highlight old hover (unless it is also selected)
      if (hoveredObject && hoveredObject !== selectedObject) {
        hoveredObject.material = hoveredObject.userData.originalMaterial;
      }
      // Highlight new hover (unless it is selected — selected takes priority)
      if (newHover && newHover !== selectedObject) {
        newHover.material = MAT_HOVER;
      }
      hoveredObject = newHover;
    }
  }

  // Gentle rotation so the scene feels alive
  pickableObjects.forEach((obj, i) => {
    if (obj !== selectedObject) {
      obj.rotation.y += 0.005 * (i % 2 === 0 ? 1 : -1);
    }
  });

  renderer.render(scene, camera);
}

animate();
</script>
</body>
</html>
```

Save this as `L07-interaction.html` and open it in a browser (or serve it with `npx serve .`). You should see five blue boxes. Hover any box — it turns light blue. Click it — it turns orange and you can drag it across the floor. Click empty space to deselect.

### What to study in this artifact

- The `pointermove` handler stores coordinates only. The raycast is in `animate()`.
- Each mesh has `userData.originalMaterial` so material restoration is reliable regardless of how many state changes occurred.
- The `pickableObjects` array excludes the floor. The floor is never a candidate, so its geometry is never tested — even though it is much larger than the boxes.
- The drag plane cast (`ray.intersectPlane`) is arithmetic only. No geometry loop.
- Selected state takes priority over hover state in the material logic. The ordering of the if-guards enforces this.

---

## Pitfalls

### 1. Raycasting inside `pointermove` instead of the animation loop

**Symptom:** The app feels slow and stuttery even with few objects. CPU spikes visible in the performance profiler correlating with mouse movement.

**Cause:** `pointermove` can fire much more frequently than `requestAnimationFrame`. If you call `intersectObjects` inside the handler, you may cast dozens of times between rendered frames, computing results that are immediately overwritten.

**Fix:** Store the NDC coordinates in `pointermove`. Cast in `animate()`, once per frame. The fix is two lines.

---

### 2. Forgetting to flip the Y axis when computing NDC

**Symptom:** Hover and click register in the wrong place — the highlight appears on the wrong object, or on an object below the cursor instead of above it.

**Cause:** The DOM measures Y from the top of the element downward. NDC Y grows upward. The signs are opposite.

**Fix:** The Y conversion is `-(pixelY / height) * 2 + 1`, with a leading negative. Double-check this line every time you write it from scratch.

---

### 3. Using `scene.children` as the candidate list

**Symptom:** Raycasting hits lights, cameras, helpers, or the floor unexpectedly. Or the selection is slower than expected because giant geometry is always tested.

**Cause:** `scene.children` includes everything in the scene — `DirectionalLight`, `AmbientLight`, `GridHelper`, terrain meshes, etc. Lights and helpers have no geometry, but terrain and floor meshes do, and they add to the triangle count.

**Fix:** Maintain a dedicated `pickableObjects` array and populate it deliberately. Only push meshes that should actually be selectable. This is arguably more important than any other optimization.

---

### 4. Sharing a material across meshes and mutating it

**Symptom:** Hovering one box changes the color of all boxes. Clicking one box turns all of them orange.

**Cause:** `mesh.material = MAT_DEFAULT` assigns the same material object to every mesh. When you do `hoveredObject.material.color.set(0x88ccff)`, you are mutating the shared object, which affects every mesh that references it.

**Fix:** Either call `MAT_DEFAULT.clone()` when assigning to each mesh (so each has its own instance), or swap between separate material objects (`mesh.material = MAT_HOVER`) rather than mutating `.color` or `.emissive` in place. The demo uses the swap approach because it is cleaner and avoids allocation during the animation loop.

---

### 5. `recursive: true` when you do not need it

**Symptom:** Picking works correctly but is unexpectedly slow on a scene with many grouped objects.

**Cause:** `intersectObjects(objects, true)` traverses the full subtree of every object in the list. If your objects list contains groups that themselves contain hundreds of child meshes, every child is tested.

**Fix:** Pass `false` for the recursive flag whenever your pickable objects are flat meshes without relevant children. Only use `true` when you genuinely need to pick into a glTF model's node hierarchy (such as selecting individual parts of a car model). Even then, be aware of the cost.

---

### 6. The drag offset is missing — the object snaps to the cursor center

**Symptom:** When you start dragging, the object jumps so that its origin is exactly under the cursor, rather than staying where you grabbed it.

**Cause:** You moved the object to the plane intersection point directly, without subtracting the offset between the cursor hit and the object center.

**Fix:** At `pointerdown`, compute `dragOffset = hitPoint - object.position`. On `pointermove`, set `object.position = newHitPoint - dragOffset`. The demo shows this pattern exactly.

---

### 7. Raycasting against a high-poly mesh every frame

**Symptom:** The scene has a 500k-triangle character model. Adding hover to it drops the frame rate significantly even though the character is the only pickable object.

**Cause:** Triangle-level intersection is O(n) in the number of faces. At 500k triangles with a near-miss (the ray hits the bounding sphere but misses the bounding box, or hits the box but misses all faces), Three.js still iterates a large fraction of the triangles.

**Fix (preferred):** Create a low-poly invisible proxy mesh — a box, capsule, or convex hull — that roughly covers the character. Add the proxy to the pickable list instead of the character. When the proxy is hit, highlight the character. The proxy might have a few dozen triangles versus hundreds of thousands.

**Fix (alternative):** Use a `THREE.Box3` or `THREE.Sphere` and manually test `box.intersectsRay(raycaster.ray)` before delegating to `intersectObjects`. This gives you a coarse early-out without authoring a proxy mesh.

---

### 8. NDC computed relative to the window instead of the canvas element

**Symptom:** Picking works perfectly when the canvas fills the entire window, but breaks when the canvas is inset, inside a panel, or does not start at (0, 0) of the page.

**Cause:** Using `e.clientX / window.innerWidth` instead of normalizing relative to the canvas element's bounding rect.

**Fix:** Always call `renderer.domElement.getBoundingClientRect()` and subtract `rect.left` / `rect.top` before dividing by `rect.width` / `rect.height`. This works regardless of where the canvas lives on the page.

---

### 9. Raycaster layer mismatch — objects exist but are never hit

**Symptom:** You added objects to a specific layer with `mesh.layers.set(2)` and set `raycaster.layers.set(2)`, but `intersectObjects` returns an empty array.

**Cause:** By default, every Object3D is on layer 0. Calling `layers.set(n)` replaces the active layer, it does not add to it. If you set the mesh to layer 2 but the camera is still on layer 0, the camera culls the mesh from rendering. Conversely, if the raycaster is set to layer 2 but the mesh is on layer 0, the raycaster ignores it.

**Fix:** Understand that layers is a bitmask. `layers.set(n)` enables only bit n and clears all others. `layers.enable(n)` adds bit n without clearing others. For the raycaster, `raycaster.layers.set(2)` means "only test objects on layer 2." Make sure the mesh uses the matching bit. The camera's layer mask controls rendering visibility separately from raycasting — they are independent bitmasks.

---

## Terms Used

**NDC (Normalized Device Coordinates)**
A coordinate system where the visible canvas maps to the range `[-1, 1]` on both X and Y. Center is `(0, 0)`. Used as the universal intermediate step between pixel space and the 3D world.

**Raycaster**
A Three.js utility that constructs a mathematical ray from a camera and an NDC position, then tests that ray for intersection against a list of 3D objects. Lives in `THREE.Raycaster`.

**Ray**
A mathematical construct: an origin point plus a normalized direction vector. Extends infinitely in the direction from the origin. The ray underlying a `Raycaster` is accessible as `raycaster.ray`.

**Intersection**
An object returned by `intersectObjects`. Contains `object`, `distance`, `point`, `face`, `faceIndex`, `uv`, and (for instanced meshes) `instanceId`. The array is sorted by distance ascending.

**Bounding Sphere / Bounding Box (AABB)**
Coarse volumes that enclose a mesh. Raycasting tests these first as cheap early-outs before iterating triangles. `Raycaster` uses them automatically; you can test them manually via `Sphere.intersectsRay` or `Box3.intersectsRay` for custom pipelines.

**Picking**
The act of selecting or identifying a 3D object through user input — typically a pointer event. "Object picking" and "raycasting" are often used interchangeably in the Three.js community.

**Proxy Mesh**
A simplified, typically invisible mesh placed at the same location as a complex mesh. Raycasting is performed against the proxy; the result is used to highlight or interact with the real mesh. Dramatically reduces per-frame pick cost on high-poly assets.

**Drag Plane**
A `THREE.Plane` defined at runtime to support drag operations. The pointer is cast against the plane (cheap arithmetic) each frame during a drag, rather than against scene geometry (expensive triangle test).

**Layer (Object3D.layers)**
A bitmask (0–31) controlling which cameras render an object and which raycasters test it. Setting `raycaster.layers` to match specific bits restricts picking to only the objects on those layers, providing a coarse but essentially free filter before any geometry test.

**`firstHitOnly`**
A property on `Raycaster` (check current docs for availability and exact behavior) that tells the raycaster to stop testing after the first hit rather than collecting all intersections. Saves triangle-test work when you only ever care about the nearest result.

**`userData`**
A plain object on every `Object3D`, reserved for application-level data. Nothing in Three.js reads or writes `userData` by default. Used here to store each mesh's original material reference so it can be restored after hover/select.

---

## Going Deeper

**From here, where to look:**

- **OrbitControls + raycasting:** Three.js's `OrbitControls` and custom pointer handlers compete for the same events. Study how to conditionally suppress OrbitControls when a drag is in progress (`controls.enabled = false` during drag, re-enable on `pointerup`).

- **`DragControls`:** Three.js examples include `DragControls`, a higher-level utility that handles the drag-plane logic for you. Read its source after building your own drag — you will understand every line.

- **Instanced picking:** `InstancedMesh` hit testing returns `intersection.instanceId`. Study how to read and write the per-instance color or transform matrix for hover/select on instanced geometry — it is a different pattern from per-mesh material swapping.

- **BVH acceleration:** The `three-mesh-bvh` library (community) replaces Three.js's default triangle iteration with a Bounding Volume Hierarchy. For large meshes or many pickable objects, it can make raycasting orders of magnitude faster. Well worth understanding conceptually.

- **Touch and pointer events:** The demo uses `pointermove` / `pointerdown`, which unify mouse and touch. Test on a touch device — the NDC calculation is identical but multi-touch introduces new state-management challenges.

**Bridge to L08:** You now know how to measure and react to what's in the scene interactively. The next rung asks: what happens when the scene itself gets large? L08 — **Performance: Draw Calls, Instancing, Culling, LOD** — teaches you to measure where the GPU/CPU budget is actually going using `renderer.info`, and to apply instancing, frustum culling, and level-of-detail strategies to hit a frame budget. Raycasting cost (covered here) is one line item in that budget; the next lesson gives you the full accounting system.
