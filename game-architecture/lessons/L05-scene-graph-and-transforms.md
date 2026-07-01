# L05 — Worlds Within Worlds: Scene Graphs, Transforms, and Parenting

> **Space is always relative to something**: every position in a game is defined with respect to some parent frame — and understanding that chain is the key to building scenes that move, animate, and compose correctly.

**Tier:** Intermediate  ·  **Lesson handle:** Construct a parent-child transform hierarchy (e.g., a turret on a moving tank, a sword in a character's hand) so that moving the parent correctly moves children, and convert a point between local and world space on demand.

---

## Intuition

Imagine you are sitting in the passenger seat of a car. You have a coffee cup balanced on your knee. The cup is sitting still — relative to you. But relative to the road, it's moving at highway speed. And relative to the Sun, the whole car is hurtling through space at tens of thousands of kilometers per hour.

That's it. That's the whole idea. Every object in a game lives at some position *relative to its parent*. The parent might itself be relative to a grandparent. Eventually the chain ends at the root of the world, and only then do you get an absolute "world space" position.

A **scene graph** is just a tree that makes this chain explicit. Each node in the tree has a **transform** — a description of where it is, how it's rotated, and how big it is — *expressed relative to its parent*. When you move the car, every child of the car (the driver, the seats, the coffee cup) follows automatically, because their positions are defined in the car's frame, not the world's frame.

Think about a tank. The hull moves across the terrain. The turret sits on top of the hull; it can rotate left and right but it travels with the hull without any extra code. The barrel is a child of the turret; it can pitch up and down but it follows the turret's rotation. A muzzle flash particle system is a child of the barrel tip. A simple move of the tank's position and all four levels of hierarchy update instantly, for free, by virtue of the tree.

Without a scene graph you would have to manually recompute every child's world position every frame after moving any ancestor. With a scene graph, you just describe the *local* relationship once and let the system compose it for you.

---

## What's Actually Happening

### Transforms: The Three-Part Description of "Where and What"

A transform describes how to get from one space to another. It has three components:

- **Translation** (position): where is the origin of this frame, relative to its parent?
- **Rotation**: how is this frame tilted, relative to its parent?
- **Scale**: how large is one unit in this frame, relative to its parent?

In 2D, translation is a 2-vector `(x, y)`, rotation is a single angle, and scale is a 2-vector `(sx, sy)`. In 3D, translation is `(x, y, z)`, rotation is often represented as a quaternion or Euler angles, and scale is `(sx, sy, sz)`.

Engines typically store the transform as these three separate components (TRS) rather than as a raw matrix, because TRS is easy to author, edit, and interpolate. The matrix form is computed from TRS when needed.

### Matrices: How Transforms Compose

Under the hood, a transform is equivalent to a **4x4 matrix** (in 3D) that encodes all three components at once. The beauty of matrices is that composing two transforms — applying one after another — is just **matrix multiplication**:

```
world_matrix = parent_world_matrix * local_matrix
```

This single line is the engine of everything. If you know an object's local matrix (its TRS relative to its parent) and you know the parent's world matrix (the parent's accumulated transform from the root), multiplying them gives you the child's world matrix.

The local matrix `M_local` for a node encodes scale first, then rotation, then translation — in that order (SRT). Written out:

```
M_local = M_translation * M_rotation * M_scale
```

Order matters here. Scaling then rotating then translating is the standard convention. If you do it in a different order you get a different result — a common source of bugs.

### The Tree and Traversal

A scene graph is a **rooted tree**. The root node represents world space itself (identity transform — no translation, no rotation, no scale). Every other node is a descendant of the root.

To compute a node's **world matrix**, you walk from the root down to that node and multiply matrices along the way:

```
M_world(node) = M_world(parent) * M_local(node)
```

For the root, `M_world = identity`. For a child of the root, `M_world = M_local`. For a grandchild, `M_world = M_local(parent) * M_local(child)`. And so on.

In practice, engines compute this with a **depth-first traversal** of the tree every frame (or on-demand with dirty flags to avoid recomputing unchanged branches). Each node accumulates the world matrix from its parent and passes it down to its children.

```
procedure update_world_transforms(node, parent_world_matrix):
    node.world_matrix = parent_world_matrix * node.local_matrix
    for each child in node.children:
        update_world_transforms(child, node.world_matrix)

// Called once per frame from the root:
update_world_transforms(root, identity_matrix)
```

This traversal is why the scene graph can be powerful: one root movement ripples through the whole subtree automatically.

### Local Space vs. World Space

**Local space** (also called object space or model space) is the coordinate system of a node itself. When you say "the sword is at position (0, 1, 0) relative to the hand," that (0, 1, 0) is in the hand's local space.

**World space** is the single global coordinate system, rooted at the origin of your entire scene. When the physics engine asks "where is this bullet in the world?", it wants world space.

**Converting between them** is what the matrices are for:

- **Local to World**: multiply the local position by the node's world matrix.
- **World to Local**: multiply the world position by the *inverse* of the node's world matrix.

```
world_pos = node.world_matrix * local_pos
local_pos = inverse(node.world_matrix) * world_pos
```

In homogeneous coordinates (the standard in 3D graphics), positions are represented as 4-vectors with `w = 1` and directions as 4-vectors with `w = 0`. The `w` component is what makes translation work correctly in matrix form — a detail you can ignore until you hit a bug where directions are being incorrectly translated.

### Parent-Child Relationships in Practice

When you **parent** one node to another, you are saying: "this child's transform is expressed in the parent's local space." The typical parenting operation does two things:

1. Maintains the child's **world position** (so the child doesn't jump when parented).
2. Recomputes the child's **local transform** so that `parent_world * child_local = child_world`.

In pseudocode:

```
child.local_matrix = inverse(new_parent.world_matrix) * child.world_matrix
child.parent = new_parent
```

If you skip step 2 and just reassign the parent pointer, the child will appear to teleport because its old local coordinates are now interpreted in a different parent frame.

Conversely, when you **unparent** a node, you typically want to keep it where it is in world space:

```
child.local_matrix = child.world_matrix   // local is now world
child.parent = scene_root
```

### The Turret Example in Detail

Let's build the tank hierarchy explicitly:

```
World (root, identity)
  └── Tank (position: (10, 0, 0), rotation: 45° around Y)
        └── Turret (position: (0, 1.5, 0), rotation: 30° around Y — local to tank)
              └── Barrel (position: (0, 0, 2), rotation: -10° around X — pitched down)
                    └── MuzzlePoint (position: (0, 0, 1.5))
```

The tank is at world position (10, 0, 0), facing 45 degrees. The turret is 1.5 units above the tank's local origin — in tank space, that's the roof of the hull. In world space, where is the turret?

```
tank_world = translate(10, 0, 0) * rotateY(45°)
turret_world = tank_world * translate(0, 1.5, 0) * rotateY(30°)
```

The turret's world rotation is 45° + 30° = 75° around Y. Its world position is the tank's position plus (0, 1.5, 0) **rotated by the tank's orientation**. Because the tank is rotated 45°, that upward offset stays pointing "up" in the tank's frame, not in the world's "right" direction. The matrix multiplication handles all of this.

Now if you move the tank to (20, 0, 5) — one line of code — every descendant follows. The turret, barrel, and muzzle point all get new world matrices automatically on the next traversal, with no additional logic.

### Scale and Its Traps

Non-uniform scale (where `sx ≠ sy ≠ sz`) is the source of some of the nastiest transform bugs in game development. When a parent has non-uniform scale and a child has a rotation, the child's rotation appears sheared in world space. This is mathematically correct but visually wrong in most cases.

The rule of thumb: **avoid non-uniform scale on nodes that have children, especially children with rotations.** For stretching a mesh, apply the scale to the mesh itself (in modeling software) rather than to the scene graph node.

Also note that scale affects the **normal vectors** of a mesh differently than position vectors. Normals transform by the inverse-transpose of the upper-left 3x3 of the model matrix. Engines handle this automatically, but if you're writing a custom shader, it's a classic bug to forget it.

### Godot's Node Tree and Unity's Transform Hierarchy

In **Godot 4**, the entire game is a tree of `Node` objects. Spatial nodes (those with a position in the world) are `Node3D` (or `Node2D` for 2D). Each `Node3D` exposes:
- `position`, `rotation`, `scale` — local transform components
- `global_position`, `global_rotation`, `global_scale` — world-space equivalents
- `transform` — the local `Transform3D` (a 3x4 basis + origin)
- `global_transform` — the world-space `Transform3D`

Parenting is just adding a node as a child in the tree: `parent.add_child(child)`. Godot's `reparent(new_parent, keep_global_transform: bool)` handles the "don't teleport" problem automatically when the flag is true.

In **Unity**, every `GameObject` has a `Transform` component (you cannot remove it). Transforms form a hierarchy via `Transform.parent`, `Transform.SetParent(Transform parent, bool worldPositionStays)`. The `worldPositionStays: true` flag is the equivalent of Godot's `keep_global_transform`. Local properties are `localPosition`, `localRotation`, `localScale`. World-space properties are `position`, `rotation`. The world matrix is `transform.localToWorldMatrix` and its inverse is `transform.worldToLocalMatrix`.

In **Unreal Engine**, the equivalent is the `SceneComponent` hierarchy. Each Actor has a root `SceneComponent`, and you can nest `SceneComponent`s (including `StaticMeshComponent`, `SkeletalMeshComponent`, etc.) to build the transform hierarchy. `AttachToComponent` with appropriate `EAttachmentRule` values controls whether local or world transform is preserved on attachment.

### Dirty Flags and Caching

Recomputing world matrices for every node every frame is fast for small hierarchies but expensive for large ones. Most engines use a **dirty flag** per node: when a node's local transform changes, it marks itself and all its descendants as "dirty." On the next frame (or the next time a world transform is queried), the engine recomputes only the dirty nodes using the depth-first traversal.

This means: setting `local_position` on a node deep in a tree is cheap (just set a flag). Reading `global_position` is the operation that triggers computation, and it's lazy by default. This is why you sometimes see engines warn against reading `global_transform` in a tight loop — each read might trigger a recompute.

### Scene Instancing and Prefabs

A **prefab** (Unity) or **packed scene** (Godot) is a saved sub-tree of the scene graph that can be instantiated multiple times. Each instance has its own transform hierarchy, starting from its local root. Changes to the prefab asset propagate to all instances (in Unity, unless the instance has overrides; in Godot, unless a property is explicitly changed on the instance).

This is the scene graph's answer to the question "how do I place fifty identical crates in the world?" Each crate is an instance of the same prefab. The crate prefab might itself have a complex hierarchy: body node, lid node with a hinge, lock component, etc. All of that internal hierarchy is replicated per instance but the internal structure is defined once.

Instancing also applies to the transform system: a prefab's root node is always instanced with an identity local transform relative to wherever you place it. If you place the crate at (5, 0, 3) in the world, its root gets that local transform relative to whatever parent you place it under.

### Using the Scene Graph for Culling

The scene graph's tree structure is useful beyond just transforms. Because a subtree is spatially related (children are geometrically close to or part of their parent), you can prune entire subtrees from rendering when the parent is offscreen. This is called **hierarchical frustum culling**: if the bounding volume of a parent node is entirely outside the camera's frustum, there is no need to test any of its children.

This is one reason why grouping objects into logical parent nodes (even if the parent itself has no mesh) is good practice. An empty parent node that groups "all buildings in city block A" lets you cull the entire block with one test.

---

## The Workflow (copy this)

Use this procedure whenever you need to set up a parent-child transform relationship:

1. **Identify the hierarchy.** Draw it on paper if needed. Who is the root? Who are the children? Who are the grandchildren? The rule: the thing that "carries" others is the parent.

2. **Create all nodes with placeholder local transforms.** Start with identity (zero translation, zero rotation, unit scale) for every node. Confirm the tree structure is correct before adding any offsets.

3. **Set local transforms to express each child's *resting position* relative to its parent.** A sword in a hand: the hand is the parent, the sword's local position is the offset from the hand's origin (usually a hand bone or an "attachment point" socket). The sword's local rotation is whatever orientation makes it look held correctly in the hand's local frame.

4. **Move the parent, observe the children.** At this stage, do not touch the children's local transforms. Move or rotate only the parent. Confirm visually that children follow.

5. **Verify world-space positions.** Pick a point on a child (e.g., the sword tip). Compute its world position by hand: `child_world_matrix * tip_in_local_space`. Compare against what the engine reports. They should match.

6. **Convert coordinates as needed.** If you need to fire a bullet from the muzzle, get the muzzle point's world position and world forward direction. Use `muzzle.global_position` (Godot) or `muzzle.position` (Unity). If you need to know where a world-space hit point is in the sword's local space (e.g., to look up a damage zone on the blade), use `inverse(sword_world_matrix) * hit_world_pos`.

7. **Handle dynamic reparenting carefully.** If you need to pick up and drop objects (e.g., picking up the sword from the ground), use the engine's "keep world transform" option when reparenting. Otherwise the sword will teleport to an unexpected position.

8. **Test edge cases:** parent at origin, parent rotated 90°, parent scaled non-uniformly. Confirm the child's world position is exactly what you expect in all cases.

---

## Produce the Artifact

Work through this exercise. When you can do it fluently, you own the lesson handle.

### Setup

Imagine a 2D scene (simpler math, same concepts):

- **Tank** is at world position `(10, 5)`, rotated `30°` clockwise.
- **Turret** is a child of Tank at local position `(0, 2)` (2 units "up" in Tank's local frame), rotated `45°` clockwise relative to Tank.
- **Cannon** is a child of Turret at local position `(3, 0)` (3 units "right" in Turret's local frame), no local rotation.

All scales are uniform `1.0`.

### Step 1: Build the local matrices

In 2D, a TRS matrix for angle `θ` (clockwise, in standard screen coordinates where Y goes down), translation `(tx, ty)`, uniform scale `s` is:

```
M = | s*cos(θ)   s*sin(θ)   tx |
    | -s*sin(θ)  s*cos(θ)   ty |
    | 0          0          1  |
```

For Tank (θ=30°, tx=10, ty=5, s=1):
```
cos(30°) ≈ 0.866,  sin(30°) = 0.5

M_tank = | 0.866   0.5   10 |
         | -0.5   0.866   5 |
         | 0       0      1 |
```

For Turret, local to Tank (θ=45°, tx=0, ty=2, s=1):
```
cos(45°) ≈ 0.707,  sin(45°) ≈ 0.707

M_turret_local = | 0.707   0.707   0 |
                 | -0.707  0.707   2 |
                 | 0       0       1 |
```

For Cannon, local to Turret (θ=0°, tx=3, ty=0, s=1):
```
M_cannon_local = | 1   0   3 |
                 | 0   1   0 |
                 | 0   0   1 |
```

### Step 2: Compute world matrices

```
M_turret_world = M_tank * M_turret_local
M_cannon_world = M_turret_world * M_cannon_local
```

Compute `M_turret_world` (matrix multiply; row i, column j of result = dot of row i of left with column j of right):

```
M_turret_world[row0] = (0.866*0.707 + 0.5*(-0.707) + 0,
                        0.866*0.707 + 0.5*0.707 + 0,
                        0.866*0 + 0.5*2 + 10)
                     = (0.612 - 0.354, 0.612 + 0.354, 1.0 + 10)
                     = (0.259, 0.966, 11.0)

M_turret_world[row1] = (-0.5*0.707 + 0.866*(-0.707),
                        -0.5*0.707 + 0.866*0.707,
                        -0.5*0 + 0.866*2 + 5)
                     = (-0.354 - 0.612, -0.354 + 0.612, 1.732 + 5)
                     = (-0.966, 0.259, 6.732)

M_turret_world = | 0.259   0.966   11.0   |
                 | -0.966  0.259   6.732  |
                 | 0       0       1      |
```

The turret's world rotation is 30° + 45° = 75°. Check: `cos(75°) ≈ 0.259`, `sin(75°) ≈ 0.966`. Correct.

Now `M_cannon_world = M_turret_world * M_cannon_local`. Since `M_cannon_local` is just a translation by (3, 0):

```
cannon_world_pos = M_turret_world * (3, 0, 1)^T
                 = (0.259*3 + 0.966*0 + 11.0,
                    -0.966*3 + 0.259*0 + 6.732)
                 = (0.777 + 11.0, -2.898 + 6.732)
                 = (11.777, 3.834)
```

The cannon's world position is approximately `(11.78, 3.83)`. The cannon's world rotation is still 75° (same as turret, since cannon has zero local rotation).

### Step 3: Convert a point from world to local

Suppose a shell hits world position `(12, 4)`. Where is that in the cannon's local space?

```
local_pos = inverse(M_cannon_world) * (12, 4, 1)^T
```

For a pure rotation + translation matrix, the inverse is:
```
inverse(M) = | R^T   -R^T * t |
             | 0      1       |
```
where `R^T` is the transpose of the rotation part and `t` is the translation.

```
R_cannon_world = | 0.259   0.966 |
                 | -0.966  0.259 |

R^T = | 0.259  -0.966 |
      | 0.966   0.259 |

t = (11.777, 3.834)

-R^T * t = -(0.259*11.777 + (-0.966)*3.834,
              0.966*11.777 + 0.259*3.834)
          = -(3.050 - 3.703,  11.376 + 0.993)
          = -(-0.653, 12.369)
          = (0.653, -12.369)
```

So:
```
local_pos = R^T * (12 - 11.777, 4 - 3.834)
           = R^T * (0.223, 0.166)
           = (0.259*0.223 + (-0.966)*0.166,
              0.966*0.223 + 0.259*0.166)
           = (0.058 - 0.160,  0.215 + 0.043)
           = (-0.102, 0.258)
```

The hit point in cannon local space is approximately `(-0.10, 0.26)`. Since the cannon is 3 units long (from (0,0) to (3,0) in local), a hit at local x ≈ -0.10 is just behind the cannon's base. Plausible for a grazing shot.

You have just done the full loop: built a hierarchy, computed world positions from local ones, and converted world positions back to local. This is exactly what engines do internally, thousands of times per frame.

---

## Pitfalls

1. **Forgetting to preserve world position when reparenting.**
   You parent the sword to the hand, but you forget the "keep world transform" flag. The sword teleports to a position relative to the hand as if its old local coordinates were relative to the hand — usually resulting in the sword flying off to some bizarre location.
   *Fix:* Always use `SetParent(newParent, worldPositionStays: true)` (Unity) or `reparent(new_parent, true)` (Godot) when you are attaching an already-placed object to a new parent. Only skip this if you explicitly want the local coordinates to be reinterpreted in the new parent's frame.

2. **Applying non-uniform scale to a parent with rotating children.**
   You scale a character's body on the X axis to make them look squashed. Now the character's sword appears sheared and weird. The math is correct but the visual result is broken.
   *Fix:* Apply non-uniform scale to meshes in the modelling tool, not to scene graph nodes that have children. If you must scale at runtime, apply it to a leaf node (the mesh node itself) rather than an ancestor.

3. **Mixing up local and world space in code.**
   You call `get_node("Hand").position` thinking you're getting the world position, but you're getting the hand's local position relative to the character node. You use this to spawn a particle effect and it appears at the wrong location.
   *Fix:* Always be explicit. Use `global_position` / `global_transform` (Godot) or `transform.position` / `transform.localPosition` (Unity). The shorter-named property is often the one that surprises you — learn which one is local and which is world in your engine.

4. **Applying rotation in the wrong order.**
   You want to rotate an object around world Y, then around local X. You apply the matrices in the wrong order and get gimbal-lock-adjacent weirdness.
   *Fix:* Understand that `parent * child` means "first apply child, then apply parent in that frame." If you need to compose rotations, think about which frame each rotation is expressed in. Use quaternion composition (`q_world * q_local`) deliberately.

5. **Accumulating floating-point drift in long chains.**
   You have a 20-level deep hierarchy. After many frames of tiny updates, the accumulated world matrix has drifted, and a child object that should be at a clean integer position is at something like (4.9999998, 3.0000001).
   *Fix:* For gameplay logic, snap to integers or clean values where precision matters. For rendering, the drift is usually invisible. For very long-running simulations (e.g., a space game with enormous coordinates), consider origin rebasing: periodically shift the entire world so the player is always near the origin.

6. **Traversing the scene graph by string path in hot code.**
   You call `get_node("Body/Torso/Arm/Hand/Sword")` every frame to get the sword's position. String parsing and tree traversal are slow when done thousands of times per frame.
   *Fix:* Cache the node reference at setup time (`@onready var sword = $Body/Torso/Arm/Hand/Sword` in Godot, or `sword = transform.Find(...)` in Unity's `Start()`). The traversal happens once; every subsequent frame you use the cached reference.

7. **Deleting a parent and expecting children to survive.**
   You remove the "Hand" node to switch to a different hand mesh. The sword, which was a child of Hand, is also deleted.
   *Fix:* Before deleting a parent, reparent any children you want to keep. Engines provide utilities for this, or you can iterate `parent.children` and call `reparent` or `SetParent` on each before deleting.

---

## Terms Used

- **Scene graph**: A tree data structure where each node represents an object in the scene. Edges represent parent-child spatial relationships. The root represents world space.

- **Transform**: A description of an object's position, rotation, and scale relative to its parent (local transform) or relative to the world (world transform).

- **Local space** (object space, model space): The coordinate frame of a specific node. Coordinates are relative to that node's own origin and axes.

- **World space**: The single global coordinate frame. All transforms ultimately chain back to this.

- **Translation**: The position component of a transform — a vector describing the offset from parent origin to child origin.

- **Rotation**: The orientation component — in 2D, a single angle; in 3D, typically a quaternion or Euler angles.

- **Scale**: The size component — how much one unit in the child's local space corresponds to in the parent's space. Uniform scale is a single scalar; non-uniform scale is a per-axis vector.

- **TRS**: Translation-Rotation-Scale. The three components of a transform, stored separately for ease of authoring and interpolation.

- **Matrix (4x4)**: A compact mathematical representation that encodes all three TRS components in one object. Matrix multiplication composes two transforms. A 4x4 matrix is used in 3D (4x3 matrices are also common as an optimization when scale is uniform).

- **Homogeneous coordinates**: A 4-component representation of 3D points (w=1) and directions (w=0) that allows translation to be encoded as a matrix multiply. The fourth component `w` makes the math work out cleanly.

- **Matrix concatenation / composition**: Multiplying two transform matrices to produce a single matrix that applies both transforms in sequence. `M_parent * M_local` gives the world matrix of a child.

- **Depth-first traversal**: Walking a tree by visiting a node, then recursively visiting all its children, before moving to siblings. Used to propagate world transforms down the hierarchy.

- **Dirty flag**: A boolean per node indicating its cached world matrix is stale and needs recomputation. Set when local transform changes; cleared after recomputation.

- **Parenting**: Assigning one node as the spatial parent of another. The child's local transform is now expressed in the parent's coordinate frame.

- **Reparenting**: Moving a node from one parent to another. Usually done while preserving the node's world position by recomputing its local transform.

- **Prefab / Packed Scene**: A reusable, saved sub-tree of the scene graph that can be instantiated multiple times, each with its own independent transform hierarchy.

- **Frustum culling**: Skipping the rendering of objects outside the camera's view volume. Hierarchical frustum culling tests parent bounding volumes first and skips entire subtrees.

- **World matrix** (global transform): The full accumulated transform from the root to a given node. Encodes where the node actually is in the world.

- **Inverse transform**: The matrix that undoes a given transform. Used to convert from world space to local space. For pure rotation+translation matrices, the inverse is cheap to compute (transpose the rotation, negate the translated origin).

- **Normal vector**: A vector perpendicular to a surface, used in lighting calculations. Transforms differently from position vectors — by the inverse-transpose of the model matrix.

- **Attachment point / Socket**: A named child node (often an empty node with no mesh) placed at a specific location on a character (e.g., "right hand grip") so that items can be parented to it with predictable offsets.

- **Origin rebasing**: The technique of shifting the entire scene so the camera or player stays near the world origin, preventing floating-point precision loss in games with very large coordinate spaces.

---

## Going Deeper

**Practice before moving on:**

1. Build the tank-turret-barrel hierarchy in your engine of choice. Verify that moving the tank moves all children. Verify that rotating the turret does not move the barrel in world space (it only rotates it). Verify that pitching the barrel does not move the turret.

2. Add an attachment socket to the barrel tip. Spawn a particle effect at the socket's world position when firing. Confirm the particles always appear at the correct world-space location regardless of the tank's position and orientation.

3. Practice the world-to-local conversion: place a sphere at a known world position, compute by hand where that should be in the turret's local space, then verify against what your engine reports for `to_local(world_pos)` (Godot) or `InverseTransformPoint(worldPos)` (Unity).

4. Try non-uniform scale on the tank and observe the distortion on children with rotations. Undo it. Remember the lesson.

5. Write a tiny standalone program (not a game engine — just language-level code) that implements a two-level parent-child transform tree using 3x3 matrices in 2D. Compute the world position of a grandchild by matrix multiplication. This forces you to own the math, not just the API.

**Further reading:**

- *3D Math Primer for Graphics and Game Development* (Dunn & Parberry) — Chapters on matrices and hierarchy are the canonical ground-level treatment.
- Game engine documentation: Unity's Transform docs, Godot's `Node3D` docs, Unreal's `SceneComponent` docs. Read them side by side to see that the concept is identical even though the API names differ.
- The chapter on scene graphs in *Game Engine Architecture* (Jason Gregory) covers dirty flags, update ordering, and the relationship between the scene graph and the renderer in production engines.

---

At this point you can build spatial hierarchies and reason about transforms fluently. You understand how data — positions, rotations, scales — flows *structurally* through the scene graph. The next rung asks: how do you make *events* and *state changes* flow through a game without everything being tightly coupled to everything else?

When the tank fires, something needs to know to play a sound, update the HUD ammo count, vibrate the controller, and trigger an animation — and the gun itself should not need a direct reference to all of those systems. That problem, and its elegant solution, is what **L06 — Letting Go: Decoupling with Events and Messaging** is about.
