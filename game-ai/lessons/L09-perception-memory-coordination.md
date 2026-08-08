# L09 — Senses, Memory, and Squads: Knowledge-Driven AI

> **AI that knows what it knows**: the moment your agents reason about incomplete, decaying information instead of omniscient truth, they stop feeling like puppets and start feeling like opponents.

**Tier:** Expert  ·  **Lesson handle:** Design a sensing-plus-memory system that makes a guard search your last-known position after losing sight of you, use an influence map or environment-query to pick cover, and explain how a squad coordinates flanking without a single central 'brain'.

---

## Intuition

Picture a detective who has just lost the suspect in a crowd. The detective does not freeze. She does not teleport to the correct alleyway. She reasons: *I last saw him heading east near the market stall. He is probably still within two blocks. The loading dock is a likely hiding spot.* She acts on her best model of the world, not on ground truth.

That is exactly what a perception-and-memory system does for a game AI agent. The agent does not see the game state. It sees stimuli — light, sound, footsteps, a muzzle flash — and builds a private, fallible, time-stamped model of reality. When the stimuli stop, the model decays. The agent acts on its stale belief until new evidence updates it.

This single insight separates "AI that reads from a global position array" from "AI that feels like a thinking adversary." An omniscient guard who always knows your position is frustrating. A guard who searches your last-known position, nearly catches you behind the crate, then calls his partner to cover the exit — that guard is memorable.

The second half of this lesson widens the lens to squads. A squad of guards is not one big brain. Each guard has its own senses and its own beliefs. But they share knowledge through communication, through a shared blackboard, and through environmental cues. Coordination emerges from local rules, not from a central scheduler issuing orders. Understanding how that works — and when to break the rule and add a thin layer of central authority — is the craft at this rung.

---

## What's Actually Happening

### Perception Is a Pipeline, Not a Boolean

The naive implementation: every frame, check `distance(agent, player) < 10`. If true, agent knows everything.

The reality-grounded implementation is a pipeline with four stages.

**Stage 1 — Stimulus detection.** The world generates stimuli: visual (a moving shape, a light source), auditory (a gunshot, a footstep, a door slam), tactile (a tripwire, a collision). Each stimulus has a position, an intensity, and a type. The agent does not sample the entire world; the world pushes stimuli to agents who are in range of them.

**Stage 2 — Filtering (can I actually perceive this?).** Before a stimulus registers, the agent runs eligibility tests. For vision: is the target within the cone angle? Is the line-of-sight raycast unobstructed? Is the target illuminated enough? For sound: is the distance within hearing range given the stimulus intensity? Is there a wall blocking the path? These tests are cheap geometry; do them before any memory writes.

**Stage 3 — Attention and attention limits.** Real perception has a capacity limit. A guard distracted by a noise may not notice motion on his periphery. Games usually simplify this to a priority queue: the most salient stimulus of each type wins. But more sophisticated systems model a "focus" target that suppresses peripheral stimuli, which makes feints and distractions mechanically meaningful.

**Stage 4 — Updating the belief model.** A stimulus that passes all filters updates the agent's knowledge representation. This is where memory lives.

---

### Vision Cones and Line-of-Sight Raycasts

A vision cone is defined by three parameters: range (how far), horizontal angle (how wide), and optionally a vertical angle (for 3D environments with elevation). A target passes the cone test if its position is within `range` meters and the angle between the agent's forward vector and the vector to the target is less than `half_angle`.

```pseudocode
function can_see(agent, target):
    to_target = normalize(target.position - agent.position)
    dist = length(target.position - agent.position)
    if dist > agent.vision_range:
        return false
    angle = acos(dot(agent.forward, to_target))
    if angle > agent.vision_half_angle:
        return false
    // Line-of-sight check
    hit = raycast(agent.eye_position, target.position)
    if hit.collider != target:
        return false
    // Optional: luminance check
    if target.light_level < agent.vision_light_threshold:
        return false
    return true
```

The raycast is the expensive part. On large maps with many agents, you will not run this every frame for every agent-target pair. Common optimizations:

- **Staggered updates.** Run perception checks on a fixed interval (every 100–200 ms) rather than every frame. Humans cannot react faster than 150–200 ms anyway; your AI should not either.
- **Spatial partitioning pre-filter.** Only raycast against targets within the cone's bounding sphere. A broad-phase check (using the game's octree or grid) eliminates most pairs before any geometry query.
- **Importance scaling.** The player always gets full-rate perception checks. Distant guards doing the same against each other can run at lower frequency.

For 2D top-down games, the line-of-sight check can be a 2D segment-vs-wall intersection test rather than a full 3D raycast. Some developers pre-bake a **visibility polygon** per navmesh cell to amortize cost — the guard's current cell tells you its visibility polygon, and you only raycast for targets on the polygon's boundary.

---

### Hearing and Stimulus Events

Sound perception inverts the direction of the pipeline. Instead of the guard polling the world, sound events are broadcast by sources and received by listeners.

A footstep event might look like:

```pseudocode
struct SoundStimulus:
    position: Vector3
    type: FOOTSTEP | GUNSHOT | DOOR | EXPLOSION
    intensity: float        // 0–1, affects radius
    source: Entity          // who caused it (may be null for ambient)
    timestamp: float
```

The game's acoustic system computes which agents are within hearing range (intensity × max_hearing_distance), optionally subtracting for walls (a rough occlusion factor — rarely full wave simulation). Each eligible agent receives the stimulus and can respond.

A gunshot might alert everyone within 50 meters. A crouched footstep on carpet might alert no one. The designer tunes these numbers; the system is the same.

The key engineering point: sound events should be **registered into the same memory system as visual perceptions**. A guard who hears a noise should store "I heard something at position X at time T" in exactly the same structure as "I saw the player at position X at time T." The downstream behavior — searching, alerting, transitioning alert state — does not need to care whether the stimulus was visual or auditory.

---

### Sensory Memory and Last-Known Position

This is the heart of the lesson. A **sensory memory** is a data structure that records what the agent perceived, where, when, and with what confidence. It is the bridge between raw stimuli and behavior.

A minimal memory record:

```pseudocode
struct PerceivedTarget:
    entity: Entity
    last_known_position: Vector3
    last_known_velocity: Vector3        // for predictive search
    last_perception_time: float
    confidence: float                   // 1.0 = currently seen, decays over time
    stimulus_type: VISUAL | AUDITORY | TACTILE
```

The `confidence` value decays over time. While the agent has line of sight, confidence is 1.0 and position is updated every perception tick. The moment line of sight breaks, the position freezes at the last confirmed location and confidence begins decaying — perhaps halving every three seconds. When confidence drops to zero, the memory is discarded (or archived as a cold record).

**Last-known position (LKP)** is the value of `last_known_position` at the moment sight broke. This is what the guard walks to when searching. It is not where you are — it is where the guard last knew you to be. If you sprinted around a corner while he was blinking, the LKP will be the last position before the corner, not your actual current position. That gap is where the player's agency lives.

Some systems augment LKP with a **predicted position**: extrapolate the last-known velocity forward by elapsed time, capped to a reasonable distance. A sprinting player disappearing around a corner might cause the guard to search not the corner itself but a point 10 meters past it. This makes guards feel smarter, but it can also feel unfair if overdone. Tune the prediction horizon to match the tone of your game.

---

### Knowledge Representation and Belief State

A single `PerceivedTarget` record is personal knowledge. But agents often need richer world models. Three common approaches, in increasing sophistication:

**Flat belief dictionaries.** Each agent maintains a dictionary keyed by entity, containing the latest memory record. Lookup is O(1), updates are simple, and it works fine for small squads with a handful of tracked entities. The downside: no structure to reason about uncertainty or relationships.

**Hierarchical knowledge bases.** Some games give agents a belief state that includes not just "where is the player" but "is the player armed," "is the player in cover," "was there a recent gunshot," "how many hostiles are in the building." These facts are represented as typed predicates — exactly the same format used by GOAP from L08. A planner can then query the knowledge base when selecting a goal or action. The sensing pipeline writes facts; the planner reads them. This is a clean separation.

**Probabilistic maps.** For stealth games, some studios model a **probability distribution** over the target's location rather than a point estimate. Instead of "last known position = (42, 0, 17)," the guard carries a 2D grid of probabilities that represents "how likely is it that the target is in each cell." Hearing a noise spikes probability around the noise's origin. Time passing diffuses the distribution (the target could have moved). Visual confirmation collapses it back to a delta. This makes searching behavior feel genuinely intelligent — the guard prioritizes cells with high probability. The cost is higher memory and query complexity; it suits projects with a dedicated search/stealth simulation as a core mechanic, not background NPC behavior.

For most games, the flat belief dictionary or hierarchical knowledge base is the right call. Probabilistic maps are powerful but expensive to tune and debug.

---

### Shared Blackboards

A **blackboard** is a shared mutable data structure that multiple agents can read from and write to. Think of it as a corkboard in a police station: any detective can pin a note ("suspect spotted at 3rd and Main, 14:32"), and any other detective can read it.

In practice, a squad blackboard might store:

- The last-known position of each hostile, tagged with which agent reported it and when
- The current alert level of the squad
- Which cells of the map have been searched recently
- Role assignments ("Agent A is suppressing, Agent B is flanking")
- A priority queue of tasks for unoccupied agents

The blackboard is not a brain. It does not issue orders. It is a communication medium. Each agent reads from it, makes its own decisions based on its own behavior tree or planner, and optionally writes back.

The critical design rule for blackboards: **writes must be tagged with a timestamp and a source.** An agent reading a LKP from the blackboard should know it was reported 4 seconds ago by Agent 3, not freshly confirmed. Stale blackboard data should be treated with lower confidence than fresh personal perception.

```json
{
  "key": "squad.lkp.player_1",
  "position": [42.3, 0.0, 17.8],
  "reportedBy": "guard_03",
  "timestamp": 118.42,
  "confidence": 0.85
}
```

Unity's DOTS/ECS crowd-agent approaches and Unreal's EQS + Behavior Tree combo both encourage blackboard-style shared state, though Unreal's Behavior Tree blackboard is per-agent by default — squads need an additional shared structure (often a UObject or component on a squad manager actor) to share state across the tree.

---

### Influence Maps

An **influence map** is a spatial data structure — typically a 2D grid overlaid on the world — where each cell stores a scalar value representing some quantity of interest. You can have an influence map for:

- **Threat level**: how dangerous is each cell? High near enemies, low in covered areas.
- **Ally presence**: how many friendly units are in or near each cell?
- **Noise level**: how recently was there a loud event near each cell?
- **Exploration coverage**: how recently was this cell searched?

Influence propagates across the grid using a diffusion or falloff kernel. A single hostile presence at cell (10, 10) might spread threat influence to neighbors with a Gaussian falloff over a 5-cell radius. Sum together multiple sources and you get a continuous heat map of the tactical situation.

Computing influence maps from scratch each frame is expensive. Production implementations use one or more of:

- **Incremental updates**: only recompute cells near changed sources.
- **Coarse grids**: the influence map runs at a lower resolution than the navmesh (one cell per 4×4 meters rather than per 1×1).
- **Separate update frequency**: update influence maps every 250–500 ms, not every frame.

**Reading from influence maps** is where the value shows up in behavior. An agent choosing where to move can sample the threat map and the ally presence map, combine them with a tactical goal ("I want low threat and no ally crowding"), and walk to the cell with the best combined score. This is cheap, spatial, and produces naturally distributed positioning without any explicit coordination.

---

### Environment Query System (EQS) and Spatial Queries

Influence maps are excellent for continuous scalar fields, but sometimes you need to ask more complex spatial questions: "Find me a valid cover point within 20 meters that has line-of-sight to the threat and blocks line-of-sight from the player."

This class of query is what Unreal Engine's **Environment Query System (EQS)** formalizes, though the concept exists in every engine under different names. The pattern is:

1. **Generate candidates.** Sample a set of points — navmesh nodes, cover nodes, pre-baked cover spots, or a grid of positions within a radius.
2. **Filter candidates.** Eliminate candidates that fail hard requirements (not reachable, occupied by another agent, inside a no-go zone).
3. **Score candidates.** For each surviving candidate, compute a weighted sum of scores: distance to agent, line-of-sight to threat, exposure to player, distance to ally, etc.
4. **Select.** Return the highest-scoring candidate, or sample stochastically from the top-N to add variation.

The result is a spatial decision that feels contextual and smart. The guard does not just run to cover; she runs to *the best cover given her tactical situation*. The same query system can answer "where should I flank from," "where is the best sniping position," "where should I patrol next."

**Cover selection** specifically: cover spots are often pre-authored in the level (designers place cover nodes on walls, pillars, barriers) or auto-detected at runtime (scan navmesh edges for geometry transitions that indicate a low wall or corner). Each cover node stores metadata: which directions it blocks, whether it allows peek-left/peek-right, its capacity (how many agents can use it simultaneously). An EQS query for cover filters to nodes that block line-of-sight from the threat, scores by distance and exposure, and checks capacity.

Auto-detected cover is more robust for procedural levels; pre-authored cover is more reliable in bespoke levels where designers know the intended sightlines. Most shipped games use pre-authored cover with a runtime fallback query.

---

### Squad Coordination Without a Central Brain

Here is where the lesson goes from "smart individual" to "smart group." The wrong mental model: a squad commander issues commands ("you, go left; you, cover; you, suppress"). The right mental model: each agent pursues a local role given shared information, and cooperation emerges.

**Decentralized coordination** relies on three mechanisms:

**1. Shared knowledge (the blackboard).** When one agent spots the player, it writes the sighting to the squad blackboard. Every other agent reads the updated LKP and can immediately incorporate it into its planning. No radio call modeled explicitly — the shared data structure does the work. If your game wants explicit radio callouts (for audio and feel), fire those as side effects of the blackboard write.

**2. Role assignment via claiming.** Instead of a commander assigning roles, each agent tries to claim a role from a priority list. The blackboard tracks which roles are filled. When a suppressor role is empty, any unclaimed agent checks whether it is the best candidate (by distance to cover, current health, weapon type) and claims it. When the suppressor is killed, the role opens up and another agent claims it next tick. This is inherently resilient — no commander to kill, no single point of failure.

Role claiming works well for simple role sets (suppressor, flanker, medic, scout). For complex tactical plans with ordering dependencies ("A must suppress before B can advance"), you need a thin coordination layer — see below.

**3. Spatial separation via influence maps.** Even without explicit coordination, agents naturally spread out if each agent penalizes positions already occupied by allies. The ally-presence influence map creates implicit repulsion. Two agents will not stack on the same cover node because each scores that node lower when it is already occupied. Flanking emerges because each agent independently seeks an angle on the target that is not already covered by another ally.

---

### When to Add a Thin Central Layer

Decentralized coordination is robust and scales, but it has limits. Complex maneuvers — coordinated breaches, synchronized flanks with specific timing, escort missions — require some sequencing. The minimal approach: a **squad director** that is not a full commander but a lightweight state machine governing squad-level phase transitions.

```pseudocode
enum SquadPhase:
    PATROL
    ALERT        // player spotted, gathering
    SUPPRESS     // fire team suppressing, flank team moving
    ASSAULT      // all agents advance
    SEARCH       // player lost, searching

struct SquadDirector:
    phase: SquadPhase
    blackboard: SharedBlackboard
    members: List[Agent]

function SquadDirector.update():
    switch phase:
        PATROL:
            if blackboard.has_confirmed_sighting():
                transition(ALERT)
        ALERT:
            if suppressor_in_position() and flanker_assigned():
                transition(SUPPRESS)
        SUPPRESS:
            if flanker_reached_angle():
                broadcast_assault_signal()
                transition(ASSAULT)
        ASSAULT:
            if blackboard.target_lost():
                transition(SEARCH)
        SEARCH:
            if all_search_zones_cleared():
                transition(PATROL)
```

The director does not micromanage agents. It changes the squad phase, which each agent reads from the blackboard and uses to modulate its own goal selection. An agent in SUPPRESS phase picks a suppression behavior. An agent in ASSAULT phase picks an advance behavior. The director is a phase clock, not a puppet master.

This thin central layer gives you sequencing and timing without the fragility of a full top-down controller. It is the "command intent" model from military doctrine: the commander sets the objective and timing; each soldier uses their own judgment to execute within that intent.

---

### Alert States as a Perception Aggregator

A practical detail that ties everything together: **alert states** are the high-level summary of an agent's belief about the threat situation. Common three-tier model:

- **Unaware / Green**: no stimulus registered. Normal patrol behavior.
- **Suspicious / Yellow**: stimulus detected but unconfirmed (a noise, a shadow). Investigation behavior — head toward the stimulus, increase perception sensitivity.
- **Alert / Red**: threat confirmed visually. Combat or high-urgency response behavior.

Transitioning between states requires evidence accumulation, not instant snap. A single noise does not push to Red; it pushes to Yellow. Visual confirmation within a time window pushes to Red. This prevents flickering and makes the AI feel more deliberate.

Alert states are per-agent but contagious. When an agent writes Red to the blackboard, neighboring agents can raise their own state in response — the classic "alarm has been raised" propagation. The radius and speed of propagation is a game-design dial: tight and slow for stealth games, wide and fast for action games.

```mermaid
stateDiagram-v2
    [*] --> Green
    Green --> Yellow: unconfirmed stimulus detected
    Yellow --> Green: stimulus fades, nothing confirmed
    Yellow --> Red: visual confirmation within window
    Red --> Yellow: target lost, confidence decaying
    Yellow --> Yellow: additional stimuli reinforce suspicion
```
*A single noise nudges the agent to Yellow, not Red — only accumulated or confirmed evidence pushes it the rest of the way.*

---

## The Workflow (copy this)

Use this procedure whenever you are designing or building a perception-and-coordination system.

1. **Define your stimuli.** List every type of sensory event your game will produce: visual, auditory, tactile, etc. Give each a position, intensity, and type. Decide whether stimuli are polled (agent asks each frame) or pushed (event broadcast to nearby agents). For most games, push is cleaner.

2. **Build the filtering pipeline per sense.** For vision: cone angle + range + raycast + optional luminance. For hearing: range × intensity + optional occlusion. Write a `can_perceive(agent, stimulus)` function that is testable in isolation.

3. **Design the memory record.** At minimum: entity, last-known-position, last-perception-time, confidence, stimulus-type. Decide on your confidence decay curve — linear, exponential, step-function at fixed intervals.

4. **Wire perception to belief state.** On each perception tick, update the relevant memory record. On each update tick, decay confidence for all records not currently perceived. Discard records whose confidence falls below a threshold.

5. **Implement LKP behavior.** When an agent loses sight of a target, fire a "target lost" event. The agent transitions to a search goal, using the LKP from its memory record as the search destination. Add optional LKP extrapolation if your game wants predictive searching.

6. **Set up the squad blackboard.** Create a shared data structure accessible to all squad members. Define write operations (report sighting, claim role, mark cell searched) and their timestamp semantics. Wire each agent's perception output to blackboard writes.

7. **Build your spatial query.** Enumerate what questions your AI needs to answer spatially: "best cover," "best flank position," "best search waypoint." For each: define candidate generation, filters, and scoring weights. Test by visualizing candidates and scores in your editor.

8. **Implement role claiming.** Define your role set. Each agent, each tick, checks if its current role is still valid and whether a better role is available. Roles are registered on the blackboard to prevent duplicates.

9. **Add the squad director (if needed).** If your squad needs sequenced phases, implement a thin phase state machine on a squad-level object. It reads the blackboard and writes a phase value that agents use to modulate their goal selection.

10. **Tune with debug visualization.** Draw vision cones, raycast hits/misses, confidence values, blackboard entries, influence map heat, and EQS candidate scores in your editor's debug overlay. You cannot tune what you cannot see.

---

## Produce the Artifact

Walk through each component to convince yourself you could build this system.

**Part 1 — The sensing-to-LKP pipeline.**

Sketch the `PerceivedTarget` struct you would use for your guard. It should include at minimum: entity reference, last-known-position (a Vector3 or Vector2), last-seen timestamp (a float), and current confidence (a float between 0 and 1).

Describe in plain language how the confidence value changes each second: while the guard has clear line of sight, confidence is held at 1.0. The moment line-of-sight breaks, confidence decays by some amount per second (choose a value — 0.15 per second works for a ~7-second search window). When confidence reaches 0.0, the memory expires.

Describe the guard's alert state machine: Green (unaware, patrol), Yellow (suspicious, heard something), Red (confirmed sighting). Explain which transitions require accumulated evidence versus immediate response.

**Part 2 — The search behavior.**

When the guard loses visual contact (confidence just dropped below 1.0 from a 1.0 state), it transitions to a "search" goal. Describe what the guard does: move to the LKP stored in the memory record. On arrival, if the target is not re-sighted, choose a search pattern — sweep a radius around the LKP using pre-baked waypoints or a navmesh scatter. If confidence reaches zero mid-search, the guard may de-escalate to Yellow and then Green, returning to patrol with raised alertness for a cool-down period.

If your game includes LKP extrapolation, describe how you compute the predicted position: take the last-known velocity vector at the moment of LKP, multiply by elapsed time (capped at a maximum of 3–5 seconds of extrapolation to prevent absurd predictions), and use that predicted position as the search destination instead of the raw LKP.

**Part 3 — Cover selection via spatial query.**

Describe the cover query your guard runs when entering combat or search. Candidates: all cover nodes within 25 meters. Filters: must be reachable on the navmesh, must provide line-of-sight blocking from the threat direction, must not be occupied by another guard (check the blackboard). Scoring: lower score for cover close to the threat (unless the guard is aggressive — tune this per role), higher score for cover that allows a peek angle toward the threat, lower score for cover already chosen by another guard. The guard moves to the top-scoring valid candidate.

If you do not have pre-authored cover nodes: describe how you would generate candidates dynamically. Sample a ring of navmesh positions at 10–20 meters from the guard, test each for "is there solid geometry within 1 meter that could provide cover," score by threat exposure.

Alternatively, describe an influence map approach: maintain a threat-influence grid updated when hostiles move. The guard samples the grid and moves toward low-threat cells that still allow sightlines to the target.

**Part 4 — Squad coordination without a central brain.**

Describe a three-guard squad responding to a player sighting. Guard A has line of sight and writes the player's position to the blackboard. Guards B and C read the blackboard. Each guard evaluates the available roles: suppressor (stay at current position, maintain fire to pin the player), flanker-left, flanker-right. Guard A, already in position with line of sight, claims suppressor. Guards B and C, not yet in position, evaluate flanker-left and flanker-right. B is closer to the left corridor and claims flanker-left; C claims flanker-right.

Each guard now independently navigates toward its role's objective using EQS: B finds a flank position to the player's left with good sightlines and low exposure; C does the same on the right. Guard A continues to suppress from its position using the LKP on the blackboard. No single guard directed the others. The coordination emerged from shared information (the blackboard LKP and role registry) and independent decision-making.

Describe how this is robust: if Guard B is shot mid-flank, the flanker-left role is released on the blackboard. Guard C could switch if Guard A can cover both arcs; or the squad transitions to a two-guard suppress-and-advance. The system degrades gracefully.

---

## Pitfalls

1. **Omniscient AI disguised as perception.** You add a vision cone check, but you still read the player's position directly when calculating pathfinding or deciding whether to alert. The cone check is decorative; the AI cheats underneath.
   *Fix:* The only position the agent can use in any decision is the position stored in its memory record. If the memory record is empty or expired, the agent does not know where the player is — period. Enforce this by making the player's actual transform inaccessible to AI code except through the perception pipeline.

2. **LKP never expiring.** You store LKP on sight break but never decay or discard it. Guards search forever, across the entire map, which feels like cheating.
   *Fix:* Implement confidence decay. When confidence hits zero, the guard transitions out of search to a "lost target" state and eventually resumes patrol. The LKP record is archived or discarded.

3. **All guards alert instantly when one spots the player.** One guard fires a raycast and the entire squad flips to combat mode simultaneously, with no propagation delay or range limit.
   *Fix:* Alert propagation from blackboard reads should be gated on each agent's own alert state and a communication range. A guard who is out of radio range, or who is already at Red from a different cause, does not instantly inherit another guard's sighting. Add a short latency (0.5–1.5 seconds) to simulate communication.

4. **Cover selection ignoring capacity.** Multiple guards pile into the same cover node because each independently selected it as best.
   *Fix:* Cover nodes carry a maximum occupant count. When a guard claims a node, it registers on the blackboard. Other guards' EQS queries filter out fully occupied nodes. Guard claiming must be ordered to prevent race conditions — last-writer-wins is usually sufficient for frame-rate ticking.

5. **Influence maps updated every frame.** A 200×200 influence map updated at 60 Hz with Gaussian diffusion is a significant CPU cost, especially with many sources.
   *Fix:* Update influence maps on a fixed interval (every 200–500 ms) via a time-sliced job. Use a coarser grid than your navmesh. Consider splitting into separate maps per concern (threat, ally, search coverage) updated at different frequencies based on how rapidly they change.

6. **EQS candidates not filtered before scoring.** You generate 500 candidate positions and score all of them, including unreachable ones behind walls and occupied nodes.
   *Fix:* Apply hard filters first (reachability, occupancy, basic geometry checks) to eliminate candidates before scoring. Scoring should only run on a small surviving set. Pre-filter to a radius, not the whole map.

7. **Squad director over-centralizing.** The director starts making per-agent decisions ("Agent 2, move to position X") instead of setting phase. You end up with a fragile central AI that breaks whenever individual agents fail.
   *Fix:* The director's only outputs are squad-phase value and high-level intent written to the blackboard. Individual agents always retain autonomy over their specific position, path, and micro-decisions. "Flank the player" is a valid director intent; "go to (42, 0, 17) and crouch behind the third crate" is not.

8. **No debug visualization.** You cannot see what each agent believes, what its confidence is, what the influence map looks like, or which EQS candidates were evaluated.
   *Fix:* Invest in debug drawing early. Visualize vision cones, LKP markers, confidence bars, blackboard contents, and EQS scores as in-editor overlays. Time spent on debug tools pays off massively in tuning time saved. Every professional AI system you will encounter in production has extensive debug visualization.

---

## Terms Used

- **Stimulus**: a discrete sensory event in the world — a sound, a light, a vibration — described by position, intensity, type, and optionally source.
- **Vision cone**: the geometric volume within which an agent can potentially see targets, defined by range and angular width (and optionally vertical angle in 3D).
- **Line-of-sight raycast**: a physics query that traces a ray between two points and reports whether geometry obstructs the path; the definitive test for visual occlusion.
- **Sensory memory**: the per-agent data structure storing what entities have been perceived, where, when, and with what confidence.
- **Last-known position (LKP)**: the spatial position of a target at the moment the agent last had confirmed perception of it; the anchor point for search behavior.
- **Confidence / belief confidence**: a scalar representing how certain the agent is about the current state of a memory record; decays over time without fresh perception.
- **Predicted position**: an extrapolated estimate of where a target has moved since LKP, computed from last-known velocity and elapsed time.
- **Knowledge representation**: the data structures and schemas an agent uses to store and reason about beliefs about the world.
- **Belief state**: the full set of facts and uncertainties an agent currently holds about the world; the agent acts on this, not on ground truth.
- **Alert state**: a coarse categorical summary of the agent's perception situation (e.g., unaware / suspicious / alert), used to gate behavior transitions.
- **Blackboard (shared)**: a shared mutable data structure accessible to all agents in a group, used as a communication medium for facts, role assignments, and tactical data.
- **Influence map**: a spatial grid where each cell holds a scalar representing some tactical quantity (threat level, ally presence, search coverage); updated incrementally as sources change.
- **Environment Query System (EQS)**: a spatial query pattern that generates candidate positions, filters them by hard constraints, scores them by weighted criteria, and returns the best; popularized by Unreal Engine but the concept is engine-agnostic.
- **Cover node**: a pre-authored or dynamically detected point in the world that provides geometric protection from a threat direction; carries metadata about blocking direction and occupant capacity.
- **Role assignment**: the process by which agents in a squad claim behavioral roles (suppressor, flanker, scout) from a registry, preventing duplicate roles and enabling emergent coordination.
- **Decentralized coordination**: squad behavior that emerges from local agent decisions plus shared information, without a central controller issuing per-agent commands.
- **Squad director**: a thin, squad-level state machine that manages phase transitions (alert, suppress, assault, search) and broadcasts high-level intent to the blackboard; does not micromanage individual agents.
- **Attention / perceptual salience**: the prioritization of stimuli when multiple compete; a highly salient stimulus (muzzle flash) suppresses attention to lower-salience ones (distant footstep).
- **Confidence decay**: the process of reducing a memory record's confidence value over time when the percept is not actively refreshed; drives the transition from certain knowledge to search behavior to ignorance.
- **Probabilistic location map**: an advanced representation of target location as a probability distribution over spatial cells, rather than a point estimate; supports richer searching strategies.

---

## Going Deeper

**Practice before the next rung:**

- Implement a minimal LKP system in your engine. Place a guard and a player. Have the guard track the player in its memory record. When the player steps behind a wall, watch the guard walk to the LKP. Tune the confidence decay curve until the search duration feels fair but not trivial.
- Extend it: add a second guard who receives the LKP via a shared blackboard when the first guard spots the player. Verify that the second guard navigates to the right position even when it never had line of sight itself.
- Build a five-node cover query for your guard. Generate candidates from pre-placed cover volumes. Filter for navmesh reachability and threat-side occlusion. Score by distance. Watch the guard move to cover in combat. Add a flanker role that scores *for* exposure in the threat direction and watches the second guard take an aggressive position.
- Sketch an influence map — even a hand-drawn grid on paper — showing what the threat influence would look like during a combat scenario with two player positions and three guards. Trace how the map would change as the player moves. This mental model is more valuable than any code you could write in an hour.

**Reading:**

- *Game AI Pro* (volumes 1–3, freely accessible online) contains dedicated chapters on perception systems, shared blackboards, and influence maps written by practitioners who shipped these systems in AAA titles. The chapters by Eric Maruyama (situational awareness), Kevin Dill (blackboard architecture), and Paul Tozour (influence maps) are especially relevant at this rung.
- Study Unreal Engine's behavior tree + blackboard + EQS stack in the documentation and in the ShooterGame sample project. You do not need to use Unreal — understanding how its designers decomposed the problem reveals the reasoning behind those decomposition choices.
- Look at F.E.A.R.'s postmortem papers. The game's AI director, squad behavior, and perception system were documented thoroughly by Jeff Orkin and remain a landmark reference for exactly the ideas in this lesson.

**Bridging to L10 — Designing AI for Fun:**

You now understand how to make AI agents that are genuinely knowledgeable, appropriately uncertain, and tactically coordinated. You can make opponents that are formidable and believable on a technical level. But there is a trap at the top of the technical ladder: the AI you can build and the AI that is actually *fun to fight* are not the same thing.

A guard with perfect perception filtering, realistic confidence decay, flawless cover selection, and textbook squad flanking maneuvers might be technically correct — and completely miserable to play against. She might be too accurate, too coordinated, too relentless. Or she might be impressive in isolation but invisible in the fog of play, where the player never gets to appreciate the flanking maneuver because she never saw it coming.

L10 is about the design layer that sits on top of everything you have built: how do you tune, constrain, handicap, telegraph, and choreograph AI behavior so that it serves the experience rather than optimizing against it? The answer involves deliberate mistakes, readable tells, graduated difficulty, and the principle that the player's feeling of skill always outweighs the AI's measurable competence. Everything from this lesson — the perception cone you can narrow, the confidence you can slow, the cover-scoring weights you can adjust, the squad phases you can throttle — becomes a dial to turn in service of that goal.
