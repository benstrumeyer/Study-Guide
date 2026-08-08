# Lesson 6 — Read the Behavior, Not the Event: Climb the Iceberg

> **The event is not the story**: every dramatic moment — the outage, the missed quarter, the resignation wave — is merely the visible tip of a structure that has been generating behavior for months or years before anyone noticed.

**Tier:** Intermediate  ·  **Lesson handle:** A filled iceberg template (event / pattern-BOTG sketch / inferred structure / mental model) for one real recurring problem.

---

## Intuition

Picture an iceberg. You are on a ship and you see the jagged peak breaking the surface — that is the event. The captain calls it a crisis, the crew scrambles, you steer around it. Then, two weeks later, another iceberg. Same scramble. Then another. If you keep reacting only to what you can see above the waterline you will spend every voyage in emergency mode, exhausted, puzzled by why the ocean seems so unusually icy this year.

Now imagine putting on a mask and diving. Below the surface you find that every one of these "separate" events is attached to the same enormous shelf of ice — a single submerged structure that keeps calving new peaks on a predictable schedule. The peaks are not independent accidents. They are the visible consequences of a dynamic that has been running continuously, mostly out of sight. Once you can see the shelf, you can stop steering around individual peaks and start asking what would change the temperature of the water.

Systems thinking begins the moment you refuse to treat the latest peak as the whole story.

That is the lesson in a single image. The iceberg has four layers, and most people never dive below the first one. The art of this rung is developing the reflex — and the vocabulary — to go deeper every single time something dramatic happens.

---

## What's Actually Happening

### The Four Levels of the Iceberg

Every situation you encounter can be understood at four successively deeper levels. Most people live entirely in the top layer. Intermediate systems thinkers learn to move deliberately through all four.

---

**Level 1 — Events**
*Posture: reacting*

An event is a discrete, time-stamped thing that happened. "The deploy failed." "Customer churn hit a new high." "The sprint missed its target for the third time." Events are what land in your inbox and your incident log. They have a name, a timestamp, a severity, and usually a person to call.

Reacting to events is not wrong — sometimes you must put out the fire before investigating the building's wiring. But a culture that only ever reacts to events is a culture that will never reduce the frequency of events, because the structure generating them is left untouched. Worse, firefighting is self-reinforcing: every fire you fight prevents you from building the firebreak that would prevent the next one, so the fires keep coming and the firefighters look increasingly essential. The work of reacting to events crowds out the work of understanding them.

The tell that you are living at the event level is that every problem feels like a surprise. "We've never seen anything like this before," the team says — about the third instance of a problem that has been recurring for two years.

---

**Level 2 — Patterns of Behavior**
*Posture: anticipating*

Zoom out in time. Instead of asking "what happened?" ask "what has this metric been doing for the past year?" The answer is a pattern — a recurring shape across time. Churn did not just spike this quarter; it has been climbing in small steps for eight months. Deploys do not fail randomly; they fail every time the team ships more than three services in a week. Incidents do not arrive uniformly; they cluster on the Monday after a Friday release.

The pattern is not merely an interesting observation. It is your first real diagnostic data. A pattern that recurs implies a structure that keeps generating it. The structure does not change unless you change it deliberately; the pattern will therefore continue unless and until the structure is altered. This is why seeing the pattern is the move that shifts you from reacting (managing each event) to anticipating (knowing roughly when and where the next one will arrive, and what to watch).

Patterns also reveal what is *not* an event — they let you distinguish signal from noise. A single anomalous data point is not a pattern. Three anomalous data points in the same direction, spaced similarly, with a consistent prior condition — that is something to investigate.

---

**Level 3 — Structure**
*Posture: redesigning*

The structure is what generates the pattern. Structure, in the systems sense, means the arrangement of stocks, flows, feedback loops, and delays that produces the behavior you observe. Structure is not the org chart (though org charts are part of structure). It is the actual causal machinery: what accumulates, what rate is filling or draining it, what information signals are feeding back to whom with what delay, what the goals of each loop are, and how the loops interact.

When you understand the structure, you can redesign it. You can shorten a delay, add an information flow, change a balancing loop's goal, or break a reinforcing loop's link. These are the moves that change the pattern, which means they change the frequency and severity of events. Redesigning is harder than anticipating, which is harder than reacting — but each level gives you dramatically more leverage.

---

**Level 4 — Mental Models**
*Posture: transforming*

```mermaid
flowchart TD
    E["Events<br/>reacting"] --> P["Patterns of Behavior<br/>anticipating"]
    P --> S["Structure<br/>redesigning"]
    S --> M["Mental Models<br/>transforming"]
```

*Each level down is less visible and more causally powerful than the one above it — the iceberg's tip is the only part anyone is trained to look at.*

Below structure sit the beliefs, assumptions, and goals of the people who built and maintain the structure. Why is the delay there? Because the team believes weekly deployment meetings are the right cadence. Why does the balancing loop tolerate the gap? Because leadership holds an implicit assumption that a 10% buffer in inventory is prudent, even though the buffer creates the oscillation. Why does no one shorten the feedback cycle? Because the organization's mental model says that managers should review metrics monthly, not daily.

Mental models are the root cause of structure. They are also the hardest thing to change — which is exactly why they have the most leverage when they do change. A team that shifts from "incidents are individual failures to assign blame for" to "incidents are signals from a system worth understanding" will — slowly but surely — build a very different structure than one that clings to the first belief. Mental models sit beneath structure the way tectonic plates sit beneath geography.

This lesson will not fully develop the mental-model layer — that belongs to the leverage-point work in Rung 9 — but you must know it is there, and you must name it when you complete the iceberg template.

---

### Why Event-Level Living Traps You

There is a seductive quality to event-level work. Every fire you fight is visible, urgent, and has a clearly defined endpoint (the fire is out). The cause of the fire feels identifiable (someone deployed bad code). The remedy feels obvious (roll back, add a test, retrain the person). You get to feel heroic.

But if the structure that generated the fire is unchanged, the same structure will generate the next fire. And the one after that. Because each fire consumes all available attention, there is never slack to investigate the structure. So the firefighters get better and faster at fighting fires — and the fires keep coming at the same rate, or faster. This is not incompetence; it is a structural trap. The fix that works at Level 1 actively prevents the fix at Level 3.

There is also a more subtle trap: the pattern of firefighting can itself become invisible. If your team has always scrambled to hit the deadline every quarter, the scrambling feels normal. "That's just how software ships." The recurrence of the scramble is not recognized as a pattern requiring structural explanation; it is filed as "the nature of the work." Seeing the pattern requires stepping back far enough in time that the recurrence becomes obvious — which is exactly what the behavior-over-time graph forces you to do.

---

### The Behavior-Over-Time Graph (BOTG)

The behavior-over-time graph is the simplest diagnostic tool in a systems thinker's kit. It is, literally, a sketch of how some important quantity has moved over time — sketched on paper, whiteboard, or napkin, with no requirement for precise data.

The horizontal axis is time, spanning at least several months and ideally a year or more. The vertical axis is the quantity you are watching: incidents per week, customer churn rate, pipeline velocity, team morale score, unplanned work as a fraction of total work, whatever is at the heart of the recurring problem.

You do not need a spreadsheet. You need to ask: "Over the past year, roughly, did this go up? Down? Up-and-down repeatedly? Up fast and then flatten? Up past a peak and then crash?" A hand-drawn curve that captures the gross shape is enough to start diagnosis.

Why does the shape matter? Because the shape is not arbitrary. The shape is a fingerprint. Each of the four main shapes that recurring problems take corresponds to a specific combination of loops and delays. When you learn to read the shapes, you can read the loops — and reading the loops is how you find the structure.

---

### Reading Shapes as Fingerprints of Structure

**Shape 1 — Steady accelerating growth (the hockey stick, the exponential curve)**

The quantity climbs, and the climb gets steeper. It never levels off or reverses within the window you are looking at.

Fingerprint: a reinforcing loop is dominating. Something is feeding back on itself — more of the quantity leads to conditions that produce even more of it. Technical debt is a clear example: more shortcuts taken → system becomes harder to understand → each new change takes longer and introduces more bugs → more shortcuts taken under time pressure. There is no natural brake in the short run. The growth feels like it could continue forever, which is exactly when it is most dangerous.

The action question: what is feeding back on itself? Can you name the causal chain around the loop?

**Shape 2 — Oscillation (the wave, the up-down-up-down)**

The quantity rises, falls, rises, falls, with some rough regularity. It is not random noise; the reversals happen with a discernible rhythm.

Fingerprint: a balancing loop with a delay. There is a goal-seeking mechanism (something is trying to correct a gap), but the information about whether the correction is working arrives late, so the system overshoots the goal in both directions. Classic: hiring cycles. Engineering headcount falls short of demand → leadership authorizes a large hiring push → new hires join six months later, by which time the demand signal has changed → the team is now overstaffed → hiring freeze → headcount falls behind demand again. The balancing loop is working; the delay is the culprit.

The action question: what is the delay between when the correction is applied and when its effects are felt?

**Shape 3 — The S-curve (fast growth that bends to a plateau)**

The quantity grows quickly at first, then the growth rate slows, and eventually the quantity flattens at some ceiling. From a distance the curve looks like an elongated S.

Fingerprint: a reinforcing loop that has run into a balancing constraint. Early on, the reinforcing loop dominates — the more you have, the faster you get more. But at some point a constraint begins to bite: the market saturates, the resource depletes, the infrastructure strains, the team reaches its cognitive capacity. A balancing loop is now pushing back against the reinforcing loop, and their relative strength determines where the plateau lands.

The action question: what resource or constraint is the balancing loop defending? Is it a hard ceiling or a soft one that could be expanded?

**Shape 4 — Overshoot and collapse (the rise, the spike, the crash)**

The quantity climbs, often rapidly; overshoots some peak; then falls, often precipitously and faster than the rise. The collapse is not a gentle plateau — it drops significantly, sometimes to levels well below where it started.

Fingerprint: a reinforcing loop that depleted the resource feeding it, usually hidden behind a delay that masked the depletion. Think of a codebase that grows rapidly in features while accumulating structural debt. The reinforcing loop is feature-driven revenue growth. The resource being depleted is architectural integrity. The delay is that the consequences of debt accumulation don't show up in delivery speed until the codebase reaches a certain fragility threshold. Teams add features at a high rate while believing the system is healthy, because the feedback from the degraded structure is delayed. Then the threshold is crossed and velocity collapses suddenly.

The action question: what resource is the growth consuming, and is there a delay hiding the depletion? How close is the resource to exhaustion?

---

### Connecting to Prior Rungs

This lesson is deliberately synthetic. You have been building vocabulary since Rung 1:

- Rungs 1-2 gave you the idea that systems have stocks, flows, and relationships — not just parts.
- Rung 3 gave you the reinforcing loop — the engine of growth and collapse.
- Rung 4 gave you the balancing loop — the goal-seeking corrector that resists change.
- Rung 5 gave you delays — the reason balancing loops overshoot and oscillate.

Now at Rung 6, the BOTG ties them together diagnostically. You no longer need to be told "there is a reinforcing loop here." You can see accelerating growth and *infer* that a reinforcing loop must be present. You can see oscillation and *infer* that a balancing loop with a delay is at work. The shape of behavior backward-engineers the structure. The vocabulary of the prior rungs becomes a set of diagnostic categories you can apply from the outside.

This is the difference between knowing a concept and being able to use it in the field. Rungs 3-5 were conceptual. Rung 6 is diagnostic.

---

### The Defining Move

When something dramatic happens, before you do anything else, ask one question: **"Is this a one-off event, or the latest point on a curve?"**

If the answer is "I don't know," that is your first task — find the curve. Pull up whatever data you have for the past twelve months. Ask colleagues who have been around longer. Check your incident log. Look at git blame dates on the parts of the system where technical debt clusters. Whatever the proxy, go find the history of the quantity that just produced the event.

If you discover that it has happened before, you are looking at a pattern. If the pattern has a shape, you are looking at a fingerprint of structure. And if you can name the structure, you have moved from reacting to diagnosing — which is the precondition for actually fixing the problem rather than managing its symptoms forever.

---

### A Note on Mental Models

The iceberg has a floor, and you need to at least name it even if you cannot move it today. Every structure is held in place by the beliefs, goals, and mental models of the people who design, maintain, and operate it. The structure that generates weekly deploy failures is held in place by some combination of: implicit beliefs about how fast teams should ship, assumptions about what level of testing is "enough," goals that prioritize feature count over stability, incentive structures that reward shipping and do not penalize fragility, and perhaps a deep unstated belief that instability is a sign of a team moving fast rather than a sign of a team in debt.

Changing any of those beliefs changes the structure more durably than any process patch. That is why mental models have the highest leverage — and why they are the hardest to change, because they feel like reality rather than choices.

For now, when you fill out the iceberg template, your job is simply to name the mental model that you believe is holding the current structure in place. One honest sentence. You do not have to change it today. But you have to see it.

---

## The Workflow (Copy This)

Use this six-step sequence whenever you are facing a recurring or worsening problem. It takes fifteen to thirty minutes done thoughtfully; a rough first pass takes five.

**Step 1 — State the latest event in one sentence.**
Be specific and time-stamped. "On June 10th, the deployment pipeline failed for the fourth time this quarter, blocking the release for six hours." Not "we keep having deployment problems."

**Step 2 — Ask the recurrence questions.**
- Has this happened before? How many times in the past twelve months?
- Is the frequency increasing, decreasing, or roughly constant?
- Are there any prior conditions that tend to precede it?

The goal is to establish that this is a pattern, not an accident, and to get a rough sense of its trajectory.

**Step 3 — Sketch the behavior-over-time graph.**
Choose the quantity that best captures the pattern — the one that was high or spiked when the event happened. Draw a horizontal axis (time, at least twelve months) and a vertical axis (the quantity). Sketch the rough shape from memory and whatever data you have. Do not wait for a perfect dataset. A hand-drawn approximation is the tool; precision is not the point.

**Step 4 — Name the shape.**
Look at your sketch and assign it to one of the four fingerprint categories:
- Accelerating growth
- Oscillation
- S-curve
- Overshoot-and-collapse

If it does not cleanly fit one, note the closest match and what is anomalous.

**Step 5 — Infer the loop(s) and delay.**
From the shape, infer which type(s) of feedback are operating:
- Accelerating growth → reinforcing loop dominant
- Oscillation → balancing loop with a significant delay
- S-curve → reinforcing loop running into a balancing constraint
- Overshoot-and-collapse → reinforcing loop depleting a resource, delay hiding the depletion

Write one to three sentences naming the specific loop you believe is at work. Try to name the causal chain — not just "a reinforcing loop" but "more unplanned work → less capacity for planned work → more technical debt → more unplanned work."

**Step 6 — Name the mental model holding the structure in place.**
One sentence. What belief, assumption, or unstated goal in the team, organization, or culture would need to change for the structure to be different? This is uncomfortable. Name it anyway.

---

## Produce the Artifact

Fill in this iceberg template for one real recurring problem you are currently facing or have faced recently. The template is meant to be hand-filled in a notebook or on a whiteboard; the fenced block below is the text version.

```
=============================================================
  ICEBERG TEMPLATE — Systems Thinking Rung 6
=============================================================

PROBLEM (give it a name):
  _______________________________________________

-------------------------------------------------------------
  LEVEL 1 — EVENT (the tip above water)
-------------------------------------------------------------
  What just happened? (one sentence, specific, time-stamped)

  _______________________________________________
  _______________________________________________

-------------------------------------------------------------
  LEVEL 2 — PATTERN (below the waterline, first layer)
-------------------------------------------------------------
  How many times has this occurred in the past 12 months?
  _______________________________________________

  Is frequency increasing / stable / decreasing?
  _______________________________________________

  BEHAVIOR-OVER-TIME GRAPH (sketch here):

  High |
       |
       |
       |
  Low  +-----------------------------------> time
        (label the x-axis with rough months or quarters)

  Shape (circle one):
    Accelerating growth  /  Oscillation  /  S-curve  /  Overshoot-and-collapse

  Notes on the shape:
  _______________________________________________

-------------------------------------------------------------
  LEVEL 3 — STRUCTURE (inferred from the shape)
-------------------------------------------------------------
  Loop type(s) operating (circle all that apply):
    Reinforcing  /  Balancing  /  Both

  Rough causal chain (the loop in words):
  "More ___________ → ___________ → ___________ → more ___________"
  or
  "Gap in ___________ → correction via ___________ → delay of ___________
   → overshoot → new gap in the opposite direction"

  Key delay (if oscillation or overshoot):
  _______________________________________________

  Resource being depleted (if overshoot-and-collapse):
  _______________________________________________

-------------------------------------------------------------
  LEVEL 4 — MENTAL MODEL (deepest layer)
-------------------------------------------------------------
  What belief, assumption, or unstated goal is holding
  this structure in place?

  "The implicit belief is that ___________________________
   ___________________________________________________."

  What would have to be true for someone to design the
  structure differently?

  _______________________________________________

=============================================================
  SYNTHESIS
=============================================================
  In two sentences: what is the latest event actually a
  symptom of, and what level would a real fix operate at?

  _______________________________________________
  _______________________________________________

=============================================================
```

**Worked example (abbreviated):**

*Problem:* "Quarterly delivery crunch"

*Event:* "On the last three Fridays of Q2, the entire engineering team worked nights and weekends to hit the release date, shipping with known defects."

*Pattern:* This has happened at the end of every quarter for at least six quarters. Frequency is stable; severity feels slightly worse each time. BOTG: workload is low-to-moderate for the first eight weeks of each quarter, then spikes sharply in the final two weeks, then drops to a hangover low in the first week of the next quarter. Shape: oscillation, with a secondary component of increasing baseline stress (a slow upward trend underneath the oscillation).

*Structure:* A balancing loop is operating — the gap between committed scope and delivered scope triggers a crunch correction at the end of each quarter. Delay: the visibility of the gap is low for most of the quarter (it is not measured week-by-week, only in the final sprint review). By the time the gap is visible, the only correction available is heroic effort. The oscillation is driven by this perception delay — teams cannot correct early because they cannot see clearly that they are behind.

*Mental model:* "The implicit belief is that quarterly planning is accurate enough that a weekly progress signal is unnecessary overhead." Changing that belief — treating weekly scope-versus-commitment visibility as a first-class practice rather than micromanagement — would change the structure and reduce the oscillation.

*Synthesis:* The quarterly crunch is a symptom of a balancing loop with a long perception delay, not a motivation or effort problem. A real fix operates at Level 3 (shorten the delay by making scope-gap visible weekly) and Level 4 (change the belief that weekly tracking is overhead).

---

## Pitfalls

**Pitfall 1: Stopping at the event and treating it as a one-off.**
The tell: you say "we've never seen this before" about the third recurrence. Or you close the incident with a postmortem that names a person rather than a structure.
Fix: before you close any significant incident, spend ten minutes asking whether you have seen something similar before and when. If the answer is yes, you have a pattern and are obligated to sketch the BOTG.

**Pitfall 2: Reacting to a single data point as if it were a trend.**
The tell: one bad week causes a major policy change, or one good month causes you to declare the problem solved.
Fix: require at least three to four data points before naming a direction. A single spike can be noise; a direction requires evidence of recurrence.

**Pitfall 3: Forcing a shape that the data does not support.**
The tell: you decide the shape is "oscillation" before you have sketched the graph, because oscillation is the most interesting diagnosis, or because you want to blame the delays rather than the incentives.
Fix: sketch first, label second. Let the shape emerge from the data rather than confirming a hypothesis. If the data is ambiguous, say so explicitly and note what additional observation would resolve the ambiguity.

**Pitfall 4: Waiting for perfect data before sketching.**
The tell: "We'd need to pull the full incident log and normalize for team size and sprint length before I'd feel comfortable drawing any conclusions." This is analysis paralysis disguised as rigor.
Fix: a rough sketch based on memory and rough numbers is better than no sketch. The BOTG is a thinking tool, not a statistical exhibit. You can refine it later; you cannot diagnose from a blank page.

**Pitfall 5: Reading the shape but not going on to find the actual loop.**
The tell: you correctly identify "this looks like oscillation" and then leave the conversation there, as if the shape were the diagnosis rather than the pointer toward a diagnosis.
Fix: the shape is a fingerprint that tells you which type of loop to go look for. Your job after naming the shape is to name the specific causal chain — which variable is accumulating, what corrects it, and where the delay sits. The fingerprint is the start of the investigation, not the end.

**Pitfall 6: Skipping the mental-model layer because it feels uncomfortable.**
The tell: you fill in Levels 1-3 of the iceberg and write "N/A" or "unclear" in the mental model row. Or you name a very safe mental model that does not challenge anyone.
Fix: the mental model that sustains a dysfunctional structure is almost always uncomfortable to name, because it implicates the people with the most authority to change it. Name it anyway — privately if necessary. You cannot change what you cannot see, and the mental-model layer is where the most leverage lives.

---

## Terms Used

- **Event** — A discrete, time-stamped occurrence: the incident, the miss, the spike. Events are what appear in logs, inboxes, and retrospective reports. They are the visible tip of a structure.

- **Pattern of behavior** — The recurring shape that a quantity traces over time. A pattern implies a structure that keeps generating it. Seeing the pattern shifts your posture from reacting to anticipating.

- **Behavior-over-time graph (BOTG)** — A sketch of how a key quantity has moved across a span of time, typically months to years. The shape of the BOTG is a diagnostic fingerprint pointing toward the type(s) of feedback loops at work.

- **Structure** — The arrangement of stocks, flows, feedback loops, and delays that generates a system's behavior. Structure is the third layer of the iceberg; changing it changes the pattern, which changes the frequency of events.

- **Mental model** — The beliefs, assumptions, goals, and implicit rules held by the people who build and operate a system. Mental models are the deepest layer of the iceberg; they hold structures in place and are the hardest — and highest-leverage — thing to change.

- **The iceberg / levels-of-perspective ladder** — The four-level framework: events (tip, visible) → patterns of behavior → structure → mental models (base, invisible). Each level is deeper, less visible, and more causally powerful than the one above it. The corresponding postures are reacting → anticipating → redesigning → transforming.

- **S-curve** — A behavior shape characterized by rapid early growth that slows and flattens into a plateau. The fingerprint of a reinforcing loop meeting a balancing constraint. The plateau height is determined by the limit of the resource or capacity that the balancing loop is defending.

- **Overshoot-and-collapse** — A behavior shape characterized by growth beyond a sustainable peak followed by a significant decline. The fingerprint of a reinforcing loop that depleted the resource feeding it, typically via a delay that hid the depletion until it was too late to correct gradually.

- **Oscillation** — A behavior shape characterized by regular up-down-up-down cycling around some level. The fingerprint of a balancing loop operating with a significant delay: the correction overshoots the goal in one direction, then the correction to that overshoot overshoots in the other direction.

- **Fingerprint of structure** — The idea that each recurring behavior shape (accelerating growth, oscillation, S-curve, overshoot-and-collapse) is produced by a specific combination of loop types and delays, and therefore points diagnostically back to the structure underneath.

- **Reinforcing loop** — A feedback loop in which a change in a quantity produces further change in the same direction: more leads to more (or less leads to less). The engine of exponential growth and of collapse. Established in Rung 3.

- **Balancing loop** — A feedback loop in which a gap between a current state and a goal drives corrective action to close the gap. The goal-seeking mechanism of systems; tends toward stability in the absence of delays. Established in Rung 4.

- **Delay** — A lag between an action and its observed effect. Delays cause balancing loops to overshoot their goals, producing oscillation, and can hide the depletion of resources feeding reinforcing loops, contributing to overshoot-and-collapse. Established in Rung 5.

- **Perception delay** — A specific type of delay in which information about the current state of a stock arrives late to the decision-maker, so corrections are calibrated to an outdated picture of the system. A common driver of oscillation.

---

## Going deeper

**Read:**
- The iceberg model is most clearly presented in works on organizational learning and systems dynamics; look for treatments of the "levels of perspective" or "systems iceberg" in the systems thinking literature. Donella Meadows' *Thinking in Systems* covers the BOTG and the relationship between behavior and structure throughout Part One.
- Peter Senge's work on mental models (in *The Fifth Discipline*) develops Level 4 of the iceberg in depth, connecting it to the ladder of inference and to why organizations resist structural change even when the dysfunction is visible.

**Practice:**
- Sketch a BOTG for three recurring problems in your current context — one personal, one team-level, one organizational. Do not worry about precision; focus on getting the shape right. For each, name the shape and write one sentence inferring the loop.
- Take a recent incident postmortem and rewrite the "root cause" section using the iceberg template. Notice what the original postmortem stopped at (almost certainly Level 1 or Level 2) and what a Level 3-4 analysis adds.
- Keep a "pattern log" for four weeks: every time something goes wrong, note it on a timeline. At the end of four weeks, look for any quantities that appear three or more times. Sketch the BOTG for each.

**Bridge to Rung 7 — Emergence and Local Optimization:**
Once you can read whole-system behavior from the BOTG, you are ready for a harder problem: behavior that belongs to the system but appears in none of its parts. Rung 7 confronts you with *emergence* — properties and behaviors that arise from the interactions among elements, not from the elements themselves — and the trap of *local optimization*, in which improving one part on its own terms actively degrades the whole. The BOTG is your entry point: you have been looking at a single quantity over time. Rung 7 asks you to hold multiple quantities simultaneously and notice that optimizing one can destabilize the others in ways no individual part can see or prevent.
