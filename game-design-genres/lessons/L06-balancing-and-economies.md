# L06 — Balancing: Difficulty, Fairness, and Game Economies

> **The invisible hand of design**: Every number in your game is a lever, and pulling the wrong one collapses the whole machine.

**Tier:** Intermediate  ·  **Lesson handle:** Find a dominant strategy or balance flaw in a game and propose one specific lever — a number, a feedback loop, a randomness change — that fixes it without breaking everything else.

---

## Intuition

Imagine a seesaw on a playground. On one end sits the player, carrying all their skill, their time, their frustration tolerance, their desire to feel clever. On the other end sits the game, carrying every enemy, every random draw, every economy tick, every reward drip. Your job as a designer is not to keep that seesaw perfectly level — perfect equilibrium is boring, and slightly leaning one way or the other is exactly how you create tension. Your job is to know *which* way it tilts, *by how much*, and *when*.

Now add twenty seesaws. Each one is a different player — a speedrunner, a dad playing after the kids go to bed, a veteran who has seen every trick you know, a teenager playing their first game of the genre. They are all riding the same seesaw but they weigh completely different amounts. Balancing for all of them simultaneously is the actual problem.

That's why "balance" is not one thing. It's a stack of overlapping problems: Is the difficulty curve shaped right? Does the random system feel fair or arbitrary? Does one strategy make every other strategy pointless? Is money draining out of the economy fast enough to keep earning it meaningful? Each of these is a distinct dial on a mixing board, and turning one affects the others. The skill of this rung is learning to hear which dial is actually causing the noise.

---

## What's Actually Happening

### The Difficulty Curve and Pacing

A difficulty curve is a graph of challenge over time. The horizontal axis is progress through the game; the vertical axis is how hard the game is at that moment. In an ideal game, this curve rises roughly in line with the player's growing skill — so the game always feels like it's at the edge of what the player can do, but rarely beyond it.

In practice, every game's difficulty curve has shape problems. The classic one is the **mid-game slump**: the opening is exciting and teaches new things, the endgame is dramatic and demands everything you've learned, but the middle 40% of the game introduces nothing new and is neither easy enough to be relaxing nor hard enough to be engaging. Players quit here in huge numbers, and it almost never gets fixed because developers play their own game thousands of times and don't feel the slump anymore.

Pacing is the rhythm of tension and release within that curve. Even a properly shaped overall curve needs local variation — a brutal boss should be followed by a gentler stretch, a tense resource-scarce segment should be relieved by a moment of abundance. Without that rhythm, sustained tension stops feeling tense and starts feeling exhausting. The musical term for this is dynamics, and it applies directly: a song that is loud the entire way through sounds flat, not powerful.

The mechanism underneath pacing is player energy management. Players have a mental budget for how hard they want to think, how tightly they want to focus. That budget is finite per session. Great pacing borrows against that budget at high-challenge moments and then pays it back during easier ones, so the player never feels drained but is always engaged.

### Fairness vs. Punishing Difficulty

"Punishing" has become a positive marketing term — "Dark Souls-style punishing difficulty" — and so we need to be precise about what it actually means.

**Fair difficulty** means: every time you fail, you understand why, and you can adjust your approach. The rules were communicated. The tell was visible if you knew to look. The solution was within your current skill set or just beyond it. A fair death is a learning event.

**Punishing difficulty** in the pejorative sense means: failure came from incomplete information, arbitrary variance you had no way to predict, rules that were never explained, or a skill gap so large that no single session of play could bridge it. A punishing death in this sense is not a learning event — it is a wall.

The confusion happens because punishment creates stakes, and stakes create investment. Losing ten minutes of progress makes that ten minutes feel more meaningful while you're doing it. The design tension is that too little punishment removes stakes entirely (every death is trivial), while too much punishment burns players out before they get the satisfaction of overcoming the challenge.

The right calibration depends entirely on your intended audience and genre contract. A roguelite explicitly promises that runs will end; part of the genre's appeal is that permanent failure is the mechanic. A narrative game that hides story behind unfair combat deaths is violating the implicit contract of the genre. Know what you've promised your player and calibrate your punishment relative to that.

### Symmetric vs. Asymmetric Balance

A **symmetric** game gives both sides identical tools. Chess is symmetric — both players start with the same pieces. Rock-paper-scissors is symmetric. The balance problem in a symmetric game is making sure no single strategy dominates all others.

An **asymmetric** game gives different players different abilities, unit rosters, starting conditions, or win conditions. StarCraft, Overwatch, Root — these are asymmetric. The balance problem becomes enormously harder because you cannot rely on mathematical symmetry; you must instead achieve what theorists call **functional equivalence**: different tools that, when played at a high level, produce roughly equal win rates.

Asymmetric balance is measured differently than symmetric. You don't aim for identical power levels — that would defeat the point of the asymmetry. You aim for *equal difficulty of mastery*, equal access to counterplay, and win rates that converge toward 50/50 between skilled opponents, even if the moment-to-moment experience is wildly different for each side.

The tricky part is that asymmetric balance is session-duration sensitive. In a short game, a slight statistical advantage matters a lot. Over a long match, skill has more time to assert itself and overwhelm small statistical edges. So a fighting game character who wins 53% of matches at even skill is a massive problem; a strategy game faction that wins 53% of games over a three-hour match is probably inside acceptable variance.

### Input Randomness vs. Output Randomness

This distinction is subtle but crucial. It determines whether randomness feels exciting or arbitrary.

**Input randomness** happens before the player makes a decision. You draw your hand of cards before you choose which ones to play. You see the terrain layout before you commit to a strategy. The random event happened, and now you are deciding what to do with it. This type of randomness expands player agency — you are always making a choice with full knowledge of your current situation.

**Output randomness** happens after the player makes a decision. You attack an enemy and then a dice roll decides whether you hit. You invest in a plan and then a random event wipes it out. The random event comes after you committed to an action, so it can feel like the system is overruling your decision-making. This is not inherently bad — slot machines are all output randomness and are deeply compelling — but it does feel different, and skilled players often find it more frustrating.

Most games mix both. The design question is whether the ratio of input to output randomness matches your intended experience. Poker is mostly input randomness (you see your hand, bet accordingly) with a thin layer of output randomness (the community cards). XCOM: Enemy Unknown, infamously, felt like output randomness even when the stated hit percentages were technically input randomness — because players mentally committed to the action before the dice roll, and seeing a 90% shot miss repeatedly felt like the system was cheating them. The designers eventually responded to this perception in the sequel by introducing a "miss protection" system that made streaks less likely, which is a great example of tuning *how* randomness is delivered even when the underlying probability is unchanged.

### Feedback Loops: Snowballing and Rubber-Banding

A **feedback loop** is any system where an output becomes an input to the same system. They come in two flavors.

A **positive feedback loop** amplifies change. Getting ahead makes it easier to get further ahead. In real-time strategy games, controlling more territory gives you more resources, which lets you build more units, which lets you take more territory. In a card game, having more cards in hand means you have more options, which means you're more likely to draw good plays, which means you stay in hand advantage. Positive loops are snowballing — once the ball gets rolling, it gets bigger and faster.

Snowballing is a real design problem because it makes games feel decided before they're over. If the player who gets the first kill in a battle royale always wins because the kill gives loot that ensures the second kill, there's no reason to keep playing once you're behind. This shortens game length, increases frustration, and, paradoxically, reduces the value of coming-from-behind skill.

Designers fight positive loops with **negative feedback loops**, which resist change. A character who falls behind gets a hidden buff. A racing game gives the last-place racer slightly better items. An enemy becomes stronger the more gold the player has. Negative loops create rubber-banding — the tendency for a trailing player to catch up.

```mermaid
flowchart LR
    subgraph Positive["Positive feedback (snowball)"]
    Lead[Player takes lead] --> More[More resources] --> Strong[Stronger position] --> Lead
    end
    subgraph Negative["Negative feedback (rubber-band)"]
    Behind[Player falls behind] --> Buff[Catch-up buff] --> Closer[Closer race] --> Behind
    end
```
*Two feedback loop shapes: one compounds a lead, the other closes the gap.*

The tradeoff is that negative loops can make skill feel unrewarded. If you played brilliantly for thirty minutes to build a lead and the game then gifts your opponent resources to catch up, that can feel deeply unfair. Mario Kart's blue shell is the canonical example — beloved by casual players, deeply loathed by competitive ones — because it explicitly exists to destroy leads rather than reward the ability to stay ahead.

The art is calibration. You want enough positive feedback that early success feels meaningful and strategic investment pays off. You want enough negative feedback that games rarely end prematurely and trailing players have a reason to keep playing. The exact ratio depends on intended session length, target audience, and competitive vs. casual positioning.

### Dominant Strategies and Counterplay

A **dominant strategy** is one that is optimal regardless of what the opponent does. If one strategy is always the best choice, rational players will always choose it, and the game collapses into everyone doing the same thing. This is the death of player expression and strategic depth.

Dominant strategies emerge from several sources:

- **Raw number imbalance**: a weapon that does 20% more damage than all alternatives for the same cost is dominant by sheer arithmetic.
- **Soft dominance via safety**: a strategy that is merely good but also very safe (low risk of catastrophic failure) tends to be chosen over a strategy that has higher potential but more variance. Over many iterations, safe-and-good beats risky-and-great.
- **Ecosystem collapse**: if one unit in an RTS can counter three other units while only being weak to one that is rarely built, it is soft-dominant in most match situations.
- **Snowballing strats**: if a particular opening produces a resource advantage that never goes away, it is dominant in games where early advantage compounds.

Counterplay is the antidote. A strategy has good counterplay if there exist other strategies that specifically defeat it, those counter-strategies are reasonably accessible, and players can identify and execute them without perfect knowledge. A perfectly counterplayable game has a **rock-paper-scissors structure** at every level — no strategy wins against everything, every strategy loses to something, and the strategic game is about predicting and countering your opponent's choices.

Implementing counterplay without making a game feel like a rock-paper-scissors lottery requires that the game be legible enough for players to read what their opponent is doing and switch in response. That's what "counterplay" really means: you have enough information to recognize a threat and enough mechanical options to respond to it.

### Resource Economies: Faucets, Drains, Sources, and Sinks

Almost every game past a certain complexity has a resource economy — a system where things flow in, accumulate, and flow out. Understanding this system as a *network of flows* rather than a *pile of stuff* is the key insight of this section.

**Faucets** are the places where resources enter the system. In a strategy game, resource nodes are faucets. In an RPG, enemy drops are faucets. In a shop game, the starting budget given to each player is a faucet. Faucet design determines the **rate of resource generation**: how fast does money, health, ammo, or power flow into the game?

**Drains** (also called sinks) are the places where resources leave the system. Buying upgrades, spending ammo, dying and losing progress — these are drains. Without drains, resources pile up endlessly and eventually become meaningless. Inflation in a game economy (where gold is so plentiful it doesn't feel valuable) is caused by weak drains. The classic symptom: players have so much gold in the late game that they stop feeling any cost when they buy things.

In a well-designed economy, faucets and drains roughly balance over time, but the *flow rate* creates interesting decisions. If ammo drains quickly but refills slowly, every shot feels weighted. If health drains quickly but potions are plentiful, combat feels punchy but safe. The texture of the economy — how fast things flow — determines how decisions inside it feel.

**Sources** and **sinks** are sometimes used as synonyms for faucets and drains, but they can also describe *types* of sources. A passive source generates resources automatically over time (income per second). An active source requires player action to generate resources (killing enemies for drops). A passive source shifts focus away from moment-to-moment combat or decisions; an active source ties economy to moment-to-moment skill.

Modeled as flows rather than a pile, the same economy looks like this:

```json
{
  "resource": "gold",
  "faucets": [
    { "source": "enemy-kill", "ratePerMinute": 40 },
    { "source": "quest-reward", "ratePerMinute": 15 }
  ],
  "drains": [
    { "sink": "gear-upgrade", "ratePerMinute": 30 },
    { "sink": "repair-cost", "ratePerMinute": 10 }
  ],
  "designTarget": "net flow near zero by mid-game so upgrades stay meaningful"
}
```
*An economy as the shape a designer actually tunes: named flows in and out, with a target.*

One powerful design concept is the **resource sink loop**: an escalating system where more resources let you generate more resources, but also cost more to maintain. MMO crafting economies often try to build these — you need gold to buy materials, materials to craft items, items to earn more gold — to create a self-sustaining player-driven economy. When these loops break (as they always do with player ingenuity), the economy inflates or deflates in dramatic ways.

### Tuning Numbers

Tuning is the last mile of design — the part where you stop designing and start calibrating. Most designers think this is simple (just change the numbers) and find out it's actually very hard.

The core difficulty: changing one number almost always changes the effective value of other numbers. If you lower an enemy's health by 20%, you've effectively made all damage-dealing weapons 25% stronger. Now a weapon that was balanced suddenly overperforms. You fix the weapon, and now a skill that synergizes with it underperforms. One number change creates a ripple.

Experienced designers work from **design targets** rather than raw numbers. A design target is a statement like: "a skilled player should win this encounter in about 45 seconds, spending roughly half their ammo." You then tune the numbers to hit that target. If the encounter resolves in 20 seconds, the target tells you the encounter is undertuned (too easy) and you know *which direction* to move even if you don't know immediately *which number* to move.

A useful heuristic from game economy designer Joris Dormans: always tune the **most constrained resource** first. The resource that is most scarce will create the most strategic decisions. Tune everything else relative to it. If ammo is your most constrained resource, make sure the ammo cost of every action feels meaningful before you worry about whether gold costs are right.

### Playtesting-Driven and Data-Informed Balance

You cannot balance a game by thinking about it. The single most common balance mistake is designers reasoning about balance in the abstract and tuning numbers based on intuition, when the only way to actually know whether balance is working is to watch people play.

**Playtesting-driven balance** means you run sessions, observe what players do, measure outcomes, and then tune. You are looking for: which strategies players naturally gravitate toward, where they get stuck or feel cheated, which encounters feel unsatisfying even when technically balanced, and what the actual outcome distributions look like (do players tend to win fights with half their health, or with 5%?).

**Data-informed balance** is playtesting at scale. In a shipped live game with thousands of players, you can collect statistical data on win rates, strategy pick rates, economy trajectories, and session lengths. This is more powerful than small playtests but also more dangerous — data tells you *what* is happening, not *why*. A strategy with a 60% win rate might be overpowered, or it might just be the one beginners pick because it's easy to understand. Data without qualitative context leads to wrong decisions.

The synthesis: use playtesting to understand *why* players do what they do, and use data to understand *how prevalent* the patterns are. Neither alone is sufficient.

---

## The Workflow (copy this)

This is a repeatable procedure for auditing and fixing a balance problem in any game system.

**1. Identify the complaint in concrete terms.**
Don't start with "the game feels unfair." Start with: "In the first three levels, 70% of players die to the flame turret in the corridor." Concrete observation precedes diagnosis.

**2. Classify the problem type.**
Is this a difficulty curve problem (too hard / too easy at this point in the progression)? A feedback loop problem (the losing player can't recover)? A dominant strategy problem (one option is always chosen)? An economy problem (a resource is too scarce or too abundant)? Each type has different levers.

**3. Map the relevant system.**
Draw or write out the feedback loop or economy around the problem. What are the faucets? The drains? What feeds into the dominant strategy and what does it outcompete? You cannot fix what you cannot model.

**4. Identify candidate levers.**
List every variable that touches the problem. For a dominant strategy: the power of the strategy itself, the power of its counters, the cost of switching to counters, the accessibility of information about the strategy. For an economy drain: the drain rate, the faucet rate, the player's ability to control either.

**5. Choose the minimum-change lever.**
Pick the single lever that fixes the identified problem while touching the fewest other systems. Resist the urge to do multiple changes at once. Multiple simultaneous changes make it impossible to know what fixed the problem — or what broke something new.

**6. Form a hypothesis.**
"If I reduce the flame turret's range from 8 to 6 units, players will have more time to react to it and the first-three-levels death rate will drop toward 30% while still requiring attention." The hypothesis includes the change, the mechanism, and the predicted outcome.

**7. Test with a small sample.**
Watch 3-5 players play with the change. Don't tune again until you've observed the effect.

**8. Measure the outcome vs. the hypothesis.**
Did the death rate drop? If so, by how much? Did the change create any new problems (now players ignore the turret entirely and it feels pointless)? Adjust your model based on what you learned.

**9. Iterate, one change at a time.**
Repeat steps 5-8 until the problem is fixed. Resist the impulse to batch changes — it's tempting, but it destroys your ability to learn.

**10. Document the design intent.**
Write down what the system is *supposed to do*, what tradeoffs you accepted, and what you changed and why. Future you (or a collaborator) will thank you when a new feature breaks this system six months from now.

---

## Produce the Artifact

The lesson handle is: **Find a dominant strategy or balance flaw in a game and propose one specific lever — a number, a feedback loop, a randomness change — that fixes it without breaking everything else.**

Here is how to complete this for any game you choose.

**Step 1: Choose a game and observe it with fresh eyes.**
Pick a game you know well — well enough that you've noticed something that feels off. It doesn't need to be a game you think is badly designed; even excellent games have interesting balance tensions. Play it, or watch someone else play it, with the explicit question in mind: "Is there a strategy that is always optimal, a moment that always feels unfair, or an economy that loses meaning somewhere?"

**Step 2: Name the flaw specifically.**
Write one sentence describing the problem as a player experience: "In [game], [strategy/mechanic] is always the best choice because [reason], which means players who use it consistently outperform players who don't, regardless of other decisions." Or: "In [game], when a player falls behind in [resource], they cannot recover because [mechanism], which means losing feels inevitable rather than recoverable."

**Step 3: Classify it.**
Is this a dominant strategy (the problem is one option outcompeting all others)? A feedback loop problem (snowballing or runaway leader / inability to rubber-band)? A difficulty curve problem (a spike where it shouldn't be)? An economy problem (a resource that inflates or deflates in a way that removes meaningful choices)? A randomness problem (output randomness that punishes committed decisions unfairly)?

**Step 4: Map the lever.**
Name one specific change. Not a general direction ("make it weaker"), but a precise lever: "Reduce the spawn rate of [resource] from one per 30 seconds to one per 45 seconds." Or: "Change the damage of [weapon] from 120 to 95." Or: "Add a negative feedback loop: when a player is more than 500 gold behind their opponent, their income rate increases by 10%." Or: "Change the [random event] from output randomness (resolved after the player commits) to input randomness (revealed before the player decides)."

**Step 5: Reason through the second-order effects.**
Ask: if this lever is pulled, what else changes? Does the fix create a new dominant strategy? Does it make a previously balanced system under- or over-powered? Does it change the feel of a resource or mechanic in an unintended direction? Walk through three plausible second-order effects and argue why they are acceptable or why they wouldn't happen.

**Step 6: Write your proposal.**
One paragraph: the flaw, the proposed lever, the expected primary effect, and one sentence addressing why you believe the fix doesn't break anything else. This is the form your artifact takes.

Here is an example. In a hypothetical action RPG, the "parry" mechanic allows players who master it to take zero damage from any attack, making all other defensive options — dodge rolling, blocking with shields, using ranged positioning — essentially pointless for skilled players. The dominant strategy is to use parry on everything. A fix: add a stamina cost to successful parries equivalent to 20% of the player's maximum stamina bar. Now parrying is still very powerful and rewarding, but players who parry every attack will run out of stamina and be forced into a vulnerable recovery window, which creates natural openings for enemies and makes other defensive options competitive for players who want to manage stamina differently. The second-order concern is that this nerf might make parrying feel punishing for beginners who are already finding it difficult — but since beginners are not currently parrying everything (they can't yet), the stamina cost falls disproportionately on the players for whom parry is already dominant.

---

## Pitfalls

**1. Changing multiple variables at once.**
When one balance pass involves five simultaneous changes, you cannot know which of the five fixed the problem. If something breaks three patches later, you have no idea which change is responsible.
*Fix:* One change per iteration whenever possible. If you must batch (e.g., a weapon rework that touches damage, range, and fire rate together), document the intent of each change separately so you can isolate the effect of each one later.

**2. Balancing for your own skill level.**
Developers play their game for thousands of hours and develop skills far beyond their intended audience. What feels "too easy" to a developer may be exactly right for a skilled player in the target audience. What feels "appropriately challenging" to a developer may be wall-like difficulty for someone new.
*Fix:* Playtest with players who are explicitly at the intended skill level. Watch, don't guide. Your job in a playtest is to observe, not to correct the player's approach.

**3. Balancing in a vacuum — ignoring the ecosystem.**
You balance a single weapon without considering that three other weapons synergize with it. You nerf a strategy without considering that it was the main counter to another strategy that now becomes dominant.
*Fix:* Before any balance change, ask: "What does this interact with?" Map the relevant ecosystem before touching a lever.

**4. Confusing "nobody uses it" with "it's too weak."**
A strategy might have low pick rate not because it's underpowered but because it's complex, counterintuitive, or requires knowledge that most players don't have. Buffing it because it has low usage will make it overpowered once players learn it.
*Fix:* Watch players attempt to use the strategy. If they fail because the strategy is genuinely weak, it's underpowered. If they fail because they don't understand how to use it, the problem is clarity or teaching, not power level.

**5. Treating randomness as the enemy of balance.**
Some designers try to solve balance problems by removing all randomness, believing deterministic systems are inherently fairer. This produces games where optimal play is always obvious and luck can never save a losing player or punish a sloppy winner.
*Fix:* Distinguish input randomness from output randomness. Input randomness (draw your hand, then decide) adds variety and strategic depth without undermining decisions. Keep randomness; tune its type and magnitude.

**6. Ignoring the emotional arc of difficulty.**
Balance is often analyzed statistically — win rates, time-to-kill, damage-per-second — and those metrics can all be "correct" while the game still feels terrible. A fight where players win in 45 seconds with 50% health left every time is statistically balanced but experientially hollow.
*Fix:* Supplement statistical targets with emotional targets: "This fight should feel close at the end." "The player should use one consumable." "The player should have a clear near-death moment before winning." Tune toward those feelings as well as the numbers.

**7. Rubber-banding so aggressively that winning feels pointless.**
Negative feedback loops are essential, but overdone they punish success. If every time you get a lead the game punishes you for it, skilled play feels unrewarded and the game feels arbitrary.
*Fix:* Rubber-banding should make a comeback *possible*, not *automatic*. The trailing player should need to execute well to capitalize on the statistical advantage the loop provides. Test by asking: does a highly-skilled player still win most of the time against a less-skilled player, even when the rubber-band is firing?

---

## Terms Used

- **Difficulty curve**: The shape of challenge over time in a game; ideally rises in step with player skill growth.
- **Pacing**: The rhythm of high-tension and low-tension moments within a game session; borrowed from narrative and music.
- **Fair difficulty**: A design quality where every failure is understandable and correctable by the player.
- **Punishing difficulty**: Failure caused by incomplete information, unforeseeable variance, or insurmountable skill gaps; may be intentional (genre contract) or a design flaw.
- **Symmetric balance**: A game state where all players or factions have identical tools; balance is achieved by ensuring no single strategy dominates.
- **Asymmetric balance**: A game state where players or factions have different tools; balance is achieved by functional equivalence — equal win rates between skilled players using different means.
- **Functional equivalence**: Different tools that, when mastered, produce roughly equal outcomes; the goal of asymmetric balance.
- **Input randomness**: Randomness that is revealed before the player makes a decision, expanding the decision space.
- **Output randomness**: Randomness that is resolved after the player commits to a decision, potentially overruling their choices.
- **Positive feedback loop**: A system where success produces conditions that make further success more likely; associated with snowballing and runaway leader problems.
- **Negative feedback loop**: A system where success produces conditions that slow further success or help the losing side; associated with rubber-banding.
- **Snowballing**: The runaway leader dynamic produced by unchecked positive feedback loops.
- **Rubber-banding**: The comeback mechanic produced by negative feedback loops; keeps trailing players in the game.
- **Dominant strategy**: A strategy that is optimal regardless of what the opponent does; its existence collapses strategic variety.
- **Counterplay**: The design property that ensures every strategy can be specifically countered by accessible, identifiable alternatives.
- **Faucet / source**: Any mechanism through which resources enter the game system.
- **Drain / sink**: Any mechanism through which resources leave the game system; critical for preventing inflation.
- **Resource economy**: The full system of faucets, drains, and the decisions players make about managing flows between them.
- **Inflation (in-game)**: A condition where resources are so abundant that spending them loses meaning; caused by weak drains relative to faucets.
- **Design target**: A specific, observable outcome a designer aims for (e.g., "encounter should take 45 seconds and cost half the player's ammo"); used to guide tuning decisions.
- **Playtesting-driven balance**: Balance adjusted through direct observation of how real players interact with a system.
- **Data-informed balance**: Balance adjusted using statistical data from large player populations; powerful but requires qualitative context to interpret correctly.
- **Tuning**: The process of adjusting numeric values and parameters to achieve design targets; distinct from design itself.
- **Pick rate**: In competitive or live games, the percentage of players who choose a given option (character, strategy, weapon); low pick rates and high pick rates are both signals worth investigating.

---

## Going Deeper

**Practice before moving on:**

- Pick any game you own and play one session with the explicit goal of finding the moment where the economy loses meaning (usually: "when did I stop caring about earning the main resource?"). Write one sentence describing when it happened and why.
- In a multiplayer or competitive game you know, identify what you believe is the current strongest strategy. Ask: what specifically makes it dominant — raw power, safety, ecosystem positioning, or snowball potential? Then propose a single-number or single-mechanic change that addresses the root cause rather than just reducing its raw power.
- Watch a speedrun of a game you've played. Speedruns are essentially extreme dominant-strategy demonstrations — the runner has found the path of absolute least resistance through the system. Observe what the speedrun exploits and ask whether those exploits break the experience for a normal player, or whether they only matter at the extreme of optimization.
- Read any postmortem from GDC Vault or Game Developer magazine where a team discusses their balance process. The most instructive thing is usually what they got wrong and why.

**Read or watch:**
- Joris Dormans's work on machinations (the formalism for modeling game economies as networks of flows) is the clearest treatment of economy design that exists.
- The XCOM 2 balance postmortems are excellent case studies in how data from a shipped game revealed things internal playtesting missed.
- For feedback loop theory at depth, Mark Rosewater's writing on Magic: The Gathering design (his "Making Magic" archive) is dense with real examples from twenty-plus years of live balance work.

**Bridging to the next rung:**

Balance operates at the level of the whole system — the economy, the meta, the aggregate of all sessions. But players don't experience the system in aggregate; they experience it one encounter, one room, one level at a time. Rung 7 zooms in from the macro to the micro: how you design a specific space, encounter, or moment so that the systemic balance you've worked to achieve actually *feels* correct to the player in the instant they experience it. A perfectly balanced game with badly designed levels will still feel unfair — because level design is where abstract balance becomes concrete player experience.

The skills you've built here — reading feedback loops, identifying dominant strategies, managing resource flows — are the analytical tools you'll use to audit individual encounters in Rung 7. The question stops being "does this strategy win too often globally?" and becomes "does this room give the player enough information and enough options to engage with the balance we've set up?" That translation from systemic to spatial is the core challenge of the next rung.
