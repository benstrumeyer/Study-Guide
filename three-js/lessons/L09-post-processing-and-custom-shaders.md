# L09 — Post-Processing and Custom GLSL Shaders
> **Below the API**: Multi-pass compositing through render targets and hand-written GLSL shaders.

**Tier:** Expert  ·  **Lesson handle:** Build a multi-pass EffectComposer chain (base render + bloom + antialiasing) AND author a custom ShaderMaterial with animated uniforms, then inject custom GLSL into a built-in material via `onBeforeCompile`.

---

## Intuition

Picture a Hollywood film that shoots footage on set (the raw 3D render), then passes that footage through a colour-grade suite, then adds a lens-flare layer, then compresses for streaming. Each step reads the previous output as its input image and writes a new one. Nobody touches the original actors again — everything downstream is pixel manipulation.

Three.js post-processing works exactly that way. Instead of drawing straight to the screen, you draw to an off-screen texture called a **render target**. You then run a series of **passes**, each of which reads that texture, applies a pixel shader, and writes to the next render target in the chain. The last pass writes to the actual canvas. The chain is managed by **EffectComposer**.

Now picture writing your own lens. Instead of choosing from a catalogue of Hollywood filters, you write a short program that runs once per pixel and says "I want this pixel to be the colour red, offset by 0.03 UV units to the left, multiplied by a sine wave of elapsed time." That program is a **GLSL fragment shader** — the GPU runs it in parallel across every pixel simultaneously.

These two ideas — compositing passes and custom shaders — live at the same level of the stack. A post-processing pass is just a full-screen quad with a shader on it. A `ShaderMaterial` is just a shader attached to a regular mesh. Once you understand the vertex-then-fragment pipeline, both become the same tool used in two different contexts.

---

## What's Actually Happening

### The GPU Pipeline in One Pass

Every draw call runs two mandatory programs on the GPU.

**Vertex shader** — runs once per vertex. Its job is to transform the vertex's 3D position (in object space) into clip space (the normalized −1…+1 cube the GPU understands). It can also compute anything that needs to vary smoothly across the surface — UV coordinates, normals transformed into world or view space, custom per-vertex values — and ship those values to the fragment shader via **varyings**.

**Fragment shader** — runs once per fragment (roughly: once per pixel covered by a triangle). It receives the interpolated varyings from the surrounding vertices and must output a final `vec4` colour (RGBA). The GPU interpolates varyings automatically using barycentric weights, which is why a colour gradient across a triangle appears smooth without any code in the fragment shader.

The data flow in one direction only: CPU uploads **uniforms** (global constants shared by all vertices/fragments), vertex shader reads attributes and writes varyings, fragment shader reads varyings and uniforms and writes the colour. There is no back-channel.

### Render Targets

A `WebGLRenderTarget` is a texture that lives on the GPU and can be written to by the renderer. When you call `renderer.setRenderTarget(rt)` and then `renderer.render(scene, camera)`, the output goes into `rt.texture` instead of the canvas. You can then bind that texture to a material and draw a full-screen quad with it — which is exactly what every post-processing pass does.

Render targets cost GPU memory (width × height × bytes per channel × channels). A chain of five passes at 1920×1080 in RGBA16F uses tens of megabytes per target and may need two (ping-pong) for some effects. This is the "per-pass cost" you must reason about at the expert tier.

### EffectComposer

`EffectComposer` (from `three/addons/postprocessing/EffectComposer.js`) manages the ping-pong render targets and the ordered list of passes. It exposes:

- `composer.addPass(pass)` — appends a pass to the chain
- `composer.render(deltaTime)` — executes the chain in order and writes to the canvas
- `composer.setSize(w, h)` — resizes all internal render targets (call on window resize)

Each pass receives the previous pass's output in `tDiffuse` (a uniform automatically set by `EffectComposer`). Built-in passes like `RenderPass`, `UnrealBloomPass`, `SMAAPass`, and `ShaderPass` are provided as addons.

**RenderPass** — renders the scene and camera into the first render target. Always the first pass.

**UnrealBloomPass** — extracts bright regions, blurs them with a multi-resolution pyramid, and additively composites them back. Internally runs several sub-passes, so its cost is higher than it looks.

**SMAAPass / FXAAPass** — anti-aliasing in screen space. SMAA uses edge detection and blending weights across two sub-passes; FXAA is a single-pass approximation. Both are cheaper than MSAA post-processing because they work on pixels, not geometry.

**ShaderPass** — a generic wrapper that takes any `{vertexShader, fragmentShader, uniforms}` object and wraps it in a full-screen quad. This is how you insert custom effects into the chain.

### ShaderMaterial vs RawShaderMaterial

`ShaderMaterial` gives you custom GLSL but still injects Three.js boilerplate: `projectionMatrix`, `modelViewMatrix`, `position`, `normal`, `uv`, and a handful of `#include` chunks. You can use them without declaring them.

`RawShaderMaterial` gives you a completely blank canvas — you write every `precision`, `attribute`, `uniform`, and `void main()` line yourself. More verbose, but useful when you need total control over precision or want to port GLSL from another context.

For most application work, prefer `ShaderMaterial` — the boilerplate it injects matches what built-in materials inject, and mistakes are easier to spot.

### Uniforms

Uniforms are variables uploaded from JavaScript to the GPU once per draw call. They are read-only inside the shader. In Three.js they are declared as a plain object:

```js
const uniforms = {
  uTime:  { value: 0.0 },
  uColor: { value: new THREE.Color(0xff0000) },
  uTex:   { value: someTexture },
};
```

Three.js inspects the JavaScript type and maps it to the correct GLSL type automatically (`number` → `float`, `Color` → `vec3`, `Texture` → `sampler2D`, `Vector2` → `vec2`, etc.). To animate, write `uniforms.uTime.value = clock.getElapsedTime()` inside your render loop — never re-assign the `uniforms` object itself, only mutate `.value`.

### onBeforeCompile

Sometimes you want a small custom behaviour on top of a built-in material — a displacement wave on a standard PBR surface, an outline glow based on the normal, a dissolve edge — without rewriting the entire material from scratch.

`material.onBeforeCompile = (shader) => { ... }` is a hook that fires once, before Three.js compiles the GLSL strings. The `shader` argument gives you access to `shader.vertexShader`, `shader.fragmentShader`, and `shader.uniforms`. You inject your own uniforms into `shader.uniforms` and use `String.replace()` to splice your GLSL into the built-in code at known injection points like `#include <begin_vertex>` or `#include <color_fragment>`.

The key discipline: you are patching strings, so the injection must land at exactly the right `#include` token. If Three.js renames or moves an include in a library update, your patch silently breaks. Pin your Three.js version when you rely on this pattern.

---

## The Workflow (Copy This)

### Phase 1 — Wire Up EffectComposer

**1. Install the addons.** `EffectComposer` and its passes ship in the `three/addons` package tree, not `three` core. Import from there:

```js
import { EffectComposer } from 'three/addons/postprocessing/EffectComposer.js';
import { RenderPass }     from 'three/addons/postprocessing/RenderPass.js';
import { UnrealBloomPass } from 'three/addons/postprocessing/UnrealBloomPass.js';
import { SMAAPass }        from 'three/addons/postprocessing/SMAAPass.js';
import { ShaderPass }      from 'three/addons/postprocessing/ShaderPass.js';
import { OutputPass }      from 'three/addons/postprocessing/OutputPass.js';
```

**2. Replace `renderer.render()` with the composer.** After creating your scene and camera:

```js
const composer = new EffectComposer(renderer);
composer.addPass(new RenderPass(scene, camera));
```

`EffectComposer` wraps the renderer, so it inherits its pixel ratio and size.

**3. Add bloom.** `UnrealBloomPass` takes `(resolution, strength, radius, threshold)`:

```js
const bloom = new UnrealBloomPass(
  new THREE.Vector2(window.innerWidth, window.innerHeight),
  1.2,   // strength
  0.4,   // radius
  0.85   // threshold — only pixels brighter than this bloom
);
composer.addPass(bloom);
```

**4. Add antialiasing.** SMAA is generally higher quality than FXAA for the same cost:

```js
composer.addPass(new SMAAPass(
  window.innerWidth  * renderer.getPixelRatio(),
  window.innerHeight * renderer.getPixelRatio()
));
```

**5. Add an OutputPass** (handles tone-mapping and sRGB encoding; required in recent Three.js versions when using EffectComposer):

```js
composer.addPass(new OutputPass());
```

**6. Swap your render loop.** Replace `renderer.render(scene, camera)` with `composer.render(delta)`.

**7. Handle resize.** Both the renderer and composer need updating:

```js
window.addEventListener('resize', () => {
  const w = window.innerWidth, h = window.innerHeight;
  camera.aspect = w / h;
  camera.updateProjectionMatrix();
  renderer.setSize(w, h);
  composer.setSize(w, h);
});
```

---

### Phase 2 — Write a Custom ShaderMaterial

**8. Author the GLSL strings.** Vertex and fragment shaders are plain JavaScript template literals:

```js
const vertexShader = /* glsl */`
  varying vec2 vUv;

  void main() {
    vUv = uv;
    gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0);
  }
`;

const fragmentShader = /* glsl */`
  uniform float uTime;
  uniform vec3  uBaseColor;
  varying vec2  vUv;

  void main() {
    // Animate UV offset with a sine wave
    float wave = sin(vUv.x * 10.0 + uTime * 2.0) * 0.5 + 0.5;
    vec3 color = mix(uBaseColor, vec3(1.0), wave * 0.4);
    gl_FragColor = vec4(color, 1.0);
  }
`;
```

The `/* glsl */` comment before the template literal is a convention that enables syntax highlighting in editors with GLSL extensions — it has no runtime effect.

**9. Create the material and mesh:**

```js
const mat = new THREE.ShaderMaterial({
  vertexShader,
  fragmentShader,
  uniforms: {
    uTime:      { value: 0 },
    uBaseColor: { value: new THREE.Color(0x2244ff) },
  },
});

const mesh = new THREE.Mesh(new THREE.SphereGeometry(1, 64, 64), mat);
scene.add(mesh);
```

**10. Animate the uniform in your render loop:**

```js
function animate() {
  requestAnimationFrame(animate);
  mat.uniforms.uTime.value = clock.getElapsedTime();
  composer.render();
}
```

---

### Phase 3 — Inject Custom GLSL via onBeforeCompile

**11. Start with a standard MeshStandardMaterial:**

```js
const stdMat = new THREE.MeshStandardMaterial({
  color: 0x44aa88,
  roughness: 0.4,
  metalness: 0.0,
});
```

**12. Add your own uniform storage.** `onBeforeCompile` patches `shader.uniforms`, but you need a stable reference to update the value each frame. Store it on the material itself:

```js
stdMat.userData.uniforms = {
  uDisplace: { value: 0.0 },
};
```

**13. Write the hook:**

```js
stdMat.onBeforeCompile = (shader) => {
  // Merge our custom uniforms into the shader's uniform block
  Object.assign(shader.uniforms, stdMat.userData.uniforms);

  // Inject a declaration at the top of the vertex shader
  shader.vertexShader = shader.vertexShader.replace(
    '#include <begin_vertex>',
    /* glsl */`
      #include <begin_vertex>
      // Displace along the world-space normal
      transformed += normal * sin(position.y * 4.0 + uDisplace) * 0.15;
    `
  );

  // We also need to declare the uniform — inject before the main function
  shader.vertexShader = 'uniform float uDisplace;\n' + shader.vertexShader;
};
```

**14. Animate from the render loop:**

```js
stdMat.userData.uniforms.uDisplace.value = clock.getElapsedTime();
```

Because the hook runs once at compile time, the uniform reference is baked in — updating `.value` each frame is all that's needed.

---

## Produce the Artifact

Below is a complete, self-contained scene you can paste into an HTML file with an importmap or a Vite project. It combines all three phases.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>L09 — Post-Processing & Custom Shaders</title>
  <style>body { margin: 0; background: #000; } canvas { display: block; }</style>
</head>
<body>
<script type="importmap">
{
  "imports": {
    "three": "https://cdn.jsdelivr.net/npm/three@0.x/build/three.module.js",
    "three/addons/": "https://cdn.jsdelivr.net/npm/three@0.x/examples/jsm/"
  }
}
</script>
<script type="module">
import * as THREE from 'three';
import { EffectComposer } from 'three/addons/postprocessing/EffectComposer.js';
import { RenderPass }     from 'three/addons/postprocessing/RenderPass.js';
import { UnrealBloomPass } from 'three/addons/postprocessing/UnrealBloomPass.js';
import { SMAAPass }        from 'three/addons/postprocessing/SMAAPass.js';
import { OutputPass }      from 'three/addons/postprocessing/OutputPass.js';
import { ShaderPass }      from 'three/addons/postprocessing/ShaderPass.js';

// ─── Renderer ────────────────────────────────────────────────────────────────
const renderer = new THREE.WebGLRenderer({ antialias: false }); // SMAA handles AA
renderer.setPixelRatio(Math.min(devicePixelRatio, 2));
renderer.setSize(innerWidth, innerHeight);
renderer.toneMapping = THREE.ACESFilmicToneMapping;
document.body.appendChild(renderer.domElement);

// ─── Scene / Camera ──────────────────────────────────────────────────────────
const scene  = new THREE.Scene();
scene.background = new THREE.Color(0x050510);
const camera = new THREE.PerspectiveCamera(60, innerWidth / innerHeight, 0.1, 100);
camera.position.set(0, 0, 4);

// ─── Lights ──────────────────────────────────────────────────────────────────
scene.add(new THREE.AmbientLight(0xffffff, 0.3));
const dir = new THREE.DirectionalLight(0xffffff, 2);
dir.position.set(3, 5, 5);
scene.add(dir);

// ─── Phase 2: Custom ShaderMaterial ──────────────────────────────────────────
const customUniforms = {
  uTime:      { value: 0 },
  uBaseColor: { value: new THREE.Color(0x2244ff) },
};

const waveMat = new THREE.ShaderMaterial({
  uniforms: customUniforms,
  vertexShader: /* glsl */`
    varying vec2 vUv;
    void main() {
      vUv = uv;
      gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0);
    }
  `,
  fragmentShader: /* glsl */`
    uniform float uTime;
    uniform vec3  uBaseColor;
    varying vec2  vUv;
    void main() {
      float wave = sin(vUv.x * 12.0 + uTime * 2.5) * 0.5 + 0.5;
      float ring = sin(length(vUv - 0.5) * 20.0 - uTime * 3.0) * 0.5 + 0.5;
      vec3 color = mix(uBaseColor, vec3(1.0, 0.8, 0.2), wave * ring);
      // Push emissive brightness above 1 so bloom picks it up
      gl_FragColor = vec4(color * 2.5, 1.0);
    }
  `,
});

const waveSphere = new THREE.Mesh(new THREE.SphereGeometry(0.8, 128, 128), waveMat);
waveSphere.position.x = -1.4;
scene.add(waveSphere);

// ─── Phase 3: onBeforeCompile — displacement on MeshStandardMaterial ─────────
const stdMat = new THREE.MeshStandardMaterial({
  color: 0x44aa88,
  roughness: 0.35,
  metalness: 0.1,
  emissive: new THREE.Color(0x114422), // subtle self-glow for bloom
  emissiveIntensity: 1.5,
});

// Store uniform reference so we can update it each frame
stdMat.userData.uDisplace = { value: 0.0 };

stdMat.onBeforeCompile = (shader) => {
  shader.uniforms.uDisplace = stdMat.userData.uDisplace;
  // Prepend declaration so it's visible in the vertex shader body
  shader.vertexShader = 'uniform float uDisplace;\n' + shader.vertexShader;
  // Patch the displacement AFTER Three.js resolves 'transformed' (local pos)
  shader.vertexShader = shader.vertexShader.replace(
    '#include <begin_vertex>',
    /* glsl */`
      #include <begin_vertex>
      float d = sin(position.y * 5.0 + uDisplace) *
                cos(position.x * 5.0 + uDisplace * 0.7) * 0.18;
      transformed += objectNormal * d;
    `
  );
};

const dispSphere = new THREE.Mesh(new THREE.SphereGeometry(0.8, 128, 128), stdMat);
dispSphere.position.x = 1.4;
scene.add(dispSphere);

// ─── Phase 1: EffectComposer chain ───────────────────────────────────────────
const composer = new EffectComposer(renderer);
composer.addPass(new RenderPass(scene, camera));

const bloom = new UnrealBloomPass(
  new THREE.Vector2(innerWidth, innerHeight),
  0.9,   // strength
  0.5,   // radius
  0.75   // threshold
);
composer.addPass(bloom);

// Custom chromatic aberration pass — a ShaderPass
const chromaShader = {
  uniforms: {
    tDiffuse: { value: null }, // EffectComposer sets this automatically
    uOffset:  { value: 0.003 },
  },
  vertexShader: /* glsl */`
    varying vec2 vUv;
    void main() { vUv = uv; gl_Position = projectionMatrix * modelViewMatrix * vec4(position,1.0); }
  `,
  fragmentShader: /* glsl */`
    uniform sampler2D tDiffuse;
    uniform float     uOffset;
    varying vec2      vUv;
    void main() {
      float r = texture2D(tDiffuse, vUv + vec2( uOffset, 0.0)).r;
      float g = texture2D(tDiffuse, vUv                      ).g;
      float b = texture2D(tDiffuse, vUv - vec2( uOffset, 0.0)).b;
      gl_FragColor = vec4(r, g, b, 1.0);
    }
  `,
};
composer.addPass(new ShaderPass(chromaShader));

composer.addPass(new SMAAPass(
  innerWidth  * renderer.getPixelRatio(),
  innerHeight * renderer.getPixelRatio()
));

composer.addPass(new OutputPass());

// ─── Resize ───────────────────────────────────────────────────────────────────
window.addEventListener('resize', () => {
  camera.aspect = innerWidth / innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(innerWidth, innerHeight);
  composer.setSize(innerWidth, innerHeight);
});

// ─── Render Loop ─────────────────────────────────────────────────────────────
const clock = new THREE.Clock();
(function animate() {
  requestAnimationFrame(animate);
  const t = clock.getElapsedTime();

  customUniforms.uTime.value = t;
  stdMat.userData.uDisplace.value = t;

  waveSphere.rotation.y = t * 0.3;
  dispSphere.rotation.y = -t * 0.4;

  composer.render();
})();
</script>
</body>
</html>
```

What you get: two spheres side by side. The left sphere has a fully custom `ShaderMaterial` with animated wave rings — bright enough to trigger bloom. The right sphere uses `MeshStandardMaterial` with displacement injected via `onBeforeCompile`, creating a rippling organic surface. Both are composed through bloom, a custom chromatic aberration `ShaderPass`, SMAA antialiasing, and `OutputPass`.

---

## Pitfalls

### 1. Forgetting OutputPass (or applying tone-mapping twice)

**Symptom:** Scene looks washed out, or colours are obviously wrong — often too bright or incorrectly gamma-corrected.

**Cause:** When you use `EffectComposer`, the renderer no longer handles tone-mapping and sRGB conversion on the final output. `OutputPass` does it. Without it, or if you also set `renderer.toneMapping` without understanding the interaction, you get double-conversion.

**Fix:** Add `OutputPass` as the last pass. If your colours still look wrong, set `renderer.toneMapping = THREE.NoToneMapping` and let `OutputPass` handle everything.

---

### 2. Bloom eating the whole scene

**Symptom:** Everything glows, not just the bright emissive objects.

**Cause:** `UnrealBloomPass` threshold is too low (close to 0) or `renderer.toneMappingExposure` is high enough that most surfaces exceed the threshold.

**Fix:** Raise the threshold. Alternatively, use the "selective bloom" pattern: render the scene twice — once with only emissive objects to a separate render target, bloom that target, then composite. This is a more complex architecture but gives precise control.

---

### 3. ShaderMaterial missing `projectionMatrix` / `modelViewMatrix`

**Symptom:** TypeErrors or the geometry appears at the origin, stretched, or invisible.

**Cause:** You used `RawShaderMaterial` but forgot to declare those uniforms yourself, or you copied a `RawShaderMaterial` snippet into a `ShaderMaterial` which injects them — causing duplicate declarations.

**Fix:** Use `ShaderMaterial` for application-layer shaders (three.js injects the matrix uniforms). Use `RawShaderMaterial` only when you want zero injection and have declared everything yourself.

---

### 4. onBeforeCompile patch silently failing

**Symptom:** The built-in material renders correctly, but your custom displacement or colour injection has no effect.

**Cause:** The `#include` token you searched for doesn't exist in the version of Three.js you're using, or it was renamed. `String.replace()` returns the original string unchanged if no match is found — no error, just nothing happens.

**Fix:** `console.log(shader.vertexShader)` inside `onBeforeCompile` to inspect the actual compiled source. Find the real token, update your `.replace()` call. Consider adding a check: `if (!shader.vertexShader.includes('#include <begin_vertex>')) throw new Error('token not found')`.

---

### 5. Uniform not updating (mutating the object reference)

**Symptom:** The animated value appears frozen at the initial value.

**Cause:** Code like `material.uniforms.uTime = { value: clock.getElapsedTime() }` replaces the entire object each frame. The GPU binding holds a reference to the original object, which is now orphaned.

**Fix:** Always mutate `.value`: `material.uniforms.uTime.value = clock.getElapsedTime()`. Never re-assign the property itself.

---

### 6. Render target size mismatch after resize

**Symptom:** Bloom halos appear at the wrong scale, or SMAA shows a blurry seam, after a window resize.

**Cause:** `composer.setSize()` was not called, so internal render targets remain at the original resolution.

**Fix:** In your resize handler, call both `renderer.setSize(w, h)` and `composer.setSize(w, h)`. Also recreate the `SMAAPass` if its constructor was given explicit pixel dimensions (some versions require this).

---

### 7. Performance cliff from too many passes

**Symptom:** Frame rate drops significantly compared to the direct `renderer.render()` path, even with simple scenes.

**Cause:** Each additional pass adds a full-screen read-write of the render target. At 4K with a long chain, memory bandwidth becomes the bottleneck. Three.js also creates intermediate render targets for each pass.

**Fix:** Profile with browser dev tools. Combine multiple small effects into a single `ShaderPass` fragment shader whenever the effects are order-independent. Remove passes you're not actively using. Consider lower-resolution targets for expensive passes (e.g. bloom at half-resolution is nearly indistinguishable and significantly cheaper).

---

### 8. GLSL type mismatch — passing a JavaScript number to a vec uniform

**Symptom:** WebGL console error: `"type mismatch for uniform"` or the shader refuses to compile.

**Cause:** Uniform value is a plain JavaScript number but the GLSL type is `vec2`, `vec3`, etc.

**Fix:** Use the matching Three.js object: `new THREE.Vector2(...)` for `vec2`, `new THREE.Vector3(...)` or `new THREE.Color(...)` for `vec3`, `new THREE.Vector4(...)` for `vec4`. Three.js maps these to the correct GL type.

---

## Terms Used

**Render Target (`WebGLRenderTarget`)** — A GPU texture that can receive the output of a render call instead of the canvas. The foundation of all multi-pass compositing.

**EffectComposer** — Three.js helper that manages a sequence of render passes, routing output from one into the input of the next via ping-pong render targets.

**Pass** — A single step in the EffectComposer chain. Each pass is a full-screen quad with a shader. `RenderPass` renders the scene; `ShaderPass` applies a custom shader.

**Vertex Shader** — A GPU program that runs once per vertex, transforming positions into clip space and computing varyings to send to the fragment stage.

**Fragment Shader** — A GPU program that runs once per covered pixel, reading interpolated varyings and uniforms to output a final colour.

**Varying** — A value written by the vertex shader that the GPU linearly interpolates across the triangle before handing it to the fragment shader.

**Uniform** — A CPU-to-GPU constant, identical for every vertex and fragment in a single draw call. Updated each frame via `.value` mutations.

**Clip Space** — The normalized coordinate space (−1 to +1 on each axis) that the GPU expects after the vertex shader runs. `gl_Position` must be in clip space.

**ShaderMaterial** — A Three.js material that accepts custom vertex and fragment GLSL while still injecting standard uniforms (matrices, fog, etc.).

**RawShaderMaterial** — A Three.js material for fully custom GLSL with no injections. You must declare every attribute, uniform, and precision yourself.

**onBeforeCompile** — A hook on any Three.js material that fires once before the GLSL is compiled, allowing you to inject custom uniforms and patch the shader source.

**UnrealBloomPass** — A multi-pass bloom effect that extracts bright regions and blurs them across multiple resolution levels before compositing back.

**SMAAPass** — Subpixel Morphological Anti-Aliasing. A two-pass screen-space AA technique that is higher quality than FXAA at comparable cost.

**OutputPass** — A Three.js pass that applies tone-mapping and sRGB output encoding, replacing the conversion that the renderer normally applies at the end of `renderer.render()`.

**Ping-Pong Render Targets** — Two alternating render targets: one is read while the other is written, then they swap. EffectComposer uses this pattern internally.

**Chromatic Aberration** — An optical artefact (and popular post-processing effect) where colour channels are offset slightly, mimicking lens distortion.

**tDiffuse** — The conventional name for the uniform that EffectComposer sets automatically to pass each pass's input texture to the next pass's fragment shader.

---

## Going Deeper

**Post-processing beyond Three.js addons** — The `postprocessing` library (npm: `postprocessing`) by vanruesc is a high-performance alternative with a different architecture: it batches passes more aggressively and uses half-float render targets by default. Worth exploring once you understand EffectComposer's model.

**GLSL deeper dives** — The Book of Shaders (thebookofshaders.com) covers noise functions, domain warping, and generative patterns that can plug directly into the fragment shader you wrote here. Inigo Quilez's articles cover SDF-based ray marching, the next level of custom geometry.

**Compute shaders / WebGPU** — WebGL 2 has no compute shaders. `THREE.WebGPURenderer` (experimental as of recent Three.js versions) targets WebGPU and unlocks compute pipelines, which open techniques like GPU particle systems and physics that are impractical with draw-call-based GLSL.

**Custom render pipelines** — At the master tier (L10), you will own the entire GPU resource lifecycle. The render targets you allocated this lesson are exactly the kind of resource that must be tracked and disposed. Understanding what `composer.renderTarget1` and `composer.renderTarget2` hold — and that calling `composer.dispose()` is your responsibility — is the bridge to the next rung.

> **Bridge to L10:** Every `WebGLRenderTarget`, `ShaderMaterial`, and compiled shader program you created this lesson lives on the GPU until explicitly freed. The master rung is about owning that lifecycle — knowing what to dispose, when, and how to architect a long-lived app so it doesn't slowly exhaust GPU memory.
