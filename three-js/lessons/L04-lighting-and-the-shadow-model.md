# L04 — Lighting and the Shadow Model
> **Light is free; shadows cost a render pass**: every shadow-casting light re-renders the entire scene from its own point of view, so understand what you're buying before you turn shadows on.

**Tier:** Novice  ·  **Lesson handle:** Light a scene with a directional light plus fill, enable shadow maps, and tune the shadow camera frustum and bias until shadows are crisp without acne or peter-panning. Explain the cost of each shadow-casting light and why the shadow camera must tightly bound the scene.

---

## Intuition

Stand outside on a sunny day. The sun is so far away that every ray of light hitting you is traveling in almost exactly the same direction — parallel, wall-to-wall. That is a **directional light**: it has a direction but no position in the ordinary sense, and it lights everything in the scene equally regardless of distance. Your shadow on the pavement is sharp and consistent because the light source is effectively infinite.

Now hold a flashlight. The light radiates outward from a point, dimming with distance. That is a **point light**. Angle the flashlight so it only illuminates a cone in front of you — now it is a **spot light**. Finally, walk into a room painted white: even without a direct light source, diffuse bounced light fills the room from all directions. Three.js cannot compute that bounce cheaply in real time, so it fakes it with an **ambient light** or a **hemisphere light** — a constant (or sky/ground gradient) term added to every surface regardless of angle.

Shadows are where the illusion gets expensive. Your eye knows a shadow exists because light physically cannot reach a surface occluded by another object. The GPU has no such physical knowledge. Three.js fakes it with a **shadow map**: before drawing the scene you see on screen, it renders the entire scene one more time from the light's point of view, recording depth values (how far each visible fragment is from the light) into a texture. When the main render happens, every fragment checks: "is the distance from me to the light greater than what the shadow map says the light could see at this angle?" If yes, the fragment is in shadow.

That one extra render-from-the-light-perspective is the core cost. Two shadow-casting lights means two extra render passes. Ten lights means ten extra passes before your real frame even begins.

---

## What's actually happening

### The lighting equation

Three.js uses a per-fragment Phong/Blinn-Phong or PBR (physically-based) lighting model depending on the material. Each **direct light** contributes to the final color by evaluating:

```
contribution = light_color × light_intensity × dot(N, L) × material_response
```

where `N` is the surface normal and `L` is the direction toward the light. Surfaces facing away from the light (dot product ≤ 0) receive zero contribution from that light. The **ambient** term bypasses this math and simply adds a constant color to everything — it represents indirect light that has bounced so many times it arrives from all directions at roughly equal intensity.

### Light types and their shadow cameras

| Light | Shadow camera type | Position matters? | Attenuation? |
|---|---|---|---|
| `AmbientLight` | no shadows | no | no |
| `HemisphereLight` | no shadows | no | no |
| `DirectionalLight` | `OrthographicCamera` | direction only | no |
| `PointLight` | six-face `CubeCamera` | yes | yes (distance/decay) |
| `SpotLight` | `PerspectiveCamera` | yes | yes |
| `RectAreaLight` | no built-in shadows | yes | yes |

`DirectionalLight` uses an **orthographic** shadow camera because its rays are parallel — the frustum is a box, not a pyramid. `SpotLight` uses a perspective frustum matching its cone angle. `PointLight` must look in all six directions (a cube map), which means **six** depth render passes instead of one — it is the most expensive shadow-casting light by a wide margin.

### The shadow map pipeline in detail

1. **Depth pre-pass from the light**: Three.js temporarily sets the renderer's camera to the light's shadow camera, renders all objects with `castShadow = true` using a simple depth material, and writes the resulting depth values into `light.shadow.map` (a `WebGLRenderTarget` containing a depth texture).
2. **Main render pass**: The fragment shader for each lit material samples the shadow map. It converts the current fragment's world position into the light's clip space, reads the stored depth at that UV coordinate, and compares. If the fragment is farther from the light than the stored depth (plus a small bias), it is shadowed.
3. **PCF filtering** (Percentage-Closer Filtering): By default Three.js samples the shadow map multiple times at neighboring texels and averages the binary shadow test, producing soft shadow edges without a full penumbra calculation. The renderer's `shadowMap.type` property controls this (`PCFSoftShadowMap` is the quality-friendly default; `BasicShadowMap` is hard-edged; `VSMShadowMap` is variance-based).

```mermaid
sequenceDiagram
    participant CPU as Renderer
    participant SC as Shadow Camera
    participant SM as Shadow Map depth texture
    participant Frag as Fragment Shader

    CPU->>SC: set camera to light's point of view
    SC->>SM: render castShadow meshes, write depth
    CPU->>Frag: begin main render pass
    Frag->>SM: sample depth at this fragment's light-space UV
    SM-->>Frag: return stored depth value
    Frag->>Frag: compare fragment depth vs stored depth plus bias
```
*Two render passes per shadow-casting light: one to record depth from the light, one to compare against it.*

### Shadow camera frustum and why it must be tight

The shadow camera does not see the whole world — it only sees what fits inside its frustum. For a `DirectionalLight`:

```js
light.shadow.camera.left   = -10;
light.shadow.camera.right  =  10;
light.shadow.camera.top    =  10;
light.shadow.camera.bottom = -10;
light.shadow.camera.near   =  0.1;
light.shadow.camera.far    =  50;
```

This frustum maps onto the shadow map texture. If the frustum is enormous (say, left/right = ±500) but your scene only occupies a 10-unit cube at the center, you are wasting most of the shadow map's texels on empty space. Each texel now represents a large region of the world, and shadows will appear blocky — the classic "low-resolution shadow" artifact.

The fix is to **tightly bound the frustum to the scene**. Measure your scene's extent and set the frustum just large enough to contain every shadow-casting object. The tighter the frustum, the more texels per world unit, the crisper the shadow.

### Shadow map resolution

`light.shadow.mapSize.width` and `light.shadow.mapSize.height` control the pixel dimensions of the depth texture (must be powers of two — verify current Three.js docs for exact caps). Doubling the resolution quadruples the texture memory and increases the depth-pass fill cost. A tight frustum is almost always a better first investment than a higher resolution, because it improves quality without touching memory or fill rate.

### Shadow acne and the bias fix

**Shadow acne** (also called "self-shadowing") appears as dark bands or stippling on surfaces that should be lit. It happens because of floating-point precision: a fragment's depth from the light, when sampled from the shadow map, is slightly different from the depth stored during the shadow pass. The surface sees itself as "behind" its own depth value and incorrectly considers itself shadowed.

The fix is `light.shadow.bias` — a small offset subtracted from the stored depth before comparison, effectively pushing the shadow slightly away from surfaces. A typical starting value is `-0.001` to `-0.005` for a directional light. Too large and you get the opposite problem.

### Peter-panning

**Peter-panning** is the artifact where shadows detach from their casters — the shadow of a box floats visibly above the floor as if the object is hovering. This is the over-correction: the bias is too large, pushing the shadow so far back that it separates from the contact point. The fix is to reduce the bias. Tune it as the minimum value that eliminates acne without producing peter-panning. This is a manual iterative process; there is no universal correct value.

`light.shadow.normalBias` is a complementary control that offsets the comparison along the surface normal rather than along the light direction — it is more geometrically principled and sometimes lets you use a smaller `bias` value.

### Why global illumination is not free

Real light bounces off every surface and illuminates every other surface. In a physically correct renderer this is called **global illumination** (GI). Three.js cannot compute GI in real time — the per-pixel lighting model only accounts for direct light reaching a surface from each light source. The consequence:

- The underside of objects is completely black unless you add fill lights or an ambient term.
- Color bleeding (a red wall casting red light onto a white ceiling) does not happen automatically.
- Soft area shadows from large light sources require workarounds.

The standard Three.js workarounds are: ambient/hemisphere light for the flat fill, `RectAreaLight` for soft area lighting (no shadows), and pre-baked lightmaps or environment maps (L05) for the illusion of bounced light.

---

## The workflow (copy this)

Follow these steps in order. Each step has a verification checkpoint before you move on.

**1. Set up the renderer for shadows**

```js
renderer.shadowMap.enabled = true;
renderer.shadowMap.type = THREE.PCFSoftShadowMap; // softer edges, moderate cost
```

Do this once, before the render loop. Verify: no console errors.

**2. Add a directional light and position it**

```js
const sun = new THREE.DirectionalLight(0xffffff, 1.5);
sun.position.set(5, 10, 7.5);   // arbitrary; direction = position - target
scene.add(sun);
scene.add(sun.target);           // sun.target defaults to (0,0,0); add it so updates propagate
```

Verify: your scene is visibly lit from one direction.

**3. Add a fill light (no shadows)**

A fill light is typically an ambient or hemisphere light at low intensity that prevents the shadow side from going pure black.

```js
const sky = new THREE.HemisphereLight(0x88bbff, 0x664422, 0.4);
scene.add(sky);
```

Sky color (top/lit direction) and ground color (bottom/unlit direction) let you tint the ambient gradient to match your environment — blue sky above, warm earth below. Verify: shadowed surfaces have a non-black color.

**4. Enable shadow casting and receiving**

```js
// The object that blocks light:
mesh.castShadow = true;

// The object that displays the shadow:
floor.receiveShadow = true;

// The light itself:
sun.castShadow = true;
```

All three flags must be set. Verify: a shadow appears on the floor beneath the mesh.

**5. Tune the shadow camera frustum**

```js
sun.shadow.camera.left   = -8;
sun.shadow.camera.right  =  8;
sun.shadow.camera.top    =  8;
sun.shadow.camera.bottom = -8;
sun.shadow.camera.near   =  1;
sun.shadow.camera.far    =  30;
sun.shadow.camera.updateProjectionMatrix(); // required after manual changes
```

Add a `CameraHelper` to visualize it while debugging:

```js
import { CameraHelper } from 'three';
const helper = new CameraHelper(sun.shadow.camera);
scene.add(helper);
// remove it once tuned
```

Verify: the shadow camera frustum tightly wraps your scene. The helper box should not be much larger than the area where shadow-casters live.

**6. Set shadow map resolution**

```js
sun.shadow.mapSize.width  = 2048;
sun.shadow.mapSize.height = 2048;
```

Start at 1024×1024 for development. Increase only if you still see blocky shadows after tightening the frustum. Verify: shadow edges are smooth or acceptably sharp.

**7. Tune bias to eliminate acne and peter-panning**

```js
sun.shadow.bias = -0.002;       // start here; adjust in small steps
sun.shadow.normalBias = 0.02;   // often helps reduce acne on sloped surfaces
```

Test with both a flat floor (easy) and sloped geometry (harder). Verify: no stippling on lit surfaces; shadow makes contact with the caster's base.

**8. Confirm cost with renderer.info**

```js
console.log(renderer.info.render); // { calls, triangles, points, lines }
```

Each shadow-casting light adds render calls. Check the number before and after enabling `castShadow` on the light to see the impact. Verify: you understand what the extra passes cost.

---

## Produce the artifact

Below is a complete, runnable scene that demonstrates all the concepts above. Drop this into an HTML file with a `<script type="module">` tag, or into a Vite/webpack project.

```js
import * as THREE from 'three';
import { OrbitControls } from 'three/addons/controls/OrbitControls.js';
import { CameraHelper } from 'three';

// --- Renderer ---
const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setPixelRatio(window.devicePixelRatio);
renderer.setSize(window.innerWidth, window.innerHeight);
renderer.shadowMap.enabled = true;
renderer.shadowMap.type = THREE.PCFSoftShadowMap;
document.body.appendChild(renderer.domElement);

// --- Scene and Camera ---
const scene = new THREE.Scene();
scene.background = new THREE.Color(0x1a1a2e);

const camera = new THREE.PerspectiveCamera(60, window.innerWidth / window.innerHeight, 0.1, 200);
camera.position.set(0, 8, 16);

const controls = new OrbitControls(camera, renderer.domElement);
controls.target.set(0, 1, 0);
controls.update();

// --- Lights ---
// 1. Key light: directional (sun)
const sun = new THREE.DirectionalLight(0xfffbe6, 2.0);
sun.position.set(6, 12, 8);
sun.castShadow = true;

// Tight frustum — scene fits in a ~10-unit cube centered near origin
sun.shadow.camera.left   = -10;
sun.shadow.camera.right  =  10;
sun.shadow.camera.top    =  10;
sun.shadow.camera.bottom = -10;
sun.shadow.camera.near   =  1;
sun.shadow.camera.far    =  40;
sun.shadow.camera.updateProjectionMatrix();

// Resolution — 2048 is good quality for a tight frustum
sun.shadow.mapSize.width  = 2048;
sun.shadow.mapSize.height = 2048;

// Bias — prevents acne without peter-panning on this geometry
sun.shadow.bias       = -0.002;
sun.shadow.normalBias =  0.02;

scene.add(sun);
scene.add(sun.target); // target stays at (0,0,0)

// 2. Fill light: hemisphere (no shadows — cheap ambient gradient)
const hemi = new THREE.HemisphereLight(0x88aaff, 0x553322, 0.6);
scene.add(hemi);

// Debug helper — comment out when satisfied
const shadowHelper = new CameraHelper(sun.shadow.camera);
scene.add(shadowHelper);

// --- Geometry ---
// Floor
const floor = new THREE.Mesh(
  new THREE.PlaneGeometry(20, 20),
  new THREE.MeshStandardMaterial({ color: 0x334455, roughness: 0.9 })
);
floor.rotation.x = -Math.PI / 2;
floor.receiveShadow = true;
scene.add(floor);

// Box (shadow caster)
const box = new THREE.Mesh(
  new THREE.BoxGeometry(2, 2, 2),
  new THREE.MeshStandardMaterial({ color: 0xe05555, roughness: 0.4 })
);
box.position.set(-2, 1, 0);
box.castShadow = true;
box.receiveShadow = true; // receives shadows from the sphere
scene.add(box);

// Sphere (shadow caster)
const sphere = new THREE.Mesh(
  new THREE.SphereGeometry(1.2, 32, 32),
  new THREE.MeshStandardMaterial({ color: 0x55aaee, metalness: 0.1, roughness: 0.3 })
);
sphere.position.set(2.5, 1.2, 0);
sphere.castShadow = true;
sphere.receiveShadow = true;
scene.add(sphere);

// Tall pillar — a good acne test because it has near-vertical faces
const pillar = new THREE.Mesh(
  new THREE.CylinderGeometry(0.4, 0.4, 5, 24),
  new THREE.MeshStandardMaterial({ color: 0xccaa66, roughness: 0.7 })
);
pillar.position.set(0, 2.5, -3);
pillar.castShadow = true;
pillar.receiveShadow = true;
scene.add(pillar);

// --- Resize handler ---
window.addEventListener('resize', () => {
  camera.aspect = window.innerWidth / window.innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(window.innerWidth, window.innerHeight);
});

// --- Render loop ---
const clock = new THREE.Clock();

function animate() {
  requestAnimationFrame(animate);
  const t = clock.getElapsedTime();

  // Slowly orbit the shadow-casting light so you can watch shadows shift
  sun.position.set(
    Math.sin(t * 0.3) * 12,
    12,
    Math.cos(t * 0.3) * 10
  );

  // Log render cost every 120 frames (roughly every 2 s at 60 fps)
  if (Math.floor(t * 60) % 120 === 0) {
    console.log('render calls:', renderer.info.render.calls);
  }

  controls.update();
  renderer.render(scene, camera);
}

animate();
```

### What to observe and tweak

- Comment out `sun.castShadow = true` and watch the call count drop — you can see the removed depth pass.
- Deliberately inflate the shadow camera frustum to ±50 and see shadow quality degrade without touching `mapSize`.
- Set `sun.shadow.bias = 0` and look for acne on the pillar's vertical face and the floor near the box.
- Set `sun.shadow.bias = -0.05` and watch the box shadow detach (peter-panning).
- Change `renderer.shadowMap.type` to `THREE.BasicShadowMap` to see hard shadow edges; compare with `PCFSoftShadowMap`.
- Add a second `DirectionalLight` with `castShadow = true` and watch `renderer.info.render.calls` jump by the same amount it jumped the first time — confirming the linear cost.

---

## Pitfalls

### 1. Forgetting `scene.add(sun.target)`

**Symptom:** Moving the light's target programmatically has no effect; the shadow direction does not change.

**Why:** `sun.target` is a plain `Object3D`. Three.js only updates its world matrix if it is in the scene graph. Without `scene.add(sun.target)`, the target stays at the origin with a stale matrix.

**Fix:** Always `scene.add(sun.target)` after creating a `DirectionalLight`.

### 2. Shadow camera frustum left at defaults

**Symptom:** Shadows are blocky even at 2048×2048. Increasing resolution helps only a little.

**Why:** The default directional light shadow camera frustum is often quite large. A large frustum spreads the fixed shadow map texels over a huge area.

**Fix:** Add a `CameraHelper`, visualize the frustum, and shrink it until it just contains your scene. This almost always produces a bigger quality gain than doubling the map resolution.

### 3. `castShadow` / `receiveShadow` flags not set

**Symptom:** Shadows either do not appear at all, or objects do not receive them.

**Why:** Three.js does not add objects to the shadow pass unless explicitly told to. This is a performance opt-in, not a default.

**Fix:** Set `castShadow = true` on every mesh that should block light, `receiveShadow = true` on every surface that should show a shadow, and `castShadow = true` on the light.

### 4. `updateProjectionMatrix()` not called after frustum changes

**Symptom:** You change `sun.shadow.camera.left` but the shadow map does not change.

**Why:** The projection matrix is cached. Changing properties on the camera object does not automatically recompute it.

**Fix:** Call `sun.shadow.camera.updateProjectionMatrix()` after any frustum property change.

### 5. Using `PointLight` shadows by default

**Symptom:** Performance tanks with two or three lights enabled for shadows.

**Why:** A point light casts shadows in all six directions, requiring six depth render passes per frame — six times the cost of a directional light shadow. It also uses a cube shadow map, which is more memory-intensive.

**Fix:** Ask whether you actually need omnidirectional shadows. A spot light with a wide cone gives you one pass instead of six. A directional light is best when the light source is distant.

### 6. `mapSize` not a power of two

**Symptom:** Artifacts or warnings in some WebGL implementations.

**Why:** Shadow map textures are traditionally expected to be powers of two (128, 256, 512, 1024, 2048, 4096). Non-power-of-two sizes may work on modern hardware but are not universally safe.

**Fix:** Always use power-of-two dimensions. Check current Three.js docs for any platform-specific caps.

### 7. Acne on transparent or double-sided materials

**Symptom:** Transparent objects (alpha < 1) show severe shadow acne, or the back face of a double-sided material acnes.

**Why:** The shadow depth pass writes depth for the front face. When the main pass tests the back face of a double-sided material, it compares against the wrong depth value.

**Fix:** For double-sided materials, use `normalBias` aggressively. For transparent objects, consider whether they should cast shadows at all (`mesh.castShadow = false` for glass). There is no perfect fix — it is a fundamental limitation of the shadow map technique.

### 8. Lights left at full intensity without fills

**Symptom:** One side of every object is lit correctly; the other side is pure black, which looks physically wrong.

**Why:** Real-time lighting only computes direct illumination. There is no bounce.

**Fix:** Add a `HemisphereLight` or `AmbientLight` at low intensity (0.2–0.5) as a fill. Think of it as faking the indirect bounce that would exist in reality.

---

## Terms used

**Ambient light** — A light that contributes a constant color to every surface regardless of angle or distance. It approximates the overall indirect illumination in an environment without computing actual bounced light.

**Hemisphere light** — An ambient-style light with two colors: one applied to surfaces facing "up" (sky direction), one to surfaces facing "down" (ground direction). Produces a richer fill than a flat ambient.

**Directional light** — A light with parallel rays and no position, modeled after a distant source like the sun. Uses an orthographic shadow camera.

**Point light** — A light radiating in all directions from a position in space, with optional distance-based attenuation. Shadow maps require six passes (a cube map).

**Spot light** — A light emanating in a cone from a position, with inner and outer cone angles and attenuation. Uses a perspective shadow camera matching the cone.

**Shadow map** — A depth texture rendered from the light's point of view. Used during the main render pass to determine which fragments are in shadow.

**Shadow camera** — The camera Three.js uses internally during the shadow depth pass. Its frustum determines the region of the scene captured in the shadow map.

**Shadow frustum** — The volume of space the shadow camera can see. Objects outside it cannot cast or receive shadows correctly.

**`castShadow`** — Per-object flag that opts a mesh into the shadow depth pass. Also the flag on a light that enables shadow map generation.

**`receiveShadow`** — Per-object flag that opts a mesh into shadow testing during the main render pass.

**Shadow acne** — Self-shadowing artifact appearing as stippled dark bands on lit surfaces, caused by floating-point precision mismatch between the depth pass and the main pass.

**Peter-panning** — Artifact where a shadow detaches from its caster's contact point, caused by an over-large shadow bias.

**`shadow.bias`** — A scalar offset applied to shadow depth comparisons to reduce acne. Negative values push the shadow away from the surface.

**`shadow.normalBias`** — A bias applied along the surface normal rather than the light direction; often more robust than `bias` alone for sloped geometry.

**PCF (Percentage-Closer Filtering)** — A technique that samples the shadow map at multiple neighboring texels and averages the binary shadow test, producing softer shadow edges without a full physical penumbra.

**`mapSize`** — The pixel dimensions of the shadow map texture. Higher values give more shadow detail at the cost of more GPU memory and fill time.

**`renderer.info.render.calls`** — A live counter of draw calls issued per frame, useful for measuring the cost of shadow passes.

**Global illumination (GI)** — Light that has bounced off surfaces and illuminates other surfaces indirectly. Not computed in real time by Three.js; approximated with ambient lights, lightmaps, and environment maps.

**Attenuation** — The falloff of light intensity with distance, applicable to point and spot lights. Directional lights have no attenuation.

**`CameraHelper`** — A Three.js debug utility that draws a wireframe representation of any camera's frustum into the scene, including the shadow camera.

---

## Going deeper

You now understand how Three.js lights the scene and how shadow maps work under the hood. A few natural next investigations:

**Experiment with RectAreaLight.** It produces soft, realistic area lighting with no shadow support. See the Three.js `RectAreaLightHelper` and `RectAreaLightUniformsLib`. Understanding why it cannot cast shadows (there is no single point of view to render from) reinforces the shadow map mental model.

**Study VSMShadowMap.** Variance shadow maps store depth mean and variance, allowing true texture filtering and smoother shadows, but they have their own artifacts (light bleeding). Switching `renderer.shadowMap.type` lets you compare directly.

**Read about lightmaps.** For static geometry, baking indirect illumination and contact shadows into a UV-unwrapped texture sidesteps the real-time cost entirely. Tools like Blender's bake system produce these. They are sampled in Three.js via `material.lightMap`.

**Profile with the browser's GPU performance tools.** Open Chrome DevTools, go to Performance > Enable hardware acceleration, and use WebGL inspector extensions to see shadow pass duration independently. This concretizes what "one extra render pass" actually costs on your target hardware.

**Bridge to L05 — Textures and PBR.** The next lesson replaces flat-colored `MeshStandardMaterial` with texture maps (albedo, normal, roughness, metalness) and adds **image-based lighting (IBL)** via an environment map. IBL is the highest-quality, cheapest-to-run approximation of global illumination in Three.js — and understanding the lighting model from this lesson is exactly the foundation you need to reason about why IBL looks better than ambient while still being a pre-computed approximation.
