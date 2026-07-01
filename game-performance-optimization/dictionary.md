# Game Performance & Optimization — Hitting Frame Budget — Dictionary

Plain-English definitions for every term encountered across the 10-rung Game Performance & Optimization ladder, ordered alphabetically.

---

**Acquire (pool)** — The act of retrieving a pre-created object from a pool rather than allocating a new one. The caller is responsible for returning (releasing) the object when finished.

**Allocation cost** — The CPU time and memory overhead incurred when the runtime creates a new object or block of memory. In managed-memory languages this is compounded by GC pressure; in native code, it is compounded by heap fragmentation and bookkeeping.

**Amdahl's Law** — A formula stating that the maximum speedup from optimizing one part of a system is limited by the fraction of time that part actually consumes. If a bottleneck consumes 20 % of total frame time, fixing it perfectly yields at most a 1.25× speedup — it sets the upper bound on what any single optimization can achieve.

**Array of Structs (AoS)** — A memory layout where each element of an array is a struct containing all fields for that entity (e.g., `[{x,y,z,health}, {x,y,z,health}, …]`). Reading one field for many entities causes many cache misses because unneeded fields are interleaved.

**Asset memory footprint** — The total RAM (and VRAM) consumed by loaded assets — textures, meshes, audio clips, shaders. Exceeding device memory forces costly eviction or streaming stalls.

**Audio source pooling** — Reusing a fixed set of audio-source components rather than creating and destroying them per sound event, preventing allocations and GC pressure during gameplay.

**Batching** — Combining multiple draw calls into one by grouping geometry or instances that share the same material/render state, so the GPU receives less overhead per frame.

**Billboard / Impostor** — A 2D textured quad (or pre-rendered image) used in place of a full 3D mesh when an object is far from the camera. Dramatically reduces vertex and draw-call cost for distant objects.

**Binding (render state)** — The act of setting a particular piece of GPU state (texture, shader, blend mode, etc.) before a draw call. Excessive state changes between draw calls are a primary source of CPU-side draw-call overhead.

**Bottleneck** — The single stage in a pipeline that determines overall throughput. The system cannot go faster than its slowest stage. Identifying and addressing the bottleneck is the first priority of optimization.

**Boxing** — The automatic wrapping of a value type (e.g., an int or struct) into a heap-allocated reference object in managed runtimes. Boxing generates a hidden allocation and contributes to GC pressure; common sources include passing value types to interfaces or inserting them into non-generic collections.

**Buffer pool** — A pool of pre-allocated byte arrays or data buffers reused across frames to avoid repeated heap allocations for transient data (e.g., network packets, serialization scratch space).

**Cache hit** — A memory access that finds the requested data already present in the CPU cache, completing in a few cycles.

**Cache line** — The smallest unit of data transferred between main memory and the CPU cache, typically 64 bytes. Accessing any byte on a cache line loads the entire line; structuring data so needed fields fit on the same line improves hit rates.

**Cache miss** — A memory access that does not find data in cache, requiring a fetch from a slower level of the hierarchy (L2, L3, or DRAM). A single miss to DRAM can cost 200–500+ cycles — far more than a complex ALU operation.

**Call tree** — A hierarchical view in a profiler showing which functions called which, their total accumulated time, and their self time. Used to trace expensive paths back to the root caller.

**Cardinal rule (profiling)** — Never guess which code is slow; always measure first. Optimization effort spent on the wrong function is wasted and can even harm performance by increasing complexity.

**Capturing a session (profiler)** — Starting and stopping the profiler around a representative gameplay scenario to collect a concrete record of CPU (and sometimes GPU) activity that can be inspected offline.

**Closure allocation** — When a lambda or anonymous function captures local variables from an enclosing scope, the runtime may heap-allocate an object to hold those captured variables. Creating closures in hot loops is a common source of hidden allocations.

**Cost/benefit analysis (optimization)** — Weighing the expected performance gain of an optimization against the time, complexity, and readability cost of implementing it. High-effort optimizations with small gains are often not worth it.

**CPU (Central Processing Unit)** — The processor responsible for game logic, physics, audio mixing, animation, culling, and submitting draw calls to the GPU. Its throughput limits what work can be done before the GPU renders each frame.

**CPU-bound** — A condition where the CPU is the performance bottleneck: the GPU finishes its work and waits for the CPU to submit more. Reducing CPU work (fewer calculations, better algorithms, threading) is the correct response.

**CPU cache** — A small, fast bank of memory located on or near the CPU die, organized in levels (L1, L2, L3). Data used recently or spatially close to recently used data is likely in cache; random access patterns defeat this.

**Culling** — The process of excluding objects from rendering because they cannot contribute to the visible image. Reduces draw calls and GPU work without changing visual output.

**Data locality** — The degree to which data accessed together in time is also stored together in memory. High data locality leads to cache-friendly access patterns and fewer cache misses.

**Data-oriented design (DOD)** — An approach to structuring code and data around how the hardware actually processes memory, favoring flat, contiguous arrays and separating hot data from cold data over object-oriented abstraction. Common in high-performance game engines.

**Distance culling** — Skipping the render (or update) of objects beyond a certain distance from the camera. The distance threshold is often called the draw distance.

**Draw call** — A command issued by the CPU that tells the GPU to render a batch of geometry using the currently bound render state (shader, textures, transform). Each call has fixed overhead; too many calls in a frame makes the frame CPU-bound on render-thread submission.

**Draw distance** — The maximum distance from the camera at which objects are rendered. Objects beyond this threshold are culled to save GPU work.

**Dynamic batching** — Combining small dynamic meshes (whose transforms change each frame) into a single draw call at runtime by the engine. Useful for small, frequently moving objects but incurs CPU cost to merge geometry each frame.

**Fill rate** — The rate at which the GPU can shade (color) individual pixels or fragments. Fill-rate-bound frames occur when there are too many pixels to shade, often because of overdraw, large transparent surfaces, or heavy fragment shaders.

**Flame graph** — A visualization of a profiler capture where call stacks are drawn as stacked horizontal bars. Width represents time; tall, wide columns indicate hot code paths and their callers at a glance.

**Fragment shader (pixel shader)** — The GPU program that computes the final color of each pixel (fragment) produced by rasterization. Complex fragment shaders are a common source of fill-rate and GPU-bound frames.

**Frame** — A single complete image produced by the game. Every frame involves an update phase (game logic) and a render phase (drawing the scene).

**Frame budget** — The maximum time allowed to produce one frame. At 60 fps the budget is approximately 16.6 ms; at 30 fps it is approximately 33.3 ms. All CPU and GPU work must fit within this window.

**Frame hitch** — See *Hitch*.

**Frame time** — The wall-clock duration to produce a single frame, measured in milliseconds. Frame time is the primary metric for performance; average FPS is a derived, less informative summary.

**Frame-time graph** — A chart plotting frame duration over time, revealing spikes, sustained slowdowns, and variability that a simple FPS average hides.

**Frame-time variance** — The degree to which frame time fluctuates from frame to frame. High variance causes stutter even when the average frame time appears acceptable.

**Fragmentation (memory)** — A condition where free memory exists but is split into many small non-contiguous blocks, making large contiguous allocations fail or slow. Also applies to CPU cache: objects scattered in memory force many cache misses.

**Frustum** — The 3D volume visible to the camera, shaped like a truncated pyramid. Objects outside the frustum cannot appear on screen.

**Frustum culling** — Skipping the rendering of objects whose bounding volumes lie entirely outside the camera's frustum. This is typically performed automatically by the engine but can be made more efficient with spatial data structures.

**Garbage collector (GC)** — A runtime subsystem that automatically reclaims heap memory that is no longer referenced. In engines like Unity (Mono/IL2CPP), the GC runs periodically and can pause the main thread, causing frame hitches.

**GC pause / stop-the-world** — A period during garbage collection when the runtime halts all managed threads to safely traverse and compact the heap. Even short pauses (1–5 ms) can blow the frame budget and cause visible stutter.

**GPU (Graphics Processing Unit)** — The processor dedicated to rasterization, shading, and producing the final image. Its parallel architecture makes it efficient at processing large numbers of vertices and pixels simultaneously.

**GPU-bound** — A condition where the GPU is the performance bottleneck: the CPU finishes submitting work and waits for the GPU to render. Reducing GPU work (fewer pixels, simpler shaders, culling) is the correct response.

**GPU instancing** — A draw call technique that renders many copies of the same mesh in a single call by passing per-instance data (transforms, colors) in a buffer. Highly efficient for large numbers of identical objects (trees, rocks, enemies).

**Hardware target** — The specific device(s) a game is optimized to run on (e.g., a mid-range mobile GPU, a specific console SKU, an integrated laptop GPU). Profiling on the actual target device is essential because performance characteristics differ significantly from development machines.

**Heap** — The region of memory used for dynamically allocated objects whose lifetimes are not known at compile time. In managed runtimes the GC manages this region; in native code the programmer is responsible.

**Hidden allocation** — An allocation that occurs without an explicit `new` keyword, such as boxing a value type, building a string with concatenation, invoking a delegate that captures variables, or using a non-generic collection. These are major sources of GC pressure in game hot loops.

**Hitch (frame hitch)** — A single frame that takes significantly longer than average, causing a momentary freeze or stutter that is immediately perceptible to the player.

**Hot data / Cold data separation** — Organizing a struct or class so the fields accessed every frame (hot) are grouped together and the infrequently accessed fields (cold) are separated or moved to a companion struct. This keeps cache lines efficient.

**Hot path** — The section of code that executes most frequently or consumes the most time in a profiler capture. Optimizing the hot path yields the largest real-world gains.

**Impostors** — See *Billboard / Impostor*.

**Instrumented profiler** — A profiler that requires explicit markers or code injections to define the regions being timed. Produces highly precise, low-noise data for the annotated sections but requires upfront instrumentation work.

**LOD bias** — A parameter that globally shifts which LOD level is selected, allowing artists or the engine to trade off visual quality vs. performance (positive bias = lower-quality LODs selected sooner).

**LOD transition** — The visual switch between two LOD levels as an object moves toward or away from the camera. Abrupt transitions cause "popping" and must be managed with blending, dithering, or crossfade techniques.

**Leak (pool)** — A bug where an object acquired from a pool is never returned, eventually exhausting the pool and forcing fallback to allocation or causing object shortage.

**Level of Detail (LOD)** — A technique where multiple versions of a mesh (or material) are pre-created at different complexity levels. The engine selects the appropriate version based on the object's screen size or distance, reducing GPU vertex load for distant objects.

**Main thread** — The primary CPU thread that runs game logic, physics, input, scripting, and other non-rendering work. In many engines the main thread also submits draw calls; keeping it within frame budget is critical.

**Managed memory** — Memory managed automatically by a runtime (JVM, CLR, etc.), where allocation and deallocation are handled by a garbage collector rather than the programmer. Convenient but introduces GC pause risk.

**Material** — An asset that pairs a shader with its input parameters (textures, colors, floats). Objects sharing an identical material can usually be batched into one draw call; unique materials create draw-call boundaries.

**Memory hierarchy** — The layered structure of storage in a computer: CPU registers → L1 cache → L2 cache → L3 cache → DRAM → disk/SSD. Each level is orders of magnitude larger and slower than the previous.

**Mesh decimation** — The process of reducing the polygon count of a 3D mesh (either offline by an artist or automatically by a tool) to create a lower-detail version suitable for LODs or distant rendering.

**Milliseconds per frame (ms/frame)** — The primary unit for measuring frame performance. Directly comparable to the frame budget; unlike FPS, differences are linear (a drop from 16 ms to 32 ms is always 16 ms more work, regardless of FPS value).

**Mip-mapping** — A technique where a texture is pre-generated at progressively halved resolutions (mip levels). The GPU samples the appropriate mip level based on the texel-to-pixel ratio, reducing texture cache pressure and aliasing for distant surfaces.

**Object pool** — A data structure that pre-allocates a fixed set of objects and lends them to callers on demand. Avoids runtime allocation and GC pressure by reusing objects instead of creating and destroying them.

**Occlusion culling** — Skipping the rendering of objects that are behind other opaque geometry from the camera's perspective and therefore invisible. More computationally expensive to determine than frustum culling, but can save significant GPU work in dense scenes.

**Overdraw** — The condition where the GPU shades the same screen pixel multiple times in a single frame (e.g., because opaque objects are rendered back-to-front, or because transparent surfaces overlap). Excessive overdraw wastes fill rate.

**Per-frame allocation** — Any heap allocation that occurs inside the main game loop (every frame). Even small per-frame allocations accumulate and trigger GC pauses over time.

**Per-system frame budget** — Assigning a specific millisecond target to each major subsystem (AI, physics, rendering, audio, etc.) so each team owns and tracks their contribution to the total frame budget.

**Performance CI (continuous integration)** — Automated benchmarks or frame-time tests that run on every commit, flagging regressions before they ship. Treats performance as a measurable quality gate like correctness tests.

**Performance regression** — A change to the codebase that makes performance measurably worse. Regressions are easiest to catch immediately after the offending commit rather than after many subsequent changes obscure the source.

**Percentile lows (1% lows / 0.1% lows)** — Frame-time statistics that capture the worst frames in a session. The 1% low is the average of the slowest 1% of frames; it better reflects perceived stutter than the mean or even the 99th-percentile frame time.

**Platform target** — See *Hardware target*.

**Pointer chasing** — Traversing a data structure by following pointer references (e.g., iterating a linked list or a tree of heap-allocated objects). Each dereference risks a cache miss because pointed-to objects may be scattered arbitrarily in memory.

**Pool sizing** — Deciding how many objects to pre-allocate in a pool. Too few and the pool overflows (requiring fallback allocation or object denial); too many wastes memory.

**Pool growth policy** — The strategy for handling pool exhaustion: options include denying the acquire, spawning a new object outside the pool (with logging), or doubling the pool size. The right policy depends on the game's constraints.

**Prefetch-friendly layout** — Organizing data so the CPU's hardware prefetcher (which speculatively loads cache lines ahead of accesses) can predict and load data before it is needed, hiding memory latency.

**Premature optimization** — Optimizing code before profiling has confirmed it is actually a bottleneck. It wastes engineering time, complicates code, and often targets the wrong code.

**Preallocation / Warming the pool** — Creating all pool objects upfront (at load time or scene start) rather than lazily, so the first burst of gameplay activity does not trigger allocations.

**Profiler** — A tool that measures where time (and sometimes memory) is spent during program execution. Essential for identifying hot paths rather than guessing.

**Profiler marker / Scope** — A named begin/end pair inserted into code to label a section of work in the profiler timeline, making it easy to identify and measure specific systems or functions.

**Random access pattern** — Reading memory locations that are not spatially or sequentially related. Highly cache-unfriendly; each access is likely to cause a cache miss.

**Readability/maintainability tradeoff** — The tension between writing code that is easy to understand and modify versus code that extracts maximum performance. Good engineering judgment recognizes that not all code needs to be maximally optimized, and that unreadable "optimized" code incurs long-term maintenance debt.

**Refresh rate** — The number of times per second a display updates its image, measured in Hz (e.g., 60 Hz, 120 Hz, 144 Hz). A game running at 60 fps on a 60 Hz display delivers a new frame every refresh cycle.

**Release (pool)** — Returning an object to the pool after use. The object's state must be reset to a clean baseline so the next caller does not observe stale data.

**Render state** — The complete set of GPU configuration active during a draw call: bound shader, textures, depth test mode, blend mode, vertex buffers, etc. Changing any part of render state between draw calls incurs CPU overhead.

**Render thread** — A dedicated CPU thread (present in engines like Unity, Unreal) that translates engine-level rendering commands into graphics-API calls. The main thread and render thread work in parallel; either can be the bottleneck.

**Rendering pipeline** — The sequence of stages that transforms 3D scene data into a 2D image: application (CPU game logic) → geometry processing (vertex shaders) → rasterization → fragment shading → output. Each stage has its own performance characteristics.

**Reproducible test case** — A specific, repeatable scenario (a fixed camera path, a deterministic sequence of events) used to consistently trigger and measure a performance problem. Without reproducibility, it is impossible to confirm whether an optimization actually helped.

**Resetting state on reuse** — Clearing or re-initializing all fields of a pooled object before handing it to a new caller. Failure to reset can cause subtle bugs where one caller's data "leaks" to the next.

**Sampling profiler** — A profiler that periodically interrupts the program and records the current call stack, then aggregates samples to estimate where time is spent. Requires no code changes but produces statistical rather than exact measurements.

**Self time** — The time a function spends in its own code, excluding time spent in functions it calls. Self time pinpoints the exact function doing the work; total/inclusive time shows cumulative cost including callees.

**Sequential access pattern** — Reading memory locations in order (e.g., iterating a contiguous array). Highly cache-friendly because the prefetcher can load ahead and cache lines carry useful adjacent data.

**Shader** — A program that runs on the GPU to compute vertex positions (vertex shader) or pixel colors (fragment/pixel shader). Shader complexity directly affects GPU work per vertex or per pixel.

**Smoothness** — The subjective quality of motion that results from consistently short frame times with low variance. A game can feel smooth at 30 fps if frame times are consistent, and feel stuttery at 60 fps if frame times spike.

**Spike** — A single frame or short run of frames with dramatically higher-than-normal frame time, usually caused by a GC pause, asset load, or one-time computation. Spikes appear as isolated tall bars on a frame-time graph.

**Stack** — The region of memory used for local variables and function call frames. Stack allocation is extremely fast (a pointer increment) and automatic; stack objects are freed when the function returns.

**Stale state (pool)** — Data left over from a previous use of a pooled object that was not properly reset, potentially corrupting behavior for the next caller.

**State change (GPU)** — See *Binding (render state)*.

**Static batching** — Combining static (non-moving) meshes that share a material into a single mesh at load time or build time, reducing draw calls to one per batch at the cost of additional memory for the merged geometry.

**Steady-state zero-allocation** — A gameplay state in which no heap allocations occur per frame (or during hot gameplay), achieved through object pooling, pre-allocation, and allocation-free data structures. Eliminates GC pauses during critical gameplay moments.

**Stop-the-world** — See *GC pause / stop-the-world*.

**Streaming** — Loading assets into memory on demand (from disk or network) as they become needed, rather than loading everything upfront. Reduces peak memory usage but introduces risk of hitches if the stream is not ahead of the player.

**Struct of Arrays (SoA)** — A memory layout where each field of a conceptual struct is stored in its own contiguous array (e.g., `xs[]`, `ys[]`, `zs[]`, `healths[]`). Processing one field for many entities loads only that field into cache, dramatically improving cache utilization for SIMD and bulk operations.

**Stutter** — Irregular frame timing perceived as jerkiness or judder in motion. Stutter can occur even when average FPS is high, if individual frames occasionally exceed the budget.

**Sustained slowness** — A condition where frame time is consistently above budget for many frames in a row, distinct from isolated spikes. Indicates a systemic bottleneck rather than a one-off event.

**Target framerate** — The FPS goal a game is designed to hit (commonly 30, 60, or 120 fps). All budget calculations and optimization goals are derived from this target.

**Temporary collection** — A `List<T>`, `Dictionary<K,V>`, or similar collection created inside a function just to hold intermediate results and discarded at the end. Creating these in hot loops generates repeated allocations and GC pressure.

**Texture atlas** — A single large texture that packs many smaller textures into it. Objects using different sub-regions of the atlas can share the same texture binding, enabling them to be batched into fewer draw calls.

**Texture compression** — Lossy or block-based encoding of texture data (e.g., DXT/BC, ETC, ASTC) that reduces GPU memory bandwidth and VRAM usage. Compressed textures are decoded on-the-fly by the GPU with minimal performance cost.

**Texture resolution budget** — The set of rules governing maximum texture dimensions per asset category (e.g., UI elements 512×512, character diffuse 2048×2048) to stay within VRAM limits and streaming bandwidth.

**Thread stall** — A condition where a CPU thread is blocked, waiting for a result from another thread or from the GPU. Stalls waste CPU cycles and increase frame time.

**Timeline profiler** — A profiler view that shows CPU (and optionally GPU) activity as horizontal lanes over time, making it easy to see parallel work, stalls, and which thread is on the critical path for each frame.

**Total / Inclusive time** — The time a function and all functions it calls consume. Useful for identifying expensive call trees; contrast with self time.

**Transparency / Blending cost** — The extra GPU expense of rendering transparent or alpha-blended objects. Transparent objects cannot be early-depth-rejected, must be sorted, and contribute heavily to overdraw and fill-rate cost.

**Vertex shader** — The GPU program that transforms each vertex from object space into screen space and computes per-vertex attributes. High polygon counts combined with complex vertex shaders can make a frame vertex-bound.

**Vertex vs. fragment cost** — The balance of GPU work between processing vertices (geometry complexity) and shading pixels (fill rate, shader complexity). The dominant cost shifts depending on the scene.

**VRAM (Video RAM)** — Memory on or accessible to the GPU, used to store textures, meshes, render targets, and other GPU resources. Exceeding VRAM capacity forces the GPU to evict data to system RAM, causing severe performance stalls.

**Worst frame** — The single frame in a capture with the highest frame time. Profiling specifically during or immediately after a worst frame provides the most actionable data for eliminating hitches.
