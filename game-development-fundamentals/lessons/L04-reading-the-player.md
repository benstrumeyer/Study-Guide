# L04 — Reading the Player: Input as State, Not Just Events

> **Input is not a button click — it's a continuous conversation between the player's hands and your game loop.** Understanding that conversation at the frame level is what separates games that feel crisp from games that feel mushy.

**Tier:** Novice  ·  **Lesson handle:** Distinguish 'key is held down' from 'key was just pressed this frame' and show, in pseudocode, how to make a character jump only on the press — not on every frame the key is held.

---

## Intuition

Think about a light switch versus a doorbell.

A doorbell is an **event**. You press it once, the bell rings once. You do not keep ringing as long as your finger stays on the button. The bell only cares about the *moment of contact*.

A light switch is **state**. You flip it up and the room stays lit the whole time the switch is in that position. The light does not care about the moment you flipped it — it cares about the *current position* of the switch.

Your keyboard and gamepad are, at the hardware level, closer to light switches than doorbells. A key is either physically down or it is not. That binary state is sampled over and over again by your operating system and, through it, your game engine. Every frame your game loop runs, it can ask: "Is this key currently down?"

Here is where beginners get into trouble. If you check "is the jump key currently down?" and then make the character jump when the answer is yes, your character will try to jump *every single frame* the key is held. At sixty frames per second, that is sixty jump attempts per second. The result is usually a character that either bobs uselessly in place, or rockets into the sky and keeps going, or behaves in some other completely unintended way.

What you actually want is to detect the *leading edge* of the key press — the single frame when the key transitions from up to down. That is the doorbell moment hidden inside the light-switch hardware. Your job as a programmer is to manufacture that doorbell out of light-switch readings.

This lesson teaches you how to do exactly that, and builds a vocabulary around it that will serve you for the rest of your game-development life.

---

## What's Actually Happening

### How Input Reaches Your Code

Before we can talk about key states intelligently, we need a quick picture of the pipeline between the player's thumb and your `update()` function.

When a player presses a key, the keyboard hardware sends a signal to the operating system. The OS converts that signal into a **key event** — typically a "key down" event with a code identifying which key was pressed — and places it in an event queue. Later, when the key is released, a corresponding "key up" event is queued.

Your application processes this queue. In a typical game loop the processing happens once per frame, usually at the very start of the frame before any game logic runs. The engine reads all pending OS events, updates its internal input state tables, and then makes that state available to your game code through whatever input API the engine exposes.

Two fundamentally different styles of input API have emerged over the decades.

**Event-driven input** gives you callbacks or listeners that fire when something changes. You register a function to handle "key pressed" and your function is called automatically when a press happens. You register a function for "key released" and it fires on release. The appeal is that you never miss a fast tap — even if it happened between two frames, the event was queued and will be delivered. The downside is that it can be awkward to query the *current* state of a key in the middle of a complex game logic calculation.

**Polled input** gives you a snapshot of all device state right now. You ask "is the jump key down?" at any point in your code and get an immediate yes or no. This is extremely convenient for things like character movement, where you want to check state every frame anyway. The classic downside is that a very short tap — shorter than one frame — can theoretically be missed entirely, because by the time you poll the key it is already back up.

In practice, most modern game engines give you *both*: they consume OS events at the start of each frame to update a polled state table, and they also let you query derived state like "was this key just pressed this frame?" This hybrid approach is the sweet spot, and it is what we will focus on.

### The Three Key States You Need

No matter which engine or language you use, you will find yourself needing three distinct states for any given key or button:

**Just Pressed** (also called "pressed this frame" or "down this frame"): The key transitioned from *up* to *down* during the current frame. This is true for exactly one frame — the frame the transition happened.

**Held** (also called "is down" or "is pressed"): The key is currently in the down position. This is true for the entire duration the key is held, including the first frame. So "just pressed" is a subset of "held" — if just pressed is true, held is also true, but not vice versa.

**Just Released** (also called "released this frame" or "up this frame"): The key transitioned from *down* to *up* during the current frame. Again, true for exactly one frame.

If you only had "held," you could derive the other two yourself with a tiny bit of bookkeeping. In fact, that is exactly what happens under the hood in most engines.

### Deriving Edge States from Raw State

Here is the canonical algorithm, expressed as simple pseudocode:

```
-- At the top of your input module, track state from the previous frame:
previous_key_state = {}   -- map from key_code -> bool (was it down last frame?)

-- At the start of each frame, before game logic runs:
function update_input():
    current_key_state = poll_hardware()   -- get the raw "is down" snapshot right now

    for each key in all_keys:
        was_down_last_frame = previous_key_state[key]  -- default false if missing
        is_down_now         = current_key_state[key]

        just_pressed[key]  = (not was_down_last_frame) and is_down_now
        held[key]          = is_down_now
        just_released[key] = was_down_last_frame and (not is_down_now)

    previous_key_state = current_key_state   -- save for next frame
```

This is it. This is the whole secret. By comparing this frame's raw state to last frame's raw state, you can synthesize edge-triggered signals out of level-triggered hardware.

The terms "edge-triggered" and "level-triggered" come from digital electronics and signal processing. A **level-triggered** signal is active whenever the signal is at a certain level (like "key is down"). An **edge-triggered** signal fires only on the *transition* between levels (like "key went from up to down"). Your hardware gives you level. Your code synthesizes edge. That edge is what makes responsive, single-shot game actions possible.

### Polling vs. Event-Driven: When Each Shines

You now understand both styles. When do you reach for which?

**Use polled state (held) for:**
- Continuous actions: walking left, accelerating, aiming, scrolling.
- Anything where the player's intent is proportional to how long they hold.
- Reading analog axes on a gamepad (which are inherently level-based).

**Use edge state (just pressed / just released) for:**
- Discrete actions: jumping, firing a single shot, opening a door, selecting a menu item.
- Anything where one press should cause exactly one effect, regardless of how long the key is held.
- Detecting the *release* of a key as a meaningful game event (think: hold to charge, release to fire).

**Use event-driven (callbacks/listeners) for:**
- Text input — you need every key event in order, including repeats.
- Situations where you need to process input that could theoretically happen between frames (though this is rare in practice for most games).
- Platform integrations: on-screen keyboards, accessibility services, and OS-level hotkeys are usually delivered as events.

In a platformer you will typically use *both* styles simultaneously: `held["left"]` drives horizontal movement every frame, while `just_pressed["jump"]` triggers the jump physics exactly once per press.

### Mapping Keys to Actions

Hardcoding `if just_pressed["space"]` throughout your codebase is a rookie mistake that will haunt you when players ask for remappable controls. The standard fix is an **action map** (called "input actions" in Godot, "input bindings" in Unity's new Input System, "action mappings" in Unreal).

The idea: instead of asking "is space down?", you ask "is the 'jump' action active?" The engine (or your own code) handles the translation from physical key to logical action. This means:

- Remapping requires changing one table, not a hundred `if` statements.
- Supporting multiple input devices (keyboard, gamepad) is trivial — both can map to "jump."
- Designing for accessibility (swapping WASD for arrow keys) becomes a config change, not a code change.

A minimal action map in pseudocode:

```
action_map = {
    "jump":       [KEY_SPACE, GAMEPAD_A],
    "move_left":  [KEY_A, KEY_LEFT, GAMEPAD_LEFTSTICK_LEFT],
    "move_right": [KEY_D, KEY_RIGHT, GAMEPAD_LEFTSTICK_RIGHT],
    "fire":       [KEY_F, MOUSE_LEFT, GAMEPAD_RIGHT_TRIGGER],
}

function action_just_pressed(action_name):
    for each binding in action_map[action_name]:
        if just_pressed[binding]:
            return true
    return false

function action_held(action_name):
    for each binding in action_map[action_name]:
        if held[binding]:
            return true
    return false
```

Your game logic then reads:

```
if action_just_pressed("jump"):
    character.start_jump()

if action_held("move_right"):
    character.velocity.x = WALK_SPEED
```

Clean, readable, remappable. This is the pattern you will see in virtually every professional game codebase.

### A Word on Input Buffering

There is one more concept worth introducing at this rung, even though you will not need to implement it in detail until later: **input buffering**.

Input buffering means storing a player's input for a brief window of time and acting on it as soon as the game is ready, even if the game was not ready at the exact moment of the press.

Here is the problem it solves: In a platformer, a player sees they are about to land and presses jump a split-second before their character's feet touch the ground. Without buffering, the "just pressed" signal fires while the character is still airborne and unable to jump, so the signal is lost. By the time the character lands, no press is being registered, so the jump never happens. This feels terrible. Players will say the controls are "laggy" or "unresponsive" even though your polling and edge detection are working perfectly.

The fix is to remember the press for a short window — typically 100 to 200 milliseconds — and honor it as soon as the jump action becomes valid:

```
JUMP_BUFFER_WINDOW = 0.15   -- seconds

jump_buffer_timer = 0.0

function update(dt):
    if action_just_pressed("jump"):
        jump_buffer_timer = JUMP_BUFFER_WINDOW

    if jump_buffer_timer > 0:
        jump_buffer_timer -= dt
        if character.is_on_ground():
            character.start_jump()
            jump_buffer_timer = 0.0
```

We are not implementing this fully right now — that is for a later rung — but planting the concept here is important because it explains *why* edge detection alone is sometimes not enough. Crisp controls require both correct edge detection and a thoughtful buffering strategy.

---

## The Workflow (copy this)

This is your repeatable process for wiring up any new input-driven action in a game.

**1. Identify the action type.**
Ask: is this a continuous action (held for duration) or a discrete action (one effect per press)? Jump, fire, interact — discrete. Move, aim, accelerate — continuous.

**2. Give the action a name.**
Add it to your action map with the default physical bindings. Don't hardcode the key in game logic.

**3. Choose the right query.**
For discrete actions: `action_just_pressed("action_name")`.
For continuous actions: `action_held("action_name")`.
For release events: `action_just_released("action_name")`.

**4. Place the check in update().**
Input checks belong in your update/tick function, *after* input state has been refreshed for the current frame and *before* physics or rendering.

**5. Drive exactly one effect per check.**
A `just_pressed` check should trigger exactly one effect. If you call `character.start_jump()` inside the block, that function fires once per press, full stop.

**6. Test by holding the key.**
After implementing a discrete action, hold the key down for a full second. If the action fires continuously, your edge detection is broken. It must fire exactly once and then stop until you release and press again.

**7. Test at low frame rates.**
Artificially cap your frame rate or add a sleep in your loop, then press the key very briefly. If fast taps disappear, you may need input buffering (see Rung 7). But first, verify your `just_pressed` detection is working at all.

---

## Produce the Artifact

Your lesson handle is: *Distinguish 'key is held down' from 'key was just pressed this frame' and show, in pseudocode, how to make a character jump only on the press — not on every frame the key is held.*

Here is how to produce it cleanly. Work through this yourself — write it out, do not just read it.

### Step 1: State the distinction in one sentence each.

Write these down:

- **Key is held down**: The key is currently in the physically-depressed position. This condition is true for every frame the player keeps the key pressed — possibly hundreds of frames.
- **Key was just pressed this frame**: The key transitioned from up to down during this specific frame. This condition is true for exactly one frame per press, regardless of how long the player holds the key.

### Step 2: Write the broken version first.

This is the version that breaks. Write it, understand why it is wrong:

```
-- BROKEN: fires every frame the key is held
function update():
    if held["space"]:
        character.jump()    -- called 60 times per second while space is held!
```

Why is this broken? Because `held["space"]` is true for every frame the spacebar is physically down. If your `jump()` function applies an upward velocity impulse, the character gets that impulse sixty times a second and flies off the screen. Even if your jump function is smarter and checks whether the character is grounded, you are wasting time calling it every frame and you will get strange behavior when it *does* decide to accept the jump.

### Step 3: Write the fixed version.

```
-- Input state (updated at the start of every frame)
previous_space = false
current_space  = false
just_pressed_space  = false
just_released_space = false

-- Run this ONCE at the start of every frame, before game logic:
function refresh_input():
    previous_space      = current_space
    current_space       = poll_key("space")
    just_pressed_space  = (not previous_space) and current_space
    just_released_space = previous_space and (not current_space)

-- Game logic runs AFTER refresh_input():
function update():
    refresh_input()

    -- FIXED: fires exactly once per press
    if just_pressed_space:
        character.jump()

    -- Continuous movement is still fine with held:
    if held["right_arrow"]:
        character.move_right()
```

Now `character.jump()` is called exactly once — the frame the player presses space. Even if the player holds space for five seconds (300 frames at 60fps), `just_pressed_space` is only true on frame one of that hold. The jump happens once.

### Step 4: Explain the mechanism.

Be ready to explain why this works: `just_pressed_space` is computed by comparing this frame's raw state to last frame's raw state. It is only true when last frame was `false` AND this frame is `true` — that is, precisely the frame of the downward transition. Every subsequent frame the key remains held, `previous_space` is also `true`, so the `(not previous_space)` term is `false`, and `just_pressed_space` stays `false`.

This is the complete artifact. If you can write that pseudocode from memory and explain the mechanism in plain English, you own Rung 4.

---

## Pitfalls

**1. Checking `just_pressed` before the input state is refreshed.**
If you call `refresh_input()` halfway through your game logic, or forget to call it at all, `just_pressed` will be stale. You may see inputs that trigger twice, or inputs that never trigger.

*Fix:* Always refresh input state at the very top of your frame — before any game logic, every frame, no exceptions. Treat it like the heartbeat of the frame.

**2. Using `held` for discrete actions.**
This is the central mistake this lesson exists to prevent. Using `held["jump"]` makes your character attempt to jump every single frame the key is held.

*Fix:* Ask yourself: "Should this action happen once per press, or continuously?" If once per press, use `just_pressed`. If continuously, use `held`.

**3. Reading input state outside of `update()`.**
Some engines let you query input state anywhere, even in `draw()` or in physics callbacks. Resist this. Input state should be read in one place — your main `update()` — and the results should be acted on or stored there.

*Fix:* Read input in `update()`. If another system (say, a physics callback) needs to know whether jump was pressed, pass that information as a parameter or store it in a well-named variable that your game state structure owns.

**4. Forgetting that `just_pressed` and `just_released` are always false on the same frame.**
They represent opposite transitions. A key cannot go from up to down AND from down to up in the same frame (assuming you poll once per frame). Checking both on the same frame is always wasted work.

*Fix:* Use `just_pressed` for action start, `just_released` for action end. They are complementary, not simultaneous.

**5. Not testing with held keys.**
Developers often test by tapping keys quickly during development. The bug where a discrete action fires every frame is not immediately obvious when you are tapping.

*Fix:* After implementing any discrete action, hold the key down for three seconds and watch the result. If anything fires more than once, your edge detection is wrong.

**6. Hardcoding physical key names throughout game logic.**
Writing `if just_pressed["KEY_SPACE"]` in fifty different places means rebinding jump requires finding and changing all fifty.

*Fix:* Use an action map from day one. Even a simple dictionary mapping action names to key codes is infinitely better than scattered literal key names.

**7. Assuming `just_pressed` will catch very fast taps.**
If a player taps a key faster than one frame (under ~16ms at 60fps), and you only poll once per frame, you might poll while the key is already back up. The tap registers as neither pressed nor released — it disappears.

*Fix:* For now, be aware of the limitation. Fast-tap scenarios are rare in most games. When they matter (fighting games, rhythm games), the solution is input buffering, covered at a later rung.

---

## Terms Used

- **Input device**: Any hardware the player uses to communicate intent to the game — keyboard, mouse, gamepad, touchscreen, or motion controller.

- **Polling**: Actively checking the current state of a device at a point in time, rather than waiting for the device to notify you. Your code asks "what is the state right now?"

- **Event-driven input**: A model where the OS or engine notifies your code when input changes occur, via callbacks or an event queue. Your code reacts rather than polls.

- **Key state**: The current physical condition of a key or button — either down (pressed) or up (released).

- **Just Pressed** (edge, pressed this frame): A derived boolean that is `true` only on the single frame when a key transitions from up to down.

- **Held** (is down, level state): A boolean that is `true` for every frame a key is in the physically-down position.

- **Just Released** (released this frame): A derived boolean that is `true` only on the single frame when a key transitions from down to up.

- **Level-triggered**: A signal or condition that is active based on the current *level* (state) of the input — like "key is down."

- **Edge-triggered**: A signal or condition that fires only on a *transition* between levels — like "key just went down." Edges are derived by comparing consecutive level readings.

- **Frame**: A single cycle of the game loop — one update plus one render. At 60fps, a frame lasts approximately 16.6 milliseconds.

- **Action map** (input bindings, action mapping): A data structure that translates physical device inputs (keys, buttons) into named logical actions ("jump", "fire"). Enables remapping without code changes.

- **Input buffering**: Storing a player's input for a short time window so it can be honored slightly after it is received, improving perceived responsiveness on actions that have prerequisites (like landing before a jump).

- **Raw state**: The direct, unprocessed polling result from hardware — simply "is this key physically down right now?"

- **Derived state**: Computed boolean values (`just_pressed`, `just_released`) calculated by comparing raw state across consecutive frames.

- **Input queue**: An OS-level buffer holding key-down and key-up events waiting to be read by the application.

---

## Going Deeper

Before moving to Rung 5, practice these:

**Exercise 1: Implement edge detection from scratch.**
Without using any engine convenience functions for `just_pressed`, write a small input module that stores last-frame state and computes `just_pressed`, `held`, and `just_released` for at least four keys. Test it with a simple print statement: print "JUMP" once when space is pressed, print "LANDED" once when it is released, and print "MOVING" every frame the right arrow is held.

**Exercise 2: Build a minimal action map.**
Extend your input module to support an action map with three actions: jump, move_left, move_right. Bind jump to both Space and an imaginary "gamepad_A." Verify that your game logic only asks `action_just_pressed("jump")` and never mentions "space" directly.

**Exercise 3: Distinguish the two bugs.**
Write two versions of a "shoot" mechanic. In version one, use `held` — watch the bullets stream out. In version two, use `just_pressed` — watch exactly one bullet fire per press. Stare at the difference. You want to see that difference viscerally before it is burned into memory.

**Exercise 4: Experiment with release events.**
Make a simple "charge shot" mechanic: when you hold the fire key, increment a `charge` variable each frame. When you release the fire key, fire a shot whose power equals `charge`. This forces you to use both `held` (for charging) and `just_released` (for firing). You will need both in most real games.

**Read or explore:**
- Your engine's official documentation on input handling. Every major engine (Unity, Godot, Unreal, pygame, Love2D) has a page explaining its input model. Read how *your* engine implements `just_pressed` — the names vary but the concept is identical everywhere.
- If you want to go deeper on the electronics intuition: look up "debouncing" in electronics tutorials. Real hardware keys bounce electrically when pressed; game engines and OS drivers handle this invisibly, but understanding it deepens your respect for the pipeline.

**Before you move on, you should be able to:**
- Explain in one breath why `held` causes continuous triggering and `just_pressed` does not.
- Write the four lines of pseudocode that derive `just_pressed` from two frames of raw state.
- Describe what an action map is and why it matters.
- Name a situation where you would use `held` and a situation where you would use `just_pressed`.

---

Rung 5 is where things start to move — literally. Once your character responds correctly to player input, you immediately encounter a new problem: your game runs at different speeds on different machines. A character that moves ten pixels per frame on your laptop moves five pixels per frame on a slow machine and twenty on a fast one. The fix is **delta time** — scaling all time-dependent quantities by how long the last frame actually took. It is the bridge from "input that fires correctly" to "movement that feels the same everywhere," and it is what Rung 5 is built around.
