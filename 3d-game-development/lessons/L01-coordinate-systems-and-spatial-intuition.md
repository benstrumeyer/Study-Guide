# L01 — Where Things Live: Axes, Handedness, and the Shape of 3D Space

> **Every engine speaks a dialect of the same language**: once you understand how 3D space is described, you can pick up Unity, Unreal, or Godot without relearning the fundamentals from scratch — you only translate the accent.

**Tier:** Beginner  ·  **Lesson handle:** Sketch and label the coordinate axes for Unity, Unreal, and Godot, state each engine's handedness, up-axis, forward-axis, and base unit, and locate a given (x,y,z) point relative to the origin.

---

## Intuition

Imagine you are standing in the middle of an empty field. Someone calls out: "Walk three paces east, two paces north, and climb a ladder one rung." You know exactly where to go. Three numbers, three directions, one unambiguous location in space.

That is all 3D coordinate space is. Mathematicians formalized this idea in the 17th century (René Descartes, hence "Cartesian coordinates"), but the intuition is prehistoric: sailors, surveyors, and architects have always described positions by combining independent measurements along fixed reference directions.

A game engine's 3D world is that same empty field, but infinite in every direction and built from pure numbers. Every object — a tree, a bullet, a camera, a particle of dust — has a home address expressed as three numbers: (x, y, z). The engine uses those numbers to decide where to draw each pixel on your screen.

The catch is that three independent directions can be arranged in subtly different ways. Two engines can both call a direction "forward" but mean slightly different things — and when you import an asset or port code from one to the other, things come out mirrored, upside-down, or rotated 90 degrees in ways that feel like magic and cause endless frustration. This lesson kills that confusion before it starts.

---

## What's Actually Happening

### Three Axes, One Origin

Every 3D coordinate system starts with a special point called the **origin**, address (0, 0, 0). From there, three straight lines shoot out at perfect right angles to each other: the **x-axis**, the **y-axis**, and the **z-axis**. They are perpendicular — none of them can be described as a combination of the other two. Mathematicians call this property **linear independence**, but you can think of it as: east/west cannot be expressed in terms of north/south and up/down. Each axis captures something the others do not.

A point in space is located by measuring how far you travel along each axis from the origin:
- Positive x might mean "to the right"
- Positive y might mean "upward"
- Positive z might mean "toward you" or "away from you" depending on the engine

The triplet (3, -2, 5) means: three units in the positive x direction, two units in the negative y direction, five units in the positive z direction. That is your point's address. No ambiguity, no approximation — just three numbers and a set of axis definitions.

### The Axes Are Directions, Not Lengths

This is the first subtle thing beginners miss. The x-axis is not a number line with a fixed length. It is a **direction** that extends infinitely in both the positive and negative direction. The origin is the zero point. Every point in the entire 3D world is uniquely described by its signed distances along these three infinite axes.

The axes themselves are usually drawn as arrows — not because they end, but because the arrowhead shows you which way is "positive."

### What Units Mean

Numbers without units are meaningless. Is (1, 0, 0) one millimeter to the right, or one light-year? The engine decides what one unit represents physically. This is called the **base unit** or **world unit**.

- **Unity** defines 1 unit as 1 meter. A door that is 2.1 meters tall should be 2.1 units tall. Physics, audio falloff, lighting — all Unity systems are calibrated to meter-scale.
- **Unreal Engine** defines 1 unit as 1 centimeter. That same 2.1-meter door is 210 units tall. Unreal's physics, mass, and velocity systems all assume centimeter scale.
- **Godot 4** defines 1 unit as 1 meter, matching Unity.

This matters enormously. If you export a character from a modeling package at "1 unit = 1 meter" and import it into Unreal without scaling, your character will be 180 centimeters tall in the model but Unreal will render it at 180 centimeters divided by 100 — 1.8 centimeters — a bug that makes them look like a tiny doll.

Keeping units consistent is one of the most practical habits you can build. Write it in your project notes. Agree on it with collaborators before exporting a single mesh.

### The Right-Hand Rule and Handedness

Here is where coordinate systems stop being simple and start being interesting.

You have your three perpendicular axes. You can label them x, y, and z any way you like — but one physical property of the arrangement cannot be changed by relabeling: whether the system is **right-handed** or **left-handed**.

To feel the difference, try this physical demonstration:

**Right-hand rule:** Hold your right hand out, fingers extended, palm facing up.
- Point your fingers in the direction of the positive x-axis.
- Curl them toward the positive y-axis.
- Your thumb naturally points in the direction of the positive z-axis.

If a coordinate system obeys this rule — if x cross y equals z in the right-hand sense — it is called a **right-handed coordinate system**. This is what standard mathematics, physics, and OpenGL use.

Now try the same thing with your **left hand**. If x cross y equals z only when you use the left hand, the system is **left-handed**. DirectX popularized left-handed conventions on Windows, and Unity inherited that tradition.

The practical consequence: in a right-handed system, if positive x is to the right and positive y is up, then positive z points toward you (out of the screen). In a left-handed system with the same x and y, positive z points away from you (into the screen).

This means **mirroring one axis flips handedness**. If you take a right-handed world and flip the z-axis so positive z goes into the screen instead of out, you get a left-handed world. This is exactly how OpenGL (right-handed) and DirectX (left-handed) relate to each other — a sign flip on z.

The consequence for game development: **assets, transformations, and normal maps can come out mirrored or inverted when crossing handedness boundaries.** Knowing which engine uses which handedness is the first step to diagnosing those bugs.

### The Three Engines, Side by Side

Now the facts you actually need to memorize. Study these carefully.

---

#### Unity — Left-Handed, Y-Up, Z-Forward

Unity uses a **left-handed coordinate system**.

- **+X** points to the right
- **+Y** points up
- **+Z** points forward (into the scene, away from the default camera position)
- **Base unit:** 1 meter

When you stand at the Unity Scene origin and look in the default forward direction, you are staring down the **positive Z axis**. Things in front of you have larger Z values; things behind you have negative Z values.

To verify with your hand: hold your LEFT hand out. Point your fingers right (positive x). Curl them upward (positive y). Your left thumb points forward (positive z, into the scene). This matches Unity exactly.

Unity's Transform component exposes `Vector3.right` (+X), `Vector3.up` (+Y), and `Vector3.forward` (+Z) as built-in shortcuts that describe the world axes. When you see `transform.forward` on a game object, it tells you the direction the object's local +Z axis is pointing in world space.

---

#### Unreal Engine — Left-Handed, Z-Up, X-Forward

Unreal Engine also uses a **left-handed coordinate system**, but rotated compared to Unity.

- **+X** points forward
- **+Y** points right
- **+Z** points up
- **Base unit:** 1 centimeter

This convention feels natural if you think of a top-down map: X is north, Y is east, and Z rises off the map. It matches how CAD and architectural software often orient things.

To verify with your hand: hold your LEFT hand out. Point your fingers forward (positive x). Curl them to the right (positive y). Your left thumb points up (positive z). This is Unreal's system.

Unreal's `FVector` type exposes `FVector::ForwardVector` (+X), `FVector::RightVector` (+Y), and `FVector::UpVector` (+Z).

The centimeter base unit catches people constantly. When you set a `UStaticMeshComponent`'s location to (0, 0, 100), you are placing it 100 centimeters — one meter — above the origin, not 100 meters. Always do the math before assuming a number "looks about right."

---

#### Godot 4 — Right-Handed, Y-Up, Z-Toward-Viewer

Godot 4 uses a **right-handed coordinate system**, matching OpenGL conventions.

- **+X** points to the right
- **+Y** points up
- **+Z** points toward the viewer (out of the screen, toward the camera)
- **Forward** is **-Z** (negative Z, away from the viewer, into the scene)
- **Base unit:** 1 meter

This is the stumbling block for Godot beginners who come from Unity: in Unity, positive Z is forward. In Godot, positive Z is behind you. The forward direction is the **negative** Z axis.

To verify with your hand: hold your RIGHT hand out. Point your fingers right (positive x). Curl them upward (positive y). Your right thumb points toward you (positive z, out of the screen). In Godot, when you move forward, you travel in the -Z direction.

Godot's `Vector3.FORWARD` is defined as `Vector3(0, 0, -1)` — negative z. Keep this in mind whenever you write movement code.

---

#### Quick Reference Table

| Engine | Handedness | Up axis | Forward axis | Right axis | Base unit |
|--------|-----------|---------|-------------|-----------|-----------|
| Unity | Left-handed | +Y | +Z | +X | 1 meter |
| Unreal | Left-handed | +Z | +X | +Y | 1 centimeter |
| Godot 4 | Right-handed | +Y | -Z | +X | 1 meter |

Print this. Tape it to your monitor. You will look at it a hundred times in the next month.

Each engine exposes its forward/right/up as named constants rather than hard-coded numbers, precisely so you never have to remember the sign of Z by hand:

```csharp
// Unity C#
Vector3.forward   // (0, 0, 1)
Vector3.right     // (1, 0, 0)
Vector3.up        // (0, 1, 0)
```

```gdscript
# Godot 4 GDScript
Vector3.FORWARD   # (0, 0, -1)
Vector3.RIGHT     # (1, 0, 0)
Vector3.UP        # (0, 1, 0)
```

```cpp
// Unreal C++
FVector::ForwardVector  // (1, 0, 0)
FVector::RightVector    // (0, 1, 0)
FVector::UpVector       // (0, 0, 1)
```

*Same three concepts, three different sign conventions — use the named constant, never a hand-typed (0,0,1).*

---

### Points vs. Empty Space

Here is a philosophical distinction that becomes very practical at higher rungs.

A coordinate like (3, 1, -2) describes a **point** — a precise location with zero size, zero volume. In a game engine, a point is just an address. You cannot see a point; you can only place things at a point.

The 3D space around that point is infinite and empty until you fill it with geometry, lights, and volumes. The coordinate system is a measuring framework overlaid on that emptiness. The origin is not special in any physical sense — it is just the agreed-upon reference. You could place your game's entire world at (1,000,000, 0, 0) and it would work just as well as placing it at the origin, as long as you were consistent.

This distinction matters for several practical reasons:
- When you move a camera, you are not moving the world — you are changing the reference point from which you measure.
- When two objects overlap at the same coordinates, they fight for the same address — z-fighting if they are on parallel surfaces.
- The further a point is from the origin, the worse floating-point precision becomes. Triple-A games that have large open worlds — think planet-scale exploration — have to manage this explicitly by keeping the camera near the origin and shifting the entire world, because floating-point numbers lose precision at large magnitudes. This is called **origin rebasing** or **floating origin**. You will not need it for a while, but knowing it exists helps you understand why "keep things near the origin" is real advice.

---

### Sketching the Axes: A Visual Guide

When you sketch a 3D coordinate system on paper, the standard shorthand is to draw three arrows from a common origin, labeled with their axis names and a "+" or "-" direction. Here is how to draw each engine's system in a way that communicates clearly:

**For Unity (Left-Handed, Y-Up, Z-Forward):**
Draw the y-axis pointing straight up. Draw the x-axis pointing right. Draw the z-axis pointing toward the lower-left of your paper (this represents depth going into the page in a left-handed system, but since we are drawing on a 2D page, the convention is to draw z going toward the lower-left, suggesting it extends away from the viewer). Label each arrow with its axis letter and a "+" at the tip. Annotate: "Left-handed, Y-up, Z-forward, 1 unit = 1 meter."

**For Unreal (Left-Handed, Z-Up, X-Forward):**
Draw the z-axis pointing straight up. Draw the x-axis pointing toward the lower-left (forward/depth). Draw the y-axis pointing right. Annotate: "Left-handed, Z-up, X-forward, 1 unit = 1 cm."

**For Godot (Right-Handed, Y-Up, -Z-Forward):**
Draw the y-axis pointing straight up. Draw the x-axis pointing right. Draw the z-axis pointing toward the viewer — draw it coming toward the lower-right of the paper, the opposite direction from Unity's z. Mark the forward direction as -Z with an arrow going upper-left (away from viewer into the scene). Annotate: "Right-handed, Y-up, -Z forward, 1 unit = 1 meter."

The key visual difference between Unity and Godot is the z-axis direction: Unity's z goes away from you into the scene; Godot's z comes toward you out of the scene.

---

### Locating a Point: A Worked Example

Suppose you are told a treasure chest is at position (4, 2, -3) in Unity. How do you find it?

1. Start at the origin (0, 0, 0).
2. Move 4 units in the +X direction (to the right).
3. Move 2 units in the +Y direction (upward — the chest is on a raised platform).
4. Move -3 units in the Z direction (negative Z means behind the origin relative to the default forward direction — the chest is behind you relative to the starting camera view).

Now try the same treasure chest coordinates in Godot. Position (4, 2, -3):
1. Move 4 units right (+X — same).
2. Move 2 units up (+Y — same).
3. Move -3 units along Z. In Godot, -Z is the forward direction. So -3 in Z puts the chest 3 units in front of you (forward into the scene).

Same numbers, different world geometry. This is why coordinate system conventions matter even for a simple position lookup.

---

## The Workflow (copy this)

Use this procedure every time you start a new project or open an unfamiliar codebase:

1. **Identify the engine.** Is this Unity, Unreal, Godot, or something else? If something else (Bevy, O3DE, custom engine), look up its coordinate convention in the docs before writing a single line.

2. **State the three axes out loud.** Literally say: "In [engine], +X is right, +Y is up, +Z is forward (or backward)." This takes five seconds and prevents hours of confusion.

3. **State the handedness.** Use the hand test described above to confirm. If you can get the result with your right hand, it is right-handed. Left hand means left-handed.

4. **State the base unit.** Write it in your project README: "1 unit = 1 meter" or "1 unit = 1 cm." Make this a policy, not an assumption.

5. **Place a test object at a known position.** When starting any new project, place a visible object at (1, 0, 0), run the project, and check: is it to the right? Then place one at (0, 1, 0): is it above the first? Place one at (0, 0, 1): is it in front of or behind the camera? This live check costs one minute and gives you certainty.

6. **Sketch the axes on paper or in a comment.** If you are writing code that does significant spatial math, put a quick axis diagram in a comment block. Future-you and your collaborators will thank you.

---

## Produce the Artifact

Work through this until you can do it from memory, without notes.

**Step 1: Sketch Unity's axes.**

On paper, draw a dot labeled "origin." Draw three arrows:
- One pointing right, labeled "+X (right)"
- One pointing up, labeled "+Y (up)"
- One pointing toward the lower-left, labeled "+Z (forward)"

Below the sketch, write: "Unity — Left-handed — Y-up — Z-forward — 1 unit = 1 meter"

**Step 2: Sketch Unreal's axes.**

New dot labeled "origin." Three arrows:
- One pointing up, labeled "+Z (up)"
- One pointing toward the lower-left, labeled "+X (forward)"
- One pointing right, labeled "+Y (right)"

Below the sketch: "Unreal — Left-handed — Z-up — X-forward — 1 unit = 1 cm"

**Step 3: Sketch Godot's axes.**

New dot labeled "origin." Three arrows:
- One pointing up, labeled "+Y (up)"
- One pointing right, labeled "+X (right)"
- One pointing toward the lower-right (toward viewer), labeled "+Z (toward viewer)"
- Add a dashed arrow pointing upper-left, labeled "-Z (forward)"

Below the sketch: "Godot 4 — Right-handed — Y-up — -Z forward — 1 unit = 1 meter"

**Step 4: Locate a point.**

Without notes, answer these:

- In Unity, where is the point (0, 5, 0)?
  *(Five meters directly above the origin, in the air.)*

- In Unreal, where is the point (300, 0, 0)?
  *(300 centimeters = 3 meters directly forward from the origin.)*

- In Godot, where is the point (0, 0, -10)?
  *(Ten meters in front of the origin — forward in Godot is negative Z.)*

- In Godot, where is the point (0, 0, 10)?
  *(Ten meters behind the origin — positive Z is toward the viewer, which means backward into the world relative to the forward direction.)*

If you answered those correctly from memory, you have the lesson handle. If you paused on the Godot one, repeat Step 3 until the -Z forward direction feels natural.

---

## Pitfalls

**1. Assuming all engines share the same forward axis.**

If you write movement code in Unity (`transform.position += Vector3.forward * speed`) and mentally copy that to Godot, you will write the equivalent of `position += Vector3(0, 0, 1) * speed` — which moves the object backward in Godot. The Godot forward vector is `Vector3(0, 0, -1)`.

*Fix:* Always use engine-provided named constants (`Vector3.FORWARD` in Godot, `Vector3.forward` in Unity) instead of hand-coding axis values. These constants are defined to mean "forward for this engine" regardless of sign.

---

**2. Importing assets at the wrong scale.**

A character mesh exported at "1 Blender unit = 1 meter" placed into Unreal will appear 100x too small, because Unreal's unit is 1 centimeter. A 1.8-meter-tall character will render as 1.8 centimeters.

*Fix:* Know the source unit and the target unit before importing. Most asset pipelines have an import scale multiplier. For Blender→Unreal, the usual import scale is 100.0 (or apply the scale in Blender before export). Keep a note of your project's unit policy.

---

**3. Treating the origin as physically special.**

Beginners sometimes design their entire level geometry around the origin because they can see the axis gizmo there. As worlds grow large, everything being clustered near the origin causes floating-point precision problems.

*Fix:* Place gameplay content where it makes sense spatially. Use the origin as a reference zero-point, not as a mandatory anchor. For large worlds, research floating-origin techniques once you have the fundamentals down.

---

**4. Confusing handedness with "which way things are drawn."**

A right-handed system does not mean things face right. Handedness describes the relationship between the three axes, not the orientation of any particular camera or object.

*Fix:* When testing handedness, use the hand rule on the abstract axes themselves, not on how the viewport renders things. The hand rule is about the algebraic relationship x × y = z (or its negation).

---

**5. Ignoring z-axis convention when writing rotation code.**

Rotations (Euler angles, quaternions) are also axis-dependent. A rotation of 90 degrees around the Y axis in Unity means something slightly different in Godot because the underlying axis arrangement is different. This becomes critical in the rotation rungs — but the seed of the bug is planted right here in L01 if you do not internalize the axis layout first.

*Fix:* Commit the axis diagrams to memory now. Every rotation and transform lesson in this guide builds on them.

---

**6. Mixing units mid-project.**

If some team members work assuming 1 unit = 1 meter and others assume 1 unit = 1 foot, assets will not fit together. This is more common than it sounds on solo projects where you import free assets from different sources.

*Fix:* Establish a unit convention in your project README at day zero. Check every imported asset's source unit before scaling.

---

## Terms Used

- **Cartesian coordinate system** — A way to describe positions in space using signed distances along fixed, mutually perpendicular axes. Named after René Descartes.

- **Origin** — The point (0, 0, 0) where the three coordinate axes meet. The reference zero of the coordinate system.

- **Axis (plural: axes)** — One of the three perpendicular reference directions: x, y, or z. Extends infinitely in both positive and negative directions.

- **x-axis / y-axis / z-axis** — The three named axes of a 3D coordinate system.

- **Positive / negative direction** — Along any axis, values increase in the positive direction and decrease in the negative direction. The arrowhead on an axis diagram shows the positive direction.

- **Coordinate triplet** — A set of three numbers (x, y, z) describing a point's position relative to the origin.

- **World unit / base unit** — The physical measurement one unit represents in a given engine (e.g., 1 meter in Unity, 1 centimeter in Unreal).

- **Right-handed coordinate system** — A system where the cross product of the positive x-axis and positive y-axis points in the positive z direction, consistent with the right-hand rule. Used by OpenGL and Godot.

- **Left-handed coordinate system** — A system where the cross product of the positive x-axis and positive y-axis points in the negative z direction (relative to a right-handed arrangement). Used by DirectX, Unity, and Unreal.

- **The right-hand rule** — A physical mnemonic: align your right hand's fingers with the x-axis, curl them toward the y-axis; your thumb points in the z-axis direction for a right-handed system.

- **Up axis** — The axis that points skyward in a given engine's convention. Unity and Godot use +Y; Unreal uses +Z.

- **Forward axis** — The axis that points "into the scene" — the direction an untransformed object faces. Unity: +Z; Unreal: +X; Godot: -Z.

- **Y-up / Z-up** — Shorthand descriptions of a coordinate system's up-axis convention. Y-up means +Y points skyward. Z-up means +Z points skyward.

- **Linear independence** — The property that no axis can be expressed as a combination of the other two. The three axes of a Cartesian system are always linearly independent — this is what makes each axis capture a genuinely separate dimension.

- **Floating-point precision** — The finite accuracy of real numbers stored in a computer as 32-bit or 64-bit floats. Precision degrades for very large values, causing visual artifacts in large game worlds.

- **Floating origin / origin rebasing** — A technique used in large open-world games to keep game objects near the coordinate origin by periodically translating the entire world when the player drifts far from (0,0,0).

- **Cross product** — A mathematical operation on two 3D vectors that produces a third vector perpendicular to both. The direction of the cross product reveals a system's handedness.

---

## Going Deeper

**Practice before the next rung:**

1. Sketch all three engine axis diagrams from memory three times — once each night for three nights. The spatial layout needs to live in your fingers, not just on a reference card.

2. Open your engine of choice, place three colored cubes at (1, 0, 0), (0, 1, 0), and (0, 0, 1), run the scene, and observe which way each goes. Confirm it matches the table above. If anything looks wrong, you have either placed the wrong coordinate or discovered a scene setup issue — both are valuable lessons.

3. Try placing an object at (0, 0, -5) in Godot and (0, 0, -5) in Unity. Observe the difference. In Unity the object is behind the camera; in Godot it is in front.

4. Read your engine's vector math documentation — specifically the section on `Vector3` or `FVector`. Note which constants are provided for forward, right, and up. Notice whether forward is positive or negative Z.

5. (Optional depth) Look up "left-handed vs right-handed coordinate systems" in a linear algebra resource. Even a one-paragraph treatment will reinforce the hand rule at a level that makes it stick forever.

**Bridging to L02:**

You now know that every point in 3D space has an address — a triplet (x, y, z) measured from the origin along the three axes. But a position alone is only half the story. Games are not made of static points. Objects move, bullets fly, cameras pan, characters rotate. The instant something starts moving, you need to talk not just about *where* it is but *how far* and *which direction* it travels.

That is what a **vector** is. A vector is not a position — it is a displacement: a direction combined with a magnitude. The same three-number structure (x, y, z) encodes both, and the difference between treating (3, 0, 0) as "a point three meters to the right of the origin" versus "move three meters in the rightward direction" turns out to be one of the most important conceptual distinctions in all of game math.

In L02, you will learn what vectors are, why they are distinct from points, how to add and subtract them, how to scale them, and why `transform.position += velocity * deltaTime` is a vector equation that describes every moving object in every game you have ever played. Everything in this lesson — the axes, the signed directions, the coordinate triplets — is the foundation that makes vectors make sense.
