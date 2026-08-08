# L02 — Mechanics, Dynamics, Aesthetics: The Core Verb

> **Every game is secretly one sentence long**: find the verb at the center, and you understand the whole design.

**Tier:** Beginner  ·  **Lesson handle:** Name the core verb of three different games, then for one of them trace how its mechanics produce emergent dynamics that produce a specific felt aesthetic.

---

## Intuition

Imagine you are handed a hammer and a nail. The hammer has rules baked into its shape: swing it, and you can drive the nail. Don't swing it, and nothing happens. Those rules are the mechanics — they are set before you ever pick the tool up. But the moment you start swinging, something emerges that no one explicitly designed. You learn to angle your wrist. You discover that a glancing blow bends the nail. You develop rhythm. Maybe you start to feel competent, even joyful. That emergent behavior at runtime — the bent nail, the wrist adjustment, the rhythm — is dynamics. And the feeling that bubbles up from all that doing — the satisfaction of driving a nail flush, or the frustration when the thing keeps bending — is aesthetics.

The hammer is a terrible game (very limited verbs, very low ceilings), but the structure is identical. Every game you have ever played is a version of this: someone wrote rules, those rules interacted with a player and produced behavior no one fully planned, and that behavior produced a feeling in a real human body.

The MDA framework gives you a vocabulary for this structure. Once you own the vocabulary, you can look at any game and immediately ask: what are the rules? what behavior do they produce? what feeling does that behavior aim for? And — most powerfully — you can design intentionally instead of by accident.

---

## What's Actually Happening

### The MDA Framework

In 2004, three game researchers — Robin Hunicke, Marc LeBlanc, and Robert Zubek — published a short paper called "MDA: A Formal Approach to Game Design and Game Research." It introduced three linked concepts and one idea about direction. The paper is short but dense; this lesson unpacks it in plain English.

**Mechanics** are the formal rules and data structures of a game: what actions are available, what the game tracks, what causes what. They live in the code, the rulebook, the card text. They exist whether or not anyone is playing. A chess rulebook describes mechanics. The rulebook does not play chess.

**Dynamics** are what happens when players meet mechanics. They are behavior, strategy, and patterns that emerge at runtime. No one sat down and designed "the Sicilian Defense" into chess. It emerged from players optimizing against each other inside the mechanics. Dynamics are not in the rulebook — they live in the experience of play, and they change depending on who is playing, against whom, and with what attitude.

**Aesthetics** are the emotional responses that dynamics produce in players. Hunicke, LeBlanc, and Zubek proposed eight rough categories: Sensation (sensory pleasure), Fantasy (make-believe), Narrative (drama and story), Challenge (obstacle-course), Fellowship (social bonding), Discovery (exploring the unknown), Expression (self-expression through building or customization), and Submission (voluntary loss of self, "pastime"). Most real games mix several; most have one or two that dominate. Aesthetics live in the player's body and feelings, not in the game itself.

The three terms link in a chain: **Mechanics → Dynamics → Aesthetics**. Change the mechanics and you change what behavior is possible; change the behavior and you change what feelings arise.

### The Direction Arrow

Here is the insight that makes MDA genuinely useful as a design tool rather than just a taxonomy.

**Designers read left to right: Mechanics → Dynamics → Aesthetics.**

When you sit down to design a game, you write rules. You cannot directly install a feeling into a player's brain. You can only write rules, watch what behavior those rules produce, and then ask whether the behavior produces the feeling you intended. You work from the left side of the chain toward the right. If the feeling is wrong, you have to trace backward: what behavior is the player actually having? What rule is producing that behavior? Fix the rule.

**Players experience right to left: Aesthetics → Dynamics → Mechanics.**

Players do not boot up a game and read the source code first. They feel something first — excitement, curiosity, pressure — then they notice what behaviors produce those feelings, and finally (if ever) they consciously examine the rules behind the behaviors. A new player in *Dark Souls* feels despair before they understand the stamina system. A veteran player understands the stamina system so well they barely feel it — the feeling has shifted to something like mastery.

This bidirectional arrow explains one of the oldest frustrations in game design: something can be mechanically correct and feel completely wrong. A mechanic that looks elegant on paper may produce dynamics nobody enjoys. The gap between the two directions is where most design work actually lives.

```mermaid
flowchart LR
    M[Mechanics] -->|designer authors| D[Dynamics]
    D -->|designer authors| A[Aesthetics]
    A -.->|player feels first| D
    D -.->|player notices second| M
```
*Solid arrows: the designer's authoring direction. Dashed arrows: the player's experienced direction.*

### The Core Verb

Every game has a center of gravity — the single verb that describes what the player is doing most of the time. This is sometimes called the **core mechanic** or the **core verb**.

- *Tetris*: **rotate and place**
- *Minecraft* (survival): **gather and build**
- *Portal*: **redirect**
- *Dark Souls*: **read and react** (or, at a more surface level, **dodge and strike**)
- *Stardew Valley*: **tend**
- *Chess*: **threaten** (every move is either a threat, a defense against a threat, or positioning for a future threat)

The core verb is not always obvious from the genre label. "Platformer" is a genre label. The core verb of *Super Mario Bros.* is **jump**. The core verb of *Celeste* is also jump, but tuned toward a different aesthetic — where Mario's jump is about momentum and flow, Celeste's jump (and its dash) is about precise failure-and-retry. Same genre, same surface verb, different mechanics, different dynamics, completely different felt aesthetics.

Finding the core verb is the fastest way to understand what a game is really about, and to spot when a design is confused about itself. If you cannot name the core verb, the design probably does not have one yet — and players will feel that as aimlessness.

### Mechanics vs. Rules vs. Systems

One source of confusion: people use "mechanics," "rules," and "systems" almost interchangeably. For the purposes of MDA, mechanics is the broadest term — it includes:

- **Rules**: explicit constraints and permissions ("you may move your piece one square in any direction")
- **Data/state**: what the game tracks (health points, position, score, inventory)
- **Algorithms**: what the game computes (collision detection, damage formulas, AI decision trees)
- **Resources**: things that can be acquired, spent, or lost

All of these together constitute the mechanical layer. When designers talk about "adding a mechanic," they usually mean adding a rule or a system that expands the possibility space for player actions.

### Dynamics Are Emergent

"Emergent" is a word thrown around casually, but it has a specific meaning worth owning. Emergent behavior is behavior that arises from the interaction of rules but is not itself specified by any single rule.

The gravity in *Minecraft* is a mechanic. Sand and gravel fall; other blocks do not. That rule interacts with the building mechanic (you can place blocks anywhere within reach) to produce emergent behavior: players learn to build scaffolding, to use gravel as a falling column to reach the floor of a cave, to exploit the rule asymmetry between falling and non-falling blocks to create traps. None of that was written as a rule. It emerged.

Emergence is why dynamics are unpredictable from mechanics alone. You can write rules, but you cannot fully anticipate the behavior space they open up. This is both the joy and the terror of game design. Games that produce rich emergence feel alive. Games that produce thin emergence feel mechanical and rote — you do the thing, you get the number, nothing surprises anyone.

### Aesthetics Are Not Optional Decoration

A common beginner mistake is treating aesthetics as the art direction, the music, the "feel" layer you add at the end. In MDA, aesthetics means emotional response — and it is the whole point. You are not making a mechanics machine. You are making a human experience. The mechanics and dynamics are just the delivery mechanism.

This means that targeting an aesthetic is a design constraint, not an afterthought. If your target aesthetic is Fellowship (social bonding), mechanics that reward isolation or competition will undermine you. If your target aesthetic is Challenge, mechanics that cannot be failed will undermine you. You design the mechanics to produce the dynamics that produce the aesthetic — left to right, deliberately, with the right endpoint in mind.

---

## The Workflow (copy this)

Use this procedure whenever you need to analyze or design a game through an MDA lens.

1. **Name the game you are analyzing.** Write it at the top of your notes.

2. **Identify the core verb.** Ask: "What is the player doing most of the time?" Compress the answer to a single verb or a two-verb phrase. If you need a whole sentence, you have not found the core yet — keep compressing.

3. **List the mechanics that support the core verb.** What rules govern the action? What does the game track? What can the player control and not control? Aim for five to ten specific mechanics, not vague categories.

4. **Observe or recall the dynamics.** What behavior do players actually exhibit? What strategies emerge? What surprises arise? What do speedrunners do? What do casual players do differently from veterans? Dynamics are observable — watch streams, play the game, read post-mortems.

5. **Name the target aesthetic.** What feeling does the game seem to be trying to produce? Use the eight MDA categories as a starting menu, but do not limit yourself — name the feeling in plain English if none of the eight fit ("creeping dread," "nostalgic warmth," "smug efficiency").

6. **Trace the chain.** Write one sentence connecting each link: "The mechanic [X] produces the dynamic [Y], which produces the feeling [Z]." Do this for two or three mechanics.

7. **Check for gaps.** Are there mechanics producing dynamics that fight the target aesthetic? Are there aesthetics the game seems to want but the mechanics do not support? Name the gaps — they are design opportunities or design failures.

---

## Produce the Artifact

The lesson handle for this rung is: **Name the core verb of three different games, then for one of them trace how its mechanics produce emergent dynamics that produce a specific felt aesthetic.**

Here is how to actually do this and know you have done it correctly.

### Step 1: Pick three games you know well.

Do not pick games you have heard of but not played — you need to know the feel from the inside. Choose games from different genres if you can; the contrast will teach you more than picking three shooters.

For this walkthrough, we will use *Tetris*, *The Sims*, and *Celeste*.

### Step 2: Name the core verb of each.

Work through the question "what is the player doing most of the time?"

**Tetris**: The player is rotating falling pieces and placing them in rows. Strip away the scoring, the increasing speed, the visual style. The irreducible action is: **orient and place**. You could also say "fit" — you are fitting shapes into a space. Either works. One verb or two-verb phrase, done.

**The Sims**: The player is... building houses? Managing needs? Telling a story? This one is trickier because *The Sims* intentionally offers a wide verb space. But look at where the clock ticks and what happens when you ignore it: your Sims' needs decay. The game is constantly asking you to intervene in the lives of simulated people. The core verb is **manage** — specifically, manage the competing needs of simulated beings. Some players push into the building side (closer to "design") and some push into the storytelling side (closer to "narrate"), but the engine running underneath everything is management.

**Celeste**: The player jumps, dashes, and climbs across a series of precision platforming screens. The core verb is **traverse** — but more precisely, **fail and traverse**. The game is designed around dying hundreds of times on a single screen. The act of repeated failure and eventual success is the verb. You could call it **persist** or **master** — the core is the cycle of attempt, failure, and retry, not just the jumping.

Notice that naming the core verb already reveals something about the design philosophy. *Tetris* is about spatial reasoning under time pressure. *The Sims* is about resource allocation and priority juggling. *Celeste* is about persisting through difficulty. You did not need to read a design document — you read the verb.

### Step 3: Choose one and trace the MDA chain.

We will trace *Celeste* because its chain is unusually clean and explicit — the designer Maddy Thorson has discussed the design philosophy openly.

**The target aesthetic first** (remember, designers think left-to-right, but knowing the destination helps you understand the design choices): *Celeste* targets what you might call **earned triumph** — the specific emotional spike of succeeding at something that has beaten you many times. In MDA terms, this sits in the Challenge category, but it has a particular flavor: not the Challenge of a puzzle ("aha, I figured it out") but the Challenge of physical mastery ("I finally did it"). There is also a strong Narrative undercurrent — the game is explicitly about climbing a mountain as a metaphor for coping with mental illness, and the aesthetics layer in Submission (you lose yourself in the rhythm) and Fantasy (the mountain as a dreamlike obstacle).

**The mechanics that support this**:

- **Instant respawn**: When you die, you are back at the start of the screen within a fraction of a second. There is no death animation to sit through, no loading screen, no punishment beyond losing your progress on that screen. This is a mechanic — a rule about what happens when the player character touches a hazard.

- **Tight, readable input**: The controls are precise and consistent. Jump height is deterministic given the same input. The dash travels a fixed distance. There is almost no randomness in the player's movement. This is a mechanic — a rule about how input maps to character state.

- **Screen-sized rooms**: Each challenge is self-contained within a single screen. You can see the entire obstacle before you begin. This is a mechanic — a rule about the scope of each challenge unit.

- **Stamina system**: Climbing drains a stamina bar. You cannot climb forever. This is a mechanic — a resource constraint on the player action.

- **Strawberries as optional collectibles**: The main path does not require collecting strawberries. They exist as optional extra challenge. This is a mechanic — a rule about what is required vs. what is voluntary.

**The dynamics these mechanics produce**:

The instant respawn mechanic eliminates the cost of failure at the emotional level. You do not wait. You do not sit with your death. You are back immediately, and your hands remember what they just tried. This produces a specific dynamic: players attempt each screen rapidly and repeatedly, treating each attempt as cheap rather than precious. The rhythm of play becomes try → die → try → die → try → succeed. Players report that they do not feel frustrated at each individual death — the frustration accumulates only if they plateau for many attempts, and even then it is the obstacle's fault, not the game's fault.

The tight, readable input mechanic produces a dynamic of player self-blame. When you fail, you know exactly what you did wrong, because the controls are consistent enough that failure is always legible. You clipped the spike because you jumped a frame too late. You ran out of stamina because you planned the route wrong. This is crucial: if the controls were loose or unpredictable, failure would feel like the game's fault. Because they are tight, failure feels like your fault — and that means success, when it comes, feels earned rather than lucky.

The screen-sized rooms produce a dynamic of visual planning. Players study a screen before their first attempt. Veterans scan for the route before moving. This produces a pattern: inspect → attempt → fail → refine mental model → attempt → fail → refine → succeed. The room size means you can hold the whole challenge in your head, which makes the learning feel tractable even when the execution is hard.

These dynamics combine to produce the target aesthetic: earned triumph. The rapid retry loop means you accumulate many micro-experiences of almost-but-not-quite. Then the moment you clear the screen, the contrast between the accumulated near-misses and the sudden success produces an emotional spike. The self-blame dynamic means that spike is coded as your achievement, not luck. The readable controls mean you know specifically what you finally did right. The result is a feeling designers sometimes call "juicy" — dense with responsive feedback and emotionally satisfying.

**The emergent behavior** — the part nobody wrote as a rule — is that players narrate their attempts to themselves and others as a personal story. "I finally got past the mirror temple." Not "the game let me past the mirror temple" — "*I* got past it." The mechanics produce a dynamic of personal attribution, which produces a felt aesthetic of personal accomplishment. That self-narrative was not a rule in the code. It emerged from the mechanic choices.

**The gaps and tradeoffs**: The same mechanics that produce earned triumph also mean that players with lower frustration tolerance or who code repeated failure as humiliation rather than learning will bounce off *Celeste* hard. The game partially addresses this with Assist Mode, which is a mechanic added precisely to widen the aesthetic target audience — slower speed, infinite dash, invincibility. Assist Mode changes the mechanics, which changes the dynamics (fewer deaths, less retry loop), which changes the aesthetic (less "earned triumph," more "exploration and narrative"). This is MDA in action as a design decision: the developers consciously adjusted the left side of the chain to shift the right side.

### Step 4: Write it up

Your deliverable for this rung should look like this:

---
*Core verbs:*
- [Game 1]: [verb]
- [Game 2]: [verb]
- [Game 3]: [verb]

*MDA trace for [Game X]:*
- Target aesthetic: [specific feeling]
- Mechanic A → produces dynamic B → contributes to aesthetic C
- Mechanic D → produces dynamic E → contributes to aesthetic C
- Emergent behavior: [something nobody wrote as a rule]
- Gap or tradeoff: [where the chain breaks or produces an unintended aesthetic for some players]
---

If you can fill that template from memory for a game you know well, you own this rung.

---

## Pitfalls

1. **Listing mechanics without connecting them to dynamics or aesthetics.**
   You write "the game has a health bar, a stamina bar, a magic bar, and an XP system" and stop there. That is a feature list, not an MDA analysis.
   *Fix:* For every mechanic you list, ask: "What behavior does this produce? What feeling does that behavior cause?" If you cannot answer, you have not finished the analysis.

2. **Confusing aesthetics with art direction.**
   You write "the aesthetic is pixel art" or "the aesthetic is dark and gothic."
   *Fix:* In MDA, aesthetics means emotional response, not visual style. Visual style is part of the mechanics layer (it is a designed artifact), and it influences aesthetics, but it is not the aesthetic. Write the feeling: dread, wonder, satisfaction, belonging.

3. **Picking a core verb that is actually two or three different verbs glued together.**
   You say "the core verb of *Skyrim* is explore, fight, and craft."
   *Fix:* That is three games inside one. Push harder: which verb does the engine optimize for? Which verb produces the most moment-to-moment decisions? For *Skyrim*, a strong case can be made that the core verb is **accumulate** — you accumulate skills, items, locations discovered, quest completions — and the other verbs (fighting, crafting, exploring) are all expressions of the accumulation drive. You may disagree, but you must have a position and defend it.

4. **Claiming dynamics are planned by designers when they are emergent.**
   You write "the designers intended that players would do speed runs."
   *Fix:* Speed running is almost always emergent — players find it, not designers. Be precise about what was designed (the rule that movement speed is variable, that some areas can be skipped) versus what emerged (the specific routes, the community around optimizing them). Designers can *encourage* or *enable* dynamics without specifying them.

5. **Conflating the target aesthetic with the actual aesthetic.**
   A horror game targets dread. You play it and feel bored. Those are different aesthetics.
   *Fix:* When analyzing a real game, name both the target aesthetic (what you think the designers aimed for) and the actual aesthetic you experienced. If they diverge, that gap is the most interesting thing to analyze — what mechanics or dynamics are causing the mismatch?

6. **Treating the MDA chain as one-directional when designing.**
   You design mechanics and assume the aesthetics will take care of themselves.
   *Fix:* After writing any mechanic, immediately ask: what dynamics will this produce? What will players actually do with this rule? Then ask: what feelings will those behaviors cause? Run the chain all the way to the right before locking in the mechanic. This does not guarantee you will be right — dynamics are emergent and unpredictable — but it catches obvious mismatches early.

7. **Forgetting that different players experience different aesthetics from the same mechanics.**
   You claim "the aesthetic of *Animal Crossing* is relaxation." Your friend claims it produces anxiety (uncompleted tasks, daily check-in pressure).
   *Fix:* Both of you are right. The mechanics produce dynamics that different players experience as different feelings based on their psychology, play style, and life context. When stating a target aesthetic, be clear that you mean the *primary intended* aesthetic, and acknowledge that the actual distribution across a player base is always wider.

---

## Terms Used

- **MDA framework**: A formal model of game design by Hunicke, LeBlanc, and Zubek (2004) that divides a game into three linked layers: Mechanics, Dynamics, and Aesthetics. Used both as an analysis tool and a design tool.

- **Mechanics**: The formal rules, data structures, and algorithms that constitute a game. They exist independent of any particular play session and are the layer directly authored by designers.

- **Dynamics**: The runtime behavior that emerges when players interact with mechanics. Includes strategies, emergent play patterns, and moment-to-moment decisions. Not directly authored — they arise from mechanics meeting players.

- **Aesthetics**: The emotional responses that dynamics produce in players. In MDA, this means feelings (challenge, discovery, fellowship, etc.), not visual style. The rightmost layer of the chain and the ultimate design target.

- **Core mechanic / core verb**: The single most central action in a game — the thing a player is doing most of the time, the verb that the rest of the design is built to support and complicate.

- **Emergent behavior**: Behavior that arises from the interaction of rules but is not itself specified by any single rule. A property of complex systems. Most interesting dynamics in games are emergent.

- **Designer direction (left to right)**: The principle that designers work from mechanics toward aesthetics — they write rules and observe whether those rules produce the intended feelings.

- **Player direction (right to left)**: The principle that players experience aesthetics first, then notice the dynamics producing those aesthetics, and finally (rarely) examine the mechanics underneath.

- **Eight MDA aesthetics**: Sensation, Fantasy, Narrative, Challenge, Fellowship, Discovery, Expression, Submission — the rough taxonomy of emotional targets proposed by Hunicke, LeBlanc, and Zubek. Useful as a starting menu, not a complete list.

- **Instant respawn**: A mechanic (common in precision platformers) where death immediately returns the player to the start of the current challenge with no delay or additional penalty. Produces rapid-retry dynamics.

- **Assist Mode**: Designer-provided mechanics that soften a game's difficulty, explicitly changing the left side of the MDA chain to widen the aesthetic audience.

- **Playtesting**: The practice of watching real players interact with a game's mechanics and observing what dynamics emerge. The primary tool for closing the gap between intended and actual aesthetics.

---

## Going Deeper

**Before moving to L03**, do this:

1. **Run the core verb exercise on five games**, not just three. Pick at least one game you dislike — figuring out which aesthetic it was aiming for (and whether it missed) is more instructive than analyzing a favorite.

2. **Read the original MDA paper.** It is short (eight pages), freely available online, and dense with ideas this lesson only summarizes. The section on "resonance" between mechanics is worth particular attention — it describes how mechanics amplify each other.

3. **Watch a post-mortem or design talk** for a game you love. GDC Vault has hundreds. Listen specifically for moments when the designer says "we changed X mechanic because the player behavior was Y, and that caused feeling Z." Every time a designer says that, they are explicitly working the MDA chain. You will start hearing MDA logic in every design conversation once you know what to listen for.

4. **Play a game and name your aesthetic out loud** every five minutes. Not what is happening on screen — what you are *feeling*. Then ask what dynamic is producing that feeling, and what mechanic is producing that dynamic. Do this for twenty minutes and the chain will become instinctive.

5. **Sketch a one-screen prototype** — on paper, not in code — where the core verb is explicitly named before you draw anything else. Write the core verb at the top of the page. Then draw one mechanic that supports it and one mechanic that complicates it. Ask what dynamic emerges from their interaction. This is the most compressed form of real game design thinking.

---

You have now done something important: you can look at a game and see *through* it. Not just "this is fun" or "this is boring" but "this rule produces this behavior, which produces this feeling, and here is where that chain breaks down." That is the beginning of a designer's eye.

The next lesson — **L03: The Core Gameplay Loop** — takes the core verb and asks what happens around it in time. A single verb is a moment. A loop is a minute, an hour, a session. How does a game structure the repetition of its core verb so that players keep doing it, keep finding it meaningful, and keep feeling the intended aesthetic rather than growing bored or frustrated? The loop is how mechanics scale from a single action into an entire game.

The chain you built in this lesson — mechanic to dynamic to aesthetic — is the atom. The loop is the molecule. L03 will show you how atoms assemble.
