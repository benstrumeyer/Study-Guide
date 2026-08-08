# L06 — Textures and Materials: Wrapping Detail Onto Bare Geometry

> **Surface detail is cheap geometry**: a single 6-triangle cube can look like a weathered crate, a concrete pillar, or a brushed-steel panel — all without adding a single vertex — because textures paint the illusion of structure onto flat polygons.

**Tier:** Intermediate  ·  **Lesson handle:** Explain UV mapping using a concrete object, and justify why a textured wall seen at a distance needs mipmaps to stop it from shimmering and sparkling.

---

## Intuition

Imagine you want to gift-wrap a cardboard box. The box is plain brown geometry — six flat rectangles. You have a sheet of wrapping paper covered in a repeating snowflake pattern. The act of wrapping is UV mapping: you unfold the box's six faces outward into a flat cross shape, cut your paper to match, then fold it back. Every point on the 3D box now has a corresponding point on the 2D paper.

When the GPU draws the box, it doesn't draw snowflakes by pushing millions of tiny polygons. It just looks up each pixel's position on the wrapping paper and reads the color from there. The geometry stays blissfully simple while the surface gains infinite visual complexity.

That's the whole contract. Geometry says *where* a surface is in space. A texture says *what* that surface looks like. UV coordinates are the lookup key that connects them.

Now hold that gift-wrapped box at arm's length. The snowflakes are now tiny — dozens of them fit in a single screen pixel. Your eye naturally blurs them into an average color. The GPU, if it's naive, will instead pick one snowflake at random each frame: one frame it picks a white petal, the next frame a dark background. The box shimmers and sparkles like a disco ball. That problem is minification aliasing, and mipmaps are the solution. We'll get there. First, let's make sure the wrapping is understood precisely.

---

## What's Actually Happening

### Textures and Texels

A **texture** is an image stored on the GPU — a 2D grid of colored values. Each cell in that grid is a **texel** (texture element), the texture-space equivalent of a pixel. A texel is not a pixel; it only becomes one after it's been looked up and shaded. A 1024×1024 texture has just over a million texels and lives in GPU memory (VRAM), typically in a compressed format.

Textures can store more than color. A texel's four channels (R, G, B, A) can encode anything: how rough a surface is, which direction a microscopic facet points, how much it self-illuminates. That's the "materials" half of this lesson, and we'll get to it after nailing the geometry of lookup.

### UV Coordinates

Every vertex in a mesh carries, alongside its 3D position (X, Y, Z), a 2D coordinate called a **UV** (sometimes called a texture coordinate or ST coordinate — all the same idea, different letter choices). U runs horizontally across the texture from 0.0 on the left to 1.0 on the right. V runs vertically from 0.0 at the bottom (in OpenGL convention) or top (in DirectX/Metal/Vulkan convention) to 1.0 at the other edge. The space is normalized — independent of whether the texture is 256 or 4096 pixels wide.

When the rasterizer interpolates across a triangle (as you learned in L05), it interpolates UV coordinates just like it interpolates depth. Every pixel that falls inside the triangle receives smoothly blended UVs computed from the three vertices. The GPU then hands those UVs to the texture sampler and says "fetch me the color at this location."

### The Unwrapping Problem

In the gift-wrap analogy, unwrapping a box is easy — it's all flat rectangles. Most game meshes are not boxes. A human face, a car door, a sword blade — these are curved and irregular. UV mapping for complex shapes is an art: you define **seams** on the mesh (like cut lines on a paper model), peel the surface open, and lay it flat in UV space. The result is called a **UV layout** or **UV island** arrangement.

A well-designed UV layout has:
- **Minimal distortion** — a square region of the mesh maps to a roughly square region of texture space, so the texture doesn't stretch or squash.
- **Minimal seams** — seams are placed where they're least visible (inside a collar, under an arm).
- **Efficient packing** — the UV islands fill the texture space densely, wasting as little area as possible.

Artists do this in tools like Blender (UV editor), Maya, or Substance Painter. Engines read the UV data baked into the mesh file (FBX, GLTF, etc.) and ship it straight to the GPU.

A mesh can have multiple UV channels. Channel 0 is almost always the albedo/detail map. Channel 1 is often reserved for lightmaps — pre-baked shadow data that requires a different, non-overlapping UV layout.

### Texture Sampling

When the GPU evaluates a pixel, it has a UV value like (0.37, 0.82). It multiplies by the texture dimensions — say 1024×1024 — to get a texel coordinate like (378.88, 839.68). That's not an integer. The fractional part is crucial. What do you do with it?

That decision is the **filter mode**.

#### Nearest-Neighbor Filtering

Round to the nearest texel and return it. Fast, simple, and produces the characteristic sharp pixel-art look — or ugly blocky artifacts when you zoom in on a photorealistic texture. Minecraft's textures are small and use nearest-neighbor intentionally to stay chunky. For anything meant to look smooth, it's wrong.

#### Bilinear Filtering

Take the four texels surrounding the fractional coordinate (the 2×2 neighborhood). Blend them in two stages: first blend horizontally between the left pair and the right pair, then blend those results vertically. The output is a smooth weighted average of all four. This eliminates the blocky look when you're up close (magnification). Almost every real game uses at least bilinear filtering.

#### Trilinear Filtering

Bilinear still has a problem at distance: you can see a hard visual seam as the GPU switches between mipmap levels (more on mipmaps in a moment). Trilinear filtering fixes this by blending bilinearly within *two* adjacent mipmap levels and then blending those results together based on how close the actual scale is to each level. It's slightly more expensive but eliminates the seam. Virtually all modern rendering uses trilinear as a baseline.

#### Anisotropic Filtering (AF)

When you look at a surface at a steep angle — like a road stretching into the distance — the texture footprint on screen is much wider than it is tall. Bilinear and trilinear sample a square neighborhood, which blurs in the wrong proportion for angled surfaces. **Anisotropic filtering** samples along the actual elongated footprint, up to 2×, 4×, 8×, or 16× samples. It's the single biggest visual quality improvement for textured surfaces viewed at angles. Modern GPUs handle 16xAF efficiently; most games expose it as a quality setting.

### Mipmaps: The Distance Problem

Here's the minification problem stated precisely. Suppose a 1024×1024 brick wall texture covers a 10-meter wall in your scene. When that wall is 2 meters from the camera, one texel corresponds to roughly one screen pixel — everything looks fine. When the wall is 100 meters away, the whole 10-meter wall might only occupy 64×64 pixels on screen. The GPU is now being asked to represent 1,048,576 texels with 4,096 pixels. It must throw away the vast majority of information.

With nearest-neighbor filtering, the GPU picks one arbitrary texel per pixel. From frame to frame — as the camera or geometry moves infinitesimally — a different texel might get picked. The result is violent shimmering: pixels flicker between bright mortar lines and dark brick faces. This is **minification aliasing**.

The solution is to pre-compute downsampled versions of the texture at half-resolution steps and store them alongside the original. This pyramid of progressively smaller images is called a **mipmap chain** (from the Latin *multum in parvo* — much in little). A 1024×1024 texture generates: 512×512, 256×256, 128×128, 64×64, 32×32, 16×16, 8×8, 4×4, 2×2, 1×1. The total extra storage is one-third of the original — a worthwhile trade.

At render time, the GPU computes a metric called **λ (lambda)** or the **level of detail (LOD)**, which measures how many texels map to each screen pixel. When one screen pixel covers many texels (distant surface), the GPU selects a mipmap level where the ratio is close to 1:1. Now instead of sampling one random texel from a million-texel original, it samples one texel from a correctly downsampled 64×64 version. The color is stable because the downsampled texel is already an average of many original texels. No shimmering.

The GPU calculates the mipmap LOD using the partial derivatives of the UV coordinates with respect to screen space — specifically, how much the UVs change as you step one pixel right (dU/dx, dV/dx) and one pixel down (dU/dy, dV/dy). This math happens automatically in the fragment stage; you don't compute it by hand. But knowing it exists tells you why mipmaps must be generated correctly: a wrong mipmap produces stable but wrong colors, and why you should always use trilinear filtering — otherwise you see the step between mipmap levels as a visible ring around objects.

**Mipmaps also help performance**: sampling a smaller texture hits the GPU's texture cache more efficiently. Generating mipmaps is never wasted work.

### Wrapping / Addressing Modes

What happens when UV coordinates fall outside the 0–1 range? You can tile a texture by letting it repeat, or you can clamp at the edge. The **addressing mode** (also called **wrap mode**) controls this.

- **Repeat / Tile**: UV 1.1 wraps to 0.1. Use this for tiling surfaces — stone floors, brick walls. The artist makes the texture seamlessly tileable, and you tile it across a large mesh without a giant texture.
- **Clamp to Edge**: UV values beyond 1.0 snap to the edge texel color. Use this for decals, UI elements, or any texture that should appear exactly once without repetition artifacts.
- **Mirror**: Like repeat, but every other tile is flipped. Useful for creating seamless repetition from textures that weren't designed to tile, since the seam is automatically hidden.
- **Border / Clamp to Border**: Out-of-range UVs return a fixed border color (often transparent black). Used for shadow map sampling and some post-process techniques.

You can set addressing modes independently for U and V. A trim texture might tile in U (along its length) but clamp in V (across its width).

### Map Types: Beyond Color

This is where "texture" expands into "material." A **material** in a game engine is not a single texture — it's a bundle of multiple texture maps plus numerical parameters, all consumed together by a shader to produce a final pixel color. Think of a material as a recipe: these are the ingredients (maps), this is the oven setting (shader), and the dish is the lit pixel.

```json
{
  "shader": "pbr_metallic_roughness",
  "albedoMap": "textures/crate_albedo.png",
  "normalMap": "textures/crate_normal.png",
  "roughnessMap": "textures/crate_roughness.png",
  "metallic": 0.0,
  "roughnessScale": 1.0,
  "emissiveColor": [0.0, 0.0, 0.0],
  "tiling": [2.0, 2.0]
}
```

Here are the main map types you'll encounter in a PBR (Physically Based Rendering) material workflow, which is the current industry standard:

#### Albedo / Base Color Map

The foundational color of the surface before any lighting is applied. This is what most people think of when they say "texture." In PBR, albedo should contain *no* baked-in lighting or shadows — just the raw surface color. Baking shadows into albedo breaks the lighting math when real-time lights move. Keep albedo data-clean.

#### Normal Map

A normal map encodes tiny surface bumps and scratches as direction information. Each texel stores a vector (X, Y, Z) disguised as an (R, G, B) color — where R=0.5, G=0.5, B=1.0 is a flat surface pointing straight up in tangent space. The shader reads this vector and perturbs the surface normal it uses for lighting calculations, creating the illusion of bumpy detail without adding geometry.

A surface with a normal map looks like it has thousands of dents and rivets even though the underlying mesh is completely flat. This is one of the highest-leverage tools in game art. Normal maps stored in tangent space (the most common type, with that characteristic blue-purple tint) work correctly as the mesh rotates and deforms.

#### Roughness Map

Controls how rough or smooth the surface is, affecting how it scatters light. A roughness value of 0.0 is a perfect mirror (a polished chrome sphere). A roughness value of 1.0 is fully diffuse (chalk). Real surfaces are spatially varying — a sword might be polished along the blade (low roughness) and rough near the handle wrap. The roughness map encodes this variation per-texel.

In some older pipelines you'll see a **Glossiness** map instead, which is just 1 − roughness. Same concept, inverted scale.

#### Metallic Map

In PBR, the metallic workflow separates metals from non-metals (dielectrics). A metallic value of 1.0 means the surface is conductive — its specular reflections take on the albedo color (gold looks gold in its highlights). A metallic value of 0.0 means it's a dielectric — highlights are always white. Most real surfaces are either fully metallic or fully non-metallic; values in between represent blended regions like edge wear where metal shows through paint.

#### Ambient Occlusion (AO) Map

Encodes how much ambient light each surface point receives based on its surroundings. Crevices and corners receive less ambient light and appear darker. AO is pre-baked (computed offline) and multiplied into the final color. It's not a physically correct simulation, but it dramatically sells the sense that parts of a mesh are tucked away. Unlike baked direct shadows, AO is subtle enough that it looks plausible even when real-time lights move.

#### Emission Map

Marks which parts of a surface emit light. The emissive map is added to the final color, unaffected by scene lighting. Use it for glowing screens, neon lights, magical effects.

#### Height / Displacement Map

Encodes surface height offsets. Unlike a normal map (which only fakes lighting), a displacement map can actually push vertices outward — creating real silhouette detail at the cost of needing dense geometry or tessellation. Parallax mapping is a cheap middle ground: it offsets UV coordinates based on the height map to fake depth from the viewer's perspective without moving geometry.

### Texture Atlas

A **texture atlas** is a single large texture that contains multiple smaller images packed together. Instead of binding (switching to) a separate texture for each object — which causes GPU state changes and draw call overhead — you pack many objects' textures into one atlas. Each object's UVs are remapped into the sub-region of the atlas where its textures live.

Atlases are essential in mobile and web rendering where draw calls are expensive, and they're used widely in UI systems, font rendering, and sprite animation. The downside: bleeding between neighboring atlas regions can cause visual artifacts at mipmap boundaries, so you must pad each region with a border of texels.

---

## The Workflow (copy this)

Here is the standard pipeline for getting a textured material onto a mesh in any modern engine:

1. **Author the mesh with UVs.** In your 3D tool (Blender, Maya, etc.), unwrap the mesh. Use the UV editor to lay out islands with minimal distortion, place seams in hidden areas, and pack islands to fill the UV square efficiently. Export to GLTF or FBX.

2. **Author the textures.** In Substance Painter (industry standard), Photoshop, or a similar tool, paint your albedo, normal, roughness, and metallic maps. Match resolution to the mesh's on-screen size — a hero prop might warrant 4096×4096, a background rock might be 512×512. Export all channels at the same resolution.

3. **Import into the engine.** Drop textures into the engine (Unity, Unreal, Godot, etc.). The engine will auto-generate mipmaps on import. Set the correct texture type: "Normal Map" for normal maps so the engine knows to decompress and transform it correctly; "Default" or "Color" for albedo.

4. **Create a material.** In the engine's material editor, create a new material using a PBR shader (Unity: Standard or Lit; Unreal: default Material with Metallic-Roughness; Godot: StandardMaterial3D). Plug each texture map into its corresponding slot.

5. **Set filter and wrap modes per texture.** Albedo, normal, roughness: trilinear + anisotropic, repeat (if tiling). Sprite/UI textures: bilinear or nearest, clamp.

6. **Assign the material to the mesh.** Drag the material onto the mesh renderer in the scene. Confirm the surface looks correct in the viewport under a neutral directional light.

7. **Check in-engine mipmap generation.** Most engines generate mipmaps automatically. In Unity: Texture Import Settings → Advanced → Generate Mip Maps (on by default). In Unreal: the Texture Editor shows the mip chain; LOD Bias controls forced mip offset. Verify by temporarily setting the material to "mip level visualization" or moving the camera far away — the surface should not shimmer.

8. **Profile memory.** Open the engine's texture memory viewer. Multiply width × height × bytes-per-channel × channels, then add one-third for mipmaps. A 4096×4096 RGBA8 texture is 64 MB uncompressed. Apply GPU texture compression (BCn/DXT on desktop, ASTC on mobile) — this drops it to 8–16 MB while preserving most quality.

---

## Produce the Artifact

Work through both parts of the lesson handle out loud or in writing. This is your self-check.

### Part 1: UV Mapping Explained with a Concrete Object

Pick a soda can. It's a cylinder. Imagine cutting a vertical line down the back of the can and peeling the label off in one flat strip. That strip — a rectangle with the brand artwork on it — is your texture. The cut line is the UV seam. Every point on the can's side now maps to a point on the rectangular label.

In UV space: the left edge of the rectangle (U=0) corresponds to where you made the cut. The right edge (U=1) wraps around and meets the left edge again. The bottom edge (V=0) is the base of the can, the top edge (V=1) is the lip. A point on the can at 180 degrees around from the seam maps to U=0.5. A point halfway up the side maps to V=0.5.

The top and bottom circles of the can are separate UV islands — they can't unfold without cutting — and they might be placed in the corners of the texture to use the remaining space efficiently.

Now, if the artwork were a photo of a brick wall instead of a label, you'd see bricks wrapping around the can. The geometry (cylinder) didn't change — only what the UV coordinates point to in texture space changed. That's UV mapping.

### Part 2: Why a Textured Wall Needs Mipmaps

Stand close to a brick wall in a game. Each screen pixel covers roughly one texel. The GPU samples one texel per pixel, and you see the bricks clearly. No problem.

Now walk 80 meters back (or watch the camera pull back). The wall is now tiny on screen — maybe 20 pixels tall represents a wall that's 10 meters high. The original 1024×1024 texture still has a million texels. But the screen only has room for 400 pixels of wall (20 tall × 20 wide, say). The GPU must pick one texel to represent each screen pixel, but that pixel is really "responsible for" roughly 2,500 texels of the original texture (1,000,000 ÷ 400 ≈ 2,500).

With no mipmaps and nearest-neighbor filtering, the GPU picks one random texel from those 2,500. In one frame it might pick a bright white mortar line. In the next frame (after a tiny camera rotation), the sampling alignment shifts and it picks a dark brick center. The pixel flickers between light and dark every frame: shimmer.

Mipmaps pre-solve this. At import time, the engine generates a 512×512 version (averaging every 2×2 block), then 256×256 (averaging 4×4 blocks from the original), down to 1×1. When the wall is far away, the GPU selects the mipmap level where one texel roughly equals one screen pixel — say the 32×32 version. Now each texel already represents an average of many original texels. The color is stable: that 32×32 texel has the same color every frame regardless of sub-pixel alignment. No shimmer.

With trilinear filtering, the GPU also blends between the 32×32 and 64×64 mipmap levels based on exact distance, so there's no visible hard transition as you walk toward the wall. The surface smoothly transitions between precomputed averages.

That is why mipmaps exist and why every real game uses them. The storage cost — one-third more VRAM — is trivially small compared to the aliasing disaster without them.

---

## Pitfalls

1. **Baking lighting into albedo textures.**
   Pre-baked ambient occlusion or directional shadows in an albedo map look great under one specific lighting setup. Move a real-time light and the baked shadow stays while the real shadow shifts — the surface looks wrong. Reserve albedo for raw surface color; let shaders compute all lighting.
   *Fix:* Use a separate AO map (multiplied in during shading) and keep the albedo clean. In Substance Painter, bake AO into its own channel, not into the base color.

2. **Forgetting to mark normal maps as normal maps in the engine.**
   Engines interpret "normal map" textures differently from "color" textures (the sRGB gamma curve is applied to color textures, which corrupts normal map data). If the engine treats your normal map as a color texture, lighting will look wrong — usually overly bright or incorrect specular highlights.
   *Fix:* In Unity: set Texture Type to "Normal Map." In Unreal: set the Compression Settings to "Normal Map (BC5/DXT5nm)." In Godot: enable "Normal Map" in the import settings. Always verify immediately after import by checking the shader output.

3. **UV stretching from lazy unwrapping.**
   If you skip proper UV unwrapping and just do a spherical or box projection onto an organic shape, the texture will stretch visibly — a face might have the nose stretched sideways, a character shoulder might have the texture pinched. Stretching immediately reads as "cheap" to players.
   *Fix:* Use seam-based unwrapping with even checker-pattern verification. In Blender, apply a checker texture and unwrap; any distorted checker squares reveal problem areas. Adjust the unwrap until the checkers look square everywhere.

4. **No mipmaps on tileable textures, resulting in shimmer.**
   If you accidentally disable mipmap generation — or import a texture and forget to re-enable it — you'll see aliasing at distance. This is easy to overlook in a busy scene.
   *Fix:* Always leave mipmap generation on for world-space textures. Use the engine's "mip level visualization" debug view to confirm the chain is generated. A flat purple-blue color across all distances means mipmaps are present and the correct level is selected.

5. **UV islands bleeding across atlas boundaries.**
   When you pack many objects' textures into one atlas, bilinear or trilinear sampling can "reach across" the border into a neighboring island — especially on lower mipmap levels. This causes faint colored halos or incorrect color bleeding at island edges.
   *Fix:* Add explicit padding (typically 2–4 texels of border, scaled proportionally if the atlas will have many mip levels) between islands in the atlas. Most packing tools have a "padding" or "gutter" setting. Some engines handle this automatically in lightmap baking.

6. **Texture resolution doesn't match screen coverage.**
   A 4096×4096 texture on a tiny background prop wastes VRAM and bandwidth. A 256×256 texture on a hero character that fills half the screen looks blurry.
   *Fix:* Match resolution to expected screen size at typical viewing distance. Use profiling tools to check actual texel density on screen (Unreal: "r.TextureGroupStreamingData" or the shader complexity view; Unity: the texture streaming debug overlay). Let mip streaming handle the rest.

7. **Using repeat wrapping on a non-tileable texture.**
   If an albedo map has a distinct border (like a decal or a label) and you accidentally set the wrap mode to Repeat, the border will tile across the surface, creating obvious visual errors.
   *Fix:* Clamp-to-edge for any texture meant to appear once. Reserve Repeat for intentionally seamless tiling textures. Check wrap modes whenever you see unexpected pattern repetition.

---

## Terms Used

- **Texture** — An image (grid of values) stored in GPU memory, used to add surface detail to geometry.
- **Texel** — A single element in a texture grid, analogous to a pixel in a screen image.
- **UV coordinates** — 2D coordinates (U horizontal, V vertical, both 0–1) stored per vertex that define how a texture maps onto geometry.
- **UV mapping** — The process of defining the correspondence between 3D surface positions and 2D texture positions.
- **UV layout** — The arrangement of flattened mesh regions (UV islands) within the 0–1 UV square.
- **UV island** — A contiguous, connected region of the mesh's UV layout after unwrapping.
- **Seam** — An edge on the mesh designated as a cut for UV unwrapping, visible in texture space as a boundary between islands.
- **Texture sampling** — The act of reading a texel value from a texture at a given (possibly fractional) UV coordinate.
- **Filter mode** — The algorithm used to interpolate between texels when the sample coordinate is fractional.
- **Nearest-neighbor filtering** — Rounds the UV coordinate to the nearest texel. Fast; produces blocky results.
- **Bilinear filtering** — Blends the four nearest texels for a smooth result. Standard for most textures.
- **Trilinear filtering** — Bilinear within two mipmap levels, then blends between them. Eliminates mip-level seams.
- **Anisotropic filtering (AF)** — Samples along an elongated footprint for surfaces viewed at an angle. Highest quality, modest cost.
- **Mipmap** — A pre-generated downsampled version of a texture, stored at half-resolution steps (1/2, 1/4, 1/8…). A collection of these is the mipmap chain.
- **Minification aliasing** — Shimmering or sparkling caused by many texels competing for a single screen pixel with no averaging.
- **LOD (level of detail) for textures** — The mipmap level selected based on how many texels cover a screen pixel; computed from UV partial derivatives.
- **Addressing / wrap mode** — Defines behavior when UVs exceed the 0–1 range: Repeat, Clamp, Mirror, or Border.
- **Albedo / base color map** — The raw surface color before lighting, free of baked shadows.
- **Normal map** — A texture encoding surface normal perturbations as (R,G,B) to fake bumpy micro-detail under lighting.
- **Roughness map** — Encodes surface roughness per-texel (0 = mirror, 1 = fully diffuse).
- **Metallic map** — Distinguishes conductive (metal) from non-conductive (dielectric) regions for PBR shading.
- **Ambient occlusion (AO) map** — Pre-baked estimate of how much ambient light a surface point receives.
- **Emission map** — Marks surface regions that emit light, added to final color independently of scene lighting.
- **Height / displacement map** — Encodes surface height for geometry displacement or parallax UV offsetting.
- **Material** — A bundle of texture maps plus numerical parameters consumed by a shader to produce a final lit pixel color.
- **PBR (Physically Based Rendering)** — A shading model where material parameters (roughness, metallic) correspond to real physical surface properties, producing consistent results under varied lighting.
- **Texture atlas** — A single large texture containing many smaller sub-images packed together to reduce draw calls and state changes.
- **Tangent space** — A local coordinate system on a mesh surface (tangent, bitangent, normal) that normal maps are typically encoded relative to, allowing them to work correctly as the mesh deforms or rotates.
- **Mip streaming** — Engine system that loads only the mipmap levels needed for the current view distance, conserving VRAM.

---

## Going Deeper

**Practice before moving on:**

1. Open Blender (free) and UV-unwrap a simple cylinder using the "Unwrap" operator with marked seams. Apply a checker texture and adjust the unwrap until the checkers look undistorted. Export as GLTF.

2. Import that mesh into your engine of choice. Create a basic PBR material with at least an albedo and a normal map. Find a free PBR material pack (Poly Haven at polyhaven.com is an excellent, public-domain source) and connect it to the material.

3. In the scene, place the textured mesh at various distances. Enable the engine's mip visualization mode and confirm that the correct mipmap level is selected as you move the camera. Temporarily disable mipmaps and watch the shimmer appear — then re-enable them.

4. Experiment with wrap modes: try setting a non-tileable texture to Repeat and observe the artifacts. Switch to Clamp and observe the difference.

5. Read about texture compression: understand why BC7 (desktop) and ASTC (mobile/Apple Silicon) compress 4:1 to 8:1 without visible quality loss, and why you should always compress in production.

**Recommended exploration:** The "Physically Based Rendering" book by Pharr, Jakob, and Humphreys (pbr-book.org) covers the mathematical foundations. For practical PBR workflows, Adobe's Substance documentation and Marmoset's "PBR Theory" article are accurate and freely available.

---

You now understand how geometry gets its skin. Textures are images; texels are their cells; UVs are the lookup key; filters smooth the samples; mipmaps stabilize them at distance; materials bundle multiple maps into a recipe for surface appearance.

But where do these maps actually *do* their work? The GPU reads them inside a tiny program called a **shader** — a piece of code that runs once per pixel, takes the incoming texture samples plus lighting data, and computes the final color. You've been hearing about the fragment stage since L05. In L07, we crack it open: you'll write your first shader, see how normal maps actually perturb a lighting calculation, and understand why the programmable pipeline replaced fixed-function rendering entirely. The material recipe you've been building has been pointing at shaders all along — now you'll read the code that executes it.
