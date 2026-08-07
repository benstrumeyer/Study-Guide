     1	# L08 — The Difference Between Working and Feeling Good

> **Game feel is not decoration**: every frame of feedback is a promise the game makes to the player's nervous system — break it and they stop trusting the world.

**Tier:** Advanced  ·  **Lesson handle:** Add a damage moment that combines a particle burst, a short hit-stop, screen shake, a tweened squash-and-stretch, a sound, and a HUD health bar that animates down.

---

## Intuition

Think about two versions of the same action: you tap a key and a button clicks, or you tap it and nothing happens. Mechanically, the outcome is identical — the button was pressed. But one version felt real and one felt broken. Your hand expected a click the way your ear expects an echo in a cave. When the echo doesn't come, something is wrong.

That gap — between a working mechanic and a *felt* mechanic — is what game developers call **juice** or **game feel**. The term is deliberately a little unscientific because the underlying skill is part engineering, part filmmaking, part sound design, and part sleight of hand.

Here is the mental model to carry through this entire lesson: **every significant event in your game is an opportunity to give the player three things simultaneously — visual confirmation, physical sensation, and audio punctuation.** Miss any one of them and the event feels thin. Hit all three and the player will say "this game has a great feel" without being able to explain why.

A real-world parallel: watch a film fight scene with the sound off. It looks limp. Now close your eyes and listen. The punches sound like watermelons hitting concrete — completely unrealistic — but with the audio on, the whole scene pops. The sound design team is not recording real punches; they are recording the *idea* of a punch directly into your brainstem. That is exactly what juice does. You are not animating a character squashing; you are animating the *idea* of impact into your player's body.

---

## What's Actually Happening

### The Physiology of Feedback

Human perception processes audio faster than vision. Cochlear nerve signals reach the brainstem in about 8–10 ms; visual cortex processing takes 50–100 ms. This means sound is your fastest feedback channel. When you pair a visual event with a slightly-leading or concurrent audio cue, the brain uses the sound to anchor the moment and retrofits the visual to match. This is why a crunch sound makes a punch feel harder even when the animation is unchanged. You are not deceiving the player — you are giving their perception the scaffolding it needs to feel the event fully.

The second mechanism is **prediction and violation**. Players build a mental model of how your world responds to input. Every time a sword swing produces a screen shake, that shake becomes expected. The first time the screen *doesn't* shake (boss is immune) or shakes *more* (critical hit), the violation is informative and exciting. Juice therefore is not random noise — it is a vocabulary. You establish conventions and then bend them for drama.

### Tweening and Easing Curves

A **tween** (short for in-between) is an interpolation from value A to value B over time T. A linear tween moves at constant speed. Easing curves reshape that movement so the interpolation accelerates or decelerates in organic ways.

The family of curves every game developer should memorise:

- **Ease-In**: starts slow, ends fast. Use for things that build momentum (a charge attack).
- **Ease-Out**: starts fast, ends slow. Use for things that decelerate (a coin settling to ground).
- **Ease-In-Out**: slow, fast, slow. Use for things that feel smooth and intentional (UI panels sliding in).
- **Elastic**: overshoots the target and bounces back. Use for springy, playful feels (a health bar filling up after a heal).
- **Bounce**: simulates a ball bouncing to rest. Use for things that drop and land.
- **Back**: pulls back slightly before moving forward. Use for a "windup" feel.

The math behind ease-out is deceptively simple. A quadratic ease-out for a value `t` in [0,1] is just `t * (2 - t)`. The cubic version is `1 - (1-t)^3`. You do not need a library for this — but most engines (Godot's `Tween`, Unity's `AnimationCurve`, Pygame's own lerp helpers) provide them out of the box.

**Squash and stretch** is one of the twelve classical principles of animation (from Disney's Ollie Johnston and Frank Thomas). The rule: any object that moves convincingly should compress along the axis of impact and elongate along the axis of travel. When you squash a character on landing, scale them to something like `(1.3, 0.7)` — wider and shorter — for a few frames, then ease them back to `(1.0, 1.0)`. The total volume (width × height) stays roughly constant, which sells the illusion that mass is being conserved. In 2D, `squash_scale = Vector2(1.3, 0.7)` on hit, then tween back to `Vector2(1.0, 1.0)` over about 0.15–0.25 seconds with an elastic ease-out.

### Hit-Stop and Freeze Frames

**Hit-stop** is the technique of freezing or dramatically slowing the game world for 2–12 frames at the moment of impact. It was pioneered in arcade fighting games (Street Fighter II is the canonical example) and it does something counterintuitive: stopping the world at the moment of maximum action makes the action feel heavier.

The mechanism is perceptual: your eye has just witnessed fast movement followed by a sudden stop. That stop implies that something massive resisted the movement — something with weight. A sword that passes through an enemy without slowing looks weightless. A sword that stops for 4 frames at the moment of contact looks like it hit bone.

Implementation: when a hit is detected, set `Engine.time_scale = 0.05` (Godot) or `Time.timeScale = 0.05` (Unity) for a fixed real-time duration of about 60–100 ms, then restore it. The crucial detail is that you measure the duration in **real time** (using an unscaled timer or a coroutine with `WaitForSecondsRealtime` in Unity), not in game time — otherwise the restoration timer itself gets slowed and the freeze lasts forever.

Some developers prefer not to alter global time scale, instead pausing only the specific animated objects involved. This is more surgical and avoids side effects on particle systems, timers, and UI animations. In Godot you can set `process_mode = PROCESS_MODE_DISABLED` on a node temporarily. In Unity you can use separate `Time.unscaledDeltaTime` for systems that should ignore the freeze.

### Screen Shake Budgeting

Screen shake is one of those tools that feels great in small doses and nauseating in large ones. The key concept is **trauma-based shake**, popularised by Squirrel Eiserloh's GDC talk. Instead of applying shake directly, you maintain a `trauma` value from 0.0 to 1.0. Shake intensity equals `trauma^2` or `trauma^3` (squaring makes small hits subtle and large hits explosive, which is the right distribution). Trauma decays over time — subtract a fixed amount per second, say `0.8` per second. Each gameplay event adds to trauma rather than setting shake directly.

The shake itself should use **Perlin noise or simplex noise** rather than random numbers. Sampled over time, noise produces smooth, organic camera displacement. Random values produce jitter that reads as electronic noise. Pass `Time.total * shake_speed` into a noise function and multiply the output by `max_offset * trauma^2`. Typical values: `max_offset` of 8–16 pixels for most events, `shake_speed` around 10–20.

Two axes of shake plus a small rotation component (±1–2 degrees) produces the most cinematic feel. Rotation is optional but adds a lot at low cost.

**Budgeting rule of thumb**: a single enemy hit should add about 0.3–0.4 trauma. Death or an explosion adds 0.6–0.8. Screen shake from multiple simultaneous events should not be additive above 1.0 — clamp trauma at 1.0 and let the decay handle it.

### Particle Systems

A **particle system** is a simulation of many small independent objects (particles) each with their own position, velocity, lifetime, colour, and scale. The emitter spawns them; each particle lives out its lifetime according to its initial parameters and then disappears.

The key parameters every particle emitter exposes:

| Parameter | What it Controls |
|---|---|
| Emission rate / burst count | How many particles spawn per second or in one shot |
| Lifetime | How long each particle lives (in seconds) |
| Initial velocity | Speed and direction at birth (often with randomness) |
| Velocity spread / cone angle | How much direction varies across particles |
| Gravity / acceleration | Forces acting on particles after birth |
| Scale over lifetime | Size from birth to death (often shrinks to zero) |
| Color over lifetime | Gradient from birth color to death color (often fade to transparent) |
| Texture / sprite | The image each particle uses |

For a damage hit burst: spawn 8–20 particles in a ring or random spread around the impact point. Give them high initial velocity (200–400 px/s) in outward directions. Set lifetime to 0.2–0.4 seconds. Scale from 1.0 to 0.0 over lifetime. Colour from bright white or yellow to orange to transparent. Add a small downward gravity (200–400 px/s²) so they arc rather than flying in perfect lines.

**Performance caveat**: particles are cheap per-particle but expensive if you spawn thousands. On 2D mobile targets, keep burst counts under 50 per event. On desktop you have headroom to 200–300 per burst before you need to start thinking about GPU instancing. Most modern engines handle 2D particles via GPU sprites and can sustain tens of thousands simultaneously, but your gameplay events should not require that — restraint is a design virtue as much as a performance one.

### Audio Feedback and Layering

A damage event should play at minimum two sounds: a **hit impact** and, if the enemy dies, a **death sound**. But the more powerful technique is **layering** — playing two or three sounds simultaneously that occupy different frequency ranges.

A punchy hit effect is often constructed from three layers:
1. A short transient — a crack or snap — which occupies the high-mid range and hits the ear first
2. A low thump or boom that follows immediately and adds perceived weight
3. Optionally, a brief environmental tail (the space the hit happened in)

In code this means triggering multiple `AudioPlayer` nodes at once, each with a different `AudioStream`. Most engines let you control pitch slightly at playback time — adding ±5–10% random pitch variation to the same sound clip prevents repetition fatigue (the "machine gun effect" where players tune out a repeated identical sound after a few seconds).

**Priority**: sound matters more than visuals for feel. If you are short on development time, invest in sound first.

### Coyote Time and Input Buffering

These two techniques are about making the game *feel responsive* at the input layer — a less visible but equally important dimension of game feel.

**Coyote time** (named after Wile E. Coyote who could run off a cliff and hover briefly) is the grace period after a player walks off a ledge during which they can still jump. Typically 0.1–0.2 seconds. Without it, players feel like they are "missing" jumps near platform edges even when they did everything right. With it, jumps feel crisp and fair.

```
# Pseudocode
if on_floor:
    coyote_timer = COYOTE_TIME   # 0.15 seconds
elif coyote_timer > 0:
    coyote_timer -= delta

can_jump = on_floor or coyote_timer > 0
```

**Input buffering** (also called jump buffering or action buffering) is the reverse: the player pressed jump slightly *before* landing. Store the input with a timestamp; if the player lands within a buffer window (again, 0.1–0.2 seconds) after the press, execute the jump anyway. Players do not consciously notice either technique — they just feel that the game "gets them."

```
# Pseudocode
if jump_pressed:
    jump_buffer_timer = BUFFER_TIME  # 0.15 seconds

if just_landed and jump_buffer_timer > 0:
    do_jump()
```

Both techniques share a philosophy: **never punish the player for being slightly early or slightly late**. The window within which precise input is required should be wider than the player's reaction time margin.

### UI, HUD, and Screen-Space vs World-Space

**World-space UI** is anchored to a position in the game world. Damage numbers that float up from an enemy, speech bubbles above a character's head, health bars that hover over enemies in an RPG — these live in world coordinates and move with the camera.

**Screen-space UI** is fixed to the screen itself. Your health bar in the corner, the score counter, the minimap — these don't move when the camera moves. They are rendered in a separate pass, usually by a separate camera or canvas that has no relationship to the game world camera.

In Godot, screen-space UI lives on a `CanvasLayer` with `layer = 1` (or higher), placed above the game world nodes. The game world renders on layer 0; the UI renders on top. In Unity, a `Canvas` component set to **Screen Space - Overlay** does the same thing. In Phaser, you can create a second camera that is not scrolled and place UI elements under it.

```mermaid
graph TD
    subgraph "Layer 1 — rendered on top"
        HUD["Screen-space UI (CanvasLayer / Canvas Overlay)<br/>health bar, score, minimap — fixed to viewport"]
    end
    subgraph "Layer 0 — game world"
        World["World camera + game world nodes"]
        WSUI["World-space UI<br/>damage numbers, speech bubbles, enemy health bars"]
        World --> WSUI
    end
    World -. "does not move" .-> HUD
```

**Screen-space UI sits on its own render layer above the world and ignores camera movement; world-space UI is a child of the world and moves with the camera.**

**Anchoring and responsive layout** matters even in game HUDs. If you hardcode `health_bar.position = Vector2(20, 20)`, your game looks fine at 1920×1080 but broken at 2560×1440 or on a phone at 360×640. Instead, anchor UI elements to corners or edges of the screen using relative anchors. Godot's `Control` nodes have anchor properties (`anchor_left`, `anchor_top`, etc.) with values from 0.0 (left/top edge) to 1.0 (right/bottom edge). A health bar anchored to the top-left with a fixed margin of 20px will sit correctly at any resolution. Unity's `RectTransform` uses the same concept.

For damage numbers specifically, spawn them in world-space but convert the world position to screen position before rendering them as UI, or spawn them as child nodes of a world-space sprite. Godot's `Node2D.get_global_transform_with_canvas()` can help with coordinate conversion. In Unity, `Camera.WorldToScreenPoint()` does the same.

### Animating the Health Bar

A health bar that snaps instantly to its new value is technically correct but emotionally flat. Two upgrade techniques:

**Lagging fill**: when health decreases, the bar has two layers — the current (real) fill and a "ghost" fill. The current fill snaps immediately. The ghost fill (often white or yellow, slightly translucent) decays slowly toward the real value over 0.5–1.0 seconds. This is the technique used in games like Hollow Knight and many JRPGs — you see your health drop, then the ghost chases after it, reinforcing the loss.

**Tween to new value**: instead of snapping, tween the bar width/fill from old value to new value over 0.15–0.3 seconds using an ease-out curve. This is simpler than the ghost technique but smoother than a snap. For healing, use an elastic or overshoot ease so the bar bounces slightly past the new value and settles — this communicates "gain" more satisfyingly than a straight ease-out.

### Accessibility-Friendly Feedback

Juice should not rely on any single channel. Players who are colour-blind need shapes and motion, not just colour changes. Players who are deaf need visual and haptic feedback, not just audio. Players with vestibular disorders can be made physically ill by excessive screen shake.

Best practices:
- Pair every colour-coded feedback (red health bar) with a non-colour signal (bar shrinks, icon changes)
- Add a **Reduce Shake** setting that scales `max_offset` down to 0 or near-zero without removing other feedback
- Ensure damage numbers have sufficient contrast against all possible backgrounds — use outline or drop shadow on floating text
- Make sounds optional but still produce screen-flash or vibration when sound is off
- Do not use red/green as your only way to distinguish "danger/safe" (red-green colour blindness is the most common variant)

These are not checkbox items — they are the same design philosophy as all other juice. You are building a vocabulary of feedback and it should be intelligible to as many players as possible.

---

## The Workflow (copy this)

When adding a new significant gameplay event (damage, pickup, death, level complete), run through this checklist in order:

1. **Define the event**: What happened? Who caused it? What should the player *feel* — surprise, power, loss, satisfaction?

2. **Visual: particle burst**
   - Choose spawn point (impact point or center of affected object)
   - Choose count (8–20 for a hit, 30–60 for an explosion)
   - Set velocity (outward, 200–400 px/s with ±30° spread)
   - Set lifetime (0.2–0.5 seconds)
   - Set color gradient (bright → transparent, or themed to the damage type)
   - Set scale curve (1.0 → 0.0)

3. **Feel: hit-stop**
   - Determine weight of the hit (light: 3 frames / 50 ms; medium: 5 frames / 80 ms; heavy: 8 frames / 130 ms)
   - Implement using real-time timer, not game-time timer
   - Choose scope: global time scale or per-object freeze

4. **Feel: screen shake**
   - Add trauma to the trauma value (light hit: +0.25, medium: +0.4, heavy: +0.6)
   - Verify trauma decays and does not stack infinitely

5. **Animation: squash and stretch**
   - On the receiving object, tween scale to `(1.35, 0.65)` over 1–2 frames
   - Tween back to `(1.0, 1.0)` over 0.2 seconds with elastic ease-out

6. **Audio: play sound**
   - Play the impact sound (with slight pitch randomisation ±8%)
   - If layered audio: trigger bass thump on a second player simultaneously

7. **HUD: animate health bar**
   - Snap the real fill to the new value immediately (or tween over 0.15 s)
   - Animate the ghost fill lagging 0.5–1.0 s behind
   - If health is low, trigger a pulse or red tint on the bar

8. **Polish pass**
   - Play the game and watch the event 10 times in a row
   - Ask: "does this feel like it has weight?"
   - Tune trauma, freeze duration, and particle count until yes

---

## Produce the Artifact

This is the self-check: implement a damage moment from scratch. Use whichever engine or framework you are working in. The moment must include all six elements.

### Step 1: Set up the scene

You need:
- A player character (a simple sprite or shape is fine)
- An enemy that can deal damage
- A HUD canvas/layer with a health bar

Create the health bar as two overlapping rectangles: a background (dark red), a ghost fill (white/yellow), and a current fill (bright red) in front. The ghost sits between the background and the current fill in draw order.

### Step 2: Particle burst

In Godot: add a `GPUParticles2D` (or `CPUParticles2D`) node as a child of your game world, not the HUD. Configure it as a one-shot emitter (`one_shot = true`, `explosiveness = 1.0`). Set emission shape to a small point or sphere. Set `amount = 16`, `lifetime = 0.3`, initial velocity 250 px/s with 360° spread, gravity 300 px/s² downward. Set colour gradient from `Color(1.0, 0.8, 0.2, 1.0)` (bright yellow) to `Color(1.0, 0.2, 0.2, 0.0)` (red, fully transparent). Set scale from 1.0 to 0.0. Move the emitter to the hit position and call `emitting = true`.

In Unity: create a `ParticleSystem` component. Set `Start Lifetime` to 0.3, `Start Speed` to 250 (px/unit — adjust for your scale), `Start Size` 0.1 to 0.0 with a curve. Under `Emission`, set `Burst` to 16 particles at time 0. Under `Color over Lifetime`, add the yellow-to-transparent gradient. Under `Force over Lifetime`, add downward gravity. Call `particleSystem.Play()` at the hit position.

### Step 3: Hit-stop

```python
# Godot (GDScript)
func trigger_hit_stop(duration_seconds: float) -> void:
    Engine.time_scale = 0.05
    await get_tree().create_timer(duration_seconds, true).timeout  # true = use real time
    Engine.time_scale = 1.0
```

Call `trigger_hit_stop(0.08)` when the hit is detected. The `true` argument to `create_timer` tells Godot to run the timer against real elapsed time, ignoring the scaled time. In Unity:

```csharp
// Unity (C#)
IEnumerator HitStop(float duration) {
    Time.timeScale = 0.05f;
    yield return new WaitForSecondsRealtime(duration);
    Time.timeScale = 1.0f;
}
// Call: StartCoroutine(HitStop(0.08f));
```

### Step 4: Screen shake

Maintain a `trauma` variable on your camera controller. Add a noise sampler (Godot has `FastNoiseLite`; Unity has built-in Perlin noise via `Mathf.PerlinNoise`).

```python
# Godot camera controller
var trauma: float = 0.0
var noise = FastNoiseLite.new()
var noise_y: float = 0.0
const MAX_OFFSET = 12.0
const SHAKE_SPEED = 14.0
const TRAUMA_DECAY = 0.9

func _process(delta):
    trauma = max(0.0, trauma - TRAUMA_DECAY * delta)
    var shake = trauma * trauma
    noise_y += delta * SHAKE_SPEED
    offset.x = MAX_OFFSET * shake * noise.get_noise_1d(noise_y)
    offset.y = MAX_OFFSET * shake * noise.get_noise_1d(noise_y + 100.0)

func add_trauma(amount: float) -> void:
    trauma = min(1.0, trauma + amount)
```

Call `camera.add_trauma(0.4)` on a medium hit.

### Step 5: Squash and stretch

```python
# Godot — on the character receiving the hit
func play_hit_squash() -> void:
    var tween = create_tween()
    tween.tween_property(self, "scale", Vector2(1.35, 0.65), 0.04)
    tween.tween_property(self, "scale", Vector2(1.0, 1.0), 0.2)\
         .set_trans(Tween.TRANS_ELASTIC).set_ease(Tween.EASE_OUT)
```

The first tween is fast (0.04 s) to feel instantaneous at impact. The recovery ease-out elastic gives the bounce back.

### Step 6: Sound

Play your impact sound from an `AudioStreamPlayer2D` node at the hit location. Randomise pitch:

```python
# Godot
func play_hit_sound() -> void:
    hit_player.pitch_scale = randf_range(0.92, 1.08)
    hit_player.play()
```

### Step 7: HUD health bar

```python
# Godot — health bar controller
@export var max_health: int = 100
var current_health: int = 100
var ghost_health: float = 100.0
const GHOST_DECAY_SPEED = 40.0  # units per second

func take_damage(amount: int) -> void:
    current_health = max(0, current_health - amount)
    # Snap real fill
    var new_ratio = float(current_health) / max_health
    var tween = create_tween()
    tween.tween_property(real_fill, "scale:x", new_ratio, 0.12)\
         .set_trans(Tween.TRANS_QUAD).set_ease(Tween.EASE_OUT)
    # Ghost fill starts decaying from _process

func _process(delta):
    var target = float(current_health) / max_health
    if ghost_health / max_health > target:
        ghost_health = max(float(current_health), ghost_health - GHOST_DECAY_SPEED * delta)
        ghost_fill.scale.x = ghost_health / max_health
```

The `real_fill` node is a `ColorRect` or `TextureRect` scaled on its X axis. Scaling on X from 1.0 to 0.0 visually empties it from right to left if you anchor it to the left edge.

### Step 8: Wire it up

In your hit detection code (probably in your enemy's collision handler or a hitbox's `body_entered` signal):

```python
func on_hit_detected(hit_position: Vector2) -> void:
    # Trigger all six elements
    spawn_particles(hit_position)
    trigger_hit_stop(0.08)
    camera.add_trauma(0.4)
    player.play_hit_squash()
    play_hit_sound()
    hud.take_damage(damage_amount)
```

```mermaid
sequenceDiagram
    participant Hitbox as Hitbox / collision handler
    participant Particles as Particle emitter
    participant Time as Engine time scale
    participant Camera as Camera (trauma)
    participant Player as Player sprite (tween)
    participant Audio as AudioStreamPlayer
    participant HUD as Health bar (real + ghost fill)

    Hitbox->>Particles: spawn_particles(hit_position)
    Hitbox->>Time: trigger_hit_stop(0.08) — real-time timer starts
    Hitbox->>Camera: add_trauma(0.4)
    Hitbox->>Player: play_hit_squash() — tween to (1.35,0.65) then back
    Hitbox->>Audio: play_hit_sound() — pitch randomised
    Hitbox->>HUD: take_damage(amount) — real fill snaps, ghost lags
    Time-->>Time: after 80ms real time, restore time_scale = 1.0
```

**One hit event fans out into six independent systems fired together, not a chain of sequential waits — the only true sequencing is hit-stop's own restore timer.**

Play through it. Watch it 20 times. The moment should feel like a punch — not a touch.

---

## Pitfalls

1. **Overdoing every element at once — the "Christmas tree" effect**
   You added shake, particles, hit-stop, screen flash, a sound, a second sound, a tween, and a screen-wide red vignette. The result is visual chaos, and the player can't tell what happened.
   *Fix:* Tune each element in isolation before combining. Start with just the sound. Then add the shake. Then the particles. If at any point it starts feeling "too much," you have gone one step too far. Pull back.

2. **Using wall-clock time for hit-stop restoration**
   You set `Time.timeScale = 0.05` and then call `yield/await` without specifying real-time mode. The yield waits for 80 ms of *game time*, which at 0.05 scale is 1.6 real seconds. The game freezes for nearly two seconds.
   *Fix:* Always use real-time timers (`WaitForSecondsRealtime` in Unity, `create_timer(duration, true)` in Godot) for any timer that must run during a time-scale change.

3. **Hardcoding screen shake as a fixed offset instead of trauma**
   You call `camera.offset = Vector2(8, 0)` on every hit and it feels the same whether the player took 1 damage or lethal damage.
   *Fix:* Use the trauma system. Events add to trauma proportionally to their severity. The camera reads from trauma. This gives you automatic variation — small hits are barely noticeable, large hits are dramatic — with zero extra code per event.

4. **Squash and stretch on the wrong pivot**
   You scale the character but the pivot is at the top-left corner so the character stretches off toward the bottom-right instead of squashing in place.
   *Fix:* In most engines, scale is applied around the node's origin. Make sure the character sprite's origin is at its center (or center-bottom for a character standing on a floor). In Godot, adjust `texture_offset` or the sprite's position within the node. In Unity, the sprite's pivot is set in the sprite import settings.

5. **Particles spawning in HUD space instead of world space**
   You parent the particle emitter to the HUD CanvasLayer and the particles appear at the correct screen position initially, but they don't move with the world and look disconnected.
   *Fix:* Particles for world events belong in the world scene, not the HUD. Place the particle emitter in the game world's node tree. Move it to the world-space hit position. Let the camera handle the rendering.

6. **Health bar using pixel position instead of a ratio**
   You set `health_bar.rect_size.x = current_health` which looks correct at 100 HP but breaks at other max values, and doesn't scale with the bar's intended width.
   *Fix:* Always compute fill as a ratio: `fill_ratio = float(current_health) / max_health`. Then apply it to the bar: `fill_bar.scale.x = fill_ratio` (or `fill_bar.rect_size.x = max_bar_width * fill_ratio`).

7. **No Reduce Shake accessibility option**
   Players with vestibular sensitivity cannot tolerate your beautiful screen shake. You get reviews saying the game is unplayable.
   *Fix:* Add a setting (even just a boolean) that multiplies `MAX_OFFSET` by 0.0. One line of code; huge impact on accessibility. Expose it in your options menu from day one rather than retrofitting it later.

8. **Playing the same sound with the same pitch every time**
   After 10 hits, the sound feels synthetic. Players stop registering it.
   *Fix:* Add pitch randomisation (±5–10%). If you have budget, prepare 2–3 variations of the hit sound and choose one randomly. The perceived variety from just pitch shift alone is significant.

---

## Terms Used

- **Juice / Game feel**: the quality of a game's feedback systems — how satisfying and responsive the world feels to player inputs, independent of the underlying mechanics.
- **Tween**: an interpolation from one value to another over a duration, typically applied to position, scale, color, or opacity.
- **Easing curve**: a mathematical function that reshapes linear interpolation into acceleration or deceleration patterns (ease-in, ease-out, elastic, bounce, etc.).
- **Squash and stretch**: a classical animation principle where an object compresses along the impact axis and extends along the travel axis, implying mass and elasticity.
- **Hit-stop / Freeze frame**: a brief pause or extreme slowdown of the game world at the moment of impact, making hits feel heavier by implying resistance.
- **Trauma**: an intermediate value (0–1) representing accumulated impact; screen shake intensity is derived from trauma (usually squared), and trauma decays over time.
- **Screen shake**: random or noise-based displacement of the camera, used to physically communicate impact or environmental events to the player.
- **Perlin/Simplex noise**: smooth pseudo-random functions whose output varies gradually over time, used for organic shake rather than jittery random values.
- **Particle system**: an engine subsystem that spawns, simulates, and renders many small independent sprites (particles), each with its own lifetime, velocity, color, and scale.
- **Emitter**: the point or area in a particle system from which particles are spawned.
- **Particle burst**: a one-shot emission of many particles simultaneously rather than a continuous stream.
- **Coyote time**: a grace period after walking off a ledge during which a jump input is still accepted, improving the perceived fairness of platforming.
- **Input buffering (jump buffering)**: storing a player's input with a timestamp so that a slightly-early input still triggers its action when the required condition is met shortly after.
- **World-space UI**: UI elements rendered at positions tied to the game world and affected by camera movement (floating health bars, damage numbers).
- **Screen-space UI**: UI elements fixed to the screen viewport, unaffected by camera movement (permanent HUD elements: health bar, score, minimap).
- **HUD (Heads-Up Display)**: the persistent screen-space information layer showing the player their current game state.
- **Anchoring**: attaching a UI element to a specific edge or corner of the screen/parent container using relative coordinates so it repositions correctly at any resolution.
- **Ghost fill**: a second health bar fill layer that lags behind the real fill, giving a visible trail effect that emphasises loss or gain of health.
- **Audio layering**: playing multiple sound clips simultaneously, each occupying different frequency ranges, to construct a richer composite sound effect.
- **Pitch randomisation**: varying the playback rate of a sound slightly each time it plays to prevent repetition fatigue.
- **Vestibular sensitivity**: a condition affecting some players where motion-heavy visuals (including screen shake) cause disorientation or nausea, requiring an accessibility option to reduce or disable shake.

---

## Going Deeper

**Before moving to L09, practice these:**

1. Build the full damage moment from scratch in your engine of choice. Do not skip any of the six elements.
2. Add a **critical hit** variant: same event, but with 50% more particles, 30% more trauma, a longer hit-stop, and a higher-pitched sound. Make it feel meaningfully different from a normal hit.
3. Implement the ghost fill health bar. Set the ghost decay speed very slow (10 units/sec) and very fast (200 units/sec) and feel the difference. Find the sweet spot for your game's pace.
4. Add floating damage numbers. Spawn a `Label` or `RichTextLabel` in world space at the hit position, tween it upward 30–40 px over 0.7 seconds while fading opacity from 1.0 to 0.0, then free it. Numbers under 10: small, white. Numbers over 30: larger, yellow. Critical: large, red with an outline.
5. Implement the `Reduce Shake` accessibility toggle and test your game with it set to zero. Confirm that the damage moment still reads clearly without any shake at all — if it doesn't, your other feedback elements need strengthening.

**Resources to study:**
- Bjoern Ritzl's and Martin Jonasson's GDC talk "Juice it or Lose it" (2012) — still the canonical 15-minute demonstration of juice principles; freely available on YouTube.
- Squirrel Eiserloh's GDC talk "Math for Game Programmers: Juicing Your Cameras With Math" — the trauma-based shake system in full detail.
- The easing functions cheat sheet at easings.net — every common curve with visual previews and the code for each.
- Ryan Juckett's blog on "Critically Damped Spring Smoothing" — for when you want physics-based easing rather than fixed-duration tweens (used in many professional camera and UI systems).

**The bridge to L09:**

You now know how to make individual moments feel alive. The player gets hit and the world responds with every sense available to a screen and speaker. But a game is not a collection of isolated moments — it is a system of systems that has to hold together over twenty, forty, or a hundred hours of play. The next rung asks: how do you *organise* all of this? How do you manage state — the player's health, the enemies' behaviour, the game's flow from menu to gameplay to game-over — without it becoming a tangled web of `if` statements? L09 is about architecture: scenes, state machines, game loops, and the discipline of structuring a 2D game so that adding the *next* feature doesn't break the five you already built. The juice you added this lesson is the frosting. L09 is the cake.
