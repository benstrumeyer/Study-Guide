# L01 — The Heartbeat: What Runs 60 Times a Second

> **Every game is a tiny universe that must be rebuilt from scratch, over and over, faster than your eye can blink.** The game loop is the mechanism that makes that happen — and a game engine is the reason you don't have to write it yourself.

**Tier:** Beginner  ·  **Lesson handle:** Explain in plain English what a computer does dozens of times a second to keep a game alive, and why writing all of that yourself is a mountain rather than a molehill.

---

## Intuition

Picture a flipbook. You've seen them — those little paper booklets where each page has a drawing slightly different from the one before it. Flip the pages fast enough and the stick figure looks like it's running. Flip them slowly and you see each individual frame frozen in time, a little awkward, a little jerky.

A video game is a digital flipbook, except instead of paper pages drawn by hand, each "page" is a picture computed by your graphics card in real time. The trick is that the computer doesn't just draw the pictures — it also reads your input between drawings and uses it to change what the next picture will look like. Press right on the joystick and the stick figure's legs move differently on the next page. Collide with a wall and the next page shows a bounce. Fire a weapon and a projectile appears on the next few pages, moving a little further each time.

That cycle — read input, update the world, draw the result — happens over and over and over. In a typical modern game it happens sixty times every second. In a demanding first-person shooter it might happen one hundred and forty-four times per second to keep up with a high-refresh monitor. In a turn-based puzzle game it might only happen as often as you do something. But the loop is always there. Without it, the game stops existing as an interactive experience and becomes just a static image.

This is the game loop. It is the heartbeat of every game ever made, from Pong to Cyberpunk 2077.

Now here is the part that matters for this lesson: writing a game loop correctly, robustly, efficiently, and portably is genuinely difficult. And the game loop is only the beginning. Before your character can run across a screen you need a way to load image files, a way to draw them in the right order, a way to play a sound, a way to detect when two objects touch, a way to handle input from a keyboard or a gamepad, a way to manage memory, a way to organize hundreds of objects in a scene, and a way to build the final product into something a player can download and run. A game engine is a collection of solved solutions to all of those problems, packaged so that you can focus on the actual game instead of the infrastructure beneath it.

---

## What's Actually Happening

### The Problem With Ordinary Programs

Most software you use does not behave like a game. When you open a spreadsheet application it sits there, waiting. It draws the screen once when you launch it, then does essentially nothing until you press a key or click the mouse. Only then does it update the display. This is called an **event-driven** model — the program reacts to events and sleeps between them. It is efficient, sensible, and completely wrong for a game.

A game cannot wait. Even when you are not pressing any button, the world must keep moving. Enemies patrol their routes. Water ripples. Particles drift. Physics simulates gravity. Animations continue playing. Time itself passes. If a game worked like a spreadsheet — drawing once and then waiting for your input — everything would freeze the moment you lifted your fingers off the keyboard. The game would only "wake up" when you acted, which is not at all how a living, breathing world should feel.

This is the fundamental difference between a game and almost every other kind of software: **a game must continuously update itself, whether or not the user is doing anything.**

### The Loop Structure

The game loop solves this by running continuously. In pseudocode it looks roughly like this:

```
// Pseudocode — not tied to any specific engine
while (game_is_running) {
    handle_input()
    update_world()
    render_frame()
}
```

Three phases, every iteration, forever. Let's look at each one.

```mermaid
flowchart TD
    A[Handle Input] --> B[Update World]
    B --> C[Render Frame]
    C --> A
```
*One iteration of the game loop — the cycle repeats until the game exits.*

**Phase 1: Handle Input**

The computer reads everything the player has done since the last loop iteration — which keys are currently held, which were just pressed or released, where the mouse moved, what the gamepad sticks are doing. This information is collected and made available for the next phase. Importantly, the game does not immediately react to input here; it just records it. Reactions happen in the update phase.

**Phase 2: Update the World**

This is the brain of the game. Using the input collected in Phase 1, plus the current state of every object in the scene, the game calculates what the world looks like one moment later. The player character moves based on input. Enemies move according to their AI. Physics applies gravity and resolves collisions. Timers count down. Animations advance one step. Health points change if something got hit. This phase is often called the **simulation step** because it's simulating a world evolving through time.

**Phase 3: Render a Frame**

Now the game takes the freshly updated world state and draws a picture of it. Every visible object is drawn to the screen in the correct order — far things before near things, transparent things after opaque things, UI elements on top of everything. The resulting image is displayed. That image is one **frame**. The number of frames produced per second is **frames per second**, or **FPS**.

Then the loop starts over immediately.

### Frames and FPS: Why They Matter

Human vision perceives motion as smooth above roughly 24 frames per second — that's why movies use 24 FPS as their minimum. Games, however, aren't just watched; they're interacted with. At 24 FPS the gap between frames is about 42 milliseconds. If you press a button and the game doesn't react for up to 42 milliseconds, it feels sluggish, unresponsive, like the controls are wrapped in cotton wool.

At 60 FPS each frame takes about 16.7 milliseconds. The game reacts to your input within that window, which feels tight and responsive. At 120 FPS the window drops to 8.3 milliseconds and the experience feels almost instantaneous. Competitive shooters and fighting games are especially sensitive to this because the difference between 60 and 120 FPS can genuinely affect your ability to aim or execute precise timing.

Higher FPS is not automatically better in every context. A slow, atmospheric puzzle game can look and feel beautiful at 30 FPS with a strong art direction. The question is always: what experience are you building, and what does that experience require?

### The Delta Time Problem

Here is a tricky wrinkle. A game loop does not always run at exactly the same speed. Your computer might be busy doing something else. The GPU might be taking longer to render a complex scene. The operating system might interrupt the loop briefly to handle a background task. As a result, the time between one frame and the next is not constant — it **varies**.

Suppose your player moves 300 pixels per second. If the loop is running at a steady 60 FPS, each frame you move the player 5 pixels (300 / 60 = 5). But what if a particularly heavy frame takes 50 milliseconds instead of the usual 16.7? If you still move 5 pixels that frame, the player has moved less distance in a longer time period. The game has slowed down. Movement is tied to FPS, which is tied to hardware performance — and that means your game runs differently on a fast computer versus a slow one.

The solution is **delta time**: the amount of time, measured in seconds (or fractions thereof), that has elapsed since the previous frame. Instead of moving the player a fixed number of pixels per frame, you move them a number of pixels proportional to how much time has passed:

```
// Pseudocode with delta time
player.x = player.x + (speed_pixels_per_second * delta_time)
```

If delta time is 0.016 seconds (a 60 FPS frame), the player moves 4.8 pixels. If delta time is 0.033 seconds (a 30 FPS frame, twice as slow), the player moves 9.6 pixels. In both cases, the player travels roughly the same distance per real-world second. Movement is now **frame-rate independent**.

Every game engine exposes delta time to your scripts automatically. In Unity it is `Time.deltaTime`. In Unreal Engine's Blueprint system it is the "Delta Seconds" pin on event tick nodes, and in C++ it is passed as a `float DeltaTime` parameter to your `Tick` function. In Godot it is the `delta` parameter passed to the `_process(delta)` function. The name varies; the concept is universal. Using delta time is not optional for a well-behaved game — it is a fundamental discipline.

### Real-Time Interactivity: What Makes a Game Feel Alive

The magic of the game loop is not just that it updates the world continuously — it's that it creates a feedback loop between the player and the simulation. You push a button; the simulation changes; you see the change; you push another button. This cycle, completing dozens of times a second, is what we mean by **real-time interactivity**. It is qualitatively different from any other computing experience.

When the loop runs fast and reliably, the simulation feels responsive — like an extension of your hands. When the loop stutters, drops frames, or hitches, that connection breaks. Players describe this as the game "feeling bad" or "feeling unresponsive," even if they can't articulate why. The game loop is invisible when it works and profoundly obvious when it doesn't.

### The Render Pipeline: A Peek Inside Phase 3

Without going deep on graphics programming, it is worth understanding what happens when the game "draws a frame." The GPU does not simply paint every object in the scene arbitrarily. It follows a **render pipeline** — a sequence of steps that transforms 3D geometry and textures into a 2D image on your screen.

Modern render pipelines involve stages like vertex transformation (moving 3D points into screen space), rasterization (figuring out which screen pixels each triangle covers), shading (computing the color of each pixel based on lighting, materials, and textures), post-processing (applying effects like bloom, motion blur, and color grading), and finally compositing the UI on top.

Each of these stages is implemented in specialized programs called **shaders** that run on the GPU. Writing shaders from scratch is yet another discipline entirely — one that sits beneath the engine layer. An engine's renderer handles the pipeline for you, exposing higher-level controls like "set this object's material to Metal with a roughness of 0.3" rather than "write these 400 lines of GLSL."

### Why the From-Scratch Path Is a Mountain

Imagine you want to build a simple 3D game with a player who can walk around a room and jump. Here is a partial list of what you would need to build before your first playtest:

1. **A window and graphics context.** Open a window on the operating system, initialize a graphics API (OpenGL, Vulkan, DirectX, or Metal), and configure a rendering surface.
2. **A game loop.** Implement the loop, handle timing correctly, deal with platform-specific event queues.
3. **Asset loading.** Parse image formats (PNG, JPEG, DDS, EXR...) and upload them to GPU memory as textures. Parse 3D model formats (OBJ, FBX, glTF...) and extract vertex data.
4. **A renderer.** Write vertex and fragment shaders. Implement a basic lighting model. Handle draw call ordering. Manage GPU buffers.
5. **Input handling.** Poll the keyboard, mouse, and gamepad across Windows, macOS, and Linux, each of which does this differently.
6. **A scene graph.** Organize objects in a hierarchy so that moving a parent automatically moves its children.
7. **A physics system.** Detect collisions between shapes, resolve them so objects don't pass through each other, apply gravity and forces.
8. **Audio.** Load audio files, mix multiple sounds, play them in sync with the game world.
9. **A build system.** Package everything into a distributable application for one or more platforms.

Each of those items is a project in its own right. Experienced teams have spent months on just one of them. The game loop — step 2 on the list — would take an experienced C++ programmer a few days to do robustly. The renderer might take months. Physics is typically a career's worth of specialization.

This is not to say that going engine-less is impossible or always wrong. There are excellent reasons to write your own engine in specific contexts: you need extreme performance for a novel hardware target, you are building a tool that is more infrastructure than game, you are shipping to an unusual platform where existing engines don't work, or you are simply learning the foundations deeply. Teams have shipped great games on custom engines. But the cost is enormous and the payoff only makes sense in narrow circumstances.

For the vast majority of games — indie projects, jam games, commercial titles, educational projects, prototypes — an engine is the correct starting point. It lets you skip the mountain and start building the game.

---

## The Workflow (copy this)

Use this procedure to build your first concrete mental model of the game loop. You do not need to write any code for this exercise.

1. **Pick any game you've played recently.** It can be simple (Tetris, Flappy Bird) or complex (a modern RPG). It doesn't matter.

2. **Identify the three loop phases for one second of gameplay.** Write down:
   - What inputs could the player provide in that second?
   - What would change in the game world as a result (and what changes on its own, without input)?
   - What would be drawn to the screen?

3. **Estimate the frame count.** If the game runs at 60 FPS, how many times does the loop execute in that one second? If it runs at 30 FPS?

4. **Think about delta time.** Imagine the game slows to 20 FPS for one second due to a heavy scene. Without delta time, what goes wrong? With delta time, what happens instead?

5. **List three things the game does that you would have to build from scratch.** Don't just think about the loop — think about loading the art assets, playing the sound effects, detecting when the character lands on a platform. Each item you list is something an engine provides for free.

6. **Write a one-paragraph summary** of what you found. Use your own words. No jargon is required. A summary that says "the computer draws 60 pictures a second and reads my controller between each one" is a perfectly valid starting point.

---

## Produce the Artifact

The lesson handle is: **Explain in plain English what a computer does dozens of times a second to keep a game alive, and why writing all of that yourself is a mountain rather than a molehill.**

Here is how to produce it convincingly. Pretend you are explaining this to a curious friend who has never programmed but plays games and wants to understand what's going on under the hood.

**Step 1 — The loop, in your own words.**

Start with the flipbook analogy or invent your own. The goal is to convey that a game is a rapidly repeating cycle, not a program that waits around. You should be able to say something like:

> "A game doesn't just sit there waiting for you to do something. It's constantly running a loop, over and over, dozens of times a second. Each time through the loop it checks what you're doing with the controller, figures out how the world has changed, then draws a new picture to the screen. That's one frame. Then it immediately does it again."

**Step 2 — The three phases.**

Name them and give a one-sentence example of each. Input: "It checks whether you pressed jump." Update: "It moves the character upward and checks if she hit anything." Render: "It draws everything in its current position to make the picture you see."

**Step 3 — Delta time, simplified.**

You don't need the math. Just capture the concept: "Because the loop doesn't always run at exactly the same speed, games measure how much time has passed since the last frame and use that to scale how much things move. Otherwise a slow frame would make everything move slower, and the game would feel like it's running in slow motion."

**Step 4 — The mountain.**

List three to five things you'd need to build before you could even run a simple test: opening a window, loading a texture, hearing a sound, checking for input, detecting a collision. Then say something like: "An engine has already solved all of that. You get to start building the actual game instead."

If you can say all four of those things clearly and confidently, without looking at notes, you have mastered Rung 1.

---

## Pitfalls

1. **Thinking the game only runs when the player does something.**
   This is the single most common misconception from people who come to games from web or app development. Event-driven thinking is deeply ingrained. The game loop runs constantly; player input is just one of many things the update phase considers.
   *Fix:* Remember the flipbook. The pages keep flipping whether or not your thumb is pressing. Input changes what's drawn on the next page; it doesn't control whether the next page gets drawn.

2. **Forgetting delta time when moving objects.**
   Writing `player.x += 5` inside the update step feels natural and correct — until the game runs at different frame rates on different machines, or the frame rate drops during a heavy scene, and suddenly movement speed varies with performance.
   *Fix:* Always multiply movement by delta time: `player.x += speed * delta_time`. Make it a habit before it becomes a bug in a shipped game.

3. **Confusing FPS with game speed.**
   Students often assume that a higher FPS automatically means a faster game. It doesn't — it means more frames per second, which means smoother motion and lower input latency. The simulation speed (how fast time passes in the game world) is a separate concept, controlled by your game logic.
   *Fix:* Separate "how fast the loop runs" (FPS, a hardware and rendering concern) from "how fast the game world moves" (simulation speed, a game design concern). Delta time is the bridge between them.

4. **Underestimating the scope of "just write it yourself."**
   It is tempting to think that a game loop is simple — it's just a while loop with three function calls — and therefore building a game without an engine is manageable. The loop itself is indeed simple. Everything the loop calls is not.
   *Fix:* Before deciding to go engine-less, list every system your game needs and honestly estimate the time to build each one to a production-quality level. Rendering alone has filled entire textbooks.

5. **Treating the render phase as "just drawing."**
   Beginners often think rendering is the easy part — after all, you just draw some images, right? In reality the render pipeline is one of the most complex and performance-sensitive parts of any real-time application. Draw call ordering, culling, batching, shaders, and GPU memory management are all live concerns.
   *Fix:* For now, treat rendering as a solved problem inside the engine. Appreciate that it's complex without trying to master it at Rung 1. The important thing is knowing where it sits in the loop.

6. **Mixing up "engine" and "editor."**
   When people say "Unity" or "Unreal" they often mean both the editor (the tool you open on your computer to build the game) and the engine runtime (the system that actually runs the game loop when a player plays). These are different things that happen to share a name.
   *Fix:* Think of the editor as the workshop and the engine as the machine that the workshop builds. You use the editor to assemble the game; the engine runs it.

---

## Terms Used

- **Game loop** — The central control structure of any real-time interactive application: a continuously running cycle that reads input, updates the simulation, and renders a frame, repeating until the program exits.

- **Frame** — A single rendered image produced by one iteration of the game loop. What you see on screen at any given instant is one frame.

- **Frames per second (FPS)** — The number of frames the game loop produces in one second. Higher FPS means smoother motion and lower input latency. Also called the "frame rate."

- **Input phase** — The stage of the game loop that reads the current state of player input devices (keyboard, mouse, gamepad, touch screen, etc.).

- **Update phase** — The stage of the game loop that advances the simulation: moving objects, applying physics, running AI, counting timers, processing game logic.

- **Render phase** — The stage of the game loop that draws the current world state to the screen, producing one frame.

- **Delta time** — The elapsed time, measured in seconds, between the current frame and the previous frame. Used to scale movement and simulation so they are frame-rate independent.

- **Frame-rate independence** — The property of a simulation that behaves consistently regardless of how fast the game loop is running. Achieved by multiplying time-based quantities by delta time.

- **Real-time interactivity** — The quality of a system that responds to input fast enough that the user perceives continuous, immediate feedback. The defining characteristic of games as a medium.

- **Render pipeline** — The sequence of GPU operations that transforms 3D scene data into a 2D image: vertex processing, rasterization, shading, post-processing, and compositing.

- **Shader** — A program that runs on the GPU, written in a shading language (GLSL, HLSL, Metal Shading Language). Shaders compute per-vertex transformations and per-pixel colors.

- **Scene graph** — A hierarchical data structure that organizes objects in a game scene. Parent-child relationships mean transformations (position, rotation, scale) propagate down the hierarchy.

- **Event-driven model** — A programming paradigm where the program responds to discrete events (mouse clicks, key presses, network messages) and sleeps between them. Contrasted with the continuous-loop model of a game.

- **Engine** — A comprehensive software system that provides a game loop, renderer, physics, audio, input handling, asset pipeline, scene management, and build tools, so that developers can focus on game logic rather than infrastructure.

- **Editor** — The authoring tool provided by an engine (Unity Editor, Unreal Editor, Godot Editor) for assembling scenes, importing assets, writing scripts, and building the final game.

- **Unity** — A cross-platform game engine developed by Unity Technologies. Scripting is done in C#. Widely used for indie games, mobile games, and VR/AR applications.

- **Unreal Engine** — A game engine developed by Epic Games. Supports visual scripting via Blueprints and native C++ programming. Known for high-fidelity rendering; used extensively in AAA games and film/TV production.

- **Godot** — An open-source, MIT-licensed game engine. Scripting is done primarily in GDScript (a Python-like language), with C# support also available. Popular for 2D games and among developers who prefer open tools.

- **GDScript** — Godot's built-in scripting language, syntactically similar to Python, designed specifically for game development.

- **Blueprints** — Unreal Engine's visual scripting system, which lets designers create game logic by connecting nodes in a graph rather than writing code.

---

## Going Deeper

Before moving to the next rung, do the following:

**Practice the explanation.** Say the lesson handle out loud — "what a computer does dozens of times a second to keep a game alive, and why writing all of that yourself is a mountain" — without looking at notes. Aim for a fluent, confident, two-minute explanation. Record yourself on your phone if that helps. The goal is not to recite this lesson; it's to have genuinely internalized the model.

**Play a game and watch it, not play it.** Open any game and for sixty seconds, don't play — just watch. Notice that the world keeps moving even when you do nothing. Watch a character's idle animation loop, watch water ripple, watch a particle effect drift. Every frame of that is the game loop running. You are watching the heartbeat in real time.

**Read about the history of the game loop.** Glenn Fiedler's article "Fix Your Timestep!" (widely available online, from his old "Gaffer On Games" blog) is a classic piece on the subtle problems with naive game loop implementations. You won't understand everything at Rung 1, but reading it will give you an appreciation for how much thought has gone into what looks like a simple while loop.

**Skim the "getting started" pages for all three major engines.** Visit the Unity, Unreal, and Godot documentation and look at the very first tutorial for each. Notice what each one sets up for you automatically. Notice that in every case there is already a running loop before you write a single line of code. The engine has done the hard part; you are stepping in at the game logic layer.

**Sketch a rough comparison.** At this stage you don't need to pick an engine. But start forming impressions: Unity uses C# and is very popular for 2D and mobile work. Unreal uses Blueprints for visual scripting and C++ for deep customization, and its renderer is known for visual fidelity. Godot is open-source (free, forever, no royalties) and its GDScript is famously beginner-friendly. All three have their game loop handled for you. All three are real, professional-grade tools.

---

Once the heartbeat is clear in your mind, you are ready for the next question: if the engine provides the loop, what else does it provide? The answer is quite a lot — and each piece solves a problem that would otherwise consume weeks of work. **L02 — What a Game Engine Actually Provides** maps the full territory: the rendering system, physics, audio, the scene and object model, the scripting layer, the asset pipeline, and the build-and-deploy machinery. You will leave that lesson knowing exactly what you are getting when you open Unity, Unreal, or Godot for the first time, and why each system exists.
