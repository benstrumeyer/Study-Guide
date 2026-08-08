# L09 — Systems Design and Emergence: When Mechanics Combine

> **The rules are simple; the game is not**: emergent depth is what happens when two small ideas interact in ways you never wrote down.

**Tier:** Expert  ·  **Lesson handle:** Take two simple mechanics and design a third interaction between them that yields emergent depth — more interesting situations — rather than just more complexity.

---

## Intuition

Picture a kitchen with three ingredients: eggs, flour, and butter. Each one on its own is not much. But the moment you combine them under heat, you get a cake — a thing that has entirely new properties that none of the three ingredients possessed alone. A cake can be frosted. It can be sliced into social portions. It can be a birthday centerpiece. None of that is implicit in an egg.

Now imagine a fourth cook walks into that kitchen and says, "We should add a fourth ingredient to make things more interesting." They add food coloring. Now the cake is blue. It's still a cake. You have added complexity — there are more things in the bowl — but you have not added any new depth, because food coloring does not interact with any of the existing ingredients in a way that produces new situations. You can only ever have a colored cake.

That is the central distinction of this lesson: **depth is not the same as complexity.** Depth comes from interactions that multiply what is possible. Complexity comes from adding more stuff.

A systems designer's job is to be the cook who looks at eggs and flour and butter and says, "What if I introduced *heat* as a mechanic?" Heat is not a new ingredient. It is a new interaction surface. And suddenly the same three components can produce scrambled eggs, crepes, a soufflé, a hard-boiled egg, or a meringue depending on how you apply it. You have not increased the number of ingredients. You have increased the number of situations.

Hold that image. The rest of this lesson is the technical explanation of why it works, and how to do it deliberately.

---

## What's Actually Happening

### Systemic vs. Scripted Design

Every game contains both scripted and systemic elements, but they represent two fundamentally different design philosophies.

**Scripted design** works by authoring specific outcomes. The designer writes, "When the player reaches this point, the bridge collapses." The player experiences exactly the collapse the designer intended. It is reliable, cinematically controllable, and emotionally precise. The downside is that it scales linearly: every new experience requires new authorship. Once you have seen the bridge collapse, there is nothing more there for you.

**Systemic design** works by authoring rules that govern how objects behave with and toward each other, and then allowing outcomes to emerge from those rules at runtime. The designer writes, "Structures with high load and low support integrity will collapse when force is applied." Now any bridge in any situation might collapse under the right conditions, and the player can reason about bridges in general, exploit that rule deliberately, or stumble into it as a surprise. One rule produces many situations.

Most games exist on a spectrum. A game that is 100% scripted is essentially a linear movie. A game that is 100% systemic is a simulation that may be interesting or may be unplayable noise. Great systemic games — *Dwarf Fortress*, *RimWorld*, *The Legend of Zelda: Tears of the Kingdom*, *Hades*, *Spelunky*, *Into the Breach* — find the point on that spectrum where the systems are coherent enough for the player to reason about them, but generative enough that the player keeps encountering situations they have not seen before.

The craft of systems design is knowing where to place that dial, and how to build rules that stay on the right side of it.

### Interlocking and Orthogonal Mechanics

Not all mechanic combinations are created equal. The vocabulary designers use to describe combination quality is important here.

**Interlocking mechanics** are mechanics that modify or depend on each other. In *Spelunky*, the rope mechanic and the bomb mechanic interlock: you can use a bomb to create a hole, then use a rope to safely descend through it. Neither mechanic was designed with that specific use in mind, but because they operate on shared substrate (the terrain), they produce it naturally.

**Orthogonal mechanics** are mechanics that are maximally independent — they operate on different parts of the game state and create different kinds of decisions. Will Wright famously described Tetris as a nearly perfect orthogonal set: movement and rotation are independent actions, they act on the same piece, and together they create a decision space that is compact but rich. Neither one makes the other redundant.

The goal in systemic design is to find a mechanic set that is both orthogonal (so each mechanic is doing unique work) and interlocking (so mechanics speak to each other and create combined situations). This is a hard balance. Mechanics that are purely orthogonal produce parallel play rather than systemic depth — the player is switching between separate modes, not weaving them together. Mechanics that fully overlap produce redundancy — why use the sword if the bow does the same thing better?

The sweet spot is what some designers call **convergent orthogonality**: mechanics that approach shared problem spaces from different angles. In *Breath of the Wild*, cooking, climbing, temperature, and weapon durability are all orthogonal — they each govern different things — but they all converge on the same underlying problem: survival in a hostile world. A cold mountain requires either cooking warming food, wearing the right equipment, or finding a flame source. Three different mechanics, one problem space, multiple valid player paths.

### Depth vs. Complexity

This distinction comes up constantly in design circles, and it is worth being precise about it.

**Complexity** is the amount of information a player must hold in working memory to play the game at all. A game with 200 unique item effects has high complexity. A game where each unit type has 12 different statistics has high complexity. Complexity is a cost that the player pays upfront.

**Depth** is the amount of meaningful variation in outcomes that a player can explore across many hours of play. A game is deep if skilled players are still discovering new approaches after 100 hours. Depth is a return that the player receives over time.

The relationship between the two is not linear. You can have:

- **Low complexity, low depth**: Tic-tac-toe. Simple rules, solved in minutes.
- **Low complexity, high depth**: Go, Chess, Tetris. Simple rules, effectively infinite exploration. This is the holy grail.
- **High complexity, low depth**: Many bad deck-builders. Hundreds of cards, but the correct play is always obvious once you know the right combo.
- **High complexity, high depth**: Many late-game spreadsheet games. Rewarding for enthusiasts but inaccessible to most.

The systems designer's goal is almost always to move the needle toward low complexity and high depth. Every piece of unnecessary complexity added to a system is a tax on the player's attention that should be justified by the depth it enables. If you cannot articulate how a rule generates new meaningful situations, it is probably just complexity.

### Emergent Gameplay: The Technical Mechanism

Emergence is not magic. It is a predictable consequence of designing mechanics that operate on shared state with overlapping or adjacent effects.

Here is the mechanism, stated plainly: **when mechanic A modifies some part of the game state, and mechanic B reads or reacts to that same part of the game state, you get an interaction.** When the interaction produces a third outcome that neither mechanic produces on its own, you have emergence.

In *Minecraft*, the fire mechanic modifies the material state of blocks (flammable → burning → absent). The gravity mechanic reads structural support state (supported → unsupported → falls). These two mechanics do not directly reference each other. But fire can burn through the wooden support pillar of a structure, which changes the structural support state of every block above it, which triggers gravity, which causes a collapse. The designer did not write "if fire touches a pillar, collapse the structure." The collapse is emergent — it falls out of the intersection of two independent rules.

```mermaid
flowchart LR
    A["Mechanic A: fire<br/>writes block state to burning"] --> S[("Shared substrate:<br/>block state")]
    B["Mechanic B: gravity<br/>reads support state"] --> S
    S --> E["Emergent outcome:<br/>burned pillar collapses the structure"]
```
*Emergence lives where two independent mechanics read and write the same state — neither rule mentions the other.*

The key insight is that emergence is enabled by **shared substrate**. If fire acted on a completely separate layer of the game world from gravity, they would never interact. It is because they both operate on the same set of blocks with the same physical properties that they can combine.

This is why systemic design demands consistent, queryable world state. Every object in a well-designed systemic game has a coherent model — it has properties that any mechanic can read, and any mechanic can modify — and those modifications persist. A rock that has been hit by fire should be hot. A hot rock should melt ice. Ice that has melted should become water. Water should flow downhill. That chain is only possible if every step leaves a consistent footprint in the world state that the next mechanic can find.

*Tears of the Kingdom* is the contemporary gold standard for this. Almost every material in Hyrule has a coherent set of properties (flammable, conductive, magnetic, adhesive, buoyant, etc.), and the physics engine applies universal rules to those properties. The developers did not script "here is a puzzle where you use magnetism." They built magnetic properties into iron objects and let players discover magnetism-based solutions across thousands of different situations.

### Combinatorial and Second-Order Play

Emergent depth has layers. The first layer is **combinatorial play**: what happens when I combine these two things? A player discovers that fire spreads to wood. Then they discover that fire + oil spreads faster. Then fire + wind spreads directionally. Each discovery is a new combination. The number of possible combinations in a rich systemic game is enormous, which is where the phrase "combinatorial explosion" comes from in good systems design.

The second layer is **second-order play**: what happens when I anticipate how the opponent or the world will respond to my combination? This is the layer where systemic games become genuinely strategic. In *Into the Breach*, each enemy telegraphs its next move. The player has to think not just "what does this action do?" but "what does this action do, given that the enemy will then respond with that, which means the pilot needs to be there, which means the mountain is a liability." The system produces situations where the player is reasoning about chains of effects that extend two or three moves deep, all from a set of rules that fits on a single reference card.

Second-order play is what separates systemic games from puzzle games. A puzzle game has a single correct solution that the designer precomputed. A systemic game has a solution space that neither the designer nor the player has fully mapped, and skilled players are the ones who can navigate that space fastest.

### Designing for Player Expression and Stories

One of the most underappreciated payoffs of emergent systems is that they generate **stories that belong to the player**.

When a scripted event happens, the player remembers it as "the thing the game showed me." When an emergent event happens — especially an unlikely or dramatic one — the player remembers it as "the thing that happened to me." The player's agency in the situation, even if retroactive, makes it theirs.

*RimWorld* players do not narrate their colonists' stories as authored content. They narrate them as personal history: "My colony was doing fine until the raider gang came from the north at the same time as the solar flare killed our power grid. Maria, my best shooter, had just had a mental break and was wandering the map. We almost didn't survive." No designer wrote that sequence. The AI director and the simulation produced it from the intersection of several independent systems, and it became the player's story.

This is why Tynan Sylvester, *RimWorld*'s designer, called the AI director "Randy Random" — a name that frames randomness not as a flaw but as a character with a personality. The designer's voice is embedded in the rules, not in the authored events.

Designing for player expression means building systems that are **legible enough** for players to form intentions — "I want to do X" — and **flexible enough** for those intentions to succeed via different paths. A system that is legible but inflexible just produces a puzzle. A system that is flexible but illegible produces chaos. Legibility without flexibility frustrates creative players. Flexibility without legibility confuses them.

### Elegance and Economy of Rules

Good systemic design tends toward elegant rule sets — small numbers of rules that produce large solution spaces. This is not just an aesthetic preference. It is practical.

**Every rule is a cognitive load on the player.** A game with 40 rules requires the player to hold 40 things in mind, remember their interactions, and judge which applies. A game with 10 rules that combine to produce the same range of situations is strictly better, because the player can internalize fewer things and then derive the rest.

**Every rule is a testing burden on the designer.** A game with 40 rules has potentially 40 × 39 / 2 = 780 pairwise interactions to test for brokenness. With 10 rules, that is 45. The systems designer who achieves the same depth with fewer rules has bought themselves enormous headroom to test and tune.

The classic example of elegant rules is *Chess*. Six piece types. Each with one or two movement rules. And yet the game has more legal position states than atoms in the observable universe. The elegance is not in the simplicity of the pieces alone — it is in the fact that those pieces interact with each other on the same board, so every piece's movement is implicitly conditioned by every other piece's position. That shared substrate (the board) is doing enormous work.

When you find yourself reaching for a new rule to solve a design problem, the systems designer's instinct should be: "Can I solve this by adjusting an existing rule instead?" Often the answer is yes, and the adjusted rule produces unexpected richness elsewhere that more than pays for the change.

### Genre Hybridization as Systemic Recombination

You studied the genre landscape in L08. Now consider it from a systemic lens: genres are essentially **bundles of mechanics and loops that have co-evolved together**. An RPG bundles leveling, inventory, branching dialogue, and spatial exploration. A tower defense bundles placement, resource economy, and wave management.

Genre hybridization — the major creative direction of contemporary game design — is largely the act of taking the core mechanic set of one genre and injecting it into the systemic substrate of another. The result is not usually two genres glued together. It is a new interaction surface that produces its own emergent properties.

*Slay the Spire* took the card-drafting mechanic of deck-builders and placed it in the progression structure of a roguelite. The key emergent property is **synergy hunting**: because your deck is built incrementally over a run, and because the available cards are random, players develop a skill for improvising coherent strategies from inconsistent parts. That skill would not exist in a pure roguelite or a pure deck-builder. It only exists in the intersection.

*Dark Souls* took the spatial exploration of action-adventure and injected a soul/currency mechanic that is lost on death. That single injection transforms the emotional texture of the whole genre: every room becomes a risk/reward calculation, and death has weight that it does not have in traditional action games.

When you are designing a hybrid, do not ask "which parts of genre A and genre B do I want to keep?" Ask: "What does genre A's mechanic set do to genre B's systemic substrate?" The friction between them is where the new depth lives.

### Systemic Readability and Consistent Rules

One failure mode that ruins otherwise good systemic games is **inconsistency** — situations where the player believes a rule should apply, tests it, and finds that it does not.

If fire spreads to wooden doors but not wooden crates, the player's mental model is broken. They can no longer reason from "fire spreads to wood" as a general rule. Every time they encounter a new object, they must test whether fire applies specifically to that object. This converts systemic depth back into scripted knowledge — you are not learning rules, you are memorizing exceptions.

The discipline of systemic readability requires that every object in the game world communicates its properties legibly, and that those properties are honored consistently by every mechanic that could interact with them. This sounds obvious and is brutally difficult in practice.

*Tears of the Kingdom*'s design team spent enormous effort on what they called "material consistency." Every material with a certain property had to behave the same way with every mechanic that touched that property, everywhere in the world, with no exceptions. The result is a world the player can read like a text — if something looks wooden, it will burn. If it looks metallic, it will conduct electricity. If it looks buoyant, it will float.

The substrate that makes this work is just queryable state on each object:

```json
{
  "id": "iron_block",
  "properties": {
    "flammable": false,
    "conductive": true,
    "magnetic": true,
    "buoyant": false,
    "meltingPoint": 1538
  }
}
```
*A material's properties as data every mechanic can read — the substrate the fire/gravity example above depends on.*

Inconsistency is usually introduced under deadline pressure: "We just need this specific object to work differently in this specific room for this specific reason." Each exception is a micro-betrayal of the player's mental model, and they accumulate. The systems designer must defend consistency aggressively against these pressures, or the emergent depth collapses into whack-a-mole.

---

## The Workflow (copy this)

This procedure gives you a repeatable method for designing emergent interactions between existing mechanics.

**1. List your existing mechanics in one line each.**
Write down every mechanical verb the player has. "The player can push objects." "The player can freeze surfaces." "Enemies patrol on fixed paths." One line, one mechanic. Do not describe the goal or the feeling — just the mechanical action and its effect on game state.

**2. Identify the shared substrate.**
Look at your mechanic list and ask: what game state does more than one mechanic read from or write to? This is your interaction surface. If "push objects" modifies position state, and "enemies patrol on fixed paths" reads position state (to check for obstacles), those two mechanics share position as a substrate. Circle the overlaps.

**3. For each overlap, write out the chain.**
Mechanic A modifies [state X]. Mechanic B reads [state X]. What does B do when it finds a modified X? Write this out explicitly. "A pushed object now occupies tile 4,7. A patrolling enemy walks into tile 4,7 and cannot proceed. It stops, pauses, then reroutes." You have just described an emergent interaction that neither mechanic produces alone: pushable objects function as temporary enemy barriers.

**4. Evaluate the interaction for depth vs. complexity.**
Ask: does this interaction create new meaningful situations, or does it just create more stuff to track? A meaningful situation is one where the player faces a new decision that they could not face before the interaction existed. The pushed-object-as-barrier creates a new decision: "Do I push this object to block the patrol route before I pick up the key?" That is a new decision tree that did not exist without the interaction. It is depth.

**5. Design a third mechanic that expands the interaction, not just adds to it.**
Now look at that interaction and ask: is there a third mechanic I can add that makes the interaction between A and B more interesting, rather than just adding a new parallel mechanic? For the push/patrol example: what if heavy objects made a noise when pushed? Now the same interaction gains a new dimension — pushing the object to block the path also risks alerting nearby enemies. That risk/reward did not exist in either the push mechanic or the patrol mechanic alone. It emerges from their triangle.

**6. Test for consistency.**
Apply the interaction to five different situations in your game world. Does it work the same way in all five? If not, identify where the inconsistency lives — in the rule itself, or in an exception you built in somewhere — and resolve it toward consistency.

**7. Test for legibility.**
Show a new player the two mechanics in isolation. Then put them together without saying anything. Does the player naturally discover the interaction, or are they surprised by it? Surprise that feels clever is good. Surprise that feels arbitrary is a readability failure. If players consistently miss the interaction, make the shared substrate more visually or audibly salient.

**8. Kill redundant complexity.**
Look at everything you wrote in step 1 again. Does the new interaction make any of your existing mechanics redundant? If "object-as-barrier" now handles enemy routing, do you still need a separate "doors that close automatically" mechanic? Maybe yes — if closed doors add something the object-barrier does not. Maybe no — and you can remove the door mechanic, simplify your rule set, and lose nothing.

---

## Produce the Artifact

Your lesson handle is: **Take two simple mechanics and design a third interaction between them that yields emergent depth — more interesting situations — rather than just more complexity.**

Here is how to do this as a concrete exercise.

**Choose your two mechanics.** Pick them from a game you know well, or invent them. They should be genuinely simple — one line each. For this walkthrough, let's use:

- Mechanic A: The player character can light torches (interacts with all torch objects in the world, setting them from "unlit" to "lit").
- Mechanic B: Enemies are aware of light levels (they have a detection radius that shrinks in low light and expands in high light).

Each mechanic is simple and makes sense on its own. Torches create ambiance and visibility. Enemy light awareness creates stealth tension.

**Identify the shared substrate.** Both mechanics interact with light state in the world. A lit torch raises the ambient light level in a radius. Enemy detection reads from light level. That is the connection.

**Map the interaction.** When the player lights a torch, nearby enemies become more aware. The player has increased their own visibility at the cost of stealth. This is already interesting — it creates a genuine tradeoff between visibility (I can see better) and exposure (enemies can see me better).

**Now design the third mechanic.** The rule: the player can also extinguish torches (returning them from "lit" to "unlit"). This sounds minor, but apply step 4: what new meaningful situations does it create?

- The player can use their extinguishing ability to create pools of darkness in an otherwise lit room — planning a stealthy path through a room that was designed to be lit.
- A room with many lit torches becomes a problem: the player might want to extinguish them before engaging enemies, but extinguishing takes time, and enemies might notice the light changes.
- Enemies could be scripted (or AI-driven) to relight extinguished torches if they notice them, creating a cat-and-mouse dynamic around light management.
- Putting out a torch near an enemy triggers a smaller detection event — the sudden darkness is suspicious — creating a risk in the act of stealth itself.

None of those situations were implied by either the lighting mechanic or the detection mechanic alone. The extinguishing mechanic does not add a new axis of play alongside the other two — it creates a triangle where all three interact, and the intersection is richer than the sum of the parts.

**Write the artifact.** In one paragraph or a short table, describe: (1) your two base mechanics, (2) their shared substrate, (3) the third interaction you designed, and (4) at least two new meaningful situations the triangle produces that did not exist in the original pair.

If you can write all four of those things clearly, and the situations you describe are genuinely new decisions rather than just new things to track, you have produced the artifact. If your "new situations" are just "now there are more things to think about," go back to step 5 and tighten the interaction until it produces decisions.

---

## Pitfalls

**1. Confusing feature additions with interactions.**
You add a new mechanic that does not connect to any existing mechanic's shared substrate. You now have three independent mechanics instead of a triangle.
*Fix:* Before adding any new mechanic, ask "what existing state does this read from or write to?" If the answer is "none of the same state as existing mechanics," the mechanic is an addition, not an interaction. Additions are not automatically bad — sometimes you need more orthogonal coverage — but they do not create emergence on their own.

**2. Designing the interaction before designing the substrate.**
You design a specific interaction ("fire melts ice") and then try to build systems around it. Each specific interaction you author is scripted, not emergent. The interaction only emerges if fire has a temperature property and ice has a melting threshold, and the physics system checks material properties at runtime.
*Fix:* Design substrate properties first. Ask "what properties should objects in my world have?" Then ask "what rules should apply to those properties?" The interactions will follow from the rules, not the other way around.

**3. Making the shared substrate too abstract.**
Your mechanics nominally interact through "momentum" or "power level" or some other numerical abstraction that does not map to anything concrete in the world. Players cannot observe or reason about abstract numerical state.
*Fix:* Ground shared substrate in things the player can see, hear, or otherwise perceive. Light level is concrete — you can see the shadows. Temperature can be concrete — the environment changes appearance. If your shared substrate is a hidden number, players cannot discover or exploit the interaction intuitively.

**4. Exceptions that rot the system.**
You design a consistent rule. Then a level designer needs one object to behave differently for a puzzle, so you add an exception. Then another, and another. Within six months, your "rule" is surrounded by so many exceptions that it might as well be scripted.
*Fix:* Track exceptions explicitly as technical debt. Review them in postmortems. Prefer changing the rule to match the exception (generalizing it) over leaving the exception in place. Design levels within the rules rather than around them.

**5. Optimizing for the average case and ignoring the combinatorial tails.**
You playtest typical situations and everything works. But emergent systems produce non-typical situations — unusual combinations that the designer did not anticipate. Some of these will be broken (too powerful, too weak, or not fun). You do not discover them in average playtesting.
*Fix:* Specifically seek unusual combinations. Give playtesters explicit instructions to try to break the interaction. Run stress tests where the simulation generates extreme examples. The tails of the distribution are where the design either shines or fails.

**6. Adding complexity in response to balance problems.**
The system has a balance problem — some combination is too powerful. Instead of adjusting the underlying rule, you add a new rule that specifically nerfs the broken combination. Now you have one more rule, one more interaction to reason about, and the underlying imbalance is still conceptually present.
*Fix:* Trace the balance problem back to the rule that produces it and adjust the rule directly. If the fire+oil combination is too powerful, adjust fire's spread rate or oil's flammability coefficient, not "fire cannot spread to oil if the player used fire in the last two seconds."

**7. Treating legibility as a polish task.**
You build the systems first and plan to "add visual feedback later." The result is a game that is mechanically rich but communicatively opaque — players cannot read the shared substrate, so they cannot discover the interactions.
*Fix:* Design legibility in parallel with the mechanics. Every mechanic that writes to shared state needs a visual or audio signal that communicates the state change. This is not polish; it is load-bearing design. Without it, emergence exists in theory but not in player experience.

---

## Terms Used

- **Systemic design**: A design approach where outcomes emerge from the runtime interaction of rules, rather than being authored as specific scripted events.
- **Scripted design**: A design approach where specific outcomes are authored in advance and triggered by specific conditions.
- **Emergence**: Outcomes produced by the interaction of two or more mechanics that neither mechanic produces on its own.
- **Interlocking mechanics**: Mechanics that modify or depend on each other's effects, creating combined outcomes.
- **Orthogonal mechanics**: Mechanics that operate on independent parts of the game state, ensuring each does unique work without redundancy.
- **Convergent orthogonality**: Mechanics that are independent in their operation but converge on the same problem space, creating multiple valid player approaches to shared challenges.
- **Shared substrate**: The portion of game state that multiple mechanics can both read from and write to, enabling interactions between them.
- **Depth**: The amount of meaningful variation in outcomes that the game offers across extended play — a measure of how much the player can explore.
- **Complexity**: The amount of information the player must hold in working memory to play the game at all — a measure of cognitive cost.
- **Combinatorial play**: The exploration of what happens when different mechanics or objects are combined; the first layer of systemic engagement.
- **Second-order play**: Reasoning about chains of effects and anticipated responses — what happens after the combination plays out — the strategic layer of systemic engagement.
- **Elegance**: A design quality where a small number of rules produces a large and interesting solution space; economy of rules.
- **Genre hybridization**: The act of combining the core mechanic set of one genre with the systemic substrate or loop structure of another to produce new emergent properties.
- **Systemic readability**: The property of a game world where objects communicate their properties legibly and consistently, allowing players to reason about interactions before testing them.
- **Rule consistency**: The discipline of ensuring that a rule applies the same way to all objects with the relevant property, everywhere in the game world, with no exceptions.
- **Combinatorial explosion**: The rapid growth in the number of possible combinations as mechanics and objects are added to a system — the theoretical source of systemic depth.
- **AI director**: A procedural system that adjusts the game's systemic parameters in real time based on the player's state, creating authored pacing through systemic means rather than scripted events (as in *RimWorld*'s storyteller system).
- **Solution space**: The set of all valid approaches a player can take to a problem; in a systemic game, this space is defined by the rules rather than by the designer's precomputed answers.
- **Technical debt (in systems)**: Accumulated exceptions, hacks, and inconsistencies in a systemic rule set that make the system harder to reason about and maintain over time.

---

## Going Deeper

**Practice before L10:**

1. Play *Into the Breach* for two hours with the intention of reverse-engineering its rule set. After each run, write down every mechanic you used, and draw a diagram of which mechanics share substrate. The game is deliberately compact — you should be able to map the entire system on one page. Then identify which interactions surprised you most, and trace exactly which rules produced that surprise.

2. Take a game you know well and pick one mechanic. Write a one-page "interaction audit": for each other mechanic in the game, note whether they share substrate, what the interaction produces, and whether it creates depth or just complexity. Find the one interaction that is most underexplored — that has the most emergent potential but is never actually used by players — and write a design proposal for how to make it more legible and rewarding.

3. Do the lesson handle exercise for real. Choose two mechanics from a game you are designing or could design. Use the workflow to find their shared substrate. Design a third mechanic that creates a triangle. Write the four-point artifact. Then test it by describing the scenario to a friend without calling it "emergent" and see whether they find the new situations interesting or confusing.

4. Read Tynan Sylvester's *Designing Games* (O'Reilly, 2013). The chapters on "Elegance" and "Skill" are the most relevant to this lesson. His articulation of the relationship between mental models, feedback, and systemic complexity is the clearest in the field.

5. Study one genre hybrid — *Slay the Spire*, *Hades*, *Risk of Rain 2*, or *Monster Hunter* — and write a one-paragraph account of what the hybridization produced that neither source genre has on its own. This is the genre-hybridization-as-systemic-recombination exercise made concrete.

**Bridging to L10:**

You have now learned to think about games as systems — to see mechanics not as isolated features but as nodes in a network, and to design the edges between them intentionally. You understand why depth is not complexity, why emergence requires shared substrate, and how to build a third mechanic that creates a triangle rather than just adding a parallel branch.

But a game is not only a system. A player does not sit down to experience a rule set. They sit down to experience something that feels like a journey — with a beginning that hooks them, a middle that teaches and challenges them, and an ending (or ongoing loop) that gives them a reason to continue. All of the systemic depth you can now design has to be packaged into a whole experience that a real person encounters for the first time, commits to, masters, and eventually sets down satisfied.

L10 — Designing the Whole Experience — is about holding all of that simultaneously. It is about onboarding without condescension, pacing without boredom, difficulty without unfairness, and endings without disappointment. It is about how the player's emotional journey through your systems becomes the thing they remember. The system you have spent this lesson designing is the engine. L10 is about building the car around it.
