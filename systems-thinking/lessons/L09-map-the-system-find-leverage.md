# Rung 9 — Map the System & Find the Leverage Points

> **The whole discipline is finding where to stand**: draw the system explicitly enough that a skeptic can point at an arrow and say "that's wrong," then hunt for the places where a small, well-aimed shift produces a large change — which are never the places people first reach for.

**Tier:** Expert  ·  **Lesson handle:** A causal-loop diagram of one real system (boundary drawn, stocks labeled, at least one R and one B loop closed, one delay marked) plus a leverage-ranked list of three candidate interventions, each justified by pointing at a structure in the map, with the most tempting low-leverage option flagged.

---

## Intuition

Archimedes is supposed to have said: give me a lever long enough and a fulcrum to place it on, and I shall move the world. Most engineers hear "lever" and go looking for it immediately. The expert hears "fulcrum" and stops. Where do you stand? Where do you place the thing you push against? Before the lever matters at all, you need to know the topology of the ground you are standing on.

A city is trying to reduce traffic. Engineers study congestion on the three worst intersections. They widen the roads. Two years later, traffic is worse. They widened the roads in a system they did not draw first. They did not see that road capacity is connected to induced demand — more lanes attract more drivers — which closes a reinforcing loop that eats the capacity increase before the paint is dry. The fulcrum was not at the intersection. It was at land-use zoning, commuter rail funding, or parking pricing — all of which sit outside the boundary they drew. They pushed the lever very hard. They pushed it from the wrong place.

The expert's practice at this rung is two acts carried out in sequence. First, draw the system — explicitly, on paper or whiteboard, in a form that can be challenged. Second, rank interventions by leverage read off the map, not by ease or political palatability. These two acts are simple to describe. They are hard to actually do, because mapping requires suspending the urge to act, and ranking by leverage requires accepting that the highest-leverage interventions are often the least intuitive and the most institutionally uncomfortable.

---

## What's actually happening

### The contestable map

Your mental model of any system is always present. You already have a picture in your head of how things work. The problem is that private mental models are invisible, unchallengeable, and guaranteed to be incomplete in ways you cannot see. When you act on a private mental model, colleagues cannot tell you which assumption is wrong. You cannot either, until the result surprises you.

A causal-loop diagram (CLD) is a drawing that makes your mental model public and therefore contestable. That is its primary value. It is not a computer simulation. It is not a forecast. It is a structured claim about what influences what, and in which direction, and where the feedback circles are. The value of a claim is that it can be wrong in a way you can point at.

A stock-and-flow model is a more precise cousin. It distinguishes between the things that accumulate (stocks) and the rates that fill or drain them (flows), and it can be mathematically simulated. For the expert working at this rung, a clean CLD is usually the right starting tool — it is fast to draw, easy to revise, and legible to people who are not modelers.

### How to draw a causal-loop diagram

Draw variables as nouns. Each variable names something that can, in principle, go up or down: Population, Hiring Rate, Customer Trust, Inventory Level, Training Budget. Not actions ("hire more people") and not events ("the layoff"). Nouns that represent quantities.

Draw arrows between variables. An arrow from A to B means: if A increases, what happens to B, all else equal? Label each arrow with a polarity:

- **+** (same direction): A increases, B increases. A decreases, B decreases.
- **−** (opposite direction): A increases, B decreases. A decreases, B increases.

The test for polarity is the "all else equal" clause. You are not asking whether B always goes up when A goes up in the real world; you are asking what B's tendency is, holding everything else constant.

Mark delays on arrows where the effect is significantly lagged — a double slash across the arrow is the conventional mark. Delays are not just annotations; they are structure. They determine whether the system oscillates, overshoots, or stabilizes. Identifying them on the map is part of identifying the system's behavior character.

Once you have variables and arrows, trace every loop. Start at any variable, follow arrows until you return to your start. Count the negative (−) arrows in the loop:

- **Zero or even number of negatives**: the loop reinforces itself. Label it **R**. This is a reinforcing loop: more begets more (or less begets less). It is the engine of exponential growth and collapse.
- **Odd number of negatives**: the loop opposes change, seeks a goal, self-corrects. Label it **B**. This is a balancing loop: it resists deviation from some implicit or explicit reference point.

Every loop must close — every arrow must eventually lead back to the variable you started from. If you cannot close a loop, you may have an open causal chain (which is fine, but it is not a loop), or you may have stopped the map at a boundary that hides a return path.

A minimal useful CLD for this rung's artifact has: at least two stocks, their key flows, at least one R loop fully closed, at least one B loop fully closed, at least one delay marked, and a boundary drawn explicitly around what is inside the model.

### The boundary choice

Every map has a boundary. Inside the boundary are the variables and loops you are modeling explicitly. Outside the boundary are things you treat as external givens — they can affect the system but you are not trying to explain their behavior.

Choosing the boundary is not a technical step. It is a judgment call about what matters for the question you are trying to answer. And it is one of the most consequential choices in the whole mapping process.

The traffic engineers drew their boundary around intersections. The reinforcing loop (capacity → demand → congestion → pressure to add capacity → capacity) is a longer loop. Its turning point — zoning and land use — sits outside the boundary they chose. So their map did not show it. Their map was internally consistent and their interventions were justified given the map. The map was just missing the loop that dominated the system.

Too-tight boundary: hides the causal loop you most need to see. The problem appears random or unsolvable; you keep pushing levers that have no path to the root cause.

Too-wide boundary: you end up mapping everything, the diagram becomes a plate of spaghetti, and no one can use it. No loop stands out as dominant. The map is technically comprehensive and practically useless.

The skill is iterative: start with a boundary that feels reasonable, draw the map, look for the dominant loops, and ask: is there a loop that matters a lot but circles back through something I put outside the boundary? If yes, expand. If the map becomes illegible, contract around the question you are actually trying to answer.

Reasonable people can and should disagree about boundary choices. Making the boundary explicit (drawing it as a literal box on the diagram, labeling what you are treating as external inputs) turns this disagreement from implicit to arguable.

### The leverage-points hierarchy

Once you have a map, you can ask: where in this map does a small shift produce a large change? Donella Meadows articulated a hierarchy of leverage points, ordered roughly from least to most powerful. The hierarchy is qualitative — its value is not precision but direction. It tells you which category of intervention to look for and where your intuitions are likely to mislead you.

At the bottom of the hierarchy — least leverage, most often reached for — are **parameters**: the numbers, constants, thresholds, and budgets that govern the system's flows. The speed limit on a road. The interest rate. The staffing level. A team's sprint velocity target. Parameters feel controllable. They are the first place people reach. And they almost never change the character of the system, because the loops remain intact. You can tune a vicious cycle's speed by changing a parameter; you cannot stop it being a vicious cycle. People argue longest and loudest about parameters.

Slightly more leverage: the **sizes of stocks and buffers**. A large inventory buffer in a supply chain makes the system less susceptible to disruption. A large cash reserve lets a company absorb a downturn. Buffers are stabilizing because they slow the rate of change, which reduces the pressure on balancing loops. But large buffers are expensive, and they do not change the loop structure either. They buy time; they do not fix the underlying dynamics.

More leverage still: the **structure of stocks and flows** themselves. If water must flow through a narrow pipe regardless of the pressure, that physical constraint dominates. If the only way to accumulate institutional knowledge is through senior staff who happen to leave, the structural bottleneck is more important than any parameter. Restructuring the plumbing of the system is harder and rarer, but it affects behavior more.

**Lengths of delays** are underappreciated leverage. A delay in a balancing loop causes the loop to overcorrect, then under-correct, oscillating. Shortening that delay — faster feedback — tightens the loop and reduces oscillation. In a hiring system where demand for staff is felt but the hiring pipeline takes eight months, the lag between "we need people" and "people arrive" causes the organization to keep hiring past the point of need, then freeze, then overshoot again. Compressing that delay changes the dynamic profoundly.

**Strength of balancing loops** relative to their burden is mid-hierarchy leverage. A balancing loop that governs a critical goal (keeping a budget in balance, keeping a population healthy) but is weak relative to the disruptions thrown at it will fail to correct. Strengthening the corrective loop — adding resources, information, or authority to the corrective mechanism — adds significant leverage.

**Gain of reinforcing loops** is high leverage, and it cuts both ways. Increasing the gain of a virtuous cycle (more investment → more capability → more revenue → more investment) accelerates growth. Decreasing the gain of a vicious cycle (fear → disengagement → poor performance → more fear) can slow or stop a death spiral. Reinforcing loops are the engines; their gain controls how fast the engine runs.

**Information flows** are where leverage becomes deeply counterintuitive. Who can see what, when, is often more powerful than any incentive or rule. If polluters do not see the effects of pollution on downstream communities, no amount of moral persuasion changes behavior — there is no feedback connecting action to consequence. The moment you create that feedback — requiring real-time disclosure, mandating end-to-end metrics, showing people their own resource consumption — behavior often shifts without any additional intervention. The classic demonstration: displaying real-time energy use to homeowners changes consumption more than equivalent financial incentives in many studies. The information was the intervention. This is Rung 8's Goodhart lesson applied structurally: if you want to change behavior, change what people can see, not just what they are paid for.

**Rules** — incentives, constraints, legal structures, organizational policies — shape behavior directly. They are harder to change than parameters but are what parameters flow within. The rules of a market (what can be owned, what can be sold, what liability exists) shape the entire game. Rules that make a previously-unprofitable behavior profitable change the system's trajectory even if every parameter stays constant.

**The power to add or change the structure itself** — to self-organize — is higher still. A system that can evolve, invent new loops, create new relationships, is more adaptive and harder to predict. This is the domain of institutional evolution and organizational design.

**The goal of the system** is very high leverage and almost never discussed. If the goal of a hospital is measured and rewarded as "number of procedures performed," the system will organize around performing procedures, regardless of whether procedures improve patient outcomes. Changing the goal — to health outcomes, to time patients spend healthy at home — would reorganize everything downstream without changing a single parameter. Most system arguments that seem intractable are actually arguments about goal definition that neither side has made explicit.

**The paradigm from which the system arises** — the shared set of assumptions, beliefs, and values that gave rise to the system in the first place — is the highest-leverage intervention most people can practically access. The belief that growth is always good, that the market will solve everything, that more data is always better — these are paradigmatic assumptions that, when examined and shifted, change what goals are conceivable, what rules are imaginable, and what structures get built. Paradigm shifts are rare, slow, and enormously powerful.

Above even paradigm, Meadows identified the stance of being willing to transcend paradigm altogether — to hold any worldview lightly, to question your own assumptions, to remain open to reframing the whole situation. This is the orientation of the master, which is Rung 10's domain.

### The counterintuitive truth and its danger

The hierarchy creates a clear prediction about human error: people will reliably push hardest on the lowest-leverage places because those places feel most concrete, most controllable, and most legible. "Let's increase the budget by 10%" is a parameter tweak. It is discussable, quantifiable, and actionable without requiring anyone to question their assumptions. "Let's restructure who receives what information" is an information-flow intervention. It is ambiguous, political, and requires questioning how power currently works. The parameter tweak wins nearly every time — not because it works better but because it is easier to decide on.

The second danger is worse: high-leverage points pushed in the wrong direction. Because high-leverage places are counterintuitive, people who are acting on intuition and happen to find one of them are as likely to push it the wrong way as the right way. A manager who correctly identifies that a reinforcing loop is driving poor outcomes, but misidentifies which end of the loop to intervene on, can accelerate the decline they were trying to stop. This is the backfire mechanism Rung 8 introduced at the level of individual metrics; here it operates at the level of loop structure.

The map protects you from both errors. When you can point at the arrows and say "this is the loop I am targeting, and I am adding a correcting path here rather than strengthening the driver there," you have externalized the reasoning well enough that a colleague can say "but wait — you are adding to the reinforcing part, not the balancing part." That correction is only possible if the map exists.

### Ranking by leverage, not by ease

The expert's discipline at this rung is to rank candidate interventions by their position in the leverage hierarchy, read off the map, and defend that ranking by pointing at structure.

This is not a guarantee of success. The map is a model; models are wrong. High-leverage interventions in the map may be blocked by political reality, may have unpredicted side effects, may take longer than the organizational timeline allows. The expert acknowledges all of this. But ranking by leverage is the starting point, not the ending point. You rank by leverage first to know what you are giving up when you settle for a lower-leverage intervention because it is the only one politically viable. If you never did the ranking, you do not know what you gave up.

The artifact this lesson asks for flags the most tempting low-leverage option explicitly. This matters because that option will show up in every stakeholder meeting. It will be presented as the obvious intervention. Having a map that shows where it sits on the leverage hierarchy — and shows what loop it is failing to address — lets you say, in a meeting, "yes, that is an option; here is what it touches on the map and here is what it does not touch, and here is why I think we need to go further."

---

## The workflow (copy this)

**Step 1: State the question and choose the boundary.**
Write one sentence: "I am mapping this system to understand [specific question]." Then draw a box. List everything you are putting inside it. List what you are treating as external given inputs. Ask: is the loop most responsible for my problem likely to circle back through something I put outside? If yes, expand the boundary. Post the boundary decision visibly on the diagram.

**Step 2: Identify the stocks.**
What accumulates in this system? Label each one. Give it units (people, dollars, units of trust, patient-hours). Be specific. "Morale" is a stock. "Revenue" is a stock. Draw each as a rectangle.

**Step 3: Add flows.**
For each stock, add the inflows (arrows flowing in) and outflows (arrows flowing out). Label each flow with the rate variable that drives it. Hiring Rate fills the Headcount stock. Attrition Rate drains it.

**Step 4: Add causal links and polarities.**
Connect the variables that influence each other. Label every arrow + or −. Do the "all else equal" test for each one: if this goes up, does that go up (+) or down (−)?

**Step 5: Trace and close loops.**
Follow each cycle back to its start. Count the negatives. Label R or B. If a loop does not close, either extend it until it does or acknowledge that it is an open chain (which has no self-amplifying or self-correcting behavior).

**Step 6: Mark delays.**
On any arrow where the effect is meaningfully lagged, add the delay marker (double slash). Note how long the delay is if you know it.

**Step 7: Challenge an arrow.**
Ask a skeptic — ideally someone who works inside the system — to point at one arrow they disagree with. Either defend it with evidence or revise it. Do not skip this step. An unchallenged map is just a more elaborate private mental model.

**Step 8: Brainstorm candidate interventions.**
Generate a list of things you could do. Include the obvious ones. Include the ones that have already been tried. Include some that feel too hard.

**Step 9: Place each on the leverage ladder.**
For each intervention, ask: what does this touch on the map? Is it a parameter change? Does it change a stock's size? Does it alter a delay? Does it change what information flows where? Does it change the goal? Place it on the hierarchy.

**Step 10: Rank by leverage. Flag the temptation.**
Order the interventions from highest to lowest leverage. Write one sentence for each justifying the rank by pointing at the map. Then explicitly name the lowest-leverage option that stakeholders will most want to reach for, and explain why it sits where it does on the hierarchy.

---

## Produce the artifact

The artifact has two parts: the diagram and the ranked list.

For the diagram, if you are working on paper, use this structure:

```
SYSTEM BOUNDARY: [one sentence stating what is inside and what is treated as external input]
QUESTION BEING ANSWERED: [one sentence]

STOCKS (rectangles):
  - [Stock A] (units: ___)
  - [Stock B] (units: ___)

FLOWS:
  - [Inflow to A]: driven by [variable X]
  - [Outflow from A]: driven by [variable Y]
  - [Inflow to B]: driven by [variable Z]

CAUSAL LINKS (with polarity):
  [Variable X] --(+)--> [Variable Y]    [because: ...]
  [Variable Y] --(-)--> [Variable Z]    [because: ...]
  [Variable Z] --(-)--> [Stock A]       [via flow: ...]
  ... and so on

LOOPS:
  R1: [Variable A] → [Variable B] → [Variable A] (+ net polarity → reinforcing)
  B1: [Stock A] → [Variable C] → [Variable D] → [Stock A] (− net polarity → balancing)

DELAYS:
  Arrow from [Variable D] to [Variable E]: ~[timeframe] lag [because: ...]

DIAGRAM SKETCH:
  [draw here — or describe the structure in words if you cannot draw]
```

A minimal filled-in example — the road-widening case from the intuition section, drawn out:

```mermaid
flowchart LR
    C["Road Capacity"] -->|"+"| T["Traffic Volume"]
    T -->|"+"| P["Pressure to Add Capacity"]
    P -->|"+"| C
    T -->|"+"| G["Congestion"]
    G -->|"-"| T
```

*R1 (Capacity → Traffic → Pressure → Capacity, zero inversions) is the induced-demand loop the engineers never drew; B1 (Traffic → Congestion → Traffic, one inversion) is the loop they thought they were working with. Widening the road strengthens R1's gain — exactly the wrong direction if the goal was less congestion.*

For the leverage-ranked list:

```
CANDIDATE INTERVENTIONS — RANKED BY LEVERAGE (highest to lowest)

1. [Intervention name]
   Leverage tier: [e.g., information flow / rule / goal]
   Justification from map: [point at a specific arrow or loop]

2. [Intervention name]
   Leverage tier: [e.g., structure of flows / delay length]
   Justification from map: [point at a specific arrow or loop]

3. [Intervention name]
   Leverage tier: [e.g., parameter]
   Justification from map: [point at a specific arrow or loop]

⚠ FLAGGED LOW-LEVERAGE TEMPTATION: [name]
   Why people reach for it: [because it is concrete / already understood / politically safe]
   What it misses on the map: [the loop it does not address]
   What this costs: [describe the dynamic that continues unchanged]
```

---

## Pitfalls

**Pitfall 1: Boundary too tight — hiding the dominant loop.**
The tell: your map looks clean and your interventions look reasonable but the problem persists. Nothing you try seems to touch it. People keep saying "we tried that already." Ask yourself: is the loop most responsible for this pattern closing through something I put outside my boundary? Fix: expand the boundary explicitly. Redraw with the candidate external variable included. Check whether a loop now closes that was open before.

**Pitfall 2: Treating the map as truth instead of a contestable model.**
The tell: you present the CLD as definitive. You defend every arrow vigorously when challenged. You feel uncomfortable when someone disagrees with a polarity. The map has shifted from tool to conclusion. Fix: write "this is a model, not the system" at the top of the diagram. Actively invite an insider to challenge one arrow. Revise without shame when they are right. The goal is a better model, not a defended one.

**Pitfall 3: Reaching for parameter tweaks because they are concrete.**
The tell: after all this mapping, the top intervention on your list is "increase the budget by X percent" or "reduce the threshold from Y to Z." This may sometimes be correct, but it warrants scrutiny. Ask: does this parameter sit inside a loop that will simply absorb the change and return to prior behavior? Fix: trace the parameter on your map. Show which loop it belongs to. If it belongs to a reinforcing loop that dominates the system, a parameter change will shift the equilibrium slightly but not change the dynamic. Consider whether you need to intervene at the loop level rather than the number level.

**Pitfall 4: Pushing a high-leverage point the wrong way.**
The tell: an intervention you made using systems thinking made things worse, or produced a symmetric inversion of the problem. You intervened on the right part of the map but on the wrong side of the arrow. Fix: before acting on a high-leverage intervention, trace carefully: are you adding gain to a reinforcing loop (accelerating it) or reducing gain (dampening it)? Are you strengthening a balancing loop or weakening it? The direction matters as much as the location.

**Pitfall 5: Ranking by political ease and calling it leverage.**
The tell: your ranked list contains interventions in roughly increasing order of organizational discomfort rather than structural leverage. The high-leverage items are all third or fourth because they require leadership buy-in, budget changes, or uncomfortable conversations about goals. Fix: do the leverage ranking honestly from the map first. Then, separately, do a feasibility ranking. Hold both lists. If you end up recommending a lower-leverage intervention, name this explicitly: "Intervention 1 has higher leverage but is not currently feasible; Intervention 2 has lower leverage but is actionable now; here is what that tradeoff costs us."

**Pitfall 6: Mapping forever and never acting.**
The tell: the map grows to thirty variables. You are adding nuance. Every stakeholder conversation reveals a new arrow. The map is more comprehensive than it was six months ago. No intervention has been tried. Fix: this is the boundary between Rung 9 and Rung 10 — the Rung 10 master knows when the map is good enough to act on, and shifts into probe mode. A map that is 70% right and acted on is more valuable than a map that is 95% right and paralyzed. Agree upfront on what "good enough to act" means for your question: which loops absolutely must be correct, and which details can be revised after you see how the system responds.

---

## Terms used

- **Causal-loop diagram (CLD)**: a diagram of variables connected by arrows with + or − polarity, traced into labeled loops, that makes a mental model of a system explicit and contestable.

- **Stock-and-flow model**: a more precise formulation of a system model that explicitly distinguishes stocks (accumulations) and flows (rates of change), capable of mathematical simulation.

- **System boundary**: the explicit choice of which variables and loops are inside the model versus treated as external given inputs. Boundary choice is a judgment call that determines what causal loops the model can and cannot reveal.

- **Leverage point**: a place in a system where a small shift in structure or parameters produces a disproportionately large change in the system's behavior.

- **Leverage-points list (Meadows)**: a qualitative hierarchy of leverage points, ordered from least to most powerful, that guides analysts toward structural interventions and away from pure parameter tweaking.

- **Parameter**: a constant or setting that governs a flow rate or threshold — budget levels, speed limits, staffing targets. Lowest-leverage category of intervention; does not change loop structure.

- **Buffer**: a stock large enough relative to inflows and outflows to stabilize behavior by slowing the rate of change. Mid-hierarchy leverage; expensive but not structurally transforming.

- **Information flow**: the channel through which a variable's value is observed and acted upon. Revealing previously-hidden feedback is often among the highest-leverage interventions available without structural redesign.

- **Rule**: an incentive, constraint, or policy that shapes which actions are rewarded or permitted. Higher leverage than parameters because rules determine what the parameter space is.

- **Goal**: the reference point of a balancing loop — what the system is steering toward. Changing the goal changes everything downstream. Very high leverage.

- **Paradigm**: the set of shared beliefs, values, and assumptions that gave rise to the system — the implicit worldview from which goals, rules, and structures flow. Highest practical leverage.

- **Polarity (+/−)**: the direction of influence on a causal arrow. + means same-direction change; − means opposite-direction change. Polarity determines whether a loop is reinforcing or balancing.

- **R loop (reinforcing loop)**: a feedback loop containing zero or an even number of negative arrows; amplifies change in either direction — growth or collapse.

- **B loop (balancing loop)**: a feedback loop containing an odd number of negative arrows; resists change and seeks a goal or reference level.

- **Delay**: a significant lag between a cause and its effect, marked on a CLD arrow with a double slash. Delays cause overshoot and oscillation in balancing loops and premature acceleration or cancellation in reinforcing ones.

- **Intervention**: a deliberate act on the system — a change to a parameter, a structure, an information flow, a rule, a goal. Ranked by leverage in this rung's practice.

- **Backfire mechanism**: the dynamic by which an intervention — especially a high-leverage one applied in the wrong direction — produces the opposite of the intended effect.

- **Boundary choice**: see "system boundary." Highlighted as a distinct term because it is itself a skilled act, not a neutral technical step.

- **Induced demand**: a feedback dynamic in which increasing supply of a resource (road capacity, computing power, available time) attracts additional usage, partially or wholly consuming the increase. Classic example of a reinforcing loop hidden outside a too-tight boundary.

---

## Going deeper

**Read:**
Donella Meadows' *Thinking in Systems* is the foundational text for this rung. Her chapter on leverage points is the source material for the hierarchy presented qualitatively here. Read it slowly and test each level against a system you know. John Sterman's *Business Dynamics* goes substantially deeper into causal-loop and stock-and-flow modeling methodology, including how to turn qualitative CLDs into simulable models. For the boundary-choice problem specifically, look at how systems dynamics practitioners define "purpose-driven boundary selection" — it is treated there as a first-class methodological question, not a preliminary.

**Practice:**
Choose one real system you work inside — a team, a product, an operational process, a community. Apply the six-step workflow. Aim for a map with no more than eight variables in the first pass. Find at least one person who works inside the system and challenge them: "Here is an arrow I drew. Does this feel true to you?" Revise once based on their feedback. Then do the leverage ranking. You do not need to act on the ranking yet — the goal is to practice producing the artifact and having the ranking conversation.

**Practice the temptation flag specifically:**
Take any system you have already tried to fix. What was the first intervention attempted? Find it on the leverage hierarchy. Name why it was reached for first. This single exercise — running it against past failures — builds the pattern-recognition that makes the hierarchy feel real rather than theoretical.

**Bridge to Rung 10:**
At Rung 9 you can draw the map and rank the leverage. What Rung 10 adds is the full practice of working *with* the system's response. The map you drew is a hypothesis. You act on it, the system pushes back, and the map gets revised. The master knows how to hold the map loosely — as a useful fiction, not a truth — and how to probe rather than push: making small, reversible interventions in high-leverage places, watching what happens, and updating the model before scaling. Rung 10 is also where the humility enters: the honest acknowledgment that paradigm-level leverage often means examining your own assumptions, which is the most uncomfortable mapping of all.

The arc from Rungs 2 through 9 is: learn the parts of the system (stocks, flows, loops, delays), learn to read its behavior patterns, learn that the whole cannot be reduced to its parts, learn that measures reshape what they measure — and now: draw it, find the fulcrum, and rank where to stand before you push. Rung 10 finishes the arc by asking what you do when you pushed from the right place and the system still surprised you.
