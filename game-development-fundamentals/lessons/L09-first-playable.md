# L09 — First Playable: Scope, Game States, and Getting It Into Hands

> **The graveyard of game dev is full of almost-finished games**: shipping a small, complete thing is harder — and more valuable — than building a large, impressive thing you never release.

**Tier:** Expert  ·  **Lesson handle:** Define the smallest complete loop (start -> play -> lose -> restart) for a tiny game, sketch it as a state machine, and name the three features you would cut to ship it this week.

---

## Intuition

Imagine you are building a campfire. You have wood, kindling, and a lighter. The temptation is to pile all the wood on first — big logs, impressive stack — and then try to light it. Every experienced camper knows this fails. You light the kindling first. You get one small, real flame going. Then you feed it.

A first playable is your kindling flame.

It is not a demo. It is not a prototype. It is not a vertical slice with placeholder art. It is the smallest thing that gives someone a complete emotional experience: a beginning, a middle, an end, and a reason to want to try again. One full loop. Burns clean, stays lit.

The wood — your extra levels, your upgrade trees, your online leaderboards, your procedural generation — comes later. If you pile it on before you have flame, it smothers everything.

This lesson is about learning to feel the difference between "the kindling is lit" and "I have a beautiful pile of unlit wood."

---

## What's Actually Happening

### The Completeness Problem

Most developers who never ship a game do not fail because they run out of skill. They fail because they are building in the wrong direction. They add features horizontally — more enemy types, more levels, more mechanics — before they have closed the loop vertically.

A game loop is closed when a player can:

1. Start the game intentionally (not just fall into it)
2. Understand what they are supposed to do
3. Try to do it, succeed or fail
4. See a meaningful response to their outcome
5. Choose to try again

Every one of those five steps must exist before the game is shippable in any meaningful sense. Most developers have steps 2-4 working and are missing 1 and 5. They have gameplay but no game.

### Game States: The Skeleton of Every Game

A game is a collection of modes that the player moves through. These modes are called **game states**, and the machinery that manages them is called a **state machine**. Understanding this architecture is the single most clarifying concept in the practical side of game development.

Every game you have ever played — Tetris, Dark Souls, Minecraft, a simple browser puzzle — has the same basic state skeleton underneath it:

```
Main Menu  →  Playing  →  Paused  →  Playing
                ↓                       ↑
             Game Over  ─────────────→ Playing (restart)
```

```mermaid
stateDiagram-v2
    [*] --> Menu
    Menu --> Playing: press Start
    Playing --> Paused: press Pause
    Paused --> Playing: press Resume
    Playing --> GameOver: lose condition met
    GameOver --> Playing: press Restart
```
*The same four-state skeleton, drawn as a state machine: the game is in exactly one of these states at any moment.*

Let's walk through each state.

**Main Menu (or Title Screen)**

This is where the player arrives before they have committed to anything. Its job is orientation: what is this game, what do I press to start, is there a high score to remind me of my last session? A main menu does not need to be beautiful. It needs to:

- Display the game's name so the player knows what they launched
- Offer a clear way to begin
- Optionally: show a high score, offer settings, display credits

For a first playable, the main menu can literally be a black screen with the text "ASTEROID DODGER — press SPACE to start." That is sufficient. You can polish it later.

**Playing**

This is the active game state — the one that runs your game loop, accepts player input, simulates the world, and draws everything. This is the state you have been living in throughout this course. The nuance at rung 9 is understanding that "playing" is *one state among several*, not "the game."

When you are in the Playing state, you should not be responding to menu input. When you are in the Main Menu state, your simulation should not be running. Keeping states separated like this prevents an enormous class of bugs: input bleeding between states, simulations running when they should not, resources being consumed outside their context.

**Paused**

Paused is Playing, frozen. The world stops. The player still sees it. They can resume or quit. For a first playable, pause is optional — but it is so cheap to add (a single flag check at the top of your update loop) that there is almost no reason to skip it. Players expect it. If your game is ten seconds long, skip it. If a session lasts more than a minute, add it.

**Game Over**

This is the state after the player has lost (or won). Its job is to:

- Communicate the outcome clearly (you won / you died)
- Show relevant stats (your score, your time, how far you got)
- Offer a path back (restart / main menu)

Game Over is where most early developers make the mistake of just going back to the main menu immediately. Resist this. A beat of acknowledgment — even 0.5 seconds of a "GAME OVER" flash — makes the loss feel real, which makes the restart feel meaningful.

### The State Machine

A state machine is a way of thinking about (and implementing) a system that can be in exactly one state at a time, with defined rules for how it moves between states.

The formal vocabulary:

- **States**: the distinct modes (Main Menu, Playing, Paused, Game Over)
- **Transitions**: the events that move you from one state to another (pressing Start, dying, pressing Escape, pressing Restart)
- **Guards**: optional conditions that must be true for a transition to fire (you can only pause if you are playing)

In implementation, the simplest possible state machine is an enum and a switch statement:

```python
# Pseudocode — language-agnostic
class GameState:
    MENU = "menu"
    PLAYING = "playing"
    PAUSED = "paused"
    GAME_OVER = "game_over"

current_state = GameState.MENU

def update(dt):
    if current_state == GameState.MENU:
        update_menu(dt)
    elif current_state == GameState.PLAYING:
        update_gameplay(dt)
    elif current_state == GameState.PAUSED:
        update_pause_screen(dt)
    elif current_state == GameState.GAME_OVER:
        update_game_over(dt)

def draw():
    if current_state == GameState.MENU:
        draw_menu()
    elif current_state == GameState.PLAYING:
        draw_gameplay()
    # etc.
```

This is not fancy. It does not need to be. It is honest about what the game is doing at any moment, and it is easy to add states to. For more complex games you might reach for a stack-based state machine (so that Paused can sit on top of Playing and you can pop back to it), or a dedicated state machine library. But the enum-and-switch approach scales surprisingly far — many shipped games use exactly this.

In engines like **Godot**, a common pattern is to use a separate scene for each state and swap the current scene out. The SceneTree itself becomes your state machine. In **Unity**, you might use a singleton GameManager with a state enum, or use Unity's Animator as a state machine (common but eccentric — the Animator was designed for animations, not game flow). In **Phaser** (JavaScript), a Scene is a first-class concept and the Scene Manager is your state machine. The pattern is universal; the implementation varies by engine.

### Win and Lose Conditions

A win condition is a statement that is either true or false at any moment during play. When it becomes true, the game transitions to a win state. A lose condition is the same thing for losing.

The mistake beginners make is writing these conditions as afterthoughts — checking for them in the wrong place, or making them so complicated they are never actually triggered. Define your conditions before you start building gameplay. Write them as one-liners:

- **Win:** The player reaches the flag at the end of the level.
- **Lose:** The player's health reaches zero, OR the timer reaches zero.
- **Win:** The player's score reaches 100 before the timer expires.
- **Lose:** Three enemies reach the bottom of the screen.

If you cannot write your win/lose conditions as one-liners, your scope is too large. Narrow it until the conditions are simple.

The check itself lives in your update loop, in the Playing state:

```python
def update_gameplay(dt):
    simulate_world(dt)
    handle_input(dt)

    if player.health <= 0 or timer <= 0:
        transition_to(GameState.GAME_OVER)
    
    if player.score >= WIN_SCORE:
        transition_to(GameState.WIN)
```

That is genuinely all it takes. The ceremony around it — particles, sounds, slowmo — is game feel, which we'll discuss next. The logic is three lines.

### Game Feel and Juice

"Game feel" refers to the tactile quality of interacting with a game. "Juice" is slang for the layer of feedback — animations, sounds, particles, screenshake, brief pauses — that makes interactions feel satisfying rather than clinical.

These are not cosmetic. They are communicative. When a player shoots an enemy and the enemy explodes in a shower of particles with a satisfying crunch, the player understands unmistakably that the thing they did worked. The feedback closes the loop between intention and result. Without it, games feel like interacting with a spreadsheet.

For a first playable, you need just enough juice to make the core interactions legible:

**The minimum viable juice list:**

1. **A sound on every significant event.** Shoot: sound. Hit: sound. Die: sound. Jump: sound. These do not need to be good sounds. A square wave beep is infinitely better than silence. Silence makes players feel like their inputs are not registering.

2. **A visual response to taking damage.** Flash the player sprite red for a few frames. Screenshake for 0.1 seconds. Something. "I got hit" must be visually obvious even if you miss the sound.

3. **A score or progress indicator that updates visibly.** The player must be able to see their progress changing in real time. A score counter that ticks up is more satisfying than a score that just appears at game over.

4. **Death that feels like death.** A brief pause or explosion before the game over screen. Not immediate. Even 200 milliseconds of a "BOOM" makes the loss land.

The most influential research paper in this space — though you should approach it as practical wisdom rather than gospel — is "Game Feel" by Steve Swink (also expanded into a book). The core insight is that game feel emerges from the relationship between input, simulation, and feedback. You can add enormous perceived quality to a game purely through the feedback layer, without touching the simulation at all.

For practical juice implementation:

- **Screenshake**: offset the camera by a small random amount for a few frames. Decay the offset over time. Do not shake for more than 0.3 seconds for most events — longer shakes cause nausea.
- **Hit flash**: swap a sprite to a solid-color version for 2-4 frames. Most engines support this via a shader or a color modulate property.
- **Particle bursts**: spawn 5-15 small sprites moving outward from an impact point. Give them a short lifetime (0.3-0.6 seconds) and have them fade. This does not require a particle system — a simple spawner loop works fine.
- **Sound**: use short, punchy sounds. Keep the attack (the beginning of the sound) fast — under 5ms. Sounds with slow attacks feel late, which breaks the sense of immediacy.
- **Brief pause on impact**: freeze the game for 3-8 frames on a significant hit. This is called "hitlag" or "hitpause" and is responsible for much of why fighting games feel so good. It gives the player's brain time to register that something important happened.

None of these require an advanced engine or a lot of code. They are all achievable in a weekend.

### Scope, MVP, and the Art of Cutting

"MVP" stands for Minimum Viable Product. In game development, the MVP is the smallest version of your game that delivers the core experience you promised yourself (and any players) it would deliver. It is not the smallest version that is technically playable. It is the smallest version that is emotionally complete.

The gap between "technically playable" and "emotionally complete" is where most games die.

Here is a reliable test for whether you have an MVP: sit someone down who has never seen your game, say nothing, and watch them play for five minutes. If they:

- Know what to do without being told
- Feel something when they succeed or fail
- Voluntarily try again after dying

...then you have an MVP.

Cutting features to reach MVP is not failure. It is engineering judgment. Every hour you spend on a feature that is not in the core loop is an hour the game might not ship. Some heuristics for what to cut:

**Cut if it does not touch the core loop.** A second enemy type, a shop, a save system, an online leaderboard — none of these are the core loop. Cut them for the first release.

**Cut if it requires another system to exist first.** If implementing Feature B requires you to first build System A, cut Feature B and ask whether System A serves anything that *is* in the core loop.

**Cut if it has been "almost done" for more than a week.** This is a signal that the feature is harder than you thought, or that you are avoiding something. Cut it, make a note, come back after you ship.

**Cut if you are excited about it but cannot articulate why a player needs it.** Developers fall in love with their own features. That love is real but it is not evidence that players want the feature. When in doubt, cut.

A concrete exercise: write down every feature in your current project. For each one, answer: "If I removed this, would the core loop (start, play, lose, restart) still be playable?" If yes, the feature is optional. Mark optional features as "V2." Ship V1.

### Packaging and Exporting a Build

A game is not finished until someone else can run it. Exporting a build is the act of compiling and packaging your game into a form that runs on a target platform without requiring the player to have your development environment installed.

The specifics vary by engine, but the concepts are universal:

**In Godot (4.x):** Project → Export → Add a preset for your target platform (Windows, macOS, Linux, Web/HTML5). You need to download export templates the first time (Godot will prompt you). The Web export produces an HTML file and supporting assets — host these anywhere (itch.io, GitHub Pages, your own server). The desktop export produces a single executable plus a data file (`.pck`). You can zip these together for distribution.

**In Unity:** File → Build Settings → select platform → Build. Unity's build pipeline handles the rest for standalone desktop targets. WebGL builds produce a folder with an `index.html` — upload this folder to a host. Note: Unity's WebGL builds tend to be large (often 30-100 MB+) due to the runtime; optimize with compression settings if file size matters.

**In Phaser (JavaScript):** Your game is already a web page. "Exporting" means bundling your JavaScript with a tool like Vite, Webpack, or Parcel, and then uploading the output to a host. Itch.io accepts a zip file of a web build directly.

**In a custom engine / from-scratch:** You will need to handle this yourself. For a Python+Pygame game, consider PyInstaller to produce a standalone executable. For a JavaScript canvas game, Parcel or esbuild can bundle it for static hosting. For a C++ game, compile for your target platform and include any required DLLs.

**itch.io** is by far the easiest first destination for an indie first playable. The platform is free to use, accepts both web builds and downloadable executables, handles payment if you want to charge, and has a discoverable storefront. Create an account, click "Upload new project," set the pricing to free, and upload your build. The whole process takes under ten minutes the first time.

Before you export, do a final checklist:

- Is the game's name visible somewhere? (Title screen, window title, itch.io page)
- Are win and lose conditions reachable and working?
- Can the player restart without restarting the whole program?
- Is there at least one sound?
- Does the game run at a consistent framerate on a machine that is not yours?
- Is there no console output or debug text visible to players?

### Playtesting

Playtesting is watching someone else play your game. Not asking them to give feedback — watching them play and staying silent.

The silence is the hard part. You will want to explain things. You will want to say "oh that part is not done yet" and "you are supposed to press X not Y." Do not. Every urge you have to explain something is a bug report. If the player does not understand what to do, the game has failed to communicate — not the player.

Watch for:

- **Where they hesitate.** Hesitation means the interface or rules are unclear.
- **Where they die immediately.** This usually means the difficulty ramp is too steep for a first session, or a hazard is not visually readable.
- **What they try that does not work.** If multiple players try the same thing and it does not work, consider making it work. Players bring correct intuitions to games more often than developers expect.
- **What makes them laugh or groan or lean forward.** These are your best moments. Build toward more of them.
- **Whether they play again after dying.** This is your single most important metric. If they do not, the core loop is not compelling enough, or the death feels too punishing, or the restart is too slow.

You do not need a focus group. You need one or two willing friends or family members. Play two or three sessions at different stages — once when you think it is unplayable, once when you think it is almost ready, once just before you ship. Each session will surprise you.

---

## The Workflow (copy this)

Use this procedure when you are ready to go from "I have gameplay" to "I have a first playable."

**1. Write your state list.**

Open a text file and write exactly four lines:

```
States: MENU, PLAYING, PAUSED (optional), GAME_OVER
Win:  [one sentence]
Lose: [one sentence]
Core loop: Start → Play → Lose → Game Over → Restart → Play
```

If you cannot fill in Win and Lose in one sentence each, stop here and narrow your scope before continuing.

**2. Implement the state machine skeleton.**

Create a state enum or equivalent in your language/engine. Wire up update() and draw() to branch on the current state. Do not put any logic inside these branches yet — just the structure. Verify that you can transition between states by printing to the console or changing a background color.

**3. Build MENU → PLAYING first.**

A black screen with your game's name and "Press [key] to start." When the player presses the key, transition to PLAYING. The PLAYING state runs your existing gameplay. This takes 30 minutes or less.

**4. Build PLAYING → GAME_OVER.**

Add the lose condition check to your update loop. When triggered, transition to GAME_OVER. The GAME_OVER state shows a screen with "GAME OVER," the player's final score, and "Press [key] to restart." When they press the key, reset all game state and transition back to PLAYING (not MENU — this friction kills momentum).

**5. Test the complete loop.**

Play from MENU to GAME_OVER and back five times. Fix every bug you find. Do not add any new features until this loop is clean.

**6. Add minimum viable juice.**

- Add one sound to the most important game event (death, scoring a point, hitting something)
- Add a visual response to taking damage
- Make the score update visibly during play
- Add a brief pause or effect on death before transitioning to GAME_OVER

Budget: two hours maximum. If a juice feature takes longer than 30 minutes, cut it for now.

**7. Write your cut list.**

List every feature in your project that is not part of the core loop. For each, write V1 (required) or V2 (optional). Everything marked V2 is cut for the first release. Be ruthless. Write the list somewhere you can see it.

**8. Export a build.**

Follow your engine's export flow. Upload to itch.io or send a direct download link. This step is not optional. A game that exists only on your machine is not a first playable — it is a local prototype.

**9. Run one playtesting session.**

Watch one other person play the exported build. Take notes. Do not speak. After they finish, ask: "What were you trying to do in that moment?" for each hesitation you noticed.

**10. Make a short list of what to fix.**

Limit yourself to the top three things the playtesting revealed. Fix only those. Resist the temptation to add features. Playtesting reveals friction in existing features, not the absence of new ones.

---

## Produce the Artifact

The lesson handle for rung 9 is: **Define the smallest complete loop (start -> play -> lose -> restart) for a tiny game, sketch it as a state machine, and name the three features you would cut to ship it this week.**

Work through this right now. Pick a game — the one you have been building through this course, or a new tiny concept (asteroid dodge, one-button jumper, falling block dodge, anything). Then produce the following three deliverables:

### Deliverable 1: The Complete Loop in Plain English

Write four lines:

```
START:   [What the player sees when the game launches, and what they press to begin]
PLAY:    [What the player does during active play — one sentence]
LOSE:    [The exact condition that ends the game in failure]
RESTART: [What the player presses and what happens — do they land back at MENU or back in PLAYING?]
```

Example (asteroid dodge game):

```
START:   Black screen, title "VOID DODGER," press SPACE to start.
PLAY:    Player moves left/right, asteroids fall from top, survive as long as possible.
LOSE:    An asteroid overlaps the player ship's hitbox.
RESTART: Game Over screen shows score, press SPACE, immediately back to PLAYING with score reset.
```

If your PLAY line is more than one sentence, narrow your scope. If your LOSE line requires an "and," narrow your scope.

### Deliverable 2: The State Machine Sketch

Draw this by hand or in a text file. A state machine diagram has circles for states and arrows for transitions. Each arrow is labeled with the event that causes it.

```
         [press SPACE]
[MENU] ───────────────→ [PLAYING]
                            │
                    [hitbox overlap]
                            │
                            ↓
                       [GAME OVER]
                            │
                      [press SPACE]
                            │
                            ↓
                        [PLAYING]  ← (reset score and position)
```

Label every arrow. If you find an arrow you cannot label — a transition with no clear trigger — that is a design hole. Fill it before you build.

### Deliverable 3: The Three Cut Features

Look at your current feature list (or brainstorm what you wish the game had). Write down the ten features that feel most important or exciting. Now apply the cut rules:

- Remove any feature that does not appear in the core loop above
- Remove any feature that requires another unbuilt system
- Remove any feature that has been "almost done" for more than a week

From what is left, name exactly three that you are cutting for V1. Write them down with a brief reason:

```
CUT 1: [Feature] — [Reason: not in core loop / dependency / blocked / etc.]
CUT 2: [Feature] — [Reason]
CUT 3: [Feature] — [Reason]
```

Example:

```
CUT 1: Online leaderboard — Not in core loop, requires backend.
CUT 2: Three asteroid types — Not blocking the loop; one type proves the concept.
CUT 3: High score persistence — Requires save system; not needed for a session.
```

If producing these three deliverables felt obvious and easy, you understand this rung. If you found yourself resisting the cuts — arguing with yourself about why Feature X really is essential — that resistance is the thing this rung is teaching you to overcome.

---

## Pitfalls

**1. Adding features during the loop-closing phase.**

You sit down to implement the Game Over state and you realize the player's score is not displaying yet, and while you fix the score display you notice the font is ugly, and you spend an hour finding a better font, and now it is midnight and the loop is still not closed.

*Fix:* Before you start a work session, write one sentence describing what "done" looks like for that session. "Session goal: PLAYING transitions to GAME_OVER when health reaches zero." Do not do anything else until that sentence is true.

**2. Never exporting the build.**

The game lives on your development machine, you keep adding things, and six months later it is still "almost ready." You never actually know if it runs on other machines, at other resolutions, without your IDE open.

*Fix:* Export a build on the day you close the loop, even if it is ugly. Not to release — just to prove to yourself that it runs. This forces you to confront export configuration early, when it is easy.

**3. Playtesting with people who will lie to you.**

You hand the game to a close friend who loves you and they say "it's great!" You learn nothing. They did not tell you they spent two minutes not knowing how to start the game.

*Fix:* Watch them play without speaking. You do not need their verbal opinion — you need their behavior. Where they hesitate tells you more than what they say.

**4. Building a state machine that is really just nested if-statements.**

```python
# Anti-pattern
if game_started and not game_over and not paused:
    update_gameplay()
elif game_over and not game_started:
    # ... etc.
```

This becomes unmaintainable immediately. Adding a fourth state requires auditing every condition.

*Fix:* Use an explicit state variable with one clear value at a time. The enum-and-switch pattern described in this lesson works. If you grow to more than six or seven states, consider a proper state machine class with enter/exit callbacks.

**5. Making the core loop too long before closing it.**

You add one level, then a second, then a third, then a boss fight. The core loop is now 20 minutes long. You have never played it from start to finish because it takes too long.

*Fix:* For the first playable, the entire session should be survivable in under two minutes. Short sessions surface pacing problems fast. Long sessions hide them.

**6. Forgetting to reset state on restart.**

The player dies, presses restart, and enemies from the previous session are still alive. Or the score carries over. Or the player spawns at the position they died.

*Fix:* Write a `reset_game()` function that explicitly sets every piece of game state back to its starting value. Call this function — do not transition to a scene that "should" be in the right state. Explicit resets are predictable; implicit resets are bugs waiting to happen.

**7. Treating "it compiles" as "it works."**

You build a state machine, it runs, you ship. The first player to play it finds that pressing restart during the death animation takes you to a broken half-reset state.

*Fix:* Test every transition manually before shipping. Write a checklist: MENU → PLAYING (press start). PLAYING → GAME_OVER (trigger the lose condition). GAME_OVER → PLAYING (press restart). PLAYING → PAUSED (press pause). PAUSED → PLAYING (press resume). PAUSED → MENU (press quit). Check every box.

---

## Terms Used

- **First Playable**: The earliest version of a game that delivers a complete emotional loop — start, play, outcome, restart — sufficient to be meaningfully evaluated by an outside player.

- **Game State**: A distinct mode the game can be in, where a specific set of logic and rendering applies. Examples: Main Menu, Playing, Paused, Game Over.

- **State Machine**: A system that can be in exactly one state at a time, with defined transitions between states triggered by events or conditions.

- **Transition**: A move from one state to another, triggered by a specific event (player input, win condition, lose condition, timer).

- **Win Condition**: A boolean expression that, when true, signals the player has succeeded and triggers a transition to a win/success state.

- **Lose Condition**: A boolean expression that, when true, signals the player has failed and triggers a transition to a failure/game-over state.

- **Core Loop**: The fundamental cycle of actions the player repeats throughout the game. In the context of this lesson: start → play → fail/win → restart.

- **MVP (Minimum Viable Product)**: The smallest version of a game that delivers the complete intended emotional experience with no extraneous features.

- **Scope**: The total set of features, content, and systems planned for a project. Scope creep is the tendency for scope to expand beyond the original plan.

- **Feature Cutting**: The deliberate removal of planned features to hit a deadline or simplify the product. A professional skill, not a failure.

- **Game Feel**: The tactile, moment-to-moment quality of interacting with a game — how it feels to move, to act, to receive feedback from the world.

- **Juice**: Slang for the layer of audiovisual feedback (particles, sounds, screenshake, brief pauses) that makes interactions feel responsive and satisfying.

- **Screenshake**: A camera effect that rapidly offsets the viewport by small random amounts for a brief duration, simulating physical impact.

- **Hitlag / Hitpause**: A very brief freeze of the game (3-12 frames) on significant impacts, used to make hits feel heavy and readable.

- **Export**: The process of compiling and packaging a game into a form that can run on a target platform without the development environment installed.

- **Build**: The exported, packaged version of a game ready for distribution.

- **Playtesting**: The structured observation of another person playing your game, used to identify friction, confusion, and opportunity.

- **Stack-based State Machine**: A state machine where states can be pushed onto and popped from a stack, allowing states like Pause to sit on top of Playing without destroying it.

- **Guard Condition**: An additional condition that must be satisfied before a state transition can fire, used to prevent invalid transitions.

- **V1 / V2**: Shorthand for the first release version (V1) and the planned second version (V2) of a product. A feature that is not V1 is one you are intentionally deferring.

---

## Going Deeper

Before moving to rung 10, practice these things:

**Build the state machine for one real game.** Take whatever game you have been working on throughout this course and wire up a proper four-state machine (MENU, PLAYING, GAME_OVER, and optionally PAUSED). Export a build. Send it to one person outside your household. Watch them play via screen share or in person.

**Time your sessions.** How long does a typical session last? If it is over three minutes for a first playable, consider making the lose condition harsher or the difficulty ramp steeper. Short sessions mean faster iteration.

**Cut ruthlessly, then document what you cut.** Write a V2 features document listing everything you did not ship. This accomplishes two things: it makes the cuts feel less like losses (they are saved, not deleted), and it gives you a roadmap for the next version.

**Read about game feel.** "Game Feel" by Steve Swink is the canonical treatment. Vlambeer's Rami Ismail gave a widely-shared GDC talk called "The Art of Screenshake" that covers the practical implementation of juice in about 20 minutes and is available to watch freely. These are not required reading to ship your first playable, but they will change how you think about feedback permanently.

**Study state machines in your engine.** Godot uses Node-based scene switching that functions as a state machine. Unity developers often use a GameManager singleton or the Animator component. Phaser has a first-class Scene system. Understanding how your engine's idioms map to the general state machine concept makes you faster and less confused when things go wrong.

---

You have now closed the loop — conceptually and practically. You understand how to bound a game with states, how to define completion with conditions, how to make a game *feel* like a game with juice, and how to make the decision to cut.

Rung 10 asks you to look inside the frame you just built and understand what it costs. Every millisecond of your game loop is borrowed against a fixed budget — the time between frames. When your game is small, this budget feels infinite. When it grows — more entities, more particles, more states running simultaneously, more physics — you will start to feel it pinch. The final lesson is about understanding the frame as a finite resource, reading a profiler, and making the engineering decisions that separate games that run at 60 fps on modest hardware from games that stutter on the machines your players actually own.

The kindling is lit. Now you learn to manage the fire.
