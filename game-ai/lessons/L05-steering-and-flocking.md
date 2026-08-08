# L05 — Movement That Feels Alive: Steering and Flocking

> **The secret to believable crowds**: every agent only sees what's nearby, yet the whole group behaves as if it has a plan.

**Tier:** Intermediate  ·  **Lesson handle:** Combine path-following with separation and obstacle-avoidance to move a crowd down a corridor without clumping or jittering, and explain how you blend versus prioritize the competing steering forces.

---

## Intuition

Imagine you're late for a concert and you're weaving through a dense crowd in a narrow hallway. You don't have a map of everyone's position. You don't coordinate with strangers. You glance a few feet ahead, adjust a little left when someone drifts into your path, speed up when you have a gap, slow down when the crowd thickens. Somehow, everyone manages to flow in roughly the right direction without a traffic controller.

That's steering behavior in a nutshell. Each agent runs a small stack of local rules — "move toward my target," "don't run into that person," "don't get too far from the group" — and the emergent result looks coordinated, organic, even intelligent. No central planner. No global knowledge. Just a handful of forces competing quietly inside each agent's update loop.

Craig Reynolds codified this intuition in a famous 1987 paper on "boids" (bird-oid objects) and a follow-up 1999 paper on steering behaviors. His core insight was that you can decompose desired movement into composable atomic behaviors, each producing a steering force or velocity adjustment, and then combine those forces to get rich emergent motion. Three decades later, his taxonomy is still the foundation of agent locomotion in almost every game engine.

The analogy that makes blending vs. prioritization click: think of the steering forces as voices in a committee. **Blending** lets everyone speak at once and takes the average — calm, smooth, but sometimes nobody wins and the agent freezes in the middle. **Prioritization** is a chain of command — the general shouts first, if they say something definitive the others stay quiet, otherwise the next officer speaks. More decisive, less jittery, but you have to rank the voices wisely.

---

## What's Actually Happening

### Kinematic vs. Dynamic Movement

Before the behaviors themselves, you need to know what you're actually computing.

**Kinematic movement** sets the agent's velocity (and orientation) directly, every frame. The agent teleports to wherever the math says it should be. This is simple and works fine for many games — think classic top-down arcade games or early RTS units. There's no concept of mass or momentum; the agent changes direction instantly.

**Dynamic movement** computes a *steering force* (or acceleration) instead. That force is applied to the agent's velocity each frame, which in turn moves the position. This is basic Newtonian physics: `force = mass × acceleration`, `velocity += acceleration × dt`, `position += velocity × dt`. The result feels much more physical — agents ease into turns, overshoot a little, have to brake to stop. Almost all modern game agents use dynamic movement because the emergent feel is far more convincing.

Reynolds formalized this with two key ideas:
- **Desired velocity**: what direction and speed the agent *wants* to move right now, based on a behavior.
- **Steering force**: `desired_velocity − current_velocity`. This is the nudge that, when applied as an acceleration, will move the agent toward the desired velocity over time.

This subtraction is the heart of the system. If you want to seek a target, you compute `normalize(target − position) × max_speed` as your desired velocity, subtract your current velocity, and apply the result as a force. The agent doesn't snap to the target direction; it curves toward it, and the curve radius is controlled naturally by max force and mass.

One important constraint: you clamp the steering force's magnitude to `max_force` (so agents don't accelerate infinitely) and the velocity's magnitude to `max_speed` (so agents don't move faster than physically intended).

### The Core Steering Behaviors

**Seek** is the simplest behavior. The desired velocity points directly from the agent to the target at maximum speed. Steering = `desired − current`. The agent will fly past the target and oscillate.

**Flee** is just seek with the direction negated. Move directly away from the threat at full speed.

**Arrive** fixes seek's oscillation problem. It defines a *slowing radius* around the target. Outside that radius, the agent moves at full speed toward the target. Inside it, the desired speed is scaled down linearly to zero as the agent closes in — `desired_speed = max_speed × (distance / slowing_radius)`. The agent glides to a smooth stop. This one behavior does what would otherwise require careful PID tuning.

```gdscript
func arrive(agent_pos: Vector2, target_pos: Vector2, velocity: Vector2) -> Vector2:
    var to_target = target_pos - agent_pos
    var dist = to_target.length()
    var desired_speed = min(max_speed * (dist / slowing_radius), max_speed)
    var desired = to_target.normalized() * desired_speed
    return (desired - velocity).limit_length(max_force)
```

**Pursue** is seek applied to a *predicted future position* of a moving target, not its current position. The prediction is simple: `predicted = target.position + target.velocity × look_ahead_time`, where `look_ahead_time` is often just `distance / max_speed`. Pursuing agents cut corners, which looks much smarter than always running at where the target currently is.

**Evade** is pursue with the direction negated. Flee from where the pursuer *will be*, not where they are now.

**Wander** produces smooth, organic meandering. Rather than picking a random direction each frame (which creates jitter), Reynolds' technique projects a circle ahead of the agent and moves a point around the circumference of that circle by a small random amount each frame. The agent seeks that point. The result is gradual, believable direction changes with no sudden lurching.

### Path Following

Path following is where steering connects directly to what you built in L04. Your navmesh or waypoint graph gives you a sequence of positions to move through. The path-following behavior picks a point along the path *ahead* of the agent (not just the next waypoint) and seeks it. A common method:

1. Find the closest point on the path to the current agent position.
2. Advance along the path from that closest point by a look-ahead distance.
3. Seek the look-ahead point.

This "carrot on a stick" approach keeps the agent tracking the path smoothly even when they drift slightly off it. If you just seek the next waypoint and switch when close, you get the classic overshoot-and-swing-back artifacts that make paths look robotic.

The look-ahead distance is a tunable parameter. Too short and the agent wobbles frantically, reacting to every tiny curve. Too long and the agent cuts corners badly or ignores short-duration obstacles. A value around one to two agent-body-lengths usually reads naturally.

### Obstacle Avoidance

Obstacle avoidance is local — it handles things in the immediate vicinity that the global pathfinding didn't account for, like dynamic objects, other agents, or small props.

The standard Reynolds technique casts a narrow "detection box" (or cylinder in 3D) ahead of the agent. The box length scales with speed — moving faster means you need more warning time. Every obstacle whose bounds intersect this box is a candidate. You pick the *closest* intersecting obstacle and compute a lateral force that steers around it.

The force direction: imagine the obstacle center projected onto the detection box's local axes. If it's to the left, push right; if to the right, push left. The magnitude is inversely proportional to distance — the closer the obstacle, the stronger the shove. A small braking force is also typically applied (scale back the forward component of velocity) to give the agent time to turn.

For convex obstacles, this works well. For concave shapes (an L-shaped wall, for instance), you need to lean on your navmesh from L04 — global pathfinding routes around concavities, local avoidance handles the last-meter stuff.

### Boids: Separation, Alignment, Cohesion

Reynolds' boids paper introduced three group behaviors that together produce flocking:

**Separation** prevents crowding. Each agent looks at every neighbor within a small radius. For each neighbor, it computes a vector pointing away from that neighbor, weighted inversely by distance (closer neighbors push harder). The sum of all those vectors is the separation force. Without separation, agents pile up into a single pixel.

**Alignment** makes agents face the same direction as their neighbors. Each agent averages the velocity vectors of nearby neighbors, computes the steering force toward that average direction. This is what creates the synchronized swooping of a bird flock — agents continuously match each other's heading.

**Cohesion** keeps the group together. Each agent seeks the centroid (average position) of nearby neighbors. Without cohesion, groups fracture and drift apart. With too much cohesion, the group collapses into a clump (separation fights back against this).

The magic is in the interaction of all three. Separation keeps agents apart, alignment makes them coordinate direction, cohesion keeps them grouped. Tune the weights and neighbor radii carefully and you get stunningly organic emergent behavior from twelve lines of math.

The *neighborhood* is the key parameter set. Reynolds' original boids actually used a more biologically-plausible view cone (neighbors only count if they're within a field-of-view angle), which reduces the jarring instant reaction when a neighbor suddenly comes into range. In games, a simpler radius-only check is common for performance.

### Local vs. Global Navigation

This is a key architectural distinction that trips up many developers.

**Global navigation** (your navmesh, your A* pathfinder) answers: "What is the high-level route from here to there, considering walls, terrain, and permanent obstacles?" It runs infrequently — maybe once per second per agent, or only when the destination changes. It produces a path of waypoints or a corridor to follow.

**Local navigation** (steering behaviors) answers: "Right now, this frame, given what I can see immediately around me, how should I adjust my motion?" It runs every frame. It handles dynamic obstacles — other moving agents, temporarily blocked passages, a door that just opened.

These two layers should not fight each other. The global layer says "go approximately this way," and the local layer says "but right now, veer left to avoid this person." If local avoidance overrides the global path so completely that the agent never makes progress, you have a stuck agent problem — often diagnosed by drawing both the intended path and the actual velocity vector.

A classic failure: global path routes through a narrow doorway, but local separation forces push the agent sideways so hard they can never align with the doorway. The fix is often to temporarily increase the priority of path-following near chokepoints, or to thin the crowd by staggering entry.

### Force Blending vs. Force Prioritization

This is the central engineering decision in any steering system, and it's worth spending real time on.

**Weighted linear blending** computes all active steering forces simultaneously and sums them with weights:

```
total_force = w_path * path_force
            + w_separation * separation_force
            + w_avoidance * avoidance_force
            + w_cohesion * cohesion_force
```

Pros: smooth, continuous, easy to tune by adjusting weights. The motion feels organic because all influences are always pulling. Cons: the forces can cancel each other out. Classic example — an agent equally attracted to a goal on the right and repelled by an obstacle on the left may produce a zero net force and freeze. Another failure mode is the "two-goal problem": an agent caught equidistant between two food sources in a pure blend can starve by staying perfectly between them (Buridan's ass). In practice these exact cancellations are rare but the directional smearing is common.

**Priority-based (truncated) steering** runs behaviors in ranked order and stops accumulating force once the budget is full:

```
remaining = max_force
for behavior in behaviors_sorted_by_priority:
    force = behavior.compute()
    if magnitude(force) > remaining:
        total += normalize(force) * remaining
        break
    total += force
    remaining -= magnitude(force)
```

Pros: high-priority behaviors (don't walk into walls) always win; avoidance never gets diluted by a gentle cohesion pull. Cons: abrupt transitions when the dominant behavior suddenly kicks in or drops out, which can cause jitter if the priority threshold is too close to noise.

**Context maps** (sometimes called context steering, popularized by Andrew Fray's GDC talks) are a newer approach. Instead of force vectors, each behavior votes on a set of discrete directions by depositing "interest" or "danger" scores into an array of slots around a circle (say, 16 or 32 directions). The system picks the highest-interest direction that's also low-danger. This makes avoidance extremely legible — you can visualize the interest and danger rings — and sidesteps most cancellation problems because you're picking one direction rather than averaging forces. The tradeoff is slightly more bookkeeping and a granularity limit on direction.

In production codebases you often see a hybrid: a priority layer handles hard constraints (obstacle avoidance is always top-priority), a blend layer handles soft preferences (path-following, cohesion), and context maps handle direction selection for the final output.

### Reciprocal Velocity Obstacles (RVO) and ORCA

The behaviors above are all "unilateral" — each agent computes its own avoidance without knowing whether the other agent is also avoiding. This leads to "social force oscillation": agent A dodges right, agent B sees A move right and also dodges right, they end up bouncing back and forth.

Reciprocal Velocity Obstacles (RVO), and its improved form ORCA (Optimal Reciprocal Collision Avoidance), solve this elegantly. The insight: if both agents each take *half* the responsibility for avoidance, neither needs to overcorrect, and they converge on a collision-free pair of velocities without oscillation.

Concretely, each agent computes its set of "forbidden" velocities (those that would cause a collision within a time horizon) from the perspective that *I will adjust halfway and the other agent will adjust halfway*. It then picks the velocity closest to its preferred velocity that falls outside the forbidden region. When both agents run this logic, they naturally separate without the oscillation.

ORCA is widely used in crowd simulations (the RVO2 library is a common reference implementation). Unity's NavMesh system uses a variant for local avoidance. The tradeoff vs. Reynolds-style behaviors: ORCA is more mathematically sound for dense crowds but assumes agents are circular, moves in a flat plane (the full 3D version ORCA-3D is more complex), and can struggle in very tight environments where no valid velocity exists (the "no-solution" case, typically handled by falling back to stop-in-place).

---

## The Workflow (copy this)

This is the step-by-step process for building the lesson handle scenario: a crowd moving down a corridor with path-following, separation, and obstacle avoidance.

**1. Set up your agents with a physics-like velocity model.**
Give each agent: `position`, `velocity`, `max_speed`, `max_force`, `mass`. Even if your engine provides a character controller, maintain these yourself so you control the steering math. Apply `steering_force / mass` as acceleration each frame.

**2. Generate a global path for the corridor.**
Use your navmesh from L04 or a simple waypoint chain down the corridor centerline. This is your agents' intended route. One path can be shared by all agents (offset slightly per-agent to spread them out laterally), or each agent can pathfind individually.

**3. Implement path-following as the base behavior.**
For each agent:
- Find the closest point on the path to the agent's current position.
- Advance that point along the path by `look_ahead = 1.5 * agent_radius`.
- Compute `desired = normalize(look_ahead_point - position) * max_speed`.
- Compute `path_force = desired - velocity`, clamped to `max_force`.

**4. Implement separation.**
For each agent, iterate over all other agents within `separation_radius` (start with `2.5 * agent_radius`). For each neighbor:
- `push = position - neighbor.position`
- Weight by `1.0 / max(magnitude(push), 0.001)` (closer = stronger).
- Sum all pushes into `separation_force`, normalize, scale to `max_force * separation_weight`.

**5. Implement obstacle avoidance.**
For each agent, cast a cylinder (or box) of length `look_ahead_dist = speed * 0.5s` forward. For any static obstacle whose bounds intersect:
- Find the closest intersecting obstacle.
- Compute a lateral force pushing away from the obstacle center.
- Add a small braking component (oppose forward velocity).
- Scale force inversely with distance.

**6. Choose your blending strategy and tune weights.**
Start with weighted blending. A reasonable starting point: path-following weight 1.0, separation weight 1.5, obstacle avoidance weight 2.0. Normalize or clamp the total to `max_force`. Watch for agents freezing (forces cancelling) or jittering (weights too high or mismatched update rates).

If you see freezing, switch path-following to a priority layer above separation. Run avoidance first (budget permitting), then path-following, then separation, then cohesion.

**7. Tune the neighborhood radii.**
Separation radius too small: agents clip through each other. Too large: agents form a loose gas cloud and won't fit through the corridor. A good starting ratio is `separation_radius ≈ 1.2 × agent_radius` for tight corridor crowds.

**8. Debug visually.**
Draw: the path and look-ahead point (a dot on the path), each agent's velocity vector, the separation force vector, the avoidance force vector, and the combined force. This visual decomposition is invaluable. Jittering almost always becomes obvious when you can see the forces oscillating.

**9. Handle the corridor chokepoint.**
If agents cluster at narrow sections, stagger their path starts by a frame or two, or temporarily increase the path-following priority near the bottleneck. ORCA-style avoidance handles corridor crowds far better than Reynolds' bilateral avoidance — consider swapping in an ORCA solver if density is high.

**10. Profile and simplify.**
Separation is O(n²) in the naive case. For small crowds (< 50 agents) this is fine. For large crowds, partition agents into a grid or use a spatial hash so each agent only checks neighbors in nearby cells, reducing to O(n × k) where k is the average neighborhood size.

---

## Produce the Artifact

The lesson handle asks you to demonstrate and explain a working corridor crowd. Here is how to deliver it:

**Step 1: Set the scene.**
Describe (or sketch, or code) a corridor that is 3–4 agent-diameters wide and 20–30 agent-diameters long. Spawn 10–20 agents at one end, all heading toward the far end. This is enough to produce interesting crowding without being a full crowd sim.

**Step 2: Run it with path-following only.**
Agents will converge on the path centerline and overlap badly. They reach the far end, but they pile up into a single point. This is what separation fixes.

**Step 3: Add separation.**
Agents spread laterally, but if the weights aren't balanced they may overshoot the corridor walls and jitter. Tune `separation_weight` until agents maintain personal space without oscillating. The corridor should look like a reasonable queue, not a mosh pit.

**Step 4: Add obstacle avoidance (static pillars or walls inside the corridor).**
Place one or two props in the corridor. With path-following and separation alone, agents may get stuck behind a prop. Obstacle avoidance should steer them around it. The blended behavior should let agents re-join the path after clearing the obstacle without being launched sideways.

**Step 5: Explain your blending choice.**
For the explanation portion of the handle, be ready to say something like:

> "I use **weighted blending** with obstacle avoidance at weight 2.0, path-following at 1.0, and separation at 1.5, normalized to max_force each frame. I chose blending over prioritization because in this scenario all three behaviors operate in the same spatial region constantly — agents are always on the path, always near neighbors, and always near walls — so I need all three to contribute continuously. Prioritization would suppress separation whenever avoidance fires, and the agents would bunch up behind obstacles. The tradeoff is that at exactly equal crowd densities on both sides of an obstacle, a small number of agents briefly zero out and pause; I handle that edge case by adding a tiny random jitter to the separation radius each frame."

That explanation is the actual demonstration that you understand the material. A working simulation without the explanation only shows you can implement; the explanation shows you understand when and why.

---

## Pitfalls

**1. Using kinematic movement and wondering why the motion feels robotic.**
Kinematic agents snap to new directions every frame. There's no inertia, no curving, no ramp-up.
*Fix:* Add a velocity field and accumulate steering forces as acceleration. Even a single line — `velocity += force * dt`, `position += velocity * dt` — transforms the feel entirely.

**2. Seek oscillation — the agent bounces past the target forever.**
Seeking a stationary target with full-speed desired velocity, the agent overshoots and must seek back, overshoots again.
*Fix:* Use arrive instead of seek for any goal the agent should stop at. Define a slowing radius and scale desired speed down linearly inside it.

**3. Separation radius too large, agents repel across the whole corridor.**
A separation radius of 5× agent size means every agent interacts with every other agent at all times. In a corridor, this creates a shockwave of forces that ripples back and forth.
*Fix:* Keep separation radius small — 1.1–1.5× agent radius for dense crowds. The goal is "don't overlap," not "maintain personal space."

**4. Forces cancelling and producing frozen agents.**
Two equal-magnitude forces in opposite directions sum to zero. An agent between a wall obstacle on the left and the preferred path on the right with equal weights goes nowhere.
*Fix:* Switch to prioritized steering, or use context maps, so avoidance always wins. Alternatively, add a small forward-biased "wander" or path-following minimum velocity so the agent always has some motion.

**5. Naive O(n²) neighbor search killing performance at crowd scale.**
Checking every agent against every other agent is fine for 20 agents but unusable at 200.
*Fix:* Partition the world into a uniform grid with cell size equal to the separation radius. Each agent checks only its cell and the 8 (or 26 in 3D) neighboring cells. This is simple to implement and reduces complexity dramatically.

**6. Path-following using hard waypoint switching.**
"Go to waypoint 0, when close enough switch to waypoint 1" produces visible corner-cutting and sharp direction snaps at each waypoint.
*Fix:* Use the look-ahead point on the path rather than waypoints directly. Alternatively, smooth the waypoint path with Catmull-Rom splines before following it.

**7. Obstacle avoidance firing on other agents.**
Treating agents as static obstacles for the avoidance behavior and running it simultaneously means two agents dodge each other simultaneously in the same direction — they mirror each other and the collision still happens.
*Fix:* Handle agent-agent avoidance with separation (a different force entirely) or with ORCA. Reserve obstacle avoidance for static and slow-moving environmental geometry.

**8. Debugging purely through final behavior.**
It's very hard to diagnose whether separation or avoidance is causing jitter from watching the agents move.
*Fix:* Always build debug visualization first. Draw each force vector as a colored arrow from the agent's center. You will diagnose in seconds what might otherwise take an hour.

**9. Assuming ORCA solves everything.**
ORCA is mathematically elegant but has real failure modes: no-solution cases in very tight spaces, the circular-agent assumption breaks for elongated characters, and it can produce unnatural-looking sidesteps that feel wrong for humanoid agents.
*Fix:* Use ORCA for crowd density and collision correctness, then layer animation state machines on top to smooth out the body movement so the physics doesn't show.

**10. Tuning weights globally and being confused by context-dependent failure.**
A separation weight that works in an open plaza produces freezing in a narrow corridor because the balance of forces is completely different.
*Fix:* Tune behaviors in the specific environments they'll run in. Consider environment-aware weight profiles — heavier path-following priority in narrow spaces, heavier cohesion in open areas.

---

## Terms Used

- **Steering behavior**: An atomic rule that computes a desired velocity or force nudging an agent toward some local goal (seek a target, avoid an obstacle, match neighbors' heading).
- **Kinematic movement**: Movement model that sets position and velocity directly each frame, with no inertia or mass. Direction changes are instantaneous.
- **Dynamic movement**: Movement model based on force and acceleration. Forces accumulate into velocity, which accumulates into position. Produces inertia and smooth curves.
- **Desired velocity**: The velocity the agent *wants* to have right now, as computed by a steering behavior.
- **Steering force**: `desired_velocity − current_velocity`. Applied as an acceleration, this nudges the agent toward its desired velocity.
- **Max force**: A cap on the magnitude of the steering force, preventing infinite acceleration.
- **Max speed**: A cap on the magnitude of the velocity vector.
- **Seek**: Steer directly toward a target position at maximum speed.
- **Flee**: Steer directly away from a target position at maximum speed.
- **Arrive**: Like seek, but scale down desired speed linearly inside a slowing radius so the agent stops smoothly at the target.
- **Pursue**: Seek the predicted future position of a moving target.
- **Evade**: Flee from the predicted future position of a moving pursuer.
- **Wander**: Produce smooth organic meandering by moving a seek-target around a circle projected ahead of the agent.
- **Path following**: Steer toward a look-ahead point on a predefined path rather than to the nearest waypoint directly.
- **Look-ahead point**: The point a fixed distance ahead of the agent along the path; the agent seeks this point to stay on the path smoothly.
- **Slowing radius**: In arrive, the distance from the target at which the agent begins to decelerate.
- **Detection box**: A projected volume ahead of the agent used to detect imminent obstacle intersections for avoidance.
- **Obstacle avoidance**: A steering behavior that applies lateral and braking forces to steer around nearby static or slow-moving obstacles.
- **Boids**: Reynolds' model of flocking based on three local rules: separation, alignment, cohesion.
- **Separation**: A flocking behavior that pushes agents away from neighbors within a small radius, preventing overlap and crowding.
- **Alignment**: A flocking behavior that steers agents toward the average heading of nearby neighbors.
- **Cohesion**: A flocking behavior that steers agents toward the average position of nearby neighbors, keeping the group together.
- **Neighborhood / neighbor radius**: The radius within which other agents are considered "neighbors" for flocking behavior calculations.
- **Local navigation**: Frame-by-frame steering adjustments based on immediate surroundings; handles dynamic obstacles and agent-agent avoidance.
- **Global navigation**: High-level route planning (navmesh, A*, waypoint graph) that runs infrequently and handles the full scene topology.
- **Weighted linear blending**: Force combination method where all behaviors compute forces simultaneously and a weighted sum is used. Smooth but subject to cancellation.
- **Priority-based (truncated) steering**: Force combination method where behaviors run in ranked order and lower-priority behaviors only contribute if the force budget isn't exhausted.
- **Context map / context steering**: Direction-voting approach where behaviors deposit interest and danger scores into a directional array; the system picks the best non-dangerous direction.
- **RVO (Reciprocal Velocity Obstacles)**: A collision-avoidance algorithm where each agent takes half the responsibility for avoidance, eliminating the oscillation of unilateral approaches.
- **ORCA (Optimal Reciprocal Collision Avoidance)**: A refined version of RVO that frames the problem as finding the minimum velocity adjustment outside a set of forbidden velocity half-planes.
- **Time horizon**: In RVO/ORCA, how many seconds ahead to consider potential collisions. Shorter = more reactive; longer = smoother but more conservative.
- **Spatial hash / grid partition**: A data structure that maps positions to cells so neighbor lookups are O(1) per agent rather than O(n).
- **Force budget**: In prioritized steering, the remaining force magnitude available to lower-priority behaviors after higher-priority behaviors have consumed their share.

---

## Going Deeper

**Practice before moving on:**

- Implement all five core behaviors (seek, flee, arrive, pursue, evade) from scratch in your engine of choice. Don't use the engine's built-in agent/navmesh tools yet — write the force math yourself.
- Build the corridor crowd scenario from the lesson handle. Get it working with blending, then rewrite the combiner to use prioritization, and compare the visual results side by side.
- Extend the boids simulation to 200+ agents in an open space. Measure the frame time before and after adding a spatial grid. The difference will calibrate your intuition for when O(n²) becomes a real problem.
- Read Reynolds' original 1987 boids paper (it's short and beautifully written) and his 1999 GDC paper "Steering Behaviors for Autonomous Characters." Both are freely available. The 1999 paper contains detailed pseudocode for every behavior discussed here.
- If you can access it, look at the RVO2 library on GitHub. Even just reading the header files will show you what inputs ORCA expects and what it produces.
- Experiment with context steering (Andrew Fray's "Context Steering" GDC talk is the canonical resource). Build a simple 16-slot interest/danger ring and replace your blended force with a ring-based direction picker. Notice how much more debuggable it is.

**Where this leads:**

Steering behaviors are autonomous but directionless — an agent with seek, separate, and avoid will navigate the immediate moment but has no sense of what to do *next*, or under what conditions to switch from "walk toward the door" to "take cover." That decision layer is what Behavior Trees provide. In L06, you will build the reasoning scaffolding that tells the steering system what goal to pursue and when to change goals — think of steering as the motor cortex and behavior trees as the prefrontal cortex sitting above it. You now know how an agent moves; next you will learn how it *decides*.
