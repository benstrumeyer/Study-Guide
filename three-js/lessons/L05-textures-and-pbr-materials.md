# Textures and Physically-Based Rendering
> **Surface truth**: A convincing material tells the GPU exactly what a surface is made of — not just what color it is.

**Tier:** Intermediate  ·  **Lesson handle:** Build a convincing PBR material stack — base color, normal, roughness, metalness, AO — on a model, add an environment map for image-based lighting, and get color management right so the result is neither washed out nor crushed.

---

## Intuition

Imagine you are trying to fake a rusted iron bolt sitting on a wooden table. You have two options.

**Option A:** You paint it yourself. You mix the colors, you decide where the sheen goes, you manually decide which pixels look metallic and which look matte. That is the old-fashioned Phong/Blinn approach: the artist bakes the lighting into the texture and the shader follows simple formulas.

**Option B:** You hand the GPU a dossier on the material's physical properties and let it simulate light mathematically. You say: *"The base color of this bolt is rust orange. These pixels are metallic, these are not. The surface is rough here, smooth there. There are microscopic dents here that I encoded as a normal map."* The GPU does the rest — it figures out how a specific light from a specific angle would behave on that specific surface. That is PBR: Physically-Based Rendering.

The power of Option B is that it stays correct across different lighting environments. The same PBR iron bolt will look wrong in the dark and convincing in the sun, because it is using real light math. The same Phong bolt will look great in one scene and completely flat in another, because the lighting was baked in by the artist's hand.

Textures are the data delivery mechanism for that dossier. Each texture channel answers a different physical question about the surface. Your job in this lesson is to assemble that dossier correctly and tell Three.js how to interpret each piece of it.

---

## What's Actually Happening

### Textures: Pixels Mapped to Geometry

A texture is a 2D image whose pixels get stretched, compressed, and projected onto the triangles of a mesh. The mapping is defined by **UV coordinates** — a pair of floats `(u, v)` per vertex, ranging from `0.0` to `1.0`, that say "this vertex corresponds to this point in the image." When the rasterizer fills in a triangle between vertices, it interpolates UVs across the surface and samples the texture at each pixel.

`TextureLoader` is Three.js's async image loader. It returns a `Texture` object that acts as a GPU-side reference. The actual image data is uploaded to VRAM as a texture unit the first time the renderer encounters it.

```js
const loader = new THREE.TextureLoader();
const albedo = loader.load('./textures/iron-bolt/albedo.jpg');
```

`load()` is non-blocking — it fires off the image fetch and returns a `Texture` immediately. The scene will render with a black placeholder until the image arrives. For guaranteed load order, use the callback form or `loadAsync()`.

### UV Wrapping and Repeat

Out of the box, UVs are expected to stay in `[0, 1]`. If they go outside that range, the wrapping mode decides what happens:

- `THREE.ClampToEdgeWrapping` — stretches the edge pixel infinitely. Good for decals.
- `THREE.RepeatWrapping` — tiles the texture. A UV of `2.0` maps to the start of the second tile. Good for surfaces like wood planks or brick.
- `THREE.MirroredRepeatWrapping` — tiles but flips every other tile. Hides the seam.

You can also set `texture.repeat.set(x, y)` to scale how many times the image tiles across the mesh.

```js
albedo.wrapS = THREE.RepeatWrapping;
albedo.wrapT = THREE.RepeatWrapping;
albedo.repeat.set(4, 4);
```

`wrapS` controls horizontal wrapping (the U axis), `wrapT` controls vertical (the V axis).

### Filtering and Mipmaps

When a textured surface is far from the camera, many texels map to the same screen pixel. Without mitigation, you get shimmering aliasing as the camera moves — the GPU is sampling a different texel each frame. The fix is **mipmaps**: a precomputed pyramid of progressively halved copies of the texture (full → half → quarter → eighth...). The GPU picks the mip level that is closest to a 1:1 texel-to-pixel ratio.

Three.js generates mipmaps automatically for power-of-two textures when `texture.generateMipmaps = true` (the default). Non-power-of-two textures cannot have mipmaps and fall back to linear filtering, which can look blurry.

**Minification filter** (`texture.minFilter`) — used when a texel is smaller than a pixel (surface is far away):
- `THREE.LinearMipmapLinearFilter` — trilinear filtering, samples two mip levels and blends. Default and recommended.
- `THREE.NearestFilter` — no blending. Pixel-art look, or use when you deliberately want crisp aliasing.

**Magnification filter** (`texture.magFilter`) — used when a texel is larger than a pixel (surface is very close):
- `THREE.LinearFilter` — bilinear interpolation between adjacent texels. Smooth.
- `THREE.NearestFilter` — nearest texel, blocky and sharp.

### Anisotropic Filtering

Trilinear filtering still blurs textures that are viewed at a steep angle — think a brick floor stretching to the horizon. **Anisotropic filtering** samples the texture along the axis of greatest perspective distortion, dramatically sharpening those surfaces. The `anisotropy` property controls how many samples are taken along that axis. Higher is sharper but costs more.

```js
const maxAniso = renderer.capabilities.getMaxAnisotropy();
albedo.anisotropy = maxAniso; // go as high as hardware allows
```

Always query the renderer for the hardware maximum rather than hardcoding a number.

### The PBR Maps

`MeshStandardMaterial` is Three.js's PBR implementation. It uses the **metalness/roughness workflow**, which is the industry standard (glTF uses it, Substance Painter defaults to it). Here is what each map does:

| Map | Property | Interpretation |
|---|---|---|
| Base color / albedo | `map` | The raw diffuse color of the surface, with no lighting baked in. **sRGB texture.** |
| Normal | `normalMap` | Encodes surface micro-geometry as XYZ directions in tangent space. Fakes small bumps and scratches without extra geometry. **Linear texture.** |
| Roughness | `roughnessMap` | White = rough (scattered reflection), black = smooth (mirror). Read from the green channel of the glTF ORM texture. **Linear texture.** |
| Metalness | `metalnessMap` | Binary in practice: white = metal, black = dielectric. Read from the blue channel of the ORM texture. **Linear texture.** |
| Ambient Occlusion | `aoMap` | Approximates contact shadow in crevices. Read from the red channel of the ORM texture. **Linear texture.** |
| Emissive | `emissiveMap` | Areas that emit light regardless of scene lighting. Think a glowing LED. **sRGB texture.** |
| Displacement | `displacementMap` | Actually moves vertices along the normal, unlike a normal map which is a shading trick. Requires enough geometry subdivisions to be visible. **Linear texture.** |

ORM packing (Occlusion / Roughness / Metalness in R/G/B channels of a single image) is a common texture atlas optimization — one GPU texture fetch instead of three.

### Color Space: The Most Underrated Pitfall

This is where most beginners lose hours. The core problem: **the human eye is not linear.** We perceive brightness on a curve. Display manufacturers account for this with gamma encoding: images stored on disk (JPEGs, PNGs from Photoshop) are encoded in **sRGB**, which is a gamma-corrected color space that looks correct on screens.

But shaders do math in **linear light**, because adding two lights should double the brightness — a linear operation. If you feed an sRGB texture directly into a linear shader without decoding it first, the colors are doubly-brightened: the texture was already brightened for display, and then the shader applies its own linear math on top. The result looks washed out and pale.

The rule:
- **Color data that humans authored** (albedo, emissive) is sRGB and must be decoded to linear before lighting math.
- **Non-color data** (normal, roughness, metalness, AO, displacement) was authored in linear space and must NOT be decoded.

In Three.js (r152 and later), color management defaults are tuned correctly. You declare the color space on a per-texture basis:

```js
albedo.colorSpace = THREE.SRGBColorSpace;        // decode sRGB → linear
normalMap.colorSpace = THREE.NoColorSpace;        // leave alone (linear)
roughnessMap.colorSpace = THREE.NoColorSpace;
metalnessMap.colorSpace = THREE.NoColorSpace;
aoMap.colorSpace = THREE.NoColorSpace;
emissiveMap.colorSpace = THREE.SRGBColorSpace;   // sRGB → linear
```

On the output side, you need the renderer to re-encode linear results back to sRGB before writing to the screen:

```js
renderer.outputColorSpace = THREE.SRGBColorSpace;
```

Without this, the final image will look dark and desaturated — you are sending linear values to a display that expects sRGB.

### Tone Mapping

Even with correct color spaces, HDR lighting (image-based lighting where environment maps contain light intensities beyond 0–1) will blow out highlights — pixels will clip to white. **Tone mapping** is a curve that compresses the full HDR range down to the 0–1 range a display can show.

```js
renderer.toneMapping = THREE.ACESFilmicToneMapping;
renderer.toneMappingExposure = 1.0;
```

Three.js ships with several tone mapping operators:
- `NoToneMapping` — raw linear output, blows out highlights.
- `LinearToneMapping` — a simple scale, better than nothing.
- `ReinhardToneMapping` — physically derived, rolls off highlights softly.
- `ACESFilmicToneMapping` — the film industry standard; adds a filmic S-curve that enhances contrast and saturation. **This is usually the right choice.**
- `AgXToneMapping` — newer, handles highly saturated colors better than ACES.

`toneMappingExposure` is a pre-tonemapping multiplier. Think of it as the camera's exposure setting. `1.0` is neutral, `2.0` doubles the brightness before the curve.

### Environment Maps and Image-Based Lighting (IBL)

Point lights and directional lights can only simulate simple, direct illumination. Real environments have light bouncing from every surface — a chrome ball in a forest reflects the trees, the sky, the ground. **Image-based lighting** (IBL) captures a full panoramic photo of a real environment (or a rendered one) and uses it as an omnidirectional light source.

The environment map format Three.js uses is an HDRI (High Dynamic Range Image), typically loaded as a `.hdr` or `.exr` file using `RGBELoader` (for `.hdr`) from `three/addons`. The image is then converted to a `PMREMGenerator` (Pre-filtered Mip-mapped Radiance Environment Map) — a version of the cubemap pre-convolved for different roughness levels. Rough surfaces need a blurred version of the environment; smooth surfaces need the sharp version. PMREM precomputes these blurred mips so the shader can sample them cheaply.

```js
import { RGBELoader } from 'three/addons/loaders/RGBELoader.js';
import { PMREMGenerator } from 'three';

const pmremGenerator = new THREE.PMREMGenerator(renderer);
pmremGenerator.compileEquirectangularShader();

new RGBELoader().load('./envmaps/studio.hdr', (hdrTexture) => {
  const envMap = pmremGenerator.fromEquirectangular(hdrTexture).texture;
  scene.environment = envMap;   // IBL for all PBR materials
  scene.background = envMap;    // optionally show the env as background
  hdrTexture.dispose();
  pmremGenerator.dispose();
});
```

`scene.environment` is the shortcut that applies the IBL to every material in the scene that has `envMapIntensity > 0`. You can override per-material with `material.envMap`.

---

## The Workflow (Copy This)

1. **Set up the renderer output** before anything else:
   ```js
   renderer.outputColorSpace = THREE.SRGBColorSpace;
   renderer.toneMapping = THREE.ACESFilmicToneMapping;
   renderer.toneMappingExposure = 1.0;
   ```

2. **Load the environment map** and assign it to `scene.environment`. Without IBL, PBR materials look flat even if technically correct.

3. **Load each texture with `TextureLoader`**, using `loadAsync()` or `Promise.all()` so you know when everything is ready:
   ```js
   const loader = new THREE.TextureLoader();
   const [albedo, normal, orm, emissive] = await Promise.all([
     loader.loadAsync('./tex/albedo.jpg'),
     loader.loadAsync('./tex/normal.jpg'),
     loader.loadAsync('./tex/orm.jpg'),
     loader.loadAsync('./tex/emissive.jpg'),
   ]);
   ```

4. **Set color spaces** immediately after loading, before assigning to the material:
   ```js
   albedo.colorSpace = THREE.SRGBColorSpace;
   normal.colorSpace = THREE.NoColorSpace;
   orm.colorSpace = THREE.NoColorSpace;
   emissive.colorSpace = THREE.SRGBColorSpace;
   ```

5. **Set anisotropy** on any texture that will be seen at glancing angles (especially floor/ground textures):
   ```js
   const maxAniso = renderer.capabilities.getMaxAnisotropy();
   albedo.anisotropy = maxAniso;
   ```

6. **Construct the material** and wire up all maps:
   ```js
   const material = new THREE.MeshStandardMaterial({
     map: albedo,
     normalMap: normal,
     roughnessMap: orm,
     roughness: 1,          // multiplier on the map; 1 = use map as-is
     metalnessMap: orm,
     metalness: 1,
     aoMap: orm,
     aoMapIntensity: 1.0,
     emissiveMap: emissive,
     emissive: new THREE.Color(0xffffff),  // tint; white = use map as-is
     emissiveIntensity: 1.0,
   });
   ```

   When using a packed ORM texture, Three.js reads the correct channel for each map automatically: AO from red, roughness from green, metalness from blue.

7. **Check that geometry has UV2** for the AO map. `aoMap` reads from the second UV set (`uv2`). Most loaders handle this, but hand-built geometry needs it explicitly:
   ```js
   geometry.setAttribute('uv2', geometry.attributes.uv);
   ```

8. **Tune exposure and material scalars** visually. `roughness` and `metalness` are multipliers — setting them to `1` means "trust the map fully." Dialing them down lets you globally darken or lighten the effect.

---

## Produce the Artifact

Below is a self-contained scene that places a sphere with a full PBR stack in an IBL environment. Fill in your own texture paths. The sphere is a good test subject because its continuous curvature exercises every map simultaneously.

```js
import * as THREE from 'three';
import { RGBELoader } from 'three/addons/loaders/RGBELoader.js';

// --- Renderer ---
const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setSize(window.innerWidth, window.innerHeight);
renderer.setPixelRatio(window.devicePixelRatio);
renderer.outputColorSpace = THREE.SRGBColorSpace;      // critical
renderer.toneMapping = THREE.ACESFilmicToneMapping;
renderer.toneMappingExposure = 1.0;
document.body.appendChild(renderer.domElement);

// --- Scene + Camera ---
const scene = new THREE.Scene();
const camera = new THREE.PerspectiveCamera(
  60,
  window.innerWidth / window.innerHeight,
  0.1,
  100
);
camera.position.set(0, 0, 3);

// --- IBL: load environment map ---
const pmremGenerator = new THREE.PMREMGenerator(renderer);
pmremGenerator.compileEquirectangularShader();

new RGBELoader()
  .setPath('./envmaps/')
  .load('studio.hdr', (hdrTexture) => {
    const envMap = pmremGenerator.fromEquirectangular(hdrTexture).texture;
    scene.environment = envMap;   // drives IBL for all materials
    scene.background = envMap;
    hdrTexture.dispose();
    pmremGenerator.dispose();
  });

// --- Textures ---
async function buildMaterial() {
  const loader = new THREE.TextureLoader().setPath('./textures/metal-plate/');

  const [albedo, normal, orm, emissive] = await Promise.all([
    loader.loadAsync('albedo.jpg'),
    loader.loadAsync('normal.jpg'),
    loader.loadAsync('orm.jpg'),      // R=AO, G=Roughness, B=Metalness
    loader.loadAsync('emissive.jpg'), // optional; use a solid black if absent
  ]);

  // Color space declarations — do NOT skip these
  albedo.colorSpace = THREE.SRGBColorSpace;
  normal.colorSpace = THREE.NoColorSpace;
  orm.colorSpace = THREE.NoColorSpace;
  emissive.colorSpace = THREE.SRGBColorSpace;

  // Anisotropy for floor-like surfaces; sphere is fine without, but good habit
  const maxAniso = renderer.capabilities.getMaxAnisotropy();
  albedo.anisotropy = maxAniso;

  return new THREE.MeshStandardMaterial({
    map: albedo,
    normalMap: normal,
    normalScale: new THREE.Vector2(1, 1),  // bump strength; lower to soften
    roughnessMap: orm,
    roughness: 1,
    metalnessMap: orm,
    metalness: 1,
    aoMap: orm,
    aoMapIntensity: 1.0,
    emissiveMap: emissive,
    emissive: new THREE.Color(0xffffff),
    emissiveIntensity: 0.5,
  });
}

// --- Mesh ---
buildMaterial().then((material) => {
  const geometry = new THREE.SphereGeometry(1, 64, 64);
  // SphereGeometry generates uv and uv2 automatically; hand-built geometry
  // would need: geometry.setAttribute('uv2', geometry.attributes.uv);
  const sphere = new THREE.Mesh(geometry, material);
  scene.add(sphere);
});

// --- Render loop ---
function animate() {
  requestAnimationFrame(animate);
  renderer.render(scene, camera);
}
animate();

// --- Resize ---
window.addEventListener('resize', () => {
  camera.aspect = window.innerWidth / window.innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(window.innerWidth, window.innerHeight);
});
```

**What to verify:**
- The sphere should show environment reflections on smooth/metallic areas.
- Rough areas should show a blurred version of the environment.
- Crevices in the AO map should appear darker even where no direct light hits.
- Normal map should show surface micro-detail that reads as 3D bumps under the IBL.
- Remove `renderer.outputColorSpace = THREE.SRGBColorSpace` temporarily — the scene should visibly darken. That is the bug you are protecting against.
- Remove tone mapping — bright reflection highlights should blow out to white. That is what ACES is fixing.

---

## Pitfalls

### Washed-out / pale colors
**Cause:** You forgot `albedo.colorSpace = THREE.SRGBColorSpace`. The texture was sRGB-encoded, but the shader treated it as linear, so it applied a second gamma lift on top of the one already baked in. The result is too bright and desaturated.

**Fix:** Always tag albedo and emissive textures with `THREE.SRGBColorSpace` immediately after loading.

### Dark, flat, desaturated output
**Cause:** `renderer.outputColorSpace` is not set to `THREE.SRGBColorSpace`. The renderer is outputting linear values to a display that expects sRGB, so the display applies a gamma curve that darkens everything.

**Fix:** Set `renderer.outputColorSpace = THREE.SRGBColorSpace` once when constructing the renderer.

### Normal map looks inverted (dents look like bumps)
**Cause:** Normal map was baked for DirectX convention (Y-axis inverted relative to OpenGL/WebGL). Three.js uses OpenGL convention.

**Fix:** Negate the Y component: `material.normalScale.set(1, -1)`. Or re-export the texture with the correct convention from your baking tool.

### AO map has no visible effect
**Cause:** The geometry does not have a second UV set (`uv2`). `aoMap` reads from `uv2`, not `uv`.

**Fix:** `geometry.setAttribute('uv2', geometry.attributes.uv)` for simple cases, or ensure your exporter bakes a second UV channel. Check that `aoMapIntensity > 0`.

### Environment map is loaded but materials look flat (no reflections)
**Cause 1:** You forgot `scene.environment = envMap`. Adding an envmap texture to the scene's background does not automatically use it for lighting.

**Cause 2:** `metalness` is `0` and `roughness` is `1`. A fully rough, non-metallic material will not show sharp reflections — it will show a diffuse IBL contribution which is subtle. Test with `metalness: 1, roughness: 0` to see a mirror-like reflection, then tune toward your target values.

### Mipmaps not generating / blurry at distance
**Cause:** You are using a non-power-of-two texture (e.g., 1000×1000 instead of 1024×1024). WebGL 2 supports NPOT textures but with restrictions — mipmaps may not generate correctly.

**Fix:** Use power-of-two dimensions for all textures (512, 1024, 2048, 4096). Resize in Photoshop/GIMP before export.

### Performance: too many texture units
**Cause:** Each map (albedo, normal, roughness, metalness, AO) is a separate texture bind. On a scene with many different materials, you can hit the hardware limit on simultaneous texture units per draw call.

**Fix:** Pack maps into channels as ORM (Occlusion/Roughness/Metalness) to reduce three binds to one. This is standard practice and why most texture sets ship an ORM atlas.

### The scene renders black until textures load
**Cause:** `loader.load()` is fire-and-forget; the mesh is added before textures arrive.

**Fix:** Use `loader.loadAsync()` with `await`, or the callback form of `load()`, so you add the mesh only after the material is fully populated. Three.js will re-use the same Texture object once it arrives, so the material updates automatically — but the object must exist in the scene by then to be rendered.

### `toneMappingExposure` has no effect
**Cause:** `renderer.toneMapping` is set to `THREE.NoToneMapping`. Exposure is only applied when a tone mapping operator is active.

**Fix:** Set any tone mapping operator (e.g., `ACESFilmicToneMapping`) before adjusting exposure.

---

## Terms Used

**Albedo / Base Color**
The raw diffuse color of a surface under neutral white light with no shadows baked in. "Albedo" and "base color" are used interchangeably in PBR workflows.

**Anisotropic Filtering**
A texture sampling technique that takes multiple samples along the axis of greatest perspective distortion to sharpen textures seen at glancing angles.

**AO Map (Ambient Occlusion Map)**
A grayscale texture that stores precomputed contact shadow approximations — dark in crevices, bright on exposed surfaces. Applied as a multiplier on ambient/indirect light.

**Color Space**
A specification of how numeric values in a file or buffer map to physical light intensities. The two key ones: sRGB (gamma-encoded, for human-authored images) and linear (raw light intensity, for shader math).

**Displacement Map**
A grayscale texture that physically offsets vertices along the surface normal. Unlike normal maps, displacement actually changes the geometry and requires dense subdivision to be visible.

**IBL (Image-Based Lighting)**
Using a panoramic environment image (typically HDRI) as an omnidirectional light source. Captures the full complex lighting of a real or rendered environment.

**Metalness**
A PBR parameter (0–1) describing whether a surface behaves as a metal (high) or dielectric/non-metal (low). Metals have no diffuse and highly colored reflections; dielectrics have diffuse color and near-white reflections.

**Mipmap**
A precomputed set of progressively halved copies of a texture, used by the GPU to avoid aliasing when a surface is far from the camera.

**Normal Map**
A texture encoding surface micro-geometry as XYZ tangent-space directions. The shader uses these to compute per-pixel lighting as if the surface had actual bumps, without adding geometry.

**ORM Texture**
A texture atlas packing Occlusion (R channel), Roughness (G channel), and Metalness (B channel) into a single image to minimize texture fetches.

**PBR (Physically-Based Rendering)**
A shading model that approximates real-world light physics. Materials describe physical properties (roughness, metalness) rather than artistic lighting choices.

**PMREM (Pre-filtered Mip-mapped Radiance Environment Map)**
A version of a cubemap pre-convolved at multiple roughness levels, so PBR materials can sample the correct blurriness for any roughness value without expensive per-frame convolution.

**Roughness**
A PBR parameter (0–1) describing microscopic surface irregularity. Rough surfaces scatter reflections broadly (matte); smooth surfaces concentrate them (glossy/mirror).

**sRGB**
A gamma-encoded color space standard used by monitors, cameras, and most image files. Values are perceptually linearized — small dark values have high precision, large bright values have lower precision.

**Texel**
A pixel in a texture (as opposed to a pixel on screen). The GPU maps texels to screen pixels during rasterization.

**Tone Mapping**
A function that compresses a high-dynamic-range (HDR) linear image into the 0–1 range a display can show, while preserving the perception of both shadow detail and bright highlights.

**UV Coordinates**
Per-vertex 2D coordinates in `[0,1]` space that define how a 2D texture is projected onto a 3D mesh.

---

## Going Deeper

**Immediate next topics from this lesson:**

- **KTX2 / Basis Universal compressed textures** — GPU-native compressed formats that stay compressed in VRAM (unlike JPEG/PNG which decompress fully). Three.js's `KTX2Loader` combined with `MeshoptDecoder` enables this. If you are loading large PBR texture sets, this is the single biggest memory and load-time win available to you.
- **The MeshPhysicalMaterial** — Three.js's extended PBR material adds clearcoat (lacquered wood, car paint), sheen (velvet, fabric), transmission/refraction (glass, water), and iridescence. These are layered on top of `MeshStandardMaterial`'s foundation.
- **Texture atlases and UV lightmaps** — When baking global illumination offline and loading it as a lightmap, you need a second non-overlapping UV set. Understanding how to set up and use `uv2` for more than just AO maps is the natural extension of this lesson.

**Bridge to L06 — Loading glTF and Animating Rigged Models:**

Everything in this lesson was built by hand: hand-loaded textures, manually assembled material properties. In practice, artists deliver `.glb` files where textures are embedded, PBR properties are declared, and UV sets are already correct. Lesson 6 shows you how to load that asset with `GLTFLoader`, trust its material declarations (which map directly to what you just learned), and then go further — driving the skeletal animation system that lives alongside the geometry. You will recognize every material property you wired manually here when you inspect `gltf.scene` in the debugger.
