# Compilation, Inference, and Deployment
> **Close the loop**: Take a trained model from a Python script to a deployable artifact — fast, portable, and right-sized for its target.

**Tier:** Master  ·  **Lesson handle:** Accelerate a trained model with `torch.compile`, capture a portable graph with `torch.export`, and choose the right serving target (AOTInductor, TorchServe, or ExecuTorch) for a stated latency/footprint budget.

---

## Intuition

Imagine you've spent weeks training a model. It achieves great accuracy. Now someone asks: "Can we ship it?" That question opens a completely different problem space — one that training loops don't prepare you for.

Think of a trained model as a **recipe written in Python**. Python is flexible and easy to iterate on, but it's not how you run a restaurant kitchen at scale. To serve hundreds of diners efficiently, you translate the recipe into a kitchen's standard operating procedure: pre-cut the vegetables, pre-heat the stations, automate the plating. The kitchen runs faster because the decisions are made in advance.

That's exactly what PyTorch's compilation and export stack does. The compilation step (`torch.compile`) is like optimizing the recipe while you're still in the same kitchen — you keep the Python interface but the underlying computation is rewritten for speed. The export step (`torch.export`) goes further: it *photographs* the recipe as a data structure that any runtime can execute, not just Python.

Once you have that photograph, you choose where to serve it:
- A **high-throughput server** that can saturate a data center GPU (TorchServe or AOTInductor)
- A **phone or microcontroller** with tight memory and no Python runtime (ExecuTorch)

Each choice is a trade-off among four quantities: **latency** (how long a single request takes), **throughput** (requests per second), **footprint** (binary size + memory), and **portability** (which hardware and OS the artifact runs on). There is no universally correct answer — you reason about the constraint that bites hardest in your deployment environment.

---

## What's Actually Happening

### The compilation stack: three layers stacked on top of each other

`torch.compile` is not one thing — it is three cooperating components that run in sequence every time you call a compiled function for the first time with a new input shape.

**TorchDynamo** sits at the Python bytecode level. It intercepts execution of your Python function, traces the operations it sees into an FX graph, and installs *guards* — assertions about the input properties (shapes, dtypes, device, concrete values) that were true when the graph was captured. On subsequent calls, Dynamo checks the guards. If they still hold, it skips Python entirely and dispatches the cached compiled kernel. If they fail (because you passed a different batch size, for example), Dynamo retraces and recompiles — a *recompile*.

**AOTAutograd** sits below Dynamo. It takes the forward FX graph and, using a technique called joint graph tracing, expands it to include the backward pass ahead of time. This lets the next layer optimize both directions together, enabling fusions that wouldn't be visible if forward and backward were compiled separately. For inference-only use, AOTAutograd still runs but the backward graph is discarded.

**TorchInductor** is the code-generation backend. It lowers the ATen-level FX graph into either Triton kernels (for CUDA/ROCm) or C++ with OpenMP (for CPU). Inductor performs operator fusion, selects memory layouts, and (in `max-autotune` mode) benchmarks multiple kernel implementations to pick the fastest one for your specific hardware. The result is a compiled artifact cached on disk so subsequent Python restarts skip recompilation.

### Graph breaks: where the optimization stops

A *graph break* happens when Dynamo encounters Python it cannot trace into the graph — data-dependent control flow like `if tensor.item() > 0.5`, calls into unsupported C extensions, or Python side effects like `print()`. When a break occurs, Dynamo compiles what it captured up to that point, drops back into Python for the untraceable piece, then resumes tracing afterward. The compiled graph is split in two.

Graph breaks are not fatal, but they limit how much Inductor can optimize. Every break is a boundary that prevents cross-boundary kernel fusion. A model with many breaks may see little or no speedup because the GPU is repeatedly starved by Python round-trips between segments.

```mermaid
flowchart TD
    Py["Python function call"] --> Dyn["TorchDynamo traces bytecode"]
    Dyn --> Break{"Untraceable Python encountered?"}
    Break -->|Yes| Fallback["Compile the graph so far,<br/>fall back to Python,<br/>resume tracing after"]
    Break -->|No| AOT["AOTAutograd traces<br/>forward + backward jointly"]
    Fallback --> AOT
    AOT --> Ind["TorchInductor generates<br/>fused Triton/C++ kernels"]
    Ind --> Cache["Compiled kernel cached<br/>and reused while guards hold"]
```

*Every graph break is a fusion boundary — the more of them, the closer `torch.compile`'s output looks like eager mode.*

You diagnose breaks with:

```python
explanation = torch._dynamo.explain(model)(example_input)
print(explanation)
```

And you can demand a single unbroken graph — failing loudly if any break exists — with `fullgraph=True`:

```python
model = torch.compile(model, fullgraph=True)
```

### torch.export: a photograph of the graph

`torch.compile` keeps Python in the loop. The compiled artifact is still invoked through Python; Dynamo guards run in Python; recompiles happen in Python. This is fast enough for many server workloads, but it has caveats: Python must be present, and the model is not truly portable.

`torch.export` takes a different stance. It traces the model *exhaustively* — no guards, no fallback to Python — and produces an `ExportedProgram`: a self-contained data structure holding the ATen-level graph, the model's state dict, and metadata about which inputs are dynamic. This is the artifact you hand to downstream runtimes.

```python
import torch
from torch.export import export, Dim

# Declare which dimensions are dynamic and what their bounds are
batch_dim = Dim("batch", min=1, max=64)
exported = export(
    model,
    args=(example_input,),
    dynamic_shapes={"x": {0: batch_dim}},
)
```

If the model contains untraceable Python — anything that would be a graph break in Dynamo — `torch.export` raises an error rather than silently splitting the graph. This strict-by-default behavior is intentional: a portable artifact must be fully captured or it isn't portable.

The result can be saved and reloaded:

```python
torch.export.save(exported, "model.pt2")
exported = torch.export.load("model.pt2")
```

### AOTInductor: ahead-of-time compilation for server C++ deployment

Given an `ExportedProgram`, AOTInductor compiles it *ahead of time* into a shared library (`.so` on Linux). No Python, no JIT warmup, no Dynamo guards at inference time. The `.so` exposes a C ABI that you call from a C++ serving process.

```python
from torch._inductor import aoti_compile_and_package, aoti_load_package

# Compile to a shared library package
path = aoti_compile_and_package(
    exported,
    package_path="model.pt2",
    # also accepts inductor config kwargs
)

# Load and run in the same process (or a C++ process)
runner = aoti_load_package(path)
output = runner(example_input)
```

AOTInductor is the deployment path when you need maximum throughput on a server GPU without a Python process. The tradeoff is that the artifact is hardware-specific: a library compiled for an A100 will not run correctly on an H100 without recompilation.

### ExecuTorch: on-device deployment

ExecuTorch is PyTorch's answer to mobile, embedded, and edge deployment. It takes the same `ExportedProgram` as input and compiles it into a `.pte` (PTE — "portable executable") artifact that runs on hardware backends including ARM CPU, Apple Neural Engine, Qualcomm Hexagon, and others.

The key properties that make ExecuTorch viable for edge:

- **No Python runtime**: The executor is pure C++, making the binary small enough for microcontrollers.
- **No dynamic allocation at inference time**: Memory is planned statically during export, which is critical for devices without virtual memory.
- **Delegation to hardware accelerators**: Operations that a hardware backend (like the Apple Neural Engine) can handle are *delegated* — handed off to the vendor SDK at export time — while the rest runs on the default executor.

```python
from executorch.exir import to_edge
from executorch.exir.backend.backend_api import to_backend

edge_program = to_edge(exported)
# Delegate to a specific backend (e.g., CoreML, XNNPACK)
delegated = to_backend(edge_program, XnnpackPartitioner())
exec_program = delegated.to_executorch()
exec_program.save("model.pte")
```

The ExecuTorch API is evolving — always consult the current ExecuTorch documentation for the exact delegation workflow for your target backend.

### TorchServe: managed serving on the server

TorchServe is PyTorch's production serving framework for the case where you want REST and gRPC endpoints, model versioning, batching, autoscaling, and observability without building that infrastructure yourself. It wraps your model in a *handler* — a Python class that implements preprocessing, inference, and postprocessing — and packages everything into a `.mar` (Model Archive) file.

```bash
torch-model-archiver \
  --model-name my_model \
  --version 1.0 \
  --serialized-file model.pt2 \
  --handler handler.py \
  --export-path model_store/

torchserve --start --model-store model_store/ --models my_model=my_model.mar
```

TorchServe exposes:
- **Inference API** on port 8080 (REST) and 7070 (gRPC): `POST /predictions/my_model`
- **Management API** on port 8081: register, unregister, scale workers, update configuration dynamically
- **Metrics API** on port 8082: Prometheus-compatible endpoint

TorchServe handles worker lifecycle (multiple processes per model, one model per process), request batching (adaptive batch size with configurable timeout), and can run on Kubernetes with the TorchServe Kubernetes operator.

### Quantization: shrink the model before deployment

Quantization represents weights and activations in lower-precision numeric types — INT8, INT4, FP8 — rather than FP32 or FP16. This reduces memory bandwidth pressure (the dominant cost for large models at inference time) and enables specialized low-precision compute paths on hardware that supports them.

The modern quantization API in PyTorch lives in **TorchAO** (`torch.ao`), which provides a tensor-subclass-based approach that composes cleanly with `torch.compile` and `torch.export`.

**Post-training quantization (PTQ)** — the most common path — applies quantization after training without touching the training loop:

```python
from torchao.quantization import quantize_, int8_weight_only

# Mutates model in-place; no retraining needed
quantize_(model, int8_weight_only())
# Now compile or export as usual
model = torch.compile(model)
```

**Quantization-aware training (QAT)** inserts fake-quantization nodes during training so the model learns to be robust to the precision loss. It recovers significant accuracy relative to PTQ when aggressive quantization (INT4 or lower) is needed. Check current TorchAO documentation for the exact QAT workflow, as the API continues to evolve.

Supported types in TorchAO as of mid-2026 include INT4, INT8, FP8, MXFP4/6/8 — with backend-specific kernel availability. **Check current docs** for which types have efficient kernels on your target hardware.

### Why TorchScript is legacy (and what replaced it)

TorchScript (`torch.jit.script`, `torch.jit.trace`) was PyTorch's original "export to a portable graph" mechanism, introduced before PyTorch 2.x. It had fundamental limitations: the scripting compiler was a restricted Python subset that was painful to write, the tracing path silently baked in concrete values, and the resulting IR was PyTorch-internal, making it hard for downstream compilers to consume.

`torch.export` supersedes TorchScript for all new workflows. TorchScript is officially deprecated in PyTorch 2.9+. If you maintain code that uses `torch.jit.script` or `torch.jit.trace`, migrate to `torch.export`. The ONNX exporter has also switched to the `torch.export` pipeline by default.

---

## The Workflow (copy this)

This is the end-to-end procedure for taking a trained model to a deployed artifact.

**1. Start in eval mode with inference_mode**

Before anything else, put the model in eval mode and verify it runs correctly. Use `torch.inference_mode()` in your serving path — it is faster than `torch.no_grad()` because it also disables version counting on tensors.

```python
model.eval()
with torch.inference_mode():
    output = model(example_input)
```

**2. Benchmark the eager baseline**

You cannot claim a speedup without a baseline. Measure wall-clock time for a batch of forward passes, discarding the first few (GPU warmup):

```python
import time, torch

def benchmark(fn, input_tensor, n_warmup=20, n_runs=100):
    # Warmup
    for _ in range(n_warmup):
        fn(input_tensor)
    torch.cuda.synchronize()

    start = time.perf_counter()
    for _ in range(n_runs):
        fn(input_tensor)
    torch.cuda.synchronize()
    elapsed = time.perf_counter() - start
    return elapsed / n_runs * 1000  # ms per call

model.eval()
with torch.inference_mode():
    eager_ms = benchmark(model, example_input)
print(f"Eager: {eager_ms:.2f} ms/call")
```

**3. Apply torch.compile and benchmark again**

```python
compiled_model = torch.compile(model, mode="reduce-overhead")

# First call triggers compilation — exclude from benchmark
with torch.inference_mode():
    compiled_model(example_input)  # warmup / trigger compile

with torch.inference_mode():
    compiled_ms = benchmark(compiled_model, example_input)

print(f"Compiled: {compiled_ms:.2f} ms/call")
print(f"Speedup: {eager_ms / compiled_ms:.2f}x")
```

**Mode guide:**
- `"default"` — fast compilation, moderate optimization. Good for development.
- `"reduce-overhead"` — uses CUDA graphs to eliminate Python/CUDA synchronization overhead. Best for fixed batch sizes.
- `"max-autotune"` — exhaustive kernel search. Takes minutes to compile but gives maximum throughput. Use in long-running serving processes.

**4. Check for graph breaks**

```python
explanation = torch._dynamo.explain(model)(example_input)
print(f"Graph breaks: {len(explanation.break_reasons)}")
for reason in explanation.break_reasons:
    print(reason)
```

If you find breaks, decide whether to fix them (refactor the offending Python) or accept them (if the broken region is small and CPU-bound).

**5. Export a portable graph (if needed for deployment outside Python)**

```python
from torch.export import export, Dim

batch_dim = Dim("batch", min=1, max=128)
exported = export(
    model,
    args=(example_input,),
    dynamic_shapes={"x": {0: batch_dim}},
)

# Verify the exported program runs
with torch.inference_mode():
    result = exported.module()(example_input)

torch.export.save(exported, "model.pt2")
```

**6. Choose your deployment target and compile/package**

*Option A — AOTInductor (C++ server, no Python):*
```python
from torch._inductor import aoti_compile_and_package

path = aoti_compile_and_package(exported, package_path="model_aoti.pt2")
```

*Option B — TorchServe (managed REST/gRPC serving):*
```bash
torch-model-archiver \
  --model-name my_model --version 1.0 \
  --serialized-file model.pt2 \
  --handler my_handler.py \
  --export-path model_store/

torchserve --start --model-store model_store/ --models my_model=my_model.mar
curl http://localhost:8080/predictions/my_model -T input.json
```

*Option C — ExecuTorch (edge/mobile):*
```python
from executorch.exir import to_edge
from executorch.exir.backend.backend_api import to_backend

edge = to_edge(exported)
delegated = to_backend(edge, XnnpackPartitioner())
et_program = delegated.to_executorch()
et_program.save("model.pte")
```

**7. Quantize (if footprint or bandwidth is a constraint)**

Apply before export:
```python
from torchao.quantization import quantize_, int8_weight_only
quantize_(model, int8_weight_only())
# Then benchmark, export, and deploy as above
```

---

## Produce the Artifact

Below is a complete, runnable skeleton you can fill in. It demonstrates the full path from a trained model to either a compiled Python model (for server use) or an exported `.pt2` file (for AOTInductor or ExecuTorch).

```python
"""
deployment_skeleton.py
======================
Fill in YOUR_MODEL and YOUR_DATASET; run this after training.
"""

import time
import torch
from torch.export import export, Dim

# ── 1. Load your trained model ──────────────────────────────────────────────
# Replace with your actual model and checkpoint loading
model = YOUR_MODEL()
checkpoint = torch.load("checkpoint.pt", weights_only=True, map_location="cuda")
model.load_state_dict(checkpoint["model"])
model.eval().cuda()

# ── 2. Create a representative example input ────────────────────────────────
# Must match the dtype, device, and a typical shape used at serving time
example_input = torch.randn(1, 3, 224, 224, device="cuda")  # e.g. ResNet

# ── 3. Baseline benchmark ────────────────────────────────────────────────────
def benchmark(fn, x, n_warmup=20, n_runs=200):
    with torch.inference_mode():
        for _ in range(n_warmup):
            fn(x)
        torch.cuda.synchronize()
        t0 = time.perf_counter()
        for _ in range(n_runs):
            fn(x)
        torch.cuda.synchronize()
    return (time.perf_counter() - t0) / n_runs * 1000  # ms

eager_ms = benchmark(model, example_input)
print(f"Eager baseline:  {eager_ms:.2f} ms/call")

# ── 4. Compile ──────────────────────────────────────────────────────────────
compiled = torch.compile(model, mode="reduce-overhead", fullgraph=False)
# Trigger compilation (first call compiles; don't count it)
with torch.inference_mode():
    compiled(example_input)

compiled_ms = benchmark(compiled, example_input)
print(f"torch.compile:   {compiled_ms:.2f} ms/call  ({eager_ms/compiled_ms:.2f}x)")

# ── 5. Diagnose graph breaks ─────────────────────────────────────────────────
exp = torch._dynamo.explain(model)(example_input)
print(f"Graph breaks:    {len(exp.break_reasons)}")
for r in exp.break_reasons:
    print(f"  - {r}")

# ── 6. Export to portable graph ──────────────────────────────────────────────
batch = Dim("batch", min=1, max=64)
exported = export(
    model,
    args=(example_input,),
    dynamic_shapes={"x": {0: batch}},
)
print("ExportedProgram captured successfully.")

# Sanity-check the exported graph
with torch.inference_mode():
    out_eager   = model(example_input)
    out_exported = exported.module()(example_input)
    assert torch.allclose(out_eager, out_exported, atol=1e-4), "Output mismatch!"
    print("Exported output matches eager.")

torch.export.save(exported, "model.pt2")
print("Saved: model.pt2")

# ── 7. (Optional) AOTInductor ────────────────────────────────────────────────
# Uncomment to produce a C++ shared library
# from torch._inductor import aoti_compile_and_package, aoti_load_package
# lib_path = aoti_compile_and_package(exported, package_path="model_aoti.pt2")
# runner = aoti_load_package(lib_path)
# out = runner(example_input)
# print("AOTInductor output:", out.shape)

# ── 8. (Optional) Quantization ───────────────────────────────────────────────
# Apply before export if memory/bandwidth is constrained
# from torchao.quantization import quantize_, int8_weight_only
# quantize_(model, int8_weight_only())
# ... then re-run steps 4–6 on the quantized model
```

---

## Pitfalls

### 1. Measuring speedup before the model is warm

The first call to a compiled model triggers compilation, which takes seconds or even minutes. If you include this call in your benchmark, you'll see a massive *slowdown* and conclude torch.compile isn't worth it. Always run at least one warmup pass — ideally more — before timing.

**Fix:** Structure your benchmark as shown: call the compiled model once outside the timing loop to trigger compilation, then benchmark only subsequent calls.

---

### 2. Using torch.no_grad() instead of torch.inference_mode()

`torch.no_grad()` disables gradient computation but still maintains tensor version counters used by autograd's version tracking. `torch.inference_mode()` is strictly stronger: it disables autograd entirely and skips version counting, making it measurably faster and a better signal that the code path is inference-only.

**Fix:** Use `torch.inference_mode()` in all serving code. Reserve `torch.no_grad()` only for cases where you need `requires_grad` tensors to "pass through" (uncommon in serving).

---

### 3. Expecting torch.compile to eliminate all graph breaks automatically

`torch.compile` does not fix graph breaks — it works around them by splitting the graph. If your model has a `for` loop over a list of tensors with data-dependent length, or calls `numpy()` mid-forward, or uses Python builtins that Dynamo can't trace, each of those is a break. The more breaks, the less optimization benefit.

**Fix:** Use `torch._dynamo.explain()` to locate breaks. Common fixes: replace `tensor.item()` comparisons with `torch.where`, avoid `numpy()` mid-forward (keep data on GPU), and use `torch.cond` for dynamic control flow instead of Python `if` on tensor values.

---

### 4. Exporting a model that has untraceable code, then being surprised by the error

`torch.export` is strict. If your model's forward pass calls `random.random()`, reads a file, or branches on a Python variable that isn't a tensor, export will raise an error. This is by design — a portable artifact cannot capture side effects.

**Fix:** Audit your model's `forward` method. Move any stateful Python logic outside the model boundary (e.g., into the data pipeline). Use `torch.export.Dim` to declare dynamic dimensions rather than conditioning on `x.shape[0]` directly.

---

### 5. Reusing an AOTInductor artifact on different hardware

An AOTInductor `.so` is compiled for a specific GPU architecture. Copying it from an A100 machine to an H100 machine and running it is undefined behavior — at best it silently gives wrong results, at worst it crashes.

**Fix:** Recompile AOTInductor artifacts on the target hardware (or a hardware-identical machine in your CI pipeline). Treat `.so` files as hardware-specific build artifacts, not portable weights.

---

### 6. Forgetting to call model.eval() before compilation or export

If you compile or export in training mode, the model's behavior includes dropout and batch norm in training mode — the artifact captures *that* behavior. Deploying it will give noisier, less accurate results.

**Fix:** Always call `model.eval()` before benchmarking, compiling, or exporting. Make this the first line of any deployment script.

---

### 7. Applying quantization and not re-validating accuracy

Quantization is lossy. INT8 weight-only quantization often has negligible accuracy impact; INT4 can degrade meaningfully for some models. Applying quantization and shipping without checking accuracy metrics is a silent correctness bug.

**Fix:** After quantizing, run the model on a held-out validation set and compare against the full-precision baseline. Set an acceptable degradation threshold (e.g., ≤ 0.5% top-1 accuracy) and fail the deployment pipeline if the threshold is crossed.

---

### 8. Mixing TorchScript and torch.export idioms

TorchScript and `torch.export` produce incompatible artifacts. A `.pt` file saved with `torch.jit.save` cannot be loaded with `torch.export.load`, and vice versa. New code that loads a `torch.jit` model and then tries to re-export it via `torch.export` will not work without a full rewrite of the export step.

**Fix:** Do not mix the two systems. If you're on PyTorch 2.x, use `torch.export` exclusively. If you have legacy TorchScript artifacts that you cannot retrain, keep them on the old serving path until you can retrain and re-export.

---

## Terms Used

**TorchDynamo**
The bytecode-level Python interpreter that intercepts function execution, traces operations into an FX graph, and installs guards. The entry point when you call `torch.compile`.

**FX Graph**
A data structure representing a PyTorch computation as a directed acyclic graph of nodes, each corresponding to an operation (function call, attribute access, output). TorchDynamo captures graphs in this format; TorchInductor consumes them.

**AOTAutograd**
The component that sits between Dynamo and Inductor. It jointly traces the forward and backward passes ahead of time, enabling cross-pass optimizations and producing a flattened ATen-level graph.

**TorchInductor**
The code-generation backend that lowers an ATen FX graph to Triton (GPU) or C++ (CPU) kernels, with operator fusion and autotuning.

**Guard**
A runtime assertion installed by TorchDynamo that verifies the properties (shapes, dtypes, etc.) that were true when a graph was compiled. If a guard fails, Dynamo recompiles.

**Recompile**
What happens when a guard fails: TorchDynamo traces and compiles a new version of the graph for the new input properties. Frequent recompiles indicate input shapes that vary too much; use dynamic shapes or export to avoid them.

**Graph Break**
A point in the model where TorchDynamo cannot trace further and must drop back to Python. Breaks limit the scope of optimization by splitting the graph.

**`torch.export` / `ExportedProgram`**
The modern (PyTorch 2.x) API for capturing a fully-traced, portable, ATen-level graph with no Python fallback. The result is an `ExportedProgram` object that downstream tools (AOTInductor, ExecuTorch) consume.

**Dynamic Shapes (`Dim`)**
A mechanism in `torch.export` for declaring that certain input dimensions are variable within a stated range. Without dynamic shapes, the exported graph is specialized to exact shapes.

**AOTInductor**
Ahead-of-time Inductor: compiles an `ExportedProgram` into a hardware-specific shared library (`.so`), eliminating Python and JIT overhead at inference time. Best for high-throughput C++ serving.

**ExecuTorch**
PyTorch's edge deployment stack. Takes an `ExportedProgram`, delegates operations to hardware-specific backends (ARM, ANE, Hexagon), and produces a `.pte` binary that runs without Python, with static memory allocation.

**TorchServe**
PyTorch's managed model serving framework. Wraps models in handlers, exposes REST/gRPC inference and management APIs, handles batching, model versioning, and worker lifecycle.

**`.mar` file (Model Archive)**
TorchServe's packaging format: a zip containing the serialized model, handler code, dependencies, and metadata.

**TorchAO**
The `torch.ao` library providing tensor-subclass-based quantization and sparsity primitives. The modern replacement for the older `torch.quantization` eager-mode API.

**Post-Training Quantization (PTQ)**
Quantizing a trained model's weights (and optionally activations) without retraining. Fast to apply; may reduce accuracy under aggressive quantization.

**Quantization-Aware Training (QAT)**
Inserting fake-quantization nodes during training so the optimizer learns to compensate for precision loss. Recovers accuracy lost by PTQ, at the cost of a training run.

**TorchScript** *(legacy)*
PyTorch's original graph capture and serialization mechanism (`torch.jit.script`, `torch.jit.trace`). Deprecated in PyTorch 2.9+. Superseded by `torch.export`.

**`reduce-overhead` mode**
A `torch.compile` mode that uses CUDA graphs to batch CUDA kernel launches, eliminating Python-level launch overhead for fixed input shapes.

**`max-autotune` mode**
A `torch.compile` mode that exhaustively benchmarks multiple kernel implementations for each operation, selecting the fastest. Slower to compile; faster at runtime.

**`fullgraph=True`**
A `torch.compile` flag that demands a single unbroken graph. Raises an error on any graph break rather than silently splitting.

**`torch.inference_mode()`**
A context manager that disables autograd entirely (stronger than `torch.no_grad()`). Use in all production inference paths.

**Latency vs. Throughput**
Latency: time for one request end-to-end. Throughput: requests served per second. These are often in tension: batching increases throughput but increases latency for early items in the batch.

---

## Going Deeper

**Read the PyTorch compiler documentation.** The official "torch.compiler" user guide (docs.pytorch.org) is the authoritative source and is updated with each release. Particularly useful: the graph-breaks index, the FAQ, and the troubleshooting guide.

**Explore TorchAO.** The `pytorch/ao` repository contains tutorials for INT4, FP8, and MXFP quantization, as well as integration guides with `torch.compile` and `torch.export`. Quantization is the single highest-leverage knob for reducing inference cost on large models.

**Study ExecuTorch delegation.** The ExecuTorch documentation walks through backend-specific delegation (XNNPACK, CoreML, Qualcomm AI Stack, Vulkan). The delegation step — deciding which subgraphs run on the accelerator vs. the fallback executor — has a large effect on on-device performance.

**Learn the serving operator patterns.** TorchServe's example model zoo covers common patterns: streaming inference, async handlers, ensembles. These are the patterns that production serving engineers reach for before building custom infrastructure.

**Profile before you optimize.** Everything in this lesson — compilation, quantization, AOTInductor — produces speedups that are highly hardware- and model-specific. The profiling discipline from Lesson 8 applies here too: measure, locate the bottleneck, apply the right tool, measure again. Compilation accelerates compute-bound models; quantization addresses memory-bandwidth-bound models; batching addresses throughput-bound services. Knowing which you're facing is the difference between a 4× improvement and a 1.05× improvement.

> This is the final rung of the ladder. The full PyTorch mental model — tensors (L1), autograd (L2), modules (L3), data pipelines (L4), training loops (L5), GPU memory (L6), checkpointing (L7), debugging (L8), distributed training (L9), and now compilation and deployment (L10) — is complete. The next horizon is framework-adjacent: ONNX for cross-framework portability, Triton for custom GPU kernel authorship, and the model-architecture literature that gives you something worth deploying in the first place.
