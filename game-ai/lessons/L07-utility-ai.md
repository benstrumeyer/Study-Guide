# L07 — Utility AI: Scoring the World to Choose

> **Numbers beat rules**: instead of writing conditions that describe when to act, you write functions that describe how much you want to act — and the highest score wins.

**Tier:** Advanced  ·  **Lesson handle:** Design a four-action utility scorer for an NPC (eat, sleep, flee, socialize) with named considerations and response curves per action, and explain a concrete case where utility selection beats a behavior tree.

---

## Intuition

Imagine you are standing in a food court. There is a burger place, a noodle bar, a salad counter, and a coffee stand. You do not follow a decision tree ("if hungry and no meeting in 30 minutes, go to burger place; else if tired, go to coffee stand…"). You glance around and something closer to the following happens in your head: the burger scores high because you skipped breakfast; the noodle bar scores a little lower because the queue looks long; the salad scores low because you had salad twice this week; the coffee stands high because you are fading fast. You walk to whichever stall feels most compelling in that moment, and the feeling is the composite of all those pushes.

That is utility AI. Every candidate action gets scored by a bundle of considerations — hunger, fatigue, queue length, novelty — and the action with the highest total score wins. Nothing is hard-wired. The NPC does not care about which branch it is on; it cares only about which number is biggest.

The classic demonstration of this in games is The Sims. Every interaction — chatting, eating, sleeping, watching TV, using the bathroom — is scored against eight internal meters: Hunger, Energy, Fun, Social, Hygiene, Bladder, Comfort, and Environment. The game picks the action (or nudges the player toward it) with the highest combined score. That mechanic, in a game from the year 2000, is a direct ancestor of the industrial-grade utility frameworks used in AAA titles today.

---

## What's Actually Happening

### Utility Theory in One Paragraph

Economic utility theory says that a rational agent assigns a numeric "value" to every possible outcome and chooses the action that maximizes expected value. Game AI borrows this idea but strips away the probability math for real-time use: instead of *expected* utility, we compute *current* utility — how desirable is this action right now, given the state of the world? The result is fast, continuous, and gracefully degrades as circumstances shift.

### Considerations

A **consideration** is a named input to an action's score. It answers a narrow question: "How hungry am I?" or "How close is the nearest threat?" Each consideration:

1. Reads one value from the world (a blackboard entry, a sensory percept, a timer).
2. Normalizes that raw value to the range **[0, 1]**.
3. Passes the normalized value through a **response curve** that maps it to a utility score, also in [0, 1].

The key discipline is keeping considerations *narrow and single-purpose*. A consideration should ask one question, not two. "How hungry and also how close to food am I?" is two considerations masquerading as one.

### Response Curves

The response curve is where the design lives. You are not just mapping linearly; you are expressing a *shape of desire*. The four curves you will use constantly:

**Linear** (`y = x` or `y = mx + b`): Desire rises or falls in direct proportion to the input. Good for "health as a fraction of max" or "distance as a fraction of max range."

**Exponential / Power** (`y = x^n`): When `n > 1` the curve is convex — the agent cares little at low values but urgency ramps quickly at high values. Hunger works this way: you can ignore mild hunger for a long time, but acute hunger demands immediate action. When `n < 1` the curve is concave — early gains matter most (diminishing returns). Useful for "we already have three allies nearby; a fourth barely helps."

**Logistic / Sigmoid** (`y = 1 / (1 + e^(-k(x - x0)))`): The S-curve. Stays near zero, transitions sharply around a midpoint, then plateaus near one. Excellent for threat detection: a distant enemy scores nearly zero, but once within strike range the score flips hard toward one.

**Step**: Binary, `y = 0 if x < threshold, else 1`. Useful as a gate — "there is food available at all" — but overuse of steps turns utility AI back into a decision tree. Use sparingly.

You do not have to derive these from scratch every time. Most utility systems expose a curve editor (or at minimum a table of parameters) so a designer can tweak a power exponent or a sigmoid steepness without touching code.

### Normalization

Before hitting a curve, every raw value must be in [0, 1]. This is not optional. If hunger is measured in calories (0–3000) and threat distance in meters (0–50), mixing them without normalization produces garbage — the bigger-numbered axis dominates regardless of its actual importance.

The normalization transform is usually `normalized = (raw - min) / (max - min)` where `min` and `max` are designer-specified bounds for that sensor. Clamp the result to [0, 1] to handle out-of-bounds readings.

### Weighting and Aggregation

Once each consideration produces a score in [0, 1], you must combine them into a single action score. Two strategies:

**Weighted sum** (additive):
```
action_score = Σ (weight_i × consideration_i)  /  Σ weight_i
```
Pros: intuitive, easy to reason about. Cons: a very high score on one consideration can fully compensate for zeroes elsewhere. If flee has high score on "threat nearby" but zero on "has escape route," additive aggregation might still pick flee — which is wrong.

**Multiplicative**:
```
action_score = Π consideration_i
```
One consideration at zero kills the whole action. This enforces "all conditions must be somewhat met" without writing a single explicit guard. The Infinite Axis Utility System (IAUS) uses multiplication as the default, with an optional compensation factor to prevent a large number of considerations from collectively dragging every action toward zero:

```
compensated_score = raw_product × (1 + (1 - raw_product) × (1 - 1/n))
```
where `n` is the number of considerations. This partial-compensation formula was popularized by Dave Mark in his GDC talks on utility AI and blunts — but does not eliminate — the shrinkage from many multiplied fractions.

In practice many teams use multiplication within a single action and a weighted sum across actions (or simply take the max). The combination depends on the semantics you want.

### Dual-Utility: Rank Then Weight

A common refinement is the **dual-utility** pattern. Before computing the full weighted score, you run a fast **viability check**: does this action pass a minimum threshold? If not, discard it entirely without computing the rest.

Example: "socialize" has a viability check — "is there a friendly agent within 20 metres?" If no, viability = 0 and the action is removed from this frame's candidate set. The expensive multi-consideration score is never computed. This keeps the system O(viable actions × considerations) rather than O(all actions × considerations), which matters in a scene with dozens of NPCs and hundreds of candidate behaviors.

### Highest-Score Action Selection

After scoring, the simplest policy is **argmax** — just run the highest-scoring action. But pure argmax produces jittery behavior if two actions score nearly equally and the scores oscillate frame-to-frame. Two common fixes:

**Inertia bonus**: Add a small bonus (say, 0.05) to whatever action is *currently running*. The agent sticks with an action until another action beats it by more than the bonus. Simple to implement, very effective.

**Cooldown/refractory period**: Once an action completes or is interrupted, it cannot be selected again for N seconds. Prevents the agent from flip-flopping between eat and sleep every other tick.

**Softmax sampling** (less common in AAA but seen in research and indie projects): Rather than taking the single highest score, treat scores as unnormalized probabilities and sample from the distribution. This produces pleasingly varied behavior at the cost of predictability. The temperature parameter controls how "focused" the sampling is.

### The Infinite Axis Utility System

Dave Mark's IAUS — described in his GDC 2012 talk "Improving AI Decision Modeling Through Utility Theory" and refined in subsequent work with Kevin Dill — gives the pattern its most industrial form. The key ideas:

- Actions are first-class objects with a list of considerations and a curve per consideration.
- Considerations read from a shared **context** object (the world state snapshot for this tick).
- Scores are combined multiplicatively with compensation.
- An **action set** is selected (not just a single action), allowing layered behaviors: a locomotion set, a combat set, a social set, all scored independently.
- The system is data-driven — designers can add/remove/tune actions and curves without code changes.

A data-driven action definition — the kind a designer edits without touching code — looks something like this:

```json
{
  "action": "Eat",
  "considerations": [
    { "name": "HungerLevel", "input": "hunger", "curve": "power", "exponent": 2.5 },
    { "name": "NotExhausted", "input": "1 - fatigue", "curve": "linear" }
  ],
  "viability": { "input": "food_nearby", "curve": "step", "threshold": 0.5 },
  "aggregation": "multiply",
  "weight": 1.0
}
```

The IAUS has influenced utility libraries in Unity (e.g., the Apex Utility AI package, now discontinued but widely cloned) and Unreal (custom utility systems in several studios). The underlying pattern — normalize → curve → multiply → compensate → select — is portable to any language or engine.

### Blending Utility Scorers into Behavior Trees

Utility AI and behavior trees are not rivals; they are often combined. The most common hybrid: a **behavior tree** handles the *structure and sequencing* of behavior (walk to food, wait in queue, eat, celebrate) while a **utility scorer** handles the *selection* of which high-level goal to pursue. The utility layer outputs one of a small set of goal tokens ("eat", "sleep", "flee"), and the behavior tree is parameterized to execute the corresponding sub-tree.

A cleaner alternative used in some engines: a **utility selector node** replaces the ordinary BT selector. Instead of checking children left-to-right until one succeeds, the utility selector scores all children and runs the highest-scoring one. This lets you drop a utility scorer anywhere inside a behavior tree, giving you local continuous decision-making without converting the whole system.

### Appraisal-Driven Decisions

"Appraisal" is the term for the agent's internal evaluation of a percept or event. In utility AI, appraisal happens through considerations. When the NPC sees an enemy, a consideration named "ThreatProximity" reads the distance to the nearest hostile and curves it sharply. That appraisal then flows into the utility scores for every action that cares about threats.

A more sophisticated appraisal system gives the NPC emotional state that mediates utility. A "fear" variable rises when threats are seen; that variable feeds into multiple considerations ("flee" scores higher when fear is high, "socialize" scores lower). This is how utility AI can produce apparently *emotional* behavior without simulating emotions explicitly — the utility math *acts as if* the NPC is afraid, because the scores shift in ways that produce fearful behavior.

---

## The Workflow (copy this)

1. **List candidate actions.** Write down every behavior the NPC should be capable of. Keep the list modest at first — four to eight actions is plenty for a prototype.

2. **For each action, list considerations.** Ask: "What facts about the world should push this action up or down?" Name each consideration in plain English ("HungerLevel", "ThreatDistance", "EnergyReserve"). Aim for two to four considerations per action.

3. **Define the sensor for each consideration.** What raw value does it read? From where? What are the min and max bounds for normalization?

4. **Choose a response curve for each consideration.** Sketch the shape on paper first. Is urgency proportional (linear)? Does it spike at extremes (exponential with n > 1)? Does it have a threshold (sigmoid)? Write down the curve type and its key parameters.

5. **Decide on aggregation.** Start multiplicative. If an action has only one or two considerations, weighted sum is fine. Add a viability check if any consideration is a hard gate.

6. **Set a default weight for each action.** Start at 1.0 for all actions. Only differentiate weights when playtesting reveals that one action is chronically over- or under-selected.

7. **Add an inertia bonus.** Add 0.05 (or similar) to the currently-running action on every tick. Tune until switching feels natural.

8. **Playtest and tune curves.** The first set of curves will be wrong. Watch the NPC, identify which action is dominating or being ignored, then tweak the curve shape or normalization bounds — not the weights — until selection feels right.

9. **Add cooldowns where needed.** If any action flip-flops, add a refractory period. Start with 0.5–2 seconds.

10. **Document every consideration and curve in a table.** This becomes your system's living specification and the reference designers use when adding new actions.

---

## Produce the Artifact

Walk through designing a four-action utility scorer for a survival-game NPC. The NPC has four candidate actions: **Eat**, **Sleep**, **Flee**, **Socialize**. Below is the full design.

---

### World State Snapshot (what the NPC can read each tick)

| Variable | Range | Meaning |
|---|---|---|
| `hunger` | 0–1 | 0 = full, 1 = starving |
| `fatigue` | 0–1 | 0 = rested, 1 = exhausted |
| `health` | 0–1 | 0 = near death, 1 = full health |
| `threat_distance` | 0–50 m | distance to nearest hostile (50+ = no threat) |
| `food_nearby` | 0 or 1 | is a food source within 10 m? |
| `ally_count` | 0–5 | number of friendly agents within 15 m |
| `social_need` | 0–1 | 0 = socially satisfied, 1 = isolated |

---

### Action: Eat

**Goal**: Reduce hunger when food is available.

| Consideration | Sensor | Normalization | Curve | Rationale |
|---|---|---|---|---|
| `HungerLevel` | `hunger` | already 0–1 | Power n=2.5 (convex) | Mild hunger is tolerable; acute hunger is urgent. The curve stays low until about 0.6, then accelerates. |
| `FoodAvailable` | `food_nearby` | already 0–1 | Step (threshold = 0.5) | Used as viability check. If no food nearby, discard Eat entirely. |
| `NotExhausted` | `1 - fatigue` | already 0–1 | Linear | If exhausted, eating becomes less compelling relative to sleep — not impossible, just lower priority. |

**Aggregation**: viability check on `FoodAvailable` first, then multiply `HungerLevel_curved` × `NotExhausted_curved`.

**Pseudocode**:
```
// Considerations
food_score     = step(food_nearby, threshold=0.5)  // viability gate
hunger_curved  = pow(hunger, 2.5)
energy_curved  = 1.0 - fatigue                      // linear inverse

// Aggregate
if food_score < 1.0:
    eat_score = 0.0                                 // not viable
else:
    eat_score = hunger_curved * energy_curved
```

---

### Action: Sleep

**Goal**: Recover energy when fatigued.

| Consideration | Sensor | Normalization | Curve | Rationale |
|---|---|---|---|---|
| `FatigueLevel` | `fatigue` | already 0–1 | Power n=3 (convex) | Sleep is very deferrable until fatigue is high. The steep exponent keeps sleep from competing with other actions until the NPC is genuinely tired. |
| `Safety` | `threat_distance / 50` | 0–1 (clamp) | Logistic, steep around 0.3 | You do not sleep when a threat is close. Safety scores near 1 when no threat; plummets when threat is within 15 m. |

**Aggregation**: multiply `FatigueLevel_curved` × `Safety_curved`.

**Key design note**: The logistic on Safety means sleep collapses to near-zero the instant a threat appears, which is the desired behavior. You could implement this as a viability gate (threat_distance < 10 → discard sleep) instead, but the logistic produces a softer transition that looks more natural.

---

### Action: Flee

**Goal**: Increase distance from threats when health or safety is low.

| Consideration | Sensor | Normalization | Curve | Rationale |
|---|---|---|---|---|
| `ThreatProximity` | `1 - (threat_distance / 50)` | 0–1 | Logistic, steep around 0.5 | Score is low when threat is far, spikes when threat is near. |
| `HealthVulnerability` | `1 - health` | 0–1 | Power n=0.5 (concave) | Even moderate damage makes fleeing more attractive; you don't wait until you're about to die. |

**Viability**: if `threat_distance >= 50`, threat_nearby = false → discard Flee entirely (no hostile detected).

**Aggregation**: viability check, then multiply `ThreatProximity_curved` × `HealthVulnerability_curved`.

**Key design note**: `ThreatProximity` uses the *inverse* of normalized distance so that closeness maps to high score. This inversion is done at the normalization step — the curve itself is then a normal logistic. Keeping the inversion in the normalization (not the curve) makes the curve library reusable.

---

### Action: Socialize

**Goal**: Reduce social need by interacting with nearby allies.

| Consideration | Sensor | Normalization | Curve | Rationale |
|---|---|---|---|---|
| `SocialNeed` | `social_need` | already 0–1 | Power n=1.5 (mildly convex) | Social need rises gradually; the NPC prefers other actions until loneliness becomes real. |
| `AlliesNearby` | `ally_count / 5` | 0–1 (clamp) | Power n=0.5 (concave) | Even one nearby ally makes socializing possible; additional allies provide diminishing benefit. |
| `NotInDanger` | `threat_distance / 50` | 0–1 | Step (threshold = 0.3) | Viability gate: if a threat is closer than 15 m, socializing is suppressed entirely. |

**Aggregation**: viability check on `NotInDanger`, then multiply `SocialNeed_curved` × `AlliesNearby_curved`.

---

### Concrete Trace: What Happens When a Threat Appears

Suppose the NPC's state is: `hunger=0.5, fatigue=0.4, health=0.9, threat_distance=8m, food_nearby=1, ally_count=2, social_need=0.6`.

- **Eat**: viability passes (food nearby). `hunger_curved = 0.5^2.5 ≈ 0.18`. `energy_curved = 0.6`. Score ≈ `0.18 × 0.6 = 0.11`.
- **Sleep**: `fatigue_curved = 0.4^3 = 0.064`. Safety logistic at `8/50 = 0.16` → near the steep zone → `safety ≈ 0.05`. Score ≈ `0.064 × 0.05 = 0.003`.
- **Flee**: viability passes (threat nearby). `threat_proximity_curved = logistic(1 - 0.16) ≈ 0.93`. `health_vuln_curved = (0.1)^0.5 ≈ 0.32`. Score ≈ `0.93 × 0.32 = 0.30`.
- **Socialize**: viability fails (threat at 8 m < 15 m threshold). Score = 0.

**Winner: Flee** with score 0.30. The NPC runs. If the threat moves away to 40 m: threat_proximity drops near zero, Flee score collapses, Eat rises back to 0.11 and becomes the winner. The transition is smooth and automatic — no state machine, no rule update.

---

### Where Utility Beats a Behavior Tree: The Concrete Case

Imagine you model this same NPC in a behavior tree. You write a priority selector: Flee (highest priority) → Eat → Sleep → Socialize. This works for the basic cases. Now your designer asks: "Can the NPC eat even when slightly threatened, if it is starving?" In a behavior tree, you add a condition: "if hunger > 0.8 AND threat_distance > 20, allow Eat before Flee." Fine. Then: "But if the NPC is both starving and exhausted, sleep should edge out eating." Another condition. Then: "If there are two allies nearby and a distant threat, socializing should be acceptable." More conditions.

After three feature requests, your "Flee → Eat → Sleep → Socialize" tree has turned into a thicket of nested conditions, custom decorators, and hand-wired priorities. Every new nuance requires a programmer. The tree is fragile because adding a rule in one place can silently break another.

With utility AI, those three feature requests are implemented by:
1. Reducing the power exponent on `ThreatProximity` slightly (threat matters less at a distance).
2. Ensuring `fatigue_curved` and `hunger_curved` both contribute their scores — no rule needed; they naturally trade off.
3. Reducing the viability threshold for Socialize from 15 m to 25 m when ally_count > 1.

Three curve/parameter tweaks, each local, each designer-accessible. The scoring handles the rest. This is the core argument for utility AI: **you design preferences, not priorities**. Preferences compose; priorities conflict.

---

## Pitfalls

1. **Failing to normalize before curving.**
The raw sensor value feeds directly into the curve, producing scores that depend on units (metres vs centimetres, hit points vs fractions). Two considerations with different raw ranges become incomparable and the one with larger numbers wins.
*Fix:* Always define explicit min/max bounds per consideration and clamp-normalize before the curve. Make this a library helper, not an afterthought.

2. **Using only linear curves.**
Everything feels flat. Low hunger and high hunger compete on the same slope, so the NPC starts eating the moment it gets even slightly hungry and never stops.
*Fix:* Sketch the desired urgency shape before picking a curve. Most survival needs are convex (urgent only at extremes); use power n > 1 as a default starting point and tune from there.

3. **Too many considerations per action.**
Multiplicative aggregation shrinks the score geometrically. Eight considerations each scoring 0.7 multiply to `0.7^8 ≈ 0.06`, which is indistinguishable from zero. Every action ends up near zero and the selection becomes noisy.
*Fix:* Keep consideration count to two to four per action. Apply compensation if you genuinely need more. Or promote the weakest considerations to viability checks (binary) rather than soft scores.

4. **Treating weights as the primary tuning knob.**
Designers crank weights when scores feel wrong, and the system becomes unreadable. A hunger weight of 12 and a threat weight of 0.3 tell you nothing about the underlying design intent.
*Fix:* Tune curves first; adjust weights only to resolve scale differences after curves are set. Maintain a discipline that weights stay close to 1.0.

5. **No inertia, causing jitter.**
Two actions score 0.51 and 0.49 on frame N; they swap on frame N+1. The NPC stutters, walking one step toward food, then away, then toward it.
*Fix:* Add an inertia bonus to the running action. A value of 5–10% of the typical score range is usually enough to stabilize selection.

6. **Skipping documentation.**
Six months later no one remembers why the `SocialNeed` curve has a power of 1.5 or what the normalization bounds on `threat_distance` represent. New designers break the system because they cannot reason about it.
*Fix:* Maintain a living table (spreadsheet or wiki) with one row per consideration: action, consideration name, sensor, min/max, curve type, parameters, and a one-sentence rationale.

7. **Confusing utility AI with fuzzy logic.**
Utility AI scores actions, not facts. Fuzzy logic categorizes facts into fuzzy sets ("slightly hungry", "very hungry"). They can be combined — use fuzzy categorization inside a consideration — but they are different tools.
*Fix:* If you find yourself trying to classify world state into named linguistic categories, you might want fuzzy logic. If you are selecting among candidate actions based on scored preferences, stay with utility AI.

---

## Terms Used

- **Utility**: A numeric measure of how desirable a particular action or outcome is, in the range [0, 1] in game implementations.
- **Consideration**: A named, single-purpose function that reads one world-state value, normalizes it to [0, 1], and passes it through a response curve to produce a utility in [0, 1].
- **Response curve (utility curve)**: A mathematical function mapping a normalized input to a utility output. Common shapes: linear, power/exponential, logistic/sigmoid, step.
- **Normalization**: The transform `(raw - min) / (max - min)`, clamped to [0, 1], that converts a raw sensor value into a dimensionless fraction.
- **Weighting**: Multiplying a consideration's output by a designer-specified scalar before aggregation. Weights express relative importance across considerations.
- **Aggregation**: The step that combines multiple consideration scores into a single action score. Common methods: weighted sum (additive) and product (multiplicative).
- **Dual-utility**: A pattern where a fast viability check (pass/fail) precedes the full multi-consideration score, discarding unviable actions cheaply.
- **Inertia bonus**: A small constant added to the score of the currently-running action to prevent rapid flip-flopping between near-equal alternatives.
- **Highest-score selection (argmax)**: The policy of executing whichever action has the highest composite score on a given tick.
- **Infinite Axis Utility System (IAUS)**: Dave Mark's formalized framework for utility AI, featuring multiplicative aggregation with compensation, data-driven curve configuration, and action sets.
- **Compensation factor**: An adjustment applied after multiplicative aggregation to partially offset score shrinkage when many considerations are combined.
- **Utility selector node**: A behavior tree node that scores its children using utility considerations and runs the highest scorer, rather than checking left-to-right.
- **Appraisal**: The NPC's internal evaluation of a perceived event or world state, expressed here as consideration values that shift action utilities.
- **Refractory period (cooldown)**: A minimum time an action must be dormant before it can be selected again, preventing re-entry immediately after completion.
- **Softmax sampling**: A selection policy that treats action scores as unnormalized probabilities and samples stochastically rather than always selecting the maximum.

---

## Going Deeper

**Practice before L08:**

- Implement the four-action scorer from this lesson in code. Write a tick function that reads the world state, evaluates all considerations, aggregates, and prints the selected action. Use hardcoded test cases to confirm the concrete trace above matches your implementation.
- Add a fifth action of your own design (patrol, hide, call for help). Define two to three considerations, pick curves, and tune them against the existing four.
- Swap the multiplicative aggregation to weighted sum, run the same test cases, and note where the behavior diverges. Observe which aggregation handles the "sleeping while threatened" case better.
- Read Dave Mark's GDC 2012 talk slides ("Improving AI Decision Modeling Through Utility Theory") and his follow-up pieces with Kevin Dill. These are the primary sources, not paraphrases of paraphrases.
- If you have a Unity or Unreal project, try replacing one behavior tree selector with a scored utility selector. Observe what happens to edge-case behavior.

**Bridging to L08 — GOAP and Planning:**

Utility AI answers "what should I do right now?" It is excellent at expressing preferences and producing continuous, graceful behavior. What it does not do is *plan ahead*. Choosing to eat is trivial; choosing to eat requires finding food, which requires knowing there is a kitchen, which requires navigating a house — that is a sequence of steps, not a single scored action.

Goal-Oriented Action Planning (GOAP) answers "what sequence of actions gets me from here to my goal?" Instead of scoring actions in isolation, GOAP defines goals (desired world states), defines actions as precondition/effect pairs, and searches a graph of possible action sequences for the least-cost plan that achieves the goal. Where utility AI is reactive and score-driven, GOAP is deliberative and plan-driven.

The two systems are complementary. Utility AI is often used to *select the goal* ("I most urgently want to be fed"), and GOAP is used to *plan the sequence of actions* that achieves it ("go to kitchen → open fridge → take food → eat"). Understanding utility AI deeply — especially how considerations express preferences — will make the cost functions and heuristics in GOAP feel immediately familiar. The number-driven reasoning carries right across.
