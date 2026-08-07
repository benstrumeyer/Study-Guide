# Game Design & Genres: Mechanics, Loops, and Categories — The Complete Mini-Course

This is a self-contained course on how games actually work: what makes something a game rather than a toy, why one action can feel electric while an identical action in another game feels dead, why players keep coming back, how designers keep games fair, how space itself teaches players without a word of text, why genres exist and what each one cannot survive without, how emergent depth is engineered on purpose, and finally how a master designer holds all of that together as one coherent vision.

By the end you will be able to: break any game into its formal parts and find where its real decisions live; trace a mechanic through to the feeling it produces; diagram a core loop and explain why it survives thousands of repetitions; dissect why an action feels satisfying frame-by-frame; map the reward structures that keep players hooked (and know where that shades into exploitation); diagnose and fix balance problems with a single precise lever; read a level as a silent teacher; give a fluent tour of the major genres and name what each cannot live without; design mechanic interactions that produce emergent depth instead of just more stuff to track; and articulate design pillars that keep an entire game pointed at one vision.

**How to use this lesson**: The ten levels build strictly on each other — vocabulary from early levels is load-bearing later, so read in order the first time. After that, use it as a reference: jump to any level, and use the "Prove it" prompt at the end of each as a way to test yourself out loud, especially useful for the voice back-and-forth this lesson is meant for.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Decompose any game into formal elements and locate its genuinely interesting decisions |
| 2 | Beginner | Name a game's core verb and trace mechanics → dynamics → aesthetics (MDA) |
| 3 | Novice | Diagram the core gameplay loop and explain why it survives repetition |
| 4 | Novice | Decompose game feel and juice — why identical rules can feel radically different |
| 5 | Intermediate | Map short/mid/long reward loops and the psychology of motivation |
| 6 | Intermediate | Diagnose balance flaws — difficulty, randomness, feedback loops, economies |
| 7 | Advanced | Design levels and encounters that teach, pace, and guide without text |
| 8 | Advanced | Give a fluent tour of major genres — loop, aesthetic, load-bearing mechanic |
| 9 | Expert | Design emergent depth from mechanic interactions, not just added complexity |
| 10 | Master | Define design pillars and show coherence across every layer of a whole game |

---

## Level 1 — What A Game Actually Is

**Capability:** You can name any game's formal elements out loud — players, goals, rules, resources, conflict, boundaries — and locate where its genuinely interesting decisions live, versus where a choice only looks like one.

**Concepts in this cluster:** formal elements (players, goals, rules, resources, conflict, boundaries), play vs. game, the magic circle, voluntary participation, meaningful/interesting decisions, win and loss conditions, fun as emergent outcome.

**Teaching**

Play is broad, voluntary, intrinsically motivated activity with no defined endpoint. A **game** narrows play by adding formal structure: a goal, explicit rules, and conflict that makes reaching the goal non-trivial. The **formal elements** are the skeleton every game shares: **players** (count and relationship — competitive, cooperative, solo against the system), **goals** (layered as immediate, short-term, and long-term destinations that give rules their purpose), **rules** (which both *enable* and *restrict* — the restriction that you can only carry six items is what forces a decision, not bureaucracy standing in the way of one), **resources** (anything trackable that can be gained, spent, or lost — physical, positional, or informational, and the moment you introduce one you create a tradeoff around it), **conflict** (the obstacle — adversarial, environmental, or systemic — that makes the goal non-trivial), and **boundaries** (what's inside the game versus outside it, including social norms like not looking up a crossword answer).

Johan Huizinga's **magic circle** names the invisible boundary separating game-space from ordinary life: inside it, losing a chess piece stings in a way that has no material stake, because the rules and goals are *real* inside the circle even though they're arbitrary outside it. The circle must be earned through onboarding and feedback — players don't automatically care about your stakes. **Voluntary participation** is what makes the circle work at all: players can leave any time, so a game's job at every moment is to be more rewarding than not playing, and coercive monetization (FOMO, sunk-cost pressure) is a violation of the circle, not just bad ethics.

The single most important reframe for a beginner: an **interesting decision** (Sid Meier's "a game is a series of interesting decisions") has three properties — it is **non-obvious** (no immediately correct answer), **meaningful** (the outcome actually changes the game state), and **contextual** (the right answer depends on circumstances, not a fixed rule). Tetris's decision of when to spend your long piece is interesting because it depends on stack height, queue, and risk tolerance. A game where pressing A always wins is technically a decision but not an interesting one. Crucially, interesting decisions are relative to player knowledge — Tic-Tac-Toe has a solved optimal strategy, so for an expert it has *zero* interesting decisions left, even though a child finds it engaging. Depth is judged against the player's current knowledge, not in the abstract.

Every game needs **win and loss conditions** that are coherent with its rules — rules should feel like they're in service of the goal, not arbitrary obstacles to it. Loss deserves as much design attention as winning: a loss that arrives from accumulated decisions feels fair even when it stings; a loss that arrives from bad luck or unexplained rules feels cheap.

Finally: **fun is not a feature you bolt on.** It's an emergent property of a system that creates challenge matched to skill, real agency, clear feedback, and reachable closure. You can't add fun by adding more content — content doesn't create fun, structure does.

**Prove it:** Take any game you know and break it on paper into formal elements — rules, goals, conflict, choices — then point to where its genuinely interesting decisions live.

---

## Level 2 — The Verb At The Center

**Capability:** You can name the core verb of almost any game and trace how its mechanics produce dynamics that produce a targeted aesthetic, using the MDA framework.

**Concepts in this cluster:** MDA framework (mechanics, dynamics, aesthetics), the asymmetric direction of MDA, the core verb / core mechanic, emergent behavior, the eight MDA aesthetic categories.

**Teaching**

The **MDA framework** (Hunicke, LeBlanc, Zubek, 2004) splits any game into three linked layers. **Mechanics** are the explicit rules, data, and algorithms — what's in the rulebook or the code, existing whether or not anyone's playing. **Dynamics** are the runtime behavior that emerges when real players meet those mechanics — nobody wrote the Sicilian Defense into chess's rulebook; it emerged from players optimizing inside the rules. **Aesthetics** are the emotional responses dynamics produce: the framework proposes eight rough categories — Sensation, Fantasy, Narrative, Challenge, Fellowship, Discovery, Expression, Submission — though real feelings often don't fit neatly into one box, and naming the feeling in plain English ("earned triumph," "creeping dread") is fine.

The genuinely useful insight is the **asymmetric direction**. Designers work **mechanics → dynamics → aesthetics** (left to right): you write rules, observe what behavior emerges, and check whether that behavior produces the intended feeling. Players experience **aesthetics → dynamics → mechanics** (right to left): they feel something first, then notice the behavior producing it, and rarely if ever consciously inspect the underlying rules. This explains why something can be mechanically "correct" on paper and still feel completely wrong in play — the gap between the two directions is where most real design work happens.

Every game has a **core verb** — the single action the player performs most of the time, which the rest of the design exists to support, complicate, or give meaning to. Mario *jumps*. Tetris *rotates and places* (or "fits"). Dark Souls *reads and reacts*. The Sims *manages* competing needs. Note that the same surface verb tuned differently produces different games entirely — Mario's jump is about momentum and flow; Celeste's jump is about precise failure-and-retry — same verb, opposite aesthetic target. If you can't compress a game's activity to one verb or short phrase, the design probably doesn't have a clear center yet, and players will feel that as aimlessness.

**Emergent behavior** — behavior arising from rule interaction that no single rule specifies — is why dynamics can't be fully predicted from mechanics alone. Minecraft's falling-sand rule plus its building rule produces player-invented scaffolding tricks nobody scripted. Rich emergence is why systemic games feel alive; thin emergence is why some games feel mechanical and rote even with lots of content.

**Prove it:** Name the core verb of three different games, then for one of them trace how its mechanics produce dynamics that produce a specific felt aesthetic — write it as: mechanic → produces dynamic → contributes to aesthetic, for two or three mechanics, plus one emergent behavior nobody scripted.

---

## Level 3 — The Core Gameplay Loop

**Capability:** You can diagram the core loop of any game in four to six steps and explain, for each step, what pulls the player into running it again — and you understand why the innermost loop has to hold up under thousands of repetitions.

**Concepts in this cluster:** the action-feedback-consequence-decision cycle, nested loops (micro/mid/macro/mega), the thirty-second heuristic, variance/mastery gradient/stakes escalation as the three mechanisms that keep loops fresh, loop legibility and the player's mental model, grind vs. ritual.

**Teaching**

The **core loop** (or primary loop) is the tightest repeating cycle a player runs, built from four beats: **Action** (the player executes a choice — where the core verb lives), **Feedback** (the game's immediate perceptual response — sight, sound, vibration), **Consequence** (the *strategic* change to world state — distinct from feedback because feedback just tells you what happened, consequence changes what's possible or necessary going forward), and **Decision** (reading the new state and choosing the next action). A common beginner error is conflating feedback and consequence — a game can have vivid feedback with no real consequence (feels shallow) or meaningful consequence with poor feedback (feels opaque).

Games stack loops like nesting dolls: the **micro loop** (seconds — a single action), the **mid loop** (minutes — clearing a room, finishing a quest), the **macro loop** (hours — a session or campaign arc), and sometimes a **mega loop** (days/weeks — the full campaign or prestige cycle). The core loop specifically refers to the micro loop, because that's the loop the player actually lives inside; if it's bad, no amount of macro-loop polish saves the game. Bungie's **thirty-second heuristic** from Halo development: the core loop should be satisfying within roughly a thirty-second burst, and — more importantly than the exact number — it must remain engaging across hundreds of repetitions.

Three mechanisms keep a loop from going stale under repetition: **variance** (inputs/outputs differ each time — your hand of cards, the procedural map), **mastery gradient** (the loop rewards skilled execution, so an expert and beginner running the identical loop have different experiences), and **stakes escalation** (outer loops make each inner-loop iteration carry more weight — killing an enemy forty minutes into a roguelike run matters more than the first kill). Pure variance without mastery is a slot machine; pure mastery without variance is a math problem; pure stakes without the others is anxiety. Most well-designed loops blend all three, weighted differently by game.

**Loop legibility** is how clearly the player can build a correct **mental model** of cause and effect. It breaks down through delayed feedback (consequence too late to connect to the action), noisy feedback (too much changing at once to isolate the signal), hidden consequence (state changed but nothing communicated it), or missing agency (a "decision" whose outcome doesn't actually vary — a fake choice). When the player's mental model matches the game's actual model, they feel skilled and in control even while losing; when it diverges, they feel cheated for reasons they can't articulate. A loop that's gone stale through overrepetition is **grind**; the same loop performed thousands of times but still pleasurable because of mastery and familiarity is **ritual** — the difference is not repetition count, it's whether the beats still land.

**Prove it:** Diagram the core loop of a game in four to six steps as a circle (not a list), and for each step explain what specifically pulls the player forward to the next one.

---

## Level 4 — Game Feel And Juice

**Capability:** You can take any single action — a jump, a shot — and list every layer of feel and juice that turns a raw state change into something a human body wants to repeat, and you can explain why two games with identical rules can feel utterly different.

**Concepts in this cluster:** game feel, input latency and the body-to-avatar link (motor prediction/efference copy), control mapping (response curves, dead zones, acceleration/deceleration), juice and its layers (animation/squash-stretch, screen shake, particles, easing, hit-stop, flash), audio feedback layering, haptics, coyote time, input buffering, the separation of feel from content.

**Teaching**

**Game feel** (Steve Swink) is the real-time, tactile experience of controlling a virtual object — the felt link between physical input and avatar response. The foundational layer beneath everything else is **input latency**: your brain's motor-prediction system (efference copy) fires a prediction of the outcome the instant you act, and if the actual result arrives within roughly 100ms, the two fuse into a single felt event — you feel like you're directly touching the avatar. Past that window, the fusion breaks and you feel lag, no matter how much decoration sits on top. Latency is the bedrock; everything else is seasoning — a "juicy" game with 200ms of lag still feels terrible, a sparse game with correct low-latency physics can feel wonderful.

**Control mapping** shapes how physical input translates to game response: **response curves** (a dead zone near zero to swallow drift, then a shaped rise) feel more responsive than honest linear mapping even at identical max speed; **acceleration/deceleration** authored slightly snappier than real physics (instant-feeling starts, quick-but-not-instant stops with a touch of overshoot-and-correct) feels both physical and controllable in a way pure physics rarely does.

**Juice** ("Juice It or Lose It," Jonasson & Purho, 2012) is the totality of sensory decoration layered on an unchanged rule set. The layers, roughly in order of perceptual priority: **animation** (anticipation, squash-and-stretch, landing impact — borrowed from the classical "twelve principles"), **screen shake** (brief, directional, with clean decay — never open-ended), **particles** (communicate material and force — sparks for hard, dust for soft), **easing/tweening** (ease-in reads as gathering momentum, ease-out as settling, overshoot as elasticity — nothing should move linearly), **hit-stop/freeze frames** (2–6 frame pause on a big impact so the eye registers it), and **flash/bleach** (a cheap, effective "this received something" signal). **Audio** is the fastest channel humans can resolve — layered sounds (mechanism + boom + crack + reverb tail), pitch variation (±5–10% to kill repetition fatigue), and material-specific impact sounds all matter, and a visually polished game with placeholder audio still reads as a prototype. **Haptics** (rumble, adaptive triggers) bypass the screen entirely when available.

Two **forgiveness features** deserve special attention because they make control feel fair without changing physics: **coyote time** (a several-frame grace window after walking off a ledge where a jump input still registers) and **input buffering** (storing a slightly-early input and firing it the instant it becomes valid). Both are control-layer deceptions in service of player intuition — typically tuned to 6–8 frames.

The most important structural insight: **feel and content are nearly orthogonal.** Feel is how the game responds moment to moment; content is what there is to do. You can have great content with terrible feel (common in early prototypes) or great feel with almost no content (a "feel demo"). The practical implication: prototype feel first — sometimes with one room and one enemy — before scaling content on top of it, because polishing juice on top of laggy or broken feel highlights the disconnect rather than hiding it. And feel is a multiplier on design quality, not a substitute for it — a mediocre loop with excellent juice is still a mediocre loop.

**Prove it:** Take one small action and list every feel layer — latency, physics response, animation, VFX, easing, audio, haptics, forgiveness — that turns the raw state change into something satisfying.

---

## Level 5 — Progression, Rewards, And Motivation

**Capability:** You can map a game's short-, mid-, and long-term reward loops and label which player motivation each one is reaching for — and reason clearly about where engagement design shades into exploitation.

**Concepts in this cluster:** nested reward loops (short/mid/long), progression architectures (XP/leveling, unlocks, skill trees, gear/loot), fixed vs. variable reward schedules, intrinsic vs. extrinsic motivation, Self-Determination Theory (autonomy, competence, relatedness), the flow channel, Bartle player types and their limits, compulsion loops and their ethics.

**Teaching**

Games layer reward loops at (at least) three timescales. **Short-term loops** (seconds to minutes) run almost entirely on game feel from Level 4 — the act itself can be the reward if it feels right. **Mid-term loops** (minutes to an hour or two) resolve accomplishments that give a session shape — a dungeon clear, a level-up — and are where most explicit progression systems live. **Long-term loops** (days to months) are why players return after time away — a prestige rank, a completed story. The craft is in the *handoffs*: when a short loop resolves with no mid-term implication, players feel like they're spinning wheels; when a mid-term win also ticks the long-term arc, players feel a satisfying chain reaction — that chain-reaction sensation is the actual product.

**Progression architectures**: **XP/leveling** is the oldest — concrete, predictable, but risks players optimizing "XP per hour" over genuinely interesting play, accidentally creating boring grind-content. **Unlocks** are a cleaner scalpel — best when the unlocked thing is qualitatively different, not just a bigger number. **Skill trees** add player agency through branching tradeoffs; the quality test is whether two similarly-experienced players can build genuinely different, both-viable characters, or whether one branch is a "trap." **Gear/loot** attaches progression to items with variable stats, producing long-tail chase progression (the Diablo loop: kill → loot → power → harder kills → better loot).

**Reward schedules**, from Skinner's operant conditioning research: a **fixed-ratio schedule** pays out predictably (every 10 kills); a **variable-ratio schedule** pays out unpredictably around a known average rate — and is dramatically more compelling because the near-miss is processed by the brain almost like an actual win. This is the mechanism behind loot drops, gacha, and slot machines, and it is genuinely ethically fraught, especially with real money attached.

**Intrinsic motivation** (the activity is satisfying for its own sake) is stickier than **extrinsic motivation** (doing it for the external reward) — extrinsic rewards can crowd out intrinsic ones (overjustification effect), and when the reward track ends, extrinsically-motivated players often quit even if the core loop was fine. The designer's real goal is using extrinsic scaffolding as an on-ramp to intrinsic engagement, not a permanent crutch. **Self-Determination Theory** (Deci & Ryan) names three needs that drive intrinsic motivation: **autonomy** (your choices genuinely matter), **competence** (you're visibly getting better at something real), **relatedness** (connection to others or a community) — a game with great mechanics but weak retention is often failing one of these three specifically.

**Csikszentmihalyi's flow channel** is the band between boredom (skill exceeds challenge) and anxiety (challenge exceeds skill) where engagement peaks; as skill grows, challenge must grow with it, which is why progression and difficulty scaling are inseparable — power growth without parallel challenge growth produces the "mid-game power spike, late-game boredom" pattern.

**Bartle's player types** (Achiever, Explorer, Socializer, Killer, from MUD research) are a useful brainstorming checklist ("have we built something for each type?") but a poor predictive model — real players are mixed-type and situationally fluid, and later empirical models (Quantic Foundry's Gamer Motivation Model) capture more nuance.

A **compulsion loop** is a tightly-closed behavioral cycle engineered to be hard to voluntarily stop — not inherently unethical (every engaging game has elements of it), but it crosses an ethical line when real money attaches to variable rewards, when it exploits loss aversion (decaying energy systems), when it's designed to override rather than delight conscious decision-making, or when it targets vulnerable populations without safeguards. Understanding the mechanism that makes an exciting loot system compelling is the same knowledge that builds a predatory monetization machine — the craft and the ethics are not separable.

**Prove it:** Map the short-, mid-, and long-term reward loops of a game you know and label which motivation (Achiever/Explorer/Socializer/Killer, or autonomy/competence/relatedness) each loop is reaching for.

---

## Level 6 — Balancing And Economies

**Capability:** You can find a dominant strategy or balance flaw in a game and propose one specific, minimal lever that fixes it without breaking everything else.

**Concepts in this cluster:** difficulty curve and pacing, fair vs. punishing difficulty, symmetric vs. asymmetric balance (functional equivalence), input vs. output randomness, positive/negative feedback loops (snowballing/rubber-banding), dominant strategies and counterplay, resource economies (sources/faucets, sinks/drains, inflation), tuning via design targets, playtesting-driven and data-informed balance.

**Teaching**

A **difficulty curve** graphs challenge over time; ideally it rises in step with player skill. The classic shape problem is the **mid-game slump** — an exciting opening, a dramatic ending, and a flat, unengaging middle that developers stop noticing because they've played their own game thousands of times. **Pacing** is the rhythm of tension and release inside that curve — players have a finite per-session mental budget for focus, and good pacing borrows against it at hard moments and pays it back at easy ones.

**Fair difficulty** means every failure is understandable and correctable — the tell was visible, the solution was reachable. **Punishing difficulty** in the pejorative sense means failure came from incomplete information, unpredictable variance, or an unbridgeable skill gap — it's not a learning event, it's a wall. The calibration depends on genre contract: a roguelite explicitly promises runs will end; a narrative game hiding story behind unfair combat deaths breaks its implicit promise.

**Symmetric balance** (identical tools for both sides, like chess) aims to eliminate any dominant strategy. **Asymmetric balance** (different tools, like StarCraft's three races) is harder — you can't rely on mathematical symmetry, so you aim for **functional equivalence**: different tools that converge toward roughly equal win rates at high skill, not identical power.

**Input randomness** happens before the player decides (draw your hand, then choose) and expands agency; **output randomness** happens after commitment (attack, then a roll decides the hit) and can feel like the system overruling you even at identical stated odds — XCOM's famous "the 90% shot missed" perception problem led to output-randomness "miss protection" tuning in the sequel, changing *how* randomness is delivered without changing the underlying probability.

**Feedback loops**: a **positive feedback loop** amplifies advantage (more territory → more resources → more territory) and produces **snowballing** — games that feel decided long before they end. **Negative feedback loops** resist that (Mario Kart's blue shell) and produce **rubber-banding** — but overdone, they punish skilled play and make winning feel pointless. The art is calibration: enough positive feedback that early success feels earned, enough negative feedback that trailing players have a reason to keep playing.

A **dominant strategy** is optimal regardless of opponent action, and its existence collapses meaningful choice — it can emerge from raw number imbalance, "soft dominance" via safety (a merely-good-but-safe option beating a risky-great one over many iterations), ecosystem collapse (one unit counters everything with a rarely-built weakness), or unstoppable snowball openings. **Counterplay** is the antidote: every strategy should have an accessible, identifiable counter, legible enough that players can read a threat and respond — a rock-paper-scissors structure at every level.

Resource economies are networks of flow, not piles of stuff: **faucets/sources** (where resources enter — drops, income) and **drains/sinks** (where they leave — costs, decay); without adequate drains, an economy **inflates** and spending stops feeling meaningful. **Tuning** works from **design targets** ("a skilled player should clear this in ~45 seconds using half their ammo") rather than raw numbers, because changing one number ripples through the effective value of every other number that interacts with it — a heuristic from Joris Dormans: tune the *most constrained resource* first, since scarcity there drives the most decisions.

Balance cannot be reasoned out in the abstract. **Playtesting-driven balance** watches what real players do; **data-informed balance** at scale reveals prevalence but not cause (a 60% win-rate strategy might be overpowered, or just the easiest for beginners to grasp) — the synthesis uses playtesting for *why* and data for *how much*.

**Prove it:** Find a dominant strategy or balance flaw in a game and propose one specific lever — a number, a feedback loop, a randomness type — that fixes it, then reason through at least one second-order effect of your fix.

---

## Level 7 — Level And Encounter Design

**Capability:** You can sketch the opening level of a game and annotate exactly how it teaches the core verb, paces challenge, and guides the player using only space — no text.

**Concepts in this cluster:** teaching through play (safe introduction → low-stakes application → tested application), affordances and signposting, sightlines and occlusion, critical path vs. optional space, spatial rhythm, gating (hard/soft/skill), pacing as tension-and-release (micro- and macro-pacing), encounter design and challenge sequencing.

**Teaching**

Every level's first job is to make the player fluent in the **core verb** without ever showing tutorial text. The canonical case is *Super Mario Bros.* World 1-1: a Goomba approaching from the only open direction provokes a panicked jump; the jump happens to hit a block that pops a coin (jumping kills threats *and* rewards you); a narrow gap teaches that gaps can be crossed; a tall pipe forces a running jump, teaching that momentum matters. No text — the natural human response to each threat is arranged to be the correct game action.

**Affordances** are properties that communicate use without labels (a worn ledge affords climbing); **signposting** is deliberate cueing — color coding (warm = danger/reward, cool = safe), lighting (the exit is lit, the treasure is lit), enemy placement as warning (a pile of bones before a boss gate), geometry-as-arrow (a narrowing corridor points), and consistent repetition so players learn the game's visual language once and reuse it everywhere.

**Sightlines** draw attention toward rewards or threats without demanding it — humans move toward what's lit, elevated, or colorful. **Occlusion** (blocked sight) creates mystery and tension deliberately. The **critical path** (the required route) should always be navigable and visually the most prominent opening in any room; **optional space** branches off it and should either rejoin (the **loop** pattern, used obsessively in Dark Souls so shortcuts reconnect to known ground) or read unmistakably as optional — never masquerade as critical. **Spatial rhythm** alternates tight, dangerous-feeling corridors with open, safe-feeling rooms; an unbroken diet of either becomes noise (claustrophobia) or monotony.

The reliable pedagogical structure for any new mechanic is **safe introduction** (zero-stakes experimentation) → **low-stakes application** (required but forgiving) → **tested application** (real consequences, full combination). *Half-Life 2*'s gravity gun runs exactly this arc: a cinematic demonstration, then a low-stakes gap-crossing use, then a timed combat use. **Gating** controls when players access content: **hard gates** (a locked door — clear but can frustrate if the key is unclear), **soft gates** (technically passable but implicitly "not yet," like an overleveled optional zone), and **skill gates** (a precise jump or parry required to proceed — risky because they assume competency that may not exist yet). The best gating is *transparent* — and ideally the gate and the mechanic's introduction are the same moment.

**Pacing** manages tension (danger, urgency, scarcity) against release (safety, reward, rest). Constant tension goes numb; constant release goes flat. A typical level arc: low-tension opening (orientation) → rising tension (encounters intensify) → peak (the climax, maximum pressure) → release (safe room, reward — extra sweet because the guard just dropped). **Micro-pacing** operates within a single encounter (a rushing enemy paired with a sniper forces tension-then-brief-regroup-then-renewed-tension); **macro-pacing** operates across the whole level or game as a rising curve with deliberate valleys. Sequencing rules of thumb: simple before combined (introduce A alone, B alone, then A+B), familiar before novel (open each level with something known), punish laziness not ignorance (never kill the player with a rule they were never shown), peaks require valleys (two spikes back to back make the second feel cheap because the player arrives drained), and end on a sincere test of everything taught.

**Prove it:** Sketch the opening level of a game and annotate how it teaches the core verb, paces the challenge, and guides the player — using only spatial and visual cues, zero text.

---

## Level 8 — The Genre Tour

**Capability:** You can give a substantive tour of the major genres, stating for each one its core loop, dominant aesthetic, and the one mechanic it genuinely cannot live without.

**Concepts in this cluster:** genre as an accumulated contract of design solutions and player expectations; the four-lens genre analysis (core loop, dominant aesthetic, progression architecture, load-bearing mechanic); the signature loop/aesthetic/mechanic of the platformer, FPS, twin-stick shooter, RPG, RTS, turn-based strategy, 4X, roguelike/roguelite, puzzle, and simulation/sandbox; the cost of violating genre expectations.

**Teaching**

A **genre** is not a marketing label — it's a deposit of accumulated design solutions, refined by thousands of developers over decades, that functions as an implicit contract: players bring expectations, and violating them without a better replacement costs trust. Genres started as accidents (Donkey Kong needed a way to navigate a vertical site; jumping over barrels became the platformer's seed) and crystallized as players and designers iterated toward what worked.

Analyze any genre through four lenses: its **core loop**, its **dominant aesthetic** (the emotional payoff, not the art style), its **progression architecture**, and its **load-bearing mechanic** — the single mechanic whose removal collapses genre identity (usually the *simplest* mechanic present, not the most complex).

**Platformer**: navigate space → identify gap/obstacle → execute precise movement → land or fail. Dominant aesthetic: **mastery** — the felt reward of a once-lethal section flowing effortlessly. Load-bearing mechanic: **the jump** — jump feel (arc, coyote time, buffering, landing juice) is so central that players forgive weak story or bland enemies if the jump feels right, but nothing recovers a bad jump.

**FPS**: navigate 3D space → acquire target → aim → fire → assess. Dominant aesthetic: **agency and power**, confidence earned through skill. Load-bearing mechanic: **first-person precision aiming** — abstract it away (over-strong aim assist, decoupled reticle) and the genre dissolves.

**Twin-stick shooter**: independent movement and aim create a juggling-while-walking coordination challenge. Dominant aesthetic: **chaos mastered**. Load-bearing mechanic: **independent aiming** — sharing a stick between movement and aim collapses it into a different genre.

**RPG**: explore → encounter → earn resources → grow character → access harder content. Dominant aesthetic: **investment** — attachment that compounds, making the RPG the genre most resistant to being picked up mid-run. Load-bearing mechanic: **player-directed character growth** — an adventure game with combat but no player-steered growth isn't an RPG. Balance concern: the power curve — grow the player too fast and the world trivializes; too slow and it grinds.

**RTS**: gather → build → manage economy → attack/defend, all in real time — a multitasking test disguised as war. Dominant aesthetic: **systemic competence** (feeling smart, not physically skillful) — "macro" (economy) and "micro" (unit control) are both expressions of high-level thinking. Load-bearing mechanic: **real-time resource gathering** — remove it and you have real-time *tactics*, a different (legitimate) genre. Balance concern: rush vs. turtle both need viable counterplay.

**Turn-based strategy**: assess → plan → execute → observe → reassess, without time pressure — rewarding thoroughness over speed, enabling more combinatorial complexity because the player has time to reason it through. Dominant aesthetic: **puzzle-like deliberation**, the chess-tactic click of an inevitable-feeling solution. Load-bearing mechanic: **the turn itself**.

**4X** (eXplore, eXpand, eXploit, eXterminate): a session spanning hours or days managing civilizational scale. Dominant aesthetic: **historical sweep**, authoring a rise. Load-bearing mechanic: **exploration of an unknown map/fog of war** — without it the "explore" phase vanishes and the game degrades to pure optimization. Chronic balance problem: the **runaway leader** — early advantage compounding into a foregone conclusion long before the game ends.

**Roguelike/roguelite**: enter a procedural dungeon → decide under resource pressure → face permanent consequences → die → restart from scratch. Permadeath is tolerable *because* procedural generation means no repeat content, and procedural generation matters *because* permadeath makes decisions weighty — the two reinforce each other. Dominant aesthetic: **tense decision-making under mortality**. Load-bearing mechanic: **permadeath** — a roguelite (Hades, Dead Cells) softens this with persistent meta-progression between runs, trading existential weight for accessibility; the line is contested but precise (any persistent progress = roguelite). Balance concern: run variance — too-broken runs kill tension, dead-on-arrival runs feel unfair.

**Puzzle**: observe → hypothesize → test → refine → solve. Dominant aesthetic: **the "aha" moment** — worth the frustration precisely because of the frustration; showing the solution early destroys the only thing the genre sells. Load-bearing mechanic: **a consistent, learnable rule system** — inconsistency turns a puzzle into a guessing game.

**Simulation/sandbox**: simulation sets conditions and observes emergent behavior with no mandated goal (Cities: Skylines, Dwarf Fortress); sandbox provides materials and tools for player-authored creation (Minecraft, Terraria). Simulation's aesthetic: **systemic understanding**; sandbox's aesthetic: **creative expression**. Load-bearing mechanic for simulation: **systemic interdependence** (each part must affect the others, or it's isolated mini-games); for sandbox: **player-authored, lasting change to world state**.

Violating a genre's conventions costs trust, and that cost is paid in one of three ways: **earning it with something better** (Disco Elysium cut combat but built richer character expression), **positioning as a hybrid** (Borderlands signals shooter-RPG up front, so neither audience feels cheated), or **accepting audience contraction** (Dwarf Fortress violates convention for depth, and keeps a small devoted audience deliberately). What's never acceptable is violating a convention *accidentally* — that reads as broken, not brave.

**Prove it:** For four genres from different families, state the core loop, dominant aesthetic, and the one mechanic each cannot live without — with a one-sentence justification of what breaks if that mechanic is removed.

---

## Level 9 — Systems And Emergence

**Capability:** You can take two simple mechanics and design a third interaction between them that produces emergent depth — genuinely new decisions — rather than just more stuff to track.

**Concepts in this cluster:** systemic vs. scripted design, interlocking and orthogonal mechanics (and convergent orthogonality), depth vs. complexity, the mechanism of emergence (shared substrate), combinatorial and second-order play, elegance and economy of rules, genre hybridization as systemic recombination, systemic readability and rule consistency.

**Teaching**

**Scripted design** authors specific outcomes directly ("the bridge collapses here") — reliable and cinematically precise, but it scales linearly: new experience requires new authorship, and once seen it's exhausted. **Systemic design** authors *rules* that govern how objects behave toward each other and lets outcomes emerge at runtime ("structures with low support integrity collapse under force") — one rule produces countless situations the designer never explicitly wrote. Nearly every real game sits on a spectrum between the two; the craft is knowing where the dial belongs.

**Interlocking mechanics** modify or depend on each other (Spelunky's bombs create holes that ropes then descend through — neither was designed with the other explicitly in mind, but they share substrate). **Orthogonal mechanics** are maximally independent, each doing genuinely unique work (Tetris's rotation and placement). The richest systems aim for **convergent orthogonality**: mechanics that are independent yet converge on the same underlying problem — in Breath of the Wild, cooking, climbing gear, and fire are all orthogonal, but they all address "survive the cold," giving players multiple valid paths.

The line between **depth** and **complexity** is the central discipline of this level. **Complexity** is the working-memory cost the player pays upfront — more rules, more stats, more exceptions. **Depth** is the return over time — meaningful variation in outcomes discoverable across many hours. Low complexity + high depth (chess, Go, Tetris) is the holy grail; high complexity + low depth (many bloated deck-builders where the correct play is always obvious once you know the combo) is a trap. Every unnecessary rule is a tax that should be justified by the depth it buys.

The technical mechanism of **emergence**: when mechanic A modifies some part of shared game state, and mechanic B reads or reacts to that same state, you get an interaction — and if the result is a third outcome neither mechanic produces alone, that's emergence. Minecraft's fire (modifies material state) and gravity (reads structural-support state) don't reference each other directly, but fire burning a support pillar collapses a structure via gravity — nobody scripted "if fire touches pillar, collapse." This requires **shared substrate**: consistent, queryable world state that every relevant mechanic can read and write, with effects that persist and chain (hot rock melts ice, melted ice becomes flowing water). Tears of the Kingdom's "material consistency" — every object with a property behaves the same way with every mechanic touching that property, everywhere, with no scripted exceptions — is the contemporary gold standard.

Emergent depth has two layers: **combinatorial play** (what happens if I combine X and Y?) and, richer, **second-order play** (what happens given that the opponent/world will *respond* to my combination? — Into the Breach's telegraphed enemy moves force reasoning two or three effects deep from a tiny rule set). Second-order play is what separates systemic games from puzzle games — a puzzle has one precomputed solution; a systemic game has a solution space neither designer nor player has fully mapped.

Emergent systems also generate **player-owned stories**: a scripted event is remembered as "the thing the game showed me"; an emergent one is remembered as "the thing that happened to *me*" (RimWorld's colony disasters, narrated as personal history, produced by the intersection of independent systems, not authored).

**Elegance** — few rules, large solution space — matters practically, not just aesthetically: every added rule is cognitive load for the player and a quadratically-growing testing burden for the designer (10 rules ≈ 45 pairwise interactions to check; 40 rules ≈ 780). When solving a design problem, prefer adjusting an existing rule over adding a new one.

**Genre hybridization** (from Level 8) is best understood systemically: genres are bundles of co-evolved mechanics, and hybridizing means injecting one genre's mechanic set into another's systemic substrate, producing a *new* interaction surface rather than a simple mashup — Slay the Spire's deck-drafting inside a roguelite's run structure produces "synergy hunting," a skill that exists in neither parent genre alone.

Finally, **systemic readability** demands rule **consistency**: if fire burns wooden doors but not wooden crates, the player's "fire burns wood" mental model breaks, and they're reduced to memorizing exceptions instead of reasoning from rules — inconsistency is usually introduced under deadline pressure ("just this once, this object behaves differently") and it accumulates into whack-a-mole unless actively defended against.

**Prove it:** Take two simple mechanics, find their shared substrate, and design a third interaction that creates new meaningful decisions (not just more tracking) — describe the two mechanics, the substrate, the new interaction, and at least two situations that didn't exist before.

---

## Level 10 — Designing The Whole Experience

**Capability:** You can define design pillars for an original game and show how one concrete choice in feel, loop, progression, balance, level design, genre, and systems each flows directly from those pillars.

**Concepts in this cluster:** design pillars (opinionated, falsifiable, few, ordered), the prototyping/iteration loop (question → hypothesis → prototype → test → observation → revision), playtesting as behavior-observation vs. literal feedback-taking (the loudest-voice problem), scope and constraint-driven design, cutting features, coherence across layers, when to honor vs. break genre convention, designerly judgment and taste.

**Teaching**

A **design pillar** is a short, opinionated statement of the *felt* experience a game must deliver — not a feature, not marketing copy — used to arbitrate between competing choices. Good pillars are **opinionated** (excluding real alternatives — "the player should feel powerful" is universal and useless; "powerful in ways that cost nothing but clever timing" excludes resource management and does design work), **falsifiable** (you can point at a mechanic and say it violates or serves the pillar), **few** (three to five — more and people ignore the bottom of the list), and **ordered** (when pillars conflict, which one wins must be settled before the conflict arrives, not during the argument).

The **prototyping and iteration loop** is Question → Hypothesis → Prototype → Test → Observation → Revision. The question must be narrow ("does the dash make fights feel more threatening?" not "is this fun?"). Writing the hypothesis *before* testing guards against **confirmation bias** — without a written prediction, you'll unconsciously read the results as confirming what you already believed. The prototype should be as cheap as possible while still answering the question — paper, placeholder art, one room, one enemy. **Observation** means watching silently without coaching; the instinct to explain yourself when a player gets confused contaminates the data — their confusion *is* the data.

**Playtesting** requires a crucial discipline: a player's *description* of their experience ("the jump feels slippery") is almost always accurate; their *diagnosis* of the cause is sometimes right; their *proposed solution* is correct maybe a third of the time (implementing it verbatim is **design by committee**). The designer's job is to hear the experience, investigate the cause, and find the fix — which might be something the player never mentioned (coyote time) because they don't know it exists. Watch for the **loudest-voice problem**: one vocal outlier steering changes that harm the median player who was actually fine — the defense is knowing your sample size and matching playtester demographics to your actual target audience.

**Scope** is not just content volume — it's interlocking systems, and each pairwise interaction between systems is a testing burden that grows roughly with n²/2, not linearly. Constraints are the engine of creativity, not its enemy: infinite options produce no decisions; three options force you to understand which is actually better. When scope balloons, the answer is to **cut**, not sprint — cutting a good-but-wrong feature is a moral act of caring about the game being good more than being everything you imagined. Heuristics for cutting: if a feature needs a tutorial it doesn't earn back in value, cut it; if it's fun in isolation but creates no decisions in context (a spectacle, not a system), cut it; if it exists only because "games like this always have one" (**cargo-cult design**) and your pillars don't call for it, cut it.

**Coherence** is the master-level test: every layer — feel, loop, progression, balance, level design, genre conventions, systems — should point at the same pillars. An incoherent game has a feel layer screaming "fast and reckless" while its progression system whispers "hoard and plan carefully" — neither wrong alone, but together the game can't decide what it is. Coherence drifts constantly (an engineer's reasonable technical addition subtly shifts the felt safety of the game; a producer copies a daily-reward system from elsewhere and it quietly shifts the loop toward extrinsic conditioning) and must be actively, repeatedly audited — the test is completing "This [layer] serves the pillars by ___" concretely for every layer.

Genre conventions (Level 8) get their final treatment here: they're worth honoring because they transfer prior player knowledge for free and set accurate expectations; breaking one has a real cost (an explanation burden, a disappointment risk) and a real benefit (surprise and delight no convention-faithful game can produce). The question is never "should I break this?" in the abstract — it's "do I have a pillar-grounded reason, and am I prepared to pay the explanation cost?" Core conventions (health, save points, game-over states) are expensive to violate; peripheral ones (camera angle specifics) are cheap — spend your convention-breaking energy where the payoff is highest.

Last, **designerly judgment (taste)** is the capacity to predict which choice is better before playtesting confirms it, and — unlike mere preference — it's transferable: you can recognize that a slow game you personally dislike is well-designed because its pacing serves its atmosphere. Taste is trained by playing broadly, always asking not just "did I like it" but "why does this work," and by articulating reactions in writing rather than just having them. And knowing **when to stop iterating** is itself a judgment call: when playtest notes stop converging on clear priorities and start producing scattered noise, the fundamentals are likely solid and further polish has diminishing or negative returns — ship it; a released game teaches, a game in perpetual polish is a secret.

**Prove it:** Define design pillars for an original game concept, then for feel, loop, progression, balance, level design, genre, and systems, write one concrete choice each and trace it back to a specific pillar.

---

## Glossary

**4X** — Strategy sub-genre built on Explore, Expand, Exploit, Exterminate at civilization scale over long sessions (Civilization).

**Action-feedback-consequence-decision cycle** — The smallest meaningful unit of gameplay and the engine inside every core loop.

**Aesthetics (MDA)** — The targeted emotional response (sensation, fantasy, narrative, challenge, fellowship, discovery, expression, submission) a designer works backward from.

**Affordance** — A visual/contextual cue suggesting how an object can be used without instruction.

**Asymmetric balance** — Different tools for different sides, balanced via functional equivalence rather than identical power.

**Autonomy** — SDT need to feel your choices are genuinely your own.

**Bartle types** — Achiever, Explorer, Socializer, Killer; a brainstorming heuristic, not a predictive model.

**Body-to-avatar link** — The perceptual sense that input translates to avatar action directly and immediately; strongest with low latency.

**Boundaries** — The spatial/temporal/social limits defining a game's scope; establish the magic circle.

**Coherence** — Every design layer (feel, loop, progression, balance, level, genre, systems) pulling toward the same pillars.

**Combinatorial play** — Gameplay from combining mechanics in ways not explicitly scripted; the engine of emergent depth.

**Competence** — SDT need to feel effective and growing in skill.

**Compulsion loop** — A tightly-closed behavioral loop engineered to be hard to stop, often via variable rewards; ethically fraught with real-money attachment.

**Conflict** — The obstacle or opposition making a goal non-trivial.

**Control mapping** — Assignment of physical inputs to in-game actions/response curves.

**Convention (genre)** — An established pattern players expect; a shortcut that can also constrain innovation.

**Core loop / core mechanic / core verb** — See primary loop; the central repeating action; the single dominant action a game is built around.

**Counterplay** — Design ensuring no strategy is unbeatable via accessible, identifiable responses.

**Coyote time** — Grace-frame window after leaving a platform edge where a jump still registers.

**Depth** — Meaningful variation in outcomes relative to rule-set size; contrasted with complexity.

**Design pillar** — A short, opinionated, falsifiable statement of felt experience used to arbitrate design choices.

**Difficulty curve** — The intended arc of challenge over a game's duration.

**Dominant strategy** — A strategy optimal regardless of opponent action; collapses meaningful choice.

**Dynamics (MDA)** — Runtime behavior emerging from players meeting mechanics.

**Economy (game)** — The network of resource sources/faucets and sinks/drains and the flows between them.

**Elegance** — Few rules producing a large, interesting solution space.

**Emergence** — Behavior arising from rule interaction on shared state, not specified by any single rule.

**Encounter design** — Tactical arrangement of enemies/hazards within a level to create a specific challenge beat.

**Extrinsic motivation** — Motivation from external rewards; can crowd out intrinsic motivation if overused.

**Fairness** — Perception that rules apply consistently and failure is understandable.

**Fixed reward schedule** — Reward after a fixed, predictable number of actions.

**Flow channel** — The band between boredom and anxiety where challenge matches skill; Csikszentmihalyi.

**Formal elements** — Players, rules, goals, resources, conflict, boundaries — the skeleton of any game.

**Forgiveness features** — Coyote time, input buffering, generous hitboxes; reduce punishment for small errors without reducing depth.

**Funneling (level design)** — Guiding players via light/color/geometry without visible walls.

**Game feel** — The real-time, tactile experience of controlling a virtual object; Steve Swink.

**Game state** — Complete description of the game at a moment, sufficient to continue it.

**Gating** — Locking access to content/mechanics behind a condition; hard, soft, or skill-based.

**Genre** — A category sharing core mechanics and conventions; an implicit contract with players.

**Genre hybridization** — Combining core mechanics of two genres to create a new systemic interaction surface.

**Goal state** — A defined condition signaling success or progress; layered as immediate/short/long-term.

**Haptic feedback** — Tactile controller/device sensations reinforcing events.

**Input buffering** — Storing an early input and firing it the instant it becomes valid.

**Input latency** — Delay between physical input and visible change; the primary determinant of responsiveness.

**Input randomness** — Randomness revealed before a decision (expands agency), vs. output randomness.

**Intrinsic motivation** — Motivation from the activity itself; produces deeper, longer engagement.

**Iteration (design)** — Build, test, learn, revise, repeat; the core method of game design.

**Juice** — Non-functional but emotionally satisfying feedback layered on a mechanic; "Juice It or Lose It."

**Level design** — Constructing spaces/encounters/pacing to deliver a specific player experience.

**Load-bearing mechanic** — The single mechanic whose removal collapses a genre's identity.

**Long-term loop** — Reward cycle resolving over days/weeks/a full playthrough.

**Loop legibility** — How clearly players can build a correct mental model of the loop's cause and effect.

**Magic circle** — Huizinga's boundary separating game-space from ordinary life, inside which stakes are real.

**MDA framework** — Mechanics → Dynamics → Aesthetics; Hunicke, LeBlanc, Zubek, 2004.

**Meaningful decision** — Non-obvious, consequential, contextual choice; the raw material of gameplay.

**Mechanics (MDA)** — The explicit rules, data, and algorithms defining the game.

**Mid-term loop** — Reward cycle resolving within a session (a dungeon, a quest).

**Moment-to-moment loop** — The innermost, fastest loop; what the player does right now.

**Negative feedback loop / rubber-banding** — A trailing player automatically gains advantages to stay competitive.

**Nested loops** — Layered loops (micro/mid/macro/mega) at increasing timescales.

**Onboarding** — Teaching rules through play rather than explicit text.

**Optional space** — Off-critical-path areas rewarding exploration without blocking progress.

**Orthogonal mechanics** — Mechanics operating independently, combining without redundant overlap.

**Output randomness** — Randomness resolved after a decision commits; can feel like the system overruling the player.

**Pacing** — The rhythm of tension and release across a level, session, or game.

**Play** — Voluntary, intrinsically motivated, open-ended activity; the broader category games belong to.

**Player** — An agent making decisions in the game system; count and relationship shape everything downstream.

**Playtesting** — Structured observation of real play to discover what players actually do vs. what's intended.

**Positive feedback loop / snowballing** — Success compounds into further advantage; can end games early.

**Primary loop (core loop)** — The central recurring action-response cycle a player runs constantly.

**Progression system** — XP/leveling, unlocks, skill trees, gear — mechanisms creating a sense of growth.

**Prototype** — A cheap, incomplete build made to test a specific design hypothesis.

**Puzzle (genre)** — Games where the challenge is finding the correct solution; aesthetic is the "aha" moment.

**Relatedness** — SDT need to feel connected to others.

**Resource** — Any trackable quantity gained, spent, or lost; the currency of game economies.

**Reward schedule** — Fixed (predictable) or variable (unpredictable, more psychologically compelling) reward delivery.

**Roguelike / Roguelite** — Procedural + permadeath run structure; roguelite softens permadeath with persistent meta-progression.

**RPG** — Genre centered on player-directed character growth and narrative investment.

**RTS** — Real-time strategy; simultaneous economy management and unit command under time pressure.

**Scope** — Total planned size/system-count of a game; management is a critical practical skill.

**Scripted design** — Authoring specific, pre-written outcomes; contrasted with systemic design.

**Self-Determination Theory (SDT)** — Autonomy, competence, relatedness as the three needs driving intrinsic motivation.

**Shooter (FPS / twin-stick)** — First-person precision-aim genre; twin-stick separates movement and aim onto independent controls.

**Sightlines** — Visual corridors controlling what a player can see and anticipate.

**Signposting** — Cues telling players where to go or what to interact with, without explicit instruction.

**Simulation / sandbox (genre)** — Open-ended systemic play without a mandated goal; simulation models a system, sandbox provides creative tools.

**Sink / drain (economy)** — Mechanism removing resources; prevents inflation.

**Skill tree** — Branching graph of spendable upgrade points enabling build customization.

**Source / faucet (economy)** — Mechanism introducing resources into the system.

**Spatial composition** — Intentional arrangement of geometry/light/objects to guide attention and drama.

**Squash-and-stretch** — Animation principle exaggerating impact/motion to communicate mass and elasticity.

**Strategy (turn-based)** — Alternating-turn strategy removing real-time pressure, rewarding deliberate planning.

**Systemic design** — Rules that generate emergent behavior at runtime, rather than authored outcomes.

**Teaching through play** — Introducing mechanics via level design and safe encounters rather than text.

**Tension and release** — Rhythmic alternation between high-stress and recovery moments.

**Thirty-second loop heuristic** — A core loop should be satisfying within about thirty seconds and hold up across hundreds of repetitions.

**Tuning** — Adjusting numeric values to bring balance/difficulty/pacing into an intended range.

**Variable reward schedule** — Unpredictable-interval rewards; the most psychologically compelling and most ethically fraught schedule type.

**Vision (design vision)** — The designer's articulation of what the game is trying to be and feel like.

**Voluntary participation** — Free entry into and exit from play; the basis of the magic circle's meaningfulness.

**Win/loss condition** — The explicit criteria ending a game in success or failure.

**XP (experience points)** — Numerical resource earned through play, accumulating toward level-ups.
