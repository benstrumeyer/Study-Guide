# L04 — Building a World in the Editor

> **The editor is the game engine's cockpit**: every object you place, every property you tweak, every camera angle you lock down happens here before a single line of script runs.

**Tier:** Novice  ·  **Lesson handle:** Walk through composing a simple scene — ground, a player, a camera — using editor concepts that map cleanly across Unity, Unreal, and Godot.

---

## Intuition

Picture an old-school theatre set designer. Before opening night, she walks onto an empty wooden stage and starts placing things: a painted backdrop that looks like a forest, a few plastic trees, a spotlight rigged overhead, a trapdoor in the floor for the villain's dramatic entrance. None of it is "real" forest. It is a carefully arranged collection of props and lights that, viewed from the audience's seat, creates the illusion of a world.

A game editor is that same stage — but digital. The empty stage is your **scene** (or **level**, depending on which engine you are in). Every prop you place — a floor mesh, a character capsule, a camera — is an **entity** (a GameObject, an Actor, or a Node). The spotlight rig is a light component. The trapdoor is a trigger volume with a script attached. And the **audience's seat** is the Game view or the Play-In-Editor window: the exact perspective your players will experience.

Before you learned to read music, every song sounded like magic. Once you understood that a song is just a structured arrangement of notes, rhythm, and dynamics, you stopped being mystified and started being able to *play*. The editor works the same way. Once you see it as an arrangement tool — not a magic box — you are in control.

The good news: Unity, Unreal, and Godot all follow the same mental model. They have different names for the panels, and slightly different philosophies about what the core entity is, but the spatial choreography — place a thing, configure it, play the result, adjust — is identical across all three. Learn the model once. Map the vocabulary per engine. You are then fluent in three studios.

---

## What's Actually Happening

### The Three-Panel Layout

Every major game editor organizes itself around the same three zones. Memorize the function, not the label.

**Zone 1 — The Viewport.** This is the large central canvas where you see your scene in 3D (or 2D). You navigate it like a virtual camera: hold the right mouse button and drag to look around, use scroll to zoom, hold the middle mouse button to pan. In Unity this window is called the **Scene view**. In Unreal it is the **Level Viewport**. In Godot it is simply the **3D Viewport** (or 2D Viewport for 2D projects). They all feel nearly identical to navigate. The viewport shows a **world-space representation** of everything currently in the scene — every mesh, every light, every invisible collision volume — rendered in an unlit or partially-lit "editor mode" so you can see what you are working with without being fooled by final lighting.

**Zone 2 — The Hierarchy (or Tree).** A text-based list of every entity currently in the scene, arranged as a tree. Parent entities sit above child entities with indentation. Clicking an entry in this list selects the corresponding object in the viewport, and vice versa. Unity calls this the **Hierarchy** panel. Unreal calls it the **World Outliner**. Godot calls it the **Scene Tree** (or, in the tab, simply the **Scene** panel). This panel is your map. When a scene grows to hundreds of objects, the viewport becomes a crowded jumble; the hierarchy is how you navigate precisely.

**Zone 3 — The Inspector (or Details).** When you select an entity, this panel fills with every configurable property of that entity: its position, rotation, scale; the settings of each attached component; scripts and their exposed variables. Unity calls this the **Inspector**. Unreal calls it the **Details** panel. Godot calls it the **Inspector** as well. The workflow is always the same: select something in the hierarchy or viewport, then configure it in the inspector. This panel is how you tune, not how you place.

Most editors also add a **Project/Assets panel** — a file browser for all the art, audio, and scripts in your project — and a **Console/Output** panel for errors and log messages. Those matter enormously but are secondary to the three zones above for scene composition work.

### GameObjects, Actors, and Nodes — The Core Entity

Here is where the engines diverge most visibly in vocabulary, though the underlying idea is almost identical: *a scene is a collection of entities, and each entity is built from modular pieces*.

**Unity: GameObject + Components.** In Unity, the atomic thing you place in a scene is a **GameObject** (commonly abbreviated "GO"). By itself, a fresh GameObject is just a name and a **Transform** — a position, rotation, and scale in 3D space. It does nothing on its own. You add capabilities by attaching **Components**: a MeshRenderer component makes it visible, a Collider component makes it solid, a Rigidbody component makes it obey physics, a Camera component makes it output a view. The set of components on a GameObject defines what it is. A "player" might be a GameObject with a CapsuleCollider, a Rigidbody, a MeshRenderer, and a custom PlayerController script component.

**Unreal Engine: Actor + Components.** Unreal's foundational entity is the **Actor**. Like a Unity GameObject, an Actor is a container for components. The critical difference is that many common Actors already come pre-built with a default component setup: a **StaticMeshActor** wraps a mesh component for static scenery; a **Pawn** or **Character** is the built-in parent class for player-controlled or AI-controlled entities (it ships with a movement component and a capsule collider already attached). The **CameraActor** is an Actor with a camera component attached. So in Unreal you spend less time assembling components from scratch and more time choosing the right pre-built Actor type to start from, then customizing it.

**Godot: Node tree.** Godot's philosophy is the most distinctive. Its atomic building block is the **Node**. Unlike Unity's GameObject (a generic container) or Unreal's Actor (a container with more built-in opinions), Godot's Node types are much more granular — there is a Node3D for any 3D spatial thing, a MeshInstance3D specifically for rendering a mesh, a Camera3D for camera output, a CharacterBody3D for physics-driven characters, a DirectionalLight3D for sun-like lighting. Instead of attaching "components" to a generic object, you build a **tree of nodes**, where parent nodes govern or coordinate their children. A player entity in Godot is a small sub-tree: a CharacterBody3D at the root (which handles movement and collision), with a MeshInstance3D as a child (to display the model), a CollisionShape3D as another child (to define the hitbox), and perhaps a Camera3D as a further child (if the camera follows the player and you want it parented to them). This tree-of-nodes model is powerful because it composes naturally: you save a whole sub-tree as a **Scene** (`.tscn` file) and then **instance** that scene anywhere in another scene, the same way you would use a prefab.

### Scenes and Levels — The Container

The scene or level is the saved state of your hierarchy. When you open Unity, you open a **Scene** file (`.unity`). When you open Unreal, you open a **Level** file (`.umap`). When you open Godot, you open a **Scene** file (`.tscn`). They are all the same idea: a serialized snapshot of which entities exist, where they are, and what their properties are. Press play and the engine loads that snapshot, initializes all the scripts, and starts simulating.

One notable Godot nuance: in Godot, a "scene" can be as small as a single reusable prop or as large as the entire game world. You can have a Scene that is just a coin pickup, and you instance it fifty times inside your Main Scene. Unity has the analogous concept of a **Prefab** — a template for a GameObject subtree that you can drop into any scene. Unreal has **Blueprints** (which serve as class templates) and also the concept of **Level instances** for nesting. The names differ; the motivation (reuse) is the same.

### Play Mode — Running Without Building

One of the editor's most practical superpowers is **Play Mode** (Unity), **Play In Editor / PIE** (Unreal), or simply hitting the **Play** button (Godot). Instead of building and launching a standalone executable, you press one button and the editor transitions into a live simulation of the game, right there in the editor window. You can move your camera around, interact with the game, and then stop — whereupon the scene snaps back to exactly the state it was in before you hit play. Any edits you make *while in play mode* are discarded when you stop (in Unity; Godot and Unreal behave similarly). This is intentional: play mode is for testing, not for authoring. The "undo play-mode changes" behavior trips up every newcomer at least once — you spend five minutes perfectly positioning a crate during a test run, then stop play mode and watch it snap back to its original spot. The lesson sticks.

### Transform — The Universal Language

Regardless of engine, every spatial entity has a **Transform**: three numbers for position (X, Y, Z), three for rotation (Euler angles or quaternion under the hood), and three for scale. This is universal across all three engines, down to the same panel layout in the inspector. The difference is the coordinate conventions: Unity uses a **left-handed** coordinate system where Y is up and Z points away from you. Unreal uses a **left-handed** system where Z is up and X points forward. Godot (since version 4) uses a **right-handed** system where Y is up. These differences matter when you read numbers off the transform — a "forward" move in Unity increments Z, in Unreal it increments X, in Godot it also increments -Z (because the camera's forward is -Z in a right-handed system). Do not memorize this right now; just know the mismatch exists so that when numbers feel wrong, you know where to look.

```json
// Conceptual shape of a Transform, as it appears in an Inspector/Details panel
{
  "position": { "x": 0.0, "y": 1.0, "z": -5.0 },
  "rotation": { "x": 20.0, "y": 0.0, "z": 0.0 },
  "scale":    { "x": 1.0, "y": 1.0, "z": 1.0 }
}
```

### The Cross-Engine Naming Map

Internalize this table. Once you own it, switching editors is just vocabulary.

| Concept | Unity | Unreal Engine | Godot |
|---|---|---|---|
| The editable world container | Scene (`.unity`) | Level (`.umap`) | Scene (`.tscn`) |
| The fundamental entity | GameObject | Actor | Node |
| How capabilities attach | Components | Components | Child Nodes (or built-in properties) |
| Reusable entity template | Prefab | Blueprint class | Packed Scene / instanced Scene |
| Hierarchy panel | Hierarchy | World Outliner | Scene Tree |
| Properties panel | Inspector | Details | Inspector |
| Live test run | Play Mode | Play In Editor (PIE) | Run Scene |
| Default camera | Camera component on a GO | CameraActor (or Pawn's camera) | Camera3D node |
| Coordinates: up axis | Y | Z | Y |

---

## The Workflow (copy this)

The following procedure is engine-agnostic in intent and annotated with the per-engine steps. Run through it mentally for whichever engine you are currently using, and it will work.

**Step 1 — Open or create a new scene.**
- Unity: `File → New Scene`, choose a template (Basic / Standard 3D), save immediately with `Ctrl+S`.
- Unreal: `File → New Level`, choose "Empty Level" to start clean; save the level.
- Godot: Open the project, click the **+** tab at the top or `Scene → New Scene`; add a Node3D as the root node and save the scene.

**Step 2 — Create the ground.**
You need a flat surface so objects don't float in the void.
- Unity: In the Hierarchy, right-click → `3D Object → Plane`. This creates a 10×10-unit plane centered at the origin. Rename it "Ground" in the Inspector.
- Unreal: In the main toolbar, open `Create` (the cube icon) → `Shapes → Plane`, or drag a plane from the Content Browser. Alternatively, from the Content Drawer select a StaticMesh and drag it into the viewport.
- Godot: In the Scene Tree, add a new child node: right-click the root → `Add Child Node` → choose `MeshInstance3D`. In its Inspector, set the Mesh property to a new `PlaneMesh`. Then add a `StaticBody3D` sibling or parent with a `CollisionShape3D` child (using a BoxShape or PlaneShape) so the ground is physically solid.

In all three engines, check the transform: position should be at origin (0, 0, 0), scale at 1.

**Step 3 — Create a player placeholder.**
You are not scripting yet. A visual placeholder — a capsule shape — is enough to ground the concept.
- Unity: Hierarchy → right-click → `3D Object → Capsule`. Name it "Player". Move it upward (Y = 1) so it sits on the ground.
- Unreal: In the Place Actors panel or the `Create` menu, drag a Capsule shape into the level. Or use a `Cylinder` shape for visual stand-in purposes. Set its Z position so it rests on the ground plane.
- Godot: Add a `CharacterBody3D` node as a child of the root. Then add a `MeshInstance3D` as its child (set Mesh to `CapsuleMesh`), and a `CollisionShape3D` as another child (set Shape to `CapsuleShape3D`). Position the CharacterBody3D so it sits above the plane (Y ≈ 1).

**Step 4 — Check (or create) the camera.**
- Unity: A **Main Camera** is already present in the default scene template. Select it, use the transform to position it behind and above the player placeholder — something like position (0, 5, -10), rotation X = 20 degrees.
- Unreal: The level viewport is your editor camera, not a placed camera. To define the player's in-game view, either set the Player Start's default camera (the default character's SpringArmComponent + CameraComponent), or drag a `CameraActor` into the level and tag it as the active view.
- Godot: Add a `Camera3D` node. You may parent it directly to the scene root, or parent it to the CharacterBody3D if you want it to follow the player. Set its position to (0, 5, -10) and rotate it slightly down (X rotation ≈ -20 degrees).

**Step 5 — Add a light.**
A scene with no light is black.
- Unity: A **Directional Light** is included in the default scene template. If yours is missing: Hierarchy → right-click → `Light → Directional Light`.
- Unreal: A new empty level has no light. Drag a **Directional Light** from the Place Actors panel into the scene. Also add a **Sky Atmosphere** and **Sky Light** for a basic sky, or use the `Sun and Sky` preset from the Create menu.
- Godot: Add a `DirectionalLight3D` node to the scene root. Rotate it to angle downward (X rotation around -45 degrees). For ambient light, add a `WorldEnvironment` node with an `Environment` resource.

**Step 6 — Press play. Observe.**
- Unity: Press the **▶ Play** button at the top center of the editor. The Game view becomes active. You will see the scene from the Main Camera's perspective, static and uncontrolled (no scripts yet). Press ▶ again to stop.
- Unreal: Press the **▶ Play** button (or `Alt+P`). PIE launches the level in a viewport window. Press `Escape` or the Stop button to exit.
- Godot: Press **▶ (Run Scene)** or `F6` to run the current scene. You will see the Camera3D's perspective. Press the Stop button or close the window to exit.

**Step 7 — Name and organise.**
Good hygiene now saves hours later. Use the hierarchy to group related objects. In Unity and Unreal, you can create empty parent objects (or empty Actors/Folders) and drag child objects into them to create logical groups: an "Environment" group for the ground and props, a "Player" group for the character, a "Cameras" group. In Godot this is natural — your node tree is already the organization.

---

## Produce the Artifact

The lesson handle is: *Walk through composing a simple scene — ground, a player, a camera — using editor concepts that map cleanly across Unity, Unreal, and Godot.*

To demonstrate mastery of this rung, you should be able to do the following without notes, in any of the three engines, and then explain each decision using the cross-engine vocabulary:

1. Open the engine of your choice. Create a new scene or level.
2. Add a ground plane. Confirm it is at the origin. Verify in the hierarchy that it appears as an entity.
3. Add a player placeholder (capsule or equivalent). Position it so it sits on the ground — meaning its Y position (Unity/Godot) or Z position (Unreal) is roughly equal to half its height.
4. Confirm a camera is present and pointing at the scene. Position it behind the player.
5. Confirm a directional light is in the scene.
6. Hit play. Describe aloud what the game view is showing you and why.
7. Stop play mode. Observe that no changes you made during play were kept.
8. For the same composition, say what you would rename each panel and entity type if you were describing it in each of the other two engines. For example: "In Unity, the list of objects is the Hierarchy. In Unreal, the same panel is the World Outliner. In Godot, it is the Scene Tree."

If you can do all eight steps fluently, you own this rung. If any step required you to search for "how do I add a light in ____," make a note of that specific gap and repeat the exercise without looking it up.

A stronger version of the check: do the whole procedure in all three engines in one sitting, back to back. The repetition locks in the vocabulary mapping in a way that reading alone cannot.

---

## Pitfalls

**1. Making edits in Play Mode and expecting them to persist.**
This trips up nearly every beginner. You press play, move the player to a better spot, tweak a color, and then stop — and everything reverts.
*Fix:* Treat play mode as read-only for authoring. Stop play mode first, then make edits. If you find yourself wanting to preserve a change you made during play, write it down, stop, re-apply it in edit mode. Some editors (Unity) offer a "copy component values" workflow to extract play-mode state, but it is fiddly and not worth relying on.

**2. Forgetting to add a collision shape to the ground in Godot.**
A MeshInstance3D is purely visual. Without a StaticBody3D with a CollisionShape3D, the ground is a hologram — objects fall straight through it.
*Fix:* In Godot, any physical surface needs a physics body node (`StaticBody3D` for immovable objects, `RigidBody3D` for dynamic, `CharacterBody3D` for player-controlled) plus a `CollisionShape3D` child that defines the solid boundary. The mesh and the collision shape are always separate concerns in Godot.

**3. Confusing the Scene view and the Game view in Unity.**
Unity has two separate viewports: the **Scene view** (editor camera, freely navigatable) and the **Game view** (what the in-game camera sees). Beginners often reposition objects in the Scene view while staring at the Game view and wonder why nothing changes visually — or the reverse.
*Fix:* Check which tab is active. The Game view only reflects what the Camera component renders. The Scene view always shows you the world from your editor perspective. When composing, work in the Scene view; when evaluating how players will see it, preview in the Game view.

**4. Setting the player placeholder exactly at Y = 0 and having it clip through the ground.**
The ground plane is centered at Y = 0. If your capsule's center is also at Y = 0, exactly half the capsule is underground.
*Fix:* The capsule should be positioned at Y = (capsule height / 2). For a default Unity Capsule (height 2 units), Y = 1. For Godot with a CapsuleMesh (default height 2), position the CharacterBody3D at Y = 1.

**5. Losing track of the hierarchy after creating many objects with generic names.**
When your hierarchy reads "Sphere", "Sphere (1)", "Sphere (2)", "Cube", "Cube (3)", you will spend more time hunting for the right object than composing the scene.
*Fix:* Name every object the moment you create it. Use descriptive names: "Ground_Plane", "Player_Capsule", "Sun_Light". It takes three seconds and saves three minutes per session.

**6. In Unreal, forgetting that an empty level has no light and wondering why the scene is black.**
Unreal's Empty Level template ships with nothing — truly nothing. No camera, no light, no sky.
*Fix:* Either start from a template that includes basic lighting (Unreal offers a "Basic" template with a sky and directional light), or manually add a Directional Light, Sky Light, and Sky Atmosphere from the Place Actors panel as your very first steps in any new empty level.

**7. Assuming the cross-engine vocabulary is one-to-one when there are real differences.**
The naming map is extremely useful but slightly imprecise. Godot's node tree is more composable than Unity's component system in specific ways (scenes-within-scenes, signal propagation). Unreal's Blueprint system blends the "template" concept with the "script" concept in a way that has no direct Unity or Godot equivalent.
*Fix:* Use the naming map as a first-pass mental scaffold, not a perfect translation. As you progress up the ladder, you will learn where the analogies break down and why those differences matter.

---

## Terms Used

- **Actor** — Unreal Engine's fundamental entity; a container for components that can be placed in a level.
- **Camera3D** — Godot's node type that defines a rendered viewpoint in a 3D scene.
- **CameraActor** — Unreal's pre-built Actor type wrapping a camera component.
- **CharacterBody3D** — Godot's node for physics-driven, script-controlled characters (replaces KinematicBody from Godot 3).
- **CollisionShape3D** — Godot node defining the physical boundary of an object; required alongside a physics body for solidity.
- **Component** — A modular piece of functionality attached to a Unity GameObject or Unreal Actor (e.g., a MeshRenderer, a Rigidbody).
- **Details panel** — Unreal Engine's per-entity properties panel (equivalent to Unity's Inspector).
- **Directional Light** — A light type that simulates a distant source (like the sun): parallel rays, infinite reach, no falloff.
- **Game view** — Unity's panel showing the rendered output from the active Camera component; what the player will see.
- **GameObject** — Unity's fundamental entity; a container for components plus a Transform.
- **Hierarchy** — Unity's panel listing all entities in the current scene as a tree.
- **Inspector** — Unity's (and Godot's) per-entity properties panel; shows and edits all component/node settings.
- **Level** — Unreal's term for a saved scene (`.umap` file).
- **MeshInstance3D** — Godot node that renders a 3D mesh; purely visual, no physics.
- **Node** — Godot's fundamental building block; every scene is a tree of typed Nodes.
- **Packed Scene** — Godot's term for a saved sub-tree of Nodes (`.tscn` file) that can be instanced anywhere; analogous to a Unity Prefab.
- **Play Mode / PIE / Run Scene** — The editor's live simulation mode: runs scripts and physics without building a standalone executable.
- **Prefab** — Unity's reusable template for a GameObject subtree; instantiated at runtime or in the editor.
- **Scene** — A saved snapshot of a hierarchy of entities and their properties. Called "Level" in Unreal.
- **Scene Tree** — Godot's panel listing all Nodes in the current scene as a tree.
- **Scene view** — Unity's editor viewport; the freely navigatable view of the scene during authoring.
- **StaticBody3D** — Godot's physics node for immovable solid objects (walls, floors).
- **Transform** — The position, rotation, and scale of an entity in 3D space; universal across all three engines.
- **Viewport** — The 3D (or 2D) canvas in any editor where you see and navigate the scene.
- **World Outliner** — Unreal's panel listing all Actors in the current level as a tree.

---

## Going Deeper

Before you move to the next rung, do these things:

**Practice, not just reading.** Open one of the three engines and perform the ground-player-camera exercise at least twice: once following the workflow above, and once from a blank scene with the instructions closed. The second time is where the learning actually happens.

**Explore the Inspector deeply.** Select the Directional Light you placed and look at every field in the Inspector or Details panel. You do not need to understand all of them — but scanning them teaches you the vocabulary of the engine. Notice the color picker, the intensity slider, the shadow settings. This builds visual familiarity with how properties are exposed.

**Try parenting.** In the hierarchy, drag one object onto another and observe how the child inherits the parent's transform. Move the parent — the child moves with it. This is the foundation of articulated objects (character rigs, vehicle wheels, camera arms) and is a concept you will use constantly.

**Experiment with play mode.** While in play mode, select an object in the hierarchy and change a property in the Inspector. Observe what happens in the game view. Then stop play mode and confirm the change reverted. This burns the play-mode gotcha into muscle memory in a way that a warning label never can.

**Read the official scene/level documentation for your chosen engine.** Each engine's docs have a section dedicated to the editor interface. These pages contain screenshots and are dense with keyboard shortcuts that will save you minutes per session. You do not need to memorize them — just become aware they exist.

---

You now understand the spatial stage where games are assembled, the vocabulary for the entities that populate it, and how three major engines use different words for the same fundamental ideas. You can place objects, configure their properties, preview the result, and navigate the editor without getting lost. That is the floor of competence for any game developer.

The next rung — **L05: Scripting and the Programming Model** — is where the scene stops being a frozen diorama and starts *moving*. You will attach behavior to those GameObjects, Actors, and Nodes using C# (Unity), Blueprints or C++ (Unreal), and GDScript (Godot). Every concept from this lesson becomes a target for your scripts: you will access a Transform to move the player, query the hierarchy to find the camera, and use play mode to test whether the character actually runs when you press a key. The editor you just learned to navigate is the testing ground; scripting is what makes it come alive.
