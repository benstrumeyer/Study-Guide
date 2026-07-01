# L02 — Pixels, Color, and the 2D Canvas: What a Frame Actually Is

> **Every frame is a lie you tell in a fraction of a second**: a flat grid of colored squares that your brain assembles into a world.

**Tier:** Beginner  ·  **Lesson handle:** Describe exactly what data a framebuffer holds, then hand-draw a tiny scene by stating which grid cells get which color and in what order they are painted.

---

## Intuition

Imagine you are a mosaic artist. You have a rectangular board divided into a tight grid — say 1920 columns and 1080 rows of tiny square tiles. Each tile can hold exactly one color of glass. You walk up with a bucket of colored tiles and, one by one, place them until every cell is filled. Step back far enough and the individual tiles blur together: you see a face, a landscape, a fireball. Move close again and it dissolves back into a grid of colored squares.

That is a framebuffer. The "board" is memory. Each "tile" is a pixel. The "color of glass" is a number — or a small group of numbers — stored at that cell's address in RAM. Your GPU is the mosaic artist, filling tiles at extraordinary speed. The monitor is the person stepping back to see the picture.

The mosaic metaphor holds up remarkably well:

- The resolution of the board (how many tiles wide × how many tiles tall) determines how fine-grained your picture can be. A 4×4 board cannot show a subtle smile. A 3840×2160 board can.
- Each tile must be one color — it cannot show a gradient by itself. The illusion of gradients comes from neighboring tiles being slightly different colors.
- You can paint over a tile. The new color completely replaces the old one. There is no mixing, no history — just the current value.
- The order in which you paint tiles matters when shapes overlap. Whatever you paint last wins.

Keep this mosaic in mind throughout the lesson. When something feels abstract, return to it.

---

## What's Actually Happening

### The Raster Grid

A display is a grid of light-emitting cells arranged in rows and columns. We call this a **raster** (from the Latin for "rake" — imagine raking horizontal lines across the screen, left to right, top to bottom, one row at a time). Each cell in the raster is a **pixel** (short for "picture element").

Resolution describes how many pixels exist along each axis. A 1920×1080 display has 1,920 pixels horizontally and 1,080 pixels vertically, giving 2,073,600 pixels total — about two million tiles in your mosaic. A 4K display at 3840×2160 has roughly 8.3 million. A tiny 320×240 retro display has 76,800.

Resolution is not the same as physical size. A 27-inch monitor and a 5-inch phone screen can both be 1920×1080. The difference is **pixel density**, measured in pixels per inch (PPI). Higher PPI means each physical tile is smaller, so from normal viewing distance you cannot see the individual tiles — the image looks continuous. Apple's "Retina" marketing is exactly this idea: enough PPI that the individual pixels fall below the angular resolution of human vision at typical viewing distance.

### The Framebuffer

Somewhere in memory — historically dedicated VRAM on the GPU, but the exact topology varies — there is a large contiguous block of bytes representing the current frame. This is the **framebuffer**. You can think of it as a 2D array flattened into 1D:

```
framebuffer[row * width + col]  →  color value for pixel (col, row)
```

The GPU reads this memory at the display's refresh rate (60, 120, 144, 240 Hz, etc.) and drives the physical pixels accordingly. The loop you learned in L01 — update, render, present — ultimately ends with the render's output being written into this buffer. "Present" tells the GPU: "the buffer is ready, put it on screen."

One important nuance: most real applications use **double buffering** (or triple buffering). There are two framebuffers — a **front buffer** currently being displayed and a **back buffer** currently being drawn into. When your render loop finishes a frame, the buffers swap (or their addresses swap). This prevents the display from reading a half-finished frame, which would show as a horizontal tear. You can safely ignore this for now; just know that "the framebuffer" is where your picture lives in memory.

### Color Channels: RGB

How do we represent a color as a number? The most common system in games and displays is **RGB**: three numbers, one for each of the primary additive light colors — Red, Green, and Blue.

Why these three? Your eye has three types of cone cells, each sensitive to a different range of wavelengths. Red, green, and blue stimulate them in combinations that reproduce almost any color the eye can perceive. Mix all three at full intensity and you get white (all cones fully stimulated). Mix none and you get black (no stimulation). This is **additive color** — the opposite of paint, which works subtractively.

In the most common format (more on this shortly), each channel is stored as an 8-bit unsigned integer: a value from 0 to 255.

```
(R=255, G=0,   B=0)   → pure red
(R=0,   G=255, B=0)   → pure green
(R=0,   G=0,   B=255) → pure blue
(R=255, G=255, B=0)   → yellow (red + green)
(R=0,   G=255, B=255) → cyan (green + blue)
(R=255, G=0,   B=255) → magenta (red + blue)
(R=255, G=255, B=255) → white
(R=0,   G=0,   B=0)   → black
(R=128, G=128, B=128) → mid gray
```

A common shorthand is **hex notation**: `#RRGGBB` where each pair is the channel value in base 16. Pure red is `#FF0000`. A soft sky blue might be `#87CEEB`.

### Alpha: The Fourth Channel

Most game framebuffers store a fourth value per pixel: **alpha** (α). Alpha encodes opacity on a scale from 0 (fully transparent) to 255 (fully opaque) in the same 8-bit-per-channel system. This gives you **RGBA** — four channels, four bytes per pixel in 32-bit color.

Alpha in the framebuffer itself is usually ignored by the display (the monitor shows whatever color is there — transparency is not a physical property of light reaching your eye from the screen). Alpha becomes important when you are **compositing** — blending one image on top of another during rendering. If you draw a ghost sprite with its alpha channel set to 128, the blending formula will mix 50% of the ghost's color with 50% of whatever is behind it, creating a translucent effect. The GPU does this math per-pixel during the draw call, writing the blended result into the framebuffer.

The blending formula for standard "over" compositing:

```
output.rgb = src.rgb * src.alpha + dst.rgb * (1 - src.alpha)
```

Where `src` is the thing being drawn (the ghost) and `dst` is what is already in the framebuffer behind it. Alpha values here are normalized to [0, 1] for the math even if stored as 0–255.

### Color Depth: Bits Per Channel

"8 bits per channel" (also written **8 bpc**) giving 32 bits per pixel total (including alpha) is the most common format for real-time games. It is often called **True Color** or **RGBA8** or **R8G8B8A8**. With 256 values per channel and three channels, you get 256³ ≈ 16.7 million distinct colors. That is more colors than the human eye can distinguish in practice, so 8 bpc is generally sufficient for final output.

But 8 bpc has a weakness: in very dark areas or very smooth gradients, the 256 steps per channel become visible as abrupt jumps in tone — called **banding**. This is why high-end pipelines use **10 bpc** or **16 bpc** (HDR rendering) for intermediate render targets. At 10 bits per channel you get 1,024 steps; at 16 bits (half-float) you get 65,536 steps and can also represent values outside the 0–1 range, which matters for physically based lighting. The final output is then **tone-mapped** back into the display's range.

For now, think of 8 bpc RGBA as the default. Every pixel costs 4 bytes. A 1920×1080 framebuffer holds 1920 × 1080 × 4 = about 8.3 MB.

### Clearing the Buffer

Before you draw a new frame, you almost always want to **clear** the framebuffer — fill every pixel with a single color (often black, or a sky color, or whatever the background should be). This is equivalent to the mosaic artist wiping the board clean before starting a new image.

Why clear? Because the framebuffer holds whatever was in it last frame. If you only draw the moving objects and leave the rest untouched, last frame's pixels will linger wherever nothing was drawn. This causes the characteristic "smear" effect you see in buggy or intentionally stylized renderers that skip the clear.

Clearing is cheap — the GPU can flood-fill a buffer with a constant value extremely fast using dedicated hardware paths. In most engines and APIs, clearing is a one-liner:

```
// Pseudocode — most APIs look roughly like this
renderer.clear(color: RGBA(30, 30, 40, 255))   // clear to a dark blue-gray
```

### 2D Blitting and Sprites

In 2D game graphics, the fundamental drawing operation is the **blit** (short for "block image transfer"). Blitting copies a rectangular block of pixels from a **source image** (a texture, a sprite sheet) into a **destination** (the framebuffer or another texture), optionally applying transformations like scaling, rotation, or color tinting, and respecting the source's alpha channel for transparency.

A **sprite** is simply a small image — typically with transparency — representing a game object: a character, a coin, a bullet. Historically (on hardware like the NES or Sega Genesis) "sprite" referred to a dedicated hardware layer that overlaid a background without needing to write pixels into the background buffer. In modern software the distinction is blurred: "sprite" just means a small textured quad drawn somewhere on screen.

A **sprite sheet** (or **texture atlas**) packs many individual sprite images into one large texture. Each sprite is defined by a rectangular region within the sheet. This matters for performance — switching textures mid-frame is expensive on the GPU, so batching many sprites from one texture is much faster than having one texture per sprite.

### The Painter's Algorithm: Back-to-Front Drawing

When multiple sprites overlap, you need a rule for which one appears on top. The simplest rule is the **painter's algorithm**: draw things from back to front. Whatever you paint last covers whatever was painted before, just as a painter applies background first, then midground, then foreground, then detail.

Concretely:
1. Clear the framebuffer.
2. Draw the sky background.
3. Draw distant mountains.
4. Draw midground trees.
5. Draw the ground layer.
6. Draw enemies.
7. Draw the player character.
8. Draw UI (health bar, score) — always on top.

Each step potentially overwrites pixels from the previous step wherever shapes overlap. The result looks correct because closer things are drawn later and therefore on top.

The painter's algorithm is simple and sufficient for most 2D games, but it breaks down when objects are partially in front of each other in a cycle (object A is in front of B, B is in front of C, C is in front of A). In 2D this is rare and usually solved by design. In 3D it becomes a serious problem — which is why 3D rendering uses the **depth buffer** instead. You will meet that in later rungs.

For 2D pixel art games specifically, the painter's algorithm combined with explicit layer assignments (background layer, gameplay layer, foreground layer, UI layer) is the industry standard approach. Engines like Godot, Unity's 2D renderer, and GameMaker all formalize this with the concept of **Z-order** or **draw order** — a numeric value that determines sort position within the draw call sequence.

### Coordinate Systems: Where Is Pixel (0, 0)?

One thing that trips up beginners: the origin (0, 0) is not always in the same corner, and Y does not always increase upward.

In most low-level graphics APIs and many 2D game frameworks, (0, 0) is the **top-left** corner, and Y increases **downward**. Pixel (10, 20) is 10 pixels from the left edge and 20 pixels from the top edge. This mirrors how text is laid out on a page and how the hardware scans out raster lines — top to bottom.

Some math-oriented systems (and 3D spaces) put (0, 0) at the **bottom-left** with Y increasing upward, matching standard Cartesian coordinates.

Know your framework's convention before you start placing things. A sprite placed at y=100 will appear near the top in a top-left origin system but near the bottom in a bottom-left origin system, and the resulting confusion is a genuine source of bugs.

---

## The Workflow (copy this)

This procedure walks you through thinking about a frame as data. Do it on paper, a whiteboard, or a simple spreadsheet — no code required.

**Step 1 — Define your canvas.**
Pick a resolution. For this exercise, use a tiny grid: 8 columns × 6 rows. Label columns 0–7 (left to right) and rows 0–5 (top to bottom). Each cell is one pixel.

**Step 2 — Decide your color format.**
Use RGBA with 8 bits per channel (values 0–255). For hand-drawing, you can use color names if you prefer: "sky blue", "dark green", etc. The important thing is that each cell gets exactly one color.

**Step 3 — Clear the buffer.**
Fill every cell with your background color. Say you pick a daytime sky: RGB(135, 206, 235) — a classic sky blue. Write that value (or color name) in all 48 cells. This is your initial framebuffer state.

**Step 4 — Plan your layers.**
Sketch what you want to appear in this tiny scene. Because the grid is 8×6, keep it abstract: maybe a green ground strip along the bottom two rows, a yellow sun in the top-right corner, and a small brown tree trunk somewhere in the middle.

**Step 5 — Paint back to front.**
For each layer, identify which cells it covers and write the new color into those cells. Order matters:

- Layer 1 (ground): rows 4–5, all columns → RGB(34, 139, 34) forest green
- Layer 2 (sun): rows 0–1, columns 6–7 → RGB(255, 223, 0) yellow
- Layer 3 (tree trunk): rows 2–4, column 3 → RGB(101, 67, 33) brown

Each layer overwrites whatever was there. Cells that belong to no layer retain the sky color from Step 3.

**Step 6 — Read back the result.**
Look at the final grid. Every cell now has exactly one color. That grid *is* the framebuffer. The display would light each physical pixel to that color.

**Step 7 — Check your painter's order.**
Ask: if I had drawn the ground *after* the tree trunk, would anything look different? Yes — the ground row at row 4 would overwrite the bottom of the trunk. In this example, the tree trunk is drawn after the ground, so it correctly appears on top of the ground at row 4.

---

## Produce the Artifact

The lesson handle is: *describe exactly what data a framebuffer holds, then hand-draw a tiny scene by stating which grid cells get which color and in what order they are painted.*

Here is how to demonstrate this confidently:

**Part A — Describe the framebuffer.**

Say it out loud or write it down, covering these points:

1. A framebuffer is a contiguous block of memory representing one frame of video output.
2. It is logically organized as a 2D grid of pixels with a defined width and height (the resolution).
3. Each pixel stores a color value. In the most common format (RGBA8), that is four 8-bit integers: red, green, blue, and alpha — one byte each, four bytes per pixel total.
4. Pixels are typically addressed by row-major order: `index = row * width + col`.
5. The GPU reads this memory at the refresh rate and drives the physical display pixels accordingly.
6. Clearing the framebuffer fills every pixel with a single color, discarding the previous frame's content.

If you can explain all six points without notes, you own the concept.

**Part B — Hand-draw a tiny scene.**

Use a 6×4 grid (6 columns, 4 rows). Here is a worked example — do your own variation:

```
Scene: a sunset — orange sky, dark silhouette ground, white moon.

Initial clear: all cells → orange sky RGB(255, 140, 0)

Grid after clear (O = orange):
  col: 0   1   2   3   4   5
row 0:  O   O   O   O   O   O
row 1:  O   O   O   O   O   O
row 2:  O   O   O   O   O   O
row 3:  O   O   O   O   O   O

Paint order:

1. Ground silhouette (back-to-front layer 1):
   rows 3, all columns → RGB(20, 20, 20) near-black
   Result: row 3 becomes all dark.

2. Moon (layer 2):
   row 0–1, col 4–5 → RGB(240, 240, 200) pale yellow-white
   Result: top-right 2×2 block becomes moon color.

Final grid:
  col: 0   1   2   3   4    5
row 0:  O   O   O   O   Moon Moon
row 1:  O   O   O   O   Moon Moon
row 2:  O   O   O   O   O    O
row 3:  Dk  Dk  Dk  Dk  Dk   Dk
```

The artifact is complete when you can state: (a) what is in memory for each pixel, and (b) the order you painted each layer and why that order produces the correct result.

**Self-check questions:**
- What would happen if you painted the moon first and then the sky clear? (The clear would overwrite the moon — you would see only sky.)
- What is the byte offset in memory of pixel at column 3, row 2, in a 6×4 RGBA8 framebuffer? (Answer: (2 × 6 + 3) × 4 = 15 × 4 = 60 bytes from the start of the buffer.)
- If alpha is 0 for the moon pixels, what do you see when composited over the sky? (Nothing — fully transparent, the sky shows through.)

---

## Pitfalls

**1. Confusing resolution with screen size.**
Many beginners think a 1080p display is always larger than a 720p one. Resolution is pixel count, not physical area.
*Fix:* Always distinguish "resolution" (pixel dimensions) from "display size" (physical inches/centimeters) and "pixel density" (PPI). A 4K phone screen and a 4K cinema display have the same pixel count but wildly different physical sizes.

**2. Assuming (0,0) is always at the bottom-left.**
Mathematics class puts the origin at bottom-left with Y going up. Many graphics APIs and 2D frameworks put it at top-left with Y going down. If your sprites appear upside-down or in the wrong quadrant, check the coordinate system.
*Fix:* Read your framework's documentation specifically for "coordinate system" or "screen space origin" before placing anything. When in doubt, place a test object at (0, 0) and observe where it appears.

**3. Forgetting to clear the buffer.**
If you skip the clear, the previous frame's pixels bleed into the current frame wherever nothing was drawn. This causes smearing artifacts — the classic symptom of a buggy or forgotten clear.
*Fix:* Call your clear function at the very start of every render pass, before any draw calls. If you intentionally skip the clear (some effects use this for ghosting or motion blur), make sure it is an explicit design choice, not an accident.

**4. Drawing layers in the wrong order.**
If you draw the foreground character before the background sky, the sky will overwrite the character.
*Fix:* Always think back-to-front: what is furthest from the viewer? Draw that first. Work your way forward. UI elements are always last.

**5. Confusing additive and subtractive color mixing.**
RGB in displays is additive: R + G + B = white. Paint in real life is subtractive: mix all pigments and you get dark brown/black. Students sometimes expect RGB(255, 0, 0) + RGB(0, 255, 0) to produce a muddy color. On screen it produces bright yellow.
*Fix:* Remember: screen light is additive. Adding more light always moves toward white. This is the opposite of ink or paint.

**6. Treating alpha as a display-level property.**
Students sometimes expect a pixel with alpha=0 to be "invisible" on screen. But the monitor just shows whatever color is stored — it does not know about alpha. Alpha only matters during the blend operation when one image is composited over another.
*Fix:* Alpha affects compositing math during rendering, not the final display output. The framebuffer's alpha channel is often unused or ignored by the OS compositor (which handles transparency at the window level, not the pixel level inside a game).

**7. Misunderstanding color depth as the number of colors.**
"8-bit color" can mean two different things: 8 bits *per channel* (24 or 32 bits per pixel, millions of colors — modern standard) or 8 bits *per pixel* (an indexed palette of 256 colors — retro). The same phrase means different things in different contexts.
*Fix:* Always clarify the context. Modern real-time games use 8 bits *per channel*. When someone talks about "256-color mode" from 1990s computing, they mean 8 bits *per pixel* with a palette lookup table.

**8. Expecting sub-pixel accuracy in a raster grid.**
A pixel is the smallest unit. You cannot place something at column 3.5. In raster graphics, all positions are rounded (or antialiased) to whole pixel coordinates.
*Fix:* Positions in floating-point math get rounded when written to the framebuffer. If you need smoothness at sub-pixel precision, learn about antialiasing (a future rung topic).

---

## Terms Used

- **Pixel** — The smallest addressable unit of a raster display or framebuffer. Short for "picture element." Each pixel holds one color value at any given moment.

- **Resolution** — The number of pixels along each axis of the framebuffer (e.g., 1920×1080). Determines the maximum detail a frame can contain.

- **Raster** — A grid of pixels arranged in horizontal scan lines. The word comes from the Latin for "rake." Almost all modern displays and framebuffers are raster-based.

- **Framebuffer** — A region of memory holding the color values for every pixel of one frame. The GPU reads it at the refresh rate and sends the values to the display.

- **RGB** — The additive primary color model used in displays. Each color is described by three values: Red, Green, Blue, each representing the intensity of that light channel.

- **Color channel** — One component of a multi-component color representation. In RGBA, there are four channels: R, G, B, A.

- **Alpha (α)** — A fourth color channel representing opacity or transparency. 0 = fully transparent; 255 (in 8 bpc) = fully opaque. Used in compositing math, not directly by the display.

- **RGBA** — The four-channel color format: Red, Green, Blue, Alpha. The most common pixel format in real-time game rendering.

- **Color depth / bits per channel (bpc)** — How many bits are used to represent each color channel. 8 bpc gives 256 levels per channel and is the standard for real-time output. Higher bpc (10, 16) reduces banding and supports HDR.

- **True Color / RGBA8** — Common name for 8 bits per channel, 32 bits per pixel (with alpha). Supports approximately 16.7 million distinct RGB colors.

- **Double buffering** — Using two framebuffers (front and back) so the display always reads from a complete frame while the GPU writes the next one into the other buffer.

- **Clear (clear the buffer)** — Filling every pixel in the framebuffer with a single color at the start of a frame. Prevents previous-frame content from bleeding through.

- **Blit** — "Block image transfer." Copying a rectangular block of pixels from a source image to a destination, optionally with transformations and alpha blending.

- **Sprite** — A small, usually transparent image representing a game object (character, item, effect). Drawn by blitting into the framebuffer.

- **Sprite sheet / Texture atlas** — A single large texture containing many smaller sprites packed together. Used to reduce texture-switch overhead and batch draw calls.

- **Painter's algorithm** — A back-to-front draw order strategy. Objects furthest from the viewer are drawn first; closer objects are drawn later and overwrite what was drawn before. Simple and correct for most 2D scenes.

- **Z-order / Draw order** — A numeric value assigned to each drawable object that determines its position in the back-to-front drawing sequence.

- **Compositing** — Blending one image layer over another using alpha values to determine per-pixel mixing ratios.

- **Banding** — A visual artifact where smooth gradients look like discrete stepped stripes because the color depth has too few levels to represent the gradient continuously.

- **Pixel density / PPI** — Pixels per inch. A measure of how many pixels fit within a physical unit of display area. High PPI makes individual pixels invisible at normal viewing distances.

- **Coordinate system / Screen space** — The convention for labeling pixel positions. Most 2D graphics systems place (0, 0) at the top-left, with X increasing rightward and Y increasing downward.

- **Row-major order** — The memory layout where a 2D array is stored row by row. Pixel at column `c`, row `r` in a width-`w` buffer is at memory index `r * w + c`.

---

## Going Deeper

**Practice before moving on:**

1. **Grid exercise (required):** On paper or in a spreadsheet, create a 10×8 pixel grid and hand-draw a simple scene — a house silhouette, a character, anything you like. Label every cell with a color. Write down your draw order explicitly. Then ask yourself: if you reversed the order of two layers, which cells would change and why?

2. **Color channel exploration:** Open any image editor (GIMP, Photoshop, or an online tool like Photopea) and open a color picker. Drag the R, G, and B sliders independently and observe what happens. Notice that R=255, G=255, B=0 is yellow — not what you might expect if you think in terms of paint. Find the colors that correspond to (255, 128, 0), (0, 128, 255), and (128, 0, 128).

3. **Framebuffer calculation practice:** Given a 640×480 RGBA8 framebuffer, answer these:
   - How many total bytes does the framebuffer occupy?
   - What is the byte index of pixel at column 100, row 200?
   - If you store the framebuffer as a flat array of 32-bit integers (one per pixel), what index would that pixel be at?

4. **Alpha blending by hand:** Take two colors — a red sprite at RGBA(255, 0, 0, 128) and a blue background at RGBA(0, 0, 255, 255). Apply the over compositing formula by hand and compute the resulting pixel color.

5. **Investigate a real framebuffer:** In a browser, open the developer console and write a few lines of Canvas 2D API code:
   ```javascript
   const canvas = document.createElement('canvas');
   canvas.width = 4; canvas.height = 4;
   document.body.appendChild(canvas);
   const ctx = canvas.getContext('2d');
   ctx.fillStyle = '#FF0000';
   ctx.fillRect(0, 0, 4, 4);
   const data = ctx.getImageData(0, 0, 4, 4).data;
   console.log(data); // 64 bytes: RGBA for each of 16 pixels
   ```
   Look at the raw byte array. Confirm that each group of four bytes is (255, 0, 0, 255) for a fully opaque red pixel. Then paint a second color over half the canvas and read the data again.

**Where this is heading:**

So far, the framebuffer is just a grid of colored squares — and you have been filling it with flat rectangles and simple blits. That is honest and useful, but it does not explain where the interesting shapes come from. Most game objects are not rectangles. A character is not a rectangle. A mountain range is not a rectangle. A spaceship is not a rectangle.

To draw arbitrary shapes, 3D games break the world into the simplest possible polygon: the triangle. Any surface — no matter how curved or complex — can be approximated by enough triangles. In L03 you will learn what a mesh is (a collection of triangles), what a vertex is (a corner point in 3D space), and how the GPU takes a list of triangles in 3D and maps them onto the 2D pixel grid of your framebuffer. This is the core operation of all real-time 3D graphics, and once you understand it, everything else — lighting, shading, shadows, effects — becomes a variation on that single big idea.
