# Geometry and Material Basics
> **Opening the hood**: A mesh is typed-array attributes uploaded to the GPU plus a material that decides how they shade.

**Tier:** Novice  ·  **Lesson handle:** Build a custom `BufferGeometry` from raw typed arrays (positions + indices + normals), render it with both an unlit and a lit material, and explain why the unlit one looks flat and the lit one needs normals and a light to show form. Inspect vertex count and attribute layout.

---

## Intuition

In L01 you learned that Three.js needs a Scene, a Camera, and a Renderer. In L02 you learned how objects live in a transform hierarchy and how the render loop drives animation. Both lessons treated a mesh as a black box — something you create with `new THREE.BoxGeometry()` and hand to `new THREE.Mesh()` without thinking about what's inside.

This lesson opens that box.

Think of a mesh like a hand-puppet. The **geometry** is the wire armature under the fabric — it defines the shape in pure numbers: where each corner sits in 3D space, how corners connect into triangles, and which direction each surface faces. The **material** is the fabric itself — it defines what the surface *looks like*: its color, how it reacts to light, whether it's shiny or matte. The **mesh** is the act of pulling the fabric over the armature so they travel together as one object.

Without a material the armature has no appearance. Without an armature the fabric has no shape to wrap around. You always need both, and Three.js always keeps them separate so you can swap either one independently.

The armature analogy goes deeper. Real armatures are made of discrete rods meeting at joints. GPU geometry is made of discrete triangles meeting at **vertices**. Everything you see in a 3D app — a character, a planet, a coffee cup — is an illusion built from flat triangles. The GPU can only draw triangles. Your job as a developer is to describe those triangles in a format the GPU understands, and that format is a flat array of numbers called a **buffer**.

---

## What's actually happening

### The GPU's data model

When you call `renderer.render(scene, camera)`, Three.js issues WebGL draw calls. WebGL is a thin JavaScript binding over OpenGL ES. At its core, a draw call says: "here is an array of vertex data in GPU memory; draw triangles from it."

The GPU has its own memory (VRAM), separate from the JavaScript heap. Before drawing anything, Three.js must **upload** your geometry data from the CPU into VRAM. A `BufferGeometry` is Three.js's representation of that data on the CPU side before (and after) the upload. Once it is on the GPU, the CPU copy is technically redundant — the GPU works from its own copy.

### BufferAttribute: one typed array, one semantic

A `BufferGeometry` holds a dictionary of **attributes**. Each attribute is a `THREE.BufferAttribute` wrapping a typed array (almost always a `Float32Array` for positions/normals/UVs, or a `Uint16Array`/`Uint32Array` for indices). The attribute also carries an **item size** — how many numbers constitute one logical element.

The three attributes every lit mesh needs:

| Attribute name | Item size | What it stores |
|---|---|---|
| `position` | 3 | x, y, z of each vertex |
| `normal` | 3 | nx, ny, nz — the outward-pointing unit vector at each vertex |
| `uv` | 2 | u, v — texture coordinates (0–1 range) |

There is also a special **index** buffer that is not an attribute but a separate list of integers. Each integer references a vertex by its position in the attribute arrays. Three consecutive indices define one triangle.

### Indexed vs. non-indexed geometry

Imagine a quad (two triangles sharing an edge). It has 4 unique corner positions but 6 vertex entries if you list each triangle's vertices in order:

```
Non-indexed (6 entries):
Triangle 0: v0, v1, v2
Triangle 1: v2, v3, v0

Positions array length: 6 × 3 = 18 floats
```

With an index buffer you store each unique position only once and reference it by number:

```
Indexed (4 unique vertices + 6 indices):
Positions: v0, v1, v2, v3          → 4 × 3 = 12 floats
Indices:   [0, 1, 2,  2, 3, 0]    → 6 integers
```

For a quad the savings are modest. For a dense sphere mesh with tens of thousands of triangles, shared vertices can cut memory and GPU fetch cost by 30–50%. More importantly, indexed geometry enables the GPU's **post-transform cache**: if two triangles share vertex index 42, the GPU may reuse the already-transformed result rather than recomputing it.

The tradeoff: every vertex must carry identical attributes at the shared point. If you need a hard crease — where two faces meeting at an edge have *different* normals — you cannot share that vertex. You must duplicate it with different normal values. This is why a cube exported from a DCC tool may have 24 vertices rather than 8: each corner is split into 3 copies, one per face, each with a face-perpendicular normal.

### What a normal actually is

A **vertex normal** is a unit vector (length exactly 1.0) pointing away from the surface at that vertex. It is not derived from the geometry at render time — it is authored data, part of the buffer you upload.

The lighting model inside the fragment shader does this, roughly:

```
diffuse = max(dot(surfaceNormal, lightDirection), 0.0) × lightColor × surfaceColor
```

`dot(N, L)` is highest (1.0) when the surface faces the light head-on, zero when it's perpendicular, and clamped to zero when it faces away. Without normals that dot product is undefined — the shader has no idea which way the surface faces. `MeshBasicMaterial` sidesteps this entirely by ignoring normals and lighting; `MeshStandardMaterial` requires them.

**Smooth shading vs. flat shading** comes down to what normals you store:

- **Smooth normals**: average the face normals of all triangles sharing a vertex. The result is a normal pointing "between" those faces. The shader interpolates it across the triangle, creating the illusion of a curved surface even though the geometry is faceted.
- **Flat normals**: every vertex in a triangle gets the same normal — the geometric face normal of that triangle. At a shared edge two triangles will have different normals, so you cannot share those vertices; you must duplicate them. The result looks faceted because the shading snaps at each edge.

`THREE.BufferGeometry.computeVertexNormals()` calculates smooth normals for you from the position data. Understanding *why* it produces the results it does — including why it sometimes looks wrong at hard creases — is the payoff of this lesson.

### MeshBasicMaterial vs. MeshStandardMaterial

`MeshBasicMaterial` is the simplest possible material. Its fragment shader outputs a flat color (or texture sample) with no lighting calculation whatsoever. It does not need normals, does not respond to lights, and is effectively zero-cost in lighting terms. It looks like a cartoon sticker pasted onto geometry — useful for debug visualization, UI elements, or stylized art, but it gives no sense of volume.

`MeshStandardMaterial` is Three.js's physically-based rendering (PBR) material. It implements a metalness/roughness workflow based on the same math used in film and game production. It *does* need normals. It *does* need lights (or an environment map) to produce anything other than black. When properly set up it produces realistic variation in brightness across a surface — highlights, shadows between creases, and color that shifts with viewing angle on metallic surfaces. The full PBR story is L05; here you use it just enough to see the difference normals make.

### The Mesh binding

`new THREE.Mesh(geometry, material)` creates a scene object that carries references to both. Three.js passes both to the WebGL program at draw time. Crucially:

- The same geometry can be shared by multiple meshes with different materials.
- The same material can be shared by multiple meshes with different geometries.
- Both are mutable after construction — you can swap `mesh.material` at runtime.

This separation is not just conceptual elegance; it maps directly to how GPUs work. Geometry data lives in vertex buffers; material parameters live in uniform variables or textures. They are uploaded through different mechanisms and cached differently.

---

## The workflow (copy this)

1. **Plan your shape on paper.** Draw the vertices and label them 0, 1, 2, … Number each triangle and write its three vertex indices.

2. **Allocate your Float32Arrays.** `positions` needs `numVertices × 3` entries. `normals` needs the same. `uvs` needs `numVertices × 2`. The index array needs `numTriangles × 3` entries (`Uint16Array` is fine for fewer than 65,535 vertices; use `Uint32Array` beyond that).

3. **Fill the arrays.** Populate positions first. Compute or hand-author normals. Fill UVs if you need textures.

4. **Create the BufferGeometry.** Wrap each array in a `THREE.BufferAttribute` with its item size, then set them on the geometry:
   ```js
   geometry.setAttribute('position', new THREE.BufferAttribute(posArr, 3));
   geometry.setAttribute('normal',   new THREE.BufferAttribute(normArr, 3));
   geometry.setAttribute('uv',       new THREE.BufferAttribute(uvArr, 2));
   geometry.setIndex(new THREE.BufferAttribute(idxArr, 1));
   ```

5. **Add a light if you plan to use a lit material.** `MeshStandardMaterial` without a light renders solid black.

6. **Create both materials and two meshes side by side.** Position them so you can compare. Unlit on the left, lit on the right.

7. **Inspect the geometry.** Log `geometry.attributes` and `geometry.index` to the console. Check vertex count with `geometry.attributes.position.count`.

8. **Call `computeVertexNormals()` as an experiment.** On your hand-authored normals shape, call it and watch the lighting change. Understand why.

9. **Toggle wireframe.** Set `material.wireframe = true` on one mesh to see the triangle structure.

---

## Produce the artifact

The deliverable is a complete, self-contained HTML file you can open in a browser. It creates a **diamond shape** (an octahedron-like quad-diamond) from raw typed arrays, renders it twice — once unlit, once lit — and logs geometry internals to the console. Read every comment; the comments are the lesson.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>L03 — Geometry and Material Basics</title>
  <style>
    body { margin: 0; background: #111; }
    canvas { display: block; }
  </style>
</head>
<body>
<script type="importmap">
{
  "imports": {
    "three": "https://cdn.jsdelivr.net/npm/three@0.165.0/build/three.module.js"
  }
}
</script>
<script type="module">
import * as THREE from 'three';

// ─── Scene, Camera, Renderer (from L01) ─────────────────────────────────────
const scene    = new THREE.Scene();
scene.background = new THREE.Color(0x1a1a2e);

const camera   = new THREE.PerspectiveCamera(50, innerWidth / innerHeight, 0.1, 100);
camera.position.set(0, 1.5, 5);
camera.lookAt(0, 0, 0);

const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setPixelRatio(devicePixelRatio);
renderer.setSize(innerWidth, innerHeight);
document.body.appendChild(renderer.domElement);

// ─── Build a custom BufferGeometry ──────────────────────────────────────────
//
// We'll hand-author a simple "diamond" shape: a top point, four middle
// vertices forming a square band, and a bottom point. That's 6 unique
// vertices and 8 triangular faces.
//
// Layout of vertices (indices 0-5):
//
//       0        ← top apex (0, 1, 0)
//      /|\
//     1 2 3 4   ← middle band at y=0, corners of a square
//      \|/
//       5        ← bottom apex (0,-1, 0)
//
// Each middle vertex sits at 45° intervals on a circle of radius 0.8.

const r = 0.8; // radius of middle band

// 6 vertices × 3 components = 18 floats
const positions = new Float32Array([
  // index 0 — top apex
   0,  1,  0,
  // index 1 — front-right middle
   r,  0,  r,
  // index 2 — back-right middle
   r,  0, -r,
  // index 3 — back-left middle
  -r,  0, -r,
  // index 4 — front-left middle
  -r,  0,  r,
  // index 5 — bottom apex
   0, -1,  0,
]);

// 8 triangular faces × 3 vertex indices each = 24 indices
// Wind counter-clockwise when viewed from outside (Three.js default).
const indices = new Uint16Array([
  // top cap — 4 triangles connecting apex (0) to each middle edge
  0, 2, 1,   // top-right face
  0, 3, 2,   // top-back face
  0, 4, 3,   // top-left face
  0, 1, 4,   // top-front face
  // bottom cap — 4 triangles connecting apex (5) to each middle edge
  5, 1, 2,   // bottom-right face
  5, 2, 3,   // bottom-back face
  5, 3, 4,   // bottom-left face
  5, 4, 1,   // bottom-front face
]);

// ─── Normals ─────────────────────────────────────────────────────────────────
//
// For this first pass we'll use THREE's helper to compute smooth vertex normals
// automatically from the position + index data. Then we'll experiment with
// hand-authored flat normals below to see the difference.
//
// We'll compute them after setting position + index on the geometry (see below).

// UVs — we won't apply a texture here but including them is good practice.
// A naive planar mapping: u = (x + r) / (2r), v = (y + 1) / 2
const uvs = new Float32Array([
  // top apex
  0.5, 1.0,
  // middle band
  1.0, 0.5,
  1.0, 0.0,
  0.0, 0.0,
  0.0, 0.5,
  // bottom apex
  0.5, 0.0,
]);

// ─── Assemble the geometry ───────────────────────────────────────────────────
const geometry = new THREE.BufferGeometry();

geometry.setAttribute('position', new THREE.BufferAttribute(positions, 3));
geometry.setAttribute('uv',       new THREE.BufferAttribute(uvs, 2));
geometry.setIndex(new THREE.BufferAttribute(indices, 1));

// Compute smooth vertex normals from position + index data.
// Three.js averages the face normals of all triangles sharing each vertex.
geometry.computeVertexNormals();

// ─── Inspect the geometry ────────────────────────────────────────────────────
console.group('BufferGeometry internals');
console.log('Vertex count:', geometry.attributes.position.count);
console.log('Triangle count:', geometry.index.count / 3);
console.log('Attributes:', Object.keys(geometry.attributes));
console.log('position array length:', geometry.attributes.position.array.length);
console.log('normal array length:', geometry.attributes.normal.array.length);
console.log('index array length:', geometry.index.array.length);

// Print the normal at vertex 0 (the top apex)
const normals = geometry.attributes.normal.array;
console.log(
  'Normal at vertex 0 (top apex):',
  normals[0].toFixed(3),
  normals[1].toFixed(3),
  normals[2].toFixed(3)
);
console.groupEnd();

// ─── Materials ───────────────────────────────────────────────────────────────

// Unlit material: ignores normals and lights entirely.
// The surface will appear as a flat, uniform color regardless of orientation.
const unlitMaterial = new THREE.MeshBasicMaterial({
  color: 0x4fc3f7,
  wireframe: false,  // flip to true to see the triangle structure
});

// Lit material: physically-based, requires normals and at least one light.
// Without a light in the scene this renders as solid black.
const litMaterial = new THREE.MeshStandardMaterial({
  color: 0x4fc3f7,  // same base color — compare the difference a light makes
  roughness: 0.5,
  metalness: 0.1,
});

// ─── Two meshes, same geometry, different material ───────────────────────────
const unlitMesh = new THREE.Mesh(geometry, unlitMaterial);
unlitMesh.position.x = -1.5;  // left side of screen

const litMesh   = new THREE.Mesh(geometry, litMaterial);
litMesh.position.x =  1.5;   // right side of screen

scene.add(unlitMesh, litMesh);

// ─── Lights ──────────────────────────────────────────────────────────────────
//
// The unlit mesh will look identical with or without these.
// The lit mesh needs them — without any light it renders black.

// Ambient light gives a baseline brightness everywhere (no direction).
const ambient = new THREE.AmbientLight(0xffffff, 0.3);
scene.add(ambient);

// Directional light simulates a distant source like the sun.
// Its position defines the *direction* of the incoming rays.
const sun = new THREE.DirectionalLight(0xffffff, 1.5);
sun.position.set(3, 5, 4);
scene.add(sun);

// Optional: a dimmer fill light from the opposite side to soften shadows.
const fill = new THREE.DirectionalLight(0x8080ff, 0.4);
fill.position.set(-3, -2, -4);
scene.add(fill);

// ─── Wireframe helper on the lit mesh ────────────────────────────────────────
//
// Adding a separate wireframe overlay (via a second material with wireframe:true
// and a slightly different color) lets you see both shading and topology at once.
// This is more informative than flipping litMaterial.wireframe because you keep
// the solid shading beneath.
const wireMaterial = new THREE.MeshBasicMaterial({
  color: 0xffffff,
  wireframe: true,
  opacity: 0.15,
  transparent: true,
});
const wireMesh = new THREE.Mesh(geometry, wireMaterial);
wireMesh.position.copy(litMesh.position);
scene.add(wireMesh);

// ─── Experiment: what do flat normals look like? ─────────────────────────────
//
// Uncomment the block below to build a SECOND geometry with the same shape but
// explicit flat normals. Each triangle gets duplicated vertices, each with the
// face's own normal. The result looks faceted — sharp edges between each face.
//
// Compare this to the smooth-normal version above. The geometry is identical;
// only the normal values differ. That difference completely changes how the
// surface appears under lighting.

/*
function buildFlatNormalGeometry() {
  const flatPositions = [];
  const flatNormals   = [];

  // For each triangle in our index list, we emit 3 new vertices (no sharing).
  // All 3 get the same face normal.
  for (let i = 0; i < indices.length; i += 3) {
    const i0 = indices[i], i1 = indices[i+1], i2 = indices[i+2];

    const p0 = new THREE.Vector3(positions[i0*3], positions[i0*3+1], positions[i0*3+2]);
    const p1 = new THREE.Vector3(positions[i1*3], positions[i1*3+1], positions[i1*3+2]);
    const p2 = new THREE.Vector3(positions[i2*3], positions[i2*3+1], positions[i2*3+2]);

    // Face normal: cross product of two edges, then normalize
    const edge1 = p1.clone().sub(p0);
    const edge2 = p2.clone().sub(p0);
    const faceNormal = edge1.cross(edge2).normalize();

    for (const p of [p0, p1, p2]) {
      flatPositions.push(p.x, p.y, p.z);
      flatNormals.push(faceNormal.x, faceNormal.y, faceNormal.z);
    }
  }

  const geo = new THREE.BufferGeometry();
  geo.setAttribute('position', new THREE.BufferAttribute(new Float32Array(flatPositions), 3));
  geo.setAttribute('normal',   new THREE.BufferAttribute(new Float32Array(flatNormals), 3));
  // Note: no index buffer needed — every 3 vertices = one triangle.
  return geo;
}

const flatGeo = buildFlatNormalGeometry();
const flatMesh = new THREE.Mesh(flatGeo, litMaterial.clone());
flatMesh.position.set(0, 0, 0); // center — move unlitMesh and litMesh further apart to make room
scene.add(flatMesh);
*/

// ─── Render loop (from L02) ──────────────────────────────────────────────────
let lastTime = 0;

function animate(time) {
  const delta = (time - lastTime) * 0.001; // seconds
  lastTime = time;

  // Rotate both meshes (and the wireframe overlay) at the same rate
  const speed = 0.4; // radians per second
  unlitMesh.rotation.y += speed * delta;
  unlitMesh.rotation.x += speed * 0.3 * delta;

  litMesh.rotation.y += speed * delta;
  litMesh.rotation.x += speed * 0.3 * delta;

  wireMesh.rotation.copy(litMesh.rotation);

  renderer.render(scene, camera);
  requestAnimationFrame(animate);
}

requestAnimationFrame(animate);

// ─── Resize handler ──────────────────────────────────────────────────────────
window.addEventListener('resize', () => {
  camera.aspect = innerWidth / innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(innerWidth, innerHeight);
});
</script>
</body>
</html>
```

### What you should see

When you open this file in a browser, you will have two diamonds rotating side by side:

- **Left (unlit, MeshBasicMaterial):** A flat, uniform cyan shape. Every pixel on the surface is the same color. As it rotates you can tell it is spinning, but you cannot perceive the curvature or depth — it looks like a sticker. This is because `MeshBasicMaterial` outputs the raw `color` value with no modification from geometry or lights.

- **Right (lit, MeshStandardMaterial):** The same shape with visibly different brightness on each face. Faces pointing toward the sun are bright; faces turning away darken. You can see volume — the shape reads as a 3D object. This difference is entirely the work of the normal vectors and the lighting equation.

The translucent white wireframe overlaid on the right mesh shows the triangle topology — eight triangles, six vertices.

Open the browser console and inspect the logged output:

- `Vertex count: 6` — six unique positions in the buffer.
- `Triangle count: 8` — twenty-four index values divided by three.
- `Attributes: ['position', 'uv', 'normal']` — `computeVertexNormals()` created the normal attribute automatically.
- `position array length: 18` — six vertices times three floats.
- `normal array length: 18` — same size; one normal vector per vertex.
- `index array length: 24` — eight triangles times three indices.

### Experiment 1: flip to wireframe

Change `wireframe: false` to `wireframe: true` on `unlitMaterial`. The left diamond becomes a wire cage. This is the most direct way to see triangle topology — and it works even without a normal or a light, because `MeshBasicMaterial` is just outputting the fragment color on every rasterized pixel regardless.

### Experiment 2: enable flat normals

Uncomment the `buildFlatNormalGeometry()` block. A third diamond appears. Compare its shading to the smooth-normal version. Notice that:

- The edges between faces are sharp — each face has a distinct, uniform brightness.
- The flat-normal version has `8 triangles × 3 vertices = 24` entries in its position array (non-indexed), versus 6 in the indexed smooth version.
- Both look correct for their intended purpose. Which you choose depends on whether the surface is meant to read as smooth or faceted.

### Experiment 3: remove the lights

Comment out the `scene.add(ambient)` and `scene.add(sun)` lines. The `unlitMesh` is completely unchanged — it never needed lights. The `litMesh` goes black. This makes viscerally clear why materials and lights are inseparable concepts: the material's shader has a lighting equation that takes light data as input. No input, no output.

### Experiment 4: examine a built-in primitive

After your custom geometry, add:

```js
const boxGeo  = new THREE.BoxGeometry(1, 1, 1);
console.log('Box vertex count:', boxGeo.attributes.position.count);
```

A box has 6 faces × 4 vertices = 24 vertices (not 8). Those extra 16 are duplicates at the edges, each carrying a different face normal. Three.js's built-in geometries handle this split automatically — but now you understand *why* a box needs more than 8 vertices even though it only has 8 corners.

---

## Pitfalls

### 1. Black lit mesh, no error

**Symptom:** `MeshStandardMaterial` mesh is solid black, no console errors.

**Cause:** No lights in the scene (or lights added after the first render frame, which is fine — but zero lights = zero illumination).

**Fix:** Add at least one `AmbientLight` or `DirectionalLight`. As a quick debug sanity check, temporarily swap to `MeshBasicMaterial` — if that shows color, the geometry is fine and the issue is lighting.

### 2. Wrong winding order — faces appear invisible

**Symptom:** Some faces of your hand-authored geometry seem missing. Rotating the object reveals they are visible from the inside but not the outside.

**Cause:** Three.js (and WebGL) defaults to back-face culling. Triangles whose vertices appear clockwise from the camera's point of view are discarded as "back-facing." If you accidentally wind a triangle the wrong way, it vanishes from the front.

**Fix:** Either correct the vertex order in your index array (counter-clockwise = front-facing by default), or temporarily set `material.side = THREE.DoubleSide` to render both sides. `DoubleSide` costs roughly double the fill-rate for those triangles, so it is a debug tool rather than a permanent solution for most geometry.

### 3. `computeVertexNormals()` called before `setIndex()`

**Symptom:** Normals look wrong — the mesh looks smoothed when it should be faceted, or vice versa.

**Cause:** `computeVertexNormals()` uses the index buffer to determine which faces share each vertex. If called before `setIndex()`, it operates on a non-indexed interpretation of the position array, treating each set of three consecutive positions as a separate triangle with no shared vertices. The resulting normals will be flat per-triangle rather than smoothed.

**Fix:** Always call `setIndex()` and `setAttribute('position', ...)` *before* calling `computeVertexNormals()`.

### 4. Normals not re-computed after modifying positions

**Symptom:** You animate or modify vertex positions (e.g., morphing), but lighting looks wrong — normals no longer match the deformed surface.

**Cause:** Normals are pre-computed data, not derived at draw time. Moving positions does not automatically update normals.

**Fix:** After modifying `geometry.attributes.position.array`, set `geometry.attributes.position.needsUpdate = true`, then call `geometry.computeVertexNormals()` again (which also sets `geometry.attributes.normal.needsUpdate = true` internally). Note that this is a CPU operation every frame — for real-time morphing, consider doing normal computation in a shader.

### 5. Uint16Array overflow

**Symptom:** Geometry looks corrupted or missing faces on dense meshes.

**Cause:** `Uint16Array` can only store values 0–65,535. A geometry with more than 65,535 vertices and a `Uint16Array` index buffer will silently wrap around, producing garbage triangles.

**Fix:** Use `Uint32Array` for index buffers on meshes with more than 65,535 vertices. Three.js will accept either; WebGL requires the `OES_element_index_uint` extension for 32-bit indices, which is universally supported in modern browsers but worth knowing about.

### 6. Forgetting `itemSize` on BufferAttribute

**Symptom:** Geometry renders scrambled or the console throws "attribute 'position' has wrong itemSize."

**Cause:** `new THREE.BufferAttribute(array, itemSize)` — the second argument is mandatory and must match the semantic. Positions are 3, normals are 3, UVs are 2. If you pass the wrong value Three.js will interpret the array incorrectly, treating float groups as different logical records.

**Fix:** Double-check the item size: 3 for any XYZ vector, 2 for UV pairs, 1 for the index buffer.

### 7. Shared geometry mutated unexpectedly

**Symptom:** You change a property on one mesh's geometry and another mesh changes too.

**Cause:** Both meshes share the same `BufferGeometry` instance. Mutations — including `computeVertexNormals()` — modify the underlying typed arrays in place.

**Fix:** If you need independent copies, call `geometry.clone()` before assigning to the second mesh. If sharing is intentional (to save memory), be deliberate about which mutations are safe.

---

## Terms used

**BufferGeometry** — Three.js's GPU-facing geometry container. Holds a dictionary of `BufferAttribute`s and an optional index buffer. Corresponds directly to WebGL vertex buffer objects (VBOs).

**BufferAttribute** — A `Float32Array` (or similar typed array) plus metadata: item size, normalized flag, draw mode. Wraps one semantic channel of vertex data.

**Attribute** — A named data channel associated with each vertex. The three canonical attributes for lit geometry are `position`, `normal`, and `uv`. Custom attributes (e.g., `color`, `tangent`, `skinWeight`) extend this list.

**Index buffer** — An array of integers (typically `Uint16Array` or `Uint32Array`) listing vertex indices in triangle order. Enables indexed geometry, which shares vertices across triangles.

**Indexed geometry** — Geometry where vertices are defined once and referenced by index. More memory-efficient than non-indexed when vertices are shared between triangles.

**Non-indexed geometry** — Geometry with no index buffer. Each group of three entries in the position array defines one triangle with no sharing. Required when adjacent faces need different normal values at their shared edge.

**Vertex normal** — A unit vector (length = 1.0) stored per vertex, encoding which direction the surface "faces" at that point. Used by lighting shaders to compute diffuse and specular contributions.

**Smooth normals** — Normals computed by averaging the face normals of all triangles sharing each vertex. Produces a shading that reads as a curved, continuous surface.

**Flat normals** — Normals equal to the geometric face normal of the triangle, the same for all three vertices of that triangle. Produces faceted, polygonal shading with visible seams at edges.

**Winding order** — The order (clockwise or counter-clockwise) in which a triangle's vertices are listed, as seen from the camera. Three.js and WebGL use counter-clockwise = front-facing by default.

**Back-face culling** — The GPU optimization of discarding triangles whose winding order indicates they face away from the camera. Normally desirable (halves the fragment work for closed meshes); can cause surprises with hand-authored geometry or two-sided surfaces.

**MeshBasicMaterial** — An unlit material. Outputs a flat color or texture sample with no lighting calculation. Does not read normals.

**MeshStandardMaterial** — A physically-based, lit material using a metalness/roughness workflow. Requires vertex normals and at least one scene light (or environment map) to produce meaningful output.

**Wireframe** — A rendering mode that draws only the edges of triangles, not filled faces. Useful for visualizing topology and vertex count.

**computeVertexNormals()** — A `BufferGeometry` method that derives smooth vertex normals from position and index data by averaging face normals. Modifies or creates the `normal` attribute in place.

**Face normal** — The geometric normal of a triangle: the cross product of two of its edge vectors, normalized. Perpendicular to the triangle's plane.

**Post-transform cache** — A GPU optimization that caches the result of vertex shader execution keyed on vertex index. Allows shared indexed vertices to be transformed only once rather than redundantly for each triangle that references them.

---

## Going deeper

You can now hand-author geometry and explain every number in the buffer. The natural next question is: how do surfaces get color, texture, and realistic variation in how they reflect light? That is the domain of lighting types and shadow maps.

**Next up — L04: Lighting and the Shadow Model.** Three.js ships five light types, each simulating a different physical source. More importantly, real-time shadows are not a free byproduct of lighting — they require a separate render pass from the light's point of view, writing a depth map that the main pass consults. L04 teaches you how to configure that pipeline, debug the classic artifacts (shadow acne, peter panning, hard shadow edges), and understand why every shadow-casting light multiplies your render workload.

**If you want to go sideways before proceeding:** explore Three.js's built-in geometry classes (`SphereGeometry`, `TorusKnotGeometry`, `LatheGeometry`) and inspect their attribute layout in the console using the same technique you used here. Notice how `SphereGeometry`'s vertex count scales with its `widthSegments` and `heightSegments` parameters — that is the polygon density tradeoff you will encounter in every real project.
