# L02 — Cutting Pictures Apart and Pinning Them to the World

> **Every visible object in your game starts as a rectangle of pixels:** this lesson shows you how to load that image, carve it into named frames, and stamp each frame onto the world with full control over where, how big, which way it faces, and where it is "held from."

**Tier:** Beginner  ·  **Lesson handle:** Load a sprite sheet, slice it into individual frames by grid, and draw a chosen frame at a position with a set rotation, scale, and anchor.

---

## Intuition

Think about a physical flip-book — the kind you make in the corner of a school notebook. Every page is a drawing, and flipping through them creates the illusion of motion. Now imagine you printed all of those pages side-by-side on a single long sheet of paper. That single sheet is a sprite sheet. To animate, you hold a little window over just one cell at a time, slide the window to the next cell, and the character appears to move.

That analogy is almost literally what the GPU does. Instead of one big image that changes, you send the entire sheet to the graphics card once (cheap), then tell it "this frame, only show me the rectangle from pixel (64, 0) to pixel (128, 64)" (also cheap). The whole game engine is built around the idea that sending data to the GPU is expensive; referencing data that is already there is nearly free.

Now extend the flip-book mental model a little further. Imagine you want to pin your flip-book to a cork-board. You have to make three decisions before you push the pin:

1. **Where on the board** does the image go? (position)
2. **Which way does it face** — is it tilted? (rotation)
3. **How big is it** — did you photocopy it at 50% or 200%? (scale)

Together, position + rotation + scale form what almost every engine calls a **transform**. And there is a fourth decision hiding inside that "where" question: **where on the image do you push the pin?** If you push it through the top-left corner, rotating the image spins it around that corner like a door hinge. If you push it through the center, the image spins in place. That pin-point is called the **pivot** or **anchor**. It is small, easy to misunderstand, and the source of an enormous number of "why is my sprite orbiting around somewhere weird?" bugs.

---

## What's Actually Happening

### Images, Textures, and the GPU Upload

When you ask your engine to load an image file — a PNG, a JPEG, a WebP — the CPU reads the file from disk and decodes it into raw pixel data: typically an array of bytes where every four bytes describe one pixel as red, green, blue, and alpha (RGBA) values in the range 0–255.

That pixel array lives in normal system RAM. The GPU cannot directly see system RAM. So the engine performs a **texture upload**: it copies the pixel data across the bus into GPU memory and creates a **texture** object that the GPU can sample from. After the upload you can — and usually should — release the CPU-side copy to save memory.

This is why you will sometimes see functions called things like `loadTexture`, `createTexture`, or `Texture.from`. They describe this upload step. The word "texture" is a GPU-side concept; "image" or "surface" tends to refer to the CPU-side pixel buffer.

One important consequence: loading the same image file twice creates two GPU uploads, two copies of pixel data on the card, and costs double the VRAM. Every serious engine therefore keeps a **texture cache** (sometimes called an asset cache or resource manager). If you ask for `hero.png` and it is already loaded, you get back a reference to the existing texture rather than a fresh upload. You do not need to manage this yourself most of the time, but you need to know it exists so you can diagnose "why does my game use so much VRAM?" later.

### Sprite Sheets and Texture Atlases

A sprite sheet and a texture atlas are nearly the same idea, distinguished mostly by how the frame positions are described.

A **sprite sheet** usually implies a uniform grid: every frame is the same width and height, arranged in rows and columns. You describe it with three numbers: frame width, frame height, and optionally a spacing/margin for the gaps between cells. Given those numbers, frame N lives at column `(N % columns)` and row `(N / columns)`, so pixel coordinates are simple arithmetic.

A **texture atlas** is the more general form: frames can be different sizes, packed tightly (often by an offline packing tool like TexturePacker, Aseprite's export, or Spine), and described in an accompanying data file — usually JSON or XML — that lists each frame by name along with its exact pixel rectangle, original size, and sometimes trim information (the tool may have cut transparent edges off to save space, and the data file records how much was trimmed so you can restore the original layout when drawing).

Both serve the same GPU efficiency goal: one texture upload, many logical images inside it. The GPU is happiest when it can draw many things from the same texture in a single batch. Switching textures mid-batch (called a **texture break** or **draw call break**) forces a flush and a new batch, which multiplies your draw calls and can tank performance on mobile. Packing everything into one atlas is the single biggest low-effort GPU win in 2D.

### The Sprite Object

In most engines a **sprite** is the drawable wrapper around (a region of) a texture. It knows:

- Which texture to sample from
- Which sub-rectangle of that texture to show (the **UV region**, expressed either in pixels or as 0-to-1 normalized coordinates)
- Its own transform: position, rotation, scale
- Its pivot/anchor
- Its color tint (a multiplied-over color, default pure white = no change)
- Its alpha (opacity), often folded into the tint's alpha channel
- Its blend mode (how it composites over what is already drawn beneath it)
- Its draw order / z-index (what goes on top of what)

When the engine's render loop processes the sprite, it constructs a small quad (two triangles, four vertices) in screen space, applies the UV region so the GPU samples only the right part of the texture, and submits that to the GPU.

### Transforms: Position, Rotation, Scale

Every object that can be placed in the world carries a transform. Under the hood this is usually a 3×3 matrix (for 2D), but you never need to think in matrices at this stage. You interact with it as three separate properties.

**Position** is the (x, y) coordinate of the object's pivot point in the coordinate system of its parent. "Parent" is usually the world or the scene root, so world position and local position are the same for top-level objects. When objects are nested (a sword sprite attached to a hand bone attached to a character), the parent's transform affects the child — we revisit this in depth in L05.

**Rotation** is an angle, measured in degrees or radians depending on the engine. Positive rotation typically means clockwise in screen space (because screen-space Y increases downward — a quirk inherited from cathode-ray televisions), but some engines invert this. When in doubt, test with a small positive value and see which way the sprite tips.

**Scale** is a multiplier on the sprite's size, usually expressed as (sx, sy) so you can stretch non-uniformly. Scale of (1, 1) = original size. Scale of (2, 1) = double width, original height. Scale of (-1, 1) = horizontally flipped — this is the standard technique for giving a character a left-facing and right-facing appearance with a single sprite.

All three transform properties rotate around and scale from the **pivot point**.

### Pivot and Anchor

The pivot (also called anchor, origin, or registration point depending on the engine) answers the question: "When I say this sprite is at position (100, 200), which part of the sprite is at (100, 200)?"

It is commonly expressed as a normalized (0-to-1) coordinate within the sprite's own bounding rectangle:
- (0, 0) = top-left corner
- (1, 1) = bottom-right corner
- (0.5, 0.5) = center
- (0.5, 1.0) = bottom-center (useful for characters standing on a surface)

When you set rotation, the sprite rotates around its pivot. When you set position, the pivot lands on that position. This means a character with pivot at bottom-center, placed at position (100, 300), will have its feet at (100, 300) and its head somewhere above — which is exactly what you want when your character is standing on a platform at y = 300.

Getting the pivot wrong is one of the most common beginner frustrations. A coin spinning in place looks fine with center pivot. A door hinging open looks fine with edge pivot. A character walking looks fine with bottom-center pivot. Mix these up and objects orbit strange invisible points or don't sit on surfaces correctly.

```mermaid
flowchart TD
    Q{What is the sprite doing?}
    Q -->|Spins in place — coin, gem, icon| P1["pivot = (0.5, 0.5) — center"]
    Q -->|Hinges open — door, lever, chest lid| P2["pivot = edge nearest the hinge"]
    Q -->|Stands on the ground — character, prop| P3["pivot = (0.5, 1.0) — bottom-center"]
```

**Pick the pivot from how the object moves, not by habit — the wrong pivot makes objects orbit invisible points or float off the ground.**

### Alpha Transparency

PNG files support an alpha channel — a fourth value per pixel, 0 = fully transparent, 255 = fully opaque. When the GPU draws a sprite with transparent pixels over an existing background, it blends the colors together. This is the mechanism behind every sprite that is not a boring rectangle: the character outline is opaque, the space around the character is transparent, and the background shows through.

Alpha transparency is why you almost always use PNG (or WebP) for sprites rather than JPEG. JPEG discards the alpha channel and also introduces compression artifacts around high-contrast edges that are invisible on photographs but obvious on pixel-art outlines.

### Tint and Blend Modes

A **tint** is a color multiplied per-channel over every pixel of the sprite. Pure white (1, 1, 1) is the identity: no change. Red (1, 0, 0) turns the sprite red by zeroing out the green and blue channels. Tints are very cheap — they happen entirely on the GPU without resampling the texture — and are used for damage flash (tint red briefly), invincibility flash (tint white repeatedly), team-coloring, day/night shading, and dozens of other effects.

The alpha component of the tint controls the overall opacity of the sprite. Setting alpha to 0.5 makes the sprite 50% transparent, which is useful for ghosts, UI overlays, fading transitions, and shadows.

**Blend modes** control the math the GPU uses when compositing the sprite on top of what is already in the frame buffer:

- **Normal (Alpha)**: The default. New pixel = sprite pixel blended over background by alpha. This is what you want almost always.
- **Additive**: New pixel = background + sprite. Pixels only get brighter. Used for fire, explosions, magic glows, and lens flare — anything that should look like it is emitting light.
- **Multiply**: New pixel = background × sprite. Pixels only get darker. Used for shadows, tinted windows, and stained-glass effects.
- **Screen**: Roughly the inverse of multiply. Pixels only get brighter, but with a softer ceiling than additive. Used for bloom overlays.

For the beginner: know that Normal and Additive exist and what each does visually. You will not need the others for a while.

### Draw Order and Z-Index

A 2D scene is a stack of flat images. The GPU draws them one by one (or in batches), and later draws paint over earlier ones. So the order in which you draw sprites is your "depth" system.

Most engines let you control this with a **z-index** (or layer, depth, or sort order — terminology varies). Higher z = drawn later = appears on top. Many engines also support **y-sort** for top-down perspective games: objects with a higher screen-space Y coordinate (lower on screen) are drawn later, so characters lower in the frame appear to stand in front of characters higher up. This is how classic Zelda-style games create the illusion of depth without any actual 3D.

A common layer organization for a basic game:
1. Background tiles (bottom)
2. Ground-level objects and characters (y-sorted among themselves)
3. Foreground decorations (in front of characters)
4. UI/HUD (top)

```mermaid
graph TD
    A["1. Background tiles"] --> B["2. Ground-level objects & characters (y-sorted)"]
    B --> C["3. Foreground decorations"]
    C --> D["4. UI / HUD"]
```

**Each layer paints over the last, so later = higher z = visually on top.**

---

## The Workflow (copy this)

This is the repeatable sequence you will follow every time you introduce a new sprite sheet into a project. Engine specifics vary, but the logical steps are universal.

```mermaid
flowchart TD
    A["1. Prepare the asset"] --> B["2. Load the texture"]
    B --> C["3. Describe the grid"]
    C --> D["4. Compute a frame's source rect"]
    D --> E["5. Create sprite, assign region"]
    E --> F["6. Set the pivot"]
    F --> G["7. Set the transform"]
    G --> H["8. Draw it"]
    H --> I["9. Verify visually"]
```

**Nine steps, same order every time — skipping or reordering one (e.g. drawing before the pivot is set) is where most bugs creep in.**

**1. Prepare the asset**
- Use a consistent cell size (e.g., 32×32 or 64×64 pixels). Document it.
- Export as PNG with transparency.
- Name it clearly: `hero-idle.png`, not `sprite1_final_REAL.png`.
- Place it in a known asset folder (`assets/images/`, `res://sprites/`, etc.).

**2. Load the texture**
- Call your engine's texture-load function with the file path.
- Store the result in a variable. Do this once per texture, not once per frame.

```
-- Pseudocode
texture = loadTexture("assets/images/hero-idle.png")
```

**3. Describe the grid**
- Note: frame width, frame height, number of columns, number of rows, margin (space around the outside), spacing (gap between cells).
- Most sprite sheets have zero margin and zero spacing; tools like Aseprite default to zero.

```
frameWidth  = 64
frameHeight = 64
columns     = 4
rows        = 3
```

**4. Compute a frame's source rectangle**
- Given a frame index (0-based), calculate the pixel rectangle in the texture.

```
col = frameIndex % columns        -- e.g., frame 5 -> col 1
row = frameIndex // columns       -- e.g., frame 5 -> row 1
srcX = col * frameWidth
srcY = row * frameHeight
-- source rect = (srcX, srcY, frameWidth, frameHeight)
```

Many engines have a helper that does this for you (`SpriteFrames`, `AnimatedSprite`, `TextureRegion`, etc.), but knowing the math means you are never helpless when the helper does not exist or behaves unexpectedly.

**5. Create a sprite and assign the region**
- Create a sprite object (or drawable node, depending on terminology).
- Point it at the texture and give it the source rect for the desired frame.

```
sprite = createSprite(texture)
sprite.setSourceRect(srcX, srcY, frameWidth, frameHeight)
```

**6. Set the pivot**
- Decide where the sprite should be "held from" and set accordingly.
- For a character standing on the ground, bottom-center is usually right.

```
sprite.setPivot(0.5, 1.0)   -- normalized: horizontal center, bottom edge
```

**7. Set the transform**
- Position it in the world.
- Apply rotation (start at 0 until you need it).
- Apply scale (start at (1,1) until you need it).

```
sprite.position = (200, 300)
sprite.rotation = 0
sprite.scale    = (1, 1)
```

**8. Draw it**
- In your game loop's draw/render step, call the draw function.

```
sprite.draw()
-- or, in retained-mode engines, just adding it to the scene is enough
```

**9. Verify visually**
- Is the right frame showing?
- Is the position correct?
- Is the pivot working? (Temporarily rotate by 45° to see what it orbits around, then reset.)
- Is the size what you expected?

---

## Produce the Artifact

The lesson handle is: **load a sprite sheet, slice it into individual frames by grid, and draw a chosen frame at a position with a set rotation, scale, and anchor.**

Here is how to self-check that you can actually do this. Pick any engine (Godot 4, Unity, Pygame, Phaser, Love2D — whatever you are using) and follow these exact steps.

### Step 1 — Get a real sprite sheet

Use any publicly available sprite sheet. A good source is OpenGameArt (opengameart.org) or itch.io — filter for CC0 assets. Pick one with a clear, uniform grid. Note the cell dimensions. If you have Aseprite, you can make a quick 4-frame sheet yourself in under five minutes: draw anything in a 32×32 canvas, duplicate the frame three times, export as a sprite sheet (File > Export Sprite Sheet, set layout to "By Rows").

### Step 2 — Load it

Write (or configure) the load call. Confirm the texture loaded without error. Many engines will print a warning or show a pink/checkerboard placeholder if the path is wrong — fix this before moving on.

### Step 3 — Compute frame coordinates for frames 0 and 5

Given your sheet's column count, manually calculate the (srcX, srcY) for frame index 0 and frame index 5. Write them down. Then verify by drawing each frame and confirming it looks right visually.

### Step 4 — Draw frame 5 at a deliberate position

Place the sprite at exactly (150, 200) or wherever is clearly off-center in your window. Confirm by eyeballing that it is in roughly the right quadrant.

### Step 5 — Set a non-trivial rotation and scale

Set rotation to 30 degrees. Set scale to (2, 1) — double width, original height. Confirm the sprite stretches horizontally and tilts 30 degrees.

### Step 6 — Test two different pivots

Set pivot to (0, 0) (top-left). Run. Note where the sprite appears and how it rotates.
Set pivot to (0.5, 0.5) (center). Run again. Note the difference.
Set pivot to (0.5, 1.0) (bottom-center) and rotation to 0. Confirm the pivot is at the bottom of the sprite by checking where the sprite sits relative to the position coordinate.

### Step 7 — Written check

Without looking at your code, answer these questions:
1. What are the pixel coordinates of frame index 7 in a sheet that is 4 columns wide with 32×32 cells?
2. If a sprite has pivot (0.5, 0.5) and position (100, 100), where is its top-left corner? (Hint: it depends on the sprite's drawn size.)
3. What happens to a sprite's apparent position if you change the pivot without changing the position?

If you can answer all three, you have internalized the concept. If you cannot, re-read the Pivot section and experiment.

---

## Pitfalls

**1. Loading the texture every frame.**
Calling your load function inside the draw loop or update loop re-uploads the texture to the GPU on every tick. At 60 FPS that is 60 uploads per second. Performance tanks and VRAM spikes.
*Fix:* Load textures once, at startup or when a level loads. Store the result in a variable. Reference that variable every frame.

**2. Wrong frame index because you forgot 0-based vs 1-based.**
If your art program labels frames 1–12 but your code is 0-based, frame "1" in the tool is frame 0 in code, and frame "12" is frame 11. Off-by-one errors here show the wrong animation frame or, at the last frame, a crash or wrap-around.
*Fix:* Decide on a convention and stick to it. Most code is 0-based. When in doubt, draw frame 0 first and confirm it matches what your art tool calls frame 1.

**3. Forgetting spacing and margin.**
Sprite sheets exported from some tools (TexturePacker, Pyxel Edit) add pixel padding between cells (spacing) and around the whole sheet (margin). If your frame-rect math ignores these, you get frames that are shifted by a few pixels, showing slivers of neighboring frames.
*Fix:* Add margin to your initial offset and add spacing to the stride. `srcX = margin + col * (frameWidth + spacing)`. Check your export tool's settings and read the values it produces.

**4. Alpha bleeding / color fringing.**
When the GPU samples a texture at a subpixel boundary (during scaling or rotation), it averages the sampled pixel with its neighbors. If the transparent pixels around a sprite have a black or bright-color value in their RGB channels (even though alpha is 0), that color bleeds into the visible edge, creating a dark or colored fringe.
*Fix:* Use "premultiplied alpha" export if your engine supports it, or ensure your art tool writes "straight alpha with neutral color" (white or the border color is extended into transparent pixels, not left as black). Aseprite's "Fill with color" on the background layer before flattening, then re-exporting, is one quick workaround.

**5. Pivot confusion causing objects to orbit strange points.**
You set position to the center of the screen and rotate, but the sprite is spinning around its top-left corner somewhere off-screen.
*Fix:* The pivot defaults vary by engine. Godot uses top-left (0, 0) by default for Sprite2D; Unity uses center (0.5, 0.5) by default; Phaser uses top-left (0, 0) by default. Always set the pivot explicitly rather than assuming the default. Test it by temporarily adding a large rotation.

**6. Negative scale for flipping, but forgetting the pivot.**
You set scale.x = -1 to flip the sprite horizontally. It flips, but it also jumps to a different position because flipping around the top-left corner is not the same as flipping around the center.
*Fix:* Ensure your pivot is at (0.5, 0.5) or (0.5, 1.0) before using negative scale for flipping. With a center pivot, the flip is a mirror in place. With a corner pivot, the image snaps to the other side.

**7. Drawing order surprises.**
Your hero is drawn behind the trees even though you added the hero last. Or your UI is appearing behind game objects.
*Fix:* Check the z-index or layer assignment on each sprite. Do not rely on insertion order unless your engine documents that insertion order determines draw order (most modern engines use explicit z-sorting instead).

**8. Texture not found but no visible error.**
The game runs, but the sprite shows as a solid color or is invisible. The error message was swallowed by a try/catch somewhere.
*Fix:* During development, always check the console / log for asset-load warnings. Better yet, explicitly check whether the load succeeded: `if texture == null then error("texture not found")`. Fail loudly in development; fail gracefully (fallback asset) in production.

---

## Terms Used

- **Texture** — A decoded image living in GPU memory, ready to be sampled by the graphics card when drawing.
- **Sprite** — A drawable object that wraps a texture (or a region of one) and carries a transform, pivot, tint, blend mode, and draw order.
- **Sprite sheet** — A single image file containing multiple frames of animation arranged in a uniform grid.
- **Texture atlas** — A single image file containing multiple images of varying sizes, with an accompanying data file (JSON/XML) describing the pixel rectangle and metadata of each named region. Generalization of a sprite sheet.
- **Asset loading / texture upload** — The act of reading an image file from disk, decoding it, and copying the pixel data into GPU memory to create a texture.
- **Texture cache** — Engine-managed store that ensures each unique image file is uploaded to the GPU only once, returning a shared reference on subsequent requests.
- **Cell / frame** — One logical image within a sprite sheet, described by its pixel rectangle (x, y, width, height) within the larger texture.
- **Grid slicing** — Computing each cell's pixel rectangle from a uniform frame size, column count, margin, and spacing.
- **Source rectangle (UV region)** — The pixel (or normalized 0-to-1) sub-rectangle of a texture that a sprite renders. Selects one frame from a sheet.
- **Transform** — The combination of position, rotation, and scale that describes where and how an object appears in the world.
- **Position** — The (x, y) world-space or local-space location of a sprite's pivot point.
- **Rotation** — The angle (in degrees or radians) by which the sprite is rotated around its pivot.
- **Scale** — The (sx, sy) multiplier applied to the sprite's natural size. Negative values flip the sprite.
- **Pivot / anchor / origin / registration point** — The point within the sprite's bounding box (expressed as normalized 0–1 coordinates) that is placed at the sprite's position and around which rotation and scale are applied.
- **Alpha transparency** — A per-pixel opacity value (0 = invisible, 255 = fully opaque) stored in the alpha channel of an RGBA image, used to create non-rectangular visible shapes.
- **Tint** — A color (RGBA) multiplied per-channel over every pixel of a sprite. White = no change. Used for flash effects, team colors, and opacity control.
- **Blend mode** — The GPU equation used to composite a sprite's pixel over what is already drawn beneath it. Common modes: Normal (alpha composite), Additive, Multiply.
- **Draw order / z-index / sort order** — A number or layer assignment that controls which sprites are rendered on top of others. Higher z typically = drawn later = visually in front.
- **Y-sort** — A draw-order technique that automatically sorts sprites by their screen-space Y coordinate, producing the illusion of depth in top-down perspective games.
- **Alpha bleeding / color fringing** — A visual artifact where color from transparent pixels bleeds into the visible edge of a sprite during scaled or rotated rendering, caused by the GPU sampling transparent pixels that carry non-neutral RGB values.
- **Premultiplied alpha** — A pixel encoding where the RGB channels are already multiplied by the alpha, reducing fringing artifacts during GPU blending.
- **Draw call** — A GPU command to render a batch of geometry. Minimizing draw calls (by batching sprites from the same texture) is a key performance technique.
- **Texture break** — A forced flush of the current render batch caused by switching textures mid-batch, increasing draw calls.

---

## Going Deeper

Before moving to Rung 3, practice these:

**Exercises:**

1. Load three different sprite sheets (character walk, coin spin, explosion) and draw one frame from each simultaneously. Confirm they batch correctly if your engine supports batching, and measure the draw call count.

2. Write a helper function `getFrameRect(frameIndex, frameWidth, frameHeight, columns, margin, spacing)` that returns `(srcX, srcY, frameWidth, frameHeight)`. Test it against at least six different frame indices, including ones that wrap to a new row.

3. Draw the same sprite twice: once with pivot (0, 0), once with pivot (0.5, 0.5), both at position (400, 300). Then rotate both by 45 degrees. Observe — and internalize — the difference.

4. Implement a tint cycle: draw a sprite, and each frame multiply the tint red channel by a sine wave so it pulses from white to red and back. This is the classic "damage flash" pattern and you will use it in almost every game.

5. Set two sprites to different blend modes (Normal and Additive) both drawn over a dark background. See how the additive one brightens the background beneath it.

**Deeper reading:**

- Look up how your specific engine handles texture atlases with metadata — search for the JSON format your packing tool outputs and the engine's `AtlasTexture` or equivalent class.
- Read about GPU texture filtering modes: "nearest neighbor" (crisp pixels, correct for pixel art) vs. "bilinear" (smooth, correct for photographic textures). Setting the wrong filter mode on pixel art causes blurring.
- Investigate how your engine batches draw calls — knowing this will pay dividends when you have hundreds of sprites on screen.

You have now tamed the still image: you can reach into a sheet, pull out any frame, and stamp it anywhere in the world with full control over its orientation, size, and visual style. But a game is not a gallery of still images. The next rung — **L03: Bringing Sprites to Life** — takes everything you just built and threads frames together through time. You will learn how an animation is simply a sequence of frame indices played at a controlled rate, how to drive that sequence from a timer, how to switch cleanly between animation clips (idle, walk, run, jump), and how to hook the current frame to actual game state so your character's face matches what its body is doing. The flip-book starts flipping.
