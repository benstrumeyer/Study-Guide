# L07 — Shaders: The Small Programs the GPU Runs Millions of Times

> **The GPU is not one fast computer — it is thousands of slow computers running your code in lockstep**: understanding that model unlocks every performance decision you will ever make about shaders.

**Tier:** Advanced  ·  **Lesson handle:** Write illustrative pseudocode for a paired vertex shader and fragment shader, and explain what each runs on, how often it runs, and why moving work between the two changes cost.

---

## Intuition

Picture a enormous stadium filled with 10,000 workers, each sitting at an identical desk with identical tools. A supervisor walks in, drops the same sheet of instructions on every desk simultaneously, and shouts "go." Every worker executes the same instructions, but each one is handed a different number at the start — their seat number, effectively. Because of that one difference, each worker produces a slightly different result. That is a GPU executing a shader.

The "sheet of instructions" is your shader program. The "seat number" is the index of the vertex or fragment this particular GPU thread is responsible for. The GPU does not run your shader once and loop — it runs thousands of copies of it, all at the same time, each on a different piece of input data. This is called data-parallel execution, and it is the defining characteristic of GPU computation.

Now add one more detail: the workers are grouped into teams of, say, 32. Everyone in a team must execute the exact same instruction at the exact same instant. If one worker hits an `if` branch and the others do not, the whole team stalls while the branching worker finishes, then moves on together. This is why branching in shaders costs more than branching on a CPU — it fractures team coherence (the GPU term for a team is a *warp* in NVIDIA's vocabulary, or a *wave* in DirectX/Vulkan's).

That mental model — thousands of workers, identical instructions, per-worker input data, team-based execution — is the foundation of everything that follows.

---

## What's Actually Happening

### From Fixed-Function to Programmable

Early consumer 3D hardware from the late 1990s had no concept of a "shader program." The GPU was a fixed-function pipeline: you handed it geometry and texture coordinates, it applied a hard-wired set of lighting and blending operations, and that was it. You could tune parameters — how many lights, which blend equation — but you could not change the underlying math. Every game from that era looks somewhat similar because they were all running the same GPU code, just with different assets plugged in.

The programmable pipeline arrived in the early 2000s (DirectX 8/9, OpenGL extensions), initially as small assembly-language programs you wrote for vertex and pixel stages. It was clunky but transformative: now developers could replace the GPU's hard-wired math with their own. Anything the fixed pipeline did could be reproduced; things the fixed pipeline could not do at all — per-pixel specular highlights with accurate Phong math, procedural geometry deformation, custom post-processing effects — suddenly became possible.

Today, the fixed-function pipeline is essentially gone from modern APIs. Every real-time rendering pipeline you work with — Direct3D 12, Vulkan, Metal, WebGPU — expects you to supply at minimum a vertex shader and a fragment shader (also called a pixel shader in DirectX terminology; the two terms mean exactly the same thing). OpenGL still has a compatibility mode that emulates fixed-function behavior, but it compiles it down to shaders internally.

### The Two Mandatory Stages (and the Others)

A minimal rasterization pipeline has exactly two programmable stages:

**Vertex shader** — runs once per vertex in your mesh. It receives the raw vertex data (position in model space, texture coordinates, normals, etc.) and is responsible for outputting a clip-space position. Everything else it outputs gets interpolated and passed to the fragment shader.

**Fragment shader** (pixel shader) — runs once per fragment, where a fragment is a candidate pixel produced by rasterizing a triangle. It receives interpolated data from the vertex shader and is responsible for outputting a final color (and sometimes a depth value).

Between those two is the rasterizer, which is still hardware-fixed: it takes the clip-space triangles from the vertex stage, determines which screen pixels they cover, interpolates the vertex outputs across those pixels, and feeds each resulting fragment to the fragment shader. You do not write the rasterizer.

Modern pipelines also offer optional programmable stages:

- **Geometry shader** — runs once per primitive (triangle/line/point) after the vertex stage. Can emit new primitives or discard them. Fell out of favor for most uses because it has poor parallelism characteristics on modern hardware.
- **Tessellation shaders** (hull/domain in D3D; control/evaluation in OpenGL/Vulkan) — subdivide geometry on the GPU, enabling smooth LOD or displacement mapping.
- **Compute shader** — not part of the graphics pipeline at all; a general-purpose GPU program. Used for particle simulation, skinning, post-processing, ray tracing acceleration structure builds, etc.
- **Mesh shaders** (NVIDIA Turing+, DirectX 12 Ultimate, Vulkan) — a newer paradigm that replaces vertex/geometry stages with a more flexible model; emerging but not yet universal.

For this lesson, we focus on vertex and fragment shaders because they are universal, mandatory, and contain all the concepts that extend to the others.

### Shading Languages: HLSL, GLSL, MSL, WGSL

You write shaders in a shading language. The major ones:

- **GLSL** (OpenGL Shading Language) — used with OpenGL and OpenGL ES. C-like syntax. Also used by Vulkan in source form (though Vulkan compiles to SPIR-V at pipeline creation time).
- **HLSL** (High-Level Shading Language) — Microsoft's language for Direct3D. Also C-like. Increasingly used as a cross-compilation source via tools like DXC and SPIRV-Cross.
- **MSL** (Metal Shading Language) — Apple's language for Metal. Subset of C++14. Similar concepts, different syntax.
- **WGSL** (WebGPU Shading Language) — the shader language for WebGPU, the new web graphics API. Rust-inspired syntax; designed to be safe and portable.

The syntax differs, but the concepts are identical across all four: you have inputs by frequency, you have outputs, you have uniform data, you have built-in functions for math. Learning one deeply transfers to the others within an afternoon.

Many game engines abstract the shading language further. Unity's ShaderLab wraps HLSL. Unreal uses HLSL directly in its material system and custom node inputs. Godot has its own shader language (GLSL-adjacent). These all compile down to the same underlying hardware instructions — the abstraction leaks only at the performance edges.

### Inputs by Frequency: The Three Tiers

This is the single most important conceptual distinction for writing efficient shaders, and it is something developers routinely get wrong.

**Uniforms** — data that is the same for every single invocation of the shader during one draw call. A uniform might be your 4×4 model-view-projection matrix, the current time in seconds, the position of a directional light. The GPU sets this once, and all 100,000 vertex shader invocations for your mesh read the same value. Uniforms live in a small, fast, GPU-side constant buffer (D3D12 calls it a constant buffer; Vulkan calls it a uniform buffer; Metal calls it a constant in the argument table). Reads from uniforms are cheap because the hardware caches them aggressively — every thread in a warp reads the same address, which is the best possible cache pattern.

**Per-vertex attributes** — data that differs for each vertex. Position, normal, UV coordinates, vertex color, bone indices and weights. These come from your vertex buffer, uploaded to VRAM. Each vertex shader invocation reads the data for its particular vertex. The GPU accesses these in a streaming pattern: vertices are processed in order, so the access pattern is reasonably cache-friendly if your vertex buffer is tightly packed.

**Varyings** (interpolated values) — data that the vertex shader outputs and the fragment shader receives. The rasterizer takes the values your vertex shader writes and linearly interpolates them across the triangle's surface (perspective-correct interpolation, specifically). The fragment shader sees the interpolated result, not the raw vertex values. This is the mechanism that turns three vertex colors at triangle corners into a smooth color gradient across the triangle's face. In GLSL these are explicitly called `varying` (older syntax) or `out`/`in` with `in` on the fragment side. In HLSL they are struct members passed between stages, typically decorated with semantics like `TEXCOORD0`.

Understanding these three tiers explains a lot of shader behavior. Why does your texture sample look correct across a large triangle without banding? Because the UV coordinates are interpolated varyings — the hardware smoothly varies the UV from corner to corner, and the texture sampler fetches the right texel at each fragment. Why can you pass a world-space position from vertex to fragment for per-pixel lighting? Same mechanism — interpolate the world position as a varying and each fragment gets an approximation of where it is in the world.

### GPU Parallelism: SIMD in Spirit

Modern GPUs execute shader threads using a SIMD-like (Single Instruction, Multiple Data) model, though the exact implementation varies by vendor and generation.

NVIDIA's current architecture groups 32 threads into a *warp*. All 32 must execute the same instruction simultaneously. AMD groups 64 threads into a *wavefront* (though newer AMD GCN/RDNA allows 32-thread waves too). Apple Silicon GPU details are less publicly documented but follow similar principles.

This has concrete consequences:

**Divergence is expensive.** If your fragment shader does:
```
if (texture_brightness > 0.5) {
    color = expensive_path();
} else {
    color = cheap_path();
}
```
...and within a warp, some fragments satisfy the condition and some don't, the GPU must execute *both* branches for the whole warp. Threads on the "wrong" branch just discard their results. You are paying for both paths. This is called *warp divergence* and it is the reason shader performance guides tell you to minimize branching.

**Memory access patterns matter.** When 32 threads all read from the same uniform location, the hardware satisfies it in one memory transaction (the value is broadcast). When 32 threads read from different vertex buffer locations but those locations are contiguous (stride-friendly access), the hardware coalesces the reads into a small number of transactions. When 32 threads read from wildly scattered memory locations (e.g., chasing pointers), each read is a separate transaction and performance collapses.

**Occupancy is the throughput multiplier.** A GPU hides memory latency by keeping many warps active simultaneously: while one warp is waiting for a texture fetch to return, another runs its arithmetic. This is called *latency hiding*. The ratio of active warps to the hardware maximum is *occupancy*. High occupancy generally means good throughput. You hurt occupancy by using lots of registers per thread (fewer threads fit in the hardware's register file) or by allocating lots of per-thread local memory.

### Per-Vertex vs Per-Fragment Cost

A mesh with 10,000 vertices and a resolution of 1920×1080 pixels will, roughly speaking, run your vertex shader 10,000 times and your fragment shader a number of times equal to however many pixels those triangles cover — potentially millions. For large, screen-filling geometry, fragments massively outnumber vertices. For tiny distant geometry, vertices may outnumber visible fragments (which is why LOD systems and culling exist — wasting fragment shader invocations on invisible or tiny triangles is wasteful, but wasting vertex shader invocations on geometry whose triangles are smaller than a pixel is equally bad).

This asymmetry is the key to the most important shader optimization strategy: **move computation from the fragment shader to the vertex shader whenever the result can be correctly interpolated.**

If a value changes smoothly across a surface (like a lighting term that depends on surface normal), computing it per-vertex and letting the rasterizer interpolate gives you a free LOD: the more detailed the mesh, the more accurate the result, with zero extra fragment cost. Computing the same value per-fragment is accurate even on low-poly meshes, but pays the full fragment count. That is the Gouraud shading (per-vertex) vs Phong shading (per-fragment) tradeoff from graphics history — and it is still a live engineering decision on mobile hardware where fragment ALU is the bottleneck.

The reverse also applies: **move computation from the vertex shader to a precomputed texture (a baked lookup) when possible.** If you are computing a complex function of UV coordinates, chances are you can bake it into a texture once and sample it cheaply in the fragment shader. This trades ALU for texture bandwidth, which is often a win.

### What the GPU Actually Compiles Your Shader To

When you write GLSL or HLSL, the driver or offline compiler translates your source into the GPU's native instruction set. For NVIDIA GPUs this is PTX (Parallel Thread Execution), an intermediate representation that then gets lowered to SASS (Shader ASSembly). AMD has GCN/RDNA ISA. Apple's GPU compilers target Metal IR. Vulkan's intermediate is SPIR-V, which drivers then compile to native ISA at runtime (or via pipeline cache hits).

The compiler does real work: it inlines functions, strength-reduces expensive operations, vectorizes loops, eliminates dead code, schedules instructions to hide latency, and allocates registers. Modern GPU compilers are sophisticated. This means your readable shader source does not map one-to-one to hardware instructions — which is both good (the compiler hides a lot of hardware complexity) and occasionally surprising (a change you thought would be faster might not be, because the compiler already found the fast path).

You can usually inspect the compiled output via platform tools: NSight for NVIDIA, RenderDoc's shader debugger, Xcode's Metal frame capture, PIX for DirectX. When you are chasing a shader performance regression, look at the actual instruction count, register usage, and memory access patterns in the compiled output, not just the source.

---

## The Workflow (copy this)

Here is a concrete procedure for writing and iterating on a shader pair from scratch. This applies whether you are working in raw GLSL/HLSL or inside a game engine's shader system.

1. **Identify what you need per-vertex and per-fragment.** Ask: what data do I need to compute the final color? List it. Then ask: which of these values can be computed per-vertex and interpolated without visible error? Those go in the vertex shader. Everything else goes in the fragment shader.

2. **Define your inputs by frequency.** Separate your data into uniforms (same for the whole draw), per-vertex attributes (different per vertex, from the vertex buffer), and varyings (computed per-vertex, passed to the fragment shader). Write these declarations first before any shader logic.

3. **Write the vertex shader.** Its one mandatory job is to transform the input vertex position from model (object) space to clip space using the MVP matrix. Then compute any per-vertex values you decided to move from the fragment shader, and write them to output varyings.

4. **Write the fragment shader.** Receive the interpolated varyings. Sample any textures you need (you learned texture sampling in L06 — apply it here). Compute the final color. Write it to the output color attachment.

5. **Test with the simplest possible input.** Before adding lighting or texture logic, hard-code the output color to a constant (e.g., hot pink). If geometry appears on screen in the right shape, your vertex shader's clip-space transform is working. Then layer in complexity one term at a time.

6. **Profile before optimizing.** Use a GPU frame capture tool (RenderDoc, NSight, Xcode Metal, PIX) to see how long your shader actually takes. Measure; do not guess. The expensive line is rarely the one you suspect.

7. **Iterate on the vertex/fragment split.** If fragment is the bottleneck (common on mobile and for screen-filling effects), look for computations that can move to vertex. If vertex is the bottleneck (uncommon but possible on high-poly meshes), look for data you can bake into a texture.

---

## Produce the Artifact

Your lesson handle: write illustrative pseudocode for a paired vertex shader and fragment shader, explain what each runs on, how often it runs, and why moving work between them changes cost.

Work through this yourself before reading the reference answer below.

**Step 1 — decide your scenario.** A common illustrative example: a mesh with per-vertex normals and UV coordinates, a single directional light, a diffuse texture. We want the final fragment color to be the texture color multiplied by a diffuse lighting term.

**Step 2 — decide what goes where.** The MVP transform must happen per-vertex (it is the vertex shader's core job). The UV coordinates are per-vertex attributes that we pass through as varyings for the fragment shader to use when sampling the texture. The world-space normal can be computed per-vertex and interpolated (Gouraud-style diffuse), or we can pass the world-space normal as a varying and compute the lighting per-fragment (Phong-style). For this example we will do per-fragment lighting to show the most common modern approach.

**Step 3 — write the vertex shader pseudocode.**

```
// --- VERTEX SHADER ---
// Runs once per vertex in the draw call.
// For a mesh with 10,000 vertices, this executes 10,000 times in parallel.

// Uniforms: same value for every vertex in this draw call
uniform mat4 modelMatrix;       // transforms model-space → world-space
uniform mat4 viewProjection;    // transforms world-space → clip-space
uniform mat3 normalMatrix;      // inverse-transpose of modelMatrix upper-left 3x3

// Per-vertex inputs: different for each vertex (from the vertex buffer)
in vec3 a_position;    // vertex position in model space
in vec3 a_normal;      // vertex normal in model space
in vec2 a_uv;          // texture coordinate

// Outputs (varyings): written per-vertex, interpolated and passed to fragment shader
out vec3 v_worldPosition;   // world-space position for per-pixel lighting
out vec3 v_worldNormal;     // world-space normal for per-pixel lighting
out vec2 v_uv;              // UV coordinate for texture sampling

void main() {
    // Mandatory: transform to clip space for the rasterizer
    vec4 worldPos = modelMatrix * vec4(a_position, 1.0);
    gl_Position = viewProjection * worldPos;

    // Pass through values the fragment shader will need
    v_worldPosition = worldPos.xyz;
    v_worldNormal   = normalize(normalMatrix * a_normal);
    v_uv            = a_uv;
}
```

**Step 4 — write the fragment shader pseudocode.**

```
// --- FRAGMENT SHADER ---
// Runs once per fragment (candidate pixel) produced by rasterizing triangles.
// For geometry covering 500,000 pixels, this executes ~500,000 times in parallel.
// The numbers v_worldPosition, v_worldNormal, v_uv received here are
// NOT the raw vertex values — they are linearly interpolated by the rasterizer
// based on the fragment's barycentric position within its triangle.

// Uniforms: same for every fragment in this draw call
uniform sampler2D u_diffuseTexture;   // the texture we painted in L06
uniform vec3      u_lightDirection;    // normalized direction toward the light (world space)
uniform vec3      u_lightColor;        // RGB color × intensity of the light
uniform vec3      u_ambientColor;      // global ambient term (prevents fully black shadows)

// Interpolated varyings received from the vertex shader
in vec3 v_worldPosition;
in vec3 v_worldNormal;
in vec2 v_uv;

// Output: the final color of this fragment
out vec4 fragColor;

void main() {
    // 1. Sample the diffuse texture at the interpolated UV
    vec4 texColor = texture(u_diffuseTexture, v_uv);

    // 2. Re-normalize the interpolated normal
    //    (interpolation can shrink a unit vector; renormalize to fix it)
    vec3 N = normalize(v_worldNormal);

    // 3. Compute diffuse lighting: Lambert's cosine law
    //    dot(N, L) gives cos(angle between surface normal and light direction)
    //    clamp to [0,1] so back-facing surfaces get 0, not negative light
    float diffuse = max(dot(N, u_lightDirection), 0.0);

    // 4. Combine: texture color × (ambient + diffuse light)
    vec3 lighting = u_ambientColor + u_lightColor * diffuse;
    fragColor = vec4(texColor.rgb * lighting, texColor.a);
}
```

**Step 5 — answer the three questions.**

*What does each run on?*
- The vertex shader runs on each **vertex** — one of the discrete points that define your mesh geometry. It sees raw vertex buffer data: position in model space, normal, UV, whatever else you put in the buffer.
- The fragment shader runs on each **fragment** — a candidate pixel generated by the rasterizer from a triangle. It sees interpolated varyings, not raw vertex data.

*How often does each run?*
- Vertex shader: once per vertex. For a 10,000-vertex mesh in a single draw call, it runs 10,000 times (modulo GPU vertex caching, which skips re-running the vertex shader for vertices shared between adjacent triangles if they are still in the post-transform cache).
- Fragment shader: once per fragment. The count depends on how much screen area the geometry covers and the resolution. A full-screen quad at 1080p generates 2,073,600 fragments. A tiny triangle covering 4 pixels generates 4. On average, in a typical 3D scene, fragments vastly outnumber vertices.

*Why does moving work between them change cost?*
Because cost is proportional to invocation count. If you move the diffuse lighting computation from the fragment shader to the vertex shader (compute `diffuse` per-vertex and pass it as a varying), you reduce the number of times that dot product executes from ~500,000 to ~10,000 — a 50x reduction in ALU work for that term. The tradeoff is visual quality: with per-vertex lighting, the shading is interpolated across each triangle, and on a low-poly mesh you see faceting or smearing. On a high-poly mesh the difference is imperceptible. That is the classic Gouraud vs Phong shading tradeoff, and it is still a live optimization on mobile hardware where fragment ALU is the primary bottleneck.

---

## Pitfalls

1. **Forgetting to renormalize interpolated normals in the fragment shader.**
   The rasterizer interpolates vectors linearly, but linear interpolation of unit vectors does not produce unit vectors — the interpolated result is shorter than 1.0 near the midpoint between two normals. If you do not renormalize, `dot(N, L)` produces values smaller than the true cosine, making your lighting look dim and wrong.
   *Fix:* Always call `normalize(v_worldNormal)` inside the fragment shader before using the normal in any lighting calculation.

2. **Using the wrong space for lighting math.**
   Doing lighting in model space means your lighting direction changes every time the object rotates. Doing it in view space is fine but means you need to transform light directions to view space too. Mixing spaces — e.g., normals in world space, light direction in view space — gives incorrect results that are hard to diagnose visually.
   *Fix:* Pick one space (world space is the most intuitive) and be explicit about transforming every vector into that space before any dot products.

3. **Forgetting the normal matrix for non-uniform scales.**
   If you transform normals with the model matrix directly, non-uniform scaling (e.g., stretching on one axis) distorts the normals so they no longer point perpendicular to the surface. This manifests as lighting that slides around as you scale the object.
   *Fix:* Transform normals with the inverse-transpose of the upper-left 3×3 of the model matrix (the *normal matrix*). Most shader tutorials will supply this as a precomputed uniform.

4. **Heavy branching on the fragment shader's hot path.**
   A common mistake is writing `if (enableFeatureA) { ... } if (enableFeatureB) { ... }` as runtime conditionals in a shader that runs millions of times per frame. If adjacent fragments take different branches, you pay for both code paths.
   *Fix:* For feature toggles, use shader variants (compile separate shader programs with the feature on or off) rather than runtime branches. Use branches only when the condition is highly coherent (nearly all fragments take the same path) or when the branch guards an expensive early exit.

5. **Assuming texture samples are "free."**
   Texture sampling involves a cache lookup and, on a miss, a DRAM fetch. Dependent texture reads (sampling a texture using coordinates derived from another texture sample) break the GPU's ability to prefetch and can stall the pipeline.
   *Fix:* Minimize texture fetch depth (avoid long chains where sample B depends on the result of sample A). Use mipmaps (covered in L06) to improve cache hit rates.

6. **Passing too many varyings.**
   Every varying adds to the interpolator hardware budget. Most GPUs have a limit (often 16 or 32 vec4 varyings). Exceeding it causes a compile error or silent performance degradation.
   *Fix:* Consolidate. If you are passing individual float components separately, pack them into vec4s. Remove varyings you stopped using.

7. **Writing and reading from the same render target in the same pass.**
   Fragment shaders read from textures and write to render targets. Reading from a texture that is also the current render target is undefined behavior in most APIs (with exceptions for specific framebuffer fetch extensions on mobile).
   *Fix:* Use a two-pass approach: render to a ping-pong texture, then read from it in the next pass.

---

## Terms Used

- **Shader** — a program written in a shading language that executes on the GPU, once per vertex or once per fragment (or once per compute thread, etc.).
- **Vertex shader** — the programmable stage that runs once per vertex. Mandatory. Must output a clip-space position.
- **Fragment shader (pixel shader)** — the programmable stage that runs once per fragment (candidate pixel). Mandatory. Outputs a color.
- **Fixed-function pipeline** — the pre-programmable-era GPU design where all rendering math was hard-wired; cannot be changed by developers, only parameterized.
- **Programmable pipeline** — the modern design where vertex and fragment stages are replaced by developer-supplied programs.
- **Clip space** — the coordinate space the vertex shader must output positions in. The GPU's rasterizer clips triangles against the view frustum in this space before converting to screen space.
- **Rasterizer** — the fixed-function hardware stage between vertex and fragment processing that determines which pixels a triangle covers and interpolates varyings across the triangle's surface.
- **Fragment** — a candidate pixel generated by the rasterizer. Multiple fragments may compete for the same pixel (resolved by the depth test).
- **Uniform** — shader input that is the same for every invocation in a draw call. Low-frequency data: matrices, light parameters, time.
- **Per-vertex attribute** — shader input that differs per vertex, coming from the vertex buffer. Medium-frequency data: position, normal, UV.
- **Varying** — an output from the vertex shader that the rasterizer interpolates and delivers to the fragment shader. The mechanism for passing per-vertex computed values to per-fragment code.
- **GLSL** — OpenGL/Vulkan shading language. C-like.
- **HLSL** — DirectX shading language. C-like.
- **MSL** — Metal shading language. C++14 subset.
- **WGSL** — WebGPU shading language. Rust-inspired.
- **SPIR-V** — the binary intermediate representation for Vulkan shaders. Compiled from GLSL/HLSL; drivers compile further to native ISA.
- **Warp / wavefront** — the group of GPU threads (32 for NVIDIA, 64 for AMD RDNA) that execute in lockstep. The hardware granularity of parallel execution.
- **Warp divergence** — when threads in a warp take different code paths due to a branch. Causes the hardware to execute both paths serially, wasting capacity.
- **Occupancy** — the ratio of active warps to the hardware maximum. Higher occupancy enables better latency hiding.
- **Latency hiding** — the GPU's mechanism for hiding memory fetch latency by switching to a different warp while the first waits for data.
- **Gouraud shading** — computing a lighting value per-vertex and interpolating it to fragments. Fast, lower quality on low-poly meshes.
- **Phong shading** — computing a lighting value per-fragment using an interpolated normal. More expensive, higher quality.
- **Normal matrix** — the inverse-transpose of the upper-left 3×3 of the model matrix. Used to correctly transform normals under non-uniform scaling.
- **Shader variant** — a separately compiled version of a shader with specific preprocessor defines or code paths enabled/disabled. Used to avoid runtime branching for feature flags.
- **Compute shader** — a general-purpose GPU program that runs outside the graphics pipeline. Not covered in this lesson but uses the same parallel execution model.
- **Dependent texture read** — a texture sample whose UV coordinates are derived from a previous texture sample result. Can hurt cache performance.
- **ALU** — Arithmetic Logic Unit; the hardware that executes math instructions. "ALU cost" refers to the number of arithmetic operations a shader performs.

---

## Going Deeper

Before moving on to L08, practice these:

**Build the paired shader from scratch.** Do not copy the pseudocode above — write it fresh in an actual shading language (GLSL in a WebGL project, HLSL in a DirectX sandbox, or WGSL in a WebGPU starter). Make the geometry appear on screen, then add the diffuse lighting term, then sample a texture. Each step should produce a visible, testable result.

**Experiment with the vertex/fragment split.** Move the diffuse `dot(N, L)` calculation to the vertex shader: compute it there, pass the result as a float varying, multiply by texture color in the fragment shader. On a low-poly mesh (say, a 20-polygon sphere), you should see a visible difference in shading quality. On a high-poly mesh the difference should disappear. This makes the cost/quality tradeoff concrete.

**Read the compiled output.** Use a tool (RenderDoc's shader inspector, NSight, Xcode Metal frame debugger, or the GLSL reference compiler `glslangValidator`) to see the compiled instruction count for your fragment shader. Add one feature (a specular term, a normal map lookup) and watch the instruction count change. Develop the habit of checking compiled output, not just source.

**Understand the MVP matrix chain.** The vertex shader's clip-space transform is `ViewProjection × Model × localPosition`. Make sure you understand what each matrix does: Model moves the vertex from local to world space, View transforms to camera space, Projection applies the perspective frustum. Try removing each in turn and observe the broken result — that cements the math.

**Explore the other programmable stages.** Skim a tessellation shader example (just read the code; do not implement yet). Notice that the hull/control stage and the domain/evaluation stage follow the exact same input-by-frequency pattern: uniforms are global, per-patch data is analogous to per-vertex, and the domain stage's outputs become inputs to the fragment stage. The mental model generalizes.

---

You have now written programs that run directly on the GPU — thousands of simultaneous invocations, each responsible for exactly one vertex or one pixel. That is the foundation. But the pixel color you output in the fragment shader so far has been a simple texture lookup multiplied by a diffuse term. In L08 we push deeper into what that lighting math actually represents. We will build physically grounded models of how light reflects off surfaces: the difference between diffuse and specular reflection, why a polished metal looks different from matte clay, and where the classic Phong and Blinn-Phong models come from — and where they break down. The fragment shader you wrote here is the exact code that those lighting models live inside.
