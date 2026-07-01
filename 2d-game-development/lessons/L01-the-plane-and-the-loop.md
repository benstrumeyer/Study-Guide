# L01 — The Flat World, the Coordinate Grid, and the Heartbeat of a Game

> **Everything you will ever build lives inside two numbers and a repeating clock**: every sprite, every collision, every animation is just a point on a flat grid that gets redrawn sixty times a second.

**Tier:** Beginner  ·  **Lesson handle:** Open any engine or canvas, set up a running loop, and draw one static image at an exact pixel coordinate that redraws every frame.

---

## Intuition

Picture an old-fashioned dot-matrix graph-paper notebook — the kind with light blue grid lines running both horizontally and vertically across every page. Each tiny square on that grid has an address: you can describe any square by saying how far right it is from the left edge and how far down it is from the top edge.

Now imagine you're a medieval cartographer and you've been hired to animate a painting. You have a single canvas on an easel. Every sixtieth of a second, a bell rings. When the bell rings, you do exactly three things in strict order: you paint the entire canvas white (erasing everything that was there before), you paint whatever objects belong on the canvas right now at their current positions, and then you step back and let the audience look at it for the fraction of a second until the next bell. The audience sees a smooth, moving picture — but what actually happened was sixty full repaints per second, each one slightly different from the last.

That bell, that strict three-step ritual, and that grid are the entire foundation of 2D game development. Every engine — Unity, Godot, Pygame, Phaser, Love2D, MonoGame — is at its heart just a very fast bell-ringer sitting on top of a coordinate grid.

This lesson will make those two ideas completely solid in your mind so that every lesson that follows has somewhere to land.

---

## What's Actually Happening

### The 2D Coordinate System

A 2D coordinate system is a way of giving every point on a flat surface an unambiguous address using exactly two numbers. By convention, those numbers are called **x** and **y**.

- **x** increases to the right.
- **y** increases downward (in almost every game engine and screen API in existence).

That second point is the one that trips up almost everyone who has done any math. In school, you almost certainly learned that y goes **up** — the Cartesian plane from algebra class. On a computer screen, y goes the other way. The very top-left corner of your display is `(0, 0)`, and as you move toward the bottom of the screen, y gets larger.

Why? Historical accident, largely. Cathode-ray tube televisions drew their image by moving an electron beam from the top-left corner across and then stepping one line downward, repeating until they reached the bottom. The hardware engineers who designed the first computer displays adopted the same convention, and it stuck so completely that virtually every graphics API — OpenGL NDC space excluded — uses top-left as the origin.

The **origin** is the point `(0, 0)`. Think of it as the nail from which your canvas is hung. Everything else is measured relative to it.

The **axes** are the two invisible reference lines that cross at the origin: the horizontal one is the x-axis, and the vertical one is the y-axis.

Here is the mental picture worth burning into memory:

```
(0,0) -------- x increases -------->
  |
  |
  y increases
  |
  |
  v
```

When someone says "move the player right," they mean increase x. When they say "move the player down the screen," they mean increase y. When you see a jump arc — player going up and then coming back down — what you are seeing in screen space is y first decreasing (getting smaller, moving up the screen) and then increasing (getting larger, moving down the screen). Physics libraries often work in a math-y-up coordinate system internally and convert back; don't worry about that yet. For now, just know: screen y goes down.

### Pixels and Resolution

A **pixel** (short for "picture element") is the smallest addressable dot on a display. Your monitor is a rectangular grid of pixels, each one capable of being set to an independent color. When a game says it runs at 1920×1080, it means the render target is 1920 pixels wide and 1080 pixels tall, giving you a grid of 2,073,600 individually addressable dots.

Your game does not actually put pictures directly on a physical monitor. It draws into a **render target** — a block of memory organized exactly like that pixel grid — and then the graphics driver copies that finished image to the screen. You can think of the render target as a scratch canvas that lives entirely in memory. When the copy to screen happens, that's the "present" step.

Resolution matters because it defines the coordinate range you're working with. On a 1920×1080 target, valid x coordinates run from 0 to 1919 and valid y coordinates from 0 to 1079. A pixel at `(1920, 0)` would be one pixel off the right edge — it doesn't exist, and trying to draw there will either be silently ignored or cause a crash, depending on the API.

Game developers often design their games at a fixed **logical resolution** — say, 320×180 pixels — and then scale that up to fill whatever physical screen is present. This lets you reason about positions in simple numbers and not worry about whether the player is on a phone or a 4K monitor. Scaling is a topic for later rungs; for now, pick one resolution, stick with it, and know that every coordinate you write is in pixels relative to the top-left corner.

### What a Frame Is

A **frame** is one complete cycle of the game: compute the new state of the world, draw that state to the render target, present it. Like a single frame of film.

When someone says a game runs at 60 frames per second (60 FPS), they mean the three-step cycle completes sixty times every second. Each frame therefore has a budget of roughly 16.7 milliseconds (1000 ms / 60) to do all its work before the next frame must begin. At 30 FPS the budget doubles to ~33 ms; at 120 FPS it tightens to ~8.3 ms.

The number of frames per second is not fixed by you — it is the result of how much work fits into each time slice. Keeping your logic fast enough to hit your target frame rate is a central concern of game development, but it is far in the future for a beginner. Right now, "frames per second" just means "how many times the loop runs per second."

### The Game Loop

The **game loop** is the loop that runs your game. It is, almost always, a `while (true)` — an infinite loop that keeps running until the player quits. Each iteration of the loop is one frame.

The loop has three mandatory phases, in this order:

#### 1. Process Input (sometimes called "poll events")

Before you can update the world, you need to know what happened since the last frame: did the player press a key? Did they release one? Did the mouse move? Did the window get resized? Every OS and graphics library has an event queue — a list of "things that happened" — that accumulates between frames. At the start of each frame you drain that queue, reading and reacting to each event. If you skip this step, the OS may freeze your window (because it thinks your application has stopped responding) and the player's keyboard will seem to do nothing.

#### 2. Update

This is where the game's logic lives. You move characters, run physics, check for collisions, tick timers, update animations. The critical rule: **update changes game state, it does not draw anything.** Keeping update and render cleanly separated is the single most important structural habit you will build on this rung.

Update typically receives a "delta time" — the number of seconds (or milliseconds) that have elapsed since the last frame. Using delta time lets your game run at the same apparent speed regardless of frame rate. If the player's speed is 200 pixels per second and delta time is 0.016 seconds (one frame at 60 FPS), you move them `200 × 0.016 = 3.2` pixels. On a slower machine doing 30 FPS the delta is 0.033 and you'd move `200 × 0.033 = 6.6` pixels — two frames' worth in one frame, which keeps the apparent velocity constant.

For this lesson, since nothing is moving yet, you can ignore delta time. It becomes crucial the moment things start moving.

#### 3. Render

The render phase has its own three-step sub-sequence that is so universal it deserves its own name: **clear → draw → present**.

- **Clear**: Wipe the render target to a solid background color (or to transparent black). This erases whatever was drawn in the previous frame. If you skip this step, sprites from every frame accumulate on screen — old positions smear across the screen like a ghostly trail. This is occasionally useful as a visual effect; as an accident it looks terrible.
- **Draw**: Issue drawing commands for everything that should be visible this frame. Sprites, backgrounds, UI elements, debug rectangles. Each "draw" command writes pixels into the render target (in memory), but does not yet touch the physical display.
- **Present** (also called "swap" or "flip"): Copy the completed render target to the physical display. Many graphics APIs use **double buffering**: while one buffer is being displayed, you draw into a second buffer; when you call present, the two buffers swap. The player never sees a half-drawn frame.

In pseudocode:

```
initialize()

while game_is_running:
    poll_events()

    delta = time_since_last_frame()
    update(delta)

    clear(background_color)
    draw_everything()
    present()
```

That's the whole thing. No matter how complex a game you eventually build, this structure will still be recognizable at its center.

### Drawing a Single Sprite

A **sprite** is a 2D image — usually a PNG or similar — that you paste onto the render target at a given position. The minimum information you need to draw a sprite is:

1. Which image to draw.
2. Where to draw it: an (x, y) position.

Most engines allow you to specify where the image's **anchor** or **origin** lands relative to the coordinate you provide. By default, many engines use the top-left corner of the image as the anchor — so if you draw a 64×64 sprite at position `(100, 50)`, the top-left corner of that image lands at pixel `(100, 50)` and the image extends to `(163, 113)`. Some engines default to the center. Check your engine's documentation; this trips up beginners who wonder why the image seems "offset."

Loading an image and telling the engine "draw this at (x, y)" is the atomic operation of 2D game development. Everything else — animation, physics, particles, UI — is built on top of repeated calls to this single primitive.

### The Render Target and the Canvas

A **render target** is the surface you draw into. In web development, the HTML `<canvas>` element plays this role — it is a rectangle in the DOM that JavaScript can draw into pixel by pixel. In Pygame, it is the `Surface` you get from `pygame.display.set_mode()`. In Godot, you typically draw into a Viewport. In Love2D, the window itself is the default render target.

The key insight: you are never writing pixels directly to a physical screen. You are writing to a block of memory, and the graphics system is responsible for getting that memory to the display. This indirection is what makes features like scaling, post-processing, and render-to-texture possible — all topics for later rungs.

---

## The Workflow (copy this)

This is the pattern for every new project, every new engine, every new prototype. The steps are always the same:

1. **Create a window** with a fixed width and height (e.g., 800×600). Name it something descriptive. This also creates your render target.

2. **Load your image** before the loop starts. Loading from disk is slow; you do it once at startup, not every frame.

3. **Enter the game loop** — the `while true` that runs until the player closes the window or presses Escape.

4. Inside the loop, **poll events** first. Handle "window closed" by setting a flag that exits the loop. Anything else can be ignored for now.

5. **Update**: for this lesson there is nothing to update — the sprite is not moving.

6. **Clear** the screen to a solid color. Pick something that contrasts with your sprite so you can tell it's drawing.

7. **Draw** the sprite at a specific (x, y) position you choose in advance.

8. **Present** the frame.

9. After the loop exits, **clean up** — release resources, close the window, quit the audio system if you started one. Most engines handle this in a quit or destroy function.

Here is what that looks like in a few different environments (illustrative pseudocode and real engine examples):

**HTML Canvas (JavaScript)**
```javascript
const canvas = document.getElementById("game");
const ctx = canvas.getContext("2d");

const img = new Image();
img.src = "hero.png";

function loop() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);
    ctx.fillStyle = "#222233";
    ctx.fillRect(0, 0, canvas.width, canvas.height);
    ctx.drawImage(img, 100, 50);
    requestAnimationFrame(loop);
}

img.onload = () => requestAnimationFrame(loop);
```

`requestAnimationFrame` is the browser's game loop — it calls your function before each screen repaint, typically 60 times per second. It handles timing for you. The clear step here is `clearRect` (or filling a solid rectangle), the draw step is `drawImage`, and the present step is implicit — the browser handles swapping buffers.

**Pygame (Python)**
```python
import pygame

pygame.init()
screen = pygame.display.set_mode((800, 600))
pygame.display.set_caption("L01")
clock = pygame.time.Clock()

hero = pygame.image.load("hero.png").convert_alpha()

running = True
while running:
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            running = False

    screen.fill((34, 34, 51))          # clear
    screen.blit(hero, (100, 50))       # draw
    pygame.display.flip()              # present

    clock.tick(60)

pygame.quit()
```

`clock.tick(60)` caps the loop at 60 FPS by sleeping for however long is left in the 16.7 ms budget after the frame's work is done. Without it, the loop runs as fast as the CPU can go — thousands of times per second — which is wasteful and makes delta-time reasoning harder.

**Love2D (Lua)**
```lua
local hero

function love.load()
    hero = love.graphics.newImage("hero.png")
end

function love.update(dt)
    -- nothing to update yet
end

function love.draw()
    love.graphics.clear(0.13, 0.13, 0.2)
    love.graphics.draw(hero, 100, 50)
end
```

Love2D gives you three named callbacks instead of an explicit loop — `love.load` runs once, `love.update(dt)` and `love.draw()` are called every frame by the framework. The framework calls them in the right order and handles present for you. Under the hood, it is still clear → draw → present, every frame.

**Godot 4 (GDScript)**

In Godot you typically don't write the game loop yourself. Instead, you add a `Sprite2D` node to a scene, assign a texture to it, and set its `position` property. Godot's engine loop calls `_process(delta)` and `_draw()` on your nodes automatically. To draw a sprite at a fixed position, you just set `position = Vector2(100, 50)` in `_ready()` and do nothing else. The loop is completely managed for you.

The point of all these examples is to see the same three-step pattern — clear, draw, present — regardless of which layer of abstraction you're working at.

---

## Produce the Artifact

By the end of this lesson you should be able to sit down at any environment you have available — browser, Pygame, Love2D, Godot, Unity, anything — and produce the following from scratch without looking things up:

**A running window with a single image drawn at a specific pixel position, redrawing cleanly every frame.**

Here is how to verify you've actually done it:

### Step 1: Confirm the loop is running

Add a counter variable that starts at 0. Increment it by 1 each frame. Print it to the console every 60 frames (so once per second). You should see it print `60`, `120`, `180`, and so on. If it stops printing, the loop froze. If it races into the thousands per second, you haven't capped your frame rate.

### Step 2: Confirm the clear step is working

Temporarily change the background color to something garish — bright red or lime green. Run the game. If the screen is solid that color (no flickering, no ghosting), the clear is working. Change it back to something neutral.

### Step 3: Confirm the sprite is visible and at the right position

Your sprite should appear at the position you specified. To verify the coordinates are doing what you think:

- Set position to `(0, 0)`. The sprite's anchor (usually top-left corner) should be exactly in the corner of the window.
- Set position to half the window width and half the window height — say, `(400, 300)` for an 800×600 window. The anchor should be in the center of the screen. If your sprite is 64×64 and you want the sprite's center to be at the screen's center, you'd use `(400 - 32, 300 - 32)` = `(368, 268)` for a top-left-anchored draw.
- Set position to `(windowWidth - imageWidth, windowHeight - imageHeight)`. The sprite should be snug in the bottom-right corner.

### Step 4: Confirm the sprite is redrawn every frame

Without changing position, verify visually that the image looks stable and crisp. Now artificially break the clear step — comment it out — and see what happens when you drag the window or if anything moves. You should see ghosting or artifacts. Then restore the clear.

### Step 5: Measure your frame rate

Most engines have a way to display FPS. In Pygame, `clock.get_fps()` returns the current rate. In Love2D, `love.timer.getFPS()`. Display it in the window title or print it. Confirm you're hitting roughly your target (60 FPS is fine; lower on slow hardware is expected).

Once all five checks pass, you have the artifact. The lesson is done.

---

## Pitfalls

**1. The image loads inside the loop.**

Loading an image from disk takes milliseconds — sometimes tens of milliseconds. Inside a loop that must complete in under 17 ms, a disk read is catastrophic. The frame rate will tank or stutter every time the load call runs. Worse, on some APIs you'll create a new texture object every frame and leak GPU memory.

*Fix:* Load all assets exactly once before the loop starts. Store them in variables. Reference those variables during draw.

---

**2. The clear step is missing or in the wrong order.**

If you draw before you clear, the previous frame is still underneath and shows through wherever the new frame is transparent. If you skip the clear entirely, every frame's sprites accumulate on screen. If you clear after presenting instead of before drawing, you'll flash a blank frame.

*Fix:* Clear → draw → present. Exactly that order, every time. Make it a mantra.

---

**3. Confusion about what (0, 0) means.**

Beginners often expect `(0, 0)` to be the center of the screen (because graph paper from school). In screen space, `(0, 0)` is the top-left corner.

*Fix:* Draw a test sprite at `(0, 0)` and at half-window dimensions. See where they land. Recalibrate your intuition. Then internalize: origin = top-left, y goes down.

---

**4. The loop runs millions of times per second (no frame cap).**

Without a frame cap, your CPU runs the loop as fast as it physically can. A 4 GHz CPU can execute hundreds of millions of simple operations per second. A game loop doing nothing useful will peg one CPU core at 100% constantly. On a laptop this drains the battery in an hour and makes the fan scream. It also makes delta-time calculations unstable since the delta between frames becomes a tiny, erratic number.

*Fix:* Use your engine's built-in frame cap mechanism. In Pygame, `clock.tick(60)`. In Love2D, set `t.window.vsync = true` in `conf.lua`. In HTML Canvas, `requestAnimationFrame` handles this automatically by tying to the monitor's refresh rate. In Godot, VSync is on by default.

---

**5. The sprite appears at the wrong position because of anchor confusion.**

You set position to `(400, 300)` expecting the sprite to be centered on screen, but the top-left corner of the image lands at `(400, 300)` and the sprite's center is actually at `(400 + halfWidth, 300 + halfHeight)`.

*Fix:* Understand what your engine uses as the anchor point for drawing. Most 2D drawing APIs default to top-left. To center a sprite on a point `(cx, cy)`, draw it at `(cx - imageWidth/2, cy - imageHeight/2)`. Some engines (Godot's Sprite2D, for example) default to center anchor — check the docs for your specific tool.

---

**6. The window is created but never shown, or the loop exits immediately.**

This happens when event polling is set up incorrectly and the "quit" event is triggered before the first frame, or when the window creation fails silently.

*Fix:* Add a print statement right inside the loop's first line to verify the loop is actually running. If it prints once and stops, something is triggering the exit condition immediately. Check that your quit-event detection is only triggered by the actual close event, not by default.

---

**7. Transparent pixels appear black.**

You loaded a PNG with transparency, but instead of seeing through to the background, transparent areas appear black. This is a format mismatch: the image was loaded as an opaque surface, and the alpha channel was discarded.

*Fix:* In Pygame, use `.convert_alpha()` after `image.load()`. In HTML Canvas, this is handled automatically. In other engines, make sure you're loading as RGBA rather than RGB.

---

**8. The image is blurry when the window is resized or on high-DPI displays.**

On Retina/HiDPI monitors, the physical pixel density can be 2x or 3x the logical resolution. Your canvas might be internally 2x smaller than the physical display, so pixels get stretched and blurred.

*Fix:* For this rung, ignore it — just work in a fixed resolution and don't resize the window. Scaling and DPI handling is a topic for a much later rung. Note the issue exists so you aren't baffled when you first see it.

---

## Terms Used

- **2D coordinate system**: A method of describing any point on a flat surface using two numbers, x and y, measured from an origin.
- **Origin**: The point `(0, 0)` from which all coordinates are measured. In screen/game coordinates, this is the top-left corner of the window.
- **x-axis**: The horizontal axis. Positive x points right.
- **y-axis**: The vertical axis. In screen space, positive y points downward (the opposite of school math).
- **y-down convention**: The widespread agreement among graphics APIs and game engines that y increases toward the bottom of the screen.
- **Pixel**: The smallest individually addressable point on a display or in a render target.
- **Resolution**: The dimensions of a render target or display in pixels — e.g., 1920×1080 means 1920 pixels wide and 1080 tall.
- **Logical resolution**: A fixed coordinate space your game is designed for, which may be scaled up to fill larger physical displays.
- **Render target**: A region of memory organized as a grid of pixels that you draw into. Not the physical screen, but the in-memory canvas that eventually gets copied to it.
- **Canvas**: Often used as a synonym for render target, particularly in web development (HTML `<canvas>` element).
- **Frame**: One complete cycle of the game loop: process input, update game state, render the scene.
- **Frames per second (FPS)**: How many complete frames the game loop executes in one second. 60 FPS is common; the budget per frame at 60 FPS is ~16.7 ms.
- **Game loop**: The infinite loop at the heart of every game. Runs continuously — polling input, updating state, and rendering — until the game is quit.
- **Update**: The phase of the game loop where game logic runs. Movement, physics, AI, collision detection. No drawing happens here.
- **Render**: The phase of the game loop where drawing happens. No game-state changes should happen here.
- **Clear**: The act of wiping the render target to a solid color (or transparent black) at the start of the render phase, removing the previous frame.
- **Draw**: Issuing commands to place pixels into the render target.
- **Present** (also: swap, flip): Copying the completed render target to the physical display so the player can see it. In double-buffered systems, this swaps the back buffer to the front.
- **Double buffering**: A technique where two render targets alternate: one is displayed while the other is being drawn into, preventing the player from seeing a half-drawn frame.
- **Sprite**: A 2D image (usually PNG or similar) drawn at a position on the screen.
- **Anchor / pivot**: The point on a sprite used as its reference when placing it at an (x, y) coordinate. Common defaults are top-left corner or center.
- **Delta time**: The elapsed time (in seconds) between the current frame and the previous frame. Used to make game logic frame-rate independent.

---

## Going Deeper

Before moving on, build comfort with this rung by doing each of the following:

- **Draw multiple sprites at different positions.** Add three or four images at different (x, y) coordinates. Understand that draw order matters — the last image drawn is on top. This is called the painter's algorithm.

- **Make the background color change over time.** Even without moving sprites, you can change the clear color each frame — maybe slowly cycling through hues. This exercises your loop without touching physics.

- **Overlay text showing the current FPS.** Every engine has a way to render text. Find it, render the FPS in the top-left corner. You'll use this debugging tool constantly.

- **Try intentionally breaking each step.** Remove the clear and watch ghosting. Remove present (in engines where it's explicit) and see a frozen frame. Move the draw call outside the loop and see nothing update. Breaking things deliberately is how you understand what each part is actually doing.

- **Read your engine's documentation on the window and display setup.** Understand: what is the default anchor for image drawing? How do I query image width and height? How do I cap frame rate? These three facts will unblock 90% of beginner confusion.

---

You now understand the flat world your game lives in and the heartbeat that drives it. Every game ever made, from Pong to a AAA open-world title, runs on this foundation — a coordinate grid and a loop that never stops.

The next rung takes the single static sprite you just drew and asks: what if that sprite isn't one picture, but many pictures packed side by side into a single image? What if each frame of an animation is just a different rectangular window into that big image, swapped out on a schedule? That's the topic of **L02 — Sprites and Sprite Sheets**: how to store many images efficiently, how to cut them back out at runtime, and how to play them as animation. By the time you finish L02, your static hero will have legs — literally.
