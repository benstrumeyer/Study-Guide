# L04 — From 3D Space to the Screen: Coordinate Spaces, the Camera, and Projection

> **Every pixel you see started as a number in the wrong place**: a 3D vertex sitting in its own private coordinate system, which has to be coaxed through four distinct coordinate spaces before it lands on your monitor.

**Tier:** Novice  ·  **Lesson handle:** Trace one vertex from its model-space coordinate all the way to a pixel on screen, naming each coordinate space it passes through and what each transform does to it.

---

## Intuition

Imagine you are a filmmaker setting up a shot in a city park. Before the cameras roll, a whole chain of positioning decisions has to happen.

First, each actor knows their own body. The actor playing the villain knows where his right hand is relative to his own chest — that is his private coordinate system. He does not know or care where he is in the park yet.

Second, the director places the actors on set. The villain is told: stand fifteen metres from the fountain, face north. Now the villain's hand has a location in the park's coordinate system. The park is the world.

Third, the camera operator has to frame the shot. She physically moves the camera to a particular spot, points it at the scene, and tilts it slightly. From the camera's point of view, the villain is now a certain distance away, at a certain angle. She has converted park-coordinates into camera-coordinates by choosing where to stand and look.

Fourth, the camera lens does something magical: it squishes three-dimensional depth onto a flat rectangle of film. Things far away appear smaller. Things close appear larger. This is projection — collapsing a 3D world onto a 2D image plane.

Finally, the film is developed and the image is printed at a specific pixel resolution. The projected image is scaled and positioned to fit the final print.

That is exactly what your GPU does for every single vertex in your scene, sixty or more times per second. The actor's body is model space. The park is world space. The camera operator's vantage point is view space. The squishing onto film is clip space and projection. The final print is screen space.

The thing that does each positioning step is called a transform, and in 3D graphics a transform is represented as a matrix — a compact mathematical object that can describe any combination of translation, rotation, and scaling. You do not need to be fluent in matrix math right now; you need to understand what each matrix does and why it exists. The math will become concrete in later rungs.

---

## What's Actually Happening

### The Five Coordinate Spaces

Every vertex lives in exactly one coordinate space at any given moment. Moving from one space to the next requires multiplying the vertex's position by a matrix. There are five spaces in the standard rendering pipeline, visited in order.

---

#### 1. Model Space (also called Object Space or Local Space)

When a 3D artist sculpts a sword, they work in the sword's own coordinate system. The tip of the sword might be at position (0, 1, 0), and the pommel at (0, -0.5, 0), with the blade aligned along the Y axis. These coordinates are meaningful only relative to the sword's own origin.

Model space is convenient for artists because it does not change when the sword is picked up, moved across the world, or rotated. The sword's geometry is always described the same way internally. The model's mesh data — the vertex positions you read about in L03 — is stored in model space.

When you load a mesh from a file, you are reading model-space coordinates.

---

#### 2. World Space

The world is a single shared coordinate system that everything in your scene lives in. When the game engine places the sword on a table, it performs a model transform: it takes every vertex of the sword (in model space) and moves, rotates, and scales it so the sword appears at the right place and orientation in the world.

World space is the first time all objects share a common frame of reference. A character's hand, the table, the sword, the torchlight — they all have positions in the same coordinate system.

The matrix that takes a vertex from model space to world space is called the model matrix (sometimes the world matrix). It encodes three things:

- **Translation**: where in the world is this object's origin?
- **Rotation**: which way is it facing?
- **Scale**: is it 1x size, 2x, 0.5x?

If the sword is lying flat on the table in the middle of a room, the model matrix might say: "move 10 units along X, rotate 90 degrees around Z, and keep scale at 1." The model matrix is unique to each object — every sword, every table, every character has its own model matrix, updated each frame as objects move.

---

#### 3. View Space (also called Camera Space or Eye Space)

Here is a subtle but important idea: the GPU does not actually have a concept of a camera moving through the world. Instead, the camera is always fixed at the origin, looking down the negative Z axis (in most conventions). The trick is that we move the entire world so that it appears correct from the camera's point of view.

Think of it this way: if you want to see what is behind you, you can either turn your body around, or you can rotate the entire universe so that what was behind you is now in front. The result looks identical. The GPU takes the second approach because it is simpler: rather than having a camera object that can be anywhere, we apply a view transform that repositions all world-space geometry into camera space.

The view matrix is essentially the inverse of the camera's own model matrix. If the camera is positioned at (5, 2, 10) and rotated to look at the scene's centre, the view matrix moves every vertex in the opposite direction and by the opposite rotation: the camera effectively moves to the origin, and the whole world slides 5 units in -X, 2 units in -Y, 10 units in -Z, and rotates accordingly.

After the view transform, the scene looks exactly as the camera sees it — things directly in front of the camera are now along the negative Z axis, things to the camera's left are at negative X, and things above are at positive Y.

This coordinate system — centred on the camera — is view space.

---

#### 4. Clip Space (and the Projection Matrix)

This is where the magic of depth-to-2D happens. The projection matrix does two things at once:

1. It applies the rules of perspective (or orthographic projection) to simulate the way a lens works.
2. It maps the visible region of the scene (the view frustum) into a tightly defined box called clip space, which the hardware uses to discard vertices that are off screen.

The "visible region" is defined by six planes: left, right, top, bottom, near, and far. Together these six planes form the **view frustum** — a truncated pyramid shape when using perspective projection. Anything outside the frustum is invisible and should not be rendered.

The projection matrix transforms the frustum into a box (the clip volume), which makes it very easy for the hardware to test whether a vertex is inside or outside.

There are two fundamental types of projection:

**Perspective Projection**

This is what human eyes and camera lenses do. Objects farther away appear smaller. Parallel lines appear to converge at a vanishing point. The illusion of depth.

Perspective projection is controlled by two parameters:

- **Field of View (FOV)**: the angle of the cone you can see. A narrow FOV (say, 30 degrees) feels zoomed in, like a telephoto lens. A wide FOV (90–110 degrees) feels immersive and natural for a first-person game. FOV is usually specified vertically (vertical FOV), and the horizontal FOV is derived from it combined with the screen's aspect ratio.
- **Aspect ratio**: the ratio of screen width to height (e.g. 16:9). The projection matrix needs this so that circles remain circular rather than becoming squashed ellipses.

**Orthographic Projection**

In orthographic projection, depth has no effect on apparent size. A cube ten units away looks exactly as large as a cube one unit away. Parallel lines remain parallel on screen.

This sounds wrong for 3D, and it is wrong for games trying to simulate realistic vision. But it is ideal for: 2D games, UI rendering, CAD tools, isometric games, shadow map rendering, and top-down strategy games. It eliminates the visual distortion of perspective for cases where you want pixel-perfect sizing.

**Near and Far Clip Planes**

The near clip plane is a minimum distance from the camera. Anything closer than this is clipped (removed). If you set the near plane too close to zero, you get precision problems with depth (more on this in L05). In practice, near planes are often set around 0.1 metres in game units.

The far clip plane is the maximum visible distance. Anything beyond it is clipped. The farther you push the far plane, the thinner your depth precision becomes across the whole scene — again, a problem for L05. Games often choose far planes that are just barely far enough to see the horizon, and use fog or level-of-detail tricks to hide the cutoff.

The ratio of far/near matters enormously for depth precision. A near of 0.1 and far of 10,000 gives a ratio of 100,000:1, which causes severe depth precision artifacts. A near of 0.5 and far of 500 gives 1,000:1, which is far more manageable.

---

#### 5. Normalized Device Coordinates (NDC) and Screen Space

After clipping, the GPU performs a step called the **perspective divide** (or homogeneous divide). This is a hardware step that takes the clip-space position — which is stored as a four-component vector (x, y, z, w) — and divides all three of x, y, z by w. The result is Normalized Device Coordinates (NDC).

In NDC, every axis runs from -1 to +1 (in OpenGL; Direct3D uses 0 to 1 for Z). The left edge of the screen is x = -1, the right edge is x = +1, the bottom is y = -1, the top is y = +1. Any vertex with coordinates outside this range is outside the screen.

The perspective divide is actually how perspective projection achieves the "things far away appear small" effect. The w component after the projection matrix encodes depth; dividing by it scales down the X and Y coordinates of distant objects, making them appear closer to the centre of the screen.

Finally, the GPU's viewport transform takes NDC coordinates and maps them to actual pixel coordinates. If your window is 1920 × 1080, a vertex at NDC (-1, -1) maps to pixel (0, 0) (bottom-left in OpenGL) and NDC (+1, +1) maps to pixel (1919, 1079). The depth value is similarly remapped to the range used by the depth buffer.

This is screen space — the final home of a vertex before the rasterizer takes over.

```mermaid
flowchart TD
    A["Model space<br/>(raw vertex position)"] -->|"Model matrix<br/>(translate, rotate, scale)"| B["World space"]
    B -->|"View matrix<br/>(inverse of camera's model matrix)"| C["View space"]
    C -->|"Projection matrix<br/>(perspective or orthographic)"| D["Clip space"]
    D -->|"Perspective divide<br/>(hardware, divide x/y/z by w)"| E["NDC<br/>(-1 to +1 cube)"]
    E -->|"Viewport transform<br/>(hardware)"| F["Screen space<br/>(pixel coordinates)"]
```
*The five coordinate spaces a vertex passes through, and the transform that moves it from each to the next.*

---

### The MVP Chain

In practice, the three matrices — Model, View, Projection — are almost always multiplied together on the CPU into a single combined matrix called the **Model-View-Projection matrix**, or MVP. The vertex shader then simply multiplies each vertex by this one MVP matrix.

```glsl
// Illustrative GLSL vertex shader
uniform mat4 u_mvp;   // Combined MVP matrix, set by the CPU each frame
in vec3 a_position;   // Vertex position in model space

void main() {
    gl_Position = u_mvp * vec4(a_position, 1.0);
    // gl_Position is now in clip space
}
```

Matrix multiplication is associative, so `(P * V * M) * vertex` gives the same result as `P * (V * (M * vertex))` — you can either pre-multiply the matrices on the CPU (cheaper, done once per draw call) or apply them one at a time per vertex (more flexible but more work per vertex). Engines pre-multiply.

The order matters: matrix multiplication is not commutative. You apply Model first, then View, then Projection. In GLSL, because of how matrix-vector multiplication works, the matrices are written right-to-left: `gl_Position = projection * view * model * position;`. If you reverse the order by mistake, the camera will be wrong, objects will be in strange places, or nothing will render at all.

---

### Where This Happens in the Pipeline

In L03 you learned that triangles flow through the GPU pipeline starting with vertex data in buffers. The vertex-processing stage (the vertex shader) is where the MVP transform is applied. Every vertex that comes off the vertex buffer gets multiplied by MVP in the vertex shader, transforming it from model space to clip space in one shot. The output of the vertex shader is clip-space positions. Everything after that — clipping, the perspective divide, viewport transform, rasterization — happens in fixed-function hardware automatically.

This is a critical insight: the programmer's job (your job) is to set up the correct MVP matrix and hand it to the vertex shader. The hardware does the rest.

---

### A Quick Word on Matrices as Transforms

You do not need to derive matrix math yet. But it helps to have a mental model for why matrices are used.

A 4×4 matrix, when multiplied with a 4D vector (x, y, z, w), produces a new 4D vector. The reason for 4D rather than 3D is that it lets translation (moving things) be encoded in the same matrix as rotation and scale — something that does not work with plain 3×3 matrices. This is the homogeneous coordinate trick. You append w=1.0 to position vectors before multiplying, and w=0.0 to direction vectors (so translations do not affect directions).

Each of the transforms — model, view, projection — is just a 4×4 matrix. Combining two transforms means multiplying their matrices together. The result is a new matrix that does both operations at once. This is why the entire model-to-clip-space journey collapses into a single MVP matrix: you multiply three 4×4 matrices together on the CPU, and then each vertex only needs one matrix multiply in the shader. Efficient.

---

## The Workflow (copy this)

Use this procedure when setting up any basic 3D render — whether in raw OpenGL, a game engine, or a learning framework:

1. **Define your model space vertices.** These are the raw positions of your mesh, centred on the mesh's own origin. (Already done if you load a mesh file.)

2. **Build the model matrix.** Specify: Where in the world do you want this object? What orientation? What scale? In most engines, setting an object's Transform component or position/rotation/scale properties builds this matrix for you.

3. **Define your camera.** Specify: Where is the camera in the world? What is it looking at? What is the "up" direction? Most engines have a LookAt function that builds the view matrix from these three inputs.

4. **Build the projection matrix.** Specify: Perspective or orthographic? If perspective: vertical FOV (e.g. 60°), aspect ratio (e.g. 16/9), near plane (e.g. 0.1), far plane (e.g. 1000). Most engines or math libraries have a function like `perspective(fov, aspect, near, far)` that returns the matrix.

5. **Combine into MVP.** Multiply: `MVP = projection * view * model`. Order matters — do not reverse it.

6. **Upload MVP to the shader.** Pass it as a uniform. In raw OpenGL this is a `glUniformMatrix4fv` call. In Unity, this matrix is automatically available as `unity_MatrixMVP` (or you can use `UnityObjectToClipPos`). In Godot, the shader built-in `PROJECTION_MATRIX * MODELVIEW_MATRIX` handles it.

7. **In the vertex shader, multiply each vertex by MVP.** The output goes into the position output (gl_Position in GLSL). The hardware takes it from there.

8. **Check your near/far ratio.** If you see geometry flickering or depth artifacts, your near plane is probably too small or your far plane too large. Tighten them until artifacts disappear.

---

## Produce the Artifact

Walk through this mental trace any time you want to verify you own this lesson. Do it out loud or in writing.

**Setup:** You have a sword mesh. The sword's tip vertex is at model-space position (0, 1, 0). The sword is placed in the world at position (10, 0, 5), standing upright (no rotation, scale 1). The camera is at world position (0, 2, 15), looking toward the origin. You are using perspective projection with a 60-degree vertical FOV, 16:9 aspect ratio, near plane 0.1, far plane 500.

**Step 1 — Model Space to World Space (Model Transform)**

Start: vertex at (0, 1, 0) in model space.

The model matrix encodes: translate by (10, 0, 5), no rotation, scale 1. Applying this moves the vertex to approximately (10, 1, 5) in world space. The sword's tip is now positioned in the shared world coordinate system.

Name this space: **world space**. Name this transform: **model matrix** (or world matrix).

**Step 2 — World Space to View Space (View Transform)**

The camera is at (0, 2, 15) looking toward the origin. The view matrix undoes the camera's position and orientation — it shifts the whole world so the camera sits at the origin looking down -Z.

This moves the sword's tip from (10, 1, 5) to approximately (10, -1, -10) in view space. (The exact numbers depend on the camera's orientation, but the logic is: the tip is to the right of the camera, slightly below the camera's eye level, and in front of the camera at some depth.)

Name this space: **view space** (or camera space). Name this transform: **view matrix**.

**Step 3 — View Space to Clip Space (Projection Transform)**

The projection matrix applies perspective. It encodes the 60-degree FOV, aspect ratio, near=0.1, far=500. The matrix scales X and Y based on FOV and aspect ratio, and maps the depth range [0.1, 500] into the clip-space Z range. The W component of the output encodes the original Z depth, ready for the perspective divide.

The tip vertex is now a four-component clip-space position, something like (ax, ay, az, aw). It is still "inside" the frustum, so it will not be clipped.

Name this space: **clip space**. Name this transform: **projection matrix**.

**Step 4 — Clip Space to NDC (Perspective Divide)**

The hardware divides (ax, ay, az) by aw. This produces Normalized Device Coordinates in the range (-1 to +1, -1 to +1). The sword tip might end up at NDC (0.3, 0.1, 0.9) — toward the right side of the screen, slightly above centre, at 90% of maximum depth.

Name this space: **NDC** (Normalized Device Coordinates). Name this step: **perspective divide** (hardware-automatic).

**Step 5 — NDC to Screen Space (Viewport Transform)**

The viewport transform maps (-1 to +1) in X to (0 to 1919) in pixels, and (-1 to +1) in Y to (0 to 1079) in pixels (for a 1920×1080 screen). NDC (0.3, 0.1) maps to approximately pixel (1248, 594). The depth value is stored in the depth buffer at that pixel location.

Name this space: **screen space**. Name this step: **viewport transform** (hardware-automatic, configured by the viewport settings).

**The full trace, as one sentence:**

> The tip vertex begins at model space (0, 1, 0), moves to world space (10, 1, 5) via the model matrix, moves to view space via the view matrix (repositioning relative to the camera), moves to clip space via the projection matrix (applying perspective), passes through the hardware perspective divide to reach NDC, and finally lands at screen pixel (1248, 594) via the viewport transform.

If you can recite that chain for any arbitrary setup — swapping the numbers, changing the camera position, switching to orthographic — you own this lesson.

---

## Pitfalls

**1. Reversing the order of MVP multiplication.**

Writing `model * view * projection` instead of `projection * view * model` is the single most common mistake when first assembling an MVP matrix manually. The transforms must be applied in order: model first, view second, projection third. In shader code, matrix-vector multiplication reads right-to-left: `mvp * vertex` is correct, `vertex * mvp` is not (and will not even compile in most shaders since it is a different operation).

*Fix:* Memorise the order as "MVP applied right-to-left in shader code, built left-to-right as P * V * M on the CPU." Write a comment in your code stating the order. If nothing renders, flip the order and see if that fixes it.

**2. Near plane set too close to zero.**

A near plane of 0.0001 (trying to "see everything") creates an enormous far/near ratio, which causes severe depth precision loss. You will see geometry flickering, objects z-fighting (two surfaces trading which one is on top), and general depth buffer chaos.

*Fix:* Set the near plane as far from zero as your game permits. Many games use 0.1 to 1.0 game-units. If your game world is small (a desk-sized scene), 0.01 may be fine. If it is a large open world, 0.5 or even 1.0 is better. Tighten the far plane too.

**3. Forgetting to update the model matrix when an object moves.**

If you bake the MVP at scene load and never update it, animated objects will render in their original positions while the mesh animation plays. This looks like a ghost of the object floating at the origin while the actual entity moves.

*Fix:* Rebuild the model matrix (and therefore the MVP) every frame for any object that can move. Engine components like Unity's Transform handle this automatically; in raw OpenGL, you are responsible for recalculating and re-uploading the matrix each frame.

**4. Wrong FOV convention (vertical vs horizontal, degrees vs radians).**

Projection matrix functions may expect FOV in degrees or radians, and may interpret it as vertical or horizontal FOV. A 90-degree horizontal FOV and a 90-degree vertical FOV look very different. Passing degrees when the function expects radians (or vice versa) produces wildly incorrect projection — usually the scene appears either completely flat or grotesquely distorted.

*Fix:* Read the documentation for your math library's projection function. Identify the convention explicitly. Most modern libraries (GLM, DirectXMath, Unity's built-ins) use vertical FOV in degrees; some older or lower-level APIs use radians. Add a comment with the units next to every FOV constant.

**5. Mixing up row-major and column-major matrix layout.**

OpenGL expects matrices in column-major order. DirectX uses row-major. If you transpose your matrix layout incorrectly (or fail to set the transpose flag in `glUniformMatrix4fv`), the transforms will be completely wrong — objects will be mis-positioned or invisible.

*Fix:* When using `glUniformMatrix4fv`, the third argument is a boolean for "transpose." If your math library stores matrices in row-major order, set this to `GL_TRUE`. If column-major (like GLM), set it to `GL_FALSE`. DirectX matrix semantics differ: in HLSL, multiply `vertex * matrix` (vector on the left) for row-major row vectors. Know your library's convention and be consistent.

**6. Applying the view transform in world space but computing it from the camera's local transform incorrectly.**

The view matrix is the inverse of the camera's model matrix — not the camera's model matrix itself. If you pass the camera's model matrix directly as the view matrix (a natural but wrong intuition), the entire world will appear reflected/inverted.

*Fix:* The view matrix is always `inverse(camera_model_matrix)`. Math libraries like GLM provide `lookAt(eye, center, up)` which computes this correctly for you. Prefer `lookAt` over computing the inverse manually.

**7. Confusing screen space with NDC.**

NDC is the -1 to +1 cube. Screen space is actual pixel coordinates. They are different. Mixing them up causes errors in post-processing effects, UI placement, and any code that converts between mouse cursor positions and 3D scene positions.

*Fix:* When doing any conversion (e.g., mouse position to 3D ray), explicitly name the coordinate space in each variable. Convert step by step: pixel coordinates → NDC → clip space → view space → world space.

---

## Terms Used

- **Model space** (object space, local space): The coordinate system local to a mesh, centred on the mesh's own origin. Vertex positions in a mesh file are in model space.

- **World space**: The global coordinate system shared by all objects in the scene. Position (0, 0, 0) is the world origin.

- **View space** (camera space, eye space): The coordinate system centred on the camera. The camera sits at the origin, looking down -Z (in OpenGL convention).

- **Clip space**: The coordinate space output by the vertex shader. Defined by the four-component homogeneous position (x, y, z, w). The GPU clips (discards) geometry whose components exceed the clip volume.

- **NDC** (Normalized Device Coordinates): The result after the perspective divide (dividing clip-space x, y, z by w). Ranges from -1 to +1 on each axis in OpenGL; Z ranges from 0 to 1 in DirectX/Vulkan/Metal.

- **Screen space**: Actual pixel coordinates on the rendered surface. The output after the viewport transform.

- **Model matrix** (world matrix): A 4×4 matrix encoding the translation, rotation, and scale that positions an object in world space.

- **View matrix** (camera matrix): A 4×4 matrix that repositions world-space geometry into view space. Mathematically the inverse of the camera's model matrix.

- **Projection matrix**: A 4×4 matrix that maps view-space geometry into clip space, encoding either perspective or orthographic projection rules.

- **MVP matrix**: The pre-multiplied product of model, view, and projection matrices: `P * V * M`. Applied to each vertex in the vertex shader.

- **Perspective projection**: A projection that makes distant objects appear smaller and parallel lines converge, mimicking the way eyes and lenses work.

- **Orthographic projection**: A projection in which depth has no effect on apparent size. Objects at any distance appear the same size. Parallel lines remain parallel.

- **Field of view (FOV)**: The angular extent of the visible area. Typically specified as vertical FOV in degrees. Larger FOV = wider field of vision, fisheye effect. Smaller FOV = narrower, zoomed-in look.

- **Near clip plane**: The minimum distance from the camera that is rendered. Geometry closer than this is clipped (not drawn).

- **Far clip plane**: The maximum distance from the camera that is rendered. Geometry beyond this is clipped.

- **View frustum**: The truncated-pyramid-shaped visible volume in view space, bounded by the near and far planes and the four side planes implied by the FOV and aspect ratio.

- **Perspective divide** (homogeneous divide): The hardware step that divides clip-space (x, y, z) by w to produce NDC. This is what creates the perspective foreshortening effect.

- **Viewport transform**: The hardware step that maps NDC coordinates to actual pixel coordinates on the screen, according to the configured viewport dimensions.

- **Vertex-processing stage**: The programmable stage of the GPU pipeline (the vertex shader) where per-vertex operations — primarily the MVP transform — are applied. Inputs are in model space; outputs are in clip space.

- **Translation**: Moving a point (or object) by adding an offset to its coordinates.

- **Rotation**: Spinning a point (or object) around an axis.

- **Scale**: Multiplying coordinates by a factor to make an object larger or smaller.

- **Homogeneous coordinates**: The four-component (x, y, z, w) vector system used in 3D graphics. Appending w=1 to a position and w=0 to a direction lets a single 4×4 matrix encode both rotation/scale and translation.

- **4×4 matrix**: The mathematical object that encodes 3D transforms in homogeneous coordinates. Multiplying a 4×4 matrix by a 4-component vector produces a new 4-component vector.

- **LookAt**: A function that constructs a view matrix given the camera's position (eye), a point it is looking at (center), and an up direction vector. Available in virtually all 3D math libraries.

- **Aspect ratio**: The ratio of screen width to screen height (e.g. 1.778 for 16:9). The projection matrix needs this to avoid distortion.

- **Depth precision**: How finely the depth buffer can distinguish two surfaces at different depths. Degrades as the far/near ratio increases.

---

## Going Deeper

**Before the next rung, practice these:**

1. Open a 3D scene in any engine or framework (Unity, Godot, three.js, even a tutorial OpenGL project). Manually set the camera's FOV from 30° to 120° and observe what happens to the scene. Notice how perspective distortion increases at wide angles. This is FOV in action.

2. Move your near clip plane to 0.001 and the far plane to 100,000. Look for depth flickering. Then push the near plane to 1.0 and the far plane to 500. Watch the flickering disappear. This is depth precision in action.

3. Find or write a minimal vertex shader. Locate where the MVP multiply happens. Swap the order of the matrices and observe the result. This is the fastest way to internalize why order matters.

4. Try an orthographic projection on a 3D scene. Notice how depth has no effect on size. Switch back to perspective. The contrast makes the difference viscerally clear.

5. Write out the five coordinate spaces from memory, with one sentence each about what defines each space and what transform moves you into it. If you can do this without looking at notes, you own the lesson.

**Recommended additional reading:** Any introductory OpenGL or WebGL tutorial that walks through the MVP matrix setup (learnopengl.com's "Transformations" and "Coordinate Systems" chapters are accurate and well-explained). The GLM documentation for `glm::perspective`, `glm::lookAt`, and `glm::translate`/`glm::rotate`/`glm::scale` is a good reference for how the matrices are actually constructed.

---

You now understand how a vertex gets from a mesh file to a pixel on your screen. That journey — model space through world, view, clip, NDC, and screen space — is the foundation every other rendering technique builds on. The vertex shader exists precisely to perform this journey for millions of vertices per frame.

What happens after a vertex lands in screen space? The GPU has to figure out which pixels each triangle covers, and what colour to assign to each. That is **rasterization** — the subject of L05. You will also meet the depth buffer there: the mechanism that decides, when two triangles overlap the same pixel, which one is in front. The precision concerns you glimpsed in this lesson — the near/far ratio problem — become central in L05 when you see exactly what the depth buffer stores and how quickly it runs out of precision.
