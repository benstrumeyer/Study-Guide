# 3D Game Development — Math, Transforms, and Worlds in Space — Dictionary

Plain-English definitions for every term a learner encounters across the 10-rung ladder on 3D math, transforms, and spatial reasoning for game development.

---

## A

**Albedo map** — A texture that stores the base color of a surface under neutral lighting, without any lighting information baked in. In the PBR workflow it is sometimes called the diffuse or base-color map.

**Ambient lighting** — A constant, directionless light contribution added to every surface to simulate indirect light bouncing around the environment. In real-time engines it is typically a simple color value or a low-frequency environment probe rather than a true global-illumination solution.

**Ambient occlusion (AO) map** — A grayscale texture that stores how much ambient light reaches each point on a surface; dark areas are occluded by nearby geometry. It is baked from scene geometry and multiplied over the albedo in the PBR workflow to add contact shadow detail cheaply.

**Aspect ratio** — The ratio of a viewport's width to its height (e.g., 16:9). The projection matrix uses it to prevent objects from appearing stretched or squashed when the screen is not square.

**Axis** — One of the three perpendicular reference lines (x, y, z) that define a coordinate system. Every point in 3D space is located by measuring distances along all three axes from the origin.

**Axis-angle representation** — A way to describe a rotation as a unit vector (the axis to spin around) plus a scalar angle (how far to spin). It is intuitive to author and can be converted to a quaternion when math is needed.

---

## B

**Baked lighting** — Pre-computed lighting stored in lightmaps or vertex colors so the GPU does not need to evaluate it at runtime. It is fast at render time but static; moving objects or dynamic lights cannot participate in baked light correctly.

**Basis vectors** — A set of vectors that define the orientation of a coordinate frame. In a standard 3D frame the three mutually perpendicular unit vectors right, up, and forward form an orthonormal basis. The columns of a rotation matrix are the transformed basis vectors.

**Batching / static batching** — Combining multiple draw calls into one by merging geometry or instancing it, so the CPU submits less work to the GPU per frame. Objects must share a material and, for static batching, must not move at runtime.

**Blockout / greybox** — An early level-design phase where rough placeholder geometry (cubes, ramps, cylinders) is used to establish spatial layout, flow, and scale before any final art is placed. Iterating at this stage is cheap.

---

## C

**Capsule collider** — A collision shape made of a cylinder capped at both ends by hemispheres. It is the standard shape for character controllers because it slides smoothly over steps and slopes without catching on edges.

**Camera** — In 3D rendering, a virtual observer defined by a position, orientation, and projection parameters. The camera produces the view matrix and projection matrix that transform world-space geometry into what appears on screen.

**Cartesian coordinate system** — A coordinate system in which position is measured along a fixed set of perpendicular axes meeting at an origin. In 3D this gives the familiar (x, y, z) triple for every point.

**Character controller** — A game-engine component that moves a character through the world using explicit collision detection and response rather than full rigid-body physics simulation. It gives the developer precise control over movement feel at the cost of some physical realism.

**Clip planes (near and far)** — The two planes that bound the view frustum along the camera's depth axis. Geometry closer than the near plane or farther than the far plane is clipped and not rendered. The ratio of far to near affects depth-buffer precision.

**Clip space** — The coordinate space after the projection matrix has been applied but before the perspective divide. The GPU clips triangles against the clip-space cube before dividing by w.

**Collision response** — What happens when two colliders overlap or touch: the engine resolves the overlap by separating objects, applying forces, or (for kinematic controllers) sliding along the surface.

**Color space (sRGB vs linear)** — sRGB is the perceptually-uniform encoding used by most monitors and texture files; linear is the mathematically correct space for lighting calculations. Engines perform lighting in linear space and then apply gamma correction (or a tone-mapper) before displaying, so albedo textures should be imported as sRGB and other data textures (normal maps, roughness, etc.) as linear.

**Composition (transform)** — Combining multiple transforms into one by multiplying their matrices (or chaining their quaternions). The result is a single transform equivalent to applying them in sequence.

**Coordinate system** — A reference frame that assigns a unique set of numbers to every point in space. In 3D game development this almost always means a right-handed or left-handed Cartesian system with three orthogonal axes and a shared origin.

**Cross product** — A binary operation on two 3D vectors that produces a third vector perpendicular to both. Its direction follows the right-hand rule (or left-hand rule in a left-handed system) and its magnitude equals the area of the parallelogram the two vectors span. Used to compute surface normals and construct orthonormal bases.

**Culling (frustum)** — Discarding objects or triangles that lie entirely outside the camera's view frustum before sending them to the GPU. This saves GPU time on geometry that would never appear on screen.

**Culling (occlusion)** — Discarding objects that are completely hidden behind other opaque objects. More expensive than frustum culling to compute (requires precomputed visibility or hardware queries) but can save significant GPU work in dense scenes.

---

## D

**deltaTime** — The elapsed time in seconds between the current frame and the previous frame. Multiplying any per-frame movement or speed value by deltaTime makes motion frame-rate-independent: a character moves the same distance per real second regardless of how fast the game runs.

**Depth buffer (z-buffer)** — A per-pixel buffer that stores the depth of the closest rendered fragment at each screen pixel. During rasterization each new fragment's depth is tested against the stored value; if it is closer, it overwrites the pixel and updates the buffer. This achieves hidden-surface removal.

**Depth precision** — How finely the depth buffer can distinguish objects at different depths. Precision is distributed unevenly across the frustum (denser near the camera, sparse far away) and degrades when the near-plane is too close to zero or the far/near ratio is very large.

**Direction vector** — A vector used to express orientation or heading rather than position. Direction vectors have meaningful direction but their magnitude is often normalized to 1 (unit vector). Contrast with position vector.

**Directional light** — A light source that illuminates all geometry from the same direction with parallel rays, simulating a distant source like the sun. It has no position in the scene; only its direction and color matter.

**Displacement (B − A)** — The vector you get by subtracting position A from position B. It points from A toward B and its magnitude is the distance between them. The fundamental operation for "what direction do I move to get from here to there."

**Dot product** — A binary operation on two vectors that returns a scalar equal to the product of their magnitudes times the cosine of the angle between them. A positive value means the vectors point roughly the same way; zero means they are perpendicular; negative means they point away from each other. Used for facing tests, lighting calculations, and projections.

**Draw call** — A command the CPU sends to the GPU to render a batch of geometry with a particular material. Reducing draw calls is a common performance optimization because each one has CPU overhead.

---

## E

**Edge** — A line segment connecting two vertices in a mesh. Edges define the boundaries of faces and are visible in wireframe view.

**Euler angles** — Representing a rotation as three angles around three axes applied in a specific order (e.g., yaw around Y, then pitch around X, then roll around Z). Easy to author and display in editors but prone to gimbal lock and order-dependence.

---

## F

**Face / triangle** — The smallest polygon unit in a mesh. Real-time meshes are almost always triangulated (converted to triangles) before the GPU draws them because the GPU's rasterizer requires convex polygons.

**FBX** — A binary 3D file format by Autodesk widely used for exchanging meshes, rigs, and animation between digital-content-creation tools and game engines. Import pitfalls include unit scale differences, axis conventions, and pivot offsets.

**Field of view (FOV)** — The angle (usually vertical, sometimes horizontal) subtended by the camera's view frustum. A wider FOV shows more of the scene but increases perspective distortion at the edges; a narrower FOV looks more telephoto.

**Forward axis** — The direction a camera, character, or object treats as "forward." Different engines use different conventions: Unity uses +Z local forward, Unreal uses +X, Godot uses −Z. Knowing the convention is necessary when constructing direction vectors from transforms.

**Forward vector** — One of the three basis vectors of an object's local coordinate frame; the direction the object is "looking." Obtained from the object's rotation matrix or quaternion. In first-person cameras it is the direction the player is facing.

**Frame-rate-independent movement** — Movement logic that produces the same real-world result at any frame rate, achieved by multiplying velocities by deltaTime so the update is proportional to elapsed time rather than per-frame.

**Frustum** — The truncated-pyramid volume visible to the perspective camera, bounded by the near plane, far plane, and four side planes. Objects outside the frustum are clipped or culled.

---

## G

**Gimbal lock** — A loss of one rotational degree of freedom that occurs with Euler angles when two rotation axes become aligned after applying intermediate rotations. The result is that certain orientations cannot be reached by small incremental changes, causing undesirable snapping or interpolation artifacts.

**glTF (GL Transmission Format)** — An open, JSON-based 3D file format designed for efficient runtime use. It is the recommended interchange format for web and many modern engines because it natively supports PBR materials, animations, and extensions without proprietary tooling.

**Global illumination (GI)** — Lighting that accounts for light bouncing off surfaces and illuminating other surfaces indirectly. Full real-time GI is expensive; engines typically approximate it with baked lightmaps, light probes, or screen-space techniques.

**Gravity** — In game movement, a constant downward acceleration applied to characters not grounded. Simulated by accumulating a vertical velocity component each frame (multiplied by deltaTime) and applying it to the controller's movement.

**Grounded state** — A flag or property that indicates whether a character is currently standing on solid ground. Used to decide whether to apply gravity, whether jumping is allowed, and whether to play a landing animation.

**Ground detection** — The logic that determines whether a character is on the ground, typically by casting a short ray or shape downward from the character's base and checking for a collision hit.

---

## H

**Homogeneous coordinates** — A four-component representation (x, y, z, w) used so that 3D translations can be expressed as matrix multiplication. A point has w = 1; a direction vector has w = 0 (so translations have no effect on it). Dividing x, y, z by w recovers the 3D Cartesian position.

---

## I

**IBL (Image-Based Lighting)** — Using an environment map (typically an HDR panorama of the real world or a rendered scene) as a light source. Convolved versions of the map supply diffuse irradiance and specular reflections in the PBR workflow.

**Identity matrix** — The square matrix that, when multiplied by any vector or matrix, leaves it unchanged. The 4×4 identity has 1s on the diagonal and 0s elsewhere; it represents a transform with no translation, no rotation, and uniform scale of 1.

**Index buffer** — A GPU buffer that stores triangle connectivity as indices into the vertex buffer, allowing vertices shared by multiple triangles to be stored only once. This reduces memory and vertex-processing work.

**Instancing (GPU instancing)** — A GPU feature that renders many copies of the same mesh in a single draw call, with per-instance data (position, color, scale) supplied in a buffer. Essential for rendering repeated objects like trees, grass, or particles efficiently.

**Inverse matrix** — The matrix M⁻¹ such that M × M⁻¹ = I (the identity). Applying the inverse transform "undoes" the original transform. Used to convert positions from world space back to local space, and to build the view matrix from the camera's world transform.

---

## J

**Jumping** — Initiating upward velocity on a grounded character. Implemented by setting or adding a positive vertical velocity component when a jump input is detected and the character is grounded; gravity then decelerates and reverses this velocity over subsequent frames.

---

## K

**Kinematic character controller** — A character controller that moves by explicit code-driven commands (velocity, displacement) and resolves collisions through shape-casting rather than physics forces. Offers predictable, game-feel-tunable movement. Compare with rigidbody-driven movement.

---

## L

**Left-handed coordinate system** — A coordinate convention in which, when the index finger points along +X and the middle finger along +Y, the thumb points along +Z (into the screen). DirectX and Unity use left-handed systems. The cross-product direction is reversed relative to right-handed systems.

**Level of detail (LOD)** — Using lower-polygon or lower-resolution versions of a mesh and its textures when the object is far from the camera. The engine swaps between LOD levels automatically based on screen-size thresholds, reducing GPU load for distant objects.

**Level streaming** — Loading and unloading portions of a large world dynamically as the player moves through it, rather than loading everything at once. Keeps memory usage bounded and allows open-world games with large draw distances.

**Light probe** — A small data structure placed in the scene that captures the local lighting environment (typically as spherical harmonics) so that dynamic objects in that area receive indirect light that roughly matches the baked GI in the surrounding static geometry.

**Lightmap** — A texture that stores pre-computed lighting (direct and indirect) for static geometry. The UV layout used for lightmaps is separate from the surface UVs used for albedo textures.

**Linear color space** — A color representation where numerical values are proportional to physical light intensity. Lighting math must be done in linear space; values from sRGB textures must be converted to linear before being used in shader calculations.

**Local space** — The coordinate frame defined relative to an object itself, with the object's pivot at the origin. A child's position (0, 1, 0) in local space means "1 unit along the parent's up axis," regardless of where the parent is in the world.

**Look-at / look-rotation** — A rotation that orients an object so its forward axis points toward a target position. Implemented by computing the forward direction vector, then constructing a rotation from that vector and a reference up vector.

---

## M

**Magnitude / length** — The length of a vector, computed as the square root of the sum of the squares of its components: |v| = √(x² + y² + z²). Used to measure distance or speed, and as the divisor in normalization.

**Material** — A set of shader parameters and texture references that describe how a surface looks. In a PBR workflow a material typically includes albedo, metallic, roughness, normal, and AO maps along with other scalar parameters.

**Matrix** — A rectangular array of numbers. In 3D graphics, the 4×4 matrix is the standard container for a full transform (rotation, scale, translation) in homogeneous coordinates. Multiplying a matrix by a vector applies the transform to a point or direction.

**Matrix multiplication** — The operation of composing two matrices into one that represents applying both transforms in sequence. It is associative but not commutative: A × B ≠ B × A in general.

**Mesh** — The geometric representation of a 3D object as a collection of vertices connected into triangles (faces). A mesh by itself has no material; it just defines shape.

**Metallic map** — A grayscale PBR texture that indicates whether a surface is a metal (value near 1) or a dielectric/non-metal (value near 0). Metals reflect their albedo color into specular highlights; dielectrics reflect a neutral specular.

**Model matrix (world matrix)** — The 4×4 matrix that transforms vertex positions from the object's local space into world space. It encodes the object's position, rotation, and scale in the world.

**Move-and-slide** — A character-controller movement operation (popularized in Godot's API) that moves the character along a velocity vector and, on collision, slides along the surface rather than stopping dead. Internally it iterates shape-casts and resolves contacts.

**MVP (Model-View-Projection)** — The three matrices composed together to transform a mesh vertex from local space all the way to clip space: clip_pos = P × V × M × local_pos.

---

## N

**Navigation mesh (navmesh)** — A 2.5D polygon mesh that represents the walkable surfaces of a level, used by pathfinding algorithms (typically A*) to compute routes for AI agents. It is baked from level geometry and must be rebuilt when static geometry changes.

**NDC (Normalized Device Coordinates)** — The coordinate space after the perspective divide, where x, y, and z all range from −1 to 1 (or 0 to 1 in some APIs for z). The GPU uses NDC to map geometry onto the screen.

**Non-commutativity** — The property that order matters for an operation. Matrix multiplication and quaternion multiplication are both non-commutative: rotate-then-translate produces a different result than translate-then-rotate.

**Normal map** — A texture that encodes per-pixel surface normal directions as RGB colors, allowing shaders to simulate fine surface detail and micro-geometry without adding polygons. Usually stored in tangent space so it works regardless of object orientation.

**Normalization** — Dividing a vector by its magnitude to produce a unit vector of length 1. Necessary before using a vector purely as a direction, and required for quaternions to represent valid rotations.

---

## O

**OBJ** — A simple, human-readable ASCII 3D file format. Widely supported but lacks animation and does not natively encode PBR material data. Common pitfalls on import are scale and Y-up vs Z-up axis differences.

**Occlusion culling** — See *Culling (occlusion)*.

**Origin** — The point (0, 0, 0) in a coordinate system. All positions are measured as offsets from the origin. Each local coordinate frame has its own origin, which is the object's pivot point in world space.

**Orthographic projection** — A projection that maps 3D geometry to the screen with parallel (non-converging) lines, so objects appear the same size regardless of depth. Used for 2D games, UI, top-down views, and technical drawings.

**Orthonormal basis** — A set of three mutually perpendicular unit vectors (right, up, forward) that define a coordinate frame. The columns of a rotation matrix form an orthonormal basis.

---

## P

**Parent-child hierarchy** — A relationship in a scene graph where a child object's transform is defined relative to its parent. Moving or rotating the parent automatically moves or rotates all its children, making grouped manipulation easy.

**PBR (Physically Based Rendering)** — A shading model and asset pipeline that approximates real light physics using measured material properties (albedo, metallic, roughness) so that assets look plausible under any lighting condition. The dominant workflow in modern game engines.

**Perspective divide** — Dividing the clip-space x, y, z components by the w component to produce NDC coordinates. This is what causes far-away objects to appear smaller; larger w means more shrinkage.

**Perspective projection** — A projection that simulates how a camera or eye perceives the world: parallel lines converge and distant objects appear smaller. Produces realistic depth cues; controlled by FOV and aspect ratio.

**Pivot** — The local-space origin of an object; the point around which rotation and scale are applied. If a pivot is off-center, rotating the object will also appear to translate it. Setting pivots correctly in DCC tools before export avoids frustrating import issues.

**Point (position)** — A specific location in space, represented as coordinates (x, y, z). Points have position but no direction or magnitude. Contrast with vectors, which represent displacement or direction.

**Point light** — A light source that emits light equally in all directions from a single point in space, like a bare light bulb. Light intensity falls off with distance (typically quadratically in physical models).

**Position vector** — A vector whose tip, starting from the origin, marks a specific point in space. It encodes location rather than direction or displacement.

**Profiling** — Measuring where the CPU and GPU spend time in a frame using engine or platform tools (e.g., Unity Profiler, Unreal Insights, RenderDoc, platform GPU analyzers). Profiling is mandatory before optimizing; guessing where the bottleneck is leads to wasted effort.

**Projection matrix** — The 4×4 matrix that transforms view-space geometry into clip space, encoding perspective (or orthographic) distortion, FOV, aspect ratio, and clip-plane distances.

---

## Q

**Quaternion** — A four-component mathematical object (x, y, z, w) used to represent rotations in 3D. Unit quaternions avoid gimbal lock, compose efficiently, and interpolate smoothly with slerp. They are the runtime rotation representation used internally by all major game engines.

---

## R

**Real-time lighting** — Lighting computed every frame on the GPU, so it responds to moving lights and objects. More expensive than baked lighting but dynamic.

**Reflection probe** — A pre-rendered or real-time cubemap placed in the scene that supplies local specular reflections for nearby objects. Without probes, PBR objects use the skybox for reflections regardless of surroundings.

**Right-hand rule (coordinate systems)** — A mnemonic for right-handed coordinate systems: if you curl the fingers of your right hand from +X toward +Y, the thumb points toward +Z.

**Right-hand rule (cross product)** — A mnemonic for the direction of a cross product A × B: point the fingers of the right hand along A, curl them toward B, and the thumb points in the direction of the result.

**Right-handed coordinate system** — A coordinate convention in which the cross product of +X and +Y points along +Z (out of the screen in a standard math layout). OpenGL and Godot use right-handed systems. The positive rotation direction is counter-clockwise when looking from the positive end of the axis.

**Right vector** — One of the three basis vectors of a coordinate frame; the direction to the object's local "right." Combined with forward and up to form the complete orthonormal basis.

**Rigidbody** — A physics object whose motion is fully simulated by the physics engine (forces, torques, collisions, constraints). Offers realistic physical responses but less direct control than a kinematic character controller.

**Root motion** — Animation-driven movement where the character's displacement comes from the animation clip itself (the root bone translates through world space), rather than from code-applied velocity. Produces naturally matched footsteps but requires careful integration with the controller.

**Rotation matrix** — A 3×3 (or 4×4 homogeneous) matrix whose columns are the three rotated basis vectors of a frame. Multiplying a vector by a rotation matrix rotates it. Rotation matrices are orthonormal: their inverse equals their transpose.

**Roughness map** — A grayscale PBR texture that controls how rough or smooth a surface is. Rough surfaces scatter reflected light broadly (dull appearance); smooth surfaces produce sharp, mirror-like reflections.

---

## S

**Scalar** — A single number (no direction), used to scale or weight a vector. Multiplying a vector by a scalar changes its magnitude without changing its direction (if the scalar is positive).

**Scale** — One of the three components of a transform that enlarges or shrinks an object along its axes. Non-uniform scale (different values per axis) can create shear when combined with rotation and causes the normal matrix to differ from the model matrix.

**Scene graph** — The tree-structured hierarchy of objects (nodes) in a scene. Each node has a transform relative to its parent. The engine traverses this tree each frame to compute world transforms and determine draw order.

**Scene composition** — Arranging objects, lights, terrain, and effects in a level to create intended gameplay spaces and visual experiences. At scale this requires a clear naming convention and hierarchy organization to remain maintainable.

**Shader** — A small GPU program that computes how a surface is lit and colored (fragment/pixel shader) or where vertices are positioned (vertex shader). Materials are parameterized wrappers around shaders.

**Shadow map** — A depth texture rendered from the light's point of view. When rendering the scene from the camera, each fragment's position is projected into this texture to test whether it is in shadow. The resolution of the shadow map directly affects shadow quality.

**Slerp (Spherical Linear Interpolation)** — Interpolation between two quaternions (or unit vectors) that follows a constant-angular-speed arc on the unit sphere. Produces smooth, artifact-free rotation blending; the correct way to interpolate rotations. Contrast with naive linear interpolation of Euler angles, which produces uneven speed and potentially wrong paths.

**Slope limit** — A maximum incline angle a character controller will treat as walkable ground. Steeper slopes cause the character to slide rather than stand.

**Space / coordinate space** — A specific coordinate frame within which positions and directions are expressed. Common spaces in game engines: local/object space, world space, view/camera space, clip space, screen space.

**Spot light** — A light source that emits a cone of light in one direction from a point in space, like a flashlight or stage spotlight. Defined by position, direction, inner and outer cone angles, and falloff.

**Step offset** — The maximum height of a vertical obstacle a character controller will automatically step over (e.g., a curb). Below this height the controller moves up; above it the controller is blocked.

**Surface normal** — A unit vector perpendicular to a surface at a given point, used in lighting calculations to determine the angle of incidence. Computed from a triangle's vertices using the cross product, and may be overridden by a normal map for detail.

---

## T

**Tangent** — A vertex attribute that, together with the normal and the cross-product of the two (the bitangent), defines the tangent space used to decode normal maps. Must be included in vertex data when normal mapping is used.

**Texture** — A 2D image sampled by a shader to supply surface detail — color, normals, roughness, and so on. Stored in GPU-compressed formats (BC, ASTC, ETC) in shipped builds to reduce memory bandwidth.

**Texture mapping** — The process of applying a 2D texture to a 3D surface by assigning UV coordinates to each vertex so the shader knows which part of the texture corresponds to each point on the mesh.

**Transform** — The combination of translation (position), rotation, and scale that describes where an object sits in space and how it is oriented and sized. In code, usually exposed as a component with position, rotation, and scale properties and convenience methods for conversion between spaces.

**Transform hierarchy** — See *Scene graph* and *Parent-child hierarchy*.

**Translation** — The component of a transform that moves an object to a new position in space. In a 4×4 homogeneous matrix, translation is stored in the rightmost column (or bottom row, depending on convention).

**TRS order (Scale → Rotate → Translate)** — The standard convention for composing a local transform: scale first, then rotate, then translate. Applied in the opposite order in matrix form: T × R × S. Deviating from this order produces shear or incorrect results.

---

## U

**Unit vector** — A vector with magnitude exactly 1. Used whenever only direction matters. Normalized by dividing a vector by its magnitude.

**Up axis** — The axis treated as "up" in a given engine or tool. Unity and most game engines use Y-up; Blender's default 3D viewport is Z-up. Mismatches cause imported models to appear lying on their side or rotated 90 degrees.

**Up vector** — One of the three basis vectors of a coordinate frame; the direction treated as "up" in that frame. Also the reference-up hint passed to look-at / view-matrix functions to resolve the otherwise ambiguous roll angle.

**UV coordinates (UVs)** — A 2D coordinate pair (u, v) assigned to each vertex that maps the vertex to a position on a texture image. The UV layout determines which part of the texture appears where on the mesh surface.

**UV unwrapping** — The process of "unfolding" a 3D mesh's surface into a flat 2D layout so a texture can be painted on it without distortion or overlap. Done in DCC tools (Blender, Maya, etc.) before export.

---

## V

**Vector** — An ordered tuple of numbers representing a direction and magnitude in space. In 3D, a vector is (x, y, z). Unlike a point, a vector has no fixed location; it represents displacement or orientation.

**Vector addition** — Adding corresponding components of two vectors: (a + b) = (a.x + b.x, a.y + b.y, a.z + b.z). Geometrically, placing the tail of b at the tip of a and connecting the start of a to the tip of b. Used to combine displacements or velocities.

**Vector subtraction** — Subtracting a vector b from a: (a − b) = (a.x − b.x, a.y − b.y, a.z − b.z). Produces the vector pointing from b's position to a's position. The fundamental way to find a direction between two points.

**Velocity** — A direction vector scaled by a speed value, giving both the direction and rate of motion. In discrete-time simulations, position += velocity × deltaTime each frame.

**Vertex** — A point in 3D space that is one corner of a mesh polygon. A vertex carries attributes: at minimum a position, but often also a normal, UV coordinates, tangent, and vertex color.

**Vertex color** — Per-vertex color data embedded in a mesh. Used for vertex-painted blending (e.g., blending terrain materials), ambient occlusion baked at the vertex level, or other per-vertex data channels.

**View frustum** — See *Frustum*.

**View matrix** — The 4×4 matrix that transforms world-space coordinates into camera (view) space. Equivalent to the inverse of the camera's world transform. Built from the camera's position, look-at target, and up reference vector.

**View space (camera space)** — The coordinate frame in which the camera is at the origin looking along a fixed axis (typically −Z in OpenGL conventions). Lighting calculations are sometimes performed in view space.

**Viewport** — The rectangular region of the screen (or render target) to which NDC coordinates are mapped. Viewport transform converts NDC (−1 to 1) to pixel coordinates.

---

## W

**w component** — The fourth component of a homogeneous coordinate. For points w = 1 (allowing translation to affect them); for direction vectors w = 0 (making them translation-invariant). After projection, w holds the clip-space depth used in the perspective divide.

**World space** — The global coordinate frame of the entire scene. All objects' world transforms describe where they sit relative to the shared origin. Position data exchanged between independent systems (physics, audio, AI) is usually in world space.

**World matrix** — See *Model matrix*.

---

## X / Y / Z

**X axis** — By convention, the horizontal axis in most 3D coordinate systems. Positive X typically points to the right.

**Y axis** — By convention, the vertical axis in Y-up engines (Unity, Unreal, Godot). Positive Y typically points up.

**Yaw / Pitch / Roll** — The three Euler-angle rotation components around the vertical, lateral, and longitudinal axes respectively (borrowed from aviation). Yaw rotates left/right, pitch tilts up/down, roll spins around the forward axis.

**Z axis** — The depth axis. In right-handed Y-up systems (OpenGL, Godot) positive Z points toward the viewer; in left-handed Y-up systems (Unity, DirectX) positive Z points away from the viewer.

**Z-fighting** — A rendering artifact where two co-planar or nearly co-planar surfaces flicker because the depth buffer lacks precision to consistently determine which is closer. Avoided by pulling surfaces apart, increasing the near-plane distance, or using a reverse-Z depth buffer.

**Zero vector** — The vector (0, 0, 0) with no magnitude and no meaningful direction. Normalizing the zero vector is undefined and typically an error. Checked for explicitly when building direction vectors from positions that may coincide.
