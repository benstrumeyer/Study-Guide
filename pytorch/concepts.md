---
title: "PyTorch — Deep Learning: Concepts Ladder"
tags: [pytorch, deep-learning, concepts-ladder]
---

# PyTorch — Deep Learning: Concepts Ladder

PyTorch is the dominant research-to-production deep learning framework: dynamic computation graphs that feel like plain Python, a seamless path from single-GPU experiments to multi-GPU distributed training, and an increasingly complete compiler and deployment stack. The ladder below is the fastest honest route from "what is a tensor" to shipping a compiled, deployed model. Each rung builds on the one before it — skip one and the next will feel arbitrary.

---

## Rung 1 — [Beginner] Tensors as the Substrate

**Cluster:** Tensor creation, dtype/shape/device attributes, indexing and slicing, elementwise math, reshape/view/permute, broadcasting rules, NumPy interop, contiguity.

A tensor is just a typed n-dimensional array whose data lives in a contiguous (or strided) block of memory, with metadata — dtype, shape, stride, device — describing how to interpret it. PyTorch tensors look like NumPy arrays but carry device awareness (CPU, CUDA, MPS) and the machinery for automatic differentiation. Broadcasting lets you write math over entire batches with no Python loops, which is not just convenient but essential for GPU efficiency.

**Handle:** Build a tiny image-normalization utility from scratch: load a batch of images into a tensor, reshape to `(N, C, H, W)`, normalize per-channel using broadcasting (no Python loops), and convert to/from NumPy — proving you can move data around in tensor-space without reaching for a framework helper.

---

## Rung 2 — [Beginner] Autograd and the Computation Graph

**Cluster:** `requires_grad`, the dynamic computation graph, `.backward()`, `.grad` accumulation, leaf vs non-leaf tensors, `torch.no_grad()` and `torch.inference_mode()`, `.detach()`, why gradients accumulate and must be zeroed. Reverse-mode autodiff conceptually.

Every tensor op that involves a `requires_grad=True` leaf records itself into a directed acyclic graph of `Function` nodes. Calling `.backward()` on a scalar loss walks that graph in reverse (reverse-mode autodiff / backprop), accumulating `.grad` on each leaf. Because PyTorch builds the graph dynamically — each forward pass constructs a fresh graph — Python control flow works naturally, at the cost of needing you to zero `.grad` each step and use `no_grad()`/`inference_mode()` when you don't want the graph built at all.

**Handle:** Hand-implement gradient descent on a scalar function and then on a one-layer linear regression using only tensors + autograd (no `nn`, no optimizer): call `.backward()`, read `.grad`, update weights manually, zero grads each step, and watch loss fall.

---

## Rung 3 — [Novice] The nn.Module Model

**Cluster:** `nn.Module`, `__init__` vs `forward`, registered parameters and buffers, `nn.Linear`/`Conv2d`/activation/normalization layers, `nn.Sequential`, `parameters()` and `named_parameters()`, `.to(device)`, `train()` vs `eval()` mode and how it changes Dropout/BatchNorm.

`nn.Module` is PyTorch's composable building block: you declare learnable tensors as `nn.Parameter` (or let sub-modules do it), and the module system tracks them all so `.parameters()` gives you everything an optimizer needs. Critically, `train()` and `eval()` are not cosmetic — Dropout actually drops activations in train mode and is a no-op in eval; BatchNorm uses running statistics in eval and batch statistics in train. Confusing these is one of the most common silent bugs in PyTorch code.

**Handle:** Build an MLP and a small CNN as `nn.Module` subclasses, inspect every registered parameter and buffer by name, and demonstrate the `train()`/`eval()` toggle changing BatchNorm and Dropout behavior on the same input.

---

## Rung 4 — [Novice] Datasets, DataLoaders, and the Input Pipeline

**Cluster:** `Dataset` (map-style vs `IterableDataset`), `__len__`/`__getitem__`, `DataLoader`, batching, shuffle, `collate_fn`, transforms, `num_workers` and multiprocessing, `pin_memory`, `drop_last`, samplers.

The gap between a model that trains and one that trains efficiently almost always lives in the input pipeline. `DataLoader` abstracts batching and shuffling, but the real knobs are `num_workers` (spawns separate processes to prefetch while the GPU trains) and `pin_memory=True` (allocates tensors in pinned host memory for faster host-to-device transfers). A `collate_fn` lets you handle variable-length inputs that can't be naively stacked into a single tensor.

**Handle:** Write a custom `Dataset` for a folder of labeled examples with a transform pipeline and a custom `collate_fn` for variable-length inputs, then wire a `DataLoader` with `num_workers > 0` and `pin_memory=True` and confirm batches arrive correctly shaped on the GPU.

---

## Rung 5 — [Intermediate] The Training Loop, Losses, and Optimizers

**Cluster:** The canonical loop (forward → loss → `zero_grad` → `backward` → `step`), loss functions (`CrossEntropyLoss` vs `NLLLoss + log_softmax`, `MSELoss`, `BCEWithLogitsLoss`) and which expect raw logits, optimizers (SGD + momentum, Adam, AdamW), learning-rate schedulers, gradient clipping, train/val split and metric tracking.

The canonical PyTorch training loop is five lines of intent with a hundred ways to get subtly wrong. The single most common mistake: using a loss that expects logits (e.g., `CrossEntropyLoss`, `BCEWithLogitsLoss`) after already applying softmax or sigmoid — producing numerically unstable or simply incorrect gradients. AdamW (Adam with decoupled weight decay) is the current default for most tasks. LR schedulers (`CosineAnnealingLR`, `StepLR`, `OneCycleLR`) sit outside the optimizer and must be `.step()`-ed at the right point in the loop.

**Handle:** Train the rung-3 CNN end-to-end on a real dataset: a clean train/validate loop with the correct logits-aware loss, AdamW, a scheduler (cosine or step), gradient clipping via `torch.nn.utils.clip_grad_norm_`, and per-epoch validation metrics plotted to show convergence.

---

## Rung 6 — [Intermediate] Devices, Memory, and Mixed Precision

**Cluster:** CUDA/MPS/CPU device management, `.to()` and `non_blocking` transfers, GPU memory model and the meaning of CUDA OOM, `torch.amp.autocast` + `GradScaler`, float16 vs bfloat16, when AMP helps (Tensor Cores) and when it doesn't, gradient accumulation to fit larger effective batches.

CUDA OOM is not a bug — it is information: your activation tensors, parameters, gradients, and optimizer states together exceed device memory. Mixed precision via `torch.amp.autocast` runs eligible ops (linear layers, convolutions) in float16 or bfloat16 (check current docs for hardware recommendations — bfloat16 is generally preferred on Ampere+ for its larger dynamic range), while keeping numerically sensitive ops in float32. `GradScaler` compensates for float16's limited range by scaling the loss up before backward and unscaling before the optimizer step. Gradient accumulation lets you simulate larger batch sizes by accumulating `.grad` across N micro-steps before calling `optimizer.step()`.

```python
scaler = torch.amp.GradScaler("cuda")
with torch.amp.autocast(device_type="cuda", dtype=torch.bfloat16):
    outputs = model(inputs)
    loss = criterion(outputs, targets)
scaler.scale(loss).backward()
scaler.step(optimizer)
scaler.update()
```

**Handle:** Take the rung-5 training run and make it device-agnostic and memory-efficient: add `torch.amp.autocast` + `GradScaler` (verify loss and accuracy hold), add gradient accumulation, and deliberately trigger then diagnose a CUDA OOM, reporting peak memory via `torch.cuda.max_memory_allocated()` before and after.

---

## Rung 7 — [Advanced] Saving, Loading, and Reproducibility

**Cluster:** `state_dict` for model and optimizer, full training checkpoints (epoch, scheduler, scaler), `torch.save`/`torch.load` and the `weights_only` security shift, `map_location` for cross-device loading, safetensors as a pickle-free format, seeding (`torch`/`numpy`/`python`) and determinism caveats, strict vs non-strict `load_state_dict`.

`state_dict()` is a plain `OrderedDict` of tensor names to tensors — it is the portable, version-stable unit of model state. `torch.load` defaults to pickle-based deserialization, which can execute arbitrary code on load; as of PyTorch 2.x the `weights_only=True` flag (which restricts deserialization to safe types) is strongly recommended and will eventually become the default. `safetensors` (from Hugging Face, now with native PyTorch distributed checkpointing support) is a zero-pickle alternative that is also faster to load. Reproducibility requires seeding `torch`, `numpy`, and `random` and accepting that full determinism on CUDA may require `torch.use_deterministic_algorithms(True)` at the cost of speed.

**Handle:** Implement resumable training: checkpoint model + optimizer + scheduler + scaler + epoch, kill the process mid-run, and resume to bit-similar continuation; load the same weights onto CPU via `map_location` and with `weights_only=True`, noting why the insecure-pickle default changed.

---

## Rung 8 — [Advanced] Debugging and Profiling Training

**Cluster:** Diagnosing NaN/Inf loss, exploding/vanishing gradients, `autograd.detect_anomaly`, gradient and activation inspection, the loss-not-decreasing checklist (LR, data leak, label/logit mismatch, frozen params), `torch.profiler` with the schedule (`wait`/`warmup`/`active`), reading CPU vs GPU time, finding dataloader bottlenecks and GPU underutilization.

NaN loss is almost never random — it has a cause: exploding gradients, a division by zero in a custom loss, a log of a negative number after bad initialization. `torch.autograd.detect_anomaly()` re-runs the forward pass with anomaly detection enabled, identifying the exact op that first produced a NaN and printing the Python stack trace. `torch.profiler` with a `schedule(wait, warmup, active)` captures a steady-state slice of training (skipping the noisy first steps) and produces a trace you can view in TensorBoard or Chrome trace viewer, revealing whether the GPU is starved waiting for data (fix: increase `num_workers`, `pin_memory`) or truly compute-bound.

**Handle:** Take a deliberately broken training run (NaN loss + a starved GPU) and fix it methodically: use `detect_anomaly` and gradient-norm logging to localize the NaN, then use `torch.profiler` to prove the GPU is dataloader-bound and raise utilization by tuning the input pipeline.

---

## Rung 9 — [Expert] Scaling Out — Distributed Training

**Cluster:** Data parallelism vs model/parameter sharding, `DistributedDataParallel` (DDP) and the process-group model, `torchrun` and rank/world\_size/local\_rank, `DistributedSampler`, gradient all-reduce, when a model no longer fits one GPU and you need FSDP2 (sharded params/grads/optimizer states, DTensor/DeviceMesh), and the tradeoffs vs DDP.

DDP is the starting point: every rank holds a full model replica, processes its shard of the batch, and syncs gradients via all-reduce after each backward pass. It scales well as long as a single replica fits in GPU memory. FSDP2 (the DTensor-based successor to the original FSDP, available in recent PyTorch 2.x releases) shards parameters, gradients, and optimizer states across ranks — making it possible to train models that are a multiple of single-GPU size. `torchrun` is the current launcher (replacing the deprecated `torch.distributed.launch`); it sets `RANK`, `LOCAL_RANK`, and `WORLD_SIZE` automatically. `DistributedSampler` ensures each rank sees a non-overlapping partition of the dataset.

```bash
torchrun --standalone --nproc_per_node=4 train_ddp.py
```
```python
local_rank = int(os.environ["LOCAL_RANK"])   # torchrun set this — read, don't compute it
torch.cuda.set_device(local_rank)
```

**Handle:** Convert the single-GPU run to multi-GPU DDP launched with `torchrun` (correct `DistributedSampler`, per-rank logging, only rank-0 checkpointing), confirm near-linear throughput scaling, then articulate exactly when you'd reach for FSDP2 instead and what it shards.

---

## Rung 10 — [Master] Compilation, Inference, and Deployment

**Cluster:** `torch.compile` (TorchDynamo graph capture, AOTAutograd, TorchInductor) and graph breaks, eval/`inference_mode` serving patterns, `torch.export` producing a portable strict graph (`.pt2`), AOTInductor for ahead-of-time compiled shared-library artifacts, ExecuTorch for edge/on-device (`.pte` files via lightweight C++ runtime), TorchServe for HTTP-based managed serving, quantization for inference, and why TorchScript is considered legacy.

`torch.compile` is a JIT path: TorchDynamo captures Python bytecode into an FX graph using CPython frame evaluation hooks, AOTAutograd traces the backward ahead-of-time, and TorchInductor emits fused kernels (via OpenAI Triton on NVIDIA/AMD GPUs). Graph breaks — points where Dynamo can't trace and falls back to Python — are the main source of compile overhead and reduced speedup; the goal is to eliminate them. `torch.export` is the strict, portable alternative: it produces a fully serializable graph (no Python fallback) that can be handed off to AOTInductor (compiles to a `.so` shared library for server-side non-Python runtimes), TorchServe (HTTP serving with autoscaling), or ExecuTorch (edge devices and microcontrollers via a tiny C++ runtime). TorchScript (`torch.jit.script/trace`) predates this stack and is in maintenance mode — prefer `torch.export` for new work.

```python
compiled = torch.compile(model, mode="reduce-overhead")     # fast path, still Python
exported = torch.export.export(model, args=(example_input,))  # portable, no Python fallback
torch.export.save(exported, "model.pt2")
```

**Handle:** Take a trained model to a deployable artifact: accelerate it with `torch.compile` and measure the speedup, capture a portable graph with `torch.export`, and pick the right serving target (AOTInductor-compiled artifact, TorchServe, or ExecuTorch for edge) for a stated latency/footprint budget — justifying the choice.
