# L04 — Never Trust the Client: Authority and Game State

> **The golden rule of networked games**: The server is always right, and the client is always lying until proven otherwise.

**Tier:** Novice  ·  **Lesson handle:** Write pseudocode for the naive authoritative loop (client sends inputs, server simulates and returns state, client renders it) and annotate exactly where the player feels a full round-trip of input lag.

---

## Intuition

Picture a poker game run by a trusted dealer. You and your friends are seated around a table, but none of you keep your own score. You don't manage the deck. You don't decide when a hand is over. You don't get to tell the dealer "I actually had five aces." The dealer runs the game. The dealer knows the true state of every hand. You are allowed to make moves — to say "I raise" — but the dealer decides whether your raise is legal and tells everyone what just happened.

Now imagine someone at that table tries to slip a card from their sleeve. The dealer catches it, ignores it, and the game continues as if it never happened. The cheat didn't work because the dealer never let the cheat's private claim become reality. The cheat needed the dealer's endorsement to matter, and the dealer refused to give it.

That's an authoritative server in a nutshell.

In multiplayer games, the server is the dealer. Every player sends their intentions — their inputs — to the server. The server decides whether those inputs are legal, runs the simulation, and broadcasts the true state of the world back to everyone. What lives on your local machine is just a display of what the server told you. The server's version is canon; yours is a suggestion.

This sounds obvious once you say it out loud. But it has cascading consequences for everything: how you structure your code, where you validate gameplay rules, how cheating becomes structurally impossible (or at least much harder), and — the painful part — exactly how much lag every player feels on every single button press.

---

## What's Actually Happening

### The Trust Boundary

Every networked system has a trust boundary: a line that separates the code you control from code you don't. On the internet, you never fully control what runs on another person's machine. A player could be running a modified version of your client that reports whatever position it wants, fires bullets from wherever it wants, or claims to have items it never earned.

In the early days of online games, many developers made a catastrophic mistake: they let the client own the game state. The client would say "I moved to this position" and the server would just relay that to other players. The result was that anyone with a simple hex editor could teleport, fly, or walk through walls. This design pattern had a name in the early modding community — it was called a "dumb server" or "relay server" — and it made entire games unplayable due to cheating within weeks of launch.

The authoritative server pattern draws the trust boundary at the server itself. The client is treated as an untrusted input device. It can send button presses and mouse movements; it cannot dictate outcomes. The server is the only code that runs the authoritative simulation.

### What "Authority" Actually Means

Authority in this context means ownership of simulation truth. Whoever runs the authoritative simulation decides:

- Where every character is located
- How much health every player has
- What items exist in the world
- Whether a bullet hit its target
- Whether a player's jump is legal given the game's physics rules
- When the game ends

None of these decisions happen on the client. The client renders what it's told. If the client's local physics says "you landed the shot," that's just a local prediction — it doesn't become real until the server agrees.

This is why the phrase "never trust the client" exists. It isn't paranoia. It's a structural guarantee. If the server never accepts game-state claims from the client, only input claims, then there is no mechanism by which a modified client can produce a different outcome. The cheat has nowhere to inject itself.

### The Shape of the Naive Authoritative Loop

Let's be concrete about the simplest possible authoritative system. Call it the "naive" model because it works and it's correct, but it has a severe latency problem we'll see clearly in a moment.

Here's what happens every game tick in the naive model:

**On the client:**
1. Poll the player's input devices (keyboard, mouse, gamepad).
2. Package that input into a message: "this frame, the player held W, held Space, and moved the mouse 12 pixels right."
3. Send that message to the server over the network.
4. Wait.
5. Receive a state update from the server.
6. Render the state the server sent.
7. Go to step 1.

**On the server:**
1. Receive input messages from all connected clients.
2. For each client's input, advance that client's character through one tick of simulation given those inputs.
3. Check for interactions between characters (collisions, hit detection, pickups).
4. Resolve the physics and game rules.
5. Package the resulting world state.
6. Send state updates back to every client.
7. Go to step 1.

This is a clean, correct model. The server is in charge of everything. The client is literally just a fancy keyboard attached to a remote computer.

### The Full Round-Trip Lag Problem

Here is the painful arithmetic. When you press W to move forward:

1. Your input is captured locally. (~0ms — this is instant on your machine)
2. Your input travels across the network to the server. (call this one-way latency: L)
3. The server receives your input and runs a tick. (call this server processing: P, usually a fraction of a millisecond for simple logic)
4. The server sends the new state back to you. (another one-way latency: L)
5. Your client receives the new state and renders it.

Total delay from button press to visible response: **2L + P**, which is approximately **2L** — your full round-trip time (RTT).

On a local network, RTT might be 2ms, which is imperceptible. But the moment you're playing with someone across the country, RTT climbs to 60–120ms. Playing against someone overseas? 150–250ms or more. At 200ms RTT, every button press you make takes 200ms to appear on your screen. That's a fifth of a second. Your character feels like it's swimming through honey. Games with fast-twitch action — first-person shooters, fighting games, platformers — become fundamentally unplayable.

This is not a bug. The naive authoritative loop is working exactly as designed. The latency is the price of correctness. The question future rungs will answer is: how do we keep the correctness guarantee while eliminating the felt latency? (Spoiler: the answer involves client-side prediction, but that's Rung 6's territory. For now, understand the problem clearly before you reach for the solution.)

### Game State Ownership and Replication

"Ownership" and "replication" are terms you'll hear constantly in game networking. Let's define them precisely.

**Ownership** refers to which machine gets to run the authoritative simulation for a given object. In a pure authoritative-server model, the server owns everything: every player character, every NPC, every projectile, every pickup. No client owns any object — they only have read-only copies.

**Replication** is the process of copying state from the authoritative owner to everyone else. The server replicates its world state to clients. The clients receive replicated copies they can read and render, but they cannot write back. Think of it like a Google Doc where only the server has edit permissions and everyone else has view-only access.

In more sophisticated systems you'll encounter partial authority — a client might be authoritative over its own character's position (for low-latency local movement), while the server is authoritative over game outcomes like health, damage, and objectives. But in the naive model, this split doesn't exist. The server owns everything, period.

This ownership model is the root of anti-cheat in networked games. If a client never gets to write game state, a modified client can only lie about its inputs — and even those lies can be detected server-side with sanity checks. Did that player claim to move 50 meters in one tick? That's physically impossible given the game's movement rules — discard the input, flag the account.

### What the Server Actually Sends Back

The server has a choice about how to communicate state to clients. Two main approaches:

**Full state snapshots**: Every tick, send the complete state of the world. Simple to implement, expensive in bandwidth. Fine for small games (a few players, simple world state), impractical for large ones.

**Delta compression**: Send only what changed since the last acknowledged state. More complex — the server needs to track what each client has already received and acknowledged — but drastically more efficient. This is what virtually all production games use.

In the naive model we're studying here, we'll assume full state snapshots for simplicity. Delta compression is an optimization, not a conceptual change to the authority model.

### Authority as the Root of Anti-Cheat

It's worth dwelling on this because it's one of those ideas that feels obvious in retrospect but is easy to underestimate.

Every cheat in an online game is an attempt to inject false information into the game's simulation. The cheat's goal is always the same: make the game believe something is true that isn't. "I have infinite ammo." "I'm standing here, not there." "That bullet didn't hit me." "I have 9999 gold."

The authoritative server defeats all of these by construction:

- **Infinite ammo**: The server tracks ammo server-side. The client cannot write ammo values. It can only fire, and the server checks whether it has ammo before accepting the shot.
- **Position spoofing**: The server runs the physics. It doesn't ask where the client thinks it is — it calculates where the client should be based on the inputs received.
- **Hit denial**: Hit detection runs on the server. The client's local hit confirmation is cosmetic only.
- **Resource cheats**: All resource values live on the server. The client never sends "I now have X gold" — it only sends actions like "I want to sell this item."

No anti-cheat software running on the client can provide these guarantees. Client-side anti-cheat (like kernel-level rootkits that scan memory) is a cat-and-mouse game — cheaters reverse-engineer it and build around it. Server-side authority is structural — there's no surface area to attack, because the client was never given authority in the first place.

This doesn't mean authoritative servers make cheating impossible. Speed hacks that manipulate input timing, coordinated exploits, account sharing, and social manipulation all survive. But it eliminates the entire category of "modify local values to win," which historically covers the vast majority of cheating attempts.

---

## The Workflow (copy this)

Use this sequence whenever you're sketching a new multiplayer feature or reviewing an existing one for correctness:

1. **Identify what state matters for this feature.** Health? Position? Inventory? Score? Write it down explicitly.

2. **Ask: where does this state live?** The answer should always be: on the server, in the authoritative simulation. If you find yourself thinking "I'll just let the client track this," stop and reconsider.

3. **Identify what inputs drive changes to this state.** Player presses attack? Picks up item? Timer expires? These are the only things clients should be able to send.

4. **Write the server-side validation for each input.** For every input the server receives: is this legal given the current authoritative state? If not, reject it silently (or log it as suspicious).

5. **Write the server-side simulation step.** Given legal inputs, advance the state. This is your ground truth.

6. **Write the replication step.** What subset of the new state does each client need? Send it.

7. **Write the client-side render step.** The client receives state and displays it. No game logic here — only presentation.

8. **Draw the round-trip on paper.** Input leaves client → arrives at server → state computed → state leaves server → arrives at client → render. Label each arrow with a latency cost. This makes the lag budget visible and concrete.

---

## Produce the Artifact

Your lesson handle: **Write pseudocode for the naive authoritative loop (client sends inputs, server simulates and returns state, client renders it) and annotate exactly where the player feels a full round-trip of input lag.**

Here is how to work through it:

### Step 1 — Write the client loop

Start with the client. Think: what does the client do each frame?

```
// CLIENT — runs on the player's machine

function clientLoop():
    while game is running:

        // Step 1: Gather input this frame
        input = pollInputDevices()
        // e.g. { forward: true, jump: false, aimDelta: {x: 3, y: -1} }

        // <<< INPUT LAG STARTS HERE >>>
        // The player pressed a key. Nothing has happened in the game world yet.
        // The client is about to put this input on the wire.

        // Step 2: Send input to server
        network.send(TO: server, payload: input)

        // <<< NETWORK LATENCY (one-way) — call this L >>>
        // The packet is in flight. The game world has not moved yet.
        // The player sees nothing new on screen.

        // Step 3: Wait for server to respond
        stateUpdate = network.receive(FROM: server)
        // This blocks (conceptually) until the server's reply arrives.
        // In practice: the client often renders a static or extrapolated frame
        // while waiting, but in the naive model we just wait.

        // <<< NETWORK LATENCY (return trip) — another L >>>
        // Server computed the result and sent it back. Packet is in flight again.

        // Step 4: Render what the server told us
        render(stateUpdate.worldState)

        // <<< THE PLAYER FINALLY SEES THE RESULT >>>
        // Total elapsed time since keypress: ~2L (round-trip time)
        // For a cross-country connection at 100ms RTT: 100ms of felt lag
        // per button press.
```

### Step 2 — Write the server loop

Now write the server. Think: what does it do each tick?

```
// SERVER — runs on the host machine (dedicated server or listen server)

function serverLoop():
    while game is running:

        // Step 1: Collect inputs from all clients
        inputs = {}
        for each connectedClient:
            msg = network.receive(FROM: connectedClient)
            if msg is not null:
                inputs[connectedClient.id] = msg.input

        // Step 2: Advance the simulation
        for each clientId, input in inputs:
            character = worldState.characters[clientId]

            // Validate: is this input physically possible?
            if not isLegal(input, character, worldState):
                logSuspiciousInput(clientId, input)
                continue  // reject the input; character doesn't move

            // Apply the input to the character
            character.velocity = computeVelocity(character, input)
            character.position = character.position + character.velocity * deltaTime

        // Step 3: Resolve interactions (collisions, hits, pickups)
        resolvePhysics(worldState)
        resolveHitDetection(worldState)
        resolvePickups(worldState)

        // Step 4: Package and send state to every client
        snapshot = serializeWorldState(worldState)
        for each connectedClient:
            network.send(TO: connectedClient, payload: snapshot)
```

### Step 3 — Annotate the lag explicitly

Now combine them into a timeline and mark the lag:

```
T=0ms      Player presses W on their keyboard.
           Client captures input.
           <<< INPUT CAPTURED — no game change yet >>>

T=0ms      Client sends input packet to server.
           <<< PACKET IN FLIGHT — one-way latency begins >>>

T=50ms     (assuming 100ms RTT, so 50ms one-way)
           Server receives input packet.
           Server runs simulation tick.
           Server sends state snapshot back.
           <<< STATE PACKET IN FLIGHT — return latency begins >>>

T=100ms    Client receives state snapshot.
           Client renders the updated position.
           <<< PLAYER SEES THEIR CHARACTER MOVE FOR THE FIRST TIME >>>

TOTAL FELT LAG: ~100ms (the full round-trip time)
```

### Step 4 — Self-check questions

After writing this, ask yourself:

- Where in the loop does the server validate inputs? (After receiving, before simulating.)
- What happens to an invalid input? (It's rejected. The server state doesn't change for that client.)
- If the client sends a lie ("I teleported to position X,Y"), where does the server catch it? (In `isLegal()` — the server recalculates based on its own state, never blindly accepting claimed positions.)
- Could a modified client make itself invincible by never sending the input to take damage? (No — damage is computed server-side based on server-side hit detection. The client doesn't send "I got hit" — the server detects that independently.)

---

## Pitfalls

**1. Letting the client send position instead of inputs.**

A common beginner mistake is having the client say "I am now at position (50, 0, 30)" instead of "I pressed W for one frame." Position is an outcome, not an input. The server should never accept positions from clients — only the inputs that produce positions.

*Fix:* Audit every message your client sends. If any message contains a game-state value (position, health, ammo, score), convert it to the input that caused that value to change. The server computes the resulting state.

**2. Running game logic on both client and server independently, then comparing.**

This sounds reasonable — let the server double-check the client's work — but it introduces a synchronization nightmare. If the client and server use even slightly different physics constants or tick rates, they drift. Now you have two versions of the truth.

*Fix:* The server is the only simulation. The client does not run an independent game simulation in the naive model. It only renders what the server sends. (Client-side prediction, which does run a local simulation, is a deliberate and carefully managed exception — see Rung 6.)

**3. Sending inputs every render frame, not every simulation tick.**

If your render loop runs at 144fps but your simulation tick runs at 64Hz, sending one input packet per render frame floods the server with redundant data and creates variable-rate input streams.

*Fix:* Decouple your render loop from your network tick. Accumulate inputs over one simulation tick's worth of time, send once per tick, then render as fast as you want. This is the fixed-timestep pattern and it's foundational to stable networked simulations.

**4. Trusting the client's timestamp.**

Some implementations let the client timestamp its own input packets to help the server order them. A cheating client can manipulate timestamps to replay old inputs, reorder events, or make the server process inputs out of sequence.

*Fix:* Use server-assigned tick numbers, not client-supplied timestamps. The server knows what tick it's on. If a client sends an input claiming tick 1000 when the server is on tick 950, the server should be suspicious.

**5. Forgetting that "state" includes invisible game logic, not just visible positions.**

New developers often replicate only what they can see — character positions, animations — and forget to replicate game-rule state: whose turn it is, how much ammo a player has, whether a door is locked. Clients then make decisions based on stale or missing logical state.

*Fix:* Enumerate all state that any client needs to render correctly and make decisions about. Replicate all of it. When in doubt, replicate more.

**6. Treating "server says so" as instant.**

After the server sends a state update, that update takes L milliseconds to arrive. Meanwhile, the server has already moved on and is simulating more ticks. The state the client receives is always in the past.

*Fix:* Understand that in the naive model, clients always render stale state. Lag compensation and interpolation exist to hide this, but they don't eliminate it. Accept the lag budget; it will inform every optimization you make on higher rungs.

---

## Terms Used

- **Authoritative server**: A server that runs the official, canonical game simulation. Its state is ground truth. Clients cannot override it.

- **Trust boundary**: The line in a distributed system separating trusted code (server) from untrusted code (client). Inputs cross the boundary inward; state crosses outward.

- **Input**: An action or intention sent from a client to the server — button presses, mouse movement, gamepad axes. Inputs are what clients are allowed to send; they are not game-state claims.

- **Game state**: The complete description of the game world at a moment in time — all character positions, health values, inventory contents, physics body velocities, etc.

- **Simulation tick**: One discrete step of the game's physics and logic engine. The simulation advances in ticks, not continuously. Tick rate (e.g. 64Hz) determines how often per second the server advances the simulation.

- **Replication**: The process of copying authoritative state from the server to clients so they can render it. Replicated state on the client is a read-only copy.

- **Ownership**: Which machine has authority over a given object's state. In the pure authoritative-server model, the server owns everything.

- **Round-trip time (RTT)**: The time for a message to travel from sender to receiver and back. The felt lag in the naive authoritative loop is approximately one RTT.

- **One-way latency (L)**: Half of RTT. The time for a single message to travel from client to server (or vice versa).

- **Full state snapshot**: A message containing the complete state of the game world at a given tick. Simple but bandwidth-heavy.

- **Delta compression**: Sending only the state that changed since the client's last acknowledged snapshot. More complex but far more efficient.

- **Relay server**: An older pattern where the server merely forwards client messages to other clients without running an authoritative simulation. Maximally vulnerable to cheating.

- **Dumb client**: A client that does no game logic — only sends inputs and renders server state. The extreme end of the client-authority spectrum. The naive model uses a dumb client.

- **Anti-cheat**: Systems designed to detect or prevent cheating. Server authority provides structural anti-cheat by removing the client's ability to dictate game outcomes. Software anti-cheat (client-side scanning) is a separate, complementary layer.

- **Input validation**: Server-side checks that evaluate whether a received input is legal given current game state. First line of defense against malicious clients.

- **Fixed timestep**: A pattern where the simulation advances in uniform time increments regardless of render frame rate. Essential for reproducible, networked simulations.

---

## Going Deeper

Before moving to the next rung, make the naive loop feel real by implementing it. You don't need a game — a simple simulation is enough to feel the problem:

- **Build the loop**: In any language, write a client process and a server process communicating over localhost UDP or TCP. The "game" can be one number: a counter that increments when the client sends "increment." Measure the actual round-trip time. Feel the latency even on localhost (it will be sub-millisecond there, but the structure is the same).

- **Add an artificial delay**: Add a simulated 100ms one-way latency using a sleep or a delay queue. Now push "increment" and watch how long it takes the counter to update. This is what a cross-country player feels on every button press. Sit with that discomfort — it motivates every optimization that follows.

- **Experiment with invalid inputs**: Have the server reject inputs above a certain rate (simulating a speed-hack detection). Watch how the client's counter stays at the server's value even though the client tried to send more. That's authority in action.

- **Read about tick rate trade-offs**: Valve's Source engine historically ran servers at 64Hz for casual and 128Hz for competitive play. Higher tick rates mean lower latency and more accurate simulation, but proportionally higher CPU and bandwidth costs. Look up why competitive FPS players care so deeply about tick rate — it's a direct expression of the concepts in this lesson.

- **Explore how this plays out in real engines**: Unity's Netcode for GameObjects, Unreal Engine's built-in replication system, and Godot's high-level multiplayer API all implement the authoritative-server pattern (or allow you to configure it). Read their introductory architecture pages — you'll recognize every concept from this lesson.

---

You now understand why server authority exists, what it costs in latency, and how the simplest possible authoritative loop is structured. You can write the loop, annotate the lag budget, and explain why the client's local claims don't matter.

But here's the problem you haven't solved: not all game state needs to be synchronized the same way. A character's precise position needs to arrive at other players with sub-100ms freshness or the game feels broken. The current score of a match can lag by a full second with no perceptible harm. The visibility state of a distant enemy might not need to be sent to you at all — and in fact, sending it would reveal information a cheater could exploit. The naive model sends everything to everyone on every tick. That's wasteful, insecure, and doesn't scale past a handful of players.

Rung 5 is about solving exactly this: **What To Synchronize** — how to look at a piece of game state and decide who needs it, how often, and with what fidelity. That decision is where the engineering craft of game networking really begins.
