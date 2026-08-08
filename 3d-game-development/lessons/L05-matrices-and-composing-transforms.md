# L05 — One Box That Holds a Whole Transform: The 4x4 Matrix

> **The universal passport of 3D graphics**: a single 4×4 matrix silently encodes every rotation, scale, and translation an object carries — and multiplying two of them composes their transforms in one shot.

**Tier:** Intermediate  ·  **Lesson handle:** Explain how a single 4x4 matrix encodes an object's full TRS, how multiplying parent-by-child matrices produces world placement, and identify why M*v differs from v*M across different engines and graphics APIs.

---

## Intuition

Imagine you run a global shipping company. Every package has a "routing slip" attached to it. The slip says, in order: pick this up from warehouse shelf B-7, rotate it so the fragile-side-up label faces north, then drive it to the customer's address. Three separate instructions. Three separate pieces of paper.

Now imagine your logistics software collapses all three instructions — shelf location, rotation, destination — into a single barcode on one label. Scan the barcode and the whole journey is encoded. Hand the package to anyone, they scan it, and they know exactly what to do. No ambiguity, no sequencing errors, no lost middle step.

A 4×4 transformation matrix is that barcode. It is a single, self-contained object that encodes — simultaneously — how an object is scaled, how it is rotated, and where it is translated in space. Every vertex of your mesh gets multiplied by this matrix and comes out on the other side correctly placed in the world. The GPU does this multiplication millions of times per frame without batting an eye.

The intuition gets richer when you realize that if you have two such barcodes — say, a parent object's transform and a child object's local offset — multiplying the two matrices together produces a third barcode that encodes both transforms chained. You do not need to apply them one after the other. One matrix times another matrix equals the composed result. This is the engine of scene hierarchies, skeletal animation, camera transforms, and virtually everything else in 3D rendering.

---

## What's Actually Happening

### The Problem That Matrices Solve

Back in L04, you learned that every object lives in its own local space and that the engine translates, rotates, and scales it to produce its world-space position. You did that conceptually as three separate operations: scale first, then rotate, then translate. But code that applies three separate operations to every vertex is slow and brittle. What if you need to chain five levels of a scene hierarchy? Apply each level's transform sequentially to every vertex? That is O(vertices × depth) work, and worse, it requires knowing the full chain every time you touch a vertex.

Matrices solve both problems. They let you pre-compute the combined transform into a single object, then apply that single object to every vertex in one cheap multiply. And they let you chain any number of transforms into a single matrix by multiplying the matrices together — a one-time cost that does not grow with vertex count.

### Vectors and Linear Transforms

A linear transform is any operation on a vector that satisfies two rules: it preserves addition (transforming the sum equals the sum of the transforms), and it preserves scalar multiplication. Rotation and scale satisfy both rules. Translation does not — it is an affine operation, not a purely linear one.

A matrix is the natural way to represent a linear transform. For a 3D vector, you would normally need a 3×3 matrix. But because translation is not linear, a 3×3 matrix cannot represent it. This is the original problem that homogeneous coordinates solve.

### Homogeneous Coordinates and the w Component

Homogeneous coordinates are a mathematical trick borrowed from projective geometry that lets you represent an affine transform — rotation + scale + translation — as a single linear transform in one higher dimension.

The trick: instead of representing a 3D point as (x, y, z), represent it as (x, y, z, w). For a regular point in 3D space, set w = 1. For a direction vector that should not be translated, set w = 0.

Now your transform can live in a 4×4 matrix. When you multiply this matrix by your (x, y, z, 1) point, the translation encoded in the matrix's fourth column gets added in naturally — because the w = 1 multiplies against those translation entries and adds them to the result. When you multiply by a (x, y, z, 0) direction vector, the translation terms cancel out — because 0 times anything is 0 — and only the rotation and scale apply. The w = 0 trick is not magic; it follows directly from how matrix-vector multiplication works.

In practice, after a perspective projection pass the w component takes on a different meaning (it encodes depth for the perspective divide), but that is a later topic. For model and world transforms, just remember: w = 1 for points, w = 0 for directions and normals.

### The 4×4 Matrix Layout

A 4×4 matrix has 16 entries. For a pure TRS (Translation, Rotation, Scale) transform with no shear, those 16 entries are organized as follows, using column-major notation (the convention used by OpenGL, Vulkan, GLSL, and most math libraries):

```
| Rx*Sx   Ux*Sy   Fx*Sz   Tx |
| Ry*Sx   Uy*Sy   Fy*Sz   Ty |
| Rz*Sx   Uz*Sy   Fz*Sz   Tz |
|   0       0       0      1  |
```

Break this down column by column:
- **Column 0** (Rx, Ry, Rz, 0): The local X-axis (Right vector) of the object, scaled by the object's X scale.
- **Column 1** (Ux, Uy, Uz, 0): The local Y-axis (Up vector) of the object, scaled by the object's Y scale.
- **Column 2** (Fx, Fy, Fz, 0): The local Z-axis (Forward vector) of the object, scaled by the object's Z scale.
- **Column 3** (Tx, Ty, Tz, 1): The translation — where the origin of the object sits in the parent space.

This is not arbitrary. It is the direct consequence of what a matrix does to the standard basis vectors. If you multiply this matrix by the unit X vector (1, 0, 0, 0), you get the first column back. If you multiply by (0, 1, 0, 0), you get the second column. The matrix is, literally, the answer to the question: "Where do my local axes go in parent space?" The columns are the transformed basis vectors.

This insight is enormously useful for reading matrices by eye. Look at a 4×4 model matrix and you immediately know: where is the object sitting (column 3), which way is it pointing (column 2), which way is up for it (column 1), and how wide are its local axes (the lengths of columns 0–2 tell you scale). When you are debugging a wrong-facing enemy or a misaligned attachment point, this is where you look.

### Matrix-Vector Multiplication

When the GPU (or your CPU math code) multiplies a 4×4 matrix M by a 4-component vector v, it computes:

```
result.x = M[0][0]*v.x + M[0][1]*v.y + M[0][2]*v.z + M[0][3]*v.w
result.y = M[1][0]*v.x + M[1][1]*v.y + M[1][2]*v.z + M[1][3]*v.w
result.z = M[2][0]*v.x + M[2][1]*v.y + M[2][2]*v.z + M[2][3]*v.w
result.w = M[3][0]*v.x + M[3][1]*v.y + M[3][2]*v.z + M[3][3]*v.w
```

Each output component is a dot product of a row of the matrix with the input vector. In the column-major TRS matrix above, the bottom row is (0, 0, 0, 1), so result.w = v.w, which stays 1 for points and 0 for directions exactly as needed.

The translation term is the M[row][3] column — that is, M[0][3], M[1][3], M[2][3] — which are Tx, Ty, Tz. When v.w = 1, these get added. When v.w = 0, they contribute nothing. This is why w = 1 for points and w = 0 for directions.

### Matrix Multiplication as Composition

Here is the payoff. If you have matrix A (say, a parent object's world transform) and matrix B (a child object's local transform relative to the parent), then the product C = A * B is the child's world transform — the combined effect of both transforms applied in sequence.

To see why, consider what you want: for any vertex v in the child's local space, its world position should be A * (B * v). By the associativity of matrix multiplication, this equals (A * B) * v = C * v. You only need to compute C once, then apply it to every vertex. This is dramatically cheaper than applying B then A separately to each vertex.

The way to read "A * B" is "B first, then A." The rightmost matrix is applied first. This is standard convention in column-vector notation (where vectors are columns and multiplication is written M * v). When you see a chain like:

```
WorldMatrix = ParentWorld * ChildLocal
```

You read it as: apply ChildLocal transform first (take the vertex from child local space to parent space), then apply ParentWorld (take it from parent space to world space). The result is a matrix that goes directly from child local space to world space.

### Non-Commutativity: Order Matters

Matrix multiplication is not commutative. A * B ≠ B * A in general. This is not a quirk; it reflects a genuine physical reality. Rotating 90 degrees and then translating 3 units forward produces a different final position than translating 3 units forward and then rotating 90 degrees. The operations interact.

Try it mentally: Stand in your room facing north. Case one — rotate 90 degrees left (now facing west), then step forward 3 meters. You end up 3 meters west of your starting point. Case two — step forward 3 meters (ending up 3 meters north), then rotate 90 degrees left (now facing west, still 3 meters north). Completely different position.

This is why transform chains must be written in the correct order and why "accidentally swapping parent and child" in a hierarchy produces wildly wrong results. It is also why when building a TRS matrix manually you always apply scale first, rotation second, translation last — S, then R, then T — because applying them in any other order produces a deformed, sheared result (applying translation first, then rotation, rotates the translation offset too).

### The Model Matrix and the World Matrix

In most rendering engines, every object carries a "model matrix" (sometimes called the "local-to-world" matrix or just the "world matrix"). This is the 4×4 matrix that transforms vertices from the object's local space into world space.

When you set an object's position to (5, 0, 3) and its rotation to 45 degrees around Y, the engine internally builds this matrix from those TRS values and stores it. When the renderer runs, it passes this matrix to the shader, which multiplies every vertex by it. You never write each vertex multiplication yourself — you just set the TRS values and the engine maintains the matrix.

Most math libraries expose a single call that builds this matrix directly from TRS values, rather than making you multiply three separate matrices by hand:

```csharp
// Unity C# — build a model matrix without touching a Transform component
Matrix4x4 model = Matrix4x4.TRS(
    new Vector3(5f, 0f, 3f),       // translation
    Quaternion.Euler(0f, 45f, 0f), // rotation
    Vector3.one                    // scale
);
```

That single call is doing exactly the T * R * S composition described above, and the resulting `model` is the same 4×4 matrix the engine builds internally from `transform.position/rotation/scale` every frame.

In engines with scene hierarchies (Unity, Godot, Unreal's scene component system), the world matrix for a child node is the product of all its ancestor matrices multiplied together, all the way from the root down. The engine recomputes this whenever any ancestor moves. When you call `transform.position` in Unity, you are reading the translation column of that final world matrix. When you call `transform.localPosition`, you are reading the translation column of just the local matrix (the child's transform relative to its direct parent).

### The Inverse Matrix: Undo

Every invertible matrix M has an inverse M⁻¹ such that M * M⁻¹ = Identity. The inverse is the "undo" button for the transform. If M takes a vector from local space to world space, M⁻¹ takes it from world space back to local space.

This shows up constantly:
- Camera transforms: the view matrix is the inverse of the camera's world matrix. The camera's world matrix says "the camera is here, looking this way." The view matrix says "to render from this camera, transform all world geometry into the camera's local space."
- Raycasting: to test a ray against a mesh in the mesh's local space (where the collision is computed cheaply), you transform the world-space ray by the inverse of the mesh's world matrix.
- Normal transformations: normals cannot be transformed by the same matrix as positions because scaling distorts them. The correct matrix to transform normals is the transpose of the inverse of the model matrix (specifically its 3×3 upper-left portion).

Computing a full matrix inverse is expensive (it involves a determinant and a lot of algebra). But for pure TRS matrices with no shear, you can exploit structure: the inverse of a TRS matrix is easy to compute by transposing the rotation part, negating the translation, and reciprocating the scale. Most math libraries have a dedicated `inverse_transform_point` or `inverse_TRS` path that is much faster than a general matrix inverse.

### The Identity Matrix

The identity matrix I is the 4×4 matrix with 1s on the diagonal and 0s everywhere else:

```
| 1  0  0  0 |
| 0  1  0  0 |
| 0  0  1  0 |
| 0  0  0  1 |
```

Multiplying any matrix M by I leaves M unchanged: M * I = M and I * M = M. Multiplying any vector v by I leaves v unchanged: I * v = v. The identity represents "no transform at all" — an object sitting at the origin, unrotated, at scale 1.

It is the starting point for building up transforms manually, the reset state when you want to clear a transform, and the result you check against when verifying that M * M⁻¹ produced the undo correctly (within floating-point tolerance — it will not be exactly identity due to precision, but it should be very close).

### Row-Major vs Column-Major: The Convention War

This is the single most common source of confusion when reading documentation, porting code between engines, or debugging shader uniforms.

**Memory layout (row-major vs column-major):** When you store a matrix in an array of 16 floats, you have to choose: does the first 4 floats represent the first row or the first column? Row-major storage packs rows first (row 0 is floats 0–3, row 1 is floats 4–7, etc.). Column-major storage packs columns first (column 0 is floats 0–3, column 1 is floats 4–7, etc.).

OpenGL and GLSL use column-major storage. HLSL (DirectX) historically used row-major storage in documentation, though the actual behavior in shaders depends on how you declare your matrices and upload your data — `row_major` and `column_major` are explicit qualifiers in HLSL. GLM (the popular C++ math library) uses column-major by default, matching OpenGL. DirectXMath uses row-major. This difference means that a matrix laid out correctly for one API is the transpose of what the other expects, and silently uploading a row-major matrix to an OpenGL column-major uniform will produce a transposed transform — objects appear wildly wrong, often reflected or sheared.

**Pre-multiply vs post-multiply (convention):** Separate from memory layout is the question of whether vectors are treated as column vectors (the mathematical default) or row vectors.

With column vectors, you write M * v — the matrix on the left, the vector on the right. Composition is written left to right from outermost to innermost: World * Local * v. The transform on the right is applied first.

With row vectors, you write v * M — the vector on the left, the matrix on the right. Composition is written right to left: v * Local * World. The transform on the left is applied first. DirectXMath and early DirectX documentation traditionally used row vectors. Unity's scripting API returns column-major matrices but the shader language (HLSL) is row-major by convention (though Unity uploads data transposed to compensate, so it is internally consistent). Unreal uses row-major FMatrix in C++ and post-multiply v * M convention in its math code, while GLSL shaders receive pre-multiply M * v.

The practical rule: always check the documentation for whichever engine or API you are working in. Look for a basic worked example of applying a model matrix to a vertex. Does the shader code say `gl_Position = MVP * position` (pre-multiply, column vectors) or `gl_Position = position * MVP` (post-multiply, row vectors)? That one line tells you the convention. And whenever you are passing matrices across an API boundary — from CPU to GPU, from one library to another — check whether a transpose is needed.

---

## The Workflow (copy this)

When you need to reason about or debug a matrix chain in a real project, follow this sequence:

1. **Identify the spaces involved.** What space is the vertex starting in (local)? What space does it need to end up in (world, view, clip)? List each step in the chain.

2. **Name each matrix.** Write out the chain in the correct order. For a simple object: `WorldMatrix = ParentWorldMatrix * LocalMatrix`. For a camera-ready vertex: `ClipPosition = Projection * View * Model * LocalVertex`.

3. **Read the matrices by their columns.** If you can access the actual matrix values, print columns 0–2 as vectors. Do their directions and lengths match what you expect? Does column 3 (translation) match the object's known position?

4. **Check the w component.** Is it 1 for a position, 0 for a direction? A w of 0 passing through translation-encoded matrices will silently discard the translation — common bug with normals.

5. **Verify composition order.** Write out the chain left to right. Read the application order right to left. Confirm the rightmost matrix is the innermost (local) transform.

6. **Check the convention.** Is this engine/API using pre-multiply (M * v) or post-multiply (v * M)? Column-major or row-major memory? If anything is wrong by a factor of reflection or scale, suspect a transposition mismatch.

7. **Test the inverse.** If you compute an inverse, verify M * M⁻¹ ≈ Identity by printing the result. Off-diagonal entries larger than 1e-5 indicate floating-point accumulation or a bug.

---

## Produce the Artifact

To deliver this lesson's handle, you need to be able to explain three things clearly without notes. Practice saying each one aloud or writing it by hand.

**Part 1: How a single 4×4 matrix encodes TRS.**

Explain it like this: "A 4×4 TRS matrix stores the object's three local axes — right, up, forward — as columns 0, 1, and 2. The length of each axis encodes scale. The orientation of the axes encodes rotation. Column 3 stores the translation. The bottom row is always (0, 0, 0, 1) for a regular TRS. When this matrix multiplies a vertex position (with w = 1), the rotation and scale from the upper 3×3 region are applied to the vertex's local coordinates, and the translation from column 3 is added. All three components of the TRS happen in a single matrix-vector multiplication."

**Part 2: How multiplying parent-by-child produces world placement.**

Explain it like this: "If a child's local-to-parent matrix is B and the parent's local-to-world matrix is A, then the child's local-to-world matrix is A * B — the parent on the left, child on the right. This works because matrix multiplication is associative: applying B then A to a vertex gives the same result as applying the precomputed product A * B once. The engine computes this product once per frame per object, then applies it to every vertex in one multiply. For deep hierarchies, you walk from root to leaf, multiplying as you go, and each child's world matrix is parent_world_matrix * child_local_matrix."

**Part 3: Why M * v differs from v * M and how to identify which convention an engine uses.**

Explain it like this: "M * v treats the vector as a column on the right — this is the default in mathematics and OpenGL/Vulkan/GLSL. v * M treats the vector as a row on the left — this is the convention in DirectX documentation and Unreal's C++ math. They are not the same operation; they correspond to transposing the matrix. If an engine uses v * M, a composition chain that should be written World * Local in column-vector notation must be written Local * World in row-vector notation — the order reverses. To identify which convention an engine uses, find a shader or math code example where a model matrix is applied to a vertex, and check whether the matrix is on the left or the right of the multiply."

Once you can explain all three from memory, you have nailed Rung 5.

---

## Pitfalls

1. **Applying TRS components in the wrong order when building a matrix manually.**
   If you construct a matrix as T * R * S (translation first, then rotation, then scale), the rotation will rotate the already-applied translation offset, producing a sheared, wrong result. Always compose as T * (R * S) or equivalently scale, then rotate, then translate — the S matrix is innermost, T is outermost.
   *Fix:* When building TRS manually, compute the scale matrix S, the rotation matrix R, the translation matrix T, and multiply in order: M = T * R * S. Most math libraries have a dedicated function like `Matrix4.TRS(position, rotation, scale)` that does this correctly for you.

2. **Using w = 0 for a point (or w = 1 for a direction).**
   A position with w = 0 will be treated as a direction and will not receive the translation component of any transform it passes through. A direction with w = 1 will get translated, which is physically meaningless and produces garbage.
   *Fix:* Always initialize position vectors with w = 1 and direction/normal vectors with w = 0. In code that constructs vec4s explicitly, make this the last thing you check when a transform looks wrong but the rotation seems right.

3. **Transposing a matrix when crossing API boundaries without accounting for the memory convention change.**
   Uploading a row-major matrix to a column-major shader uniform produces a transposed transform. The object appears in the wrong position, usually reflected or skewed.
   *Fix:* Know the source convention (your CPU math library) and the destination convention (your GPU shader language / graphics API). Check whether the API expects you to pass the matrix as-is or transposed. In OpenGL's `glUniformMatrix4fv`, the `transpose` parameter lets you specify whether the data you're passing is transposed relative to column-major.

4. **Computing the inverse incorrectly for normals.**
   Normals are direction vectors that must stay perpendicular to their surface after a non-uniform scale. Multiplying normals by the regular model matrix when the model has non-uniform scale will cause them to point in the wrong direction, breaking lighting.
   *Fix:* Transform normals by the transpose of the inverse of the 3×3 upper-left portion of the model matrix. Most engines compute this automatically via a "normal matrix" uniform. If you are writing raw shader code, do not forget this step. With uniform scale only, the model matrix's rotation part is sufficient (scale cancels out after normalization), which is a useful optimization.

5. **Assuming matrix multiplication is commutative.**
   Writing A * B when you meant B * A, or assuming you can swap parent and child in a hierarchy, produces wildly wrong transforms that are hard to debug because both matrices are individually valid.
   *Fix:* Draw the transform chain on paper as boxes with arrows: [child local] → [parent local] → [world]. The matrix that is applied first (child local) goes on the right in column-vector notation. When in doubt, test with a simple case: a child at offset (1, 0, 0) from a parent rotated 90 degrees — compute both orderings and verify which produces the expected world position.

6. **Accumulating floating-point error in long matrix chains.**
   Repeatedly multiplying matrices (especially in real-time animation or physics) causes floating-point error to accumulate. Rotation matrices drift away from orthonormality; objects appear to slowly scale or shear.
   *Fix:* Re-ortho-normalize rotation matrices periodically using Gram-Schmidt orthonormalization, or — better — store rotations as quaternions (next rung) and reconstruct the matrix from the quaternion each frame rather than multiplying incrementally.

7. **Ignoring the scale when reading axes from a matrix.**
   The columns of a model matrix give you the local axes in world space, but they are scaled by the object's scale. If you read column 0 as the "right direction" and use it as a unit direction vector, you will get a vector of wrong length, and any dot-product or cross-product you compute with it will be wrong.
   *Fix:* Normalize the column vector before using it as a direction. Many engines expose this directly via `transform.right`, `transform.up`, `transform.forward` which return pre-normalized versions.

---

## Terms Used

- **Matrix**: A rectangular array of numbers. A 4×4 matrix has 4 rows and 4 columns. Used in 3D graphics to represent linear and affine transforms.
- **Affine transform**: A transform that preserves straight lines and parallel lines but not necessarily the origin. Includes rotation, scale, translation, and shear.
- **Linear transform**: A transform that preserves addition and scalar multiplication. Rotation and scale are linear; translation is not.
- **Homogeneous coordinates**: A coordinate system where a 3D point (x, y, z) is represented as (x, y, z, w) with an extra w component. Allows affine transforms to be expressed as linear 4×4 matrix operations.
- **w component**: The fourth component of a homogeneous coordinate vector. w = 1 marks a point; w = 0 marks a direction or vector that should not be translated.
- **Column-major**: A memory layout convention where the elements of each column are stored consecutively. Used by OpenGL, Vulkan, GLSL, and GLM.
- **Row-major**: A memory layout convention where the elements of each row are stored consecutively. Traditional for DirectX documentation and DirectXMath.
- **Pre-multiply (column-vector convention)**: Writing transforms as M * v, with the matrix on the left and the vector on the right. The standard in mathematics and OpenGL.
- **Post-multiply (row-vector convention)**: Writing transforms as v * M, with the vector on the left and the matrix on the right. Used in DirectX documentation and Unreal's C++ math.
- **Composition**: Combining two transforms into a single equivalent transform. For matrices, accomplished by matrix multiplication.
- **Non-commutativity**: The property that A * B ≠ B * A. Matrix multiplication is non-commutative, meaning order matters.
- **Model matrix**: The 4×4 matrix encoding an object's transform from its local space into world space. Also called the world matrix or local-to-world matrix.
- **Identity matrix**: The 4×4 matrix with 1s on the diagonal and 0s elsewhere. Multiplying any matrix by the identity leaves it unchanged. Represents no transform.
- **Inverse matrix**: For a matrix M, its inverse M⁻¹ satisfies M * M⁻¹ = Identity. Represents the "undo" of a transform. Used for view matrices, raycasting, and normal transforms.
- **Normal matrix**: The transpose of the inverse of the 3×3 upper-left portion of the model matrix. Used to correctly transform surface normals under non-uniform scale.
- **TRS**: Translation, Rotation, Scale — the three components stored in a typical object transform, encoded together in a 4×4 matrix.
- **Basis vectors**: The unit vectors defining the axes of a coordinate space. In a transform matrix, the columns encode where the local basis vectors land in parent space.
- **View matrix**: The inverse of the camera's world matrix. Transforms world-space geometry into camera space for rendering.
- **Orthonormality**: The property of a rotation matrix where the column vectors are mutually perpendicular and each has unit length. Floating-point operations can slowly erode orthonormality in accumulated matrices.

---

## Going Deeper

Before moving to Rung 6, solidify your matrix intuition with these exercises:

1. **Build a TRS matrix by hand.** Pick a rotation of 45 degrees around Y and a translation of (3, 1, 0). Compute the 4×4 matrix manually using the formulas for a Y-rotation matrix. Verify that multiplying this matrix by the origin (0, 0, 0, 1) gives (3, 1, 0, 1) — the translation — and that the X-axis vector (1, 0, 0, 0) comes out as the first column (cos45, 0, -sin45, 0).

2. **Read an engine matrix by eye.** In Unity (C#), `transform.localToWorldMatrix` gives you the world matrix. Print its columns. Verify column 3 matches `transform.position`. Verify columns 0–2 match `transform.right`, `transform.up`, `transform.forward` (after normalizing if scale is not 1).

3. **Test non-commutativity live.** In any engine, create a parent object rotated 90 degrees and a child object at local offset (1, 0, 0). Note the child's world position. Then manually multiply the matrices in reversed order and compute where the vertex (1, 0, 0) lands. Confirm the two orderings give different results.

4. **Trace a full MVP chain.** MVP is Model-View-Projection — the three matrices multiplied together to place a vertex on screen. Identify how each matrix is computed in a simple OpenGL or Unity example. Trace a specific vertex through all three transforms manually.

5. **Read the GLM source for `glm::translate`, `glm::rotate`, `glm::scale`.** These are a few lines each. Seeing the raw matrix construction makes the column-layout concrete and permanent.

One thing you will notice as you work with matrices is that building a rotation matrix from three numbers (angles) is messy: you need trigonometry, you have to pick an axis order (Euler angles), and the result can suffer from a dreaded pathological condition called gimbal lock — where you lose a degree of freedom as two rotation axes align. This is the exact problem that the next rung's topic was invented to solve. Quaternions are a compact, numerically stable, gimbal-lock-immune way to represent pure rotations. They slot perfectly into the matrix pipeline: you store the rotation as a quaternion, convert to the 3×3 rotation block of the matrix when you need to transform vertices, and compose rotations by multiplying quaternions together — which, like matrix multiplication, is non-commutative but far cheaper and more stable than multiplying rotation matrices. Rung 6 will take everything you know about what a rotation matrix encodes and show you a better way to store and combine that information.
