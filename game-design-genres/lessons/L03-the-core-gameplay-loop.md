# L03 — The Core Gameplay Loop: Act, Sense, Adapt, Repeat

> **The loop is the game**: everything else is decoration around the cycle the player runs ten thousand times.

**Tier:** Novice  ·  **Lesson handle:** Diagram the core loop of a game in four to six steps and explain, for each step, what pulls the player into running it again.

---

## Intuition

Imagine you are sitting at a slot machine — not because gambling is good, but because the slot machine is the most naked possible version of a gameplay loop. You pull the lever. Reels spin. An outcome flashes. Your brain processes a win or a loss. You decide whether to pull again. That is it. That is the whole loop. Five steps, maybe three seconds, repeated hundreds of times.

Now imagine the same skeleton dressed in better clothes. In *Tetris*, you scan the well, rotate the falling piece, place it, lines clear (or don't), the well shifts, a new piece drops, and you are already scanning again before the old decision has fully resolved. In *Dark Souls*, you read an enemy's posture, commit to an attack or a dodge, the blow lands or the dodge trades, you check your stamina bar and the enemy's health, and you are back to reading their posture. In *Minecraft*, you notice a gap in your inventory, you walk toward a resource node, you mine it, the item drops into your bag, the gap fills, and your eye is already catching the next gap.

The verb changes. The skin changes. The loop shape — act, receive feedback, assess consequence, decide again — does not change. It is the heartbeat of every game ever made.

The analogy that will serve you throughout this lesson: think of the core loop as a song's **chorus**. A good chorus can be repeated twenty times in an evening and feel earned every single time, because each verse (the longer loops, the story, the progression system) makes the chorus land a little differently. A bad chorus gets old after two listens. The designer's job is to write a chorus good enough to survive ten thousand plays without going stale.

---

## What's Actually Happening

### The Four-Part Cycle

Game designers carve the loop into different pieces depending on their discipline — some use two steps, some use six, some draw it as a figure-eight. The most durable model has four beats:

**1. Action.** The player makes a choice and executes it. This is where the game's verb lives (L02). Swing the sword. Place the block. Fire the shot. Move the unit. The action is the player speaking to the game system in the game's language.

**2. Feedback.** The game responds. Something changes in the world state, and that change is communicated back to the player through sight, sound, vibration, or some combination. Health bar drops. Enemy staggers. Score ticks up. A sound effect fires. Particles spray. The feedback is the game speaking back to the player.

**3. Consequence.** The new world state differs from the old one in a way that matters. The enemy is now weaker. The map now has a hole. The player's resources are depleted or augmented. Consequence is distinct from feedback because feedback is perceptual (you see and hear it immediately) while consequence is strategic (it changes what is possible or necessary in the future). Many amateur designs conflate these two — they give the player vivid feedback but no meaningful consequence, and the loop feels hollow.

**4. Decision.** The player reads the new state, weighs options, and selects the next action. Sometimes this is nearly unconscious — a Tetris player reacts to the new piece before they are aware of deciding. Sometimes it is slow and deliberate — a chess player studying the board for minutes. The quality of the decision space is what separates interesting loops from merely functional ones.

After the decision, the cycle begins again. Action. Feedback. Consequence. Decision. Forever.

```mermaid
flowchart LR
    A[Action] --> F[Feedback]
    F --> C[Consequence]
    C --> D[Decision]
    D --> A
```
*The core loop's four beats, closing back on themselves rather than ending.*

### Moment-to-Moment vs. Nested Longer Loops

The core loop is the tightest version of this cycle — the one that runs every few seconds. But nearly every successful game wraps that tight loop inside progressively larger loops, like Russian nesting dolls:

- **The micro loop** (seconds): the moment-to-moment action. Kill this enemy. Place this block. Dodge this attack.
- **The mid loop** (minutes): a self-contained objective. Clear this room. Build this structure. Complete this puzzle.
- **The macro loop** (hours): the session arc. Level up this character. Unlock this zone. Finish this chapter.
- **The mega loop** (days, weeks): the campaign or prestige cycle. Finish the game. Reach the leaderboard. Unlock New Game Plus.

Every outer loop is powered by the inner loop. The mid loop keeps the player engaged through the micro loop by providing direction — you know *why* you are killing this particular enemy. The macro loop keeps the player returning across sessions by providing stakes — your character grows, your save file deepens, your record in the leaderboard persists. Strip out the outer loops and you have an arcade game. Strip out the inner loop and you have a narrative experience or a walking simulator (which are valid but deliberately deemphasize the loop).

The core loop concept refers specifically to the tightest loop — the micro loop — because that is the loop the player actually lives inside. If the micro loop is bad, no amount of macro-loop polish will save the game. Players will bounce off before the macro structures even become visible.

### The Thirty-Second Heuristic

Bungie's design team, working on the original *Halo: Combat Evolved*, coined a phrase that has since become something of a design aphorism: "thirty seconds of fun." Their insight was that the game's core combat loop — encounter enemies, use terrain and weapons, eliminate threats, advance — should be satisfying in a single thirty-second burst. Everything else in the game was a structure for delivering that burst over and over.

The number "thirty seconds" is not a law. Some games have two-second micro loops (a rhythm game hitting a single note). Some have three-minute loops (a *XCOM* turn where you manage eight soldiers). But the heuristic captures something real: the core loop needs to be short enough that the player can complete it many times per session, and it needs to be good enough that completing it many times does not exhaust its appeal.

When you are designing or analyzing a core loop, ask yourself: what is the shortest meaningful cycle? How long does one full revolution take? Is that revolution self-contained enough to feel complete, even if nothing else in the game exists? If the answer is no — if one revolution of the loop only makes sense in the context of the tenth or hundredth revolution — you likely have a loop legibility problem.

### Why the Loop Must Survive Repetition

Here is the designer's central challenge: the player will run this loop hundreds or thousands of times. On the first run it is novel. On the fiftieth run it is familiar. On the five hundredth run it is either a deeply satisfying ritual or a numb grind. The difference between ritual and grind is not solely about how much the loop changes (though variability helps) — it is about how much the player continues to *feel* each beat.

Three mechanisms keep loops engaging under repetition:

**Variance.** The loop's inputs and outputs change from iteration to iteration. In a card game, your hand is always different. In a platformer, the obstacles shift. In a roguelike, the map is procedural. Variance ensures that even a player who has mastered the loop still faces novel configurations. Pure variance without mastery, however, feels random and unfair.

**Mastery gradient.** The loop rewards skilled execution. A beginner and an expert running the same loop in *Street Fighter* are having different experiences, even if the loop structure is identical, because the expert sees opportunities the beginner cannot perceive. Mastery gradients extend the loop's lifespan by ensuring there is always room to improve.

**Stakes escalation.** The outer loops provide higher stakes for each inner loop. Killing an enemy in the first level of a roguelike is almost the same action as killing an enemy on the final floor, but the consequences are different — you have built up forty minutes of a run. Each inner loop iteration carries more weight. Stakes escalation is the reason players feel more tense in the final minutes of a session than the first.

A well-designed loop usually employs all three. Pure variance without mastery is a slot machine. Pure mastery without variance is a math problem. Pure stakes without the other two is anxiety. The balance differs by game — *Solitaire* leans on variance, *Tetris* leans on mastery, *Dark Souls* leans on stakes — but all three elements are present in some form.

### Loop Legibility and the Player's Mental Model

A loop is only as good as the player's understanding of it. **Loop legibility** is how clearly the game communicates to the player what the loop is, what each beat does, and what determines outcomes.

Think about the moment a new player first sits down. They do not know what the loop is. They have to discover it. If the loop is legible, they figure it out in one or two cycles: "I attack, damage numbers appear, the enemy dies, I get loot, I use loot to attack better — I see." If the loop is illegible, they run the cycle several times without understanding which of their actions caused which outcomes: "I attacked? Something happened? Am I winning?"

Illegibility breaks down into a few failure modes:

- **Delayed feedback**: the consequence of an action appears so late that the player cannot connect it to the action. If pressing a button now causes something to happen in thirty seconds, the player has likely already taken twelve other actions and will not know what they caused.
- **Noisy feedback**: so many things change at once that the player cannot isolate the signal. Explosions everywhere, numbers everywhere, characters talking — the player's attention cannot land on what matters.
- **Hidden consequence**: the world state changed meaningfully but the change was not communicated. The enemy has less health, but nothing in the visual or audio design told the player that. (This is the "healthbar-less enemy" problem that many games solve by showing some form of hit reaction — a wince, a flash, a stagger.)
- **Missing agency**: the player does not understand that their choice matters. If the game's decision space is so narrow that every option leads to the same outcome, the player correctly infers that the decision beat of the loop is irrelevant. This is often called a "fake choice."

The player builds a **mental model** of the loop — an internal map of cause and effect — and uses that model to make predictions and decisions. A legible loop is one where the mental model the player builds matches the actual model the game runs on. When these diverge, the player feels cheated, confused, or incompetent for reasons they cannot articulate. When they converge, the player feels skilled and in control even when losing.

Building legibility is partly a feedback design problem (make consequences visible) and partly a tutorial design problem (sequence the player's discovery of the loop so they understand each beat before complexity is added). Both are outside the scope of this lesson but are worth keeping in mind as you study loops in games you play.

---

## The Workflow (copy this)

Use this procedure any time you want to analyze or design a core loop.

**Step 1: Name the game.**
Pick one game you know well, or one you are designing. Keep it specific — not "a shooter" but "*Halo: Combat Evolved* on the third level."

**Step 2: Find the tightest cycle.**
Watch yourself play, or imagine playing, for sixty seconds. What is the single shortest meaningful sequence that repeats? Write it out in plain English. Do not worry about making it elegant yet.

*Example: "I spot an Elite. I throw a plasma grenade. It sticks. The Elite panics and runs into its allies. They all die in the blast. I advance to cover."*

**Step 3: Break the cycle into beats.**
Rewrite the sequence using the four-part framework: Action / Feedback / Consequence / Decision. It is okay if some beats are implicit or fast.

*Example:*
- *Action: Throw grenade.*
- *Feedback: Grenade sticks; orange light flashes on the Elite; alarm sound plays.*
- *Consequence: Elite is panicking and about to die; cluster of enemies is about to scatter.*
- *Decision: Do I advance now, or wait for the blast and then advance?*

**Step 4: Label the pull.**
For each beat, write one sentence explaining what pulls the player forward to the next beat. What makes the player *want* to see what happens next?

**Step 5: Test the loop in isolation.**
Mentally strip away all the outer loops — no campaign, no progression, no story. If you only had this one cycle, repeated in a neutral environment, would it hold your attention for two minutes? Five? What breaks first?

**Step 6: Identify what keeps it fresh.**
Which of the three mechanisms applies — variance, mastery gradient, stakes escalation? Where is the freshness coming from? Where might it run dry?

**Step 7: Map the nesting.**
Now zoom out. What is the mid loop that contains your micro loop? What is the macro loop that contains the mid? Draw a quick three-circle diagram — micro inside mid inside macro — and label each ring with its approximate duration and its reward or objective.

---

## Produce the Artifact

The lesson handle asks you to: **diagram the core loop of a game in four to six steps and explain, for each step, what pulls the player into running it again.**

Here is how to deliver that for self-check purposes.

**Choose a game you know cold.** The more you know it, the more honest and specific your diagram can be. Do not choose a game because it seems impressive — choose one you can describe from memory.

**Draw the loop as a cycle, not a list.** The most important thing your diagram communicates is that the sequence is circular — the last step leads back to the first. A numbered list implies a sequence with a start and an end. A circle or a loop-back arrow makes the repetition visible. You can draw this on paper, in a notes app, or as a quick Mermaid diagram. The medium does not matter; the circularity does.

**Four to six steps is the right grain.** Fewer than four and you are probably glossing over a beat that matters. More than six and you are probably capturing micro-decisions within a beat rather than the beats themselves. If you find yourself with eight steps, look for two that can be merged.

**For each step, write one to three sentences on the pull.** The "pull" is what causes the player to proceed. It should be specific to that step — not a generic "it is fun" but a description of what perceptual or strategic signal carries the player forward. Some useful prompts:
- What does the player *want* to find out?
- What *promise* does this step make about the next step?
- What *incompleteness* does this step leave that the next step resolves?

**Self-check question:** After completing your diagram, ask: could a person who had never played this game understand the loop from my diagram alone? If yes, the diagram is good. If they would need you to explain it verbally, your labels are too abstract.

**Example output (abbreviated) — *Celeste*:**

```
[1] Attempt room → [2] Die / succeed → [3] Respawn instantly / advance → [4] Assess what went wrong / right → back to [1]
```

Pull at each step:
1. *Attempt room* — the player can see the exit and believes they can reach it; the layout makes the path legible but not obviously safe.
2. *Die / succeed* — immediate, unambiguous outcome with a sharp audio-visual signal; no loading screen; consequence is zero-cost on death (instant respawn to same room).
3. *Respawn instantly / advance* — the game removes all friction from the retry; the player is back in the loop in under one second, and the room has not changed, so their learning from the previous attempt is immediately applicable.
4. *Assess* — the player has a new piece of information about which section killed them; they form a hypothesis about what to try differently; the decision space is clear (what to change).

The instant respawn at step 3 is what makes *Celeste*'s loop exceptional: it removes the consequence of failure so completely that the player never dreads dying — they just want to try again.

---

## Pitfalls

**1. Describing the story, not the loop.**
"First you explore the map, then you find the dungeon, then you fight the boss, then you get the key" — this is a macro-level quest structure, not a core loop. The core loop is what happens every thirty seconds, not every thirty minutes.

*Fix:* Ask yourself: how many times does this sequence run per session? If the answer is "once or twice," it is a macro structure. The core loop runs dozens or hundreds of times per session.

**2. Writing a linear sequence instead of a cycle.**
Listing six steps without indicating that step six leads back to step one misses the fundamental insight: the loop is a loop. The player does not reach an end — they re-enter.

*Fix:* Draw an arrow from your last step back to your first. If that arrow feels forced or wrong, you have probably mis-identified where the loop closes.

**3. Making "feedback" and "consequence" the same step.**
Feedback is immediate and perceptual. Consequence is strategic and lasting. They can be nearly simultaneous but they are different things. Conflating them causes you to miss the cases where a game has vivid feedback but no real consequence (common in games that feel "shallow") or meaningful consequence with poor feedback (common in strategy games that new players find opaque).

*Fix:* For each feedback item you list, ask: "Does this change the strategic situation, or does it just tell me what happened?" If it only tells you what happened, it is feedback. If it changes what is possible or necessary next, it is consequence.

**4. Ignoring the decision beat.**
Many first-attempt loop diagrams jump from consequence straight back to action, skipping the decision. This makes it look like the game is playing itself.

*Fix:* Explicitly label the decision: what options does the player face? Even if the decision is very fast (a reflex action in a fast game), naming it forces you to ask whether the decision space is meaningful.

**5. Choosing a loop that is too large.**
If your "core loop" takes ten minutes to complete one cycle, you have identified the mid loop or macro loop, not the micro loop. The micro loop is what the player does moment to moment, not session to session.

*Fix:* Find the shortest sub-cycle inside the loop you described. That is your core loop. The longer cycle you found is a genuine loop too — it just belongs at a different nesting level.

**6. Describing a loop that never changes.**
If your loop diagram is identical on the first play and the five hundredth play — same steps, same outcomes, same decisions — you have found a loop that will go stale. Most games introduce variance, mastery depth, or escalating stakes to prevent this.

*Fix:* Annotate your diagram with at least one mechanism that changes across repetitions. Even a simple note — "enemy patterns randomized" or "player gets stronger over time" — forces you to think about longevity.

---

## Terms Used

- **Core loop (primary loop):** The tightest repeating cycle of action and response in a game; what the player does moment to moment, repeated many times per session.
- **Micro loop:** The shortest self-contained action cycle; equivalent to the core loop in most uses.
- **Mid loop:** A medium-duration cycle (typically minutes) that contains many micro loops and has its own objective and reward.
- **Macro loop:** A long-duration cycle (typically hours) that spans a session or multiple sessions and drives progression.
- **Mega loop:** The full campaign or prestige cycle; spans days or weeks.
- **Action beat:** The step in the cycle where the player makes a choice and executes it.
- **Feedback:** The immediate perceptual response from the game — what the player sees and hears as a direct result of their action.
- **Consequence:** The strategic change to the world state that results from the action; what is different about the situation going forward.
- **Decision:** The step where the player reads the new world state and selects their next action.
- **Loop legibility:** How clearly a game communicates its loop structure, cause-and-effect relationships, and decision space to the player.
- **Mental model:** The internal map of cause and effect that the player builds from playing; the player's understanding of how the game's rules work.
- **Variance:** Differences in the loop's inputs or outputs across iterations, providing novelty and requiring adaptation.
- **Mastery gradient:** The property of a loop that rewards increasingly skilled execution, extending the loop's lifespan by giving skilled players more agency.
- **Stakes escalation:** The mechanism by which outer loops make individual inner loop iterations carry more weight over time.
- **Pull (motivational pull):** What causes a player to proceed from one beat of the loop to the next; the anticipatory reward or unresolved tension that drives continuation.
- **Thirty-second heuristic:** The informal principle (popularized by Bungie in *Halo* development) that the core loop should be satisfying in isolation within a short burst, ensuring it can sustain hundreds of repetitions.
- **Grind:** The experience of a loop that has lost its pull through overrepetition; mechanical continuation without genuine engagement.
- **Ritual:** The positive version of grind; a loop performed so many times it becomes comfortable and pleasurable precisely because of its familiarity and the player's mastery of it.

---

## Going Deeper

**Before moving to the next rung, practice these:**

1. Diagram the core loop of three different games — one you love, one you think is mediocre, and one you have only watched someone else play. Compare your diagrams. The mediocre game's loop usually reveals its weaknesses clearly when written out: often a consequence beat that does not change anything, or a decision beat with only one real option.

2. Play a single game for fifteen minutes and count how many times you complete one full micro-loop cycle. Then count how many times you complete one full mid-loop cycle. The ratio tells you a lot about the game's pacing philosophy. Action games tend toward ten-to-one or higher. Strategy games tend toward three-to-one.

3. Find a game where you hit the grind wall — where the loop stopped feeling engaging. Go back to your four-beat framework and identify which beat lost its pull first. Was the feedback still satisfying? Was the consequence still meaningful? Was the decision space still interesting? Usually one beat degrades before the others, and it reveals a design fragility.

4. Read Marc LeBlanc's "8 Kinds of Fun" taxonomy (freely available online as part of the MDA framework paper — Hunicke, LeBlanc, Zubek, 2004). It gives you a vocabulary for *why* specific loops feel the way they feel. You do not need to agree with every category, but the framework will sharpen your ability to articulate pull.

5. Watch a speedrunner play a game you know casually. Speedrunners have internalized the core loop so deeply that they have collapsed the decision beat almost to zero — they act, read feedback, and act again at a pace a new player cannot consciously follow. Watching this helps you see the loop's skeleton without the cognitive load of playing.

**Bridging to L04 — Game Feel and Juice:**

You now understand the loop: the four beats, the nesting, the longevity mechanisms, the legibility challenges. But so far we have been talking about the loop in almost purely logical terms — what changes, what decision follows, what consequence obtains. We have not talked much about how the loop *feels* in the body.

When you throw that plasma grenade in *Halo* and it sticks to the Elite, there is a fraction of a second — the Elite goes wide-eyed, a sticky orange light pulses, a brief alarm tone plays — that is almost entirely non-informational. It does not tell you anything you did not already know. But it feels *fantastic*. That feeling is not an accident. It is designed.

L04 is about that feeling: game feel, juice, and the art of making every beat of the loop register in the player's nervous system, not just their strategic mind. Understanding game feel will teach you that a loop can be logically sound and still feel bad to play — and that making it feel good is a craft discipline as deep and demanding as the structural design you have just learned.

The loop is the heartbeat. Game feel is the muscle memory that makes the heart beat strong.
