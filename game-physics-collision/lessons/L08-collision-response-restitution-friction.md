# L08 — Resolving Contacts: Impulses, Bounce, Friction, and Stable Stacking

> **Every collision is a negotiation**: two objects arrive carrying momentum, and a tiny burst of force — delivered in a single instant — must send them away in a way that matches how the real world looks and feels.

**Tier:** Advanced  ·  **Lesson handle:** Resolve a stack of boxes/circles with an impulse solver so they bounce with a tunable restitution, slide and stick under friction, sink no further than a small slop, and come to rest without jitter.

---

## Intuition

Think about dropping a rubber ball onto a hardwood floor. The ball hits, squashes, stores elastic energy in that squash, then releases it. What comes out depends on how much energy was stored versus how much was lost to heat: a superball returns nearly all of it (high restitution), a lump of clay returns almost none (low restitution).

Now imagine dropping a wooden crate onto that same floor. It thuds and stays. It doesn't bounce, but there's also no friction puzzle yet — it just stopped. Now tilt the floor until the crate begins to slide. Below some critical angle it stays put (static friction is enough), above that angle it starts moving (kinetic friction can't keep up). Once sliding, the friction force is roughly constant, proportional to how hard the crate presses down.

These two phenomena — normal bounce and tangential friction — are separate physical processes happening simultaneously during a contact. The impulse-based solver we're building in this lesson handles both. It applies two instantaneous velocity changes per contact, per frame: one along the contact normal (bounce) and one along the contact tangent (friction), computed in exactly the right ratio so the physics looks right without requiring sub-millisecond timesteps.

The third thing we need is positional correction. No matter how good our velocity solver is, numerical integration drift means objects slowly sink into each other. We'll add a small push-apart step — Baumgarte stabilization — that bleeds the penetration out over a few frames without making the correction so violent it looks like a teleport.

Put all three together and you can stack a tower of boxes, drop a bouncy ball into it, and watch the tower collapse convincingly.

---

## What's Actually Happening

### The Contact Manifold

At the end of L07 (SAT collision detection) you already have:

- A **contact normal** `n` — the direction object B should push object A away. Unit vector pointing from B toward A by convention (so the resolution pushes A in the +n direction).
- A **penetration depth** `d` — how far the shapes overlap along `n`.
- One or more **contact points** — the location(s) on the boundary where the shapes touch.

That bundle is the **contact manifold**. Everything that follows is just arithmetic on those three pieces.

### Relative Velocity at the Contact

Before doing anything, we need to know how fast the two objects are approaching each other specifically at the contact point. Each body may also be rotating, so a point on the rim of a spinning wheel has velocity that the center-of-mass velocity alone doesn't capture.

For body A and body B, the velocity of the contact point on each body is:

```
v_A_contact = v_A + cross(omega_A, r_A)
v_B_contact = v_B + cross(omega_B, r_B)
```

where `r_A` is the vector from A's center of mass to the contact point, `omega_A` is A's angular velocity (a scalar in 2D, a 3-vector in 3D), and `cross` is the cross product (in 2D, `cross(omega, r) = omega * perp(r)` where perp rotates r 90 degrees).

The **relative velocity** at contact is:

```
v_rel = v_A_contact - v_B_contact
```

And the **closing speed** — how fast they approach along the normal — is:

```
v_n = dot(v_rel, n)
```

If `v_n` is negative, the bodies are moving toward each other (approaching). If it's positive or zero, they're already separating — no impulse needed.

### The Normal Impulse and Restitution

When two objects collide, momentum is conserved. The impulse `J` (a force integrated over a tiny time, units of kg·m/s) is applied in the direction of the contact normal: `+J*n` to A and `-J*n` to B.

The **coefficient of restitution** `e` captures how bouncy the contact is. It's defined by:

```
v_n_after = -e * v_n_before
```

A perfectly elastic collision has `e = 1` (full bounce, no energy lost). A perfectly inelastic collision has `e = 0` (the components of velocity along the normal equalize — objects don't bounce). Real materials live somewhere in between: hard steel on hard steel is around 0.7, a rubber ball on wood around 0.6, a sandbag on concrete near 0.

To derive the impulse magnitude, apply Newton's second law in impulse form. After applying impulse `J*n` to A:

```
v_A' = v_A + (J / m_A) * n
omega_A' = omega_A + (r_A × J*n) / I_A
```

(and the negatives of those to B). Substitute into the restitution condition and solve for J:

```
J = -(1 + e) * v_n
    ─────────────────────────────────────────────────────
    (1/m_A + 1/m_B) + dot(n, cross(cross(r_A, n)/I_A, r_A))
                    + dot(n, cross(cross(r_B, n)/I_B, r_B))
```

The denominator is the **effective inverse mass** at the contact. In the denominator's last two terms, the rotational inertia `I` resists angular acceleration. A body with a large moment of inertia (heavy flywheel) barely spins from an off-center hit; a body with a tiny moment of inertia (thin rod struck at the tip) spins readily. This is why a bat striking a ball at different points feels different — same impact force, different angular response.

In 2D the rotational inertia terms simplify nicely. Defining `rn_A = cross(r_A, n)` (the scalar cross product in 2D):

```
effective_inv_mass = inv_m_A + inv_m_B + (rn_A * rn_A) / I_A + (rn_B * rn_B) / I_B
J = -(1 + e) * v_n / effective_inv_mass
```

For a **static body** (ground, wall), set `inv_m = 0` and `1/I = 0`. It never accelerates from the impulse. For a **kinematic body** (moving platform), you can give it a velocity that contributes to `v_rel` but still zero inv_m.

Apply the impulse:

```
v_A += (J / m_A) * n
omega_A += (r_A × (J * n)) / I_A
v_B -= (J / m_B) * n
omega_B -= (r_B × (J * n)) / I_B
```

Clamp J ≥ 0. If the computed J is negative it would pull the objects together — that's wrong, so clamp it. This corresponds to the physical fact that contact forces are compressive (push only, not pull).

### Friction: The Tangential Impulse

After computing the normal impulse, compute a tangential impulse for friction. The tangent direction `t` is the component of the relative velocity perpendicular to the normal:

```
v_t_vec = v_rel - dot(v_rel, n) * n
t = normalize(v_t_vec)      // direction of sliding
v_t = dot(v_rel, t)         // signed sliding speed
```

If `v_t` is essentially zero there's no sliding — skip friction. Otherwise, compute the friction impulse magnitude assuming kinetic friction (Coulomb's law):

```
J_friction_max = -v_t / effective_inv_mass_tangential
```

The `effective_inv_mass_tangential` is computed the same way as the normal one but using `t` instead of `n`.

Now apply Coulomb's law. The kinetic friction force magnitude is `mu_k * |J_normal|`. Clamp:

```
J_t = clamp(J_friction_max, -mu_k * J, mu_k * J)
```

This clamp is doing two things. The `mu_k * J` limit says that friction can't push a slowly sliding object faster than stopping it — it can at most bring the sliding speed to zero. The symmetric clamp handles both sliding directions.

For **static friction**, if the object is nearly stopped (|v_t| below a threshold), try applying a friction impulse that exactly kills the tangential velocity:

```
J_t_static = -v_t / effective_inv_mass_tangential
```

If `|J_t_static| <= mu_s * J`, you're within the static friction cone — apply it fully (the object sticks). Otherwise, fall back to kinetic friction. In practice many engines use `mu_s ≈ mu_k` for simplicity; the distinction mainly matters for careful stacking simulations.

Apply the tangential impulse the same way as the normal one, in the `t` direction.

### Moments of Inertia: A Brief Aside

You don't need to derive I from scratch every frame. For common shapes:

- **Solid circle/disk** of mass m, radius r: `I = 0.5 * m * r * r`
- **Solid rectangle** of mass m, half-widths a, b: `I = m * (a*a + b*b) / 3`
- **Hollow circle** (ring): `I = m * r * r`
- **Point mass**: `I = 0` (never spin from contact — but also skip rotational terms to avoid divide by zero)

If you don't want rotation at all (top-down game with sliding boxes), set inv_I = 0. The angular response terms vanish and you have a pure translational solver.

### Positional Correction: Baumgarte Stabilization

Even a perfect velocity solver can't fix penetration that's already there. And because integration is approximate, a little penetration accumulates every frame even in stacking scenarios. Without correction, objects slowly sink through floors over time.

The naive fix — project objects apart along the normal by the full penetration depth every frame — causes jitter because the velocity you just set re-creates some penetration each step, and the correction overcorrects.

**Baumgarte stabilization** bleeds the correction out gradually:

```
correction_magnitude = max(penetration - slop, 0) * baumgarte_factor / (inv_m_A + inv_m_B)
correction = correction_magnitude * n
position_A += inv_m_A * correction
position_B -= inv_m_B * correction
```

Two tuning knobs:

- **Slop** (typically 0.005–0.02 units): a small allowed penetration that you don't correct. Without slop, the correction fires every frame even for perfectly resting contacts, producing a constant jitter.
- **Baumgarte factor** (typically 0.1–0.3): fraction of the error you correct each frame. 0.2 means you remove 20% of the remaining penetration per frame, converging exponentially.

Alternative: **pseudo-velocity / split impulse** correction — instead of moving positions directly, inject a correction velocity that only affects positions this frame and doesn't pollute the main velocity. This avoids the energy injection that Baumgarte can cause (where aggressive correction adds kinetic energy). Box2D uses split impulses for its positional correction and Baumgarte-style correction as a fallback. For a simple solver, Baumgarte is fine to start.

### Resting Contact and Jitter

A box sitting on a floor is in permanent contact. Every frame the floor "detects" a collision and applies an impulse to stop the box from sinking. If done naively:

- Frame 1: box has tiny downward velocity from gravity. Normal impulse applied, velocity reversed slightly upward. Box rises.
- Frame 2: box falls back, penetrates slightly. Correction pushes it up.
- Repeat: the box bounces microscopically forever.

The fixes:

1. **Restitution threshold**: if `|v_n|` is below a small threshold (say 1.0 m/s), treat `e = 0` for this contact. No bounce for slow-moving contacts. This turns resting collision into an inelastic one so the box doesn't get kicked upward.
2. **Slop**: don't correct tiny penetrations. Gravity will keep the box pressed down; you don't need to push it up.
3. **Velocity bias for penetration**: instead of correcting position directly in the velocity pass, add a small target closing velocity (`bias_velocity = baumgarte_factor * penetration / dt`) to the impulse calculation. The solver naturally drives the contact toward that bias velocity.

### Why One Pass Isn't Enough: Sequential Impulse Solvers

A single contact between two free-floating bodies can be resolved in one pass. But a chain of contacts — a stack of four boxes, for example — is coupled. Resolving the bottom contact perturbs the velocities involved in the second contact, which changes what the third contact needs, and so on. If you process each contact once in a fixed order, you'll get inconsistency: the top of the stack might pass through the box beneath it because the bottom impulse wasn't yet propagated up.

**Sequential impulse (SI) solving** addresses this by iterating the impulse pass multiple times (typically 5–20 iterations per frame). Each pass re-reads the current velocities (including any changes from other contacts) and computes a correction. After enough iterations the system converges: all contacts are satisfied simultaneously to within numerical tolerance.

The number of iterations is a quality/performance knob. Fewer iterations = cheaper but stiffer stacks might wobble. More iterations = more stable but costs CPU. Most 2D game physics engines use 8–10 iterations. Bullet Physics and similar 3D engines use 10 iterations by default.

### Warm Starting

Cold-starting the solver from zero every frame wastes the iterations solving the same contacts that were solved last frame. **Warm starting** caches the accumulated impulse from the previous frame for each contact and applies it immediately at the start of this frame's solver pass. The iterations then only need to compute the small delta.

This is why contact caches (contact IDs, persistent manifolds) matter. The engine matches "this contact is the same box-and-floor pair as last frame" and retrieves the cached impulse. For a stack of eight boxes, warm starting can reduce the needed iterations from 20 down to 3–4 for resting contacts with no significant perturbation.

Implementation sketch:

```
struct ContactConstraint {
    Vec2 normal;
    float penetration;
    Vec2 r_a, r_b;          // contact arms
    float effective_mass_n; // precomputed
    float effective_mass_t;
    float acc_impulse_n;    // warm-start cache (carry from last frame)
    float acc_impulse_t;
    // ...
};
```

At the start of each solve, apply `acc_impulse_n * n` and `acc_impulse_t * t` immediately. Then the iterative pass accumulates deltas. At the end, store the updated accumulated impulses for next frame.

One subtlety: accumulated impulses must be **clamped** even during warm start — `acc_impulse_n >= 0`, and `|acc_impulse_t| <= mu * acc_impulse_n`. The clamped delta approach ("apply delta, then clamp total, compute actual delta applied") keeps the accumulated value within bounds each iteration.

---

## The Workflow (copy this)

Use this checklist each time you implement or debug a contact resolution step:

1. **Gather the manifold** from your SAT/GJK detector: normal `n`, penetration depth `d`, contact point(s). Confirm `n` points from B toward A.

2. **Compute contact arms** `r_A = contact_point - center_A`, `r_B = contact_point - center_B`.

3. **Compute relative velocity** at contact: `v_rel = (v_A + cross(omega_A, r_A)) - (v_B + cross(omega_B, r_B))`.

4. **Check closing speed**: `v_n = dot(v_rel, n)`. If `v_n >= 0`, skip — objects already separating.

5. **Precompute effective inverse mass** for the normal direction.

6. **Apply restitution threshold**: if `|v_n| < 1.0` (tune this), use `e = 0`.

7. **Compute and clamp normal impulse** `J`. Apply to both bodies (velocities and angular velocities). `J >= 0`.

8. **Compute relative velocity again** (post-normal-impulse) or reuse pre-impulse velocity for friction (both are defensible; pre-impulse is common).

9. **Compute tangential direction** from `v_rel`. If sliding speed is negligible, skip friction.

10. **Compute tangential impulse**, clamp to Coulomb cone. Apply.

11. **Positional correction** (after all velocity impulses): compute Baumgarte correction. Apply to positions directly. Only correct if `penetration > slop`.

12. **Iterate steps 3–11** (not 11 in most formulations — position correction is done once after all velocity iterations) for `n_iterations` passes.

13. **Warm start next frame**: store accumulated impulses indexed by contact ID.

---

## Produce the Artifact

Your goal: a small simulation — even just a canvas demo or a headless test — where:

- Two or more boxes or circles are stacked vertically.
- A bouncy object (ball, e = 0.7) is dropped onto the stack.
- The ball bounces off the top box, the top box slides off the one below, everything eventually comes to rest.
- You can tune `e`, `mu_k`, `slop`, and `iterations` at runtime.

### Minimal pseudocode skeleton

```pseudocode
// Per-frame update
function update(dt):
    for each body:
        if not static:
            body.velocity += gravity * dt
            body.position += body.velocity * dt
            body.angle += body.omega * dt

    contacts = detect_all_contacts(bodies)  // SAT from L07

    // warm start
    for each contact c:
        apply_cached_impulse(c)

    // velocity iterations
    for iter in 0..N_ITERATIONS:
        for each contact c:
            resolve_normal_impulse(c)
            resolve_friction_impulse(c)

    // positional correction (once, after all velocity iters)
    for each contact c:
        apply_baumgarte(c)
```

```pseudocode
function resolve_normal_impulse(c):
    v_rel = relative_velocity_at_contact(c)
    v_n = dot(v_rel, c.normal)
    if v_n >= 0: return

    e = (|v_n| < RESTITUTION_THRESHOLD) ? 0.0 : c.restitution
    delta_J = -(1 + e) * v_n / c.effective_mass_n

    // clamped accumulation
    old = c.acc_n
    c.acc_n = max(c.acc_n + delta_J, 0.0)
    actual_delta = c.acc_n - old

    impulse = actual_delta * c.normal
    apply_impulse(c.body_a, +impulse, c.r_a)
    apply_impulse(c.body_b, -impulse, c.r_b)
```

```pseudocode
function resolve_friction_impulse(c):
    v_rel = relative_velocity_at_contact(c)
    v_t_vec = v_rel - dot(v_rel, c.normal) * c.normal
    speed_t = length(v_t_vec)
    if speed_t < 1e-6: return

    t = v_t_vec / speed_t
    delta_Jt = -dot(v_rel, t) / c.effective_mass_t

    friction_limit = c.mu * c.acc_n   // Coulomb cone
    old = c.acc_t
    c.acc_t = clamp(c.acc_t + delta_Jt, -friction_limit, friction_limit)
    actual_delta = c.acc_t - old

    impulse = actual_delta * t
    apply_impulse(c.body_a, +impulse, c.r_a)
    apply_impulse(c.body_b, -impulse, c.r_b)
```

```pseudocode
function apply_baumgarte(c):
    correction_mag = max(c.penetration - SLOP, 0.0) * BAUMGARTE / (inv_m_a + inv_m_b)
    correction = correction_mag * c.normal
    c.body_a.position += inv_m_a * correction
    c.body_b.position -= inv_m_b * correction
```

### Self-check list

Run the simulation and verify:

- [ ] Ball drops and bounces — visible bounce height decreases each bounce (energy is lost per `e`).
- [ ] Ball at rest — eventually settles with zero bounce (restitution threshold kicking in).
- [ ] Sloped surface — boxes slide at a realistic angle, not immediately and not never.
- [ ] High `mu` test — object on slope doesn't slide at all below the static limit.
- [ ] Stack stability — four boxes stacked, no perturbation: they sit still over 10 seconds without sinking or exploding.
- [ ] Iteration effect — drop to 1 iteration: the stack should wobble or collapse. At 10 it should be stable.
- [ ] Warm start effect — log the number of non-converged contacts each frame. With warm start, resting contacts should converge in 1–2 iterations.

---

## Pitfalls

**1. Applying the full closing velocity instead of the velocity delta**

Calculating `J = -(1 + e) * v_n / effective_mass` and applying it every iteration is correct only if `v_n` is the current velocity (re-read each iteration). If you cache `v_n` from before the loop and re-apply the full impulse on every iteration, you'll send objects flying.

*Fix:* Read `v_n` fresh from current body velocities each iteration. Use the clamped accumulation pattern — compute the delta against the cached accumulated value so each iteration only applies the remaining correction, not the whole thing again.

**2. Forgetting to clamp the normal impulse to non-negative**

Without clamping, when the bodies separate (v_n > 0) and the iterative pass runs anyway, the computed J can be negative, pulling the bodies back together. Stacks explode randomly.

*Fix:* Always clamp `acc_n >= 0`. Apply only the delta (`c.acc_n - old`) as the actual impulse this iteration.

**3. Coulomb cone radius using the raw J of this iteration instead of accumulated**

Friction limit is `mu * acc_n`. If you use the just-computed delta J instead of the accumulated normal impulse, the friction limit will be too small early in the iteration sequence, causing sliding even on high-friction surfaces.

*Fix:* Use `c.acc_n` (the accumulated total) for the cone limit, not the current iteration's delta.

**4. Applying Baumgarte inside the velocity iteration loop**

If you correct positions inside the iteration loop, you disturb penetration depth mid-solve, causing the loop to chase a moving target and either diverge or produce tunneling.

*Fix:* Positional correction runs once, after all velocity iterations are complete.

**5. Restitution applied to slow resting contacts**

Even with perfect slop, a box sitting on the floor has a tiny downward velocity from gravity each frame. If `e > 0`, the solver applies a tiny upward impulse every frame — enough for micro-jitter.

*Fix:* Restitution threshold: `if |v_n| < threshold: e = 0`. Common threshold: 1–2 m/s (in game units). Tune to your gravity and scale.

**6. Warm start with stale contact IDs**

If contact IDs aren't properly matched frame-to-frame (e.g., after reordering or adding/removing bodies), warm start applies the wrong cached impulse, causing sudden velocity spikes.

*Fix:* Use a persistent manifold keyed on the pair of body IDs (and optionally feature IDs for polytopes). Invalidate cached impulses when the pair hasn't been in contact this frame.

**7. Using a single contact point for a box-on-floor contact**

Boxes resting flat on a floor have two contact points (the two bottom corners). Using only one causes the box to tip — one contact gets all the impulse and the torque isn't balanced.

*Fix:* Generate both contact points from the SAT manifold clipping (covered in L07's edge-edge clipping). Sum the impulses for both contacts. This is what makes box stacking stable.

**8. Skipping angular terms for non-circular shapes**

If you only apply `(J / m) * n` to velocity and forget `omega += r × J / I`, off-center hits won't spin the body. Boxes struck at a corner will slide without rotating — looks immediately wrong.

*Fix:* Always include the angular impulse term. For bodies you explicitly don't want to rotate (fixed-orientation crates in a top-down game), set `inv_I = 0` intentionally.

**9. Slop too large**

Setting slop to 0.1 in a simulation where your boxes are 1.0 units wide means 10% overlap is tolerated — boxes will visibly intersect at rest.

*Fix:* Slop should be a fraction of your typical collision geometry size, not a fixed constant. Start at 0.5–1% of the smallest body's size.

**10. Not separating static-friction and kinetic-friction decisions**

Using kinetic friction for a nearly-stopped object means it never fully stops — friction reduces sliding speed but kinetic friction can't set it to exactly zero. The object creeps forever.

*Fix:* When `|v_t| < tiny_threshold`, try applying the exact stopping impulse and check if it falls within the static cone. If yes, apply it fully. This lets objects truly come to rest.

---

## Terms Used

- **Contact manifold**: the full description of a contact — normal direction, penetration depth, and contact point(s).
- **Contact normal** (`n`): unit vector pointing from body B toward body A (the direction the resolution pushes A away).
- **Penetration depth** (`d`): how far the shapes overlap along the contact normal.
- **Contact arm** (`r_A`, `r_B`): vector from a body's center of mass to the contact point. Used in angular impulse calculations.
- **Relative velocity at contact**: the velocity of the contact point on body A minus the velocity of the contact point on body B, accounting for rotation.
- **Closing speed** (`v_n`): the component of relative velocity along the contact normal. Negative means approaching.
- **Impulse** (`J`): a change in momentum delivered instantaneously. Units: kg·m/s. Equivalent to a force applied for an infinitesimally short time. Applied as `Δv = J / m`.
- **Coefficient of restitution** (`e`): ratio of post-collision to pre-collision closing speed along the normal. Range [0, 1]. 0 = no bounce, 1 = perfectly elastic.
- **Effective inverse mass** (at contact): the combined resistance of both bodies to acceleration at the contact point, including rotational contributions. Appears in the denominator of the impulse formula.
- **Moment of inertia** (`I`): rotational equivalent of mass. Resists angular acceleration. Depends on mass distribution and shape.
- **Inverse mass** (`inv_m = 1/m`): used instead of mass directly so static bodies (inv_m = 0) naturally have infinite mass without special-casing.
- **Coefficient of kinetic friction** (`mu_k`): ratio of tangential friction force to normal force during sliding. Typically 0.1–0.8.
- **Coefficient of static friction** (`mu_s`): same ratio, but for the maximum friction before sliding begins. Usually slightly larger than mu_k.
- **Coulomb friction cone**: the constraint that the friction impulse magnitude cannot exceed `mu * normal_impulse`. Named after Charles-Augustin de Coulomb.
- **Tangent direction** (`t`): unit vector perpendicular to the contact normal, pointing in the direction of relative sliding.
- **Baumgarte stabilization**: a positional correction technique that adds a small corrective velocity bias proportional to penetration depth, bleeding the overlap out over several frames.
- **Slop** (allowed penetration): a small tolerance below which penetration is not corrected, preventing constant micro-jitter on resting contacts.
- **Restitution threshold**: a minimum closing speed below which restitution is treated as zero, preventing micro-bouncing on resting contacts.
- **Sequential impulse (SI) solver**: an iterative constraint solver that processes each contact constraint in sequence, multiple times per frame, until all contacts are mutually satisfied.
- **Iteration count**: how many times the SI solver loops through all contacts per frame. More iterations = more stable, more CPU cost.
- **Warm starting**: initializing the solver's accumulated impulses from the previous frame's solution, reducing the number of iterations needed to converge.
- **Accumulated impulse**: the running total of impulse applied to a contact over all iterations this frame. Used for clamping and warm starting.
- **Persistent manifold**: a data structure that tracks a contact between the same pair of bodies across multiple frames, enabling warm starting and stable manifold behavior.
- **Static body**: a body with `inv_m = 0` and `inv_I = 0`. Receives no velocity change from impulses. Used for ground, walls.
- **Kinematic body**: like a static body (inv_m = 0) but with a user-controlled velocity that contributes to relative velocity calculations. Used for moving platforms.
- **Split impulse**: an alternative to Baumgarte where positional correction is applied as a separate "pseudo-velocity" that doesn't affect kinetic energy, only positions.
- **Resting contact**: a contact where the bodies are touching but not meaningfully separating — gravity keeps them together. Requires special handling to avoid jitter.
- **Contact cache**: storage of contact data (accumulated impulses, contact point features) indexed by body pair ID, used for warm starting.

---

## Going Deeper

**Before moving to L09, practice these things:**

1. **Tune the parameters**: Take your stack demo and deliberately break it — set iterations to 1, slop to 0, baumgarte to 1.0 — then bring it back from chaos by adjusting each knob individually. Understanding why each parameter breaks the simulation is worth more than reading about it.

2. **Add an angular impulse visualization**: Draw the spin rate as a dial on each body. Drop a circle onto a flat surface off-center and watch it spin. Then check: does it satisfy the impulse math? Compute the expected omega manually and compare.

3. **Implement persistent manifolds**: Take your current solver that generates a fresh contact manifold each frame and add a cache that matches contacts across frames by body pair. Observe the stability improvement on a 5-box stack.

4. **Experiment with friction anisotropy**: Set `mu_k` very high and a box on a slope. It should stick even on a steep slope. Then set it low and watch it slide even on a gentle slope. Try ice (`mu = 0.02`) vs rubber on concrete (`mu = 0.8`).

5. **Study Box2D's b2ContactSolver.cpp** (open source): it's the clearest reference implementation of sequential impulse with warm starting, split impulse correction, and all the edge cases. Read it after doing your own first, not before — otherwise it's overwhelming.

6. **Read Erin Catto's GDC slides**: Catto's presentations "Iterative Dynamics with Temporal Coherence" (GDC 2005) and "Understanding Constraints" (GDC 2014) are the primary sources for the approach taught in this lesson. They are freely available and concise.

---

Everything in this lesson — the bounce formula, the friction cone, the Baumgarte trick, the iteration loop — is the beating heart of what every major game physics engine does internally. Unity's PhysX integration, Godot's Jolt backend, and Box2D itself are all doing this same loop, tuned for their specific performance and stability targets.

In L09 — Character Controllers, Rigid Bodies, and Engine vs Custom — we zoom out from the constraint level to the system level: how do you build a character that climbs stairs and slides down slopes using these same primitives, when do you use a physics engine's built-in rigid body versus rolling your own, and what are the real tradeoffs between box2D, Jolt, and PhysX for different game genres? The foundation you've built here — manifolds, impulses, iteration — is exactly what you need to read an engine's documentation and know which knobs actually matter.
