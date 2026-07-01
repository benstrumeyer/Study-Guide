# L03 — Where Things Live: Coordinate Systems and Drawing to the Screen

> **Every pixel has an address**: once you understand the grid, you can put anything anywhere — and understand why games look broken when you forget to clear it.

**Tier:** Novice  ·  **Lesson handle:** Given an origin and axis convention, compute where a sprite at (x, y) lands on screen, and explain why you clear the screen at the start of every frame before drawing.

---

## Intuition

Picture a city built on a perfect grid. Every block has a number going left-to-right along the street signs, and every block has a number going top-to-bottom on the avenue signs. If someone tells you "meet me at 5th Street, 3rd Avenue," you can navigate there without a map — you just count. The whole city is described with two numbers.

Your game window is that city. The grid is called the **coordinate system**, and the two numbers are called **x** and **y**. Every thing you draw — a hero, a bullet, a background tile — lives at some (x, y) address in that grid. The game engine's entire job of "putting stuff on screen" is just translating those numbers into lit-up pixels.

Now imagine this: at the start of every morning, city workers come in and paint every block of the city white. Then the day's businesses re-hang their signs. If the painters skipped a day, last week's torn posters would still be stuck to the walls behind the new ones. That's exactly what happens when you forget to clear your screen before drawing a new frame. The previous frame's image bleeds through. You'd see your character duplicated across its entire movement path, like a trail of ghosts.

That analogy covers both big ideas in this rung. Let's go make them concrete.

---

## What's Actually Happening

### The Coordinate System

A coordinate system is a formal agreement about how to describe positions using numbers. In two dimensions, you need two numbers. The standard shorthand is **(x, y)**.

**x** — how far left or right.  
**y** — how far up or down.

The point where x = 0 and y = 0 is called the **origin**. Everything else is measured relative to it.

In a math class, the origin sits in the center of the page, x increases to the right, and y increases upward. This is called a **y-up** convention. If you move a point "up" in the world, its y number gets larger.

In most 2D game frameworks and windowing systems, the origin is pinned to the **top-left corner** of the window, x still increases to the right, but y increases **downward**. This is the **y-down** convention. Moving a point "down the screen" makes its y number larger.

Why the difference? Historical reasons rooted in how CRT televisions drew images — the electron gun swept from the top-left corner row by row, so the natural order of pixels was top-to-bottom, left-to-right. Framebuffers and raster display systems inherited that convention, and most 2D graphics toolkits never changed it. When you write a game in HTML5 Canvas, Pygame, SDL2, SFML, LibGDX, or most 2D frameworks, you are almost certainly in y-down territory.

3D engines are more mixed. Unity uses a **y-up** left-handed coordinate system. Unreal uses a **y-up** right-handed system (though it labels what Unity calls Y as Z). Godot 2D uses y-down; Godot 3D uses y-up. The lesson: always check the documentation of your engine/framework before assuming, because getting this wrong causes your game objects to move in the wrong direction when you push "up."

### The Origin and Axes

Let's build the mental picture clearly for the common 2D y-down case.

```
(0,0) -----> x increases
  |
  |
  v
  y increases
```

- The **origin** (0, 0) is the top-left pixel of your window.
- Moving **right** increases x.
- Moving **down** increases y.
- The **bottom-right corner** of a 800×600 window is approximately (799, 599) — one less than the window size because pixels start at zero.

A sprite at position (100, 50) is 100 pixels from the left edge and 50 pixels from the top edge.

A sprite at position (0, 0) is pinned to the top-left corner.

A sprite at position (400, 300) in an 800×600 window is dead center.

One critical detail: when we say a sprite is "at" (x, y), we usually mean its **top-left corner** is at that position. This is the default in most 2D APIs. Some engines let you set the **anchor point** or **pivot** — a relative position within the sprite (center, bottom-center, etc.) that becomes the "handle" the coordinate refers to. If your sprite appears offset from where you expect, a wrong anchor is often the culprit.

### Screen Space vs. World Space

Here's a distinction that won't fully matter until Rung 5 or 6, but you should plant the seed now.

**Screen space** is the coordinate system of your actual window pixels. (0, 0) is top-left, (799, 599) is bottom-right. Everything on screen lives in screen space.

**World space** is the coordinate system of your game world. In a small game where the world fits on one screen, they might be identical. In a scrolling platformer, the world might be 10,000 pixels wide, but you only ever see 800 pixels of it at a time. The camera is a viewport into world space. Whatever portion of world space falls inside that viewport gets projected (mapped) into screen space for display.

Right now, at Rung 3, your world and your screen are the same size. You're not scrolling. So world space equals screen space. Enjoy it — the math is trivial. Just know the concept exists, because in L05 and beyond you'll start needing a camera.

### Pixels

A **pixel** is the smallest addressable unit on a display. On a physical screen, it's a tiny dot of colored light. In software, it's a number (or group of numbers) that says what color that dot should be.

A 1920×1080 display has 1,920 columns and 1,080 rows of pixels — about 2 million total. Your game runs in a window of some smaller size (say, 800×600). That means your game is responsible for specifying the color of each of those 480,000 pixels every frame.

"Specifying the color" doesn't mean writing a loop over every pixel by hand. You call draw functions — "draw this rectangle here," "draw this image at this position" — and the graphics system figures out which pixels to update.

### The Framebuffer and Canvas

Your graphics system maintains a region of memory called the **framebuffer**. It is literally a grid of color values — one per pixel — for the whole window. When you call `draw_rectangle(x, y, width, height, color)`, the graphics system writes color values into the corresponding cells in that grid. When the frame is done and the system "presents" or "flips" the frame, those color values are sent to the display hardware, which lights up the actual screen.

In web development, the `<canvas>` element exposes a 2D drawing context that works the same way conceptually. In Python's Pygame, you draw to a `Surface`. In Unity 2D, a GPU-backed framebuffer is managed for you. The terminology differs, but the idea is universal: there is a grid of color slots, you fill them in each frame, and then the system shows the result.

**The framebuffer is not automatically erased between frames.** This is the crucial detail.

When your loop runs:

```
frame 1: draw hero at (100, 200)
frame 2: draw hero at (102, 200)
```

After frame 2, the framebuffer still has the hero's pixels from frame 1 at (100, 200) — because you never overwrote them. The hero appears twice. Move the hero across the whole screen without clearing, and you get a smear of every position the hero ever occupied.

### Clearing the Screen

The fix is simple and universal: **at the start of every frame, fill the entire framebuffer with a single background color**. This is called **clearing the screen** (or clearing the canvas, or clearing the buffer).

```python
# Pseudocode — do this at the top of your game loop
screen.fill(BLACK)          # or whatever background color
# ... then draw everything for this frame
```

Because you fill every pixel with a solid color before drawing anything, whatever was there last frame is completely overwritten. You start with a blank slate. Then you layer your sprites, UI, effects — all in the correct positions for this frame. The result is a clean image with no ghosting.

This operation is fast. Modern hardware can fill a framebuffer at many gigabytes per second. On a 800×600 window with 4 bytes per pixel, you're filling about 1.9 megabytes — negligible. Don't worry about the cost.

A subtlety: some engines use **double buffering** or **triple buffering**. Instead of one framebuffer, there are two (or three). You draw to one buffer while the display is showing the other. When you finish drawing, you **swap** them (a "present" or "flip" call). This prevents screen tearing (the visible artifact of the display reading the buffer mid-update). Your clear-then-draw sequence still applies exactly the same way — you just know that the buffer you're drawing to may have last frame's image in it from two frames ago (because you swapped), which is why clearing is still essential.

### Drawing Primitives

A **drawing primitive** is a basic shape the graphics system knows how to draw. Common ones:

- **Rectangle**: defined by a top-left corner (x, y), a width, and a height. Optionally filled or just an outline.
- **Circle**: defined by a center point and radius.
- **Line**: defined by two endpoints.
- **Point**: a single pixel at (x, y).
- **Image / Sprite**: a pre-made grid of colored pixels loaded from a file (PNG, etc.), drawn starting at (x, y).

When you draw a sprite (an image), the engine copies its pixels into the framebuffer starting at the top-left corner of the sprite's position. If the sprite is 32×32 pixels and you draw it at (100, 50), the engine fills framebuffer pixels from (100, 50) to (131, 81).

### Position as Pure Numbers

Here's a mindset shift that trips up beginners: your game doesn't think in "pixels" the way a Photoshop user does. Your game thinks in **numbers**. A position is just a pair of floating-point numbers, (x, y), that happen to be interpreted as a pixel address when drawing.

This matters because:

1. **Positions can be non-integer.** A sprite can be at (100.7, 50.3). When the engine draws it, it rounds to the nearest pixel (or uses sub-pixel rendering). But your *physics* can operate in fractional coordinates for smooth movement. You accumulate `x += velocity * delta_time` in floats and only discretize when drawing.

2. **Positions can be outside the window.** (−50, 200) is a valid position. The sprite is just partially or fully off-screen. The engine clips it — doesn't draw the parts outside the window boundaries. This is how scrolling, spawning off-screen enemies, and off-screen bullets work.

3. **Zero is a special but arbitrary choice for origin.** Different engines move the origin, flip axes, or put the origin at the center. The math is always the same: you're measuring distance from some reference point along two perpendicular axes.

### A Concrete Example: Placing Three Objects

Suppose you have an 800×600 window (y-down, origin top-left).

You want to place:
- A player sprite (32×32 px) in the center of the screen.
- An enemy sprite (32×32 px) in the top-right corner.
- A coin sprite (16×16 px) near the bottom-left.

**Player in center:**  
Center of screen is (400, 300). If the sprite's anchor is its top-left corner, you want the top-left of the sprite to be at (400 − 16, 300 − 16) = (384, 284), so the sprite's center aligns with the screen's center.

**Enemy top-right:**  
Top-right of the window is (800, 0). But if you place the sprite at (800, 0), its left edge is at x=800, which is just outside the right edge of the window. To see the full sprite, place it at (800 − 32, 0) = (768, 0).

**Coin near bottom-left:**  
Bottom-left of screen is (0, 600). "Near" might mean 20px in from each edge. The coin sprite is 16×16. Place it at (20, 600 − 20 − 16) = (20, 564).

This kind of arithmetic is something you do constantly in game development. It becomes muscle memory.

---

## The Workflow (copy this)

This is the standard draw loop pattern for a 2D game. Memorize it now; it doesn't change.

1. **Clear the screen.** Fill the entire framebuffer with your background color.

2. **Draw background layers.** If you have a background image or color gradient, draw it first. It will be under everything else.

3. **Draw game objects in back-to-front order.** Things further "behind" are drawn first; things in front are drawn last and appear on top. (In 2D, this is called the **painter's algorithm** — you paint the background first, then foreground objects on top, just like a real painter.)

4. **Draw UI / HUD last.** Health bars, score, menus — these always appear on top of the game world.

5. **Present / flip the buffer.** Tell the graphics system you're done for this frame and it should show the result.

Concretely in Python/Pygame pseudocode:

```python
# Inside your game loop (from L02):
while running:
    handle_events()

    # --- Draw phase ---
    screen.fill((30, 30, 30))          # 1. Clear (dark gray background)

    screen.blit(background_image, (0, 0))    # 2. Background

    screen.blit(enemy_sprite, (enemy.x, enemy.y))   # 3a. Back objects
    screen.blit(player_sprite, (player.x, player.y)) # 3b. Front objects

    draw_hud(screen, score, health)    # 4. UI

    pygame.display.flip()              # 5. Present
```

The order within step 3 matters. If the player should appear in front of the enemy, draw the enemy first. Whatever is drawn last appears on top.

---

## Produce the Artifact

This section walks you through the self-check for this rung. After completing it, you can say you own Rung 3.

### Part A: Coordinate Computation

**Setup:** You have a 640×480 window. The origin is the top-left corner. x increases to the right. y increases downward (y-down).

You have a sprite that is 48×48 pixels. Its anchor point is the top-left corner of the sprite.

**Question 1:** Where do you place the sprite to center it on screen?

Work:
- Screen center: x = 640/2 = 320, y = 480/2 = 240
- Sprite is 48×48; to center it, shift its top-left corner left and up by half its size
- x = 320 − 24 = 296
- y = 240 − 24 = 216
- **Answer: (296, 216)**

Verify: The sprite occupies columns 296–343 and rows 216–263. Center of that range: column (296+343)/2 = 319.5 ≈ 320. Row (216+263)/2 = 239.5 ≈ 240. Close enough (the half-pixel is the classic even-dimension centering issue).

**Question 2:** An enemy spawns 50 pixels from the right edge, 30 pixels from the top. The enemy sprite is 32×32. Where does the top-left corner of the sprite go?

Work:
- 50 pixels from the right edge: x = 640 − 50 − 32 = 558
- 30 pixels from the top: y = 30
- **Answer: (558, 30)**

**Question 3:** You're using a y-up engine (like Unity 2D with default camera). The camera is centered on (0, 0) and shows a 10-unit-tall, 16-unit-wide region of the world. A sprite is at world position (3, −2). Is it in the upper or lower half of the screen?

Work:
- y-up means positive y goes up. y = −2 is below the origin.
- The camera center is at y = 0. The lower half of the screen corresponds to negative y values.
- **Answer: Lower half of the screen.**

This is the y-up vs y-down confusion in practice. In a y-down framework, y = −2 would be above the center (partially off-screen). Always know which convention you're in.

### Part B: Why Clear?

Write this out in your own words without looking at the lesson. Then compare.

*"I clear the screen at the start of every frame because the framebuffer persists between frames. If I don't clear it, objects drawn last frame are still in the buffer — they just sit there. When I draw this frame's objects at their new positions, the old positions are still visible. The result is visual ghosting: every previous position of a moving object smears across the screen. Clearing overwrites every pixel with a fresh background color, guaranteeing a clean slate before I layer in the new frame's content."*

If you can reproduce that reasoning without the notes, you have the concept.

### Part C: Manual Draw Order Exercise

You have these objects to draw in a single frame:
- Sky background (full screen)
- Mountains (back of scene)
- Trees (middle of scene)
- Player character (front of scene)
- Score counter (UI)

Write them out in the order you'd draw them, and explain in one sentence why that order is correct.

Correct order: Sky → Mountains → Trees → Player → Score.

Reason: Each object is drawn on top of whatever was already in the buffer. Drawing back-to-front ensures foreground objects cover background objects, and UI covers everything.

---

## Pitfalls

**1. Forgetting to clear the screen.**  
You see a smear of every position a moving object has ever occupied. The screen looks like a long-exposure photograph of your game.

*Fix:* Add `screen.fill(background_color)` (or equivalent) as the very first line of your draw phase, before any other draw call.

**2. Assuming y-up when the framework uses y-down (or vice versa).**  
Moving the player "up" makes them go down on screen. Enemies spawned "above" the player appear below. Everything is mirrored vertically.

*Fix:* Read your framework's documentation. Test immediately: draw a rectangle at (0, 0) and confirm it appears in the top-left. Move it to (0, 100) and confirm it moves down. That tells you definitively which convention you're in.

**3. Drawing in the wrong order (back objects appear in front).**  
A tree appears in front of the player. A UI element appears behind a game object.

*Fix:* Draw objects in strict back-to-front order. If you're pulling from a list, sort by a "depth" or "z" value before drawing.

**4. Off-by-one at screen edges.**  
You place a 32px sprite at x = 800 expecting it to sit at the right edge of an 800px-wide window. It's invisible — it starts just past the last pixel.

*Fix:* The rightmost visible x for a 32px sprite is (window_width − sprite_width) = 800 − 32 = 768. Think of it this way: the last visible pixel column is at index 799 (0-indexed). Your sprite's left edge must be at 800 − 32 = 768 so its right edge lands at 799.

**5. Anchoring confusion — sprite appears offset from its intended position.**  
You place the player at (400, 300) to center them, but they appear with their top-left corner at the center, not their center.

*Fix:* Know your anchor. If the API anchors to the top-left (most 2D APIs do), subtract half the sprite dimensions to center it: draw at (400 − width/2, 300 − height/2). Some engines let you set the anchor to center; use that if available.

**6. Integer vs. float position confusion.**  
You move a sprite by 0.5 pixels per frame and notice it doesn't move at all (because the position is stored as an integer and 0.5 rounds to 0).

*Fix:* Store positions in floating-point variables. Convert to integers only at draw time. The common pattern: `draw_sprite(int(x), int(y))` while `x` and `y` are floats.

**7. Drawing UI below game objects.**  
Health bar appears behind the enemy. Score counter is hidden by a background tile.

*Fix:* Always draw UI last. No game world object should be drawn after UI elements, unless it's intentional (rare effect where an object appears to float above the UI).

---

## Terms Used

- **Coordinate system** — A formal framework for describing positions using numbers. In 2D, two numbers (x, y) are used.

- **Origin** — The reference point of a coordinate system, where x = 0 and y = 0. In most 2D game frameworks, the origin is the top-left corner of the window.

- **x-axis** — The horizontal axis. Positive x goes right in virtually every 2D game system.

- **y-axis** — The vertical axis. Positive y goes up in y-up conventions (math, Unity 3D, Godot 3D); positive y goes down in y-down conventions (most 2D game frameworks, HTML Canvas, Pygame, SDL).

- **y-up convention** — Coordinate system where positive y points upward. Common in 3D engines and mathematics.

- **y-down convention** — Coordinate system where positive y points downward. Common in 2D game frameworks and display systems; inherited from how raster displays scan pixels.

- **Screen space** — The coordinate system that maps directly to pixels on your actual window. (0, 0) is the top-left corner, and the bottom-right is (window_width − 1, window_height − 1).

- **World space** — The coordinate system of the game world itself. May be larger or differently scaled than screen space. A camera or viewport maps world space to screen space.

- **Pixel** — The smallest addressable unit of a display. In software, it is a color value stored in the framebuffer; on a physical screen, it is a tiny light-emitting element.

- **Framebuffer** — A region of memory containing one color value per pixel for the entire window. Drawing operations write into this buffer; displaying a frame reads from it and sends values to the display hardware.

- **Canvas** — Term used in web development (HTML5 `<canvas>`) and some other systems for a drawable surface — functionally equivalent to a framebuffer for our purposes.

- **Clearing the screen** — Overwriting every pixel in the framebuffer with a single background color at the start of each frame, to eliminate the previous frame's image before drawing the new one.

- **Drawing primitive** — A basic geometric shape that a graphics system knows how to draw directly: rectangle, circle, line, point, image/sprite.

- **Sprite** — A 2D image (typically a PNG or similar) used to represent a game object. Drawn at a position (x, y) which usually refers to its top-left corner (or a configurable anchor point).

- **Anchor point / pivot** — The point within a sprite that corresponds to its (x, y) position. Commonly the top-left corner in basic 2D APIs, but can be set to center, bottom-center, etc. depending on the engine.

- **Painter's algorithm** — A back-to-front drawing order strategy: draw objects that are further "behind" first, then objects closer to the viewer on top. So named because painters traditionally work from background to foreground.

- **Double buffering** — A technique using two framebuffers: one is displayed while the other is being drawn. When drawing is complete, the buffers are swapped. Prevents screen tearing.

- **Present / flip** — The operation that signals the graphics system your frame is complete and it should show the buffer's contents on screen (swapping buffers if double-buffering is in use).

- **Clipping** — The process of not drawing pixels that fall outside the window boundary. If a sprite is half off-screen, only the visible half is drawn.

---

## Going Deeper

### Before You Move On

Work through these exercises with actual code before climbing to Rung 4:

1. **Draw four colored rectangles** — one in each corner of your window. Use the coordinate math to compute exact positions. Run it. Adjust until each rectangle is flush with its corner.

2. **Draw a rectangle at the center of the screen.** Use the centering math from the artifact section. Confirm visually.

3. **Comment out your clear call.** Move the center rectangle to a new position by changing its x and y. Run the game and watch it ghost. Uncomment the clear call. Run again. The difference should be visceral — you'll never forget to clear after seeing the ghost trail.

4. **Try a y-axis experiment.** Draw a rectangle at (100, 50). Then at (100, 150). Confirm that (100, 150) appears lower on screen (not higher). If it doesn't, you're in a y-up framework and you need to adjust your mental model.

5. **Layer three objects** — a background rect, a "character" rect, and a "score" text or smaller rect — in the correct painter order. Then deliberately reverse the order and observe how the character disappears behind the background.

### Optional Reading

If you want to go deeper on display hardware and why the y-down convention exists, search for "raster scan display history" or "CRT beam scanning." It's genuinely interesting context about how television technology shaped software conventions that persist to this day.

If you're working in a 3D engine's 2D mode (like Unity's 2D mode or Godot 2D), also look up your engine's documentation on the "Camera2D" or "2D camera" component. Understand how it maps world coordinates to screen coordinates — this becomes essential the moment you want the camera to follow your player.

### The Bridge to Rung 4

You now know where things live. You can put any object at any position on screen, you know what the numbers mean, and you understand why the draw loop starts with a clear.

But right now your objects just sit there. Nothing moves because nothing is responding to input. The coordinate system becomes genuinely exciting the moment you can reach in and push things around.

Rung 4 — **Reading the Player** — is about exactly that. You'll learn how the game loop captures keyboard presses, mouse position, and gamepad state each frame, and how you translate those raw inputs into changes to your objects' (x, y) positions. The game loop you built in L02, the coordinates you own in L03, and the input you'll learn in L04 combine into a character you can actually move. That's the first moment a game feels alive.
