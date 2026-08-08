# L06 — From File on Disk to Living Game Object

> **The pipeline is the translator**: raw art files speak one language; the engine speaks another — the asset pipeline is everything in between.

**Tier:** Intermediate  ·  **Lesson handle:** Trace one art asset from a raw file on disk to a reusable, instanced object placed many times in a scene, in each engine's specific terms.

---

## Intuition

Imagine a car factory. A raw steel coil arrives at the loading dock — it is real steel, genuinely valuable, but it cannot drive anywhere. Workers cut it, stamp it, paint it, and weld it into door panels. Those door panels go into inventory. When the assembly line needs a door, it pulls one from inventory, bolts it to the frame, and a car rolls out. That car can be duplicated a thousand times; each copy has its own color, its own VIN, its own dents — but they all share the same door-panel blueprint.

That is the asset pipeline in a game engine.

- The **raw file on disk** (a `.png`, `.fbx`, `.wav`) is the steel coil.
- **Importing** is the stamping and painting — the engine reads the raw file and converts it into an internal, optimized representation.
- The **imported asset** sitting in the engine's project database is the door panel in inventory.
- A **prefab / scene / Blueprint** is the door-panel blueprint — a reusable template with configured defaults.
- Each **instance** placed in a level is a car rolling off the line — shares the template, carries its own overrides.

Understanding this chain lets you debug "why is my texture blurry," "why did my model import upside-down," and "why does changing one prefab update fifty enemies at once" — questions that stump beginners and waste hours.

```mermaid
flowchart TD
    A["Raw file on disk<br/>(.png, .fbx, .wav)"] --> B["Import<br/>(compression, mip maps, transcoding)"]
    B --> C["Internal engine asset<br/>+ meta/import settings file"]
    C --> D["Reusable template<br/>(Prefab / Scene / Blueprint Class)"]
    D --> E1["Instance in Scene A"]
    D --> E2["Instance in Scene B"]
    D --> E3["Instance in Scene C"]
```
*One template, many linked instances — editing the template updates every instance.*

---

## What's Actually Happening

### Step 1: The Raw File — What Lives Outside the Engine

Artists produce files in whatever tool suits them: Photoshop exports `.png` or `.psd`, Blender exports `.fbx`, `.obj`, or `.glTF`/`.glb`, Audacity exports `.wav`. These formats are designed for portability and human-readability, not for real-time rendering. A 4096×4096 PNG is a flat, uncompressed grid of RGBA bytes — beautiful, but enormous in memory and slow to sample on a GPU.

**Common raw formats you will encounter:**

| Type | Formats | Notes |
|---|---|---|
| Textures / images | PNG, JPEG, TGA, PSD, EXR | PNG is lossless and alpha-friendly; JPEG destroys alpha; EXR is HDR |
| 3D models | FBX, OBJ, glTF/GLB, DAE (Collada) | glTF is the modern open standard; FBX is ubiquitous but proprietary |
| Audio | WAV, OGG, MP3, FLAC | WAV is uncompressed; OGG is the open compressed standard |
| Fonts | TTF, OTF | Typically converted to texture atlases at import |
| Data / config | JSON, CSV, XML | Often read as text assets |

The key insight: **raw files are source material, not runtime assets**. Shipping a game with raw PNGs would work, but it would be bloated and slow.

### Step 2: Import — The Engine Reads and Converts

When you drop a file into an engine's project folder, the engine's import system wakes up. It reads the raw file and produces one or more **internal engine objects**:

- A PNG becomes a `Texture2D` object in Unity's internal database, compressed to GPU-friendly DXT/BC formats (or ASTC on mobile), with mip maps generated.
- An FBX becomes a `Mesh`, one or more `Material` references, and optionally an `AnimationClip` collection.
- A WAV becomes an `AudioClip` in Unity or a `SoundWave` in Unreal, potentially transcoded to OGG Vorbis to save space.

This conversion is not destructive — the raw file stays on disk untouched. The engine stores its internal version in a hidden cache (Unity's `Library/` folder, Unreal's `DerivedDataCache/`, Godot's `.godot/imported/` folder). If the raw file changes, the engine detects it (often via file-hash comparison) and reimports automatically.

**Import settings** are your knobs. They tell the importer how to do the conversion:

- Texture import settings: compression format, maximum resolution, whether to generate mip maps, sRGB vs linear color space, wrap mode (repeat vs clamp), filter mode (point vs bilinear vs trilinear).
- Model import settings: scale factor (crucial — FBX exporters use different unit assumptions), whether to import normals from the file or recalculate them, smoothing angle, whether to import animations, whether to generate a rig.
- Audio import settings: mono vs stereo, compression type, load type (load into memory vs stream from disk — critical for large music files).

Getting these settings right at import time is one of the most impactful optimizations available to you. A 4K texture set to "no compression" will eat 64 MB of GPU memory; the same texture compressed to BC1/DXT1 uses about 5.5 MB with minimal visible quality loss for most surfaces.

### Step 3: The Meta File — Tracking Import Settings

Every engine needs to remember how you configured the import. Each engine does this differently, but the concept is universal.

**Unity** generates a `.meta` file alongside every asset file. `rock.png.meta` contains the GUID Unity uses to reference the asset internally, and all the import settings as YAML. **These `.meta` files must be committed to version control alongside the assets they describe.** If a teammate adds `rock.png` but not `rock.png.meta`, Unity will assign it a new GUID on their machine and generate default import settings — potentially breaking every prefab that referenced it.

```yaml
# rock.png.meta
fileFormatVersion: 2
guid: 8f3a2c9e1b4d4a2eaa12ffabcf120001
TextureImporter:
  serializedVersion: 12
  mipmaps:
    enableMipMap: 1
  textureFormat: 1
  maxTextureSize: 2048
  textureShape: 0
```

**Godot** stores import settings in `.import` files (Godot 3) or inside `.godot/imported/` (Godot 4). The import metadata for each resource is a companion file next to the original. Like Unity's `.meta` files, these should be tracked in version control.

**Unreal Engine** converts source assets into its own `.uasset` binary format stored inside the project's `Content/` folder. The source file (your FBX) is typically kept outside the `Content/` directory in a `RawContent/` or `SourceArt/` folder — it is reference material, not directly used at runtime. Unreal's content browser works entirely within `Content/`, and `.uasset` files are what get committed. Unreal also maintains a `DerivedDataCache` (DDC) for compiled shader data and platform-specific conversions; this is large and usually excluded from version control, rebuilt by each developer locally or via a shared network cache.

### Step 4: The Reusable Template

An imported asset is inert — it lives in the database but does nothing. To place it in a game world, you typically build a **template** that combines a mesh, materials, scripts, and configuration into one reusable unit.

**Unity: Prefabs**

A Prefab is a saved GameObject hierarchy. You build a `RockEnemy` object in the scene — it has a `MeshRenderer` pointing to your rock mesh, a `MeshCollider`, a health script, a particle system child for debris — and then drag it from the Hierarchy into the Project panel. Unity serializes the entire hierarchy into a `.prefab` file. Now you can drag that prefab from the Project panel into any scene, as many times as you like. Each drag creates a **Prefab Instance**. Instances are linked to the Prefab source: edit the Prefab (double-click it), and all instances update. You can also apply **Overrides** to individual instances — change the health value on one enemy — without breaking the link.

Unity supports **Nested Prefabs** (a Prefab containing other Prefabs) and **Prefab Variants** (a Prefab that inherits from another and overrides specific properties, like a `HeavyRockEnemy` that is a variant of `RockEnemy` with doubled health and a different material).

**Godot: Scenes and Scene Instancing**

In Godot, the fundamental unit is not a prefab — it is a **Scene**. Everything is a scene. A scene is a tree of Nodes saved as a `.tscn` (text scene) or `.scn` (binary scene) file. Your `rock_enemy.tscn` contains a `CharacterBody3D` root, a `MeshInstance3D` child referencing your imported mesh, a `CollisionShape3D`, and an attached GDScript.

To reuse it, you **instance** the scene into another scene. In the editor, right-click in the scene tree and choose "Instantiate Child Scene," or in GDScript call `preload("res://rock_enemy.tscn").instantiate()`. Each instance is independent but references the original scene file — edit `rock_enemy.tscn` and every scene that instances it updates. Godot's approach is more uniform than Unity's: there is no special "prefab mode" — you just open the scene file, edit it, and save.

Godot also supports **Inherited Scenes**: create a new scene that inherits from `rock_enemy.tscn` and override specific properties, equivalent to Unity's Prefab Variants.

**Unreal Engine: Blueprints and UAssets**

Unreal's equivalent is the **Blueprint Class** (or plain **Actor** subclass in C++). After importing your FBX (which becomes a `StaticMesh` asset in `Content/`), you create a Blueprint Class derived from `Actor`. In the Blueprint editor you add a `StaticMeshComponent`, assign your imported mesh to it, add collision, add a variable for health, wire up damage logic in the Event Graph. Save it — you get a `BP_RockEnemy.uasset`.

Now drag `BP_RockEnemy` from the Content Browser into the Level viewport as many times as you like. Each placed copy is an **Actor instance**. Change the Blueprint's mesh and every instance updates.

Unreal distinguishes between **Static Meshes** (rigid geometry that does not animate, like rocks and crates — uses the standard import path), **Skeletal Meshes** (animated characters — requires an FBX with a skeleton and skin weights), and **Level Sequences** (cinematic animation). Each becomes its own `.uasset` type with its own import settings.

### Step 5: Instancing in the Scene — What Actually Gets Placed

When you drag a Prefab, instance a Scene, or drag a Blueprint into a level, you are not duplicating the mesh data. The engine keeps one copy of the mesh and material in memory and renders it multiple times using **instancing** (GPU instancing when available). Fifty rock enemies share one mesh upload to the GPU; the vertex shader offsets each by its own transform. This is why working with the template system is so much better than duplicating raw mesh objects: memory stays flat as instance counts grow.

### Format Deep Dive: glTF vs FBX

glTF (GL Transmission Format) deserves special attention. Developed by the Khronos Group (the same body behind OpenGL and Vulkan), glTF is the "JPEG of 3D" — an open, compact, well-specified format designed specifically for real-time delivery. A `.glb` file is a single binary bundle containing geometry, materials (using a PBR metallic-roughness model), textures, animations, and skinning data.

FBX is Autodesk's proprietary format, dominant for years because most DCC tools (Maya, 3ds Max, Blender) can export it reliably. It handles complex rigs and animations well, but its specification is not fully public, leading to subtle incompatibilities between exporters.

All three major engines import both, but the industry trend is toward glTF for real-time assets, especially for web and mobile targets. When you have a choice, prefer glTF — it is less likely to surprise you with scale or axis issues.

### The Asset Store and Marketplace Ecosystems

All three engines have official asset marketplaces where you can buy or download free assets that are pre-imported and configured for that engine.

**Unity Asset Store** (assetstore.unity.com) is one of the oldest and largest, with tens of thousands of packages covering 3D models, scripts, full project templates, shaders, and editor tools. Assets arrive as Unity Package Manager packages or legacy `.unitypackage` files — they drop directly into your project, already configured with `.meta` files.

**Unreal Marketplace** (now part of Fab.com, Epic's unified marketplace) offers Unreal-native content — `.uasset` packs that install directly into your `Content/` folder. Epic also releases high-quality free content quarterly (the "Free for the Month" program historically offered AAA-quality packs).

**Godot Asset Library** (godotengine.org/asset-library) is smaller and skews toward scripts, plugins, and demo projects rather than raw art packs, reflecting Godot's open-source, community-driven nature. Many Godot users also use assets from external sources (like Kenney.nl or itch.io) and import them manually.

Marketplace assets save enormous time but carry risks: they may target an older engine version, use naming conventions that clash with your project, or bundle unexpected dependencies. Always review the import settings — marketplace textures sometimes arrive with compression turned off.

---

## The Workflow (copy this)

This workflow walks through the complete import-to-instance loop for a single 3D prop (a wooden crate) across all three engines. Adapt the tool names to your actual engine.

**Unity Workflow**

1. Export your crate mesh from Blender as `crate.fbx` (or `crate.glb`). Ensure the export scale is set correctly — Blender's default FBX export uses 1 unit = 1 cm, but Unity treats 1 unit = 1 m. Set "Apply Scalings → FBX Units Scale" in Blender's export dialog, or plan to adjust the scale factor in Unity's import settings.
2. Drop `crate.fbx` into your Unity project's `Assets/Models/` folder (or any subfolder under `Assets/`).
3. Unity auto-imports it. Click the file in the Project panel. In the Inspector, you will see three tabs: **Model**, **Rig**, and **Animation**. On the Model tab, verify the Scale Factor — `1` is correct if you exported with proper units; `0.01` means it will appear tiny. Enable "Generate Colliders" if you want a mesh collider auto-generated (for simple shapes, prefer disabling this and adding a primitive collider manually). Click **Apply**.
4. Drag the imported mesh from the Project panel into the Scene view. It appears as a plain mesh object with no material — it will show as magenta (missing material).
5. Create a Material: right-click in the Project panel → Create → Material. Name it `CrateWood`. In the Inspector, drag your wood texture (already imported as a Texture2D) into the Albedo slot. Drag the material onto the mesh in the scene.
6. Add a Box Collider component. Add any scripts (health, interaction).
7. Drag the configured GameObject from the Hierarchy panel into the Project panel's `Assets/Prefabs/` folder. A `Crate.prefab` file appears. Delete the original scene object.
8. Drag `Crate.prefab` into the scene as many times as needed. Each is a linked instance — edit the prefab to update all of them.

**Godot Workflow**

1. Export `crate.glb` from Blender (File → Export → glTF 2.0). glTF handles Godot's coordinate system (+Y up) more cleanly than FBX.
2. Drop `crate.glb` into your Godot project's `assets/models/` folder.
3. Godot auto-imports it and creates companion files in `.godot/imported/`. Click the file in the FileSystem dock, then click the **Import** tab in the Inspector. Verify import settings: "Root Type" determines what node type is created at the root (usually `Node3D`). You can also configure material overrides here. Click **Reimport** if you change anything.
4. To use it as a scene you can instance, Godot offers an "Advanced Import Settings" dialog (right-click the `.glb` → "Advanced Import Settings"). Here you can extract materials into separate `.tres` files, making them editable independently of the mesh. You can also choose to save the import as a full scene file.
5. Create a new scene (`crate.tscn`) with a `StaticBody3D` root (for physics) or `Node3D` for a purely visual prop. Instance the imported glb as a child: click the chain-link icon in the Scene dock → "Instantiate Child Scene" → pick your `.glb`. Add a `CollisionShape3D` sibling with a `BoxShape3D`.
6. Attach a GDScript to the root node for interaction logic.
7. Save the scene as `res://scenes/props/Crate.tscn`.
8. In any other scene, right-click in the Scene dock → "Instantiate Child Scene" → pick `Crate.tscn`. Repeat as needed. Alternatively, in GDScript: `var crate_scene = preload("res://scenes/props/Crate.tscn"); var crate = crate_scene.instantiate(); add_child(crate)`.

**Unreal Engine Workflow**

1. In Unreal's Content Browser, navigate to `Content/Meshes/Props/` (create folders as needed). Click **Import** in the Content Browser toolbar, or drag the FBX directly from Windows Explorer onto the Content Browser.
2. The **FBX Import Options** dialog appears. Key settings: "Import as Skeletal Mesh" should be **off** for a rigid prop; "Auto Generate Collision" can be on for a first pass; "Import Materials" and "Import Textures" will pull in any embedded materials — convenient but can clutter your project if the FBX has many embedded materials. Click **Import All**.
3. Unreal creates `SM_Crate` (StaticMesh), plus material and texture assets if you imported them. Double-click `SM_Crate` to open the Static Mesh Editor — here you can set LODs, adjust collision geometry, and preview the mesh.
4. Right-click the `SM_Crate` asset in the Content Browser → **Create Blueprint Class Based on This**. Choose `Actor` as the parent. Save as `BP_Crate` in `Content/Blueprints/Props/`.
5. The Blueprint editor opens. The Static Mesh component is already added. In the Components panel, add a `BoxCollision` component for simpler collision. Add variables and Event Graph logic as needed.
6. Compile and save the Blueprint (Ctrl+Shift+S or the Compile button).
7. Drag `BP_Crate` from the Content Browser into the Level viewport. Place it as many times as needed. All instances reference the same Blueprint; editing the Blueprint updates all instances after you compile.

---

## Produce the Artifact

The lesson handle is: **Trace one art asset from a raw file on disk to a reusable, instanced object placed many times in a scene, in each engine's specific terms.**

To verify you own this rung, sit down and write out — on paper or in a document — the following for the engine you are working in:

1. **Name the raw file format you started with** (e.g., `character.fbx`). Where on disk does it live before it touches the engine?

2. **Name the import step.** What folder or action triggers import? What internal format does the engine produce? Where is that internal format cached? (Unity: `Library/`; Godot: `.godot/imported/`; Unreal: the `.uasset` in `Content/`)

3. **Name the import settings you touched** and explain why you set each one the way you did. At minimum: scale factor, texture compression, any mesh-specific settings.

4. **Name the meta/settings file** that persists your import choices. (Unity: `.meta` file; Godot: `.import` file or import metadata; Unreal: embedded in the `.uasset` itself.) Should it be in version control?

5. **Name the reusable template object you created** from the imported asset. (Unity: Prefab; Godot: Scene / `.tscn`; Unreal: Blueprint Class.) Where is it stored in the project?

6. **Name two concrete differences between the template and an instance** of that template in the scene. (Template is a file/database entry; instance is a live object in a specific scene at a specific position. Instances can override specific properties without detaching from the template.)

7. **Describe what happens** if you open the template and change a property — how do instances react?

If you can answer all seven from memory without looking anything up, you own this rung. If you fumble on any of them, re-read that section and run the workflow in your engine until muscle memory sets in.

---

## Pitfalls

**1. Ignoring scale on FBX export.**
The FBX format has no universal unit standard. Maya defaults to centimeters, Blender to meters (but exports in Blender units, which map to centimeters in FBX), and Unity treats 1 unit as 1 meter. Result: your character imports at 1% or 100× the expected size.

*Fix:* In Unity, set the Scale Factor in the Model import settings to correct the discrepancy — typically `0.01` if the mesh comes in tiny. Better: configure your DCC tool's FBX export to apply unit conversion before export. For new projects, prefer glTF/GLB which carries explicit unit information.

**2. Not committing `.meta` files (Unity) or `.import` files (Godot).**
A teammate adds a texture and commits it without the companion metadata file. The other teammate's editor assigns a new GUID and default import settings. Every Prefab that referenced the original asset by GUID now shows a missing reference.

*Fix:* Add a `.gitignore` rule to **include** (not exclude) `.meta` and `.import` files. The standard Unity `.gitignore` excludes `Library/` and `Temp/` but keeps `.meta` files — make sure yours does the same.

**3. Editing imported assets directly instead of the source.**
In Godot, you might try to move vertices in an imported `.glb` and find you cannot — it is a read-only import. In Unity, you might accidentally modify settings on an auto-generated material and wonder why it resets on reimport.

*Fix:* Treat imported assets as read-only. Create override materials, override scenes, or Prefab overrides that sit on top of the import. If you need to change geometry, change it in the DCC tool and re-export.

**4. Leaving textures uncompressed in production.**
Default import settings in all three engines may not apply GPU compression to every texture type. Textures imported with "no compression" can each consume 16–64 MB of GPU memory, and a single scene might have dozens.

*Fix:* Open each texture's import settings and verify a compressed format is selected (BC1/DXT1 for opaque, BC3/DXT5 for alpha, ASTC for mobile). In Unity, use the Texture Import Presets or the "Default" → "Compressed" setting and verify per-platform overrides. Use the Profiler/Memory Profiler to check actual GPU texture memory.

**5. Using one giant texture atlas from the asset store without understanding its layout.**
Asset store packs often ship with huge atlas textures covering many objects. If you use only one object from the pack, you still load the entire atlas into memory.

*Fix:* Either accept the memory cost (reasonable if you use many assets from the pack), or manually slice the atlas into per-object textures using the engine's Sprite Editor (Unity) or an external tool, then re-import.

**6. Breaking Prefab links by accident (Unity).**
You unpack a Prefab instance (right-click → "Unpack Prefab Completely") to make a quick edit. Now the instance is a disconnected GameObject — changes to the Prefab no longer propagate to it.

*Fix:* Use **Prefab Overrides** instead of unpacking. Open the Prefab in Prefab Mode (double-click) to edit the source. If you have already unpacked, re-create the connection by dragging the edited GameObject back into the Project panel as a new Prefab, then replace old instances.

**7. Importing animations into the wrong asset (Unreal).**
In Unreal, if you import a Skeletal Mesh and animations together in one FBX, Unreal may or may not correctly associate the animation with the skeleton. On re-import, you risk creating duplicate skeleton assets.

*Fix:* Import the Skeletal Mesh first (just the mesh and skeleton, no animation). Then import animations separately, pointing them at the existing Skeleton asset in the import dialog. This keeps your asset graph clean and avoids skeleton duplication.

**8. Forgetting to set Audio to "Stream" for long music files.**
By default, Unity loads audio clips entirely into RAM. A 5-minute music track at high quality is tens of megabytes sitting in memory even when not playing.

*Fix:* For music and ambient tracks (anything over ~5 seconds that is not a short repeating sound effect), set the Load Type to "Streaming" in the AudioClip import settings. Short sound effects should remain "Decompress on Load" or "Compressed in Memory" for low-latency playback.

---

## Terms Used

- **Asset pipeline**: The full chain from raw source file → engine import → configured template → scene instance. Every step is part of the pipeline.
- **Raw file**: The source art file produced by a DCC tool — PNG, FBX, WAV, etc. It is not used directly at runtime; it is the input to the import step.
- **Import / reimport**: The process by which the engine reads a raw file and converts it into an internal engine representation. Reimport runs whenever the source file changes or import settings are modified.
- **Import settings**: Knobs that control how the importer does its work — compression, scale, mip map generation, audio load type, etc.
- **Mip maps**: A pre-computed sequence of progressively smaller versions of a texture (full size, half size, quarter size, ...). The GPU selects the appropriate level based on how far the surface is from the camera, reducing aliasing and improving sampling performance.
- **GPU texture compression**: A lossy compression format (DXT/BC on desktop, ASTC on mobile, ETC on older Android) that keeps textures compressed in GPU memory, not just on disk. Dramatically reduces VRAM usage with usually acceptable quality loss.
- **Meta file** (Unity): A YAML sidecar file (`.meta`) that stores the GUID and import settings for every asset in a Unity project. Must be tracked in version control.
- **DerivedDataCache (DDC)** (Unreal): Unreal's local cache of compiled, platform-specific asset data (shaders, compressed textures). Large, usually excluded from version control and rebuilt locally or shared via a network DDC.
- **Prefab** (Unity): A saved, reusable GameObject hierarchy stored as a `.prefab` file. Instances placed in scenes are linked to the Prefab source and update when it changes.
- **Prefab Instance**: A copy of a Prefab placed in a scene. It is linked to the Prefab source but can carry per-instance overrides.
- **Prefab Override**: A property value on a Prefab Instance that differs from the Prefab source. Shown in bold in the Unity Inspector. Applying an override pushes it back to the source; reverting discards it.
- **Prefab Variant** (Unity): A Prefab that inherits from another Prefab and overrides specific properties — like subclassing but for GameObjects.
- **Scene** (Godot): A tree of Nodes saved to a `.tscn` file. In Godot, scenes are the universal unit of reuse — everything from a single button to an entire level is a scene.
- **Scene instancing** (Godot): Placing a saved scene into another scene as a child branch. The instance is linked to the source `.tscn` file and updates when the source is edited.
- **Blueprint Class** (Unreal): A visual-scripting asset derived from a C++ Actor class. Contains components, variables, and event graph logic. The primary way designers create gameplay objects in Unreal without writing C++.
- **StaticMesh** (Unreal): An Unreal asset type for rigid (non-animating) geometry — furniture, props, terrain pieces. Stored as a `.uasset`.
- **SkeletalMesh** (Unreal): An Unreal asset type for geometry bound to a skeleton for animation — characters, creatures.
- **FBX**: Autodesk's proprietary 3D interchange format. Widely supported but not fully open; common source of scale and axis issues.
- **glTF / GLB**: An open 3D format from the Khronos Group designed for real-time delivery. GLB is the single-binary variant. Growing standard for game assets.
- **GPU instancing**: A rendering technique where the GPU draws many copies of the same mesh in a single draw call, with per-instance data (transform, color) passed as a buffer. The engine's template systems (Prefab, Scene, Blueprint) enable this automatically when many identical objects are present.
- **Asset Store / Marketplace**: The engine's official storefront for pre-built assets, tools, and templates. Unity Asset Store, Unreal's Fab.com, and Godot's Asset Library.
- **uasset**: Unreal's binary asset file format. Every imported or created asset in Unreal lives in `Content/` as a `.uasset` file.

---

## Going Deeper

**Practice before moving on:**

1. Import a mesh, a texture, and an audio file into your engine of choice. Deliberately set the texture compression wrong (no compression), look at the memory usage in the engine's profiler, then fix it. Notice the difference in memory cost.
2. Create a Prefab / Scene / Blueprint and place it fifty times in a scene. Then edit the template and watch all instances update simultaneously. This experience is worth a thousand words.
3. Break and repair a Prefab link (Unity) or inherited scene (Godot) intentionally, so you recognize the warning signs in real projects.
4. Open any free asset store pack in your engine and trace where the imported assets ended up — find the `.meta` files, the `Library/` entries, or the `.uasset` files. Understand what the marketplace actually delivered.
5. Export the same simple mesh in both FBX and glTF format from Blender. Import both into your engine. Note any differences in scale, axis, or material translation.

**For deeper reading:**

- Unity's official manual sections on "Importing Assets" and "Prefabs" are thorough and well-maintained.
- Unreal's "Working with Content" documentation covers the FBX import pipeline in exhaustive detail, including skeleton and animation gotchas.
- The glTF specification (khronos.org/gltf) is readable and illuminating — understanding the format helps you debug import issues.
- For texture compression, the ARM Mali GPU guide on ASTC and NVIDIA's BC format guide explain the tradeoffs between compression ratio, quality, and GPU compatibility.

**Bridge to L07 — Runtime Systems:**

You now understand how assets move from disk into engine memory and how they become reusable, instanced objects. But once fifty crate instances exist in your scene and the game starts running, what actually happens? The renderer needs to decide which crates are visible, cull the ones behind walls, sort them by material to minimize draw call overhead, and light them correctly. The physics engine needs to integrate their colliders into a broadphase structure so they can participate in fast collision queries. The audio system needs to stream your music without hiccupping. These are **runtime systems** — the perpetual machinery that runs every frame while the player is playing. L07 opens the hood on rendering, physics, and the 2D-versus-3D divide: the things your carefully-imported assets actually run through.
