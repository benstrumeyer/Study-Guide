# L08 — Making It Visible: Geometry, Surfaces, Light, and Getting Real Content In

> **Everything you see in a 3D game is three interlocking lies working perfectly together**: fake geometry, fake surfaces, and fake light — and this lesson teaches you to tell all three convincingly.

**Tier:** Advanced  ·  **Lesson handle:** Import a textured model into an engine with correct scale and orientation, hook up a PBR material from its albedo/normal/metallic-roughness maps, and light it with a directional key light plus ambient so it reads as a believable solid object.

---

## Intuition

Imagine you're staging a photo shoot for a product catalog. You have three jobs before you hit the shutter.

First, you need a **physical object** to photograph — a mug, a shoe, a watch. In 3D, that object is a mesh: a hollow shell of triangles pretending to be solid.

Second, you need to **dress the surface** — paint it, wrap it in fabric, polish it, add a logo. In 3D, that's the material and its textures. The surface doesn't actually have paint on it; the renderer is just told what paint would look like given the light hitting each spot.

Third, you need to **light the scene** — a big softbox on one side, a reflector bouncing fill light from the other, a rim light picking out the silhouette. In 3D, you place virtual lights that fake the physics of photon bouncing.

None of it is real. But when the three systems work together with internal consistency, your visual cortex accepts it completely. A Pixar film uses the same three systems as a $10 indie game — the difference is budget, talent, and iteration time, not magic.

This lesson is about how each system works under the hood, how they connect, and how to avoid the dozen mundane disasters that greet every developer who tries to import a model from the internet for the first time.

---

## What's Actually Happening

### The Mesh: A Shell of Triangles

A mesh is not a solid object. It is a collection of **vertices** — points in 3D space — connected into **triangles**. There are no diagonals, no quads at the GPU level, no solidity. Just triangles. GPUs are hardwired for triangles because a triangle is always planar (three points always define a flat plane), always convex, and trivially rasterizable. Even when your DCC tool (Blender, Maya, 3ds Max) shows you quads, it secretly splits them into two triangles before sending data to the GPU.

A simple cube has 8 unique points in space, but a mesh of a cube will typically have 24 vertices. Why? Because each face needs its own **vertex normals** and **UV coordinates** at the corners, so the corners must be duplicated — one copy per face. This is the first thing that breaks people's mental model: the vertex count you care about is not the number of geometric corners, it is the number of unique combinations of position + all other attributes needed by the renderer.

#### Vertex Attributes

Each vertex carries a bundle of data:

**Position (XYZ):** Where in local space the vertex sits. This is what transforms (from L04) operate on.

**Normal (XYZ, unit vector):** The direction "outward" from the surface at that vertex. Normals are what make lighting work. A flat-shaded mesh has normals perpendicular to each triangle face. A smooth-shaded mesh has normals averaged across adjacent triangles, so the light blends continuously and the surface reads as curved even though it's made of flat triangles. The GPU interpolates normals across a triangle's interior — this is called **Gouraud shading** for the old per-vertex model and **Phong shading** for the per-fragment interpolated version.

**UV Coordinates (ST or UV):** A 2D coordinate in the range [0,1] × [0,1] that says "this vertex corresponds to this point on the texture image." "U" runs left-right across the texture, "V" runs bottom-to-top (OpenGL convention) or top-to-bottom (DirectX/Metal convention — this flips V, which is a routine source of bugs). UVs allow the renderer to look up the correct texel for each pixel it draws.

**Tangent (XYZW):** A vector perpendicular to the normal that lies along the U direction of the UV map. Used with the normal to construct a local coordinate frame — called **tangent space** — needed for normal mapping. The W component encodes which side the bitangent is on (handedness), because mirrored UVs flip the local frame. Without correct tangents, normal maps look inverted or broken in one axis.

**Vertex Color (RGBA):** Baked-in per-vertex color. Useful for cheap ambient occlusion, blending terrain layers, or passing artist-painted masks to shaders without a texture lookup. Often ignored, occasionally incredibly useful.

#### Index Buffers

Sending all vertices down the wire is wasteful. Most vertices are shared between multiple triangles. An **index buffer** is a separate list of integers: instead of specifying three full vertex records per triangle, you say "triangle 0 uses vertices 4, 7, 2" and so on. The GPU assembles triangles by looking up indexed vertices. This typically halves or thirds your memory bandwidth. All real-time pipelines use indexed geometry.

---

### Surfaces: Materials and Shaders

A **material** is a description of how a surface interacts with light. A **shader** is the program that implements that description. In most modern engines, artists work with materials (visual parameters, texture slots) and the engine compiles those into shaders automatically.

For most of the history of real-time graphics, materials were ad-hoc: you'd specify an ambient color, a diffuse color, a specular color, and a shininess exponent (the Blinn-Phong model). This worked, but it was non-physical. An artist could paint a metal that looked like plastic, a mirror that reflected too brightly, or cloth that scattered like glass. The parameters had no physical meaning.

#### Physically Based Rendering (PBR)

Around 2012–2014 the industry converged on **PBR** — a family of shading models grounded in the physics of light scattering at surfaces. PBR doesn't simulate photons exactly (that's path tracing), but it uses physically plausible approximations that stay consistent across lighting conditions. An object lit with the sun, a studio light, or an overcast sky all look convincingly like the same object. That cross-consistency is the whole win.

The dominant PBR workflow today is the **metallic-roughness model**, used by glTF, Unity HDRP/URP, Unreal Engine, Godot 4, and most others:

**Albedo (Base Color):** The intrinsic color of the surface before any lighting is applied. For a metal, it's the color of the metal itself. For a non-metal (dielectric), it's the diffuse color. Albedo textures should be authored without baked lighting — no shadows, no highlight gradients painted by hand. Just flat material color. Albedo is stored in sRGB space (more on that below).

**Metallic:** A 0–1 value (or texture) controlling whether the surface behaves as a conductor (metal) or insulator (dielectric). Metals have nearly zero diffuse reflection and strong, tinted specular. Non-metals have strong diffuse and weak, un-tinted specular. In practice most real materials are either fully metallic (1) or fully non-metallic (0), with values in between used for blended or masked surfaces (rust over bare metal). The metallic map is stored in linear space, usually packed into a channel of a combined texture.

**Roughness:** Controls how microscopically rough the surface is. A roughness of 0 is a mirror. A roughness of 1 is totally diffuse. Roughness blurs the specular highlight. Metals go from perfect mirrors to brushed or matte. Non-metals go from glossy plastic to chalkboard. Stored in linear space, often packed with metallic.

**Normal Map:** An RGB texture encoding surface normal deviations in tangent space. Each texel says "the actual micro-geometry normal here is tilted this far from the geometric normal in X and Y." The R channel encodes X tilt, the G channel encodes Y tilt, the B channel encodes Z (usually near 1.0, pointing mostly outward). Normal maps add enormous perceived geometric detail without adding triangles. Stored in linear space, NOT sRGB — this is one of the most common import mistakes.

**Ambient Occlusion (AO) Map:** A greyscale texture encoding how occluded each point is from ambient light — caves, crevices, and corners are dark; open surfaces are bright. AO is a pre-baked approximation: the renderer hasn't simulated all the light bounces, but the artist tells it where blocked-off regions would naturally be darker. Stored in linear space. AO is multiplied against ambient light, not direct light (applying it to direct lighting is a subtle error that darkens shadows unrealistically).

**Emissive Map:** Color and intensity of self-emission. An LED, a neon sign, a lava crack. Stored in sRGB, with HDR values possible (values above 1.0 when HDR rendering is enabled).

**Height/Displacement Map:** Greyscale texture used to actually displace vertex positions (tessellation displacement) or simulate depth via parallax occlusion mapping. Less commonly encountered in real-time work but used in high-quality cinematics and terrain systems.

This is what those maps actually look like wired together on disk — a glTF material node, the metallic-roughness workflow expressed as data rather than prose:

```json
{
  "pbrMetallicRoughness": {
    "baseColorTexture": { "index": 0 },
    "metallicRoughnessTexture": { "index": 1 },
    "metallicFactor": 1.0,
    "roughnessFactor": 1.0
  },
  "normalTexture": { "index": 2 },
  "occlusionTexture": { "index": 3 },
  "emissiveFactor": [0, 0, 0]
}
```

*`metallicRoughnessTexture` packs roughness in G and metallic in B — one texture slot, two maps, per the ORM convention.*

---

### sRGB vs Linear: The Color Space Trap

Your monitor doesn't display color linearly. It applies a gamma curve so that the 8-bit value 128 looks perceptually halfway between black and white even though 128/255 ≈ 0.5 in raw numeric terms. This is sRGB encoding.

Lighting math, however, must happen in **linear space** — where physical multiplication of colors gives physically correct results. "Half the light gives half the brightness" only works in linear. In sRGB, doing math naively darkens the result.

The engine must therefore:
1. **Decode** sRGB textures to linear before doing any lighting math.
2. **Encode** the final linear result back to sRGB before displaying it (or let the hardware do it via a framebuffer flag).

If you import an albedo texture and accidentally mark it as linear (or vice versa), colors will look wrong under any light. The rule of thumb:

- **sRGB (non-linear) textures:** Albedo, emissive, any texture that stores color meant for human eyes.
- **Linear textures:** Normal maps, metallic, roughness, AO, height, any texture that stores data (vectors, scalings, masks).

Most engines let you toggle this per-texture during import. Get it wrong and you'll chase lighting artifacts for hours. Get it right and it becomes automatic.

---

### Light Types

Real-time engines provide a small vocabulary of virtual lights:

**Directional Light:** Infinitely far away. All rays are parallel. Models the sun, the moon, any source so distant its parallax is negligible. Has direction and color/intensity only — no position (or position is irrelevant). Casts parallel shadow maps. This is almost always your "key light."

**Point Light:** Radiates equally in all directions from a single point. Models a bare bulb, a candle, a muzzle flash. Intensity falls off with distance according to some attenuation function (physically: inverse square, i.e., 1/d²; most engines use a physically-based falloff with a configurable range parameter that smoothly zeroes at the edge). Casts omnidirectional shadows (cube shadow maps — expensive).

**Spot Light:** A point light with a cone restriction. Models a flashlight, a stage spotlight, a car headlight. Defined by a position, direction, inner cone angle (full intensity), and outer cone angle (fades to zero). Casts a single shadow map (cheaper than a point light's cubemap).

**Area Light:** A light that radiates from a flat surface — a rect, a disk, a tube. Far more physically realistic for soft-box style illumination. Area lights are expensive in real-time contexts; many engines approximate them via **linearly transformed cosines (LTC)** or similar analytic approximations. Area lights are central to offline rendering (cycles, path tracers) and are growing in real-time use (Lumen in Unreal, HDRP in Unity both support them).

---

### Ambient and Image-Based Lighting

Direct lights explain the bright side of an object. But the dark side of a sphere under a single point light looks pitch black, which is wrong — in reality, light bouncing off the floor and walls fills the shadow side. This is **indirect** or **ambient** lighting.

The crudest approximation is a constant ambient color — a flat ambient term added to every surface regardless of direction or occlusion. It kills pure blackness but looks flat and fake.

A dramatically better approach is **Image-Based Lighting (IBL)**. An environment map — typically a 360° HDR photograph of a real environment, or a procedurally generated sky — is pre-filtered into two lookup tables:

- **Diffuse irradiance cube:** The low-frequency integral of incoming light from all directions, used for ambient diffuse.
- **Specular radiance cube (split-sum):** Pre-filtered at multiple roughness levels, so rough surfaces sample a blurry version and smooth surfaces see a sharp reflection.

Together these give every surface in the scene a physically consistent ambient response. An object on a sunny beach should have warm fill from the sand and blue from the sky; IBL delivers this without any additional lights. In most modern engines you add a **sky light** or **environment light** component that references your HDR sky image and handles the prefiltering automatically.

---

### Real-Time vs Baked Lighting and Shadow Maps

Real-time lighting is computed every frame, which makes it expensive and limits the quality of global illumination (GI) effects — soft shadows, color bleeding, indirect bounces.

**Baked (pre-computed) lighting** offloads some or all of this to an offline process. The baker traces light paths at high quality and encodes the result into **lightmaps** — textures painted on static geometry that encode which parts are in shadow, what color spills from nearby surfaces, how bright the ambient light is in each corner. At runtime, the engine just samples the lightmap — essentially free. The cost is memory (lightmaps can be large) and the constraint that baked lighting is **static**: move a light or a static object at runtime and the baked data is wrong.

The common hybrid: bake GI for static geometry (walls, floors, terrain), use real-time direct lighting with dynamic shadows for dynamic objects (characters, vehicles, physics objects).

**Shadow maps** are how real-time shadows work. Before rendering the final frame, the engine renders the scene from the light's point of view into a depth buffer. Then, while rendering from the camera, each fragment compares its depth from the light to the stored shadow map value: if it's further away, it's in shadow. Shadow maps have resolution limits — too low a resolution gives blocky "pixelated" shadows (shadow acne, Peter Panning). Cascade shadow maps (CSM) use multiple shadow maps at different distances from the camera to balance near detail and far coverage, which is the standard approach for directional lights.

---

### Importing Models: Formats, Pitfalls, and the Chaos of Conventions

Getting geometry from a DCC tool into a game engine sounds simple. It is, in practice, a gauntlet of mismatched conventions.

**glTF 2.0 (.gltf / .glb):** The modern standard. Purpose-built for real-time delivery. Stores geometry, materials (metallic-roughness PBR), animations, and a scene hierarchy. `.gltf` is a JSON file plus separate `.bin` and texture files; `.glb` is a single binary bundle. Strongly prefer glTF for new work. Engines and web renderers all support it. The format explicitly specifies: Y-up, right-handed coordinate system, meters as the unit, Z-forward (for the default camera view), and textures in the metallic-roughness model. When a glTF file is "right," import is almost frictionless.

**FBX:** Autodesk's proprietary format. Ubiquitous because it's been the Maya/3ds Max export format for 20 years. No public specification. Import behavior varies between engines. Stores geometry, materials (though the material model is ambiguous — textures are named but their semantic role is not strictly defined), animations, and rigs. FBX can be Y-up or Z-up, can be in centimeters or meters or inches, and the coordinate axis handedness differs between exporters. FBX is reliable for animation-rig data but fragile for material hand-off.

**OBJ:** The dinosaur. A plain text format from the 1990s. Simple, universally supported, no animations, no rigging. The `.obj` file references a `.mtl` file for material data, but `.mtl` only describes the old Phong shading model — there's no standardized way to store PBR maps. OBJ uses a left-handed coordinate system (OpenGL is right-handed; engines vary). Good for a quick geometry import test; bad for anything else.

#### The Scale Problem

Different DCC tools use different default units:
- Blender: 1 unit = 1 meter
- Maya: 1 unit = 1 centimeter by default
- 3ds Max: 1 unit = 1 inch or centimeter depending on scene settings

If you export a character modeled in Maya at centimeter scale and import into Unity (which uses meters), the character will be 100× too small or the bones will be weirdly scaled. The export dialog usually has a "Unit Scale" option. glTF forces meters, which eliminates this problem when both tools honor the spec.

#### The Axis Orientation Problem

The world is not agreed on which way is "up":
- Blender, OpenGL: Y-up in camera space, but Blender's world is Z-up internally — this gets confusing.
- Unity: Y-up, left-handed coordinate system.
- Unreal: Z-up, left-handed coordinate system, with X forward.
- Godot 4: Y-up, right-handed (same as OpenGL/glTF).

When exporting from Blender to Unreal via FBX, you need to apply Blender's export rotation transform or the model will arrive lying on its back. glTF importers handle this automatically because the spec defines a canonical orientation. The engine-specific importers for glTF include the axis correction internally.

#### The Pivot Problem

The pivot point (local origin) of a mesh is wherever the modeler put it — bottom of the feet for a character, geometric center for a prop, corner for a wall piece. If the modeler left the pivot at the scene origin but the mesh is 50 units to the side, every transform you apply in the engine will orbit or scale around that distant point instead of the object's center. Fix this in the DCC tool before export, not after. In Blender: Object > Set Origin > Origin to Geometry (or Origin to 3D Cursor for deliberate pivot placement).

#### The Normal Winding Order Problem

GPUs cull **back faces** by default — they skip rendering triangles whose vertices are ordered clockwise from the camera's perspective (or counter-clockwise, depending on API convention). If a mesh imports with half its triangles appearing invisible when viewed from outside, the winding order is reversed. Often caused by applying a negative scale in the DCC tool without applying the transform, which flips handedness. Fix in the DCC tool: apply all transforms (scale -1 flips winding), or recalculate normals. In Blender: Edit Mode > Mesh > Normals > Recalculate Outside.

---

## The Workflow (copy this)

This is the concrete procedure for the lesson artifact. Follow it step by step.

**1. Prepare the model in the DCC tool (or use a known-good source)**
   - If authoring in Blender: set unit scale to Meters. Apply all transforms (Ctrl+A > All Transforms). Set the pivot to Origin to Geometry. Check that all normals face outward (Overlay > Face Orientation — blue = outward, red = inward).
   - Export as glTF 2.0 Binary (.glb). In Blender's export dialog: Y Forward, -Z Up for glTF (or use the default "glTF 2.0" preset which handles it). Include: Mesh data, Materials, Textures (embedded). Alternatively, use a pre-made asset from Khronos's glTF sample models repository or Sketchfab's free glTF downloads.

**2. Import into the engine**
   - Unity: Drag the `.glb` into the Project panel. Select the imported asset, check Inspector > Model tab: ensure Scale Factor is 1 and no incorrect axis override is set. Check the Materials tab: "Use Embedded Materials" or "Extract Materials" as appropriate. Click Apply.
   - Unreal: Use Content Browser > Import. For glTF, use File > Import Into Level or the dedicated glTF importer plugin (enabled in Plugins). For FBX: set Import Uniform Scale to 1 if the model was in meters, or 0.01 if it was in centimeters.
   - Godot 4: Drop the `.glb` into the FileSystem dock. Godot will auto-import and generate a `.import` file. Double-click the asset to open import settings if needed.

**3. Verify scale and orientation before anything else**
   - Drop the mesh into the scene. Compare it to a primitive (a 1-meter cube or a default capsule representing a person approximately 1.8 m tall). If the mesh is wildly wrong in scale, fix at import (scale factor) or at the source, not with a compensating scale on the scene object (that kicks the pivot problem down the road).
   - Confirm "up" is the engine's up axis. Walk around it in the editor viewport — if it lies on its side or is inverted, correct the export settings, not the scene transform.

**4. Set up the PBR material**
   - Create a new material in the engine (or use the one auto-generated from the glTF import).
   - Assign textures to the correct slots:
     - Albedo/Base Color → albedo texture, marked **sRGB**.
     - Normal Map → normal texture, marked **Linear** (not sRGB). Enable "Normal Map" or "Tangent Space Normal" flag in the material.
     - Metallic-Roughness → depending on the engine, this may be two separate textures or a combined texture (packed: metallic in B channel, roughness in G channel, AO in R channel — the glTF ORM packing convention). Mark **Linear**.
     - AO → either in the ORM pack (R channel) or a standalone texture, **Linear**.
   - Set metallic and roughness slider overrides to 1.0 if you're using full texture control, or adjust if you want a uniform override on top.

**5. Place a directional key light**
   - Add a directional light to the scene. Rotate it to roughly 45° down from horizontal, 45° off to one side (the classic three-quarter lighting position from painting). Set color to a warm white (slight orange-yellow tint simulates sunlight).
   - Enable shadows. Set shadow resolution to at least 1024×1024. Adjust the cascade distance or shadow bias if you see shadow acne (dark splotches on lit surfaces) or Peter Panning (shadows detached from feet).

**6. Add ambient / sky light**
   - Add a sky light or environment light referencing a simple HDR sky (most engines include a default). Set intensity low — you want it to fill the shadow side without washing out the key light's contrast.
   - Alternatively, use a solid ambient color at low intensity (0.05–0.2) if no HDR sky is available. It won't look as good, but it prevents pure-black shadows.

**7. Verify the result**
   - Orbit the camera around the model (from L07 you know how). The lit side should read clearly. The shadow side should have soft fill, not black. The specular highlight from the key light should move as you orbit. If the surface is metallic, the highlight should be tinted by the albedo color. If it's non-metallic, the specular should be white-ish regardless of albedo.
   - Flip metallic between 0 and 1 to understand the difference. Flip roughness between 0 and 1. This is the calibration exercise — you need to develop an eye for what each parameter does.

---

## Produce the Artifact

Here is the concrete self-check. You should be able to do this without referring back to notes:

**Step A — Import.** Take any glTF model with PBR textures (the Khronos "DamagedHelmet" or "SciFiHelmet" sample models are excellent choices — they include albedo, normal, metallic-roughness, and AO maps and are freely available at github.com/KhronosGroup/glTF-Sample-Assets). Import it into your engine of choice.

**Step B — Scale check.** Drop it in an empty scene next to a reference object (1m cube). Confirm it is human-relevant scale — the DamagedHelmet should be roughly the size of a human head, approximately 0.25–0.30 m across. If it imports 100× too large or small, correct the import scale now.

**Step C — Material wiring.** Open the material. Confirm each texture is assigned to its correct slot. Confirm the normal map is marked Linear/non-sRGB. Confirm the albedo is marked sRGB. If the engine auto-imported from glTF, this should already be correct — verify, don't assume.

**Step D — Key light.** Add a directional light at about 45° elevation, 45° azimuth relative to your main viewing angle. Intensity roughly 1.0 in engine-native units (adjust for your engine's scale). Enable shadows.

**Step E — Ambient.** Add a sky light or environment light at low intensity, or a plain ambient color. The shadow side of the helmet should be dark but not black — you should still be able to read surface detail there.

**Step F — Judgment check.** Orbit the camera 360° around the object. Ask: Does this look like a convincingly solid thing? Can I tell what it's made of (metal vs plastic vs cloth)? Does the specular highlight move correctly? Does the normal map add convincing surface detail without looking like a flat decal? Does the shadowed side feel filled rather than dead black?

If the answer to all of those is yes, you have completed the lesson artifact.

---

## Pitfalls

**1. Normal map looks inverted or "inside out" on one axis.**
The G channel convention differs between OpenGL (Y-up in tangent space, green = up) and DirectX (Y-down, green = down). If your normal map was authored for DirectX and your engine expects OpenGL, bumps will look like dents and vice versa. *Fix:* Flip the green channel of the normal map in your image editor, or use the engine's "Flip Green Channel" or "DirectX Normal Map" import flag. glTF specifies the OpenGL convention; most modern asset pipelines follow this, but FBX material exports often don't specify.*

**2. Albedo texture looks washed out or too dark.**
sRGB flag is wrong. If albedo is imported as Linear, it appears too bright/washed. If a linear data texture (roughness, AO) is accidentally imported as sRGB, it looks too dark and the lighting math is wrong. *Fix:* Set albedo/emissive textures to sRGB; set all data textures (normal, metallic, roughness, AO, height) to Linear.*

**3. Model imports at the wrong scale (100× too big or too small).**
Almost always a centimeter vs meter mismatch. *Fix:* Correct at import time via the scale factor (e.g., 0.01 to convert from centimeters to meters), or fix the unit scale in the DCC tool and re-export. Do not compensate with a non-uniform scene scale on the root node.*

**4. Model is lying on its side or rotated 90°.**
Axis convention mismatch between DCC tool and engine. *Fix:* In the DCC tool, set the correct export axis (Blender → glTF: Y Forward, -Z Up is the glTF spec default). For FBX imports to Unreal, set "Convert Scene" to enabled. Do not fix with a rotation on the scene root — it breaks animation retargeting and physics alignment.*

**5. Half the triangles are invisible (back-face culling eating the model).**
Negative scale was applied to the mesh in the DCC tool and not applied to the transform, flipping winding order. *Fix:* In Blender, select the object, press Ctrl+A > Apply Scale. Then recalculate normals in Edit Mode (Alt+N > Recalculate Outside). Re-export.*

**6. Shadow acne: dark bands or splotches on lit surfaces.**
The shadow map has finite precision. Surfaces shadowing themselves generate numerical self-intersection. *Fix:* Increase shadow bias (moves the shadow away from the caster's surface slightly). Too much bias causes Peter Panning — shadows appear detached from feet. Find the minimum bias that eliminates acne.*

**7. Specular is everywhere — no shape reads from the surface.**
Roughness value is too low (surface is too mirror-like) so specular dominates. *Fix:* Increase roughness. For most real-world materials, roughness is between 0.3 and 0.8. Perfect mirrors (0) and absolute chalk (1) are special cases.*

**8. The model's pivot is far from the mesh, causing strange rotation behavior.**
The modeler left the local origin at the scene center while the mesh was offset. *Fix:* Fix in the DCC tool before export: set origin to geometry. In some engines you can apply a "Center Pivot" or offset at import, but fixing at source is cleaner.*

**9. Textures appear black — nothing maps onto the surface.**
Texture paths broke on import. This commonly happens with FBX files that reference textures using absolute disk paths from the artist's machine. *Fix:* Keep textures in a folder adjacent to the FBX/glTF file. For glTF binary (.glb), textures are embedded and this is never a problem. For .gltf text format, keep the folder structure intact.*

**10. AO map is darkening direct lighting, not just ambient.**
AO is being multiplied into the full lighting equation instead of only the ambient term. *Fix:* In the material, apply AO only to the ambient/indirect light contribution. Most PBR material frameworks do this correctly by default — check that you plugged AO into the right slot (AO, not "color" or "albedo multiplier").*

---

## Terms Used

- **Mesh:** A 3D object represented as a collection of vertices connected into triangles.
- **Vertex:** A point in 3D space with associated attribute data (position, normal, UV, etc.).
- **Triangle:** The primitive unit of GPU geometry. Three vertices connected into a flat polygon.
- **Normal (vertex/face):** A unit vector describing the outward direction of a surface at a point, used for lighting calculations.
- **UV coordinates:** 2D texture coordinates assigned to each vertex, mapping the surface of a 3D mesh onto a 2D texture image.
- **Tangent:** A vertex attribute encoding the direction of increasing U across the surface; required for normal mapping.
- **Tangent space:** A local coordinate frame per surface fragment, defined by the normal, tangent, and bitangent vectors, in which normal map data is encoded.
- **Index buffer:** A GPU data structure listing integer indices into the vertex buffer to define triangle connectivity, avoiding vertex duplication.
- **Material:** A description of how a surface responds to light, expressed as parameters and texture references consumed by a shader.
- **Shader:** A GPU program that computes the color of a surface fragment or the position of a vertex.
- **PBR (Physically Based Rendering):** A family of shading models that use physically plausible approximations to keep materials consistent across lighting conditions.
- **Albedo / Base Color:** The intrinsic color of a surface, free of baked lighting.
- **Metallic map:** A texture encoding whether each surface point behaves as a conductor (metal) or insulator (dielectric).
- **Roughness map:** A texture encoding microsurface roughness; controls specular highlight spread.
- **Normal map:** An RGB texture encoding tangent-space surface normal perturbations, adding apparent geometric detail without additional triangles.
- **AO map (Ambient Occlusion):** A greyscale texture encoding pre-baked sky visibility, used to darken crevices and occluded areas in ambient light.
- **Emissive map:** A texture encoding self-emission (light radiated by the surface itself).
- **sRGB:** A perceptually-uniform encoding of color values used by monitors and color textures; must be decoded to linear before lighting math.
- **Linear color space:** The numeric space where light math is physically correct; 2× the value = 2× the brightness.
- **Directional light:** A light source with parallel rays and no position, modeling a distant source like the sun.
- **Point light:** A light radiating equally in all directions from a single position, falling off with distance.
- **Spot light:** A point light restricted to a cone.
- **Area light:** A light radiating from a surface (rect, disk, tube).
- **IBL (Image-Based Lighting):** Using a pre-filtered HDR environment map to provide physically consistent ambient and specular illumination.
- **Sky light / Environment light:** An engine component that provides IBL from an HDR panorama.
- **Shadow map:** A depth buffer rendered from the light's perspective, used to determine which fragments are in shadow.
- **Cascade shadow maps (CSM):** Multiple shadow maps at increasing distance from the camera, balancing near detail and far coverage for directional lights.
- **Baked lighting / Lightmap:** Pre-computed lighting encoded into textures applied to static geometry, enabling high-quality GI at near-zero runtime cost.
- **glTF 2.0:** An open, royalty-free 3D interchange format standardized by the Khronos Group, purpose-built for real-time delivery.
- **FBX:** Autodesk's proprietary 3D format; widely used but lacks a public specification.
- **OBJ:** A plain-text geometry format; no animation or PBR support.
- **Pivot point / Local origin:** The point in local space around which rotations and scales are applied; where the object "thinks" its center is.
- **Back-face culling:** GPU optimization that skips rendering triangles facing away from the camera.
- **Winding order:** The clockwise or counter-clockwise ordering of a triangle's vertices as seen from the camera; determines which side is the front face.
- **Shadow acne:** Self-shadowing artifacts caused by shadow map precision limits; manifests as dark bands on lit surfaces.
- **Peter Panning:** Over-biased shadows that appear detached from the caster's feet.
- **ORM texture:** A packed texture storing AO in R, Roughness in G, Metallic in B; the glTF packing convention.
- **Gouraud shading:** Per-vertex lighting, interpolated across the triangle.
- **Phong shading:** Lighting computed per fragment using interpolated normals.

---

## Going Deeper

Before moving to L09, practice the following:

- **Unwrap a mesh manually.** Open any mesh in Blender and perform a UV unwrap (U > Smart UV Project for a quick version, or mark seams and Unwrap for a controlled version). Export it and paint a simple checker texture to see how the UV mapping affects texture appearance on curved surfaces. You will immediately understand why UV seams exist and why UV stretching is a problem.

- **Compare metallic vs non-metallic under the same light.** Create two identical spheres with identical albedo colors. Set one metallic = 0, one metallic = 1. Observe the specular: one is white, one is tinted. Change roughness from 0 to 1 on both. Build an intuition for the space of PBR materials before you start authoring them at scale.

- **Try importing an FBX from a free asset site (Mixamo, TurboSquid free section).** Notice the import dialog options: scale, axis, material import. Get it wrong intentionally, then fix it. The difference between "fix at source" and "fix at scene" will be visceral.

- **Bake an AO map.** In Blender: set up a Cycles bake, choose Ambient Occlusion, bake to a UV-mapped image. Apply it in your engine. The difference between a model with and without AO under flat ambient lighting is striking — crevices pop, forms read, the object feels grounded.

- **Explore a real PBR material library.** Sites like ambientCG.com or Poly Haven distribute CC0 PBR texture sets (albedo, normal, ORM). Import one as a tileable material on a plane. This is how environment art is actually built: tiled detail textures, not unique texture per surface.

**Read:** The Khronos glTF 2.0 specification (brief, readable, the authoritative source on what the format does and doesn't define). The Filament rendering documentation (filament.dev) — Google's real-time rendering engine has exceptional explanations of its PBR model, sRGB pipeline, and IBL pre-filtering. Brian Karis's "Real Shading in Unreal Engine 4" (2013 SIGGRAPH) is the paper that codified metallic-roughness PBR for real-time; it's dense but short and still the canonical reference.

---

L08 gives you the three-layer picture of real-time 3D: geometry tells the renderer what shape is in the world; materials and textures tell it what each point on that shape is made of; lights tell it where the energy comes from. Everything visible is a product of all three layers working in concert.

L09 shifts from the visible to the kinetic. Once your assets are in the world and correctly lit, you need to move through them — and the gap between "camera moving freely" (L07) and "a character walking convincingly through a physical space" is larger than it looks. L09 digs into character controllers: the capsule collider, the velocity-based movement loop, gravity, ground detection, and the difference between a physics body and a purpose-built controller. The geometry is already there; now it becomes something you can inhabit.
