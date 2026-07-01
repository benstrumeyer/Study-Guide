# Game Design & Genres — Mechanics, Loops, and Categories

## The CONCEPTS Ladder

This ladder maps the terrain from zero to mastery across game design and genre analysis. Each rung names a cluster of ideas, pairs it with a proof artifact (the "handle") that shows you have internalized the cluster, and points to the matching lesson in this series. The rungs build on each other: vocabulary established early becomes load-bearing later, and the craft decisions at the top are uninterpretable without the foundations below. You cannot skip rungs.

---

## Rung 1 · [Beginner] What A Game Actually Is

**Concept cluster:** Formal elements — players, rules, goals, resources, conflict, and boundaries — constitute the skeleton of any game. The magic circle (Huizinga's term, popularized by Salen & Zimmerman in *Rules of Play*) names the boundary that separates the game world from ordinary life and makes its rules binding by consent. Play is broader than game; a game narrows play into a structured contest with defined goal states, win/loss conditions, and voluntary participation. The payoff is fun, which is an emergent outcome of interesting decisions rather than a feature you can bolt on.

Before you can talk about loops, genres, or balance, you need a shared vocabulary for what you are examining. Knowing the formal elements lets you decompose any game into its components and ask the productive question — where does the player actually make a meaningful, interesting decision? — without which design feedback collapses into vague impressions. A game that offers no real choices is an animation; a game whose choices are always obvious is a chore. Locating where genuine decisions live exposes both what a game is doing well and where it is hollow. That question of what the player is doing moment-to-moment is precisely what the next rung answers. See **L1**.

**Handle:** Take any game you know and break it on paper into its formal elements — rules, goals, conflict, and the choices it offers — then point to where its genuinely interesting decisions live.

---

## Rung 2 · [Beginner] The Verb At The Center

**Concept cluster:** The MDA framework (Hunicke, LeBlanc, Zubek, 2004) divides a game into Mechanics (the rules and data structures), Dynamics (the runtime behavior that emerges when players interact with mechanics), and Aesthetics (the targeted emotional experience — fun, fellowship, fantasy, narrative, discovery, expression, challenge, sensation, submission). The core verb or core mechanic is the single action the game is fundamentally built around: Mario *jumps*, Tetris *rotates and places*, Dark Souls *reads an attack and responds*. The direction of MDA is asymmetric: designers author left-to-right (mechanics → dynamics → aesthetics) but players experience right-to-left (they feel the aesthetic, then notice the dynamics, and rarely inspect the mechanics directly).

MDA gives you a precise language for design conversations that otherwise stay stuck at the level of vague feeling. When a game "feels bad," MDA lets you locate the problem: is the mechanic itself flawed, does the runtime behavior (dynamics) drift from intention, or is the target aesthetic simply misconceived? Tracing the core verb through to its felt aesthetic is the first full use of the framework and prepares you to think about the engine that makes the verb worth repeating hundreds of times — the core loop. See **L2**.

**Handle:** Name the core verb of three different games, then for one of them trace how its mechanics produce emergent dynamics that produce a specific felt aesthetic.

---

## Rung 3 · [Novice] The Core Gameplay Loop

**Concept cluster:** The core or primary loop is the repeating action-feedback-consequence-decision cycle that sits at the heart of moment-to-moment play. It is not a diagram of the whole game; it is the ~30-second (give or take) unit of engagement the player runs over and over. Games nest loops: the micro loop (single action), the core loop (one run or encounter), and macro loops (session, campaign, progression arc) wrap each other. Loop legibility matters — the player must be able to build a mental model of what they are doing and why, or the repetition becomes noise. Crucially, the loop must remain engaging under repetition: if it wears out in ten minutes, no amount of content will save the game.

Understanding the core loop as a live cycle — not a static description — is the pivot from "what is this game?" to "why do I keep playing it?" Every engagement question downstream (why does this feel satisfying, why do players grind, why does retention drop at week two) traces back to the loop. The gap this rung exposes is the felt quality of running the loop second to second: actions fire but do they land? That is the domain of game feel, which the next rung fills in. See **L3**.

**Handle:** Diagram the core loop of a game in four to six steps and explain, for each step, what pulls the player into running it again.

---

## Rung 4 · [Novice] Game Feel And Juice

**Concept cluster:** Game feel (Steve Swink, *Game Feel*, 2008) is the tactile, kinesthetic quality of controlling a virtual object in real time — the sensation of input responsiveness, control mapping, and the felt link between player action and avatar response. Input latency, even a few frames, breaks the body-to-avatar illusion. Layered feedback — visual effects, sound design, haptic rumble — reinforces each action. "Juice" (Petri Purho's "Juice it or Lose it" talk, 2012) extends this to every layer of expressive feedback you can stack on a simple state change: screen shake, particle bursts, easing curves, squash-and-stretch, camera punch. Forgiveness features like coyote time (a short window after walking off a ledge where a jump still registers) and input buffering (storing a pressed input for a few frames) are also game feel — they smooth the gap between player intention and system response. Game feel is independent of content: a sword swing can feel incredible in an otherwise thin game, or dead in a richly designed one.

Feel is why two games with identical rules can feel radically different to play, and why the quality of the core loop is inseparable from the texture of its feedback. Designers who skip feel produce loops that are technically sound but no one wants to run. This rung explains the second-to-second satisfaction that makes a loop worth repeating, and hands off to the harder question: what keeps players coming back across hours and days, not just seconds? That is the job of progression and motivation. See **L4**.

**Handle:** Take one small action — a jump or a single shot — and list every layer of feel and juice that turns a raw state change into a moment that feels satisfying.

---

## Rung 5 · [Intermediate] Progression, Rewards, And Motivation

**Concept cluster:** Games nest short-, mid-, and long-term loops around the core loop to sustain engagement over time. Progression systems — XP and leveling, gear tiers, skill trees, unlocks, story chapters — are the architecture of the long arc. Reward schedules determine when and how rewards land: fixed schedules are predictable and build routine; variable schedules (the slot-machine pull) are far more psychologically compelling and carry ethical weight. Intrinsic motivation (doing something because it is inherently satisfying — autonomy, competence, relatedness, per Deci & Ryan's Self-Determination Theory) is more durable than extrinsic motivation (doing something for the reward). Csikszentmihalyi's flow channel describes the band between boredom and anxiety where engagement is optimal — challenge must keep pace with skill. Bartle's player types (Achiever, Explorer, Socializer, Killer) are a crude but useful first cut at segmenting motivation; more nuanced modern models (Quantic Foundry's Gamer Motivation Model, Yee's work) refine it. Compulsion loops — designs that exploit variable reward schedules in ways that override player agency — sit at the ethical edge of this cluster.

Knowing why players stay (not just what they are doing) is what separates systemic design from content production. A game that feels great but offers no motivational arc loses players when the novelty wears off. This rung also raises the tuning problem: if you add too much reward, the game becomes trivial and hollow; too little, and it frustrates. The discipline of making systems fair and well-tuned is exactly what the next rung covers. See **L5**.

**Handle:** Map the short-, mid-, and long-term reward loops of a game you know and label which player motivation each loop is reaching for.

---

## Rung 6 · [Intermediate] Balancing And Economies

**Concept cluster:** Balance is the discipline of making a game fair, engaging, and free of dominant strategies that collapse meaningful choice. Difficulty curves pace challenge against player skill growth — too flat and the game bores, too steep and it discourages. Symmetric balance (equal sides) differs from asymmetric balance (different sides equally viable), which is harder to achieve and richer when it works. Randomness splits into input randomness (die roll before decision, e.g. drawing a card) and output randomness (die roll after decision, e.g. a hit chance), with very different player-experience implications. Feedback loops are structural: positive feedback (success begets more success — snowballing) accelerates outcomes and can end games early; negative feedback (rubber-banding — the leader is disadvantaged) keeps races close. Resource economies have sources (where resources enter) and sinks (where they leave), with faucets and drains as the flow controls; an economy that produces more than it consumes inflates and trivializes over time. Tuning numbers is iterative: start with rough estimates, playtest, and adjust specific levers rather than rewriting systems wholesale.

Balance is invisible when it works — players just feel the game is fair — and catastrophically visible when it doesn't. A dominant strategy is a design failure: it means one correct answer exists and all others are traps, which collapses the interesting decision space the game was built around. Understanding economies and feedback loops lets you intervene precisely rather than thrashing numbers. With systems balanced and tuned, the next challenge is placing those systems into actual spaces and sequences — the domain of level and encounter design. See **L6**.

**Handle:** Find a dominant strategy or balance flaw in a game and propose one specific lever — a number, a feedback loop, a randomness change — that fixes it without breaking everything else.

---

## Rung 7 · [Advanced] Level And Encounter Design

**Concept cluster:** Level design is the art of placing mechanics, resources, enemies, and affordances into spatial and temporal arrangements that teach, pace, and challenge the player. Good levels teach through play — the classic Nintendo "introduce in safety, then complicate" pattern from *Super Mario Bros.* — rather than through text prompts. Affordances and signposting guide the player's eye and body without explicit instruction (a bright object invites interaction, a wide corridor invites forward movement). Sightlines control what the player sees before they commit. Critical paths are distinguished from optional spaces, and gating — holding a new mechanic or area behind a prerequisite — sequences the player's learning arc. Pacing alternates tension and release across encounters and across a whole level: a gauntlet followed by a safe room followed by a boss is a rhythm, not a accident. Encounter design within a level choreographs enemy placement, resource availability, and spatial constraints to produce a specific challenge type.

Level design is where all prior knowledge becomes concrete and spatial — this is where the player actually meets the game. A well-designed level makes the rules legible, the challenge fair, and the journey memorable without a word of explanation. A poorly designed level undoes every good systemic decision upstream. Having mastered how to put one genre's systems into space, the next rung steps back to survey how different genres have each solved the same set of problems with radically different conventions. See **L7**.

**Handle:** Sketch the opening level of a game and annotate how it teaches the core verb, paces the challenge, and guides the player without relying on text.

---

## Rung 8 · [Advanced] The Genre Tour

**Concept cluster:** A genre is an accumulated set of design solutions and a contract of player expectations. Players come to a platformer expecting a jump that feels good; to an FPS expecting responsive shooting and clear spatial information; to a 4X expecting empire-scale decisions and long time horizons. Violating genre expectations is a risk — it can alienate the audience that came for the familiar or delight the player who wants something fresh, but it requires conscious intent. Each genre has a signature core loop, dominant aesthetic, progression logic, and characteristic balance concerns: the platformer trades on movement feel and spatial puzzle; the twin-stick shooter on threat reading and resource management under pressure; the RPG on narrative investment and build diversity; the RTS on multi-unit coordination and economic management; the turn-based strategy on deliberate planning; the 4X on asymmetric empire-building at scale; the roguelike on permadeath and emergent run variety; the roguelite on persistent unlocks and gradual power accumulation; the puzzle game on insight and the "aha" moment; the simulation and sandbox on player-authored goals and creative expression. Sub-genres further subdivide: soulslike, immersive sim, auto-battler, deck-builder, metroidvania each carry their own conventions.

The genre tour synthesizes every prior rung into a comparative map: you can now read why each genre is built the way it is, which of its conventions are load-bearing and which are historical accidents, and what it would cost to break them. It also points toward the question that expert-level design wrestles with — what happens when you combine or transcend genre conventions by designing at the level of interacting systems? See **L8**.

**Handle:** For four different genres, state the core loop, the dominant aesthetic, and the one mechanic the genre genuinely cannot live without.

---

## Rung 9 · [Expert] Systems And Emergence

**Concept cluster:** Systemic design places consistent, interacting rules into a world and lets player behavior generate situations the designer never scripted. This contrasts with scripted design, which sequences predetermined events. Emergent gameplay arises when two or more mechanics interact in ways that produce richer situations than either produces alone — the canonical example is physics plus fire plus wind in *Breath of the Wild*, where each rule is simple but their intersections are vast. Orthogonal mechanics (each does something the others cannot) maximize expressive combination without redundancy. Depth is distinct from complexity: a deep game has many interesting situations arising from few rules; a merely complex game has many rules that produce predictable outcomes. Combinatorial and second-order play — the space of "what happens if I do this unusual thing" — is where the most memorable player stories come from. Elegant game design finds the minimal rule set that produces maximal interesting play. Genre hybridization is often systemic recombination: the deck-builder roguelite works because deckbuilding's construction loop and roguelite's run structure are orthogonal systems whose interaction creates a new kind of depth. Systemic readability — the player's ability to understand and predict how rules interact — is the discipline that keeps emergence from becoming confusion.

This is the rung where design shifts from craft execution to design thinking: not "how do I implement this mechanic" but "what interactions will this create, and are those interactions interesting or just complicated?" Reaching this level means you can evaluate a system not just for what it does in isolation but for what it enables in combination. The final rung unites this systemic thinking with the full practice of making a coherent, playtested game. See **L9**.

**Handle:** Take two simple mechanics and design a third interaction between them that yields emergent depth — more interesting situations — rather than just more complexity.

---

## Rung 10 · [Master] Designing The Whole Experience

**Concept cluster:** Design pillars are the two to four values that define what a game is for and that every design decision is measured against — not marketing copy, but working constraints ("always reward curiosity," "no action should feel wasted"). The prototyping and iteration loop is the core practice of professional game design: make the smallest version of an idea that can be played, play it, learn something, change one thing, repeat. Playtesting is a skill: observing what players actually do (behavior) is more reliable than listening to what they say they want (stated preference). Scope and constraint-driven design produces more coherent games than unconstrained ambition — constraints force prioritization, and prioritization forces clarity. At the master level, the job is coherence: feel, core loop, progression, balance, level design, genre conventions, and systemic depth must all pull in the same direction. Knowing when to follow genre convention and when to break it requires both taste and evidence. Cutting features — killing things that are good but not right for this game — is as important as building them. The final judgment is designerly taste: not a fixed rulebook but a calibrated sense of what serves the experience and what clutters it.

This rung does not add new technical knowledge on top of the prior nine; it unifies them under vision, judgment, and process. A designer who can state their pillars, prototype and test quickly, read playtesters accurately, scope ruthlessly, and make every system cohere into one experience has completed the climb from naming what a game is to building one that is whole and well. See **L10**.

**Handle:** Define the design pillars for an original game and show how one concrete choice in feel, loop, progression, balance, level design, genre, and systems each flows directly from those pillars.
