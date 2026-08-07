# L04 — Making a Character Move the Same Way on Every Machine

> **The clock is the real controller**: if you don't tie movement to elapsed time, your game plays differently on every computer — and usually breaks entirely on fast hardware.

**Tier:** Novice  ·  **Lesson handle:** Move a sprite with the keyboard at a constant real-world speed using delta time, and switch its animation between idle and walk based on whether it's moving.

---

## Intuition

Picture a road trip. You leave at 9 AM and drive at 60 miles per hour. After two hours you've covered 120 miles. That's it — that's delta time. Distance equals speed multiplied by time elapsed.

Now imagine your car's odometer only ticked when the engine fired a piston. On a slow engine, each tick represents more elapsed time, so each piston-fire advances you further. On a fast engine, each tick is a tiny fraction of a second, so you advance less per tick but fire far more often. Either way, after two hours at 60 mph, you've gone 120 miles. The speed is real-world speed. The ticks are frames.

That's exactly what delta time does in a game. Your update loop fires once per frame. On a slow machine running at 30 frames per second, each frame represents about 33 milliseconds of real time. On a fast machine running at 240 fps, each frame is about 4 milliseconds. If you move your character by a fixed number of pixels each frame, the fast-machine player screams across the screen while the slow-machine player crawls — same game, wildly different experience.

When you multiply your velocity by delta time (the duration of the last frame in seconds), the math cancels out the frame rate. Thirty slow frames or 240 fast frames — after one second of wall-clock time, both players have moved exactly the same distance. The speed is now expressed in units per second, which is a real, physical, human-understandable quantity rather than an arbitrary "pixels per frame" that only makes sense on one specific machine.

The analogy breaks down slightly in one place: real physics doesn't have frames. But for most 2D games, the approximation is excellent as long as frames stay reasonably short (which they almost always do at 30+ fps).

---

## What's Actually Happening

### The Game Loop and When Your Code Runs

A game runs inside a loop that executes many times per second. At a high level, each iteration of the loop — each frame — does three things:

1. **Process input** — read what the player is pressing right now.
2. **Update** — advance all game state by one small slice of time.
3. **Render** — draw the current state to the screen.

```mermaid
flowchart TD
    A[Process Input] --> B["Update state<br/>(scaled by delta time)"]
    B --> C[Render frame]
    C -->|next frame| A
```

**Every frame reruns this same three-step loop; only the Update step advances game state, and it must scale that advance by delta time, not by a fixed per-frame amount.**

Your character movement code lives in the **update** step. The engine hands your update function a value — usually called `delta`, `dt`, or `delta_time` — that tells you how many seconds have passed since the previous frame. On a 60 fps machine, this is approximately 0.01667 seconds. On a 30 fps machine, it's approximately 0.03333 seconds. It fluctuates frame to frame based on how busy the CPU was.

Every mainstream engine provides this value automatically. You just have to use it.

### Input Polling vs Input Events

There are two philosophies for reading input, and understanding the difference prevents a class of bugs that trips up almost every beginner.

**Input events** fire once, at the moment something changes. A "key pressed" event fires the frame the key goes down. A "key released" event fires the frame it comes back up. These are great for things that happen once: a jump, a menu selection, firing a bullet. If you use a "key pressed" event to move a character, the character will lurch one step and stop — because the event only fires once.

**Input polling** asks the current state on every frame: "Is this key held down right now?" The answer is a boolean that you check every update. This is what you use for continuous movement. As long as the key is held, polling returns true, and you apply velocity every frame.

Most engines give you both. The rule of thumb:

- **Polling** for continuous actions: walking, aiming, scrolling.
- **Events** for one-shot actions: jumping (you want exactly one jump impulse, not an impulse every frame the button is held), pausing, shooting (unless auto-fire).

Some engines blur this line slightly. Godot's `Input.is_action_just_pressed()` is essentially event-like polling — it returns true only on the single frame when a key first crosses from up to down, making it a clean replacement for a "pressed" event without requiring you to wire up a callback.

```mermaid
flowchart TD
    Q{"Does the action repeat<br/>while the button is held?"}
    Q -->|"Yes: walking, aiming, scrolling"| P["Poll every frame:<br/>is_action_pressed()"]
    Q -->|"No: jump, pause, one shot"| E["React to a one-shot event:<br/>is_action_just_pressed()"]
```

**Continuous actions must be polled every frame; one-shot actions must react to a single event, or you get either a stuck-once character or a machine-gunned action.**

### Velocity and Units Per Second

Velocity in 2D is a two-component quantity: how fast you're moving in X, and how fast you're moving in Y. Conceptually it's a vector, but you can think of it as two separate speeds if vectors aren't comfortable yet.

The unit you choose is up to you, but the most common choice is **pixels per second**. If you say your character moves at 200 pixels per second and your game world is 800 pixels wide, you know the character crosses the whole screen in 4 seconds. That's intuitive and testable.

The core kinematic update — the equation you will type thousands of times in your career — is:

```
position.x += velocity.x * delta_time
position.y += velocity.y * delta_time
```

That's it. That's the whole thing. Each frame, you advance the position by (speed × tiny-slice-of-time). Summed over a full second, those tiny slices add up to exactly (speed × 1.0), which is exactly how far you'd expect to travel in one second at that speed.

### Building a Velocity From Input

To translate pressed keys into velocity, you construct a direction vector, then multiply by your desired speed:

```
# Pseudocode — works conceptually in any engine
direction.x = 0
direction.y = 0

if key_right is held:   direction.x += 1
if key_left is held:    direction.x -= 1
if key_down is held:    direction.y += 1   # or -1 depending on your Y convention
if key_up is held:      direction.y -= 1

velocity = direction * speed_pixels_per_second
position += velocity * delta_time
```

This is clean and immediately correct for horizontal or vertical movement. The first trap is diagonal movement.

### Normalizing Diagonal Movement

If the player holds right and up simultaneously, `direction` becomes `(1, -1)`. The magnitude of that vector — its actual length — is `√(1² + (-1)²) = √2 ≈ 1.414`. So the character moves 41% faster diagonally than in a cardinal direction. Players notice this instantly because diagonal dashing is objectively faster, which breaks exploration balance and feels wrong.

The fix is to **normalize** the direction vector before multiplying by speed. Normalization scales the vector so its length is exactly 1.0, regardless of its initial direction. The math:

```
magnitude = sqrt(direction.x² + direction.y²)
if magnitude > 0:
    direction.x = direction.x / magnitude
    direction.y = direction.y / magnitude
```

After normalization, the direction vector has length 1.0 in every direction — including diagonals. Multiply by your speed constant and you always get that speed, no matter which direction the player presses.

Every engine has a built-in function for this, typically called `.normalized()` or `normalize()`. Use it; don't compute the square root by hand.

A subtle edge case: if no keys are pressed, direction is `(0, 0)`. Normalizing a zero vector divides by zero, which produces NaN or an error. The guard `if magnitude > 0` above catches this. In practice, engines' built-in normalize functions usually handle it by returning the zero vector unchanged — but it's worth understanding why the guard exists.

### Acceleration and Friction / Damping

The movement model above is **instantaneous velocity**: press the key, move immediately at full speed; release the key, stop immediately. This is fine — it's correct for many game styles, particularly tight-feeling action games and platformers where precision matters. But it can feel stiff or arcade-like.

**Acceleration** means velocity builds up over time rather than jumping from 0 to max instantly. Instead of setting velocity directly, you apply a force or acceleration each frame:

```
if key_right is held:
    velocity.x += acceleration * delta_time   # velocity grows
else:
    # apply friction / damping
    velocity.x = velocity.x * (1 - friction * delta_time)   # velocity shrinks
```

The `(1 - friction * delta_time)` damping is a common approximation. It's not perfectly physically accurate but it's stable, feels good, and doesn't require understanding exponential decay. A friction coefficient around 8–15 (for pixels-per-second² units) gives snappy-feeling deceleration; around 2–5 gives a floaty, icy feel.

You also need to **clamp** velocity to a maximum so acceleration doesn't compound forever:

```
velocity.x = clamp(velocity.x, -max_speed, max_speed)
```

When to use which:
- **Instantaneous (no acceleration)**: top-down shooters, puzzle-platformers, anything where precise grid-aligned movement matters.
- **Acceleration + friction**: character-action games, anything that wants "weight" and a sense that the character has mass.

Most beginners should start with instantaneous velocity. Get the delta-time fundamentals right first, then layer in feel.

### Gamepad and Pointer Input

Everything above generalizes cleanly to other input devices.

A **gamepad analog stick** returns a float in the range `(-1, 1)` per axis rather than a binary 0 or 1. You can use it directly as the direction vector — or with a **dead zone** applied first. A dead zone discards small values near zero (e.g., ignore any axis value below 0.15) to prevent stick drift from causing micro-movement. After the dead zone, you still normalize and multiply by speed.

**Touch / pointer input** is different in character: you usually move toward a target position rather than in a direction. The pattern is:

```
target = touch_position_in_world_space
direction = (target - character_position).normalized()
velocity = direction * speed
```

Some games only move while the player is touching and is some minimum distance from the character; others move always. That's a design call.

### Input Buffering Basics

Input buffering is the practice of remembering that a button was pressed for a brief window even if the game couldn't act on it immediately. The classic use case is a jump near the edge of a platform: the player presses jump a frame before they're technically on the ground. Without buffering, nothing happens. With a small buffer window (say, 100–150ms), the game remembers the jump press and executes it the moment the feet touch down.

For basic movement at this rung, you don't need to implement buffering. But you should know the concept exists because you'll want it soon — especially for jumping and dashing. The minimal implementation is a timer:

```
if jump_key just_pressed:
    jump_buffer_timer = JUMP_BUFFER_WINDOW   # e.g., 0.15 seconds

jump_buffer_timer -= delta_time

if jump_buffer_timer > 0 and is_on_ground:
    apply_jump()
    jump_buffer_timer = 0
```

### Tying Movement to Animation State

You've already wired up animation in L03. Now you need to switch between animations based on what the character is doing. The rule is simple: the animation state follows the velocity, not the input. This matters because the character might be decelerating (no input, but still moving) — you want the walk animation to continue until they actually stop.

The gate for switching:

```
if velocity.length() > MOVEMENT_THRESHOLD:
    play_animation("walk")
else:
    play_animation("idle")
```

`MOVEMENT_THRESHOLD` is a small positive number — typically 5–20 pixels/second — to avoid flickering between idle and walk when velocity is nearly zero but not quite due to floating-point imprecision. If your character also has left-facing and right-facing variants, key off the sign of `velocity.x` (or your horizontal input direction):

```
if velocity.x < 0:
    flip_sprite_horizontal(true)
elif velocity.x > 0:
    flip_sprite_horizontal(false)
```

Store the last non-zero horizontal direction so the character faces the correct way even when standing still.

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Walk: velocity.length() > MOVEMENT_THRESHOLD
    Walk --> Idle: velocity.length() <= MOVEMENT_THRESHOLD
    Walk --> Walk: velocity.x sign change updates facing
```

**Animation state is gated by velocity magnitude, not by which key is held, so deceleration and external forces still show the correct idle/walk state.**

---

## The Workflow (copy this)

This is the canonical procedure for wiring up delta-time movement. The specific function names are pseudocode, but the structure maps directly to Godot, Unity, Pygame, and similar engines.

**1. Define your constants at the top of your character script:**
```
SPEED = 200   # pixels per second
```

**2. In your update / process function, capture delta time:**
Most engines inject it as a parameter. In Godot it's `delta` in `_physics_process(delta)`. In Unity it's `Time.deltaTime`. In Pygame you compute it from `pygame.time.Clock.tick()` divided by 1000.

**3. Read input into a direction vector:**
```
direction.x = 0
direction.y = 0
if is_action_pressed("move_right"):  direction.x += 1
if is_action_pressed("move_left"):   direction.x -= 1
if is_action_pressed("move_down"):   direction.y += 1
if is_action_pressed("move_up"):     direction.y -= 1
```

**4. Normalize the direction vector:**
```
if direction.length() > 0:
    direction = direction.normalized()
```

**5. Compute velocity and apply to position:**
```
velocity = direction * SPEED
position += velocity * delta
```

In engines with built-in physics bodies (like Godot's `CharacterBody2D`), you assign to the body's `velocity` property and call `move_and_slide()` instead of writing to `position` directly. The engine then handles collision response. But the velocity computation step is the same.

**6. Flip the sprite or switch walk/idle animation:**
```
if velocity.length() > 10:
    animation_player.play("walk")
    if velocity.x < 0:
        sprite.flip_h = true
    elif velocity.x > 0:
        sprite.flip_h = false
else:
    animation_player.play("idle")
```

**7. Run the game and move in all eight directions.** The character should feel the same speed in every direction, including diagonals.

**8. Verify with a real-world check:** Time how long it takes your character to cross your game window horizontally. If the window is 800 pixels wide and your speed is 200 pixels/second, it should take exactly 4 seconds. If it's noticeably faster or slower, your delta-time math has a bug.

---

## Produce the Artifact

The lesson handle is: *move a sprite with the keyboard at a constant real-world speed using delta time, and switch its animation between idle and walk based on whether it's moving.*

Here is how to self-verify each part.

**Step 1 — Set up the scene.**
Create a new scene with a character node that has: a sprite (from L03, preferably with an existing idle and walk animation already set up), a script, and whatever collision shape your engine requires. If you haven't built a walk animation yet, make a simple one now — even two frames that slightly shift the sprite up and down will work. The point of this lesson is the movement code, not the animation frames.

**Step 2 — Write the movement code using the workflow above.**
Use a named constant for your speed. Start with `200` pixels per second. Do not use a magic number embedded in the velocity calculation.

**Step 3 — Confirm cardinal movement.**
Run the scene. Hold right for exactly one second (count in your head). The sprite should travel approximately 200 pixels. You can verify by checking your game window size — if it's 800 pixels wide and the sprite started at the left edge, it should be about a quarter of the way across after one second.

**Step 4 — Confirm diagonal movement is not faster.**
Hold right and up simultaneously and run the same mental test. The sprite should cover the same distance in the same time as pure horizontal movement. If it's visibly faster, your normalization is missing or broken.

**Step 5 — Confirm animation switching.**
Walk in any direction — the walk animation should play. Stop pressing all keys — the idle animation should play. There should be no noticeable delay or flicker. If the character flickers rapidly between idle and walk while nearly stopped, increase your `MOVEMENT_THRESHOLD`.

**Step 6 — Confirm facing direction.**
Walk left — the sprite should face left. Walk right — face right. Stand still — should retain the last direction faced, not snap to a default.

**Step 7 — The delta-time stress test (optional but illuminating).**
If your engine lets you cap the frame rate, try running at 10 fps, then 120 fps. The movement speed should be the same. If it isn't, delta time isn't being applied correctly.

When all six checks pass, you have completed the artifact.

---

## Pitfalls

**1. Moving by a fixed amount each frame instead of using delta time.**

You write `position.x += 3` every frame. Works fine at 60 fps. At 120 fps the character moves twice as fast. At 30 fps, half as fast.

*Fix:* Always write `position.x += speed * delta_time`. The number you're tuning is `speed` (in units per second), never the raw movement increment.

**2. Forgetting to normalize the direction vector.**

Diagonal movement is √2 times faster than cardinal movement. Players notice, exploit it in timed sections, or just find it disorienting.

*Fix:* After building your direction vector from input, call `.normalized()` on it before multiplying by speed. Guard against normalizing a zero vector.

**3. Using a "key pressed" event for continuous movement.**

The character takes one step and stops. You added the movement code to an `on_key_pressed` callback that only fires once.

*Fix:* Continuous movement belongs in the per-frame update function using polling (`is_action_pressed`, `GetKey`, `keys[pygame.K_RIGHT]`). Reserve event callbacks for one-shot actions.

**4. Switching animations based on input instead of velocity.**

You check "if any key is held, play walk." The character plays the walk animation even while standing still immediately after releasing the key, before friction brings velocity to zero. Or you miss the case where external forces move the character without any key being held.

*Fix:* Check `velocity.length() > threshold` to decide the animation state, not whether a key is down.

**5. No movement threshold, causing idle/walk flicker.**

With friction/damping, velocity asymptotically approaches zero but never quite reaches it due to floating-point arithmetic. The character rapidly alternates between walk and idle while decelerating.

*Fix:* Add a small threshold: only switch to idle when `velocity.length() < 10` (or similar small value appropriate to your speed scale).

**6. Resetting the facing direction when velocity hits zero.**

The sprite snaps back to face right (or whatever the default is) the moment the player stops.

*Fix:* Store the last non-zero horizontal direction in a separate variable and use that for flipping the sprite, only updating it when `velocity.x` is nonzero.

**7. Applying velocity in the wrong coordinate space after normalization.**

You normalize correctly but then add the unnormalized direction to position, or you normalize and multiply by speed but forget to also multiply by delta time.

*Fix:* Be explicit about each step. Compute direction, normalize direction, compute `velocity = normalized_direction * speed`, apply `position += velocity * delta`. Write it in separate lines while learning; collapsed expressions hide bugs.

**8. Using delta time twice.**

You apply `position += velocity * delta` in the engine's built-in move function and also in your own code, effectively doubling the movement. This usually produces absurdly fast movement that immediately moves the character off-screen.

*Fix:* Know whether your engine's movement helpers (like Godot's `move_and_slide`) already incorporate delta internally or whether they expect you to scale velocity beforehand. Read the docs for your specific engine's character body type. In Godot 4, `move_and_slide()` uses `velocity` as a per-second value and handles the delta multiplication internally; you should not multiply by `delta` before assigning to `velocity`.

**9. Hardcoding pixel values that only work at one resolution.**

Your speed of 200 pixels/second is correct, but your game later runs at half resolution and the character feels twice as fast, or you switch to a different camera zoom and everything breaks.

*Fix:* This isn't fully solvable at this rung, but plant the habit: name your constants meaningfully (`WALK_SPEED_PX_S = 200`) and consider expressing speed relative to the character's own size (e.g., "3 character widths per second") when you reach camera and viewport lessons.

---

## Terms Used

- **Delta time (dt, delta):** The duration, in seconds, of the previous frame. Provided by the engine each update tick. Multiplying velocity by delta time produces frame-rate-independent movement.

- **Frame:** One complete iteration of the game loop: process input, update state, render. On a 60 fps game, approximately 60 frames occur per second.

- **Frame rate (fps):** Frames per second. Higher is smoother but does not change the real-world time elapsed. Delta time compensates for varying frame rates automatically.

- **Input polling:** Querying the state of an input device on every frame. Returns "is this currently held down?" — appropriate for continuous actions like walking.

- **Input events:** Callbacks or signals that fire once when input state changes (key down, key up, button pressed). Appropriate for one-shot actions like jumping or pausing.

- **Velocity:** A vector describing speed and direction. In 2D, it has X and Y components. When expressed as pixels per second, it describes real-world movement rate independent of frame rate.

- **Direction vector:** A vector that encodes direction but is normalized to length 1.0. Multiply a direction vector by a speed scalar to get velocity.

- **Normalization:** Scaling a vector so its magnitude (length) becomes exactly 1.0. Preserves direction while removing magnitude information. Prevents diagonal movement from being faster than cardinal.

- **Magnitude:** The length of a vector. For a 2D vector `(x, y)`, magnitude = `√(x² + y²)`.

- **Scalar:** A single number, as opposed to a vector. Speed is a scalar; velocity is a vector. Multiplying a direction vector (unit vector) by a speed scalar produces a velocity vector.

- **Kinematics:** The branch of physics describing motion without reference to forces. The core kinematic equation used here: `position += velocity * time`.

- **Acceleration:** The rate of change of velocity. Applied each frame to gradually build up to max speed rather than jumping there instantly.

- **Friction / Damping:** A force or factor opposing motion, causing velocity to decrease when no input is applied. Multiplicative damping (`v *= (1 - f * dt)`) is a stable, practical approximation.

- **Clamping:** Restricting a value to a maximum and minimum. Used to prevent velocity from exceeding `max_speed` when acceleration is applied continuously.

- **Dead zone:** A small range around zero on an analog stick axis that is treated as zero, preventing drift from causing unintended movement.

- **Input buffering:** Remembering a player's input for a short window (typically 100–200ms) so that actions don't fail due to slight mistiming.

- **Movement threshold:** A small speed value below which the character is considered "stopped" for the purpose of switching to the idle animation. Prevents flicker near zero velocity.

- **Flip horizontal:** Mirroring the sprite along the Y axis to make a right-facing sprite appear to face left without needing separate left-facing art.

- **`move_and_slide` (Godot):** A CharacterBody2D method that moves the body along its `velocity` vector, slides along surfaces on collision, and handles some delta-time accounting internally. The specific API differs between Godot 3 and Godot 4.

---

## Going Deeper

Before you move on to L05, practice these variations:

**Add friction.** Replace your instantaneous velocity model with acceleration and damping. Start with a low friction value (3–5) and feel how "icy" it is; increase toward 15–20 and feel the snappiness. Find a value that feels good for the genre you're imagining.

**Add a run modifier.** When a second key (Shift, for example) is held, multiply speed by 1.6. This adds a second animation state to your state machine — "run" — without changing the underlying architecture at all.

**Implement coyote time.** This is the classic platformer technique (named after Wile E. Coyote) where the player can jump a few frames after walking off an edge. It's built on the same input-buffer idea introduced in this lesson. You don't need a platformer for this exercise — just implement the timer pattern and see that you understand how the window works.

**Test on a locked frame rate.** Most engines let you cap fps. Try running at 15 fps, then 30, then 60, then unlimited. Watch your character. If speed varies, find the bug. If speed is constant, congratulate yourself — you've achieved the real goal of this lesson.

**Try a gamepad.** If you have a controller, read the left stick axes and use them directly as the direction vector (after dead-zone filtering). Notice how the normalized direction still makes diagonal movement consistent. Notice how partial stick deflection naturally produces slower movement — which is one nice property of analog input.

**Read your engine's CharacterBody / Rigidbody docs.** At L05 and beyond, your character will need to interact with the environment — walls, floors, slopes. How you apply velocity matters: writing directly to `position` ignores the physics engine entirely and will cause characters to clip through walls. Physics bodies (`CharacterBody2D` in Godot, `Rigidbody2D` in Unity) wrap your velocity in the engine's collision pipeline. Understanding the difference now will save you from a painful rewrite later.

You've learned to quantify movement in real-world units, tie it to elapsed time, and let input drive animation state. That's the complete physics-and-control foundation of a 2D character. The remaining gap is the world the character moves through — and that's exactly what L05 covers. Tilemaps give you levels: rooms with walls, floors, and structured layout. Once you have a tilemap, your delta-time velocity just needs to bounce off it. The concepts you built here — velocity, collision direction, movement state — slot directly into tilemap collision without modification. The pieces are about to start connecting.
