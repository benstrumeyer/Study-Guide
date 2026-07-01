# L08 — The Genre Tour: What Makes Each Category Tick

> **Genre is a promise, not a prison**: every category is a compressed library of solved design problems, and breaking its rules costs you reader trust unless you give something better in return.

**Tier:** Advanced  ·  **Lesson handle:** For four different genres, state the core loop, the dominant aesthetic, and the one mechanic the genre genuinely cannot live without.

---

## Intuition

Imagine you walk into a restaurant and sit down. Before the waiter says a word, the décor, the table settings, and the smell from the kitchen are already negotiating a contract with you. You expect certain things: a certain price range, a certain pacing, a certain kind of food. If a sushi restaurant brings you a burger, your disappointment is not about the burger being bad — it may be excellent — it is about the violation of an unspoken agreement.

Genre works exactly the same way. The word "roguelike" on a Steam page is not a descriptor; it is a promise. It tells the player: runs will be short and lethal, random generation will mean each run differs, and death will strip your progress so that only skill carries forward. The player who buys a roguelike is buying that contract. Violate it — make the game too forgiving, make maps hand-crafted, make death trivial — and the audience feels cheated even if the individual mechanics are fun.

This is the advanced insight that separates designers who understand genre from those who merely play games in a genre: **genre is not a stylistic cage but a deposit of accumulated design wisdom, tested over decades by thousands of developers and millions of players**. When you know a genre deeply, you inherit all of that solved problem-space for free. When you break a genre convention intentionally, you have to earn back the trust you spent.

In this lesson we will tour the major genres systematically: platformers, shooters (FPS and twin-stick), RPGs, strategy games (RTS, turn-based, 4X), roguelikes and roguelites, puzzles, and simulations/sandboxes. For each one we will dissect its **core loop**, its **dominant aesthetic** (what emotional tone the design is built to produce), its **progression architecture**, its **balance concerns**, and the **one mechanic it genuinely cannot live without**. We will also note the major sub-genres and how violating expectations can be either a catastrophic mistake or a deliberate and rewarding innovation.

---

## What's Actually Happening

### Genre as Accumulated Design Solutions

Every genre starts as an accident. The platformer exists because *Donkey Kong* (1981) needed a mechanic to navigate a vertical construction site, and jumping over barrels was the solution. The survival horror genre exists because *Alone in the Dark* (1992) and *Resident Evil* (1996) discovered that scarce ammunition plus slow movement produced dread more effectively than fast combat. Over time, players and designers iterated on these accidents, discarding what did not work, reinforcing what did, until a stable pattern crystallized. That stable pattern is a genre.

This means that every genre convention — the health bar, the save point, the ability unlock, the permadeath — exists because someone tested alternatives and the convention won. When you understand *why* a convention exists, you can make informed decisions about when to keep it, when to subvert it, and when to replace it with something demonstrably better.

### The Anatomy of Genre: Four Dimensions

To analyze any genre consistently, use four lenses:

1. **Core loop**: The atomic cycle of player action → game response → player action. Everything else is built on top of or between repetitions of this loop.
2. **Dominant aesthetic**: The primary emotional tone the design amplifies. This is not the visual art style; it is the *feeling* — mastery, dread, curiosity, power fantasy, problem-solving satisfaction.
3. **Progression architecture**: How the game makes players feel they are moving forward — skill acquisition, narrative revelation, build accumulation, territory expansion, or pure score.
4. **The load-bearing mechanic**: The single mechanic whose removal would collapse the genre identity. Not the most complex mechanic. The *indispensable* one.

---

### The Platformer

**Core loop:** Move through space → identify obstacle or gap → execute precise jump/movement → land, fail, or advance.

The platformer's loop is one of the purest in all of gaming: spatial navigation solved through precise motor input. The player reads the geometry, predicts physics, acts, and receives immediate binary feedback — you made it or you did not. The loop is tight, the feedback is instant, and the skill ceiling is almost infinitely extensible because human twitch precision has no hard limit.

**Dominant aesthetic: Mastery.** Platformers are about becoming better at your body's relationship with virtual space. The aesthetic payoff is the moment a section that killed you twelve times flows by effortlessly — not because it got easier, but because you got better. This is why *Celeste* works: the difficulty is not cruelty but curriculum, and the emotional reward of the summit is proportional to the struggle.

**Progression architecture:** Spatial, mostly. The world unfolds as a map of unlocked areas, each gated by skills you have acquired (double jump, wall-run, dash) or difficulty you have trained for. Character-level numerical progression (the "Metroidvania" variant) adds a second axis: now you gate areas by both skill and power, which broadens the audience but dilutes the pure mastery aesthetic.

**Balance concerns:** Jump feel is load-bearing in a way that almost no other mechanic in any other genre is. Players will forgive almost anything else — a weak story, bland enemies, forgettable music — if the jump feels right. "Jump feel" is a composite: the arc (how does gravity accelerate?), coyote time (the grace frames that let you jump after walking off a ledge), jump buffering (accepting a jump input slightly before landing), and the feedback of landing (squash/stretch, sound, screen shake). Get these wrong and the entire game feels broken, regardless of how good the level design is.

**Sub-genres:** 2D precision platformer (*Super Meat Boy*, *Celeste*); 3D collectathon (*Super Mario 64*, *Banjo-Kazooie*); Metroidvania (*Hollow Knight*, *Super Metroid*); auto-runner (*Alto's Adventure*).

**The one mechanic it cannot live without:** The jump. A platformer without a jump is a walking simulator. Everything in the genre — the geometry, the level design, the obstacle variety — is scaffolding around that single action.

**Violating expectations:** Removing the jump entirely (as *Inside* nearly does in several sequences) is only survivable when the game offers something the player actively prefers. More often, "subverting" the jump (making it unpredictable, context-dependent, or punishing in non-obvious ways) destroys trust before the player has enough context to understand the intention.

---

### The Shooter: FPS

**Core loop:** Navigate 3D space → acquire a target → aim → fire → assess result → repeat.

The first-person shooter is fundamentally a spatial dominance fantasy. You see what your character sees, which creates immediate embodiment. The threat model is three-dimensional: enemies can be above, below, behind. Managing that spatial awareness while simultaneously executing precise aim creates a cognitive load that, when mastered, feels like a superpower.

**Dominant aesthetic: Agency and power.** At its core the FPS makes you feel capable — capable of reading a room, capable of threading a shot through a window at distance, capable of surviving being outnumbered. The moment-to-moment aesthetic is *confidence earned through skill*. This is why the health-regeneration mechanic (pioneered in *Halo* and ubiquitous after *Call of Duty 4*) works narratively as well as mechanically: it allows aggressive, confident play instead of the cautious crawl that scarce health systems produce.

**Progression architecture:** Two major schools. **Arena shooters** (*Quake*, *Unreal Tournament*) have almost no persistent progression: the skill is the progression. **Military/tactical shooters** (*Call of Duty*, *Battlefield*) use unlock trees to give players a sense of forward motion even when their raw aim is not improving. The live-service variant adds battle passes and seasonal resets, shifting progression from finite to perpetual.

**Balance concerns:** Weapon balance in a shooter is a nested problem. Each weapon must be the best choice in some scenario, or it is wasted design. At the same time, the meta (the set of weapons players actually use in competitive play) tends to collapse to one or two dominant choices unless designers aggressively tune. The second major balance concern is map design: a map that concentrates power in one geometric position (a classic camping spot) degrades the experience for everyone. FPS maps are designed to *route* players through predictable paths of engagement while allowing multiple approaches, so no single position is unassailable.

**Sub-genres:** Arena shooter (*Quake*, *Ultrakill*); military sim (*Arma*, *Squad*); hero shooter (*Overwatch*, *Valorant*); extraction shooter (*Escape from Tarkov*, *Hunt: Showdown*); immersive sim (*Deus Ex*, *Dishonored*).

**The one mechanic it cannot live without:** First-person aiming. The moment you abstract aiming — adding aim-assist so strong the player does not need to point at the target, or switching to a reticle that moves independently of the camera — the genre identity dissolves. The demand for precise, direct pointing is the FPS's load-bearing wall.

---

### The Shooter: Twin-Stick

**Core loop:** Move (left stick / WASD) → aim independently (right stick / mouse) → fire → assess enemies → adjust position or aim → repeat.

The twin-stick shooter is the top-down cousin of the FPS, defined entirely by the separation of movement from aiming. This separation is the mechanic — it creates a coordination challenge that feels like juggling while walking, which is precisely the appeal.

**Dominant aesthetic: Chaos mastered.** The screen fills with enemies, bullets, and debris. The player who survives is the one who processes that chaos into a mental model — where the threats are, which direction to strafe, where to aim — faster than the threats can kill them. The dominant aesthetic is the near-overwhelming flood controlled by focused attention.

**The one mechanic it cannot live without:** Independent aiming. A shooter where movement and aim share the same stick is fundamentally a different genre. The twin-stick's entire design vocabulary — enemy waves designed to require repositioning *and* precise targeting simultaneously — collapses without that independence.

---

### The RPG

**Core loop:** Explore → encounter (combat or dialogue) → earn resources (XP, gold, items) → grow character → explore harder areas → repeat.

The RPG is the widest genre tent in gaming. It encompasses *Baldur's Gate* and *Pokémon*, *Diablo* and *Disco Elysium*. What they share is character growth as the central organizing principle: the player exerts control over how their character develops, and that development unlocks access to more of the world.

**Dominant aesthetic: Investment.** The RPG's unique emotional tone is attachment — to a character, to a party, to a world, to a narrative. Unlike the platformer's mastery or the shooter's agency, the RPG's payoff is cumulative. The twentieth hour of a good RPG feels meaningful partly because of the nineteen hours before it. This is why RPGs are the genre most resistant to being picked up mid-run: the investment is the product.

**Progression architecture:** Stats-based growth is the RPG's signature. Character level, attribute points, skill trees, and equipment tiers create a numerical model of the player's power relative to the world. This numerical model serves two functions: it gates content (you cannot beat this boss at level 5) and it provides *legible progress* (my character is objectively stronger than they were yesterday). The legibility of progress is what keeps players engaged across dozens of hours.

**Balance concerns:** The fundamental RPG balance problem is the *power curve*. If the player grows too fast, the world stops providing challenge and the late game feels trivial (a common problem in open-world RPGs where side-questing overlevels the player). If growth is too slow, the game feels punishing and grindy. The designer must keep the player in the "interesting difficulty" band across an enormous play session — much longer than a platformer or shooter — which requires constant readjustment of enemy scaling, reward frequency, and optional content density.

**Sub-genres:** Action RPG (*Diablo*, *Path of Exile*, *Dark Souls*); JRPG (*Final Fantasy*, *Persona*); tactical RPG (*XCOM*, *Fire Emblem*); CRPG (*Baldur's Gate 3*, *Pillars of Eternity*); MMORPG (*World of Warcraft*, *Final Fantasy XIV*); narrative RPG (*Disco Elysium*).

**The one mechanic it cannot live without:** Character growth that the player controls. An adventure game with combat but no player-directed character development is not an RPG — it is an adventure game. The directed growth (choose this skill, not that one) is what produces the sense of authorship that makes an RPG feel personal.

**Violating expectations:** *Disco Elysium* nearly eliminated combat entirely and replaced it with skill-check dialogue. This worked because the character-growth system was richer and more expressive than most combat RPGs — the violation was justified by the replacement. Simply removing combat from a conventional RPG without offering something richer in its place would be experienced as subtraction, not subversion.

---

### Strategy: RTS

**Core loop:** Gather resources → build units/buildings → manage economy → attack or defend → repeat until victory or defeat.

The real-time strategy game is a multitasking test disguised as a war game. At high levels of play, the *StarCraft* player is managing three different military engagements, building a new production facility, and scouting the enemy simultaneously — all in real time. The cognitive demand is extreme, which is why the RTS has always skewed toward a competitive, mastery-oriented audience and why mass-market attempts to broaden it (the much-criticized "streamlining" of *Command & Conquer 4*) tend to alienate the core while failing to attract the casual player.

**Dominant aesthetic: Systemic competence.** The RTS player feels smart, not physically skillful. The satisfaction is reading the opponent's strategy, adapting faster, and making better decisions under time pressure. This is why "macro" (economy management) and "micro" (unit control in combat) are celebrated as distinct skills — both are expressions of high-level thinking, not just fast clicking.

**Dominant balance concern: Economy vs. rush.** An RTS where fast aggression always wins is a game of who moves first. An RTS where turtling (building defenses and waiting) always wins is a game of who has more patience. The genre's permanent design challenge is ensuring that aggressive, defensive, and economic strategies all have viable counterplay, so that the game rewards reading your opponent, not just executing a single optimal build order.

**The one mechanic it cannot live without:** Real-time resource gathering. Remove the economy and you have a real-time tactics game (a legitimate sub-genre). The resource loop is what makes the RTS's decisions costly and meaningful: every unit you build is a choice about where to allocate limited throughput.

---

### Strategy: Turn-Based

**Core loop:** Assess state → plan action → execute → observe consequences → assess new state → repeat.

The turn-based strategy game removes time pressure and replaces it with *depth*. Where the RTS rewards fast thinking, the turn-based game rewards thorough thinking. The player can take as long as they need per turn, which means the design can be more combinatorially complex — more unit types, more terrain interactions, more status effects — because the player has time to reason through them.

**Dominant aesthetic: Puzzle-like deliberation.** The satisfying turn-based moment is the elegant solution — the sequence of moves that, once seen, feels inevitable, like a chess tactic. This is why turn-based strategy players often "replay" turns mentally after executing them: they are savoring the click of pieces fitting together.

**The one mechanic it cannot live without:** The turn. Remove it and you have an RTS. The turn is not just a pacing mechanism; it is what makes the game a space for deliberation rather than reflex.

---

### Strategy: 4X

**Core loop:** Explore unknowns → expand territory → exploit resources → exterminate rivals → repeat across a very long game session.

The 4X genre (*Civilization*, *Endless Space*, *Stellaris*) is the most macro of strategy games. A single session can span hours or days. The player manages an entire civilization or empire across epochs, making decisions at a scale that dwarfs the individual unit tactics of an RTS or turn-based game.

**Dominant aesthetic: Historical sweep and systemic satisfaction.** The 4X player is drawn to the feeling of watching a civilization rise — of seeing the technology tree advance, of watching cities grow from hamlets to metropolises, of observing the diplomatic web tighten across centuries. The emotional payoff is the sense of authoring a history.

**Balance concerns:** The "runaway leader" problem is 4X's most persistent design challenge. A player who gets an early advantage in territory or resources tends to compound that advantage (more territory → more resources → stronger military → more territory), producing a game state that is effectively decided long before it ends, forcing players to continue an unenjoyable march to a predetermined conclusion. Solutions include catching-up mechanics (barbarian pressure on strong civilizations), coalition AI, and the "just one more turn" tension of strategic deadlines.

**The one mechanic it cannot live without:** Exploration of an unknown map. The 4X without a fog of war and an unexplored world loses the "explore" phase entirely and degrades into a pure optimization exercise. The unknown is what makes early decisions feel consequential rather than merely efficient.

---

### Roguelike and Roguelite

**Classic roguelike core loop:** Enter procedurally generated dungeon floor → make decisions under resource pressure → face consequences permanently → die → start a new run from scratch.

The roguelike is named for *Rogue* (1980), a dungeon crawler with turn-based movement, procedural generation, and permadeath. These three properties are not independent — they reinforce each other. Permadeath is only tolerable because procedural generation means no two runs are identical, so losing does not force you to replay identical content. Procedural generation creates interesting decisions precisely because permadeath makes those decisions matter.

**Dominant aesthetic: Tense decision-making under mortality.** The classic roguelike's aesthetic is pressure. Every resource decision — do I spend this healing potion now or save it? — carries weight because you cannot take it back. The run is a series of non-reversible choices, each of which closes doors and opens others.

**The roguelite:** The term "roguelite" (popularized by *Rogue Legacy*, *Dead Cells*, *Hades*) describes games that inherit roguelike structure but soften permadeath. Most roguelites allow some form of persistent progression between runs — permanent upgrades purchased with currency earned in failed runs, unlocked characters, or story revelations. This dramatically lowers the barrier to entry while preserving the run structure. The tradeoff: the existential weight of each run diminishes proportionally to how much progress persists. *Hades* navigates this by making story revelations the persistent progression, so even a failed run advances the narrative — the permadeath feels less punishing because you always "got something."

**The one mechanic roguelikes cannot live without:** Permadeath. The genre can compromise on procedural generation (hand-crafted runs with roguelite elements exist) and on turn-based movement (real-time roguelikes like *Spelunky* are well-established). But strip permadeath entirely and you no longer have a roguelike — you have an action game with random level layouts. The death-and-restart is what makes every decision feel real.

**Dominant balance concern:** Run variance. A run that is "broken" (an overpowered build that trivializes all content) removes the tension that makes the genre compelling. A run that is "dead on arrival" (the random elements combined in a way that offers no viable path forward) feels unfair. The designer must tune the combinatorial space so that most runs feel both challenging and viable, while occasional exceptional runs (very strong or very weak) are rare enough to feel like special events rather than the norm.

---

### Puzzle

**Core loop:** Observe initial state → hypothesize a solution → test the hypothesis → observe the result → refine or try a different hypothesis → reach the solution state.

The puzzle game is the most cognitively transparent genre: the game presents a problem, you solve it, you move on. This simplicity is deceptive. Great puzzle design is extraordinarily difficult because the puzzle must be exactly at the player's current capability: too easy and it is trivial, too hard and it produces frustration rather than revelation.

**Dominant aesthetic: The "aha" moment.** Everything in puzzle design is aimed at a single emotional payoff: the click of recognition when the solution becomes apparent. This moment is so powerful that players will tolerate extreme frustration to reach it. The "aha" is worth the struggle precisely *because* of the struggle; a puzzle that is immediately obvious produces no satisfaction. This is why puzzle games should never show the solution before the player has genuinely attempted to find it — the shortcut destroys the only thing the genre is selling.

**Progression architecture:** Conceptual, not numerical. Puzzle games unlock harder or more complex puzzles, not stronger characters. The progression is the player's own mental model becoming more sophisticated. *Portal* teaches players to think in portals through a precisely ordered curriculum; by the end, the player can solve puzzles the tutorial never explicitly taught because they have internalized the system's logic.

**Balance concerns:** The "leap of logic" problem. A puzzle that requires the player to make an intuitive leap the design did not set up is not a hard puzzle — it is a bad puzzle. Hard puzzles present all necessary information and require the player to combine it in non-obvious ways. Bad puzzles withhold information or require knowledge not available in the game world. Playtesting every puzzle with naive players is the only reliable way to distinguish between the two, because the designer always knows the solution and cannot see the puzzle fresh.

**The one mechanic it cannot live without:** A consistent rule system. A puzzle where anything can happen is not a puzzle — it is a guessing game. The player must be able to learn the rules, trust them, and apply them. When rules are violated (even slightly inconsistently), the player loses the ability to reason about the puzzle and retreats to trial-and-error. The rule system is the puzzle's ground truth.

---

### Simulation and Sandbox

**Core loop (simulation):** Set initial conditions → observe emergent behavior → adjust conditions → observe new behavior → repeat indefinitely.

**Core loop (sandbox):** Acquire resources → build/create something → observe it function (or fail) → refine the creation → acquire more resources → repeat.

These two genres are grouped because they share a design philosophy: **open-ended systemic play without a mandated goal**. The simulation game (*Cities: Skylines*, *Planet Zoo*, *Dwarf Fortress*) provides a system and asks players to manage it. The sandbox game (*Minecraft*, *Terraria*, *Garry's Mod*) provides materials and tools and asks players to make something. In both cases, the "win condition" is whatever the player decides it is.

**Dominant aesthetic (simulation): Systemic understanding and mastery.** The *Cities: Skylines* player is not trying to beat the game — they are trying to understand how a city works well enough to build one they are proud of. The satisfaction is competence at the simulation: understanding the traffic model well enough to prevent gridlock, understanding the economic model well enough to stay solvent.

**Dominant aesthetic (sandbox): Creative expression.** The *Minecraft* player builds things. The satisfaction is externalizing a mental image into a functional game object — a house, a farm, a redstone computer. The game's systems are materials for the creative act.

**Balance concerns for simulation:** Depth versus transparency. A simulation that is too opaque (where the consequences of decisions are unclear) is frustrating. A simulation that is too transparent (where the optimal strategy is obvious) is boring. The designer must create emergent complexity that rewards deeper understanding without making that understanding a prerequisite for enjoying the game.

**Balance concerns for sandbox:** Content pacing. A sandbox that gives players everything immediately removes the creative tension of scarcity. *Minecraft*'s progression from wood to stone to iron to diamond is not about difficulty — it is about pacing the introduction of new creative possibilities so the player's toolkit expands at roughly the same rate as their architectural ambitions.

**The one mechanic simulation cannot live without:** Systemic interdependence. Remove it — make each city district fully independent of every other — and the simulation collapses into a series of isolated mini-games. The city must *breathe* as a whole: residential demand drives commercial growth drives industrial supply drives traffic drives road design decisions. The interdependence is the simulation.

**The one mechanic sandbox cannot live without:** Player-authored change to the world state. A game where you explore but cannot build, farm, or alter the landscape is an adventure game. The sandbox requires that the player's actions leave lasting, visible marks on the world.

---

### The Cost of Violating Expectations

Genre expectations function like a social contract: they are implicit, but breaking them incurs a real cost. That cost is not always fatal, but it must be paid. The payment comes in one of three forms:

1. **Earning it with something better.** *Disco Elysium* removed most combat from an RPG but replaced it with richer character expression. *Outer Wilds* removed the typical open-world progression (no upgrades, no power increase) but replaced it with pure knowledge accumulation. The violation is forgiven because the replacement is demonstrably better at producing the aesthetic the player came for.

2. **Positioning the game as a hybrid.** Games that borrow from multiple genres and signal that hybridity up front (the action-RPG, the shooter-RPG) negotiate a new contract rather than breaking an existing one. Players who buy *Borderlands* know they are getting a shooter with RPG progression; they are not disappointed that it is not purely one or the other.

3. **Accepting audience contraction.** Some genre violations are creative choices that narrow the audience. *Dwarf Fortress* violates nearly every simulation convention in the name of depth and emergent complexity. It has a devoted and small audience that prizes exactly those violations. The designers did not try to win back the mainstream — they accepted the tradeoff.

What is never acceptable is violating genre expectations *accidentally* — building what you think is a roguelike but releasing what is actually a procedural adventure game, or calling something a puzzle game when it is really a narrative walking sim. Players who bought the promise and received something else are not just disappointed; they feel deceived.

---

## The Workflow (copy this)

Use this procedure whenever you are analyzing an unfamiliar game's genre identity or designing within a genre:

1. **Name the genre and its closest sub-genre.** Be as specific as possible. "Shooter" is too broad. "Hero shooter with battle pass progression and 5v5 team format" is useful.

2. **State the core loop in one sentence.** The sentence must describe the atomic cycle of player action and game response. If you need more than one sentence, you have described a nested loop — find the innermost one first.

3. **State the dominant aesthetic.** Not the visual style. The emotional payoff the design is optimized for. Use a noun phrase: "mastery," "systemic satisfaction," "tense decision-making under mortality," "creative expression," "the aha moment."

4. **Identify the load-bearing mechanic.** Ask: "If I removed this one mechanic, would the game still be recognizable as this genre?" Work through your candidates until only one is left.

5. **List three genre conventions the game upholds.** These are the implicit promises it is keeping.

6. **List any conventions it violates.** For each violation, ask: "What did the game offer in place of the convention? Is that replacement better, equal, or worse at producing the dominant aesthetic?"

7. **Identify the genre's primary balance concern.** Every genre has one recurring tension that its designers fight constantly. Name it.

8. **Note the sub-genre.** Which variant of the genre is this? What does the sub-genre add or remove compared to the parent?

Run this procedure for every game you study seriously. After ten games, the framework will be automatic.

---

## Produce the Artifact

The lesson handle asks you to: **For four different genres, state the core loop, the dominant aesthetic, and the one mechanic the genre genuinely cannot live without.**

Here is how to produce this artifact reliably:

**Step 1: Choose four genres that differ as much as possible.** Do not pick "FPS and twin-stick shooter" — they are too close. Pick across the major categories: one action genre (platformer or shooter), one strategy genre (RTS, turn-based, or 4X), one RPG or roguelike, and one simulation or puzzle game. Diversity of example proves breadth of understanding.

**Step 2: For each genre, write out three things in order:**
- Core loop (one sentence, action → response → action)
- Dominant aesthetic (one noun phrase or short clause)
- The load-bearing mechanic (one mechanic, with a brief justification of why removing it collapses the genre)

**Step 3: Test yourself on the justification.** Do not just state the mechanic — explain what breaks if it is removed. "The jump, because a platformer without jumping is a walking simulator" is a complete answer. "The jump" alone is not.

**An example of a complete, correct artifact:**

*Platformer:* Core loop — navigate geometry by executing precise jumps, fail or succeed instantly, retry or advance. Dominant aesthetic — mastery; the satisfaction of a difficult section flowing effortlessly after practice. Load-bearing mechanic — the jump; remove it and spatial navigation loses its decision points and fails-states entirely.

*4X strategy:* Core loop — explore unknown map, expand territory, exploit resources for production, and exterminate or diplomatically neutralize rivals across a session of many turns. Dominant aesthetic — historical sweep; the feeling of authoring a civilization's rise. Load-bearing mechanic — the unknown map; without a fog of war and unexplored territory the "explore" phase vanishes, early decisions become pure optimization, and the narrative arc of discovery disappears.

*Roguelike:* Core loop — make decisions under resource pressure in a procedurally generated run, die, and begin a new run with no carry-over. Dominant aesthetic — tense decision-making under mortality; the weight of non-reversible choices. Load-bearing mechanic — permadeath; strip it and every decision loses its stakes, reducing the run to an action game with random level layouts.

*Puzzle:* Core loop — observe a problem state, hypothesize a solution, test it, refine based on the result, and reach the solution state. Dominant aesthetic — the aha moment; the click of recognition when a non-obvious solution becomes apparent. Load-bearing mechanic — a consistent rule system; without it the player cannot reason and must guess, destroying the satisfaction of deduction.

When you can produce four entries like these, unprompted, for any four genres in under five minutes, the artifact is owned.

---

## Pitfalls

1. **Confusing visual style with genre.** You say "it looks like a retro platformer so it plays like a retro platformer." Games routinely use one genre's visual language while playing as another (*Blasphemous* looks like a side-scroller but plays as a Metroidvania).
*Fix:* Always identify genre from mechanics, not aesthetics. Ask "what does the player actually do every second?" before categorizing.

2. **Naming a genre too broadly.** "It's an RPG" tells you almost nothing about design decisions, balance concerns, or player expectations. Every design conversation that follows will be imprecise.
*Fix:* Always add the sub-genre qualifier. "Action RPG with Diablo-style ARPG loot loop" gives you a concrete set of expectations to work with.

3. **Identifying the most complex mechanic as the load-bearing one.** The load-bearing mechanic is usually simple. The jump is simpler than the dash. The turn is simpler than the action-points system built on top of it.
*Fix:* Ask "what is the single most primitive mechanic in this game?" then test whether its removal collapses the genre identity.

4. **Violating a genre convention without earning it.** You want to make a "fresh take" on the RPG and remove the stat system. The result feels like an adventure game. Players who wanted an RPG feel cheated.
*Fix:* Before removing any convention, articulate clearly what you are offering in its place. Is the replacement better, equal, or just different? Different is not enough; you must offer something the player will value as much or more.

5. **Treating the dominant aesthetic as decorative.** You design for a "mastery" aesthetic but keep adding content that circumvents mastery (aim assists, infinite lives, skip-level options) without understanding that each accommodation erodes the core emotional payoff.
*Fix:* Every design decision should be tested against the dominant aesthetic. Ask: "Does this feature strengthen or weaken the emotional payoff the genre promises?"

6. **Confusing roguelike and roguelite.** You call your game a roguelike to attract that audience, but persistent progression between runs makes it a roguelite. Players who wanted true permadeath are disappointed; players who wanted roguelite are confused by your marketing.
*Fix:* Use the terms precisely. If any meaningful progress persists between runs, the game is a roguelite. Market it as such.

7. **Ignoring the genre's primary balance concern.** Every genre has a well-known recurring balance problem. You design your RTS without understanding the economy-vs-rush tension and ship a game where rushing always wins, poisoning the competitive scene immediately.
*Fix:* Before designing within a genre, research and internalize its primary balance concern. This is the problem the genre's most sophisticated games have already partially solved; learn from their solutions.

---

## Terms Used

- **Genre:** A category of games sharing structural design patterns — core loop, aesthetic, and conventions — that represent accumulated solutions to recurring design problems and constitute an implicit contract with players.
- **Core loop:** The innermost, repeating cycle of player action and game response that everything else in the design is built around or between.
- **Dominant aesthetic:** The primary emotional tone or experiential payoff the design is optimized to produce, independent of visual art style.
- **Load-bearing mechanic:** The single mechanic whose removal would collapse the genre's identity; the indispensable structural element.
- **Genre convention:** An implicit promise the genre makes to players based on accumulated design history; a pattern so consistent that deviating from it requires justification.
- **Roguelike:** A genre descended from *Rogue* (1980), defined by procedural generation, turn-based movement, and true permadeath (no progress persists between runs).
- **Roguelite:** A genre that inherits roguelike run structure but allows some form of persistent progression between runs, reducing the existential weight of permadeath.
- **4X:** A strategy sub-genre defined by four phases — Explore, Expand, Exploit, Exterminate — played out over a single long session at civilizational or empire scale.
- **RTS (real-time strategy):** A strategy genre played without turns; all players act simultaneously, rewarding faster thinking and multitasking over deeper deliberation.
- **Fog of war:** A visual mechanic obscuring unexplored or unobserved areas of the map; central to the 4X "explore" phase and common in RTS games.
- **Power curve:** The rate at which a player's capability grows relative to the challenge the game presents; a flat power curve produces stagnation, a steep curve produces the feeling of becoming unstoppable.
- **Metroidvania:** A platformer sub-genre combining Mario-style spatial navigation with gated progression (abilities or power levels unlock previously inaccessible areas), named for *Metroid* and *Castlevania: Symphony of the Night*.
- **Permadeath:** A mechanic whereby character death is permanent and the player must restart from scratch; the defining mechanic of the roguelike.
- **Aha moment:** The moment of recognition when a puzzle's solution becomes apparent; the primary emotional payoff of puzzle design.
- **Runaway leader problem:** A balance failure in strategy games where an early advantage compounds into an insurmountable lead long before the game ends.
- **Macro (RTS):** Economy management at the strategic level — building production, expanding bases, managing resource income.
- **Micro (RTS):** Precise unit control during combat — positioning, focus-fire, retreating damaged units before they die.
- **Coyote time:** A grace period in platformers allowing the player to jump slightly after walking off a ledge, preventing frustrating "I was right on the edge" deaths.
- **Jump buffering:** Accepting a jump input slightly before the player lands, so that jumps queued in mid-air execute immediately on landing rather than being missed.
- **Twin-stick shooter:** A shooter genre defined by independent control of movement (one stick/input) and aiming (a second stick/input), played from a top-down or isometric perspective.

---

## Going Deeper

**Before the next rung, practice these:**

1. Play one game from at least five different genres on this tour for long enough to identify its core loop, dominant aesthetic, and load-bearing mechanic yourself — without reading reviews first. Compare your analysis to critical analyses afterward.

2. Find a game that is deliberately genre-hybridizing — something like *Into the Breach* (turn-based strategy × puzzle), *Hades* (roguelite × action × narrative RPG), or *Dusk* (arena shooter × immersive sim aesthetics). Write out which genre conventions from each parent it keeps, which it discards, and what it offers in place of the discarded ones.

3. For any genre on this list, design a mechanic that violates a core convention and articulate a compelling reason why your replacement is better at producing the dominant aesthetic. Do this on paper, not in an engine. The thinking is the exercise.

4. Read the design postmortems for at least one game in each of your four chosen genres. Game Developer (now archived) and GDC Vault are the canonical sources. Postmortems reveal what the team thought was going well and what was going wrong — which almost always maps directly onto the genre's structural tensions.

**Bridging to the next rung:**

Throughout this lesson, a word has appeared repeatedly that deserves its own dedicated study: *emergent*. The simulation genre's appeal is emergent behavior — systemic interdependence producing outcomes no individual rule predicted. The roguelike's run diversity emerges from the combinatorial space of item interactions. The 4X's diplomatic web emerges from AI factions pursuing independent goals. The RTS meta emerges from the interaction of dozens of unit types across thousands of competitive matches.

In Rung 9, we will make emergence the central subject rather than a side note. You will learn what emergence actually is — not a vague word for "interesting complexity" but a specific engineering phenomenon with measurable properties — and you will learn to design for it intentionally rather than hoping it shows up. That means understanding feedback loops, state spaces, interdependent systems, and the difference between complexity that rewards exploration and complexity that merely produces confusion. Everything in this genre tour has been building toward that: now that you know what each genre promises its players, you are ready to understand the systemic machinery that delivers on those promises at the deepest level.
