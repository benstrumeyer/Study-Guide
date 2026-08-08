# L04 — Placing and Nesting Objects: TRS, Parents, and the Two Spaces

> **Every object lives in two places at once**: where it is relative to its parent, and where it ends up in the world — and understanding the gap between those two is the key to building any hierarchy that moves correctly.

**Tier:** Novice  ·  **Lesson handle:** Parent a 'hand' object under a moving, rotating 'arm', predict the hand's world position when the parent turns, and convert a point from local space to world space and back in an engine of your choice.

---

## Intuition

Picture a marionette puppet. The puppeteer holds a control bar, and from that bar hang strings attached to the puppet's shoulders. From the shoulders hang the upper arms. From the upper arms hang the forearms. From the forearms hang the hands. Every piece of the puppet has its own local relationship to whatever is directly above it in the string chain.

When the puppeteer tilts the control bar to the left, every single piece — shoulders, arms, forearms, hands, fingers — moves left together, even though none of those lower pieces got their own direct instruction. The tilt propagated down the chain automatically.

That chain is a transform hierarchy. Each node in the chain stores only where it is *relative to its parent*. The world position of any given piece is computed by walking the entire chain from the top down and combining all those relative offsets.

Now here is the deeper insight: the hand doesn't know or care about the puppeteer's control bar. From the hand's own point of view, it is always sitting in exactly the same spot relative to the forearm — a few inches forward, pointing straight out. That local relationship never changes. What changes is where the forearm itself ends up in the world. The hand's local space is a bubble of coordinates that moves and rotates with the forearm; the world space is the fixed stage that none of the pieces own.

This is the entire lesson in one image. Everything that follows is making that image precise.

---

## What's Actually Happening

### The Transform Component

In virtually every 3D engine — Unity, Unreal, Godot, Bevy, three.js — every game object (node, entity, actor, whatever your engine calls it) carries a **Transform**. The Transform is the object's answer to the question "where am I, what direction am I facing, and how big am I?" It stores exactly three things:

- **Translation** (position): a 3D vector telling you how far to move from the origin.
- **Rotation**: some representation of orientation — a quaternion internally, but often exposed as Euler angles (pitch/yaw/roll) or as an axis-angle pair in the editor.
- **Scale**: a 3D vector telling you how much to stretch or shrink the object along each of its own axes.

These three together are abbreviated **TRS**. Almost every transform you will ever encounter is built from exactly these three ingredients.

The engine exposes these as properties. In Unity they look like `transform.position`, `transform.rotation`, `transform.localScale`. In Godot 4 they look like `position`, `rotation`, `scale` on a Node3D. In Unreal they appear in the Details panel under Location, Rotation, Scale. The names vary; the concept is identical.

### Local Space vs. World Space

Here is the core tension you need to hold in your head simultaneously:

**Local space** is the coordinate system that is attached to the object itself (or more precisely, to its parent). The origin of local space is at the parent's position. The axes of local space are aligned with the parent's orientation. When you set `localPosition = (1, 0, 0)` you are saying "one unit along the parent's X axis from the parent's origin," wherever that parent happens to be sitting and however it happens to be rotated in the world.

**World space** is the coordinate system of the scene itself. It has a fixed origin — usually the point labeled (0, 0, 0) when you start a new scene — and fixed axes. No matter how many parents an object has, its world position tells you exactly where it sits on that fixed stage.

Most engines expose both. In Unity: `transform.localPosition` is local; `transform.position` is world. In Godot 4: `position` is local (relative to the parent); `global_position` is world. In Unreal the editor's Location field in the Details panel shows world space by default but you can toggle it to relative (local).

When an object has no parent, local space and world space are the same thing — the object's parent is implicitly the world root, so "relative to parent" and "relative to the world" collapse to the same question.

### The TRS Order: Scale, Then Rotate, Then Translate

Transforms are not applied in arbitrary order. The universally agreed convention is:

1. **Scale** the object (stretch or shrink it around its own origin).
2. **Rotate** the scaled object (spin it around its own origin).
3. **Translate** the rotated, scaled object (slide it to its final position).

This is written mathematically as **T × R × S** (matrix multiplication reads right to left, so scale is applied first). You will see this order everywhere — in shader code, in engine internals, in linear algebra textbooks.

Why does the order matter? Consider a simple example: you have a 1×1×1 cube. You want it to be twice as big and sitting 3 units to the right of a point that is itself rotated 90 degrees around Y.

- If you scale first, the cube grows to 2×2×2 around its own center. Good.
- If you then rotate, the cube spins 90 degrees. Good.
- If you then translate, it slides 3 units along the *world* X axis (or whatever axis is relevant). Good.

But if you translated *first* and then rotated, the rotation would happen around the world origin, sweeping the cube through a big arc — completely wrong. The scale-rotate-translate order is the only one that gives you predictable, compositional behavior.

This is not a convention engines invented; it falls directly out of matrix math, which you will study in L05. For now, just memorize the order and trust that it works.

### Parent-Child Hierarchy and the Scene Graph

A **scene graph** (also called a transform hierarchy) is just a tree of objects where each child stores its transform relative to its parent. The tree structure is why engines have concepts like "child objects" and "parenting."

When you parent object B to object A:
- B stores its position, rotation, and scale *relative to A*.
- B's world transform is computed by combining A's world transform with B's local transform.
- If A moves, B moves with it automatically, because B's world position is always derived from A's world position.

This is enormously useful. A car can be one parent object; the wheels, doors, steering wheel, and engine model can all be children. Move the car, everything moves. Rotate the car, everything rotates with it. Individual wheels can then rotate around their own local Y axes to spin without affecting the car's position.

The propagation is recursive. If the wheel has a hubcap child, and the car moves, then car moves → wheel moves with car → hubcap moves with wheel. The hubcap never needed to know anything about the car.

```mermaid
flowchart TD
    Car["Car<br/>(root, world space)"] --> Wheel["Wheel<br/>local offset from Car"]
    Wheel --> Hubcap["Hubcap<br/>local offset from Wheel"]
    Car --> Door["Door<br/>local offset from Car"]
```

*Each node only stores its offset from its direct parent — world position is the whole chain combined, top to bottom.*

### An Object's Own Basis Vectors: Forward, Right, Up

Every object carries its own local coordinate axes embedded in its transform. In most engines these are exposed as convenience properties:

- **Forward** (or "look direction"): the direction the object is currently "facing" in world space. In Unity this is `transform.forward`. In Godot it is `-transform.basis.z` (Godot's forward is -Z by convention). In Unreal it is the actor's GetActorForwardVector().
- **Right**: the direction to the object's local right side in world space.
- **Up**: the direction out of the object's local top in world space.

These vectors change as the object rotates. When you rotate an object 90 degrees to the left (around Y), its forward vector swings 90 degrees to the left in world space. Its right and up vectors follow.

This is why moving an object "forward" — as in, in the direction it is facing — is written as:

```
// Unity pseudocode
transform.position += transform.forward * speed * deltaTime;
```

You are taking the world-space direction vector that represents this object's forward and adding it to the position. No trigonometry required on your part; the engine keeps those basis vectors updated as you rotate.

These three basis vectors (forward, right, up) form an **orthonormal basis** — they are mutually perpendicular and each has length 1. Collectively they describe the orientation of local space relative to world space. In L05 you will see that this is exactly what the rotation part of a matrix encodes: the three rows (or columns, depending on convention) are these three basis vectors.

### Pivots and Origins

Every object has a **pivot point** — the point in local space that sits at local (0, 0, 0). Rotation happens around this point. Scale happens around this point. Translation moves this point.

In most modeling tools (Blender, Maya, 3ds Max) you control where the pivot sits when you export a mesh. In engines you can sometimes adjust it by adding a parent node that sits at the desired pivot location with the actual mesh object as a child offset from that parent.

This matters enormously in practice. If you want a door to swing open on its hinge, the pivot must be at the hinge edge, not at the door's geometric center. If you want a wheel to spin in place, the pivot must be at the wheel's center. Getting pivots wrong is one of the most common causes of "my rotation does something weird and unexpected."

### Converting Points Between Spaces

Sooner or later you will need to ask: "I have a point in local space — where is it in world space?" Or the reverse. Engines provide utility methods for this:

**Local to World:**
- Unity: `transform.TransformPoint(localPoint)` — converts a point in this transform's local space to world space.
- Godot 4: `to_global(local_point)` on a Node3D.
- Unreal: `GetActorTransform().TransformPosition(localPoint)` (or use the Blueprint "Transform Location" node).

**World to Local:**
- Unity: `transform.InverseTransformPoint(worldPoint)` — converts a world space point into this transform's local space.
- Godot 4: `to_local(world_point)` on a Node3D.
- Unreal: `GetActorTransform().InverseTransformPosition(worldPoint)`.

There is also a distinction between transforming **points** and transforming **directions**:

- A **point** gets translated, rotated, and scaled. Use `TransformPoint` / `InverseTransformPoint`.
- A **direction vector** gets rotated (and scaled if scale is non-uniform) but *not* translated — a direction has no position, so translation is meaningless for it. Use `TransformDirection` / `InverseTransformDirection` (Unity) or `to_global(direction) - global_position` idiom (Godot).

This distinction trips up beginners constantly. If you accidentally translate a direction vector you will get nonsensical results.

### Why Non-Uniform Scale Is Dangerous in Hierarchies

Uniform scale means you scale all three axes by the same factor: (2, 2, 2) makes the object twice as large in every direction. Non-uniform scale means different factors per axis: (2, 1, 1) stretches the object along X only.

Non-uniform scale becomes problematic when you have rotation in the hierarchy. If a parent is non-uniformly scaled *and* a child is rotated relative to it, the child's shape can end up **sheared** — parallelogram-shaped instead of rectangular. This is a well-known game-dev gotcha. Many engines warn you about it, and some (like Unity's physics system) simply don't support non-uniform scale on parents in certain contexts.

The rule of thumb: if you need a non-uniform scale, try to keep it on leaf objects (objects with no children), or bake the scale into the mesh at export time. Do not build hierarchies with non-uniform scale in intermediate parents unless you know exactly what you are doing.

---

## The Workflow (copy this)

This is a repeatable procedure for working with transforms in any 3D engine.

**Setting up a parent-child relationship:**

1. Create the parent object and position it in world space where you want the "root" of the system to be. Call this the Arm.
2. Create the child object. Call this the Hand.
3. In the engine's scene hierarchy panel, drag the Hand onto the Arm to parent it.
4. With the Hand selected, look at its *local* position (not world position). Adjust the local position to place the hand where it belongs relative to the arm — for example, (1.5, 0, 0) to put it 1.5 units along the arm's local X axis.
5. Verify by moving the Arm: the Hand should follow. The Hand's local position should not change as you move the Arm.

**Checking both spaces in the inspector:**

6. Select the Hand. Note the local position.
7. Select the same Hand but toggle the inspector to show world position (if your engine separates these displays). Note the world position.
8. Move the Arm and watch the world position update while the local position stays fixed. That's the hierarchy working correctly.

**Rotating a parent and predicting child world position (manual calculation):**

9. Note the Arm's world position (call it `armPos`) and its forward direction before rotation.
10. Note the Hand's local position relative to the Arm (call it `localOffset`).
11. Rotate the Arm 90 degrees around world Y. The Hand's new world position is:
    - `armPos + rotated(localOffset)` where `rotated` applies the arm's new orientation to the local offset.
    - If `localOffset = (1.5, 0, 0)` (1.5 units along arm's local X) and the arm turns 90 degrees left (around Y), the arm's local X now points in the world -Z direction (assuming standard right-handed Y-up). So the hand ends up at `armPos + (0, 0, -1.5)` in world space.
12. Check this prediction against what the engine reports for the Hand's world position. They should match.

**Converting a point from local to world space:**

13. Pick any local-space point inside the Hand's coordinate system, such as (0, 0.5, 0) — half a unit above the hand's own center.
14. Call `TransformPoint(0, 0.5, 0)` on the Hand's transform (or equivalent for your engine).
15. The result is the world-space location of that point right now, accounting for the Hand's translation, rotation, and scale, and the Arm's translation, rotation, and scale.

**Converting a world-space point back to local:**

16. Take the result from step 15.
17. Call `InverseTransformPoint(result)` on the Hand's transform.
18. You should get back approximately (0, 0.5, 0) — the original local point. This verifies the round-trip.

---

## Produce the Artifact

Work through this in your engine (Unity, Godot 4, Unreal, three.js, Babylon.js — any will do). The goal is to *demonstrate* the concepts, not just read about them.

**Step 1: Build the hierarchy.**

Create an empty scene. Add an object named `Arm` — it can be a capsule, a box, anything visible. Add a second object named `Hand` — a smaller box works well. Parent `Hand` under `Arm`. Move `Hand` to local position (1.5, 0, 0) so it sits 1.5 units to the side of the Arm's pivot in local space.

Move the Arm around the scene. Confirm the Hand follows perfectly. The Hand's local position in the inspector should stay at (1.5, 0, 0) regardless of where the Arm goes.

**Step 2: Rotate the Arm and predict the Hand's world position.**

Place the Arm at world position (0, 0, 0) with zero rotation. The Hand should then be at world position approximately (1.5, 0, 0) — since the local offset aligns with world X when there is no rotation.

Now rotate the Arm 90 degrees around world Y (in your engine's convention, this might be Euler Y = 90). Predict on paper where the Hand will appear. In a right-handed Y-up coordinate system with X pointing right, Z pointing toward you, and Y pointing up: after a 90-degree Y rotation, the Arm's local X axis now points toward world -Z (or world +Z depending on the engine's Y-rotation direction — check your engine). The Hand should move to approximately (0, 0, -1.5) or (0, 0, 1.5) accordingly.

Look at the Hand's world position in the inspector. Does it match your prediction? If not, re-examine which direction your engine rotates for a positive Y Euler angle, adjust your prediction, and verify again. Doing this correction is part of the exercise — you are learning the engine's conventions, not just the concept.

**Step 3: Local-to-world and world-to-local conversion.**

With the Arm still at 90-degree Y rotation, write a tiny script (or use the engine's immediate console / REPL):

```
// Unity C# example — attach to Hand
void Start() {
    Vector3 localPoint = new Vector3(0, 0.5f, 0);
    Vector3 worldPoint = transform.TransformPoint(localPoint);
    Vector3 backToLocal = transform.InverseTransformPoint(worldPoint);

    Debug.Log("Local:         " + localPoint);
    Debug.Log("World:         " + worldPoint);
    Debug.Log("Back to local: " + backToLocal);
}
```

```
# Godot 4 GDScript example — attach to Hand
func _ready():
    var local_point = Vector3(0, 0.5, 0)
    var world_point = to_global(local_point)
    var back_to_local = to_local(world_point)

    print("Local:         ", local_point)
    print("World:         ", world_point)
    print("Back to local: ", back_to_local)
```

Run it. The "back to local" result should equal the original "local" point (within floating-point rounding, so values like 0.4999999 instead of 0.5 are fine and expected). If it doesn't, check that you are calling the methods on the correct object's transform.

**Step 4: Animate the Arm and watch the Hand orbit.**

As a final check, add a simple rotation to the Arm each frame (rotate it around Y at, say, 45 degrees per second). Watch the Hand orbit around the Arm's pivot as if it were attached to the end of a spinning arm. No code touches the Hand at all. This visual demonstration — the Hand moving purely as a consequence of the parent's rotation — is the whole point of the hierarchy. Let it sink in.

You have produced the artifact. You understand transforms.

---

## Pitfalls

**1. Reading `position` when you mean `localPosition` (or vice versa).**
In Unity, `transform.position` is world space and `transform.localPosition` is local space. Beginners frequently mix these up and wonder why their object teleports to unexpected locations when they assign a value.
*Fix:* When in doubt, log both and look at the numbers. If you are placing a child relative to its parent, always use `localPosition`. If you are placing something relative to the scene, use `position`.

**2. Expecting the child to stay still when you modify the parent's position in local-space terms.**
If you set the parent's `localPosition` and the child was supposed to stay at a fixed world position (like a UI overlay), parenting it was probably wrong — or you need to compute the correct local offset that compensates for the parent's movement.
*Fix:* Decide up front whether a child should move with its parent (standard parenting) or maintain a world position (detach it, or parent it to a stable ancestor instead).

**3. Applying non-uniform scale to a parent that has rotated children.**
You get shearing: child objects come out looking squashed or tilted even though their local scale is (1,1,1). This baffles beginners because the child's inspector values look fine.
*Fix:* Keep non-uniform scale on leaf objects only, or bake it into the mesh at export time. If you must use non-uniform scale on a parent, understand that the child's visible shape will be affected.

**4. Transforming a direction vector with `TransformPoint` instead of `TransformDirection`.**
`TransformPoint` includes the translation component. If you use it on a direction vector (like "which way is the enemy facing?"), you get a world-space point offset from the world origin, not a world-space direction. The result is always wrong.
*Fix:* Use `TransformDirection` (Unity) or `basis * direction` (Godot) for vectors that represent directions, not positions.

**5. Assuming "forward" is the same axis in every engine.**
Unity's default forward is +Z. Godot's default forward is -Z. Unreal's default forward is +X. Three.js follows OpenGL conventions. When you copy code between engines or tutorials, "forward" might be the wrong axis.
*Fix:* Always check the engine's documentation or test with a visible arrow/axis gizmo. Trust the engine's `transform.forward` property rather than hardcoding (0, 0, 1) — the property accounts for the convention.

**6. Rotating around the world origin instead of the object's pivot.**
Beginners sometimes write `object.position = rotate(object.position, angle)` — rotating the *position vector* around the world origin. This makes the object orbit the world origin, not spin in place.
*Fix:* To spin in place, set rotation, not position. To orbit around an arbitrary point, use a parent at that point and rotate the parent, with the child offset from it.

**7. Forgetting that scale is inherited.**
If a parent has scale (2, 2, 2) and a child has local scale (1, 1, 1), the child's world scale is (2, 2, 2). Its mesh will appear twice as large as expected.
*Fix:* When diagnosing unexpected size issues, always check the full parent chain for accumulated scale. Most engines allow you to read the object's "loss of scale" or world scale.

---

## Terms Used

- **Transform**: The component (or property set) on every object that stores its translation, rotation, and scale.
- **Translation**: A 3D vector describing how far to move the object from a reference point (its parent's origin).
- **Rotation**: A representation of orientation — how the object is turned relative to a reference orientation. Stored internally as a quaternion in most engines; exposed as Euler angles or axis-angle for editing.
- **Scale**: A 3D vector describing how much to stretch or shrink the object along each of its local axes.
- **TRS**: The shorthand for Translation + Rotation + Scale; the three components of a transform. Also refers to the application order: Scale first, Rotate second, Translate third.
- **Local space**: The coordinate system attached to an object's parent. Position, rotation, and scale in local space are expressed relative to that parent.
- **World space**: The coordinate system of the entire scene. A fixed origin and fixed axes. Every object ultimately has a position, rotation, and scale in world space that describes where it actually ends up on the scene stage.
- **Parent**: An object whose transform influences all of its children. Moving, rotating, or scaling a parent propagates to children automatically.
- **Child**: An object whose transform is expressed relative to its parent. The child's local transform combined with the parent's world transform gives the child's world transform.
- **Scene graph**: The tree structure of parent-child transform relationships that makes up a 3D scene. Also called a transform hierarchy.
- **Pivot point**: The point in an object's local space that sits at local (0, 0, 0). Rotation and scale happen around this point.
- **Forward vector**: The direction the object is currently facing, expressed in world space. Changes as the object rotates.
- **Right vector**: The direction to the object's local right side, in world space.
- **Up vector**: The direction out of the object's local top, in world space.
- **Basis**: The three unit vectors (forward/right/up, or X/Y/Z of local space) that collectively describe the orientation of local space relative to world space.
- **TransformPoint / to_global**: Engine function that converts a point from local space to world space, applying translation, rotation, and scale.
- **InverseTransformPoint / to_local**: Engine function that converts a point from world space back to local space.
- **TransformDirection**: Engine function that converts a direction vector from local space to world space, applying rotation (and scale) but not translation.
- **Non-uniform scale**: Scale where different axes have different values (e.g., (2, 1, 1)). Dangerous when combined with rotation in hierarchies, causing shear.
- **Shear**: A distortion effect where the shape of an object becomes tilted or slanted, often caused by non-uniform scale combined with rotation in a parent-child chain.
- **Orbit**: Moving in a circle around a point that is not the object's own pivot. Easily achieved by placing the pivot at the center of the orbit and offsetting the visible object as a child.

---

## Going Deeper

**Practice before moving on:**

- Build a simple solar system: a Sun object, an Earth child, a Moon grandchild. Rotate the Sun slowly, the Earth faster, and the Moon very fast. All three should orbit at the correct relative speeds and distances using only local-space offsets and rotations on each object. No trigonometry in code — the hierarchy does all the math.
- Build a robot arm: Shoulder → Upper Arm → Forearm → Hand → Fingertip. Rotate each joint individually. Observe how rotation at the shoulder propagates all the way to the fingertip. This is the foundational setup for all skeletal animation.
- Deliberately break things: give a parent non-uniform scale and put a rotated child under it. Look at the shearing effect. Then fix it by baking the scale.
- Practice the space conversion round-trip on three different objects in three different positions and rotations. Verify that `InverseTransformPoint(TransformPoint(p)) == p` always holds.
- Challenge: given the Arm at world position (3, 0, 2) rotated 45 degrees around Y, and the Hand at local position (2, 0, 0), calculate the Hand's world position by hand (using sin and cos of 45 degrees) and verify with the engine.

**Recommended reading:**

- Your engine's official documentation page on transforms and the scene hierarchy. Unity, Godot, and Unreal all have tutorial articles specifically on this topic that include interactive demonstrations.
- "3D Math Primer for Graphics and Game Development" by Dunn and Parberry — Chapter 3 (vectors) and Chapter 8 (transformations) are exactly relevant and written at the right level.

**Bridge to L05:**

Everything you have done in this lesson — the TRS order, the parent-child combination, converting points between spaces — has been described in words and intuition. But there is a single mathematical object that makes all of it one unified operation: the **matrix**.

A 4×4 matrix can encode a translation, rotation, and scale all at once. Multiplying two matrices together is exactly what "combining a parent's transform with a child's local transform" means in precise terms. Inverting a matrix is exactly what "converting from world space back to local space" means. The `TransformPoint` and `InverseTransformPoint` functions you just called are matrix multiplications under the hood.

In L05 you will learn how to read, build, and multiply these matrices — and when you do, everything from L04 will snap into place with mathematical clarity. The intuition you built here becomes equations; the equations become power. The hierarchy you built with drag-and-drop becomes something you can construct and manipulate in pure code, without a scene editor, for any purpose you can imagine.
