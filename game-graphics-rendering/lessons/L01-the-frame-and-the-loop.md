# L01 — The Frame and the Loop: Why Games Redraw the World 60 Times a Second

> **The flip-book principle**: Every moving image you have ever seen on a screen — a game, a movie, a cartoon — is a lie. It is thousands of still pictures shown so fast your brain stitches them into motion.

**Tier:** Beginner  ·  **Lesson handle:** Explain to a non-technical friend why a game throws away the picture and draws a brand-new one dozens of times per second, and sketch the update-then-render loop on paper.

---

## Intuition

Picture a flip-book — the cheap little paper kind you might have made in the corner of a school notebook. You draw a stick figure on the first page. On the second page you draw it with one leg slightly forward. Third page, both legs mid-stride. Keep going for a hundred pages, and when you rifle through the stack with your thumb, the stick figure appears to run.

Each individual page is static. The figure does not move on the page. What creates the illusion of motion is *replacement*: page one disappears and page two takes its place, then page three, then four, fast enough that your visual system — which evolved to track continuously moving prey and predators, not flickering sheets of paper — decides it is seeing one moving thing.

Your monitor works exactly the same way. The image on the screen right now is not animated. It is a frozen grid of colored dots. The feeling of motion, the spinning sword, the flowing river, the character walking — comes from the monitor replacing that frozen grid with a new one, over and over, many times every second.

A game is a machine that generates those replacement images as fast as it can, using whatever happened in the game world since the last image was produced.

That is the whole idea. Everything else in this guide is detail.

---

## What's Actually Happening

### The Screen Is Just a Grid of Lights

Your monitor is a flat rectangle packed with millions of tiny light sources called pixels (we will spend all of Lesson 2 on pixels). Each pixel can be told to emit a particular color. The monitor scans through all of its pixels — typically left to right, top to bottom — and sets each one to the color it has been told to display. On a modern display this scan happens at a fixed rate set by the hardware: 60 times per second on most consumer monitors, 144 or 240 times per second on gaming monitors, and so on. This rate is the **refresh rate**, measured in hertz (Hz). A 60 Hz monitor updates its grid 60 times per second whether or not your game gives it a new image.

Here is the crucial implication: the monitor does not wait for interesting things to happen. It just relentlessly refreshes. If you handed it the same image repeatedly, you would see a perfectly still picture, because every refresh shows the same colors. Motion only appears when the image changes between refreshes.

### What Is a Frame?

A **frame** is one complete still image — one "page" of the flip-book. In a game, every frame is a picture of the game world at one instant in time: where every character stands, what the lighting looks like, what particles are in the air, what the UI says. The game's job is to produce frame after frame, continuously, forever, for as long as the player is playing.

The number of frames the game produces per second is called the **frame rate** or **frames per second (FPS)**. At 60 FPS the game is producing sixty unique still images every second and handing them to the display one after another. Your brain does the same trick it does with the flip-book and perceives smooth motion.

Why does this matter to game developers? Because the frame rate is the single most visible measure of a game's performance. Too low and the game looks choppy; the player can see the individual "pages" of the flip-book. Common thresholds you will hear discussed:

- **Below ~15 FPS**: Visibly slideshow-like. Unplayable for action games.
- **Around 24 FPS**: The traditional cinema standard. Acceptable for slow-paced content with motion blur, but uncomfortable for interactive games because input latency becomes noticeable.
- **30 FPS**: The historical minimum for console games. Playable, and many games are deliberately locked here to spend the saved time budget on visual quality.
- **60 FPS**: The standard target for smooth, responsive play. Input feels crisp. Most competitive players and developers aim here.
- **120+ FPS**: Noticeably smoother still, especially with a matching high-refresh-rate monitor. Increasingly common as hardware improves.

These are not magic numbers. They are thresholds at which human perception shifts. The difference between 30 and 60 FPS is dramatic; the difference between 120 and 240 FPS is subtle. Most players can tell 30 from 60 easily. Distinguishing 120 from 144 requires careful attention.

### Frame Time: Thinking in Milliseconds

Game developers rarely think in "frames per second" when they are actually building and profiling. They think in **frame time**: the number of milliseconds the game has to produce each frame.

The conversion is simple: frame time in milliseconds = 1000 / FPS.

- 60 FPS → 16.67 ms per frame
- 30 FPS → 33.33 ms per frame
- 120 FPS → 8.33 ms per frame

Why think in time instead of rate? Because time is what you actually budget. You have 16 milliseconds this frame. Your physics simulation takes 4 ms. Your AI decisions take 2 ms. Your rendering takes 9 ms. That adds up to 15 ms, leaving 1 ms of headroom. If you add a new feature that costs 3 ms you will blow your budget and drop below 60 FPS. Time budgeting is how game developers reason about performance, and the millisecond is the unit they work in.

This also clarifies why FPS is not a linear scale. Going from 120 FPS to 60 FPS costs you 8.33 ms — your budget was halved. Going from 60 FPS to 30 FPS costs you another 16.67 ms — also a halving of budget. The pain is symmetric in time, not in the FPS numbers.

### Real-Time vs Offline Rendering

At this point you might ask: if generating one good-looking image is so hard, why do games bother doing it 60 times a second? Why not take longer per image?

This distinction has a name. **Real-time rendering** means producing images fast enough to react to input — typically 30 FPS and above. **Offline rendering** (also called pre-rendered or batch rendering) means taking as long as you need per image, with no regard for time.

A Pixar film is offline-rendered. Each frame of a modern animated film might take hours to compute on a farm of hundreds of machines. The image can be exquisitely detailed because nobody is waiting in real time. But you cannot interact with it. If you press a button nothing changes.

A game is real-time rendered. Each frame must be produced fast enough that the player's input can affect the next frame before they notice a delay. If you move the joystick, the character must start turning within a few milliseconds — otherwise the game feels like it is ignoring you. This hard time constraint forces every design decision in real-time rendering: corners must be cut, approximations made, tricks pulled. The entire discipline of game graphics is about finding approximations that look good enough while being fast enough.

This is not a limitation to apologize for. It is the defining creative constraint of the field. The history of game graphics is a history of brilliant hacks — shadow maps, mip-maps, level of detail, screen-space reflections, baked lighting, temporal anti-aliasing — each one a clever approximation invented because the mathematically correct answer was too slow.

### The Game Loop

So: the game must produce frames continuously, in real time. How? With a structure called the **game loop**.

The game loop is exactly what it sounds like: a loop — a piece of code that runs over and over until you quit the game — and inside that loop, two things happen in order every single iteration:

1. **Update** — advance the state of the game world
2. **Render** — draw the current state of the game world to the screen

That is it. Every game that has ever run on a computer, from Pong to the latest AAA open-world epic, runs some version of this loop.

Let us look at each phase.

#### The Update Phase

The update phase is when the game world advances. This is where:

- Player input is read (keyboard, mouse, gamepad)
- Characters move according to their velocity
- Physics simulation runs (gravity, collisions, cloth, fluids)
- AI makes decisions (enemy pathfinding, behavior trees)
- Animations advance one step
- Game logic runs (health checks, win conditions, spawn timers)
- Audio state updates (which sounds are playing, where they come from)
- Networking receives and applies messages from other players

None of this is visible yet. The update phase is purely about advancing numbers in memory: positions, velocities, health points, animation frame indices, AI state machines. It is the "what is the world like now?" computation.

#### The Render Phase

Once the world state is updated, the render phase translates that state into pixels. This is where:

- The camera's position and orientation determines what is visible
- 3D geometry is projected onto the 2D screen
- Surfaces are shaded (how does light hit this material?)
- Shadows are computed
- Transparent objects are composited
- Post-processing effects are applied (bloom, depth of field, motion blur, color grading)
- The UI is drawn on top

The render phase reads from the game world state but does not write back to it. It is purely output. Its job is to answer: "given that the world is in this state, what picture should the player see?"

When the render phase finishes, the completed image is handed off to the display system. The monitor picks it up on its next refresh.

Then the loop starts over. Update. Render. Update. Render. Update. Render — forever.

#### A Minimal Pseudocode Loop

Here is what the absolute simplest game loop looks like in pseudocode:

```
// Pseudocode — not tied to any specific engine or language
while game_is_running:
    process_input()
    update(delta_time)
    render()
```

Real engines have more ceremony around this — handling variable frame rates, separating physics ticks from render ticks, managing vsync, profiling each phase — but the structure is always recognizably this.

### Delta Time: Making the Loop Frame-Rate Independent

One subtlety worth introducing now: the update phase needs to know how much time has passed since the last frame, because the game world should advance at a consistent rate regardless of how fast the computer is running.

Imagine a character who moves at 5 meters per second. If the loop runs at 60 FPS, each iteration covers 1/60th of a second, so the character should move 5 × (1/60) ≈ 0.083 meters per frame. If the loop runs at 30 FPS, each iteration covers 1/30th of a second, so the character should move 5 × (1/30) ≈ 0.167 meters per frame — twice as far per frame, but the same distance per second.

The elapsed time since the last frame is called **delta time** (often written `dt` in code). Multiplying movement and physics quantities by delta time is what makes a game run at the same speed on a slow laptop and a fast gaming PC, even though the number of frames per second differs.

```
// Pseudocode
position = position + velocity * delta_time
```

Without delta time, a game runs faster on faster hardware — which is why some old games, designed for fixed-speed hardware, run at absurd speeds on modern machines.

### Vsync and Tearing

One more mechanism worth understanding: what happens when the game produces a new frame while the monitor is in the middle of scanning through the old one?

If the game writes a new image to the display buffer while the monitor is halfway through reading the old one, the top of the screen shows one frame and the bottom shows the next. This visual artifact is called **screen tearing** — a horizontal seam that tears across the image when the camera moves.

**Vertical synchronization** (vsync) prevents tearing by locking the game's frame production to the monitor's refresh cycle. The game waits to present its new frame until the monitor finishes the current scan, then swaps. This eliminates tearing at the cost of introducing a small additional delay (up to one frame of latency) and capping your FPS at the monitor's refresh rate.

Adaptive sync technologies (G-Sync from Nvidia, FreeSync from AMD) are a more sophisticated answer: they let the monitor dynamically adjust its refresh rate to match whatever the game is currently producing, eliminating both tearing and the input latency of traditional vsync. You will encounter these when you start working with real rendering pipelines.

### Why Throw Away the Whole Picture?

You now know the mechanism. But there is still something that might feel strange: why does the game redraw *everything* every frame? Surely most of the screen has not changed since the last frame. Could you just update the parts that moved?

This approach — drawing only what changed — is called **dirty-rectangle** or **incremental rendering**, and some systems do use it (certain GUI frameworks, for instance, use damage regions to avoid redrawing static UI elements). But for 3D games it is largely impractical, for two reasons:

**First, almost everything changes every frame.** Even if no objects move, the lighting changes as the sun moves in the sky, shadows shift, ambient occlusion changes with camera position, depth of field changes as the focal point shifts, the skybox rotates slightly. In a dynamic 3D scene, the fraction of pixels that are genuinely unchanged from one frame to the next is small.

**Second, the GPU architecture is designed for wholesale redraws.** Modern GPUs are massively parallel processors optimized to process all pixels simultaneously in a single pass. They are not well-suited to tracking which pixels changed and selectively updating them. Asking a GPU to do incremental updates would fight its architecture. Starting fresh every frame and drawing everything is exactly what GPUs are built for.

There are exceptions: temporal anti-aliasing reuses some information from the previous frame; some renderers accumulate lighting samples across frames; console games sometimes use checkerboard rendering to spread pixel work across two frames. But these are refinements on top of a foundation that redraws the world fresh each frame. The baseline assumption is always: each frame starts blank.

### The Screen as the Final Output

It is worth pausing on something obvious that is easy to overlook: all of this work — the physics, the AI, the lighting, the shading — exists to produce one thing: colored pixels on a screen. There is no physical object. There is no "3D space" the player can touch. Everything is a performance put on for a 2D rectangle of light.

This is liberating once you internalize it. You do not have to simulate reality. You have to *convince the viewer*. If a shadow looks right, it does not matter whether it was computed correctly. If a reflection looks plausible, a fake that runs in 0.1 ms is better than a physically accurate one that takes 10 ms. The output is always a 2D image, and the human looking at it is the only judge. This is the foundational philosophy of real-time rendering.

---

## The Workflow (copy this)

Use this procedure to build the intuition before you touch any code or engine.

1. **Set a target FPS.** Decide: are you designing for 30, 60, or 120 FPS? Write it down.

2. **Compute your frame time budget.** Divide 1000 by your FPS. At 60 FPS you have 16.67 ms. This number is your most important resource.

3. **Draw the loop on paper.** Draw a horizontal timeline. Mark a tick every 16.67 ms. Label each tick "frame N." Inside each frame, draw two boxes: "UPDATE" and "RENDER." This is the game loop. Every frame, in that order, always.

4. **Trace one frame by hand.** Pick a simple scene: a ball bouncing. In the UPDATE box, write: read input, apply gravity to velocity, add velocity to position, check floor collision. In the RENDER box, write: clear screen to black, draw ball at current position. Done — that is one frame.

5. **Advance to the next frame.** The position has changed. Draw the RENDER box output again — the ball is slightly lower. Do this for five frames. You now have five still images. Flip through them in your mind. The ball is falling.

6. **Ask the delta time question.** For each frame, confirm: did you multiply velocity by delta time? If the ball moves 5 pixels per frame at 60 FPS, it will move 10 pixels per frame at 30 FPS — but should travel the same distance per second. Make sure your update uses time, not frame count.

7. **Identify what changes each frame.** In your ball example, what changed? Position. What did not change? The ball's color, its radius, the floor geometry. Note that you redrew everything anyway. Reflect on why that is acceptable.

---

## Produce the Artifact

The lesson handle for this rung is: **Explain to a non-technical friend why a game throws away the picture and draws a brand-new one dozens of times per second, and sketch the update-then-render loop on paper.**

Here is how to do it convincingly:

### Step 1: The Explanation (spoken or written)

Practice saying this out loud, ideally to a real person who knows nothing about programming. Time yourself: you should be able to explain it in under two minutes and have them understand.

A good script:

> "You know how a flip-book works? You draw a stick figure slightly differently on each page, and when you flip through fast enough, it looks like it's moving? A game does that with your whole screen. Sixty times every second, it completely throws away the current picture and draws a brand new one. The new picture shows every character, every object, every shadow in the positions they should be at right now. Your eye can't see individual pictures at 60 per second — it blurs them together into motion, just like the flip-book. 
>
> The reason it redraws *everything* instead of just the parts that moved is that modern graphics cards are built to redraw the whole screen at once, really fast. It's actually faster to wipe the slate clean and start over than to figure out exactly which pixels changed.
>
> And here's the thing that gets people: there's actually a two-step pattern inside each of those sixty updates. First, the game figures out what changed — where did the character move, did any bullets hit anything, what did the player press? That's the 'update' step. Then it takes that updated information and draws a picture of it. That's the 'render' step. Update, then render. Over and over, sixty times a second."

If the person you explain this to asks a follow-up question and you can answer it, you know the material. Common follow-up questions and their answers:

- *"Why not just 30?"* — You can, and many games do. It's a quality tradeoff: fewer frames means more time per frame, which can mean better visuals, but the motion looks choppier and input feels less responsive.
- *"What happens if it takes too long?"* — You drop a frame. The monitor refreshes but the game hasn't finished drawing yet, so it shows the previous frame again. At 60 FPS you'd notice a hiccup. If it happens constantly, the FPS drops.
- *"How does the game know what to draw?"* — The update step stores the whole game world's state as numbers in memory. The render step reads those numbers and turns them into pixels.

### Step 2: The Sketch

On paper (or a whiteboard, or a tablet — anything physical and immediate):

Draw this:

```
+-----------------------------------------------------------+
|  GAME LOOP  (runs forever until player quits)            |
+-----------------------------------------------------------+
|                                                           |
|   Frame 1       Frame 2       Frame 3       Frame 4      |
|  [16.67 ms]    [16.67 ms]    [16.67 ms]    [16.67 ms]   |
|                                                           |
|  +-------+    +-------+    +-------+    +-------+        |
|  |UPDATE |    |UPDATE |    |UPDATE |    |UPDATE |        |
|  | -input|    | -input|    | -input|    | -input|        |
|  | -phys |    | -phys |    | -phys |    | -phys |        |
|  | -AI   |    | -AI   |    | -AI   |    | -AI   |        |
|  +-------+    +-------+    +-------+    +-------+        |
|  |RENDER |    |RENDER |    |RENDER |    |RENDER |        |
|  | -draw |    | -draw |    | -draw |    | -draw |        |
|  | -swap |    | -swap |    | -swap |    | -swap |        |
|  +-------+    +-------+    +-------+    +-------+        |
|                                                           |
+-----------------------------------------------------------+
```

Label every part:
- The outer box: "Game Loop"
- Each column: "Frame N"
- The time: "16.67 ms at 60 FPS"
- The UPDATE box contents: at minimum "read input," "move things," "check collisions"
- The RENDER box contents: at minimum "clear screen," "draw world," "present to monitor"

Add an arrow from the end of Frame 4's RENDER back to the start of Frame 1's UPDATE, curving around. Label it: "starts over immediately."

Now add delta time. Draw a small box between the end of RENDER and the start of the next UPDATE. Label it "measure elapsed time → dt." Show it feeding into the UPDATE box.

You have now committed the loop to muscle memory. When you encounter any game engine — Unity, Unreal, Godot, Pygame, your own hand-rolled engine — you will recognize it immediately.

---

## Pitfalls

1. **Confusing refresh rate with frame rate.**
   Your monitor refreshes at 60 Hz regardless of what your game does. Your game produces frames at whatever rate it can manage. If your game produces 45 FPS on a 60 Hz monitor, the monitor still refreshes 60 times per second — it just shows some frames twice. If your game produces 120 FPS on a 60 Hz monitor, the monitor can only display 60 of those frames; the rest are produced and immediately discarded.
   *Fix:* Think of refresh rate as the display's heartbeat (fixed by hardware) and frame rate as the game's output rate (variable, software-driven). They interact but are not the same thing.

2. **Assuming faster is always better.**
   "Just run at 240 FPS" sounds straightforward until you realize that producing 240 frames per second costs four times as much power and heat as producing 60. Many games deliberately cap their FPS because the extra frames provide diminishing returns in perceived smoothness while burning battery on laptops or generating excess heat on consoles.
   *Fix:* Frame rate is a quality/cost tradeoff. The right target depends on the platform, the genre, and the visual quality budget. Locked 30 FPS with stable frame pacing often feels better than unlocked FPS that bounces between 45 and 75.

3. **Forgetting delta time in update logic.**
   Tying movement or physics to frame count instead of elapsed time is one of the oldest bugs in game development. The game runs fine in testing, then runs twice as fast on a faster machine, or half as fast when a background process steals CPU time.
   *Fix:* Every velocity, acceleration, and time-dependent quantity in your update phase must be multiplied by `delta_time`. No exceptions. This is the first and most important habit to form.

4. **Treating update and render as interchangeable.**
   Beginners sometimes try to mix game logic into the rendering code ("move the character when I draw it") or do rendering work in the update phase. This creates spaghetti that is nearly impossible to profile or optimize.
   *Fix:* Keep the separation strict. Update mutates game state. Render reads game state and produces pixels. Nothing else belongs in either phase. When you hit a performance problem later, this separation is what allows you to isolate whether it is your update logic or your rendering that is the bottleneck.

5. **Thinking the frame "saves" anything.**
   Beginners sometimes imagine that the game stores a backlog of frames, or that old frames are somehow recoverable. They are not. Each frame is overwritten by the next. The game loop is stateless with respect to images: it produces a frame, hands it to the display, and has no further interest in it.
   *Fix:* The game's state (positions, velocities, health — everything in memory) persists between frames. The rendered image does not. Only game world state carries forward.

6. **Underestimating how short 16 milliseconds is.**
   Sixteen milliseconds sounds like a lot. It is not. In 16 ms, a modern CPU can execute hundreds of millions of instructions — but a realistic game needs many of them. Complex physics, large numbers of AI agents, high-polygon geometry, and heavy post-processing effects can all easily eat through a 16 ms budget.
   *Fix:* Develop an instinct for cost. Profile constantly. Know which operations are cheap (adding two numbers) and which are expensive (ray-casting through a scene with thousands of objects). This instinct takes time to develop but starts here, with understanding that 16 ms is a hard wall.

---

## Terms Used

- **Frame**: One complete still image produced by the game for display. The basic unit of game output.
- **Frames per second (FPS)**: The number of frames the game produces each second. The primary metric of real-time rendering performance.
- **Refresh rate**: The fixed rate (in Hz) at which a monitor updates its display. Set by the hardware, independent of the game's frame rate.
- **Frame time**: The time (in milliseconds) available to produce each frame. Calculated as 1000 / FPS. The primary unit for performance budgeting.
- **Game loop**: The central loop structure of any real-time game: update then render, repeated continuously until the player quits.
- **Update phase**: The part of the game loop that advances game world state — reading input, running physics and AI, progressing animations, applying game logic.
- **Render phase**: The part of the game loop that translates current game state into pixels and presents them to the display.
- **Delta time (dt)**: The elapsed time in seconds (or milliseconds) since the last frame. Used to scale movement and physics so the game runs at a consistent speed regardless of frame rate.
- **Real-time rendering**: Producing images fast enough to respond to input, typically 30 FPS or higher. The mode all interactive games operate in.
- **Offline rendering**: Producing images with no time constraint, taking as long as needed per frame. Used for film and pre-rendered cinematics.
- **Pixel**: A single point of colored light on a display. Screens are grids of pixels. All rendering ultimately produces pixel colors.
- **Screen tearing**: A visual artifact where two different frames are visible simultaneously because the game wrote a new image while the monitor was mid-refresh.
- **Vsync (vertical synchronization)**: A technique that locks frame presentation to the monitor's refresh cycle, preventing tearing at the cost of a small latency increase.
- **Dirty-rectangle / incremental rendering**: The approach of redrawing only changed portions of the screen rather than the whole image. Impractical for most 3D games.
- **Frame budget**: The total milliseconds available per frame. Divided among update, render, and all other per-frame work.

---

## Going Deeper

Before moving on to Lesson 2, spend some time with the following to solidify this rung:

**Practice exercises:**

- Open any game and toggle an FPS counter (most modern games have one in settings; PC games often have access to GPU overlay tools like MSI Afterburner or your GPU driver's built-in overlay). Watch the FPS counter while moving the camera, standing still, and looking at complex scenes. Notice how FPS changes. Convert those FPS numbers to frame times in your head.
- Write (or sketch) a game loop for a hypothetical game from scratch. Not in any particular language — just pseudocode or prose. Include: what happens in update, what happens in render, how delta time flows, and what "quit" means for the loop.
- Explain the flip-book analogy and the update-then-render loop to someone who does not program. Note which parts they find confusing. Those are the concepts you have not yet fully internalized.
- If you have any coding background, look at the main loop of any open-source game or game framework. pygame's `while running:` loop, Love2D's `love.update` and `love.draw` callbacks, Unity's `Update()` and the rendering pipeline — you will recognize the same structure in all of them.

**Things to look up (but do not get lost in):**

- "Fixed update vs variable update" — some engines (Unity included) separate physics updates (which run at a fixed timestep) from rendering updates (which run as fast as possible). Understanding why requires knowing about this rung's material.
- "Double buffering" — how games avoid displaying a half-finished frame by drawing into an off-screen buffer and only swapping it to the screen when complete. A clean mechanism that falls naturally out of understanding the loop.
- "Frame pacing" — why consistent frame times (16, 16, 16 ms) feel smoother than variable ones (8, 24, 8, 24 ms) even when the average FPS is the same. A subtlety that separates good from great game feel.

**Bridging to Lesson 2:**

You now know that a frame is a still image handed to a monitor, and that the game loop produces those images by updating game state then rendering it. But we have been abstract about what those images actually *are*. A frame is a grid of pixels, and each pixel needs a color — but what is a color, exactly, to a computer? How many pixels are in that grid? How do colors mix? What is the difference between what the game draws and what the human eye perceives?

Lesson 2 — **Pixels, Color, and the 2D Canvas** — goes inside the frame itself. You will learn how colors are represented as numbers, what resolution actually means, how coordinate systems work in 2D graphics, and why a 4K monitor is not simply "four times better" than a 1080p monitor. By the end you will be able to draw shapes and images in a 2D canvas programmatically, which is the foundation every 3D renderer is built on top of.

The flip-book is real. Now let us open it and look at a single page.
