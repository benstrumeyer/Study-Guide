# L07 — From World to Screen: The View Matrix, the Frustum, and the Pixel

> **Every pixel on your screen is a decision made by math**: a single vertex travels through four coordinate spaces and three matrix multiplications before it lights up one dot of glass.

**Tier:** Advanced  ·  **Lesson handle:** Trace a single vertex from local space all the way to a screen pixel through model -> view -> projection -> NDC -> viewport, and choose and justify perspective vs orthographic plus FOV and clip-plane settings for a specific game.

---

## Intuition

Imagine you are a photographer standing in a field. You have a tripod, a camera, and a subject — a wooden box sitting thirty metres away.

The box has its own natural coordinates: corners measured from its own centre. That is **local space**. When you drop the box somewhere in the field, it now lives in the field's coordinate system — **world space**. So far this is exactly what you learned in L02 through L06: the model matrix carries a vertex from local space to world space.

Now the interesting part. You want a photograph. You pick up the camera, walk to a spot, point it at the box, and press the shutter. The camera has its own coordinate system: forward is where the lens points, up is which way the top of the frame is, and right is left-to-right across the film. Crucially, **the camera does not move the box** — it moves your reference frame. Everything that was in world space gets re-expressed in *camera* space (also called **view space** or **eye space**): where is the box *relative to the lens*, measured along the camera's own axes?

The **view matrix** is the mathematical version of picking up that camera and pointing it. It is not a new kind of transform — it is just a rigid-body transform (rotation + translation) applied *inversely* to the whole world. If the camera moves right, the world appears to shift left. If the camera tilts up, the scene tilts down. The view matrix encodes "un-doing" the camera's position and orientation so that, in the resulting coordinate system, the camera sits at the origin looking down the negative Z axis (by convention in OpenGL/WebGL/Vulkan; some engines use positive Z or Y-forward — the principle is identical, only the signs differ).

After that, you still have a problem: how do you collapse three dimensions onto the flat rectangle of film (or the flat rectangle of a monitor)? A real camera does this with optics — rays converge through a lens. In the GPU pipeline, the **projection matrix** does it with algebra. And here the two flavours of projection give you two very different photographs: the honest spatial distortion of **perspective projection** (things further away look smaller), or the ruler-flat accuracy of **orthographic projection** (distance has no effect on apparent size).

After projection, the GPU performs a **perspective divide**, normalises everything into a standard cube called **clip space / NDC**, and finally the hardware maps that cube onto actual screen pixels via the **viewport transform**. You end up with a 2D coordinate and a depth value per vertex — everything the rasteriser needs to fill in triangles and decide which surface wins the depth test.

That chain — **Model → View → Projection → NDC → Viewport** — is the entire story of this lesson.

```mermaid
flowchart TD
    L["Local space<br/>(vertex in the mesh)"] -->|Model matrix M| W["World space"]
    W -->|View matrix V| C["Camera / view space"]
    C -->|Projection matrix P| CL["Clip space"]
    CL -->|Perspective divide| N["NDC cube"]
    N -->|Viewport transform| S["Screen pixel"]
```

*Five coordinate spaces, three matrices, one divide — every visible vertex makes this trip once per frame.*

---

## What's Actually Happening

### 1. The View Matrix: World Through the Camera's Eyes

The camera has a position in world space (call it **eye**), a point it is looking at (**center** or **target**), and a hint about which direction is "up" for the frame (**up**). From these three vectors you can construct three orthonormal basis vectors that describe the camera's own coordinate frame:

```
forward = normalize(eye - center)   // points AWAY from the scene (OpenGL convention)
right   = normalize(cross(up, forward))
camera_up = cross(forward, right)   // re-derived to ensure orthogonality
```

The **LookAt matrix** is built from these three vectors. It is a 4×4 matrix that first rotates the world so that the camera's axes align with the global axes, then translates the world so that the camera's position lands at the origin. In pseudocode:

```
LookAt(eye, center, up):
    f = normalize(center - eye)     // forward into scene
    r = normalize(cross(f, up))     // right
    u = cross(r, f)                 // corrected up

    return Matrix4x4(
         r.x,  r.y,  r.z, -dot(r, eye),
         u.x,  u.y,  u.z, -dot(u, eye),
        -f.x, -f.y, -f.z,  dot(f, eye),
         0,    0,    0,    1
    )
```

Notice: this matrix is simply the *inverse* of "place and orient a camera in the world." Because the camera's rotation is orthonormal (its columns are unit vectors at right angles), the inverse of the rotation part is just its transpose — cheap to compute. The translation part is negated and then rotated into the camera's frame.

Every game engine provides a helper — `Camera.LookAt` in Unity, `look_at` in Godot, `FRotationMatrix::MakeFromX` variations in Unreal — but they all implement exactly this construct underneath.

**Important sign convention note:** OpenGL and WebGL define the camera looking down **−Z** in view space. DirectX and some engines define it as **+Z**. The difference is just one sign flip in the forward vector. Always check which convention your API or engine uses; confusing them produces a mirror image.

### 2. Building a View Matrix from First Principles vs Using a Camera Component

In a raw-API environment (OpenGL, Vulkan, WebGPU, DirectX), you construct the view matrix yourself and pass it as a uniform to your shader. In a game engine, you attach a Camera component to a scene node. The engine builds the view matrix automatically from the node's world transform — specifically, it takes the inverse of the camera node's model matrix. That inverse is the view matrix. The two approaches are mathematically identical.

A useful mental check: **if your scene suddenly appears mirrored or flipped, your view matrix has the wrong handedness.** OpenGL is right-handed (cross products produce vectors "pointing out of the screen" following the right-hand rule). DirectX is left-handed by default. Mixing up conventions is one of the most common camera bugs.

### 3. Perspective Projection: The Math of "Things Far Away Look Small"

Once a vertex is in view space, the projection matrix maps it to **clip space**. For perspective projection, the core idea is simple: divide the X and Y coordinates of a point by its depth (Z). A point that is twice as far away gets divided by twice as much — it appears half as large. This is the **perspective divide**.

But doing a pure division in a matrix is not directly possible (matrices do linear transforms; division is nonlinear). The trick is **homogeneous coordinates**. The projection matrix does not divide yet — instead, it stores the depth into the **W component** of the output vector:

```
clip_position = ProjectionMatrix * view_position
// After this, clip_position = (x', y', z', w')
// where w' is typically equal to -view_z (or +view_z in left-handed systems)
```

The actual divide (`x'/w'`, `y'/w'`, `z'/w'`) happens as a fixed hardware step after the vertex shader outputs — this is the **perspective divide**, also called the **homogeneous divide**. The result is the **normalised device coordinate (NDC)** in the range [−1, 1] × [−1, 1] × [−1, 1] (or [0, 1] for Z in DirectX/Vulkan/Metal/WebGPU).

The perspective projection matrix in OpenGL (right-handed, Z from −1 to 1) is:

```
Perspective(fovY, aspect, near, far):
    f = 1 / tan(fovY / 2)       // focal length (cotangent of half-FOV)

    return Matrix4x4(
        f/aspect,  0,   0,                         0,
        0,         f,   0,                         0,
        0,         0,   (far+near)/(near-far),    (2*far*near)/(near-far),
        0,         0,  -1,                         0
    )
```

Note the −1 in the bottom row: it copies −view_z into the W component, which will be used for the perspective divide. Every other row is a standard linear scale.

**Field of View (FOV)** is the angle of the cone the camera sees. A 60° vertical FOV feels close to natural human vision in a first-person game. A 90°–110° FOV is common for fast-action shooters (wider awareness, more peripheral vision). A very narrow FOV (20°–30°) creates a telephoto compression effect — distant objects look large and close-together. A very wide FOV (120°+) produces fish-eye distortion.

**Aspect ratio** corrects for the shape of the screen. A 1920×1080 display has aspect = 1920/1080 ≈ 1.778. If you forget the aspect ratio correction, circles become ellipses and squares become rectangles.

**Near clip plane** is the minimum distance (from the camera) at which geometry is rendered. Anything closer than `near` is clipped away. Setting `near` too small causes **z-fighting** (addressed below). A typical value is 0.1 world units in a game where 1 unit ≈ 1 metre.

**Far clip plane** is the maximum render distance. Geometry beyond `far` is discarded. Setting `far` too large wastes fill rate and worsens depth precision. A typical value might be 1000 units for an outdoor scene.

Strip away the engine's Camera inspector and this is all a perspective camera actually stores:

```json
{
  "fovYDegrees": 60,
  "aspect": 1.778,
  "near": 0.1,
  "far": 1000,
  "projection": "perspective"
}
```

*Every dropdown and slider in a Camera component ultimately resolves to these five values.*

### 4. Orthographic Projection: Ruler-Straight, No Foreshortening

An orthographic projection simply scales and shifts the view volume (a rectangular box defined by left, right, bottom, top, near, far) into the NDC cube. There is no division by depth — parallel lines stay parallel, and a cube 100 units away looks exactly the same size as a cube 10 units away.

```
Ortho(left, right, bottom, top, near, far):
    return Matrix4x4(
        2/(right-left),  0,               0,              -(right+left)/(right-left),
        0,               2/(top-bottom),  0,              -(top+bottom)/(top-bottom),
        0,               0,              -2/(far-near),   -(far+near)/(far-near),
        0,               0,               0,               1
    )
```

Notice that the W output is always 1 (last row is `0,0,0,1`). The perspective divide by W is a no-op. The projection is purely linear.

**When to use orthographic:** 2D games and UI (Godot's CanvasLayer, Unity's orthographic camera mode), tile-based strategy games (Civilization, XCOM), isometric games (Hades, Diablo), technical/architectural visualisers, shadow map rendering for directional lights (the sun is essentially infinitely far away), and editor viewport top/front/side views. Whenever spatial accuracy matters more than depth cues.

**When to use perspective:** First-person games, third-person games, racing games, flight sims — anywhere you need the visceral sense of depth and distance that mirrors how human eyes work.

Many games use both simultaneously: a perspective camera for the 3D world, then switch to an orthographic camera (or a separate pass) for UI overlays, minimaps, or inventory screens.

### 5. The View Frustum

The volume of space that a perspective camera can see is called the **view frustum** — a truncated pyramid (frustum = the part of a cone or pyramid between two parallel cuts). The apex of the pyramid is at the camera. The near clip plane cuts off the tip. The far clip plane cuts off the base. The four sides are determined by the FOV and aspect ratio.

The frustum serves several purposes:

- **Clipping:** Triangles partially or fully outside the frustum are clipped or discarded. This is why objects "pop" in and out — they cross the far plane.
- **Frustum culling:** Before the GPU even sees a draw call, the CPU (or GPU compute shader) can test whether an object's bounding box is entirely outside the frustum. If so, skip the draw call entirely. This is one of the most impactful optimisations in a 3D game.
- **LOD selection:** Distance to the camera (computable from frustum geometry) determines which level-of-detail mesh to use.

The six planes of the frustum (near, far, left, right, top, bottom) can be extracted directly from the combined view-projection matrix. This is a standard technique every engine implements for frustum culling.

### 6. Clip Space and Normalised Device Coordinates (NDC)

After the projection matrix runs and before the perspective divide, each vertex lives in **clip space**. The GPU hardware clips triangles against the bounds of clip space (`−w ≤ x ≤ w`, `−w ≤ y ≤ w`, `−w ≤ z ≤ w` in OpenGL terms). Partially-visible triangles are split; fully-outside triangles are discarded.

After clipping, the GPU performs the perspective divide: divide all components by W. The result is **NDC**:

```
NDC.x = clip.x / clip.w     // in [-1, +1]
NDC.y = clip.y / clip.w     // in [-1, +1]
NDC.z = clip.z / clip.w     // in [-1, +1] (OpenGL) or [0, 1] (Vulkan/DX/Metal/WebGPU)
```

NDC is a standardised cube. Every GPU API agrees that visible geometry lives in this cube (with some sign/range differences by API). This is the "universal language" between your vertex shader and the rasteriser.

### 7. The Viewport Transform: NDC to Screen Pixels

The viewport transform is the final step. It maps NDC coordinates to actual pixel coordinates on the screen (or render target). If your viewport is `(x=0, y=0, width=1920, height=1080)`:

```
screen.x = (NDC.x + 1) * 0.5 * viewport_width  + viewport_x
screen.y = (NDC.y + 1) * 0.5 * viewport_height + viewport_y
```

Note: OpenGL NDC has Y=+1 at the top; some APIs (Vulkan, DirectX with default settings) have Y=+1 at the bottom. This is another common source of upside-down images. Many engines abstract this away, but if you ever use a raw graphics API, you will encounter it.

The depth value (NDC.z) is mapped similarly into the depth buffer range, typically [0.0, 1.0] in hardware.

### 8. The Full MVP Chain

Name the four matrices:

- **M** — Model matrix: local space → world space (L02–L04)
- **V** — View matrix: world space → view/camera space (this lesson, §1)
- **P** — Projection matrix: view space → clip space (this lesson, §3 or §4)

The full transform is:

```
clip_position = P * V * M * local_position
```

This is the **MVP matrix**. In a shader, it is extremely common to precompute the combined MVP on the CPU and pass it as a single uniform:

```glsl
// GLSL vertex shader
uniform mat4 mvp;
in vec4 position;

void main() {
    gl_Position = mvp * position;
}
```

`gl_Position` is in clip space; the GPU takes over from there (perspective divide, clipping, viewport transform).

In a modern PBR pipeline, you often pass M, V, and P separately (or M and VP as a combined "view-projection") because the fragment shader may need world-space positions or the view-space normal for lighting. Precomputing MVP all the way is an optimisation appropriate for simple, unlit, or UI geometry.

### 9. Depth Precision and Z-Fighting

Depth precision is one of the more subtle — and practically painful — topics in 3D rendering.

The depth buffer stores a floating-point (or fixed-point) number per pixel representing how "far" the winning fragment is. When two surfaces fight for the same pixel, the one with the smaller depth value wins. **Z-fighting** is what happens when two surfaces are so close in depth that floating-point precision cannot reliably distinguish them — the result is an ugly flickering pattern where neither surface cleanly wins.

Here is the painful part: depth values are **not distributed linearly** across the near-to-far range. Because of the perspective divide, depth values are **compressed**:

- A large fraction of the depth buffer's precision is spent on the region near the camera (near plane to a few near-plane-distances out).
- A tiny fraction is left for all of the far range.

The practical consequence: **the ratio of far to near plane matters enormously more than their absolute values.** A near=0.1, far=10000 gives a ratio of 100,000 : 1, which is genuinely terrible. Most of your precision is eaten up in the first metre of depth. Z-fighting becomes severe at moderate distances.

Rules of thumb for minimising z-fighting:

1. **Push the near plane as far as possible** given your game's needs. If your character never gets closer than 0.3 units to a wall, set near = 0.3, not 0.01.
2. **Pull the far plane as close as possible.** Use fog, level design (enclosed spaces), or streaming to limit visible range.
3. **Minimise the near/far ratio.** Ratios under 10,000 : 1 are generally safe with a 24-bit depth buffer. Under 1,000 : 1 is comfortable. Over 100,000 : 1 is trouble.
4. **Use a 32-bit depth buffer** (or 24-bit + 8-bit stencil) rather than 16-bit when depth precision is critical.
5. **Reverse-Z** (also called "reversed depth buffer"): a technique where you flip the depth range so that 0.0 = far and 1.0 = near. Because floating-point has more precision near zero, this actually redistributes precision in a far more useful way — roughly equal precision per decade of distance. This is the current best practice in AAA engines (Unreal, Unity HDRP optionally support it). It requires flipping the depth test from "less" to "greater."
6. **Logarithmic depth buffer**: an alternative technique that manually remaps depth in the vertex shader to a logarithmic scale, giving more uniform precision across the full range. Useful for games with extreme depth ranges (space games, flight sims).

### 10. Multiple Cameras, Split Screen, and Render Textures

A scene can have multiple cameras. Common patterns:

- **Split screen**: two cameras with different viewport rectangles each covering half the screen (e.g., left half and right half), rendering the same scene from two players' viewpoints.
- **Picture-in-picture**: a secondary camera writes to a render texture that is displayed as a material on a screen object in the world (security monitor, rear-view mirror).
- **Shadow mapping**: a directional light uses its own orthographic camera to render depth from the light's perspective. The resulting depth map is sampled in the main scene's fragment shader to determine shadowing.
- **Reflection probes and cubemaps**: six cameras (or one cube-map camera) render the scene in six directions to create a reflection texture.

All of these use the same view-projection machinery — the camera is always a view matrix + a projection matrix, regardless of whether a human is looking through it.

---

## The Workflow (copy this)

Use this checklist whenever you need to set up or debug a camera in any engine or raw API:

1. **Establish your coordinate system.** Know whether your engine is right-handed (OpenGL, Godot, WebGL) or left-handed (DirectX, Unity by default — though Unity's camera actually looks down +Z in view space, not −Z). Know whether Y-up or Z-up is world up (OpenGL/Unity/Godot = Y-up; Unreal = Z-up).

2. **Place your camera in the scene.** Set the eye position, look-at target, and up vector. Compute (or let the engine compute) the LookAt / view matrix.

3. **Choose perspective vs orthographic.** Use perspective for 3D spatial experiences. Use orthographic for 2D, isometric, or UI cameras.

4. **Set FOV (perspective only).** Start at 60°–75° vertical for a natural feel. Widen for action games. Narrow for sniper/aim-down-sights states (a separate camera or a shader trick).

5. **Set near and far planes.** Start conservatively: near = 0.1 (or smallest meaningful distance in your world), far = 1000 (or the furthest thing a player will ever see). Then tighten near/far ratio if you experience z-fighting.

6. **Set aspect ratio.** In most engines this is automatic. In a raw API, pass `viewport_width / viewport_height`.

7. **Assemble MVP.** Precompute `P * V * M` and pass to the shader (or pass M, V, P separately if the shader needs intermediate spaces for lighting).

8. **Verify in viewport.** If something looks wrong: check handedness, check near/far, check whether Y is flipped (NDC Y-axis convention), check whether the model matrix is correct (L02 lesson).

9. **Add frustum culling.** Extract frustum planes from the view-projection matrix. Test bounding volumes before issuing draw calls.

10. **Tune for the game type.** For fast gameplay: push near plane slightly out. For open-world: use depth fog + level streaming + reverse-Z. For 2D: lock to orthographic, set view box from world bounds.

---

## Produce the Artifact

The lesson handle: *trace a single vertex from local space all the way to a screen pixel, and justify camera settings for a specific game.*

Work through this example out loud (or on paper). The game: a third-person action RPG. The scene: a sword hilt vertex on the player's weapon.

### Step 1 — Local Space

The vertex is defined in the sword's local coordinate system. Suppose it is at position `(0.05, 0.8, 0.0, 1.0)` in homogeneous coordinates — a point 0.05 units right of the blade centre, 0.8 units up from the pommel.

### Step 2 — World Space (apply Model matrix M)

The sword is held by the character, who stands at world position `(10, 0, −5)` and faces some direction. The sword's model matrix encodes the combined transforms of the character skeleton's hand bone. After `M * local_vertex`, the vertex has a world-space position — say it works out to `(10.08, 1.4, −5.1, 1.0)`.

### Step 3 — View Space (apply View matrix V)

The camera is positioned behind and above the player: eye = `(10, 2.5, −2)`, looking at `(10, 1, −5)`, up = `(0, 1, 0)`. Applying the LookAt matrix transforms the world so the camera is at the origin. The sword hilt vertex is now expressed in camera space — some position like `(0.08, −0.5, −3.2, 1.0)`, meaning the point is slightly right of centre, half a unit below the camera's horizon, and 3.2 units in front of the lens.

### Step 4 — Clip Space (apply Projection matrix P)

The game uses a 75° vertical FOV, 16:9 aspect (≈1.778), near = 0.3, far = 800. Apply the perspective projection matrix:

- The focal-length term `f = 1/tan(37.5°) ≈ 1.303`.
- X is scaled by `f/aspect ≈ 0.733`.
- Y is scaled by `f ≈ 1.303`.
- Z is remapped by the near/far formula.
- W is set to `−view_z = −(−3.2) = 3.2`.

Clip position might be approximately `(0.059, −0.652, 3.198, 3.2)`.

### Step 5 — Perspective Divide → NDC

Divide all components by W = 3.2:

```
NDC = (0.059/3.2, -0.652/3.2, 3.198/3.2, 1.0)
    ≈ (0.018, -0.204, 0.999, 1.0)
```

NDC X ≈ 0.018 means slightly right of screen centre. NDC Y ≈ −0.204 means slightly below screen centre (in OpenGL, −Y is below). NDC Z ≈ 0.999 means very far back in the depth range (close to far plane — not quite right for a sword only 3.2 units away; the actual Z remapping formula would give a more typical mid-range value; the numbers here are illustrative).

### Step 6 — Viewport Transform → Screen Pixel

The viewport is 1920×1080, origin at top-left (OpenGL typically origin bottom-left, but let us use a Y-flipped convention for clarity):

```
screen.x = (0.018 + 1) * 0.5 * 1920 ≈ 977  (just right of centre)
screen.y = (-(-0.204) + 1) * 0.5 * 1080 ≈ 650  (slightly below centre)
```

The sword hilt vertex maps to approximately pixel (977, 650).

### Justification of Camera Settings

For a third-person action RPG:

- **Perspective projection** — correct choice. Players need spatial depth cues to judge jumping gaps, dodging attacks, and reading the battlefield.
- **75° vertical FOV** — appropriate for a third-person game. Wide enough to see the character's surroundings, not so wide as to feel fish-eyed. Many third-person games allow the player to adjust FOV between 60°–90°.
- **Near = 0.3** — close enough that the camera does not clip into the character's back when zoomed in, but far enough to maintain reasonable depth precision.
- **Far = 800** — the game has large outdoor zones but uses distance fog beyond 400 units, so rendering beyond 800 is wasteful. The near/far ratio is 800/0.3 ≈ 2667 : 1, well within safe precision limits for a 24-bit depth buffer.
- **Orthographic** would be wrong here — it would strip depth cues and make the game feel like an isometric sprite game, breaking the 3D experience.

Repeat this exercise with any game scenario you like: a space sim (extreme far, reverse-Z mandatory), a 2D platformer (orthographic, locked aspect), a first-person shooter (tight near, wide-to-moderate FOV, fog-capped far).

---

## Pitfalls

1. **Near plane set to zero or near-zero (e.g., near = 0.001).**
   *Fix:* Never set near to zero — it causes the perspective matrix to divide by zero and produces infinities. Set near to the smallest physically meaningful value in your scene. If objects really need to get within millimetres of the camera (a VR hand controller, a sword swipe), consider a custom near-clip solution or a separate camera with its own frustum for that element.

2. **Near/far ratio is too large (e.g., 0.001/100,000 = ratio of 100,000,000 : 1).**
   *Fix:* Z-fighting will be severe. Tighten the ratio. Use fog or streaming to hide the missing far geometry. Consider reverse-Z for unavoidably large scenes.

3. **Forgetting aspect ratio, or using the wrong one.**
   *Fix:* Always compute `viewport_width / viewport_height` freshly, and update the projection matrix when the window resizes. A wrong aspect ratio makes everything squish or stretch.

4. **Mixing up left-handed and right-handed coordinate systems.**
   *Fix:* Establish the convention for your engine/API once, write it down, and never cross-contaminate. OpenGL is right-handed. DirectX is left-handed. Unity's vertex shaders use a mix depending on backend. If your scene appears mirrored, this is likely culprit number one.

5. **Confusing NDC Y-axis direction.**
   *Fix:* OpenGL NDC has Y=+1 at the top. Vulkan NDC has Y=+1 at the bottom. WebGPU follows Vulkan. If your render-to-texture result is upside down, flip the viewport, not the texture sampling, or use the API's provided correction mechanism.

6. **Placing the camera exactly at the look-at target.**
   *Fix:* If `eye == center`, the forward vector has length zero and LookAt produces a degenerate matrix. The scene goes blank or explodes. Always ensure `eye != center`. If you want a stationary camera looking at itself, add a tiny offset.

7. **Providing an up vector that is parallel to the forward vector.**
   *Fix:* If `up` and `forward` are parallel (e.g., looking straight up while using world-up `(0,1,0)` as up), the cross product is zero and the right vector is undefined. Handle this case by swapping to an alternate up vector (e.g., use `(0,0,1)` when looking straight up or down). Most engine camera controllers handle this automatically with a "gimbal lock avoidance" check.

8. **Not rebuilding the projection matrix on window resize.**
   *Fix:* Aspect ratio changes when the window is resized. If you bake the projection matrix once at startup, everything will stretch when the user resizes the window. Listen for the resize event and recompute `P`.

9. **Sending the MVP in the wrong order to the shader.**
   *Fix:* Matrix multiplication is not commutative. `P*V*M` and `M*V*P` produce different results (the latter is nonsense). Additionally, some APIs (GLSL/OpenGL) treat vectors as column vectors (multiply from the right: `M * v`), while some older or custom engines use row vectors (multiply from the left: `v * M`). Know which convention your shader language uses and be consistent.

10. **Using perspective projection for a 2D / UI camera.**
    *Fix:* A perspective camera applied to UI makes elements scale with "distance" — a button moved 1 unit further in Z looks smaller. Use orthographic for any 2D or UI layer. Most engines have a separate camera or canvas system specifically for this.

---

## Terms Used

- **View space (eye space / camera space):** The coordinate system where the camera is at the origin, looking down −Z (or +Z, depending on API convention). All distances and directions are measured relative to the camera.

- **View matrix (V):** The 4×4 matrix that transforms vertices from world space into view space. It is the inverse of the camera's model matrix — equivalently, it "undoes" the camera's position and orientation.

- **LookAt matrix:** A specific way to construct the view matrix given three inputs: the camera's eye position, the point it looks at (target/center), and an up hint vector.

- **Perspective projection:** A projection that divides X and Y by depth, making distant objects appear smaller. Used for 3D spatial scenes. Produces a frustum view volume.

- **Orthographic projection:** A projection that maps a rectangular box to NDC without any depth-based scaling. Objects look the same size regardless of distance. Used for 2D, UI, and technical views.

- **Projection matrix (P):** The 4×4 matrix that transforms vertices from view space into clip space, encoding either perspective or orthographic projection.

- **Field of view (FOV):** The angle subtended by the camera's view cone, typically given as vertical FOV in degrees. Wider FOV = more scene visible, more distortion. Narrower = telephoto effect.

- **Aspect ratio:** The ratio of viewport width to height (e.g., 16/9 ≈ 1.778). Applied in the projection matrix to prevent stretching.

- **Near clip plane:** The minimum depth at which geometry is rendered. Geometry closer than `near` is clipped.

- **Far clip plane:** The maximum depth at which geometry is rendered. Geometry beyond `far` is discarded.

- **View frustum:** The truncated pyramid (or box, for orthographic) defining the camera's visible volume. Bounded by six planes: near, far, left, right, top, bottom.

- **Frustum culling:** Discarding draw calls for objects entirely outside the frustum before submission to the GPU.

- **Clip space:** The coordinate space after the projection matrix and before the perspective divide. Vertices are tested against `−w ≤ x,y,z ≤ w`; those outside are clipped.

- **Homogeneous coordinates:** A 4-component representation (x, y, z, w) that allows affine transforms (including translation) to be expressed as matrix multiplications. The W component enables the perspective divide.

- **Perspective divide (homogeneous divide):** The hardware step that divides clip-space coordinates (x, y, z) by W to produce NDC. This is where the "things far away look small" division actually occurs.

- **NDC (Normalised Device Coordinates):** The standardised coordinate space after the perspective divide. Visible geometry lies in the [−1, 1] cube (with Z in [0, 1] for some APIs). All GPU APIs share this concept, though axis signs and Z ranges vary.

- **Viewport transform:** The mapping from NDC to screen (pixel) coordinates, defined by the viewport rectangle (x, y, width, height).

- **Depth buffer (z-buffer):** A per-pixel buffer storing the depth (NDC Z, remapped to hardware range) of the frontmost fragment that has been rendered so far. Used to determine which surface wins each pixel.

- **Z-fighting:** Visible flickering caused by two surfaces having depth values too close for the depth buffer's floating-point precision to distinguish.

- **Near/far ratio:** The ratio `far / near`. The primary driver of depth precision. Smaller ratios preserve more precision across the depth range.

- **Reverse-Z:** A technique that flips the depth buffer range (near maps to 1.0, far maps to 0.0) to exploit floating-point precision near zero, greatly improving depth precision throughout the scene.

- **MVP matrix:** The combined product `P × V × M`, transforming a vertex from local space to clip space in a single matrix multiplication.

---

## Going Deeper

### Practice before the next rung

1. **Implement a LookAt camera from scratch** in a WebGL, OpenGL, or raw WebGPU sketch. No engine help. Pass the view matrix to a shader and orbit the camera around a cube using keyboard input.

2. **Break the near/far ratio deliberately.** Set near = 0.001, far = 100000, and drop two coplanar quads at the same depth. Watch z-fighting appear. Then tighten the ratio until it disappears.

3. **Toggle between perspective and orthographic** in the same scene at runtime. Notice what happens to perceived depth and size. Try to implement an animated lerp between the two (hint: interpolate the FOV angle toward zero, or interpolate the matrix terms — careful, this is non-trivial for a true blend).

4. **Extract the six frustum planes** from your combined view-projection matrix and write a CPU-side sphere-vs-frustum test. Log "culled!" for any sphere that fails the test.

5. **Research reverse-Z.** Try it in your scratch project: negate the Z range in the projection matrix, flip the depth test, and verify you get no z-fighting where you previously had it.

### Deeper reading

- "Fundamentals of Computer Graphics" (Shirley & Marschner) — Chapters 7–8 cover viewing and projection with derivations.
- "Real-Time Rendering, 4th edition" (Akenine-Möller et al.) — Chapter 4 (Transforms) and Chapter 22 (Depth buffers, precision).
- Nathan Reed's article "Depth Precision Visualised" (realtimecollisiondetection.net and reedbeta.com/blog/) — the clearest visual explanation of depth distribution and reverse-Z.
- The OpenGL 4.6 spec and the WebGPU spec both contain precise definitions of the NDC cube and depth range for their respective APIs.
- Luca Piro's "The Perspective and Orthographic Projection Matrix" on songho.ca — step-by-step derivation of both matrices.

### Bridge to L08

You now know how to take a vertex through all four coordinate spaces and land it on a screen pixel. But we have been working with bare vertices, imagining geometry as abstract points in space. In L08, you will finally populate that space with real visual content: **meshes** (the triangle-soup data structure that stores geometry), **materials** (which describe how a surface interacts with light), **textures** (the images that give surfaces colour, roughness, normality, and more), and the basics of **lighting** (how the GPU computes shading per pixel). You will also learn how to import assets — FBX, GLTF, OBJ — from external tools into your engine, and what can go wrong in that pipeline. The spatial machinery you have built over the last seven rungs is exactly what makes it possible to talk meaningfully about light direction, surface normals in view space, UV-mapped textures in world space, and every other concept in rasterised shading.
