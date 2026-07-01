# L02 — Your First Game Loop: Input, Update, Render

> **The frame is the atom of game time**: everything your game does — every button press registered, every character moved, every pixel painted — happens inside a repeating three-step cycle that you are about to write by hand.

**Tier:** Beginner  ·  **Lesson handle:** Write pseudocode for a minimal game loop that reads input, updates a moving object's position, then draws it once per frame, and explain why the order matters.

---

## Intuition

Imagine you are a short-order cook at a very busy diner. Every few seconds a ticket comes in. You do three things in strict order: (1) read the ticket, (2) cook the food, (3) plate and send it out. You never plate before you cook. You never cook before you read the ticket. And you never stop to do anything else between those three steps — no chatting with the waitstaff, no checking your phone — because the next ticket is already waiting.

Your game loop is that cook. The "ticket" is whatever the player did since the last frame (pressed left, released jump, moved the mouse). Cooking is updating all the game objects in response to that input. Plating is drawing the resulting state to the screen. Then you loop back and do it all again — sixty times a second if you can manage it, thirty if you cannot, and at least once a second if the game is truly struggling.

The order is not arbitrary. It flows from a simple truth: you can only draw what you know, and you can only know what you have already calculated, and you can only calculate based on what the player just told you. Flip any two steps and you get a game that reacts to ghost input, draws things before they move, or shows the previous frame's position while reporting the new one. Players feel this immediately, even if they cannot name it. It shows up as lag, jitter, or the eerie sense that the character is one step behind their brain.

One more piece of the analogy: the cook does not wait for a slow customer before starting the next ticket. If a frame takes too long, the game does not pause — it just gets behind. Understanding that pressure is what this lesson is about.

---

## What's Actually Happening

### The Loop Itself

In L01 you saw that a game is, at its heart, a loop. Here is the skeleton in pseudocode:

```
running = true

while running:
    process_input()
    update()
    render()
```

That is the whole thing. Three function calls inside a `while` condition. The condition `running` starts as `true` and becomes `false` the moment the game should quit — the player closes the window, presses Escape, or the game reaches its end state. Once `running` is `false`, the `while` block exits, the program falls through to any cleanup code, and the process ends.

Everything else you will ever learn about game architecture — entity-component systems, physics engines, scripting VMs, render pipelines — is detail layered on top of this skeleton. Never lose sight of it.

### Phase 1: Process Input

The operating system collects raw hardware events in a queue: key-down, key-up, mouse-moved, controller-button-pressed, window-resized. Your game does not receive these events the instant they happen — it receives them when it asks. `process_input()` drains that queue.

This distinction matters. If you skip `process_input()` for even one frame, those events back up and you process them late next frame, doubling apparent lag. If you call it twice in one frame, you might consume events that were meant for the next frame. Once per loop, at the start: that is the rule.

During this phase you typically:
- Ask the OS or your framework for all events that arrived since the last call.
- Translate hardware codes into game-meaningful signals ("the left arrow is held down", "the jump button was just pressed this frame, not last frame").
- Store those signals somewhere your update phase can read them — often a simple struct or dictionary called `input_state`.

You do not move the player here. You do not calculate physics here. You just listen and record.

**Blocking vs. non-blocking input**

There are two fundamentally different ways to read input, and confusing them is the source of many beginner bugs.

*Blocking* input (also called *synchronous* input) means your program halts and waits until the user does something. Think of `input()` in Python or `scanf()` in C. While your program is waiting, nothing else runs — the screen does not update, physics does not tick, music does not play. This is completely fine for a text adventure or a form, but catastrophic for a real-time game. Sixty times a second, your game cannot afford to stop and wait.

*Non-blocking* input means you ask "did anything happen since I last checked?" and get an immediate answer either way. If nothing happened, you get back an empty list and move on. If several things happened, you process them all and move on. The loop never stalls.

Every game framework you will use — Pygame, SDL, SFML, Unity, Godot, Unreal — uses non-blocking input by default in its main loop. When you call `pygame.event.get()` or `Input.GetKeyDown()`, you are asking a queue "what have you got for me?" and getting an instant answer. This is the model to internalize.

### Phase 2: Update

`update()` is where the game world advances by one frame. This is the most computationally expensive phase and the one that grows most as your game gets more complex.

In the simplest possible game — a dot that moves when you hold an arrow key — update does this:

```
function update():
    if input_state.left_held:
        player.x = player.x - player.speed
    if input_state.right_held:
        player.x = player.x + player.speed
    if input_state.up_held:
        player.y = player.y - player.speed
    if input_state.down_held:
        player.y = player.y + player.speed
```

As games grow, update handles:
- Moving all entities according to their velocities
- Running physics (gravity, collision detection, collision resolution)
- Advancing animations by one frame
- Running AI behaviour trees
- Ticking timers and cooldowns
- Checking win/lose conditions
- Spawning and destroying objects

All of that happens before a single pixel is drawn. The render phase will draw the world as it stands at the end of update — a fully consistent snapshot. If you let rendering and updating interleave, you get "tearing" where half the screen shows the old state and half shows the new.

### Phase 3: Render

`render()` (sometimes called `draw()`) reads the current state of every visible object and paints it to the screen. It never modifies game state. It is a pure read operation on the world that update just finished writing.

The simplest render looks like this:

```
function render():
    clear_screen(background_color)
    draw_sprite(player.image, player.x, player.y)
```

The `clear_screen` call is mandatory and often forgotten by beginners. Without it, you are drawing the new frame on top of the old one. If the player moved, you will see a trail of every previous position — a smear across the screen. Clear first, draw everything fresh, then present.

At the hardware level, most frameworks use *double buffering*: you draw into a back buffer that is invisible to the player, then swap it to the front all at once. This prevents the player from seeing a half-drawn frame. The `flip()` or `present()` call at the end of render triggers that swap. Do not forget it or your game will appear to freeze.

### The Order of Operations Within a Frame

Let us make the order explicit one more time, because it is genuinely important:

```
1. process_input   — what did the player do?
2. update          — what does the world look like now?
3. render          — show the world as it is now
```

**Why input before update?** Because update needs to know what the player did this frame in order to move the player this frame. If you updated first, you would be responding to last frame's input — a one-frame lag that players in fast-twitch games will notice.

**Why update before render?** Because render should draw the world in its current correct state. If you rendered first, you would be drawing last frame's positions, then updating to new positions that only appear next frame. Every object on screen would be one frame behind its logical position.

**Why render last?** Render is a read-only snapshot operation. Its job is to faithfully report what update produced. Putting it last guarantees the snapshot is complete.

Swap any two and something breaks:

- **Render → Input → Update**: You draw before you update. Everything is one frame behind.
- **Update → Input → Render**: You update before you have this frame's input. You are responding to stale data.
- **Input → Render → Update**: You draw before you update, same problem as above.
- **Update → Render → Input**: You process input after drawing — it's fresh for the next update but you drew without it.

Only one order is correct. Process input, update the world, render the result.

### Exiting the Loop

The `running` flag gives you a clean exit mechanism. Set it to `false` from anywhere — from your input handler when the player presses Escape, from your update logic when health reaches zero, from your window event handler when the OS sends a close signal — and the loop exits naturally on the next iteration.

```
function process_input():
    for each event in event_queue:
        if event.type == QUIT:
            running = false
        if event.key == KEY_ESCAPE:
            running = false
```

This is cleaner than calling `exit()` or `abort()` mid-loop, which can leave resources (open files, network sockets, audio streams) in a dirty state. Let the loop finish its current iteration, then clean up after the `while` block.

---

## The Workflow (copy this)

Here is a concrete procedure for writing your first working game loop from scratch. Do this in whatever language you are learning.

1. **Set up a window.** Use your framework's initialization function. Get a surface or canvas to draw on. Store a reference to it.

2. **Declare your game objects.** For now, just a player: `player_x`, `player_y`, `player_speed`. Pick a starting position near the center of the screen.

3. **Declare an input state struct or variables.** At minimum: `left_held`, `right_held`, `up_held`, `down_held`, all starting `false`.

4. **Write `process_input()`.** Loop over the event queue. If a key-down event fires for the left arrow, set `left_held = true`. If a key-up event fires, set `left_held = false`. Handle the quit/escape event by setting `running = false`.

5. **Write `update()`.** Check each input flag and adjust `player_x` / `player_y` accordingly.

6. **Write `render()`.** Clear the screen to a background color. Draw a rectangle or sprite at `(player_x, player_y)`. Call your framework's flip/present function.

7. **Write the main loop.** `while running: process_input(); update(); render()`.

8. **Run it.** The dot should appear and respond to arrow keys. Press Escape; the window should close.

9. **Break things deliberately.** Comment out `clear_screen`. Move the player around — observe the smear. Uncomment it. Swap `update` and `render` — does the dot feel off? Restore. These experiments will anchor the theory in your hands.

---

## Produce the Artifact

Your lesson handle is: **Write pseudocode for a minimal game loop that reads input, updates a moving object's position, then draws it once per frame, and explain why the order matters.**

Here is how to do it step by step.

**Step 1: Set up your state.**

Think about what data you need. A game loop needs to know: is it still running? Where is the player? What is the player doing?

```
running    = true
player_x   = 400      // starting X position in pixels
player_y   = 300      // starting Y position in pixels
speed      = 3        // pixels per frame

input = {
    left:  false,
    right: false,
    up:    false,
    down:  false
}
```

**Step 2: Write the three phases as named blocks.**

```
FUNCTION process_input():
    FOR EACH event IN event_queue:
        IF event is QUIT or event is ESCAPE:
            running = false

        IF event is KEY_DOWN(LEFT):   input.left  = true
        IF event is KEY_UP(LEFT):     input.left  = false
        IF event is KEY_DOWN(RIGHT):  input.right = true
        IF event is KEY_UP(RIGHT):    input.right = false
        IF event is KEY_DOWN(UP):     input.up    = true
        IF event is KEY_UP(UP):       input.up    = false
        IF event is KEY_DOWN(DOWN):   input.down  = true
        IF event is KEY_UP(DOWN):     input.down  = false


FUNCTION update():
    IF input.left:   player_x = player_x - speed
    IF input.right:  player_x = player_x + speed
    IF input.up:     player_y = player_y - speed
    IF input.down:   player_y = player_y + speed


FUNCTION render():
    clear_screen(color = BLACK)
    draw_rectangle(x = player_x, y = player_y, width = 32, height = 32, color = WHITE)
    present()   // swap back buffer to screen
```

**Step 3: Write the main loop.**

```
WHILE running:
    process_input()
    update()
    render()

// loop exited — clean up, close window
cleanup()
```

**Step 4: Write your explanation of why the order matters.**

In your own words (not copied from this lesson), answer the following:

- If `render` ran before `update`, what would the player see?
- If `update` ran before `process_input`, whose input would it be responding to?
- Why does `render` never write to `player_x` or `player_y`?

A passing answer hits all three. A strong answer also notes that the three-phase order creates a clean, predictable guarantee: by the time any pixel reaches the screen, the game world is in a fully consistent state for that frame.

---

## Pitfalls

**1. Forgetting to clear the screen before drawing.**
The back buffer is not automatically blank at the start of each frame. Whatever you drew last frame is still there. If you draw your player at a new position without clearing, both the old and new positions appear, leaving a trail.
*Fix:* Always call your clear or fill function as the very first line of `render()`.

**2. Mixing update logic into the render phase.**
It feels natural, while drawing, to also think "and while I'm at it, move this thing." Resist it. Render must be read-only. If update and render are tangled, you cannot easily add a pause screen, a replay system, or server-authoritative multiplayer — all of which need to separate "what is the state" from "draw the state."
*Fix:* Make render take no arguments beyond access to the world state, and make it return nothing. If you find yourself writing `player_x = player_x + 1` inside render, move that line to update.

**3. Using blocking input (like `input()` or `readline`) inside the game loop.**
This freezes the game until the player types something. The screen stops updating. Audio stutters. Everything waits.
*Fix:* Use your framework's event queue, which is always non-blocking. If you need text input from the player (e.g., entering a name), handle it with a dedicated text-input state that still runs inside the loop, buffering characters from key events.

**4. Checking key state instead of key events for one-shot actions.**
"Is this key currently held?" and "was this key pressed exactly this frame?" are different questions. If you check "is jump held?" you trigger jump every frame the key is down, which usually means the player launches into the air continuously instead of getting a single jump.
*Fix:* Distinguish between *pressed this frame* (a state transition: was up last frame, is down this frame) and *held* (currently down). Most frameworks expose both. Use pressed-this-frame for one-shot actions (jump, fire, open menu) and held for continuous movement.

**5. Forgetting the `present()` / `flip()` call at the end of render.**
You draw everything into the back buffer but never swap it to the front. The screen shows whatever it showed last — which might be a blank window or the first frame forever.
*Fix:* The last line of `render()` is always the swap/present call. No exceptions.

**6. Putting the quit-check in update instead of process_input.**
If the player closes the window and you only check for it in update, you may have already tried to render to a destroyed window surface, causing a crash.
*Fix:* Handle the QUIT event in `process_input()` immediately. Set `running = false` there. Update and render will not run again after the current iteration ends.

**7. Assuming the loop runs at a fixed speed without enforcing it.**
On a fast machine your loop might run 2000 times per second. On a slow machine, 20. If movement is `player_x += speed` and speed is 3 pixels per iteration, the player moves 6000 pixels/second on the fast machine and 60 pixels/second on the slow one.
*Fix:* This is the subject of later rungs (delta time and fixed timesteps), but be aware of the problem now. A bare loop with no timing is non-deterministic across hardware. For your first experiments it is fine. For any released game it is not.

---

## Terms Used

- **Game loop**: The central repeating structure of a real-time game. Each iteration is one frame. The loop runs until the game exits.

- **Frame**: One complete execution of the game loop — one round of input, update, and render. At 60 frames per second (fps) each frame has about 16.7 milliseconds to complete.

- **Process input (phase 1)**: The stage of each frame where hardware events are read from the OS event queue and translated into game-meaningful signals.

- **Update (phase 2)**: The stage of each frame where game state advances — positions change, physics tick, AI decides, timers count down.

- **Render (phase 3)**: The stage of each frame where the current game state is drawn to the screen. Read-only with respect to game state.

- **Event queue**: A buffer maintained by the OS (and surfaced by your framework) that collects hardware input events between your calls to process them.

- **Blocking input**: A read that halts the program until the user provides input. Incompatible with a real-time game loop.

- **Non-blocking input**: A read that returns immediately with whatever events have accumulated. The model used in all real-time game frameworks.

- **`running` flag**: A boolean that controls the game loop's `while` condition. Set to `false` to exit the loop cleanly.

- **Clear screen**: Filling the back buffer with a solid color before drawing the new frame, so no previous frame's content bleeds through.

- **Double buffering**: A technique where one buffer is displayed while another is drawn into. When drawing is complete, they swap. Prevents partial frames from being visible.

- **Back buffer**: The invisible drawing surface in a double-buffered setup. Your code draws here; `present()` makes it visible.

- **Present / flip**: The call that swaps back and front buffers, making the newly drawn frame visible on screen.

- **Input state**: A data structure that records the current signals derived from raw events — which keys are held, which were just pressed, where the mouse is.

- **Key pressed this frame**: A transient signal: true only on the frame when a key transitions from up to down. Distinct from "key held."

- **Key held**: A continuous signal: true on every frame the key is down, regardless of how long it has been held.

- **Delta time (dt)**: The duration of the previous frame in seconds. Not covered in depth here, but the variable that makes movement frame-rate-independent. See rung 4.

---

## Going Deeper

**Before moving to the next rung, practice these:**

1. Implement the pseudocode in this lesson in a real language. Pygame (Python), SFML (C++ or C#), or Raylib (C, C++, and many bindings) are excellent choices. Get a rectangle moving with arrow keys.

2. Add a second object — a stationary target — and draw it in a different color. Observe that render draws both on every frame with no extra loop needed.

3. Try deliberately breaking the order as described in the experiments under The Workflow. See the smear, feel the lag. Restore the correct order and notice how the game snaps back.

4. Add a simple `fps` counter: count how many frames pass per second and print it to the console or window title. Notice how the number varies based on what your machine is doing. This is your first encounter with the timing problem.

5. Read the event-handling section of your chosen framework's documentation. Understand the difference between querying "is this key down right now?" and "did this key go down this frame?" — both are useful, and knowing which to use when is a core skill.

**A note on what you just built.** The loop you wrote in this lesson is not a toy. Strip away the graphics, the audio, the physics, and the scripting from any commercial game and this is what remains. The loop in a AAA title is structurally identical to yours: poll the platform layer for input, advance the simulation, render the result. The sophistication is in what `update()` and `render()` contain, not in the loop itself.

**Bridge to the next rung.** Right now your game objects are just loose variables: `player_x`, `player_y`, `player_speed`. That works for one object, but what happens when you have a player, ten enemies, thirty bullets, and a hundred collectibles? You need a way to organize data so that update can find everything it needs to move, and render can find everything it needs to draw, without a list of hard-coded variable names a mile long. Rung 3 — *Where Things Live* — introduces game objects, entities, and the idea of a scene or world container. By the end of it, your loop will not change at all; only what lives inside `update()` and `render()` will become dramatically cleaner.
