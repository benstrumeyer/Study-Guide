# L07 — What the Renderer Eats: Sprites, Meshes, Textures, and Assets

> **The renderer is a printing press, not a paintbrush**: everything it draws must first be cut, folded, and fed to it in exactly the right shape.

**Tier:** Advanced  ·  **Lesson handle:** Explain what a sprite sheet is and why packing art into one texture helps performance, and describe the difference between a 2D sprite and a 3D object built from a mesh plus a texture.

---

## Intuition

Picture a restaurant kitchen at dinner rush. Every dish that goes out has to come from *somewhere* — the pantry, the walk-in cooler, the prep station. The chef doesn't grow vegetables mid-service. Everything is prepped, portioned, and stored in standardized containers so the line cooks can grab what they need without interrupting the rhythm.

The GPU is that kitchen. It runs at blistering speed — hundreds of millions of operations per second — but it can only cook what has already been prepped and staged in the right format. If you show up with a raw, unsorted bag of produce and ask the chef to deal with it, everything grinds to a halt.

"What the renderer eats" is prep work: converting your raw art files (PNGs, FBX models, audio clips) into the specific data structures the GPU actually consumes — textures, vertex buffers, index buffers — and doing it efficiently enough that nothing stalls the sixty-per-second rhythm you locked in during L06.

This lesson is about that prep work. By the end you will understand what a sprite is, why artists pack many sprites into a single image, what a mesh is and how it relates to a texture, and how all this material travels from a hard drive into a running game. You will also get your first look at the idea of a draw call, which is one of the most important performance levers you will ever touch.

---

## What's Actually Happening

### Pixels All the Way Down

At the deepest level, a GPU renders by coloring pixels on a screen. That is literally all it does. Every frame, it runs a program (called a shader) that takes some inputs and outputs a color for each pixel it is responsible for. The art of game graphics is the art of feeding that program the right inputs in the right shape.

The two most important input shapes are **textures** and **meshes**. Everything else in this lesson is either a container for one of those two things or a strategy for managing them efficiently.

### Textures: Photographs the GPU Can Sample

A texture is just a grid of color data that lives in GPU memory. Think of it as a photograph that the GPU can look up arbitrary pixels from during rendering. Your PNG sits on disk; a texture is what you get after you upload that PNG to the GPU in a format it can actually read quickly.

GPU texture formats are not the same as PNG or JPEG. They use block-compressed encodings — names like DXT1, DXT5, BC7, ASTC, ETC2 — that are designed for *random access* at runtime, not for file size the way JPEG is. A JPEG compresses whole regions into a stream you have to decode sequentially. A block-compressed texture compresses small fixed-size blocks (usually 4×4 pixels) independently, so the GPU can jump to any block and decode it instantly. Most engines handle this conversion automatically during the asset pipeline (more on that soon), but it is important to know the conversion happens.

One critical property: GPU texture dimensions have historically needed to be powers of two — 64, 128, 256, 512, 1024, 2048, and so on. Modern hardware and APIs (Direct3D 11+, OpenGL 3.x+, Vulkan, Metal) do support non-power-of-two textures, but you will still encounter power-of-two requirements in mipmapping, atlas packing tools, and certain mobile GPU constraints. When in doubt, keep your texture dimensions as powers of two.

A texture also has **mipmaps**: pre-generated, progressively halved-size copies of itself. A 512×512 texture gets a 256×256 mip, a 128×128 mip, and so on down to 1×1. When an object is far away and a pixel covers a large region of the texture, the GPU samples a smaller mip level instead of blurring together hundreds of full-resolution texels by hand. Mipmaps are the reason textures look clean in the distance instead of shimmering with aliasing noise. They cost roughly 33% extra memory (the sum of a geometric series), which is almost always worth it.

### Sprites: Textures with a Rectangle

In 2D games, a **sprite** is conceptually just a rectangle that says "draw this region of this texture here on screen." That is the whole thing. The rectangle has a position, an optional rotation, an optional scale, and a source rectangle inside the texture that selects which pixels to display.

Engines represent this in different ways — Godot has a `Sprite2D` node, Unity has a `SpriteRenderer` component — but underneath they all do the same thing: emit a tiny quad (two triangles forming a rectangle) to the GPU and say "texture these four corners with those four UV coordinates." The GPU rasterizes the quad and samples the texture at each pixel.

Notice the word "UV coordinates" just snuck in. Let's deal with that now.

### UV Mapping: Where on the Texture?

Any surface — a quad, a face of a 3D model, anything — needs to know which part of the texture to show. UV mapping is the system for specifying this.

The letters U and V are just names for the two axes of texture space (we use U and V instead of X and Y to avoid confusion with screen space and world space). U runs horizontally across the texture, V runs vertically. Both go from 0.0 at one edge to 1.0 at the other, regardless of the actual pixel dimensions. So UV coordinate (0.5, 0.5) always means "the exact center of the texture," whether the texture is 64×64 or 4096×4096.

Every vertex of a mesh has a UV coordinate attached to it. The GPU interpolates those coordinates across the triangle and samples the texture at each interpolated position to get the color for each pixel. For a 2D sprite, the four vertices of the quad get UV coordinates like (0,0), (1,0), (1,1), (0,1) if you want the whole texture, or tighter coordinates if you only want a sub-region.

For a 3D model, UV mapping is more interesting. An artist "unwraps" the 3D surface — imagine cutting a cardboard box along its edges and folding it flat — and lays it out in UV space. The texture is then painted to match this unwrapped layout. When the GPU applies the texture to the 3D model, it uses those UV coordinates to pull the right color from the right region. We will visit this concept again but lightly for now; full UV unwrapping is a 3D art skill that goes deep.

### Sprite Sheets and Texture Atlases: The Bulk Buy

Now for the central performance insight of this lesson.

Imagine your game has 200 unique sprites: characters, enemies, coins, tiles, UI elements. The naïve approach is to store each one as a separate image file and load each one as a separate texture. This works. It also quietly destroys your performance in two ways.

**Way one: draw call overhead.** Every time the renderer draws something with a *different* texture than the previous draw, it has to stop, tell the GPU "swap to this new texture," and then continue. That stop-and-tell is called a **state change**, and it is expensive because it interrupts the GPU's pipeline. If you have 200 objects using 200 different textures, you have up to 200 texture switches per frame. At 60 frames per second that is 12,000 texture switches per second. Modern GPUs are fast, but this overhead adds up, especially on mobile hardware where the GPU-to-CPU communication channel is narrow.

**Way two: memory overhead.** Every texture you create on the GPU has a minimum alignment cost. A 16×16 icon might cost nearly as much GPU memory overhead as a 256×256 block because of how texture memory is allocated and padded.

The solution is the **sprite sheet** — also called a **texture atlas**. You take all 200 of your sprites and pack them into a single large image, like fitting puzzle pieces onto a sheet. Now the GPU loads *one* texture. The renderer tracks which rectangle inside that texture corresponds to which sprite. When it draws a coin sprite, it uses UV coordinates that point to the coin's region within the atlas. When it draws the player character, different UV coordinates point to the character's region — but it is still the same texture bound to the GPU.

When multiple sprites share the same texture, the renderer can batch their draw calls together — it groups them, issues a single command to the GPU with geometry for all of them, and the GPU renders them in one shot. This batching is one of the biggest single-frame wins in 2D game development. You might go from 200 draw calls to 3 or 4, which is a dramatic reduction in CPU overhead.

Practically: tools like TexturePacker, Unity's Sprite Atlas, Godot's built-in import atlas option, and libGDX's `TexturePacker` CLI all automate the packing. You feed them a folder of source images, they produce a single large PNG and a data file (JSON or XML) describing where each named sprite lives inside it. At runtime, your engine reads that data file to know the UV rectangle for each sprite.

```json
{
  "frames": {
    "coin_00":      { "frame": { "x": 0,  "y": 0,  "w": 32, "h": 32 } },
    "coin_01":      { "frame": { "x": 32, "y": 0,  "w": 32, "h": 32 } },
    "player_idle":  { "frame": { "x": 0,  "y": 32, "w": 48, "h": 48 } }
  },
  "meta": { "image": "atlas.png", "size": { "w": 256, "h": 256 } }
}
```

One thing to keep in mind: sprites that are never on screen at the same time should ideally live in *different* atlases. If your character sprites and your UI elements are in the same atlas, you load that atlas even when only the UI is visible. Grouping by "what is visible together" is the practical atlas strategy.

### Animation Frames: Time Slices in the Atlas

Sprite animation is just cycling through a sequence of frames. Each frame is a sub-region of the sprite sheet. A walking character might have 8 frames, each 64×64 pixels, arranged in a row. Your animation system advances an index at a chosen frame rate — say 12 frames per second — and the renderer draws the current frame's UV region.

This is the "flipbook" model of 2D animation. It is simple, predictable, and extremely cache-friendly because all the frames live in the same texture. The GPU never has to swap textures mid-animation.

The alternative is **skeletal animation**, where a character is built from separately drawn body parts and a skeleton deforms them. This trades texture simplicity for smoother motion with fewer frames stored, and it is widely used in modern 2D games (Spine, DragonBones). But the flipbook model is the correct starting point and is still heavily used in pixel art games.

### Meshes: Geometry for the GPU

Now let's step into three dimensions — and also explain what is really happening underneath 2D sprites.

A **mesh** is a collection of **vertices** and **triangles** that describes the shape of an object.

A **vertex** is a point in 3D space. It has a position (X, Y, Z), but it can also carry extra data: a normal vector (which direction the surface faces at that point, used for lighting), a UV coordinate (where on the texture to sample), a color, and other attributes depending on your shaders.

A **triangle** is defined by three vertex indices. The GPU only knows how to rasterize triangles — every other shape is decomposed into triangles before the GPU sees it. A quad is two triangles. A circle approximation is many triangles arranged like pizza slices. A detailed character model might have tens of thousands of triangles.

The mesh data lives in two buffers on the GPU:

- **Vertex buffer**: an array of vertex records (position, normal, UV, etc.)
- **Index buffer**: an array of integer indices into the vertex buffer, taken three at a time to define triangles

When the GPU draws a mesh, it reads these buffers, runs the vertex shader on each vertex (to transform it from local space into screen space), then rasterizes each triangle, running the fragment shader on each pixel to produce a color. The fragment shader samples the texture using the interpolated UV coordinates to determine that color.

A 2D sprite is just a mesh that happens to be a flat quad (two triangles, four vertices) with UV coordinates pointing into a texture atlas. There is nothing magical about 2D — the same machinery runs. The camera is set to an orthographic projection so there is no perspective distortion, and the quad is aligned with the screen, but the GPU pipeline is identical.

```c
// A screen-aligned quad: 4 vertices, each position (x,y,z) + UV (u,v)
float vertices[] = {
    // x,     y,     z,    u,    v
    -0.5f, -0.5f,  0.0f,  0.0f, 0.0f,  // bottom-left
     0.5f, -0.5f,  0.0f,  1.0f, 0.0f,  // bottom-right
     0.5f,  0.5f,  0.0f,  1.0f, 1.0f,  // top-right
    -0.5f,  0.5f,  0.0f,  0.0f, 1.0f,  // top-left
};
unsigned int indices[] = { 0, 1, 2, 2, 3, 0 };  // two triangles
```

### 2D Sprite vs. 3D Mesh + Texture

Here is the clean distinction the lesson handle asks for:

A **2D sprite** is a flat rectangle (a two-triangle quad) with UV coordinates that point to a region of a texture. The renderer draws it at a fixed Z position (or the Z value is irrelevant because the camera is orthographic). The "shape" of the object is the artwork itself — the silhouette is created by making pixels transparent where you don't want them, not by actual geometry.

A **3D object** has a **mesh** that describes its actual shape in three dimensions: all the bumps, curves, and concavities of a character, a rock, a spaceship. The mesh has proper 3D vertices that can be rotated, lit from any direction, and viewed from any angle. The **texture** is applied to that mesh via UV coordinates, wrapping a painted image across the surface. Lighting calculations use the vertex normals to darken faces pointing away from lights and brighten faces pointing toward them.

So: a 2D sprite is artwork doing the work of shape. A 3D object is geometry doing the work of shape, with artwork filling in the surface detail.

This distinction matters for several reasons:

- **Rendering cost**: 3D meshes can have many more triangles than a 2D sprite's 2, so complex scenes require triangle budget management.
- **Lighting**: 3D meshes can receive real dynamic lighting naturally; 2D sprites typically require special tricks (normal maps, 2.5D techniques) to simulate depth lighting.
- **View flexibility**: a 3D mesh looks correct from any angle; a 2D sprite must be redrawn or replaced for different viewing angles.
- **Art pipeline complexity**: 3D requires modeling, UV unwrapping, and sometimes rigging; 2D sprite art is self-contained.

Many modern games blur this line. "2.5D" games use 3D geometry rendered from a fixed camera angle. "2D" games built in 3D engines (like many Unity and Godot games) use flat quads for sprites but benefit from 3D lighting. Understanding the underlying mechanism lets you reason about these hybrids clearly.

### Draw Calls: The First Look

A **draw call** is a command from the CPU to the GPU saying "render this set of triangles now." Each draw call carries with it the current state: which mesh, which texture, which shader, which transformation matrix. The GPU executes the draw call and produces pixels.

Draw calls have overhead. The CPU must package the command, validate state, communicate across the bus, and the GPU driver must process it. Issuing thousands of draw calls per frame — even if each one is tiny — can bottleneck the CPU before the GPU even breaks a sweat. This is the "draw call problem."

Sprite batching is the most common solution in 2D: group all quads that share the same texture into a single draw call with a large vertex buffer containing all their combined geometry. One draw call, hundreds of sprites rendered. This is why the texture atlas matters so much — batching only works if the sprites share a texture.

In 3D, techniques like instancing (one draw call for many copies of the same mesh), static batching (combining static geometry into a single mesh), and GPU-driven rendering (the GPU decides what to draw) are used to keep draw call counts manageable. We will touch on some of these in later rungs; for now, file away that "fewer draw calls = faster" is a useful heuristic, and that sharing textures is the key lever in 2D.

### The Asset Pipeline: From File to GPU

You draw a sprite in Aseprite. You export it as a PNG. The player launches your game. Somewhere between "PNG on disk" and "pixels on screen" a lot happens. That journey is the **asset pipeline**.

In a minimal, bare-metal setup the pipeline is manual:

1. Load the PNG bytes from disk using your platform's file I/O.
2. Decode the PNG into raw RGBA pixel data (a library like `stb_image` does this in C/C++; engines handle it automatically).
3. Upload the raw pixel data to the GPU as a texture (via OpenGL's `glTexImage2D`, Vulkan's buffer-to-image copy, Metal's `replaceRegion`, etc.).
4. Optionally generate mipmaps.
5. Store a handle (a texture ID or object reference) so your rendering code can refer to it.

In a production engine, the pipeline is more sophisticated:

**At build time (offline pipeline)**: The raw source asset is processed into an engine-specific format. Unity converts PNGs to its `.asset` format with compression settings applied. Unreal converts textures to `.uasset` with DXT/BC7/ASTC compression chosen for the target platform. Godot imports PNGs into its internal cache with configurable compression. The offline step can be slow and CPU-intensive because compression algorithms like BC7 are computationally expensive to *encode* (though trivial to *decode* on GPU). You pay that cost once at build time, not at runtime.

**At runtime (online pipeline)**: The engine loads the pre-processed, compressed texture data from disk. Because it is already in GPU-ready format, loading is fast: allocate GPU memory, copy the bytes. No decode step needed for block-compressed formats.

**Streaming**: Large worlds cannot fit all their textures in GPU memory simultaneously. Streaming systems (Unreal's Mip Streaming, Unity's addressable asset system) load and unload texture mip levels or entire assets as the player moves through the world. A distant mountain might have only its lowest mip level loaded; as you approach, higher mip levels stream in. Implementing a streaming system from scratch is deep work; the important thing at your level is knowing it exists and why it is necessary.

**Asset references and handles**: Engines typically give you an indirect reference to an asset — a path string, an asset ID, a handle — rather than the raw GPU object directly. This allows the engine to manage loading, unloading, and reloading without the rest of your code caring. When you ask for a texture by name, the engine may already have it cached from a previous load, so it returns the cached version instead of loading it again. Reference counting ensures textures are unloaded only when nothing is using them.

### Asset Loading in Practice

A common mistake for beginners is loading assets inside the game loop — calling `LoadTexture("enemy.png")` every frame. This causes a disk read and a GPU upload on every frame, which is catastrophically slow. Load your assets once, at startup or at scene load time, store the results, and reuse them.

Many engines provide a dedicated loading screen or async loading API for this reason. You kick off all asset loads before the game loop starts, show a progress bar while they complete, and only enter gameplay once everything is resident in memory.

Another common mistake: loading the same asset multiple times from different parts of the code, ending up with duplicate textures consuming GPU memory. Use a central asset registry or the engine's built-in asset management to ensure each asset is loaded once and shared.

---

## The Workflow (copy this)

This procedure walks you through understanding the asset pipeline by tracing a single sprite from file to screen. Do this whenever you start working with a new engine or framework.

1. **Draw or download a small sprite sheet.** A 256×256 PNG with four 64×64 animation frames arranged in a row is ideal. Save it as `character.png`.

2. **Examine the raw file.** Open it in an image editor. Note the pixel dimensions. Count how many frames fit and what their pixel offsets are. Write these numbers down: frame width, frame height, number of frames, frames per row.

3. **Import it into your engine.** In Unity: drag into the Project panel, set Texture Type to "Sprite (2D and UI)", Sprite Mode to "Multiple", then open the Sprite Editor to slice it. In Godot: import as a Texture2D, then use an AtlasTexture or AnimatedSprite2D with a SpriteFrames resource. In a custom setup: load the PNG with stb_image, upload to GPU, create a struct that records the frame rectangle offsets.

4. **Verify the import settings.** Check: Is compression appropriate for your target platform? Are mipmaps enabled or disabled? (For pixel art, disable mipmaps or use nearest-neighbor filtering to avoid blurring.) Is the filter mode set to Point/Nearest for pixel art or Bilinear/Linear for smooth art?

5. **Create a sprite object in the scene.** Position it. Assign the texture/sprite sheet. Set frame 0 as the starting frame.

6. **Write animation code.** Advance a frame counter every N milliseconds (or use the engine's animation player). Clamp it to 0..numFrames-1, cycling with modulo. On each frame, update the sprite's source rectangle.

7. **Profile draw calls.** Open your engine's frame debugger or profiler. Find where your sprite is being drawn. Note how many draw calls it costs. Then duplicate the sprite 100 times and check again. If draw calls scale with sprite count, you are not batching. Investigate atlas grouping and batching settings.

8. **Verify texture memory.** Most GPU profilers (RenderDoc, Xcode's GPU Frame Capture, Unity's Memory Profiler) will show you your loaded textures and their GPU memory cost. Check that your PNG was compressed into a block format, not stored as raw RGBA.

---

## Produce the Artifact

The lesson handle asks you to do two things: (1) explain sprite sheets and their performance benefit, and (2) explain the difference between a 2D sprite and a 3D mesh with a texture.

Practice saying the following out loud or writing it without notes. Then check yourself against the full lesson.

---

**On sprite sheets:**

A sprite sheet (or texture atlas) is a single large image that contains many individual sprites packed together. Instead of loading each sprite as its own texture — which would force the GPU to switch textures between every draw — all sprites that share an atlas share a single texture. This has two benefits.

First, it enables **batching**: when multiple objects use the same texture, the renderer can combine their geometry into a single draw call rather than issuing one draw call per object. Fewer draw calls means less CPU-to-GPU communication overhead per frame, which is one of the most common bottlenecks in 2D rendering.

Second, it reduces **memory overhead**: a single large texture is more memory-efficient than many small textures, because GPU texture memory has alignment and bookkeeping costs per allocation, and block compression works more effectively on larger images.

The renderer knows which region of the atlas to use for each sprite by storing the UV coordinates of each sprite's rectangle within the atlas — either as pixel offsets (converted to UV at runtime) or as pre-computed UV values.

---

**On 2D sprite vs. 3D mesh+texture:**

A 2D sprite is a flat rectangle — literally two triangles — with UV coordinates that map to a region of a texture. Its apparent shape (silhouette, detail) is entirely encoded in the artwork: transparent pixels give it a non-rectangular silhouette. There is no actual 3D geometry describing the character's body; it is a painting held up in front of the camera.

A 3D object consists of two distinct pieces: a **mesh**, which is the geometry (a collection of vertices in 3D space, connected into triangles to describe the object's actual shape — its bumps, curves, and contours), and a **texture**, which is a 2D image applied to that surface via UV coordinates. The GPU renders the mesh by processing each vertex through a vertex shader to place it correctly in screen space, then rasterizes the triangles and samples the texture at each pixel using the interpolated UV coordinates.

The key difference: in a 2D sprite, the shape is the artwork. In a 3D object, the shape is geometry and the artwork is a surface coating. This is why 3D objects can be lit from any angle and viewed from any direction and look correct, while 2D sprites look flat when lighting or viewpoint changes in ways the artwork did not anticipate.

---

If you can explain both of those clearly and accurately, you own this rung.

---

## Pitfalls

1. **Loading assets inside the game loop.**
*Fix:* Load all textures and meshes once at startup or scene-load time. Store the result (a texture handle, a sprite reference) in a variable and reuse it every frame.

2. **Disabling batching by using many small separate textures.**
*Fix:* Pack sprites that appear together into a shared atlas. Use your engine's sprite atlas or batching tools. Verify the result in the frame debugger — you should see draw calls stay flat as you add more sprites from the same atlas.

3. **Using bilinear filtering on pixel art.**
*Fix:* Set the texture filter mode to Point or Nearest for pixel art. Bilinear filtering blurs pixels together, destroying the crisp look. Most engines default to bilinear, so this is an easy import setting to miss.

4. **Forgetting to compress textures.**
*Fix:* Check your engine's texture import settings. Raw RGBA textures use 4 bytes per pixel. A 1024×1024 texture is 4 MB uncompressed. BC1/DXT1 reduces that to about 0.5 MB; BC7 reduces it to about 1 MB with much better quality. Always use block compression for anything that is not a one-off UI element.

5. **Packing unrelated sprites into the same atlas.**
*Fix:* Group sprites by "what appears on screen together." Character sprites that never appear on the title screen should not share an atlas with title screen art — you would be loading the whole atlas even when only one half of it is visible.

6. **Storing mipmaps for pixel art.**
*Fix:* Disable mipmaps for pixel art textures. Mipmaps were designed for smooth photographic textures viewed at varying distances. For pixel art at fixed zoom levels they waste memory and can introduce blurring at lower mip levels.

7. **Assuming UV coordinates are pixel offsets.**
*Fix:* UV coordinates are always normalized to the 0.0–1.0 range. To convert a pixel offset `(px, py)` in a texture of size `(w, h)` to UV coordinates: `u = px / w`, `v = py / h`. Many beginners hard-code pixel values and then break when the texture is resized.

8. **Creating a new mesh or geometry object every frame.**
*Fix:* For dynamic geometry (like a particle system or a procedurally generated sprite batch), pre-allocate a vertex buffer of maximum size and write into it each frame via mapping/updating. Creating and destroying GPU resources every frame is expensive and will cause stutters.

---

## Terms Used

- **Texture**: A grid of color data stored in GPU memory, sampled by shaders at runtime. Distinct from an image file on disk; it is the GPU-side representation after upload and optional compression.
- **Mipmap**: A pre-generated, halved-size copy of a texture stored alongside the original. The GPU selects the appropriate mip level based on how large the textured surface appears on screen, trading quality for speed and reduced aliasing.
- **Block compression (DXT/BC/ASTC/ETC2)**: GPU-native texture compression formats that compress fixed-size pixel blocks independently, allowing the GPU to decode any block in constant time. Reduces memory usage by 4–8× compared to raw RGBA.
- **Sprite**: In 2D games, a flat rectangular quad rendered with a texture or sub-region of a texture atlas. The visual shape is encoded in the artwork rather than in geometry.
- **Sprite sheet / Texture atlas**: A single large texture that contains many individual sprites or textures packed together, enabling batching and reducing GPU texture switches.
- **UV coordinates**: Normalized coordinates (0.0–1.0 in both axes) that map a point on a surface to a point in texture space. U is horizontal, V is vertical on the texture.
- **Animation frame**: One of a sequence of sprites or sub-regions in an atlas that are displayed in order to produce the illusion of motion.
- **Mesh**: A collection of vertices and triangle definitions that describes the 3D shape of an object. Stored on the GPU as a vertex buffer and an index buffer.
- **Vertex**: A point in space carrying position and optional attributes (normal, UV, color). The fundamental unit of mesh geometry.
- **Triangle**: Three vertices, taken by index, defining the smallest renderable surface primitive. All GPU rendering decomposes to triangles.
- **Index buffer**: A GPU buffer containing integer indices into the vertex buffer, taken three at a time to define triangles. Allows vertices to be shared between triangles.
- **Normal vector**: A unit vector perpendicular to a surface at a given vertex, used by lighting calculations to determine how bright that surface should be given a light direction.
- **Draw call**: A command from the CPU to the GPU to render a set of triangles using the currently bound state (texture, shader, transform). Draw call count per frame is a common performance metric.
- **Batching**: Combining multiple objects that share the same rendering state (especially the same texture) into a single draw call, reducing CPU-to-GPU communication overhead.
- **Asset pipeline**: The process of converting raw source assets (PNG, FBX, WAV) into engine-ready, GPU-compatible formats. May include compression, mipmap generation, and packing into atlas textures.
- **Asset streaming**: Dynamically loading and unloading assets (or mip levels) at runtime as the player moves through the world, to keep GPU memory within budget.
- **UV unwrapping**: The process of cutting and flattening a 3D mesh's surface into 2D UV space so a texture can be painted to match it. A 3D art skill; the result is a UV map.

---

## Going Deeper

**Before the next rung, practice these:**

- Open a frame debugger (RenderDoc is free and cross-platform; Unity has its built-in Frame Debugger under Window > Analysis > Frame Debugger; Godot has the Remote Scene Tree and GPU profiler). Load a small scene with several sprites. Count the draw calls. Then pack the sprites into an atlas and measure the difference.
- Take any 3D mesh from a free source (Kenney.nl has freely licensed game assets in various 3D formats) and open it in Blender (free). Look at the UV map (UV Editing workspace). Understand which triangles map to which region of the texture. This will cement the "mesh + texture + UV" mental model.
- Read your engine's documentation on its texture import settings. Find out what compression format it uses on your target platform by default. Find out how to enable or disable mipmaps. Understand what "filter mode" does and when to use each option.
- Implement a simple sprite animator from scratch: an integer frame index, a delta accumulator that advances the frame every 1/12 seconds, and a rendering call that picks the right UV rectangle for the current frame. If you built a custom loop in L06, this plugs directly in.

**The bridge to L08:**

You now know what the renderer eats — textures, meshes, draw calls — and how assets travel from disk to GPU. You have also seen this handled differently in different engines: one engine slices an atlas automatically, another expects a JSON descriptor, a third uses a binary format baked at build time. This variation is not accidental. It reflects deep architectural choices each engine made about what to automate, what to expose, and what trade-offs to make between flexibility and performance.

That brings us to a question you will face on every project: should you use an existing engine, or build the relevant parts yourself? L08 — Engine or From Scratch — examines that decision directly. You will not be choosing between Unity and Unreal. You will be learning to reason about what an engine actually buys you, what it costs you, and how to know when rolling your own loop, renderer, or asset pipeline is the right call. After this lesson, you have enough context to evaluate that question with real technical grounding rather than vague intuition.
