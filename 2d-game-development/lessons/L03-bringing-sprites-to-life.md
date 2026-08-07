# L03 — Flipbooks, Frame Timing, and Animation States

> **Dead pixels tell no stories**: the moment you start cycling frames in time, your character stops being a picture and becomes a creature.

**Tier:** Novice  ·  **Lesson handle:** Build a looping walk-cycle animation that plays at a fixed frames-per-second independent of the render rate, and flip it to face left or right.

---

## Intuition

You have held a flipbook. Maybe you made one in the corner of a school notebook — a stick figure running across the pages, its legs pumping when you rifled the pages fast enough. That flipbook is a perfect model for everything in this lesson.

Notice a few things about how the flipbook works:

1. **Each page is a drawing, not a movement.** The movement only exists in your perception, bridged by the speed at which you flip. The drawings themselves are static.
2. **Flip too slowly and the illusion collapses.** You see discrete poses. Flip too fast and the poses blur together. There is a sweet spot — roughly 12 pages per second is enough for the brain to perceive continuous motion. Cartoons typically use 12 or 24 frames per second.
3. **The flipbook does not know or care how fast your thumb moves on any given flip.** If you accidentally spend twice as long on page 4 because your thumb slipped, page 4 is still just page 4. The pacing of the animation comes from your thumb's average speed, not from any single page.

Your game engine is the thumb. It runs at some render rate — maybe 60 frames per second on a beefy machine, maybe 30 on a slow one, maybe something wild and variable if vsync is off. Your animation should not care. The walk cycle should advance at exactly 8 animation frames per second regardless of whether the engine is painting 30 render frames or 120 render frames between each animation step.

The mechanism that makes this work is a **time accumulator**: a small counter you add elapsed time to on every render frame, and which you drain in fixed animation-frame-sized chunks. This lesson is about building that mechanism, wrapping it in an animation state machine, and then teaching your sprite to face the direction it is walking.

---

## What's Actually Happening

### Frame-by-Frame Animation: The Fundamental Idea

A sprite sheet, as you learned in L02, is a grid of still images arranged so the engine can cheaply crop and display any one of them. Animation is nothing more than choosing which cell to display, and changing that choice over time in a deliberate sequence.

A **animation clip** (sometimes called an animation sequence or just an animation) is a named list of frame indices plus a playback rate. For example:

```
clip "walk":
  frames: [4, 5, 6, 7, 8, 9]
  fps: 8
  loop: true
```

That says: show frame 4, then 5, then 6, ..., then 9, then back to 4 again, advancing at 8 animation frames per second.

Nothing about that definition is engine-specific. Whether you are using Godot, Unity, Pygame, LÖVE, Phaser, or a custom engine, the data is the same. The engine's job is to advance through that list at the right pace.

### The Frame Rate Problem

Your game loop calls your update function some number of times per second. On a 60 Hz display with vsync enabled, that is about 60 times per second. Each call passes a **delta time** — the elapsed wall-clock time since the last update, often written `dt`, typically in seconds.

If you simply increment the frame index every time your update function runs, your animation runs at the render rate. On a 60 Hz machine, a 6-frame walk cycle completes in one-tenth of a second — far too fast. Worse, on a 30 Hz machine it runs at half that speed, making your character look drunk.

The fix is the time accumulator pattern.

### The Time Accumulator

Declare a float variable — call it `frame_timer` — initialized to zero. Each update, add `dt` to it. When `frame_timer` reaches or exceeds the duration of one animation frame (`1.0 / animation_fps`), subtract that duration from the timer and advance to the next frame.

In pseudocode:

```
# Constants for this clip
ANIM_FPS = 8
FRAME_DURATION = 1.0 / ANIM_FPS  # 0.125 seconds per frame

# State, persisted between updates
frame_timer = 0.0
current_frame_index = 0
frames = [4, 5, 6, 7, 8, 9]

# Called every render frame
function update(dt):
    frame_timer += dt
    while frame_timer >= FRAME_DURATION:
        frame_timer -= FRAME_DURATION
        current_frame_index = (current_frame_index + 1) % len(frames)

# Called every render frame after update
function draw():
    sprite.frame = frames[current_frame_index]
    sprite.draw()
```

Key insight: **the `while` loop, not `if`**. If your game hiccups and `dt` is 0.3 seconds (three times the frame duration), a single `if` would only advance one frame. The `while` drains the accumulator completely, potentially advancing multiple frames in one update. This keeps the animation synchronized with wall time even after frame spikes.

Key insight #2: **subtracting, not zeroing**. `frame_timer -= FRAME_DURATION` instead of `frame_timer = 0` preserves the fractional remainder, preventing accumulated drift. If you always zero the timer, you are effectively rounding down on every frame, and over thousands of frames that rounding adds up to visible stuttering.

```mermaid
flowchart TD
    A["update(dt) called"] --> B["frame_timer += dt"]
    B --> C{"frame_timer >= FRAME_DURATION?"}
    C -- Yes --> D["frame_timer -= FRAME_DURATION"]
    D --> E["advance frame index (wrap with modulo)"]
    E --> C
    C -- No --> F["draw current frame"]
```

**The `while` drains the timer completely each update, so a lag spike advances several animation frames at once instead of desyncing the animation from wall-clock time.**

### Loop Modes

Most engines and animation systems support at least three loop modes:

**Loop (wrap around).** When you reach the last frame, jump back to the first. The walk cycle is the canonical example. The modulo operator (`% len(frames)`) handles this naturally.

**One-shot (play once and stop).** When you reach the last frame, hold there and stop advancing. Used for death animations, landing impacts, item pickups — anything that should not repeat. You implement this by checking if `current_frame_index + 1 >= len(frames)` before advancing, and setting a `finished` flag instead of wrapping.

**Ping-pong (forward, then backward, repeat).** Play frames 0 → 5, then 5 → 0, then repeat. Useful for breathing animations, hovering enemies, any idle that looks weird if it has a visible "reset" jump. You implement this by maintaining a direction variable (1 or -1) and flipping it when you hit either end.

```
# Ping-pong advance
current_frame_index += direction
if current_frame_index >= len(frames):
    current_frame_index = len(frames) - 2  # step back
    direction = -1
elif current_frame_index < 0:
    current_frame_index = 1               # step forward
    direction = 1
```

### Horizontal Flip for Direction

When your character walks left, you do not need a second set of frames. You flip the sprite horizontally. This is a hardware-accelerated operation on every modern GPU and costs essentially nothing.

The flip bit (usually a boolean `flip_h` in the sprite component) tells the renderer to mirror the texture along the vertical axis before drawing. The source region on the sprite sheet stays the same — you are just transforming how it is rendered.

The trick is knowing *when* to set the flip. The cleanest approach: maintain a `facing` variable that holds either `RIGHT` or `LEFT`, and set `flip_h = (facing == LEFT)`. Update `facing` whenever the player's horizontal velocity or input direction changes sign.

```
if velocity_x > 0:
    facing = RIGHT
elif velocity_x < 0:
    facing = LEFT
# If velocity_x == 0, facing stays unchanged — last direction wins
```

"Last direction wins" is important. When the player stops, the sprite should face the direction it was last moving, not snap to some default. This is a small detail that makes characters feel grounded.

### Animation State Machines

Real characters have more than one animation. A typical platformer character has at minimum: idle, walk, jump (ascent), fall (descent), and land. More complex characters add run, crouch, attack, hurt, and death. Managing which animation plays when is the job of an **animation state machine**.

A state machine is a system with a set of named states, a current state, and a set of rules (transitions) that say "when condition X is true, switch from state A to state B."

For animation, each state corresponds to one animation clip. Transitions are driven by game variables — velocity, whether the character is on the ground, whether an attack button was pressed, and so on.

A minimal state machine for a platformer character:

```
States: IDLE, WALK, JUMP, FALL

Transitions (checked in order each frame):
  from any state:
    if on_ground and abs(velocity_x) < 1:   -> IDLE
    if on_ground and abs(velocity_x) >= 1:  -> WALK
    if not on_ground and velocity_y < 0:    -> JUMP
    if not on_ground and velocity_y >= 0:   -> FALL
```

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> WALK: on_ground and |velocity_x| >= 1
    WALK --> IDLE: on_ground and |velocity_x| < 1
    IDLE --> JUMP: airborne and velocity_y < 0
    WALK --> JUMP: airborne and velocity_y < 0
    JUMP --> FALL: velocity_y >= 0
    FALL --> IDLE: on_ground and |velocity_x| < 1
    FALL --> WALK: on_ground and |velocity_x| >= 1
```

**Every transition is checked fresh each frame from whatever the current state is — there's no "only reachable from X" restriction, so landing always routes correctly into IDLE or WALK based on velocity at that instant.**

When a transition fires, you:
1. Set `current_state` to the new state.
2. Load the new clip's frames, fps, and loop mode.
3. Reset `current_frame_index` to 0 (start from the beginning of the new animation).
4. Reset `frame_timer` to 0.

Step 3 and 4 are where beginners make mistakes. If you forget to reset the frame index, your character might jump mid-walk and the jump animation starts on frame 5 of 6, visually popping.

Most engines (Godot's AnimationPlayer and AnimatedSprite2D, Unity's Animator, Phaser's Animation Manager) implement exactly this state-machine concept, either through visual graph editors or through code. Understanding the mechanism means you can work confidently in any of them.

### Animation Events and Callbacks

Sometimes you need the animation itself to trigger game logic. A footstep sound should play when the foot touches the ground — not at a fixed time, but in sync with a specific frame of the walk cycle. A sword attack should deal damage on the "impact" frame, not when the animation starts.

This is handled through **animation events** (Unity terminology) or **animation callbacks** — markers attached to specific frames in a clip. When the animation player advances past that frame, it fires a signal or callback into your game code.

```
clip "attack":
  frames: [10, 11, 12, 13, 14, 15]
  fps: 12
  loop: false
  events:
    frame 3: "deal_damage"
    frame 5: "play_sfx_swing"
```

In your custom accumulator, you can implement a simple version: after each frame advance, check if the new frame index has any registered callbacks, and call them.

```
while frame_timer >= FRAME_DURATION:
    frame_timer -= FRAME_DURATION
    current_frame_index = (current_frame_index + 1) % len(frames)
    if current_frame_index in event_callbacks:
        event_callbacks[current_frame_index]()
```

This is a taste of how deep animation systems go. For this lesson, awareness is enough. You will revisit callbacks when you implement combat.

### Sprite Animation vs. Skeletal and Cutout Animation

Frame-by-frame animation — drawing each pose as a separate image — is the oldest digital technique and still widely used in indie games. Each frame is hand-crafted, giving artists total control.

**Skeletal animation** (used in Spine, DragonBones, and Unreal's Paper2D with skeletal rigs) takes a different approach: the artist draws a single, segmented character (body parts as separate images), then defines a skeleton of bones. Animators move the bones; the engine deforms the images accordingly. This produces smooth, interpolated motion from far fewer images, and allows runtime blending between animations (cross-fade from walk to run). The tradeoff is complexity — it takes more tooling and more effort to set up.

**Cutout animation** (common in Godot's AnimationPlayer with Node2D hierarchies) is a middle ground: separate body-part images moved and rotated in 2D space without a formal bone system. Cheaper to set up than skeletal, richer than pure frame-by-frame.

For this guide, frame-by-frame is the correct starting point. The state machine and time accumulator concepts carry over directly to skeletal systems when you encounter them.

---

## The Workflow (copy this)

This is the procedure you repeat every time you add a new animation to a character. Go through it step by step.

**1. Define your clips as data.**
Write out each animation as a named object before touching any code. For a basic character:

```
clip "idle":    frames [0],        fps 1,  loop true
clip "walk":    frames [1,2,3,4],  fps 8,  loop true
clip "jump":    frames [5],        fps 1,  loop false
clip "fall":    frames [6],        fps 1,  loop false
```

Sketch this on paper or in a comment. Knowing what you are building before you build it prevents the messy "add one more condition" debugging spiral.

**2. Confirm your sprite sheet layout.**
Using what you learned in L02, note the row/column (or pixel region) of each frame. If your tool crops automatically, just verify the indices match your clip definitions. Frame 0 should look like what you expect frame 0 to look like.

**3. Set up the animator component or class.**
Whether you are using an engine's built-in animated sprite component or writing your own, it needs:
- A reference to the sprite sheet (texture/atlas).
- A dictionary of clips.
- State: current clip name, current frame index, frame timer, loop mode, facing direction.

**4. Implement the time accumulator update loop.**
Copy the `while frame_timer >= FRAME_DURATION` pattern. Make sure frame duration is derived from the current clip's fps, not a global constant — different clips play at different speeds.

**5. Wire up state transitions.**
Write a `determine_state()` function that inspects your physics variables and returns the name of the state that should be active. Call it once per update before the accumulator runs. If the returned state differs from the current state, switch clips and reset.

**6. Implement the flip.**
Set `flip_h` based on your `facing` variable. Update `facing` based on horizontal velocity or input, with last-direction semantics.

**7. Test each clip in isolation.**
Temporarily force your animator to one state (idle, then walk, then jump) and confirm it looks correct before enabling the state machine logic. This isolates bugs.

**8. Enable state transitions and watch for glitches.**
Common glitches: animation does not reset on state change (forgot to zero frame index), animation stutters (using `if` instead of `while` in accumulator), flip is backwards (condition inverted), character snaps to default facing when stopping (not using last-direction semantics).

---

## Produce the Artifact

Your task: implement a looping walk-cycle animation that:
- Plays at exactly 8 animation frames per second regardless of render rate.
- Loops seamlessly.
- Flips horizontally to face left or right based on the input direction.

Here is how to verify each requirement.

**Verify fixed fps independent of render rate.**
In your update loop, temporarily print or display the current animation frame index every render frame. Then artificially cap your game to 15 fps (most engines have a way to do this in debug mode, or you can insert a sleep). The animation should still advance at the same perceived speed — the character's walk cycle completes in the same wall-clock time it did at 60 fps. If it slows down proportionally with the render rate, you have tied animation to render frames instead of using the accumulator correctly.

**Verify looping.**
Let the walk cycle run for 30 seconds unattended. The animation should loop seamlessly with no visible pause or jump at the seam. If there is a visible glitch at the wrap point, the last frame and first frame may be visually inconsistent on the sprite sheet, or you may be briefly holding on frame index `len(frames)` (off by one) before wrapping.

**Verify the flip.**
Press left — the character should face left. Press right — it should face right. Stop — it should hold the last direction. A common mistake: the flip changes one render frame after the direction changes. This is fine and visually imperceptible. What is not fine: the flip condition is inverted and the character faces backward.

**Produce the artifact cleanly:**
Show someone (or a rubber duck) only the output. Can they tell:
- The character is walking, not teleporting between poses?
- The character faces the direction it is moving?
- The animation does not seem to speed up or slow down with your machine's load?

If yes to all three, you have produced the artifact.

---

## Pitfalls

**1. Tying frame advance to render frames instead of time.**
`if render_frame_count % 7 == 0: advance_frame()` is the classic beginner mistake. This ties the animation to render rate. At 60 fps with a divisor of 7, you get roughly 8.6 animation fps — close to 8, but wrong, and it changes with render rate.
*Fix:* Use the time accumulator. Add `dt` to `frame_timer`; drain with `while`.

**2. Zeroing the timer instead of subtracting.**
`frame_timer = 0` after each advance throws away the fractional remainder.
*Fix:* Always do `frame_timer -= FRAME_DURATION`. The remainder carries over to the next frame, keeping the animation synchronized over time.

**3. Using `if` instead of `while` in the accumulator.**
If `dt` is large (frame spike, first frame after a load screen), a single `if` only advances one animation frame, leaving time unaccounted in the accumulator.
*Fix:* Use `while frame_timer >= FRAME_DURATION`. This drains all the accumulated time, potentially advancing multiple animation frames in one update.

**4. Forgetting to reset frame index and timer on state transition.**
If you switch from walk to jump without resetting, the jump animation starts mid-sequence and may show the wrong pose immediately.
*Fix:* On any state transition, set `current_frame_index = 0` and `frame_timer = 0`.

**5. Resetting facing direction when the character stops.**
Setting `facing = RIGHT` as a default when velocity is zero causes the character to snap to a fixed direction every time they stop.
*Fix:* Only update `facing` when velocity is nonzero. Let the last nonzero direction persist.

**6. Getting the flip condition backwards.**
`flip_h = (facing == RIGHT)` is a common inversion bug — it flips the sprite when facing right, making it look left.
*Fix:* `flip_h = (facing == LEFT)`. The sprite sheet is drawn facing right, so no flip is needed for rightward facing.

**7. Applying the flip to the entire scene or parent node.**
If your sprite is a child of a parent node and you flip the parent, you may inadvertently flip the parent's entire coordinate system, causing child nodes (health bars, shadow sprites) to also flip unexpectedly.
*Fix:* Apply `flip_h` only to the sprite's draw call or sprite component, not to transforms higher up the hierarchy.

**8. Running animation on a paused game.**
If you pause your game by setting a global time scale to zero, `dt` should also be zero, and your animation should freeze. If your animation still runs during pause, you are reading wall clock time directly instead of the engine's game time.
*Fix:* Use the engine's scaled delta time (`get_process_delta_time()` in Godot, `Time.deltaTime` in Unity) rather than raw system time.

**9. Off-by-one on the last frame.**
Advancing the frame with `current_frame_index + 1` without the modulo, then rendering frame index 6 of a 6-frame array (which is out of bounds or the wrong frame).
*Fix:* Always wrap: `current_frame_index = (current_frame_index + 1) % len(frames)`.

**10. Mismatched clip FPS for different animations.**
Using the same `FRAME_DURATION` constant for all clips means a 3-frame idle and a 6-frame walk play at the same fps. The idle will feel too fast or the walk too slow.
*Fix:* Store fps per clip. Compute `FRAME_DURATION = 1.0 / current_clip.fps` whenever you switch clips.

---

## Terms Used

- **Animation clip** — A named sequence of frame indices, a playback rate (fps), and a loop mode. The fundamental unit of animation data.

- **Frame-by-frame animation** — An animation technique where each pose is a separately drawn image. Motion emerges from displaying images in rapid sequence.

- **Frames per second (animation fps)** — The rate at which animation frames advance, measured in frames per wall-clock second. Distinct from the render frame rate.

- **Render frame rate** — How many times per second the engine redraws the screen. Often 30, 60, or uncapped. Animation fps should be independent of this.

- **Delta time (dt)** — The elapsed wall-clock time between two consecutive update calls, typically in seconds. Used to make game logic frame-rate independent.

- **Time accumulator** — A float variable that collects elapsed time across render frames, drained in fixed-size chunks to drive frame-rate-independent animation.

- **Frame duration** — The reciprocal of animation fps: `1.0 / fps`. The amount of wall-clock time each animation frame should display.

- **Loop mode** — How the animation behaves when it reaches its last frame. Common modes: loop (wrap to first), one-shot (hold last frame), ping-pong (reverse direction).

- **One-shot animation** — An animation that plays once and stops on the final frame. Used for actions that should not repeat.

- **Ping-pong animation** — An animation that plays forward then backward in alternation, creating a smooth oscillating loop without a visible reset jump.

- **Flip (flip_h / flip_v)** — A renderer flag that mirrors a sprite horizontally or vertically without modifying the source texture. Used to make a right-facing sprite face left.

- **Facing direction** — The direction a character sprite appears to face. Stored as state separate from velocity so it persists when the character stops.

- **Animation state machine** — A system that maps named states to animation clips and defines transition rules between states based on game variables.

- **State transition** — A switch from one animation state to another, triggered by a condition being met. Should reset the animation clip's playback position.

- **Animation event / callback** — A marker on a specific frame of a clip that triggers a function call in game code when the animation reaches that frame.

- **Skeletal animation** — An animation technique using a hierarchy of bones to deform connected image segments. Produces smooth interpolated motion with fewer source images than frame-by-frame.

- **Cutout animation** — Animation by moving and rotating separate body-part images in 2D space, without a formal skeletal rig. A middle ground between frame-by-frame and skeletal.

- **Idle state** — The animation state active when the character is standing still. Often a subtle loop (slight breathing, blinking) to prevent the character from looking frozen.

---

## Going Deeper

Before moving on to L04, practice these things until they feel mechanical:

**Build it from scratch once.** Even if your engine has a built-in animated sprite component, implement the time accumulator and state machine in plain code at least once. Write the update function, the accumulator loop, the state transition logic. This makes you immune to confusion when engine abstractions behave unexpectedly, because you understand what they are doing under the hood.

**Add a one-shot animation.** Extend your state machine with a "land" animation that plays once when the character touches the ground after falling, then transitions back to idle or walk. This forces you to implement the finished-flag logic and the one-shot-to-looping transition.

**Try ping-pong.** Make your idle animation ping-pong across 3 frames (a subtle head bob, or eye blink). It is a tiny touch that immediately makes a character feel more alive.

**Experiment with animation fps.** Set your walk cycle to 4 fps, then 12 fps, then 24 fps. Watch how it changes the feel. 4 fps looks deliberately stylized (many pixel-art games use this). 12 fps is the animation standard. 24 fps adds smoothness at the cost of more frames. The "right" fps is an aesthetic and budget decision.

**Read about your engine's specific implementation.** If you are using Godot, look at `AnimatedSprite2D` and the `SpriteFrames` resource. In Unity, look at the `Sprite Renderer` component and the `Animation` window. In Phaser, read the `Phaser.Animations.AnimationManager` docs. The concepts from this lesson map exactly onto whatever you find — frames, fps, loop mode, state transitions, callbacks are universal. The API names differ.

---

The next rung, L04, takes all of this and puts it in motion. Right now your sprite animates but the game is probably driving it with placeholder velocity or arrow-key polling that does not account for time. L04 is where you learn **delta time and input**: how to read keyboard and gamepad state without tying movement speed to frame rate, how acceleration and deceleration make movement feel physical instead of mechanical, and how to wire your newly built animation state machine to real player-driven velocity so the walk cycle only plays when the character is actually walking. Everything in this lesson — the accumulator, the state machine, the facing direction — slots directly into that system. The flipbook is ready. The next lesson teaches it to run.
