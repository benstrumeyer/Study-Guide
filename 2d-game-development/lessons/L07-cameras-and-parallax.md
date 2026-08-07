# L07 — Framing the Action and Faking Depth

> **Your camera is a storyteller**: where it looks, how it moves, and what it reveals shapes how players feel about your world — long before art or music get any credit.

**Tier:** Advanced  ·  **Lesson handle:** Make a camera smoothly follow the player within a dead zone, clamp it to level edges, and scroll two background layers at different speeds for parallax.

---

## Intuition

Imagine you are a sports photographer at a track meet. You are not glued to the starting line. You are not bolted to the ceiling watching from above. You walk alongside the sprinters, keeping them roughly centered in your viewfinder — but not perfectly centered. You give them a little breathing room in the direction they are running so the photo feels like there is somewhere to go. You do not spin wildly every time a runner twitches. You absorb small movements and only chase big ones.

That, in a sentence, is a well-designed 2D camera.

Now add depth. You are at that same track meet, but behind the sprinters there are distant bleachers. When you pan your camera left, the bleachers slide left too — but more slowly than the runners in front. That is parallax. The bleachers are far away, so they appear to move less as your viewpoint sweeps. Your eye reads this as real distance even though everything is flat on a photograph.

Both ideas — thoughtful following and faked depth — are what this lesson is about. Neither requires 3D geometry. Both require understanding how your engine maps "game world" positions onto the flat rectangle of the screen.

---

## What's Actually Happening

### World Space vs. Screen Space

Every object in your game lives in **world space**. The player might be at position (1400, 320) in a level that is 4000 pixels wide. But your screen is only 1280 pixels wide. You cannot show the whole level at once. Something has to decide which 1280×720 slice of the 4000×1200 world appears on screen at any given moment.

That something is the camera.

The camera is, at its core, a rectangle. Its top-left corner sits at some position in world space — call it `(cam_x, cam_y)`. Any world object at position `(wx, wy)` gets drawn at **screen position** `(wx - cam_x, wy - cam_y)`. If the camera moves right by 10 pixels (cam_x increases by 10), everything on screen appears to slide left by 10 pixels. The world does not actually move. Only the slice we're looking at changes.

This mapping — subtracting the camera's world position from every object's world position — is the entire mathematical foundation of a 2D camera. Everything else (lerping, dead zones, parallax) is decisions about how we update `(cam_x, cam_y)` each frame.

In most engines, this abstraction is handled for you. Unity has a `Camera` component. Godot has a `Camera2D` node. Phaser has `this.cameras.main`. But even when the engine does the heavy lifting, you need to understand the underlying model so you can push it where the engine's defaults fall short.

### The Viewport

The **viewport** is the rectangle of screen pixels that the camera renders into. In a simple game, the viewport is the entire window. In a split-screen game, each player gets their own smaller viewport. The viewport size, combined with the camera's zoom level, determines how much of the world is visible.

At zoom 1.0, if your viewport is 1280×720, you see exactly 1280×720 world-space pixels. At zoom 2.0, you see only 640×360 world-space pixels (magnified to fill the screen). At zoom 0.5, you see 2560×1440 world pixels (zoomed out). Zoom is just a scale factor applied to the world-to-screen mapping.

### Camera Follow: The Naive Approach and Its Problem

The simplest camera follow snaps the camera directly to the player:

```
-- pseudocode
cam_x = player.x - viewport_width / 2
cam_y = player.y - viewport_height / 2
```

This keeps the player dead-center every frame. It works, and many older games use it. But it has a flaw: it transmits every tiny player movement to the camera with zero delay. On a bumpy platform, the background rattles. During a landing, the whole scene jolts. It feels brittle.

The better approach is to not glue the camera to the player — instead, move the camera *toward* the player each frame by some fraction of the remaining distance.

### Linear Interpolation (Lerp) for Smoothing

**Lerp** (linear interpolation) between two values is:

```
result = a + (b - a) * t
```

Where `t` is between 0.0 and 1.0. At `t = 0`, you get `a`. At `t = 1`, you get `b`. At `t = 0.1`, you get 10% of the way from `a` to `b`.

Applied to camera follow:

```
-- pseudocode, runs every frame
cam_x = lerp(cam_x, target_x, smoothing * delta_time)
cam_y = lerp(cam_y, target_y, smoothing * delta_time)
```

Where `target_x = player.x - viewport_width / 2` (or wherever you want the player on screen), `smoothing` is something like 5–10, and `delta_time` is the frame time in seconds.

This creates **exponential decay**: the camera closes 50–90% of the gap each second, slowing as it approaches the target. The player can feel ahead of the camera slightly, which reads as momentum. It is the classic game-feel trick — almost every 2D platformer you have admired uses some variant.

**Important gotcha:** If you write `cam_x = lerp(cam_x, target_x, 0.1)` without multiplying by `delta_time`, your camera speed becomes frame-rate dependent. On a 60 Hz machine it feels fine; on a 30 Hz machine it lags; on a 144 Hz machine it feels snappy and different. Always involve `delta_time` in lerp-based camera movement.

### Dead Zones

A **dead zone** is a rectangular region centered on the screen. As long as the player stays inside the dead zone, the camera does not move. Only when the player exits the dead zone does the camera begin to follow.

Think of a fishing rod. The tip bobs constantly with small waves. But you only jerk the rod when something actually pulls the line hard — not for every tiny ripple. The dead zone is the ripple threshold.

Implementing a dead zone:

```
-- pseudocode
dead_zone_width  = 200   -- pixels in screen space
dead_zone_height = 120

-- player's position relative to camera center
local rel_x = player.x - (cam_x + viewport_width  / 2)
local rel_y = player.y - (cam_y + viewport_height / 2)

-- only move cam if player is outside the dead zone
if rel_x > dead_zone_width / 2 then
    cam_x = player.x - viewport_width / 2 - dead_zone_width / 2
elseif rel_x < -dead_zone_width / 2 then
    cam_x = player.x - viewport_width / 2 + dead_zone_width / 2
end
-- repeat for y
```

You can combine dead zones with lerp: instead of snapping the camera to the dead zone boundary, lerp the camera toward the boundary once the player exits. This gives you the stillness of a dead zone with the smoothness of lerp.

### Look-Ahead

**Look-ahead** shifts the camera target in the direction the player is moving. If the player runs right at high speed, the camera pulls ahead so the player sees more of what is coming and less of what they have already passed.

A simple version:

```
look_ahead_x = player.velocity_x * look_ahead_factor   -- e.g., factor = 0.3
target_x = player.x - viewport_width / 2 + look_ahead_x
```

More sophisticated versions lerp the look-ahead amount itself, so it builds up gradually as the player accelerates and fades out when they stop or reverse direction. This avoids the camera whipping backward when the player turns around.

### Camera Bounds and Clamping

Most levels have edges. A camera that reveals blank space beyond the level boundary breaks immersion. **Clamping** the camera to the level bounds prevents this:

```
-- pseudocode
cam_x = clamp(cam_x, 0, level_width  - viewport_width)
cam_y = clamp(cam_y, 0, level_height - viewport_height)
```

Apply clamping *after* your lerp/dead-zone logic, as the final step before rendering. This way the smoothing still runs — it just cannot push the camera outside the allowed region.

Near the edges of a level, clamping means the player will be off-center (pushed toward one side of the screen). That is intentional and correct. The camera has run out of world to show.

### Parallax Scrolling

Parallax is an optical phenomenon: objects farther from you appear to move less as your viewpoint shifts. Stand on a train. Nearby telephone poles blur past. Trees in the middle distance scroll more slowly. Distant mountains barely move at all.

In a 2D game you can fake this with layers:

- The **gameplay layer** (where the player, enemies, and platforms live) scrolls 1:1 with the camera. This is world space.
- A **mid-ground background layer** scrolls at maybe 0.5× the camera's movement. For every 100 pixels the camera moves right, this layer moves 50 pixels right.
- A **far background layer** scrolls at maybe 0.2× the camera's movement.
- A **sky layer** might not scroll at all, or scroll at 0.05×.

```mermaid
graph TD
    Cam[Camera moves 100px right] --> GP["Gameplay layer — scroll factor 1.0 → moves 100px"]
    Cam --> Mid["Mid-ground layer — scroll factor 0.5 → moves 50px"]
    Cam --> Far["Far background layer — scroll factor 0.2 → moves 20px"]
    Cam --> Sky["Sky layer — scroll factor 0.05 → moves 5px"]
```

**Lower scroll factor reads as farther away: each layer inherits a shrinking fraction of the camera's motion.**

The math is simple. Each layer has a **scroll factor** between 0 and 1. When rendering a layer:

```
layer_draw_x = layer_base_x - cam_x * scroll_factor
```

At scroll factor 1.0, the layer moves exactly with the camera (it is effectively in world space — stationary relative to the world). At scroll factor 0.0, the layer never moves (it is "infinitely far away"). At 0.5, it moves half as fast as the world.

Wait — that logic seems backwards. Let me clarify. When the camera moves right (cam_x increases), everything in the world appears to move left on screen (screen_x = world_x - cam_x, so it decreases). A parallax background should also appear to move left — but by a smaller amount. So:

```
-- screen position of a parallax layer element
screen_x = layer_world_x - cam_x * scroll_factor
```

If scroll_factor = 0.5 and cam_x goes from 0 to 100, the layer's screen position shifts by -50. It scrolled left, but only half as much as the gameplay layer. That is the parallax effect.

Some engines expose this directly. Godot's `ParallaxLayer` node has a `motion_scale` property (the scroll factor). Phaser's `TileSprite` can be offset each frame based on `cameras.main.scrollX`. Unity typically handles parallax manually in a script since it does not have a built-in parallax system for 2D.

### Infinite Scrolling Backgrounds

For very wide (or infinite) levels, you do not want a single enormous background image. Instead, you tile a smaller image and shift it in a loop. The screen only ever sees one or two copies of the image at a time, but as the camera scrolls, you reposition the image so it appears to tile seamlessly:

```
-- pseudocode for a tiling parallax layer
offset_x = (cam_x * scroll_factor) mod image_width
draw_image(layer_image, -offset_x, 0)
if -offset_x + image_width < viewport_width then
    draw_image(layer_image, -offset_x + image_width, 0)  -- draw second copy to fill gap
end
```

This keeps memory use constant no matter how wide your level is.

### Pixel-Perfect Rendering and Integer Scaling

If your game has a low-resolution art style — say, a 320×180 pixel game world scaled up to a 1920×1080 screen — you need **integer scaling**. Scaling 320×180 by 6× gives exactly 1920×1080 with no subpixel artifacts. Non-integer scales (like 5.5×) cause some pixels to appear larger than others, creating a shimmery, uneven look that destroys the retro aesthetic.

Pixel-perfect rendering also means **snapping camera positions to whole pixels** before rendering. If your camera is at (100.7, 50.2), round to (101, 50) before you apply the world-to-screen transform. This prevents sprites from "swimming" between adjacent pixels as the camera moves.

A common workflow for pixel-perfect games:

1. Render the game world at the low resolution (e.g., 320×180) into an off-screen render texture.
2. Scale that texture up to the screen using nearest-neighbor filtering (not bilinear — bilinear blurs the pixels).
3. Never let non-integer scales touch your sprites.

Godot's `Camera2D` has a "pixel perfect" option that handles integer snapping automatically. In other engines, you typically manage it yourself.

### Resolution Independence and Aspect Ratio

Your game was designed at some reference resolution. When players run it at different resolutions or on different aspect ratios (16:9 vs. 4:3 vs. 21:9), you need a policy for how the viewport adapts.

The main choices:

- **Fixed resolution with letterboxing/pillarboxing:** Render at your design resolution. Add black bars to fill the remaining space. Simple. Consistent. Wastes some screen on ultrawide monitors.
- **Expand viewport:** Show more of the world on wider screens. Advantages on wide monitors but can expose areas that should be off-screen (items waiting to enter, level edges before clamping kicks in).
- **Stretch to fill:** Distort the image to fill the screen. Looks bad for most games.
- **Scale and crop:** Fill the screen by zooming in until the shorter dimension matches, then crop the longer dimension. Loses content at the sides or top/bottom.

Most 2D games use letterboxing or expand-viewport. Pick a policy early and design your levels to accommodate it. If you use expand-viewport, make sure your parallax backgrounds are wide enough to cover the extra width that wide-screen players will see.

### Screen Shake

Screen shake is the camera rapidly displacing itself a small random amount each frame, then decaying back to zero. It communicates impact — explosions, heavy landings, boss slams.

A minimal screen shake system:

```
-- state
shake_intensity = 0.0
shake_decay     = 10.0   -- how fast it fades per second

-- trigger (call this when something big happens)
function trigger_shake(intensity):
    shake_intensity = intensity   -- e.g., 8.0 pixels

-- update (runs every frame)
function update_shake(delta):
    if shake_intensity > 0 then
        offset_x = random(-shake_intensity, shake_intensity)
        offset_y = random(-shake_intensity, shake_intensity)
        shake_intensity -= shake_decay * delta
        shake_intensity = max(shake_intensity, 0)
    else
        offset_x = 0
        offset_y = 0
    end

-- apply
final_cam_x = cam_x + offset_x
final_cam_y = cam_y + offset_y
```

Apply shake **after** all other camera logic (follow, clamp, look-ahead) and **before** rendering. Shake is purely a presentational offset — it should not affect the underlying camera position that your follow logic is tracking.

For a more polished shake, use a perlin/simplex noise function instead of pure random. Noise-based shake moves smoothly between shake frames rather than jumping to a fully uncorrelated position each frame. The result feels more organic and less like a teleporting camera.

```mermaid
flowchart TD
    A["Compute target from player position\n(+ dead zone check)"] --> B["Lerp cam toward target\n(× delta_time)"]
    B --> C["Add look-ahead offset\n(lerped, not raw velocity)"]
    C --> D["Clamp to level bounds"]
    D --> E["Round to nearest pixel\n(if pixel-perfect)"]
    E --> F["Add screen-shake offset\n(render-only, not fed back)"]
    F --> G["Render frame"]
```

**Order is the whole game: clamp after lerp so edges ease instead of snap, and shake last so it never pollutes the follow state that next frame's lerp reads from.**

### Multiple Viewports and Split Screen

Split screen divides the window into two (or more) viewports. Each viewport has its own camera tracking its own player. The core implementation:

1. Divide the window rectangle into N sub-rectangles (e.g., left half and right half for 2-player).
2. For each player, render the world through their camera, clipped to their sub-rectangle.
3. Composite the sub-rectangles onto the final frame.

The complexity is not in the camera math — it is in making sure every system (UI, audio listeners, input routing) knows which player it belongs to. Most engines expose viewport objects or camera targets that handle the clipping. In Godot, you can use multiple `SubViewport` nodes. In Unity, each camera can render to a different portion of the screen via the `Viewport Rect` property. In Phaser, `ScenePlugin.add.camera()` creates additional cameras with their own bounds.

---

## The Workflow (copy this)

Use this sequence every time you set up a 2D camera system:

1. **Establish the viewport size.** Decide your reference resolution (e.g., 1280×720). Set this as the render target size. If you want pixel-perfect retro scaling, choose a low-res base (e.g., 320×180) and a target display resolution (e.g., 1920×1080) with integer scale factor (6×).

2. **Implement raw camera follow first.** Make `cam_x = player.x - viewport_width / 2` and confirm it works before adding any smoothing. Rendering raw follow correctly proves your world-to-screen math is right.

3. **Add lerp smoothing.** Replace the snap assignment with a lerp. Tune the smoothing factor so the camera feels responsive but not jerky. A `smoothing` value of 5–8 is a reasonable starting point. Make sure you multiply by `delta_time`.

4. **Add the dead zone.** Define dead zone dimensions in screen pixels. Update the camera target only when the player exits the dead zone. Test by standing still and making tiny player movements — the camera should not react.

5. **Add look-ahead.** Read the player's velocity. Offset the camera target by a fraction of that velocity. Lerp the look-ahead offset itself so it builds and fades gradually. Test by running in one direction and reversing — the camera should ease into the new direction.

6. **Clamp to level bounds.** After all follow logic, clamp `cam_x` and `cam_y` to the valid range. Walk to every corner of your level to confirm the camera never shows blank space.

7. **Add parallax background layers.** Create at least two background layers. Assign each a scroll factor (e.g., 0.2 and 0.5). Each frame, position each layer at `base_x - cam_x * scroll_factor`. Scroll to both edges of the level to confirm the layers cover the full range without gaps.

8. **Add screen shake.** Implement the shake system. Wire a test trigger to a key. Press it and watch the camera jitter and decay. Confirm shake is applied on top of — not instead of — your follow logic.

9. **Verify pixel snapping (if applicable).** If you are doing pixel-perfect rendering, confirm that camera positions are rounded to integers before rendering. Check by zooming in on a diagonal edge — it should be clean pixel steps, not a blurry line that shimmers.

10. **Test edge cases.** Small levels where the camera should never move at all. Levels narrower than the viewport (the camera should be pinned to 0). Dying near an edge. Spawning in a corner. Rapid direction reversals.

---

## Produce the Artifact

By the end of this lesson, you should be able to sit down and implement the following from scratch or near-scratch in your engine of choice. Here is exactly what you are building:

**The target:** A character (your player from L06) in a level at least three times wider than the viewport. Two tiling background layers. The camera should smoothly follow the player, respect a dead zone, clamp to level edges, and the two background layers should scroll at visibly different speeds.

### Step-by-step self-check

**Step 1 — Set up a wide level.** Make your level world at least 3× the viewport width (e.g., viewport 1280px wide, level 4000px wide). Place platforms at various x positions across the full width. Place a clear boundary at x=0 and x=4000 (walls or visual markers).

**Step 2 — Follow with lerp.** Implement the camera follow with lerp smoothing. Run your game and sprint from one end to the other. The camera should lag slightly behind fast movement and catch up smoothly. If the camera teleports, you forgot delta_time. If it never catches up, your smoothing factor is too low.

**Step 3 — Add the dead zone.** Pick a dead zone about 15–20% of the viewport width and height (e.g., 200×120 in a 1280×720 viewport). Implement it. Test: stand still, nudge the player left and right by 50 pixels — the camera should not move at all. Now walk until the player exits the dead zone — the camera should begin following.

**Step 4 — Clamp to bounds.** Add the clamp. Walk to the leftmost wall. The camera should stop before it shows anything beyond x=0. Repeat on the right. Repeat on top and bottom edges.

**Step 5 — Add two parallax layers.** Create two background images (or colored rectangles if you are just testing). Assign one a scroll factor of 0.2, the other 0.5. Each frame, render them at their parallax-offset positions. Run from the left edge to the right edge. The far layer (0.2) should barely move; the mid layer (0.5) should move noticeably but slower than the world.

**Step 6 — Verify the edge gap.** Stand at the far right of the level. The parallax layers should still cover the full viewport — no gap on the right side of the screen. If you see a gap, your background images are not wide enough, or you need to tile them.

**Passing criteria:** All six steps work. You can sprint from one end of the level to the other and back. The camera follows with a noticeable but comfortable lag. It never reveals space outside the level. The two background layers scroll at different speeds and remain gap-free.

### Engine-specific notes

**Godot 4:** Use `Camera2D`. Set `position_smoothing_enabled = true` and tune `position_smoothing_speed`. For dead zones, use the `drag_horizontal_enabled`, `drag_left_margin`, and `drag_right_margin` properties (these define the dead zone as a fraction of the viewport). For parallax, use `ParallaxBackground` with nested `ParallaxLayer` nodes — each layer has a `motion_scale` Vector2 for x and y scroll factors. Clamping is `limit_left`, `limit_right`, `limit_top`, `limit_bottom` on the `Camera2D` node.

**Unity (2D):** Unity does not have a built-in 2D camera follow — you write a component script. Use `Vector3.Lerp` on the camera's transform position in `LateUpdate()` (always use `LateUpdate` so the camera moves after the player has moved for that frame). For parallax, create a script that moves each background layer's `transform.position.x` by `Camera.main.transform.position.x * scrollFactor`. For clamping, use `Mathf.Clamp` on the camera position before applying it.

**Phaser 3:** `this.cameras.main.startFollow(player, true, lerpX, lerpY)` — the third and fourth arguments are the lerp values (0–1). `setDeadzone(width, height)` adds a dead zone. `setBounds(x, y, width, height)` clamps. For parallax, create `TileSprite` objects for each layer and in the `update` loop do `layer.tilePositionX = this.cameras.main.scrollX * scrollFactor`.

---

## Pitfalls

**1. Camera jitter from non-delta-time lerp.**
If you lerp by a fixed value like `lerp(cam, target, 0.1)` every frame, the camera moves faster on high-FPS machines and slower on low-FPS machines. Players with different frame rates experience different camera responsiveness.
*Fix:* Always multiply the lerp factor by `delta_time` (frame time in seconds). `lerp(cam, target, smoothing * delta_time)` where `smoothing` is something like 5–8.

**2. Clamping before lerp.**
If you clamp cam_x before the lerp calculation, the lerp target is already clamped and the camera snaps hard at level edges instead of easing.
*Fix:* Compute the lerp first, then clamp the result. Order is: (1) compute target from player position, (2) lerp camera toward target, (3) clamp to level bounds.

**3. Parallax gaps at level edges.**
At the far right of the level, a background layer with scroll factor 0.5 has moved only half as far as the camera. If your background image is exactly as wide as the level, the right half of the image is now off-screen-right — and a gap appears on the right.
*Fix:* Background images need to be wide enough to cover the full range of parallax offset. Alternatively, tile them and calculate the correct number of tiles. The required width for a non-tiling background is roughly `viewport_width + level_width * scroll_factor`.

**4. Screen shake affecting follow logic.**
If you add the shake offset to `cam_x` and then use `cam_x` as the base for the next frame's lerp, your camera drifts. The follow logic thinks the shake offset is the true camera position and tries to lerp away from it.
*Fix:* Maintain a separate `base_cam_x` and `base_cam_y` for your follow logic. Apply the shake as a final rendering offset only: `render_cam_x = base_cam_x + shake_offset_x`. Never feed shake offsets back into the follow state.

**5. Pixel swimming in pixel-art games.**
Sub-pixel camera positions cause sprites to flicker between neighboring pixels as the camera moves. One frame a sprite renders at screen-x 24, the next at screen-x 25, then 24 again — it shimmers.
*Fix:* Round `cam_x` and `cam_y` to the nearest integer before applying the world-to-screen transform. Do this as the last step before rendering.

**6. Dead zone tuned in world space instead of screen space.**
A dead zone of "20 world pixels" means something very different at zoom 1× vs. zoom 2×. If you tune it in world units, it behaves inconsistently when zoom changes.
*Fix:* Define your dead zone in screen pixels, then convert to world units by dividing by the zoom factor. Or use your engine's built-in dead zone feature, which typically handles this correctly.

**7. Camera moving after player is dead.**
The player dies. Their position freezes or jumps to a respawn point. The camera, still lerping, suddenly races across the level to the new position.
*Fix:* When the player dies, either snap the camera instantly to the respawn point (reset the lerp state), or freeze the camera at the death position until a transition (fade-out/fade-in) covers the movement.

**8. Look-ahead whipping on direction reversal.**
Look-ahead based directly on `player.velocity_x` reverses instantly when the player turns. If the look-ahead factor is large, this yanks the camera violently backward.
*Fix:* Lerp the look-ahead offset itself toward the new target each frame. `lookahead_x = lerp(lookahead_x, player.velocity_x * factor, transition_speed * delta_time)`. This smooths the transition when velocity changes suddenly.

---

## Terms Used

- **World space:** The coordinate system in which all game objects exist. Independent of what is visible on screen.
- **Screen space:** The coordinate system of the actual display, with (0,0) at the top-left of the window (or viewport). Screen positions are derived by subtracting the camera's world position.
- **Viewport:** The rectangular region of the screen that the camera renders into. In single-player games, this is usually the entire window.
- **Camera position:** The world-space coordinates of the top-left (or center, depending on convention) of the viewport rectangle.
- **Lerp (linear interpolation):** Moving a value from A toward B by a fraction t each frame. Used here to create smooth camera motion that closes the gap exponentially.
- **Smoothing factor:** The multiplier in a lerp-based camera system (multiplied by delta_time) that controls how aggressively the camera chases its target.
- **Dead zone:** A rectangular screen-space region within which player movement does not trigger camera movement. Reduces unnecessary camera motion for small inputs.
- **Look-ahead:** Offsetting the camera target in the direction of player travel so the player can see more of what is ahead.
- **Clamping:** Restricting a value to a minimum and maximum. Used to prevent the camera from revealing space beyond the level boundaries.
- **Parallax scrolling:** Rendering multiple background layers at different scroll speeds to simulate depth. Distant layers scroll slower than near ones.
- **Scroll factor:** A multiplier (0–1) that determines how fast a parallax layer moves relative to the camera. 0 = stationary, 1 = moves with world, 0.5 = half speed.
- **Tiling:** Repeating a texture seamlessly to cover an area wider than the texture itself. Used in parallax layers to cover wide levels without huge image assets.
- **Pixel-perfect rendering:** Rendering so that every game pixel maps to an exact integer number of screen pixels, preventing subpixel artifacts.
- **Integer scaling:** Scaling a low-resolution render target by a whole number (2×, 3×, 6×) to maintain perfect pixel alignment.
- **Nearest-neighbor filtering:** A texture sampling method that picks the nearest pixel without blending. Required for pixel-art games to avoid blurry scaling.
- **Render texture / off-screen buffer:** A texture that the GPU renders into instead of directly onto the screen. Used in pixel-perfect workflows to render the game at low resolution before scaling up.
- **Screen shake:** A camera effect that briefly displaces the camera by small random offsets to communicate impact or intensity, then decays back to zero.
- **Perlin/simplex noise:** A type of smooth pseudo-random noise that changes continuously. Used in screen shake for more organic-feeling displacement than pure random.
- **Split screen:** Dividing the screen into multiple viewports, each with its own camera, typically for local multiplayer.
- **Letterboxing:** Black bars added to the top and bottom (or sides) of the screen to preserve aspect ratio when the window's ratio does not match the design ratio.
- **Aspect ratio:** The ratio of width to height of the viewport. 16:9 is 1.778:1. Mismatches between design ratio and display ratio require a policy to resolve.
- **LateUpdate / post-physics update:** A phase of the game loop that runs after all physics and movement has been applied for the frame. Cameras should update here to avoid a one-frame lag.

---

## Going Deeper

Before moving on, practice these variations:

- **Implement look-ahead with a lerped offset** and tune it until direction reversals feel smooth but not sluggish. The right feel is that the camera notices the new direction within about half a second, not instantly and not after two seconds.
- **Try a noise-based screen shake** instead of random. Generate the offset by sampling 2D simplex noise at `(shake_timer * frequency, 0)` and `(0, shake_timer * frequency)` for x and y independently. Compare how it feels against the pure-random version.
- **Implement a three-layer parallax:** sky (0.05), distant mountains (0.2), mid-ground buildings (0.5). All tiling, all seamless at both level edges.
- **Read about camera systems in shipped games.** "Scroll Back: The Theory and Practice of Cameras in Side-Scrollers" by Itay Keren (freely available online) is the best single resource ever written on 2D camera design. It categorizes every technique used in commercial games from 1980 to 2015 with diagrams. Budget an hour. It will permanently change how you see camera work.
- **If your engine supports it, try a pixel-perfect setup.** Create a 320×180 SubViewport (Godot) or render texture (Unity), render your game into it at that resolution, then display it scaled 6× to 1920×1080 with nearest-neighbor. Compare the crispness to your non-pixel-perfect version.

The camera and parallax techniques in this lesson are the final piece of "feeling like a real game" at the systems level. From here, your world moves, your depth reads correctly, and your player is always in the right place on screen. But a world that moves correctly is not the same as a world that *feels alive*. The next rung — **L08: Juice, Feel, Particles, and HUD** — is about adding the layer of sensory feedback that turns a technically correct simulation into something that makes players lean forward in their chair. Every punch needs a flash. Every coin needs a pop. Every death needs a moment. L08 teaches you how to make your game *pop*.
