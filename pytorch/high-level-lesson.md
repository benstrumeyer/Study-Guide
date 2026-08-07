# PyTorch — The Complete Deep Learning Ladder

PyTorch is the dominant research-to-production deep learning framework: dynamic computation graphs that feel like plain Python, a smooth path from single-GPU experiments to multi-GPU distributed training, and an increasingly complete compiler and deployment stack. This lesson takes you from "what is a tensor" to shipping a compiled, deployed model, in ten levels. Each level builds on the one before it — the mental model from Level 1 (memory + metadata) recurs all the way through Level 10 (compiled graphs are just another layer of metadata on top of the same tensors).

By the end you will be able to: build and inspect any model as a tree of `nn.Module`s, feed it efficiently with `Dataset`/`DataLoader`, train it correctly with the right loss/optimizer/scheduler contract, run it fast and memory-safely with mixed precision, checkpoint and resume it safely, debug and profile it when it breaks, scale it across many GPUs, and finally compile, export, and deploy it to a server or an edge device.

**How to use this lesson:** Read it top to bottom once, then use it as a spoken-Q&A reference — ask to go deeper on any concept, ask for the code pattern for any pitfall, or ask to be quizzed level by level. Everything you need is self-contained here; no other file is required.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Tensors as the substrate — create, inspect, reshape, broadcast, interop with NumPy |
| 2 | Beginner | Autograd and the computation graph — `.backward()`, `.grad`, leaf vs non-leaf |
| 3 | Novice | The `nn.Module` model — parameters, buffers, train/eval behavior |
| 4 | Novice | Datasets, DataLoaders, and the input pipeline — feeding the GPU efficiently |
| 5 | Intermediate | The training loop, losses, and optimizers — the canonical five-step ritual |
| 6 | Intermediate | Devices, memory, and mixed precision — AMP, GradScaler, gradient accumulation |
| 7 | Advanced | Saving, loading, and reproducibility — checkpoints, `weights_only`, determinism |
| 8 | Advanced | Debugging and profiling training — NaN localization, `torch.profiler` |
| 9 | Expert | Scaling out: distributed training — DDP and FSDP2 |
| 10 | Master | Compilation, inference, and deployment — `torch.compile`, `torch.export`, serving targets |

---

## Level 1 — [Beginner] Tensors as the Substrate

**Cluster:** Tensor creation, dtype/shape/device attributes, indexing and slicing, elementwise math, reshape/view/permute, broadcasting rules, NumPy interop, contiguity.

### Teaching

A tensor is not magic — it's a typed n-dimensional *view* into a flat block of memory. Picture a long strip of numbers laid end to end: that strip is the **Storage**, a raw byte buffer. A "frame" laid over the strip — four numbers called **shape**, **stride**, **dtype**, **device** — tells PyTorch how to read that flat strip as an n-dimensional array. Reshaping, transposing, slicing are mostly manipulations of the frame, not the strip, which is why they're often instantaneous and zero-copy.

**Shape and stride.** `shape` gives the logical dimensions, e.g. `(3, 4)`. `stride` says how many elements to skip in memory to advance one position along each dimension; for a contiguous row-major `(3,4)` float32 tensor, stride is `(4, 1)`. Transpose it (`x.T`) and you get shape `(4,3)` with stride `(1,4)` — same storage, zero copy, but now **non-contiguous**: the stride no longer matches what row-major layout for that shape would produce.

**Contiguity** matters because `.view()` requires it (it demands a genuine zero-copy reinterpretation) while `.reshape()` will silently copy if needed. `.contiguous()` forces a fresh, standard-layout copy when one is required, and is a no-op otherwise. When in doubt, use `reshape`; use `view` when you want a hard guarantee that no copy happened.

**dtype** encodes the element type: `float32` (4 bytes, the default for weights), `float16`/`bfloat16` (2 bytes, used in mixed precision — more on this in Level 6), `int64`/`long` (indices, class labels), `uint8` (raw pixels), `bool` (masks). Python floats default to `float32` in PyTorch, not 64-bit — a deliberate memory/compute tradeoff. Watch for integer division: `uint8_tensor / 255` performs *integer* division and silently returns garbage; cast to float first.

**device** is part of a tensor's identity. Tensors on different devices (`cpu`, `cuda`, `mps`) cannot be combined — PyTorch errors loudly rather than silently moving data. Always resolve a device once (`"cuda" if torch.cuda.is_available() else "cpu"`) and move both model and data to it explicitly.

**Broadcasting** lets you write math over batches with zero Python loops — essential for GPU efficiency. The rule, applied right-to-left: prepend 1s to the shorter shape; two dimensions are compatible if equal or one of them is 1 (the size-1 dimension "stretches" for free, no copy); anything else errors. A `(4,1)` tensor plus a `(1,3)` tensor broadcasts to `(4,3)` without ever materializing a bigger intermediate array. The classic trap is misplacing the singleton dimension: a per-channel `(C,)` mean will *not* broadcast correctly against an `(N,C,H,W)` image tensor — you must reshape it to `(1,C,1,1)` first so the broadcast aligns on the channel axis rather than the trailing (width) axis.

**NumPy interop** has a sharp edge: `torch.tensor(numpy_array)` always copies; `torch.from_numpy(numpy_array)` shares memory (zero-copy, CPU-only, mutating one mutates the other). Going the other way, `.numpy()` fails on a CUDA tensor or a tensor that `requires_grad` — the fix is always the same chain: `.detach().cpu().numpy()`.

**Prove it:** Build a tiny image-normalization utility from scratch — load a batch of images into a tensor, reshape to `(N, C, H, W)`, normalize per-channel using broadcasting (no Python loops), and convert to/from NumPy.

---

## Level 2 — [Beginner] Autograd and the Computation Graph

**Cluster:** `requires_grad`, the dynamic computation graph, `.backward()`, `.grad` accumulation, leaf vs non-leaf tensors, `torch.no_grad()` and `torch.inference_mode()`, `.detach()`, why gradients accumulate and must be zeroed, reverse-mode autodiff conceptually.

### Teaching

Think of training as descending a foggy mountain by feel: you can't see the whole valley, only the slope under your feet, so you take a small step downhill and re-evaluate. The "slope" is the derivative of the loss with respect to every parameter simultaneously — and the loss is a composition of hundreds of operations. PyTorch computes all those derivatives at once using **reverse-mode automatic differentiation (autograd)**.

**requires_grad** is the flag: any tensor with `requires_grad=True` causes autograd to record every subsequent operation into a **computation graph** — a directed acyclic graph where nodes are `Function` objects (e.g. `MulBackward0`) and edges are tensor dependencies. This graph is built **dynamically, define-by-run** — there's no separate compile step; ordinary Python control flow (loops, conditionals) just works, and a fresh graph is constructed on every forward pass.

**Leaf vs non-leaf.** A **leaf tensor** is one you created directly (not the output of an operation) with `requires_grad=True` — these are your parameters, and after `.backward()` their gradients land in `.grad`. A **non-leaf tensor** is the output of an operation; it has a `grad_fn` pointing to the `Function` that produced it, but its `.grad` is `None` by default (call `.retain_grad()` before backward if you need to inspect it).

**`.backward()` and the chain rule.** Calling `.backward()` on a scalar loss walks the graph in reverse, starting from `dL/dL = 1.0`, applying the chain rule at every node: if `L = f(g(x))`, then `dL/dx = (dL/df)(df/dg)(dg/dx)`. This is efficient precisely because there's one scalar output (the loss) and millions of inputs (the parameters) — reverse mode computes all of them in a single backward pass. Calling `.backward()` on a non-scalar tensor without a `gradient` argument raises an error; in practice this usually means you forgot a `.mean()` or `.sum()`.

**Gradients accumulate — this is the single most important fact in this level.** Every `.backward()` call *adds* to whatever is already in `.grad`; it does not replace it. This is deliberate (it's what makes gradient accumulation across micro-batches possible in Level 6), but it means you must call `optimizer.zero_grad()` (or `tensor.grad.zero_()`) before every new backward pass, or gradients silently become the sum of all previous steps and training destabilizes.

**The three grad modes.** Default (grad mode) records everything. **`torch.no_grad()`** disables recording for a block — the resulting tensors can still be fed into later autograd-tracked code. **`torch.inference_mode()`** is stricter and faster: it also skips view-tracking and version-counter bookkeeping, but tensors created inside it cannot later be used in a graph outside it. Rule of thumb: use `inference_mode()` for pure inference/serving, `no_grad()` when you need the resulting "plain" tensors elsewhere (e.g., manual parameter updates).

**`.detach()`** severs a single tensor from the graph (shares storage, no `grad_fn`, `requires_grad=False`) — useful for pulling one value out of a computation without wrapping a whole block in `no_grad()`.

**The manual training loop** (no `nn`, no optimizer) makes the ritual explicit:
```
1. forward:  pred = X @ w + b
2. loss:     loss = ((pred - y)**2).mean()
3. backward: loss.backward()
4. update:   with torch.no_grad(): w -= lr * w.grad
5. zero:     w.grad.zero_()
```
Step 4 *must* be wrapped in `no_grad()` — otherwise `w = w - lr*w.grad` creates a brand-new non-leaf tensor named `w`, and next iteration's gradients flow through the update arithmetic itself, which is wrong and grows the graph unboundedly.

**Prove it:** Hand-implement gradient descent on a scalar function, then on a one-layer linear regression, using only tensors + autograd (no `nn`, no optimizer): call `.backward()`, read `.grad`, update weights manually, zero grads each step, and watch loss fall.

---

## Level 3 — [Novice] The nn.Module Model

**Cluster:** `nn.Module`, `__init__` vs `forward`, registered parameters and buffers, `nn.Linear`/`Conv2d`/activation/normalization layers, `nn.Sequential`, `parameters()` and `named_parameters()`, `.to(device)`, `train()` vs `eval()` mode and how it changes Dropout/BatchNorm.

### Teaching

`nn.Module` is a Matryoshka doll: every model is a tree of modules, each of which may contain more modules. Assign a sub-module or `nn.Parameter` as an attribute in `__init__`, and `nn.Module`'s `__setattr__` machinery auto-registers it into one of four internal dicts (`_parameters`, `_buffers`, `_modules`, hooks). This registration is *why* `.to(device)`, `.parameters()`, `.state_dict()`, and `.train()`/`.eval()` all work recursively across the whole tree with zero extra code from you — **as long as you obey the contract**: declare structure in `__init__`, do computation in `forward()`, never assign a raw tensor when you mean to register it.

**Parameters vs buffers.** A **parameter** (`nn.Parameter`) has `requires_grad=True` by default and appears in `model.parameters()` — exactly what an optimizer consumes; change it, it learns. A **buffer** (`self.register_buffer('name', tensor)`) is part of model state — saved in `state_dict()`, moved by `.to(device)` — but never touched by the optimizer. BatchNorm's `running_mean`/`running_var` are the canonical buffer: updated during the forward pass itself, not by gradient descent. **The most common beginner bug:** assigning a plain tensor (`self.mean = torch.tensor(...)`) instead of registering it as a buffer — it becomes invisible to `.to()`, silently staying on CPU after `model.to('cuda')`, and the next forward pass either crashes with a device mismatch or, worse, silently computes something wrong.

**`__init__` vs `forward`.** `__init__` declares structure only — no data flows. `forward()` runs the computation and is invoked via `model(x)`, never `model.forward(x)` directly — calling `.forward()` bypasses `__call__`, which is what fires registered hooks.

**`train()`/`eval()`** recursively flip a `self.training` boolean across the entire module tree. This is not cosmetic: **Dropout** randomly zeroes activations (scaling survivors by `1/(1-p)`) only in train mode; it's a no-op in eval. **BatchNorm** normalizes using the *current batch's* statistics in train mode (and updates its running-mean/var buffers via an exponential moving average as a side effect), but uses the frozen running statistics in eval mode — giving a single eval sample the same normalization it would have received in a large batch. Forgetting `model.eval()` before validation or serving means Dropout adds noise to predictions and BatchNorm computes statistics from a single-sample "batch," both silent correctness bugs.

**The standard toolkit:** `nn.Linear(in,out)` (registers `weight [out,in]` and `bias [out]`), `nn.Conv2d`, activations (`nn.ReLU`, `nn.GELU`), `nn.Dropout(p)`, `nn.BatchNorm1d/2d`, `nn.LayerNorm`. `nn.Sequential` chains layers that each take and return exactly one tensor — it cannot express branching (e.g., a residual `x + block(x)`), which requires a proper `nn.Module` subclass with custom `forward`.

**`.to(device)`** walks every parameter and buffer in the tree and moves the underlying storage; a plain unregistered tensor is left behind, silently. It moves the model — you must separately move every input tensor in the training loop, or you'll hit a device-mismatch `RuntimeError`.

**Freezing** a submodule: set `param.requires_grad = False` for its parameters. This removes it from the graph (no gradient computed) but it still shows up in `model.parameters()` — filter it out explicitly when constructing the optimizer (`[p for p in model.parameters() if p.requires_grad]`), or the frozen params just sit there uselessly (harmless, but wasteful).

**Prove it:** Build an MLP and a small CNN as `nn.Module` subclasses, inspect every registered parameter and buffer by name via `named_parameters()`/`named_buffers()`, and demonstrate the `train()`/`eval()` toggle changing BatchNorm and Dropout behavior on the same input.

---

## Level 4 — [Novice] Datasets, DataLoaders, and the Input Pipeline

**Cluster:** `Dataset` (map-style vs `IterableDataset`), `__len__`/`__getitem__`, `DataLoader`, batching, shuffle, `collate_fn`, transforms, `num_workers` and multiprocessing, `pin_memory`, `drop_last`, samplers.

### Teaching

Picture a sushi chef (your GPU) who can plate twenty pieces a minute, fed by a single messenger walking fish over one at a time. The chef finishes, looks up, and waits. The bottleneck is never the chef — it's the supply chain. `Dataset` and `DataLoader` *are* that supply chain, and getting them wrong means a $10,000 GPU sits idle most of the time.

**Map-style `Dataset`** (the common case) implements `__len__` and `__getitem__(idx)` — random access, which is what enables shuffling and worker-splitting. **`IterableDataset`** implements `__iter__` instead, for streams too large or unindexable to random-access (live sensors, database cursors); it has no built-in shuffle (you shuffle inside `__iter__` yourself) and each parallel worker gets its own copy of the iterator, so you must manually shard the stream with `get_worker_info()` to avoid duplicating data.

**What `DataLoader` actually does, per iteration:** draws indices (sequential, shuffled, or via a custom `Sampler`) → calls `dataset[i]` for each, possibly in parallel worker processes → passes the resulting list through `collate_fn` to assemble a batch → optionally pins memory → yields the batch.

**`num_workers`** spawns subprocesses that prefetch data while the GPU trains on the previous batch, overlapping I/O with compute. On Linux/macOS workers are *forked* (cheap, copy-on-write); on **Windows they are spawned** — a fresh interpreter re-imports your whole script — which makes the `if __name__ == "__main__":` guard **mandatory** on Windows (its absence causes infinite recursive worker spawning) and merely good practice on Linux. More workers isn't always faster — each has startup and memory cost; profile with `num_workers` in `[0, 2, 4, 8]` rather than assuming.

**`pin_memory=True`** allocates batch tensors in page-locked (non-swappable) host RAM, letting the GPU's DMA engine copy directly without an intermediate buffer — and it's the prerequisite for `non_blocking=True` transfers, which let the host-to-device copy overlap with GPU computation instead of blocking. Only meaningful with CUDA; guard it with `pin_memory=torch.cuda.is_available()`.

**`collate_fn`** merges a list of `__getitem__` outputs into a batch. The default recursively `torch.stack`s same-shaped tensors — it breaks the instant samples differ in shape (variable-length sequences, differently-sized images), raising `stack expects each tensor to be equal size`. A custom `collate_fn` pads (e.g. via `pad_sequence`) or otherwise reconciles shapes before stacking.

**Samplers** control index order: `RandomSampler` (shuffle), `SequentialSampler`, `WeightedRandomSampler` (oversamples minority classes for imbalanced data), `DistributedSampler` (non-overlapping per-rank partition, covered in Level 9). Note `shuffle=True` on the DataLoader is incompatible with providing a custom sampler — shuffling responsibility belongs to one or the other, never both.

**Other knobs:** `drop_last` discards a small final batch (important if the model uses BatchNorm, which is unstable on tiny batches); `persistent_workers=True` keeps worker processes alive across epochs (avoids re-spawn cost, valuable on Windows or when `__init__` is expensive); `prefetch_factor` controls how many batches each worker queues ahead of time.

**Prove it:** Write a custom `Dataset` for a folder of labeled examples with a transform pipeline and a custom `collate_fn` for variable-length inputs, then wire a `DataLoader` with `num_workers > 0` and `pin_memory=True` and confirm batches arrive correctly shaped on the GPU.

---

## Level 5 — [Intermediate] The Training Loop, Losses, and Optimizers

**Cluster:** The canonical loop (forward → loss → `zero_grad` → `backward` → `step`), loss functions (`CrossEntropyLoss` vs `NLLLoss + log_softmax`, `MSELoss`, `BCEWithLogitsLoss`) and which expect raw logits, optimizers (SGD + momentum, Adam, AdamW), learning-rate schedulers, gradient clipping, train/val split and metric tracking.

### Teaching

Coaching an athlete has a ritual: show a challenge, score the failure, wipe the whiteboard, diagnose why, give corrections. Skip wiping the whiteboard and today's corrections tangle with yesterday's. That's the training loop:

```
optimizer.zero_grad()               # clear stale gradients FIRST
outputs = model(inputs)             # forward — builds the graph
loss = criterion(outputs, targets)  # scalar loss
loss.backward()                     # fills .grad on every parameter
optimizer.step()                    # applies the update rule using .grad
```

**The loss-function contract is where most silent bugs live.** The model's raw output is called **logits** — unnormalized scores, not probabilities. `nn.CrossEntropyLoss` internally fuses `log_softmax` + `NLLLoss` and *expects raw logits* with integer class-index targets; if you pre-apply softmax yourself, you're feeding near-0/near-1 probabilities through an internal log-softmax a second time, which mangles the gradient signal — the loss still decreases, just toward the wrong objective, with no error raised. `nn.NLLLoss` is the explicit two-step version — it wants *log-probabilities* (output of `log_softmax` yourself), useful when you need those log-probs for something else (e.g. beam search). `nn.BCEWithLogitsLoss` fuses sigmoid + binary cross-entropy for binary/multi-label problems and, likewise, expects raw logits — never pre-apply sigmoid, and never confuse it with the plain `nn.BCELoss`, which wants probabilities and is numerically less stable. `nn.MSELoss` is for regression with no activation constraint. Dtype matters too: `CrossEntropyLoss` wants `long` integer targets; `BCEWithLogitsLoss` and `MSELoss` want `float` targets.

**Optimizers** read `.grad` and apply an update rule. **SGD with momentum** accumulates a velocity vector that smooths noisy gradients — competitive with Adam on vision tasks when well-tuned, but sensitive to learning rate. **Adam** maintains per-parameter running means of gradients (first moment) and squared gradients (second moment) for an adaptive per-parameter learning rate — much more forgiving of LR choice. **AdamW** fixes a subtle Adam bug: Adam's weight decay was entangled with its adaptive scaling, so larger-gradient parameters got disproportionately less regularization; AdamW decouples weight decay, applying it directly to the parameters. **AdamW is the current default** for both transformers and CNNs.

**LR schedulers** live in `torch.optim.lr_scheduler` and step *after* `optimizer.step()`. `StepLR` multiplies LR by `gamma` every `step_size` epochs — blunt but predictable. `CosineAnnealingLR` decays smoothly along a cosine curve to `eta_min` over `T_max` steps — a strong default when you know your epoch count. `OneCycleLR` ramps LR up then back down within a single run and — the exception to the rule — steps *per batch*, not per epoch, requiring `steps_per_epoch` at construction. Stepping the wrong scheduler at the wrong cadence (per-batch vs per-epoch) is a real and easy mistake.

**Gradient clipping** (`torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)`) computes the global L2 norm across all gradients and, if it exceeds `max_norm`, rescales all of them proportionally (preserving relative magnitudes) — called after `.backward()`, before `.step()`. It guards against a single bad batch sending parameters somewhere the model never recovers from. Its return value (the pre-clip norm) is itself a valuable health signal worth logging — silent clipping can mask an ongoing explosion.

**Train/val discipline:** `model.train()` for the training loop (Dropout active, BatchNorm uses batch stats), `model.eval()` + `torch.no_grad()` for validation (Dropout off, BatchNorm uses running stats, no graph built). Track training loss (is it fitting?), validation loss (is it generalizing?), and validation accuracy. Training loss falling while validation loss rises means **overfitting**.

**Prove it:** Train the Level-3 CNN end-to-end on a real dataset: a clean train/validate loop with the correct logits-aware loss, AdamW, a scheduler (cosine or step), gradient clipping, and per-epoch validation metrics plotted to show convergence.

---

## Level 6 — [Intermediate] Devices, Memory, and Mixed Precision

**Cluster:** CUDA/MPS/CPU device management, `.to()` and `non_blocking` transfers, GPU memory model and the meaning of CUDA OOM, `torch.amp.autocast` + `GradScaler`, float16 vs bfloat16, when AMP helps (Tensor Cores) and when it doesn't, gradient accumulation to fit larger effective batches.

### Teaching

Your GPU is a small, blazingly fast desk; CPU RAM is the filing cabinet across the room. Training happens on the desk; a **CUDA OOM** is simply the desk being full — it is information, not mysterious failure: your activations, parameters, gradients, and optimizer states together exceed device memory.

**The CUDA memory model.** PyTorch uses a **caching allocator**: it requests large blocks from CUDA up front and sub-allocates internally, avoiding slow per-tensor driver round-trips. **Allocated memory** is bytes held by live tensors; **reserved memory** is everything PyTorch has claimed from CUDA, including free chunks still sitting in its cache. `torch.cuda.max_memory_allocated()` gives the peak since the last reset; the gap between reserved and allocated often signals *fragmentation* — memory technically free but not contiguous enough to satisfy a new request (try `PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True` before reducing batch size). Memory peaks during **backward**, not forward — the graph keeps all forward activations alive until backprop consumes them; after `optimizer.step()`/`zero_grad()`, the graph is released and allocation drops sharply. Forgetting `zero_grad()`, or accumulating `loss` (a graph-attached tensor) instead of `loss.item()` in a Python list, silently grows memory across steps.

**`non_blocking` transfers.** With `pin_memory=True` upstream, `.to(device, non_blocking=True)` starts the host-to-device DMA asynchronously — the CPU moves on immediately, and the GPU correctly waits via CUDA stream ordering when the data is actually needed. This overlaps data movement with compute. Without pinned memory, `non_blocking=True` silently degrades to a synchronous copy.

**Mixed precision: the mechanism.** Modern GPUs (Volta+) have Tensor Cores — dedicated matmul units roughly 2x faster on 16-bit inputs. `torch.amp.autocast(device_type, dtype)` is a context manager that automatically casts *eligible* ops (matmuls, convolutions, linear layers) to the lower-precision dtype while leaving numerically sensitive ops (reductions, softmax, loss computation) in float32 — you never cast anything by hand. **`float16`** has 10 mantissa bits but a narrow exponent range, so gradients can genuinely underflow to zero — this is what **`GradScaler`** exists to fix: it multiplies the loss by a dynamic scale factor before `.backward()` (making gradients survive fp16 arithmetic), then unscales before the optimizer step; it also detects `inf`/`NaN` gradients, skips that step, and shrinks the scale factor, growing it back when batches are clean. **`bfloat16`** has the same 8-bit exponent width as float32 (so the same dynamic range — underflow is rare) but fewer mantissa bits; **it does not need and should not use `GradScaler`** — bfloat16 is generally preferred on Ampere+ GPUs and TPUs, while float16 may still edge out on older Tensor Core hardware. The modern unified API is device-agnostic: `torch.amp.autocast(device_type=..., dtype=...)` and `torch.amp.GradScaler(device)` — the older `torch.cuda.amp.*` namespace is deprecated.

**Gradient accumulation** simulates a larger batch than fits in memory: run N forward/backward passes *without* calling `optimizer.step()`, letting `.grad` accumulate, then step once — effective batch size = `N × micro_batch_size`. Critically, **divide the loss by N before `.backward()`** — otherwise gradient magnitude scales with N and throws off everything the optimizer was calibrated for (momentum, weight decay, adaptive moments). With `GradScaler`, call `scaler.step()`/`scaler.update()` only at the accumulation boundary, never mid-accumulation — changing the scale factor partway through corrupts the accumulated gradients' consistency.

**Prove it:** Take the Level-5 training run and make it device-agnostic and memory-efficient: add `torch.amp.autocast` + `GradScaler` (verify loss/accuracy hold), add gradient accumulation, and deliberately trigger then diagnose a CUDA OOM, reporting peak memory via `torch.cuda.max_memory_allocated()` before and after.

---

## Level 7 — [Advanced] Saving, Loading, and Reproducibility

**Cluster:** `state_dict` for model and optimizer, full training checkpoints (epoch, scheduler, scaler), `torch.save`/`torch.load` and the `weights_only` security shift, `map_location` for cross-device loading, safetensors as a pickle-free format, seeding (`torch`/`numpy`/`python`) and determinism caveats, strict vs non-strict `load_state_dict`.

### Teaching

Copying a novel by hand, if your pen runs dry mid-chapter, you can resume from the last sentence — *if* you also noted the chapter, the style guide, and your bookmark. A training run has the equivalent state beyond the weights: the optimizer's momentum (built over thousands of steps), the scheduler's internal step counter, the AMP scaler's calibrated scale factor, and the epoch counter. Lose any of them and you don't resume — you silently restart with degraded state.

**`state_dict`** is the portable unit: `model.state_dict()` returns a plain `OrderedDict` mapping names to tensors — no class references, no bytecode — so it survives class renames and Python-version drift in a way saving the whole model object cannot. **Save `state_dict()`, never the raw model object** (`torch.save(model, ...)` ties the file to the exact importable class path forever). `load_state_dict(strict=True)` (the default) demands exact key correspondence, raising on any mismatch; `strict=False` returns `(missing_keys, unexpected_keys)` instead of raising — useful for loading a pretrained backbone under a different head, dangerous as a silent default in production. Optimizers, schedulers, and `GradScaler` all have their own `state_dict()`/`load_state_dict()` too, and skipping any of them means Adam restarts with zero momentum (a visible loss spike) or the scheduler resets its clock.

**`torch.save`/`torch.load` and the security shift.** `torch.save` serializes via Python's `pickle`, which can embed arbitrary callables — deserializing an untrusted `.pt` file can execute arbitrary code, equivalent to running an unsigned executable. As of **PyTorch 2.6, `weights_only=True` is the default** for `torch.load` — it restricts deserialization to tensors and primitive types/containers, raising on anything else. This addressed a real vulnerability (CVE-2025-32434 affected ≤2.5.1's pickle-based loading). If your checkpoint contains only tensors/primitives (as a well-structured one should), `weights_only=True` just works; for a custom class you must explicitly allowlist it via `torch.serialization.add_safe_globals([MyClass])` rather than falling back to `weights_only=False`, which throws away the protection.

**`map_location`** redirects device placement on load — e.g. `map_location="cpu"` loads a GPU-saved checkpoint onto a CPU-only machine. The idiomatic pattern: load onto CPU, `load_state_dict`, then call `.to(device)` — but note that after loading optimizer state on CPU, its *internal* tensors (momentum buffers) stay on CPU and must be moved explicitly by looping over `optimizer.state.values()`, since `.to(device)` on the model doesn't touch the optimizer.

**safetensors** (Hugging Face) is a zero-pickle format: a JSON header plus raw tensor data at fixed offsets — memory-mappable, fast, supports lazy/partial loading, cross-language. Its limitation: it stores *only* tensors, not the integers/Python scalars a full checkpoint dict needs (epoch, best-val-loss) — store weights as `.safetensors` and small metadata separately.

**Seeding and determinism, honestly.** Reproducibility requires seeding four independent generators: Python's `random`, NumPy, `torch.manual_seed` (CPU + current-device CUDA), and `torch.cuda.manual_seed_all` (all devices) — plus a `worker_init_fn` to seed each DataLoader worker independently, since they don't inherit the main process's RNG state automatically. Even with identical seeds, **GPU ops are not bitwise-deterministic by default**: floating-point reduction order varies with parallelism, cuDNN autotunes and may pick a different algorithm run to run, cuBLAS workspace algorithms depend on runtime memory alignment. `torch.use_deterministic_algorithms(True)` (plus `cudnn.deterministic=True`, `cudnn.benchmark=False`, and the `CUBLAS_WORKSPACE_CONFIG` env var set *before* importing torch) requests strict determinism, raising on any op lacking a deterministic kernel. The honest caveat: determinism is not guaranteed across PyTorch versions, CUDA versions, or hardware generations — track your environment (`torch.__version__`, CUDA version, GPU model) alongside experiment logs; that is the reproducibility that actually matters for most purposes. For truly bit-identical resume you must also save/restore RNG state itself (`torch.get_rng_state()`, `torch.cuda.get_rng_state_all()`, plus Python's and NumPy's).

**Resumable training pattern:** checkpoint model + optimizer + scheduler + scaler + epoch + best-val-loss in one flat dict; write atomically (temp file + `os.replace`) so a mid-write crash can't corrupt the checkpoint; on resume, `start_epoch = ckpt["epoch"] + 1` (an off-by-one here silently re-runs the last completed epoch).

**Prove it:** Implement resumable training: checkpoint model + optimizer + scheduler + scaler + epoch, kill the process mid-run, and resume to bit-similar continuation; load the same weights onto CPU via `map_location` and with `weights_only=True`, noting why the insecure-pickle default changed.

---

## Level 8 — [Advanced] Debugging and Profiling Training

**Cluster:** Diagnosing NaN/Inf loss, exploding/vanishing gradients, `autograd.detect_anomaly`, gradient and activation inspection, the loss-not-decreasing checklist (LR, data leak, label/logit mismatch, frozen params), `torch.profiler` with the schedule (`wait`/`warmup`/`active`), reading CPU vs GPU time, finding dataloader bottlenecks and GPU underutilization.

### Teaching

An experienced mechanic diagnosing a car that won't start has a checklist — battery, then fuel, then spark — because every symptom has a finite cause set. Training failures split into two families requiring completely different tools: **numerical failures** (NaN/Inf loss, exploding/vanishing gradients — bugs in the graph itself) and **throughput failures** (the model learns, but slowly, because the GPU sits idle waiting for data). Using the profiler to chase a NaN is like checking tyre pressure for a transmission fault.

**How NaNs propagate.** PyTorch evaluates eagerly, so a NaN born mid-graph (e.g. `log(0.0) = -inf`, then `-inf * 0.0 = NaN`) silently flows forward through every downstream op. By the time `.backward()` runs, every parameter's gradient is NaN, and one `optimizer.step()` overwrites every weight with NaN — the loop keeps printing `loss=nan` forever with no crash. The NaN's *origin* may be several layers upstream of where you first notice it.

**`torch.autograd.detect_anomaly()`** solves this: it re-runs the backward pass with extra bookkeeping so every backward function checks its own output for NaN/Inf and, if found, raises a `RuntimeError` with a stack trace pointing at the *forward* operation that produced the corresponding problematic node — e.g. "`LogBackward0` returned nan" pointing straight at your `torch.log(softmax(x))` line. This roughly doubles compute/memory cost — use only for debugging, gate it behind a flag, never leave it on in production. When the traceback is unhelpfully generic, bisect manually: run one sample forward, print `torch.isnan(activation).any()` after each layer until `True` appears.

**Gradient norms as a health signal.** The L2 norm of a parameter's gradient tells you how hard it's being pushed. In a healthy run, norms are roughly stable or slowly decreasing and similar in magnitude across layers; a sudden spike to `inf` means an explosion in progress, a sudden drop to zero means gradient flow stopped there (often from an accidental `.detach()` or stray `no_grad()` block upstream — the loss still falls, but only downstream parameters ever learn, a subtle bug). `clip_grad_norm_` conveniently *returns* the pre-clip total norm — log it every step; clipping without watching this number can silently mask an ongoing explosion, making training look stable while taking tiny, wrong-direction steps.

**The loss-not-decreasing checklist** (work through in order before assuming a deep bug): (1) **learning rate** wrong — too high oscillates/explodes, too low crawls or stalls; (2) **data leak** — fit any statistics (mean/std/vocab) on train only, split before computing anything; (3) **label/logit mismatch** — the silent killer from Level 5: feeding softmax output into `CrossEntropyLoss`; (4) **frozen parameters** — check `param.grad is None` after the first backward to catch an accidentally-frozen layer; (5) **wrong reduction** — `reduction='sum'` instead of `'mean'` scales the loss (and gradients) by batch size, causing apparent explosions that are really just a scale mismatch; (6) **`zero_grad()` ordering** — called after `step()` instead of before accumulates gradients across batches.

**`torch.profiler`** attaches to PyTorch's dispatch layer and CUDA event system, recording per-operator CPU time (Python-call-to-kernel-return) and, separately, CUDA time (actual GPU kernel execution — asynchronous, so these two numbers diverge meaningfully). The **schedule** (`wait`, `warmup`, `active`, `repeat`) controls which steps get recorded: `wait` steps run normally (profiler off), `warmup` steps trace but discard (draining CUDA-context/JIT startup noise), `active` steps are the ones you actually analyze. A typical setting is `wait=1, warmup=1, active=3`. `prof.step()` must be called once per iteration, after `optimizer.step()` — calling it elsewhere desynchronizes the schedule.

**Reading CPU vs GPU time** distinguishes the two situations that matter: if GPU kernel time ≈ wall time and CPU time is small, you're **compute-bound** — optimize the model. If CPU time dominates with visible gaps between GPU kernel bursts, you're **data-bound** — the tell-tale trace pattern is a long `DataLoader.__iter__`/`collate_fn` span, a brief GPU burst, then another long idle gap. `nvidia-smi dmon -s u` gives real-time utilization; 20-30% during training screams dataloader-bound, while a well-fed run should sustain 80-95%+. The fix is the Level-4 toolkit: raise `num_workers`, enable `pin_memory`, add `persistent_workers=True` (its absence causes a worker-respawn stall at the top of every epoch, invisible unless you're looking for it).

**Prove it:** Take a deliberately broken training run (NaN loss + a starved GPU) and fix it methodically: use `detect_anomaly` and gradient-norm logging to localize the NaN, then use `torch.profiler` to prove the GPU is dataloader-bound and raise utilization by tuning the input pipeline.

---

## Level 9 — [Expert] Scaling Out — Distributed Training

**Cluster:** Data parallelism vs model/parameter sharding, `DistributedDataParallel` (DDP) and the process-group model, `torchrun` and rank/world_size/local_rank, `DistributedSampler`, gradient all-reduce, when a model no longer fits one GPU and you need FSDP2 (sharded params/grads/optimizer states, DTensor/DeviceMesh), and the tradeoffs vs DDP.

### Teaching

Baking hundreds of loaves for a banquet: hire more bakers, give each the identical recipe, split the dough, and at day's end average everyone's technique notes — that's **DDP**: every worker holds a full model replica, processes its own data shard, and gradients are averaged (all-reduced) after backward. Now imagine the recipe itself is too big to fit on any one workbench — you tear it into pages and hand different bakers different pages, who must coordinate mid-bake — that's **FSDP2**: each worker owns only a *shard* of parameters, gradients, and optimizer state. **The dividing line is memory**: if the model fits on one GPU with room for activations and optimizer state, start with DDP; if it doesn't, reach for FSDP2.

**The process-group model.** Every distributed process calls `torch.distributed.init_process_group(backend=...)`, which connects all processes into a **process group** — the scope within which collective operations (all-reduce, all-gather, broadcast, barrier) happen. Each process gets a **rank** (0 to world_size−1, globally unique) and knows the **world_size**; on a single machine, **local_rank** maps directly to a physical GPU index. **`nccl`** is the standard GPU backend (fast, NVLink/PCIe-aware); **`gloo`** is the CPU fallback, useful for debugging without GPUs. **`torchrun`** (replacing the deprecated `torch.distributed.launch`) sets `RANK`, `LOCAL_RANK`, `WORLD_SIZE`, `MASTER_ADDR`, `MASTER_PORT` automatically — your script just reads them from the environment.

**DDP mechanics.** At construction, DDP broadcasts rank-0's weights to every other rank so all replicas start identical, then registers backward hooks on every parameter. During backward, as each gradient becomes ready, DDP groups them into fixed-size **buckets** (default 25 MB) and launches an asynchronous **all-reduce** per bucket as soon as it fills — averaging that bucket's gradients across all ranks and writing the mean back everywhere. Because bucket all-reduces fire *while* earlier layers are still computing their gradients, communication overlaps with compute — this overlap is what makes DDP fast. By the time backward finishes, every rank holds identical averaged gradients, so a plain `optimizer.step()` on each rank keeps replicas in lockstep with zero explicit synchronization. Access the raw underlying module via `ddp_model.module` — essential for checkpointing (saving `ddp_model.state_dict()` directly prefixes every key with `module.`, breaking later loads into a plain model).

**`DistributedSampler`** partitions dataset indices so each rank sees a disjoint slice per epoch. Two non-negotiable rules: pass `shuffle=False` to the `DataLoader` itself (the sampler owns shuffling), and call **`sampler.set_epoch(epoch)`** at the top of every epoch loop — the sampler seeds its shuffle from the epoch number, so skipping this means every epoch sees the *identical* permutation, silently defeating shuffling for the entire run.

**FSDP2** (`torch.distributed.fsdp.fully_shard`, stable since 2.4+) represents sharded parameters as **DTensor**s — a distributed-tensor abstraction carrying placement metadata across a **DeviceMesh**. It shards parameters, gradients, *and* optimizer states per-parameter across ranks (unlike FSDP1's flat-buffer approach, which is deprecated as of 2.11). Mechanically: pre-forward hooks **all-gather** the full parameter tensors from all shards just before they're needed, the forward runs normally, the unsharded copy is immediately freed — you're back to holding only your shard. The same gather-and-free cycle repeats for backward; afterward gradients are **reduce-scattered** (reduced and re-sharded in one op) and the optimizer step runs on the local shard only. Peak memory at the gather window briefly touches full-parameter size per layer, but with prefetching this overlaps with compute of the *previous* layer, keeping steady-state peak well below full-model cost. **Critical ordering pitfall:** the optimizer must be constructed *after* `fully_shard(model)` — constructing it first hands the optimizer references to the pre-sharding (unsharded) parameters, which go stale once sharding happens.

**When to reach for which:** model comfortably fits + margin for activations/optimizer state → DDP (simpler, lower overhead). Model barely fits but optimizer state tips it over → FSDP2, potentially sharding just the outer module. Model doesn't fit at all → FSDP2, full shard. Frozen parameters (PEFT/LoRA) → FSDP2's per-parameter sharding handles this more cleanly than FSDP1 ever did.

**Practical pitfalls beyond the mechanics:** log and checkpoint only from rank 0 (`if is_main():`), guarded by `dist.barrier()` so other ranks don't race ahead of a write; scaling GPU count scales *effective* batch size too (per-rank batch × world_size) — decide your target effective batch size first and divide, and consider scaling learning rate accordingly; `find_unused_parameters=True` is required for models with conditional/branching forward paths but adds a real per-step graph-traversal cost — prefer restructuring the model to avoid it, or use `static_graph=True` when the graph truly never changes shape.

**Prove it:** Convert the single-GPU run to multi-GPU DDP launched with `torchrun` (correct `DistributedSampler`, per-rank logging, only rank-0 checkpointing), confirm near-linear throughput scaling, then articulate exactly when you'd reach for FSDP2 instead and what it shards.

---

## Level 10 — [Master] Compilation, Inference, and Deployment

**Cluster:** `torch.compile` (TorchDynamo graph capture, AOTAutograd, TorchInductor) and graph breaks, eval/`inference_mode` serving patterns, `torch.export` producing a portable strict graph (`.pt2`), AOTInductor for ahead-of-time compiled shared-library artifacts, ExecuTorch for edge/on-device (`.pte` files via lightweight C++ runtime), TorchServe for HTTP-based managed serving, quantization for inference, and why TorchScript is considered legacy.

### Teaching

A trained model is a recipe written in Python — flexible for iterating, not how you run a restaurant kitchen at scale. Deployment translates the recipe into a standard operating procedure. Every choice here trades off four quantities: **latency** (one request, end to end), **throughput** (requests/second — batching raises this but raises per-item latency too), **footprint** (binary size + memory), and **portability** (which hardware/OS the artifact runs on).

**`torch.compile` is three cooperating layers, not one thing.** **TorchDynamo** intercepts your function at the Python bytecode level (via CPython frame-evaluation hooks), traces the ops it sees into an FX graph, and installs **guards** — runtime assertions about shapes/dtypes/values that were true at capture time. Later calls check the guards; if they hold, Python is skipped entirely in favor of the cached compiled kernel; if a guard fails (e.g., a new batch size), Dynamo **recompiles**. **AOTAutograd** sits below Dynamo, jointly tracing forward *and* backward ahead of time (via joint-graph tracing) so the next layer can fuse optimizations across both directions — for inference-only compilation the backward graph is simply discarded. **TorchInductor** is the code-generation backend: it lowers the ATen-level FX graph into Triton kernels (CUDA/AMD) or C++/OpenMP (CPU), performing operator fusion and, in `max-autotune` mode, benchmarking multiple kernel candidates to pick the fastest for your specific hardware.

**Graph breaks** happen when Dynamo hits Python it can't trace — data-dependent control flow like `if tensor.item() > 0.5`, calls into unsupported C extensions, `print()` side effects mid-forward. Dynamo compiles what it captured, drops to Python for the untraceable piece, resumes tracing after. Breaks aren't fatal but they're boundaries that block cross-boundary kernel fusion — a model riddled with breaks may see near-zero speedup because the GPU keeps getting starved by Python round-trips. Diagnose with `torch._dynamo.explain(model)(example_input)`; demand zero tolerance with `torch.compile(model, fullgraph=True)`, which raises loudly instead of silently splitting.

**`torch.export`** takes the opposite stance from `torch.compile`: no guards, no Python fallback, ever. It traces *exhaustively* and produces an `ExportedProgram` — a self-contained, serializable, portable data structure (an ATen-level graph + state dict + shape metadata) that can be saved to a `.pt2` file and reloaded anywhere. If the model contains anything Dynamo would treat as a graph break, `export` raises an error instead of silently splitting — a portable artifact must be *fully* captured or it isn't portable. Dynamic dimensions are declared explicitly via `torch.export.Dim(name, min=, max=)`.

**From an `ExportedProgram`, three deployment targets:**

- **AOTInductor** compiles it ahead-of-time into a hardware-specific shared library (`.so`) exposing a stable C ABI, callable from C++ with zero Python runtime and zero JIT warmup — the highest-throughput server path. Critically, the artifact is hardware-specific: a `.so` built for an A100 gives undefined behavior (or silently wrong results) on an H100; recompile per target hardware, treat `.so` files as build artifacts, not portable weights.
- **ExecuTorch** targets edge and mobile (ARM CPU, Apple Neural Engine, Qualcomm Hexagon): a pure-C++ executor with no Python, statically-planned memory allocation (essential for devices without virtual memory), and hardware-specific **delegation** — subgraphs a backend SDK can handle are handed off at export time, the rest runs on the default executor. Produces a `.pte` artifact. The delegation API evolves quickly; always check current ExecuTorch docs for your target backend.
- **TorchServe** is managed serving: wraps the model in a Python **handler** (pre/post-processing + inference), packages everything into a `.mar` archive, and exposes REST/gRPC inference, a management API (register/scale workers), and Prometheus-compatible metrics. It wraps Python-runtime inference (it can serve compiled artifacts too) rather than eliminating Python the way AOTInductor/ExecuTorch do.

**Quantization** reduces weight/activation precision (INT8/INT4/FP8) to cut memory bandwidth — the dominant inference cost for large models — and unlock specialized low-precision compute paths. The modern API lives in **TorchAO** (`torch.ao`), a tensor-subclass approach that composes cleanly with `compile`/`export`. **Post-training quantization (PTQ)** applies after training with no retraining (`quantize_(model, int8_weight_only())`) — fast, but can meaningfully degrade accuracy under aggressive (INT4) quantization. **Quantization-aware training (QAT)** inserts fake-quantization nodes during training so the model adapts to the precision loss, recovering much of PTQ's accuracy cost, at the price of a training run. Always re-validate accuracy on a held-out set after quantizing — a silent correctness bug otherwise.

**Why TorchScript is legacy.** `torch.jit.script`/`torch.jit.trace` was the original export mechanism — a restricted Python subset that was painful to author, tracing that silently baked in concrete values, and a PyTorch-internal IR downstream compilers struggled to consume. `torch.export` supersedes it for all new work; TorchScript is officially deprecated as of PyTorch 2.9+, and the two systems produce incompatible artifacts that cannot be mixed.

**The workflow, concretely:** always `model.eval()` first (compiling/exporting in train mode bakes in Dropout/BatchNorm training behavior); benchmark an eager baseline with warmup iterations excluded (the *first* call to a compiled model triggers compilation, which can take minutes — including it in timing makes `torch.compile` look like a regression); use `torch.inference_mode()` (strictly stronger than `no_grad()` — it also skips version-counter tracking) in all serving code; check graph breaks with `torch._dynamo.explain`; export with explicit `Dim` bounds for any dynamic dimension; sanity-check the exported program's output against eager with `torch.allclose` before shipping; pick AOTInductor/TorchServe/ExecuTorch based on your stated latency/footprint/portability constraint.

**Prove it:** Take a trained model to a deployable artifact: accelerate it with `torch.compile` and measure the speedup, capture a portable graph with `torch.export`, and pick the right serving target (AOTInductor-compiled artifact, TorchServe, or ExecuTorch for edge) for a stated latency/footprint budget — justifying the choice.

---

## Glossary

**activation function** — Non-linear function (ReLU, GELU, SiLU) applied element-wise; without it, stacking layers collapses to one linear transform.

**AdamW** — Adam with weight decay decoupled from the adaptive gradient update, applied directly to weights. Current default optimizer for most tasks.

**all-reduce** — Collective op: every process contributes a tensor, all receive the element-wise sum/mean. DDP's mechanism for averaging gradients across ranks.

**all-gather** — Collective op: each process contributes a shard, all receive the full concatenated result. FSDP2's mechanism for reconstructing full parameters before forward/backward.

**reduce-scatter** — Inverse of all-gather: each process contributes a full tensor, a reduction is applied, each receives only its shard of the result. FSDP2 uses this to re-shard gradients after backward.

**AOTInductor** — Compiles an `ExportedProgram` ahead-of-time into a hardware-specific shared library (`.so`), callable from C++ with no Python runtime.

**AOTAutograd** — Component between Dynamo and Inductor; jointly traces forward and backward ahead of time for cross-pass optimization.

**autocast** — `torch.autocast(device_type, dtype)`; casts eligible ops to a lower-precision dtype while keeping sensitive ops in float32.

**autograd** — PyTorch's automatic differentiation engine; records ops on `requires_grad=True` tensors and computes gradients via reverse-mode differentiation on `.backward()`.

**backpropagation** — The chain-rule algorithm, implemented by autograd, that populates every parameter's `.grad`.

**batch** — A subset of training data processed together in one forward/backward pass.

**BatchNorm** — Normalizes activations across the batch dimension; uses batch statistics in train mode, running statistics in eval mode. `SyncBatchNorm` synchronizes stats across distributed ranks.

**BCEWithLogitsLoss** — Fused sigmoid + binary cross-entropy; expects raw logits, numerically stable.

**bfloat16 (bf16)** — 16-bit float, same 8-bit exponent as float32 (wide range, rare underflow), 7 mantissa bits. No `GradScaler` needed. Native on Ampere+ and TPUs.

**broadcasting** — Automatic expansion of compatible-but-different tensor shapes for elementwise ops; dimensions match if equal or one is 1.

**buffer** — A tensor registered via `register_buffer`; saved in `state_dict`, moved by `.to()`, but not trainable (no `.grad`, not in `parameters()`).

**checkpoint (training)** — Serialized model/optimizer/scheduler/scaler state for resuming training. Distinct from **gradient/activation checkpointing** (`torch.utils.checkpoint`), which trades compute for memory by recomputing activations during backward instead of storing them.

**collate_fn** — Callable that merges a list of `Dataset` samples into a batch; custom versions handle variable-length/irregular data.

**computation graph** — The DAG autograd builds dynamically as ops execute on `requires_grad=True` tensors; walked in reverse by `.backward()`.

**contiguity** — Whether a tensor's memory layout matches row-major traversal order of its logical shape. `.view()` requires it; `.contiguous()` produces it (copying if needed).

**CrossEntropyLoss** — Fused `log_softmax` + `NLLLoss`; expects raw logits and integer class targets.

**CUDA** — NVIDIA's GPU compute platform; tensors move there via `.to('cuda')`.

**CUDA OOM** — `torch.cuda.OutOfMemoryError`; allocator can't satisfy a request. Diagnose via allocated/reserved memory gap (fragmentation) before assuming batch size is the only lever.

**DataLoader** — Wraps a `Dataset`; handles batching, shuffling, multi-process prefetch, pin-memory transfer.

**Dataset** — Abstract base requiring `__len__`+`__getitem__` (map-style) or `__iter__` (`IterableDataset`, streaming).

**detach** — `.detach()`; new tensor sharing storage but severed from the graph, `requires_grad=False`.

**detect_anomaly** — `torch.autograd.detect_anomaly()`; re-runs backward with NaN/Inf checks, raising with a traceback to the originating forward op.

**device** — Hardware location of a tensor (`cpu`, `cuda`, `mps`); cross-device ops error.

**DistributedDataParallel (DDP)** — Wraps a model so each process holds a full replica, processes a data shard, and gradients are all-reduced (bucketed, overlapped with backward) after each backward pass.

**DistributedSampler** — Partitions a dataset so each rank sees a non-overlapping subset; requires `set_epoch(epoch)` each epoch for correct shuffling.

**Dropout** — Randomly zeroes activations (scaled to preserve expectation) in train mode only; no-op in eval.

**dtype** — Element type (`float32`, `float16`, `bfloat16`, `int64`, `bool`, etc.).

**DTensor** — Distributed tensor type carrying sharding/placement metadata across a `DeviceMesh`; how FSDP2 represents sharded parameters.

**embedding** — Learned lookup table (`nn.Embedding`) mapping integer indices to dense vectors.

**epoch** — One full pass through the training dataset.

**eval mode** — `model.eval()`; Dropout disabled, BatchNorm uses running stats. Does not itself disable gradient tracking — pair with `no_grad()`/`inference_mode()`.

**ExecuTorch** — On-device inference runtime; takes an `ExportedProgram`, applies hardware-specific delegation, produces a `.pte` artifact runnable without Python.

**float8 (fp8)** — 8-bit float for training/inference on Hopper+ hardware via `torchao`; higher throughput than bf16, more numerically delicate.

**forward pass** — Execution of `nn.Module.forward`; during training, also records ops into the autograd graph.

**FSDP2** — `torch.distributed.fsdp.fully_shard`; shards parameters, gradients, and optimizer states as DTensors across ranks, all-gathering full params just before use and freeing immediately after.

**GradScaler** — `torch.amp.GradScaler`; scales the loss up before backward (preventing float16 underflow), unscales before the optimizer step, skips the step and shrinks the scale on inf/NaN.

**gradient** — `dLoss/dTensor`, stored in `.grad` after `.backward()`; accumulates additively by default.

**gradient accumulation** — Running several forward/backward passes without `optimizer.step()` to simulate a larger effective batch size; divide loss by the accumulation count first.

**gradient clipping** — `clip_grad_norm_`; rescales all gradients so their global L2 norm doesn't exceed a threshold, preserving relative magnitudes.

**graph break** — Point where TorchDynamo can't trace further and falls back to eager Python, splitting the compiled graph and limiting fusion.

**hook** — Callable firing at a specific forward/backward moment (`register_forward_hook`, `tensor.register_hook`) for inspection or modification without touching model code.

**inference_mode** — `torch.inference_mode()`; disables gradient computation and autograd bookkeeping (view/version tracking) more aggressively than `no_grad()`. Output tensors cannot be used in later tracked computation.

**LayerNorm** — Normalizes across feature dimensions per-sample, independent of batch size; same behavior in train and eval.

**leaf tensor** — Root of the graph (user-created, not an op's output); gradients accumulate here.

**learning-rate scheduler** — Adjusts optimizer LR over training (`CosineAnnealingLR`, `OneCycleLR`, `StepLR`, `ReduceLROnPlateau`); stepped after `optimizer.step()` (except `OneCycleLR`, per-batch).

**logits** — Raw, unnormalized final-layer output; the required input form for `CrossEntropyLoss`/`BCEWithLogitsLoss`.

**loss function** — Scalar measure of prediction-vs-target discrepancy; must reduce to scalar before `.backward()`.

**map_location** — `torch.load` argument redirecting device placement on load (e.g., GPU checkpoint → CPU).

**max/average pooling** — Spatial-dimension reduction taking the max or mean per window (`MaxPool2d`, `AvgPool2d`; `Adaptive*` variants target an output size directly).

**MPS** — Apple Silicon GPU backend; some ops may fall back to CPU.

**mixed precision** — Training with both 16-bit and 32-bit arithmetic, via `autocast` (+ `GradScaler` for float16).

**module (nn.Module)** — Base class for network components; tracks parameters/buffers/submodules, supports `.to()`, `state_dict()`, `train()`/`eval()`, hooks.

**no_grad** — `torch.no_grad()`; disables gradient tracking for a block; resulting tensors remain usable in later tracked code.

**num_workers** — DataLoader subprocess count for parallel loading; 0 means synchronous. Windows requires the `__main__` guard when nonzero.

**optimizer / optimizer state** — Applies `.grad`-based update rules (`SGD`, `Adam`, `AdamW`); optimizer state (e.g. Adam's moment estimates) must be checkpointed for correct resumption.

**parameter (nn.Parameter)** — Trainable tensor (`requires_grad=True` by default) registered in `model.parameters()`.

**pin_memory** — Allocates DataLoader batches in page-locked host RAM for faster async DMA transfer; pairs with `non_blocking=True`.

**process group** — Set of processes participating in collective communication, initialized via `dist.init_process_group`.

**quantization / PTQ / QAT** — Reducing weight/activation precision (int8/int4/fp8) for smaller, faster inference; PTQ applies post-hoc, QAT simulates quantization during training for better accuracy retention. Centered on `torchao`.

**requires_grad** — Flag causing autograd to track and differentiate a tensor's operations.

**reshape vs view** — `reshape` copies if needed (never errors on valid target size); `view` requires contiguity and errors otherwise, guaranteeing zero-copy.

**safetensors** — Pickle-free tensor serialization format (Hugging Face); memory-mappable, safe for untrusted sources.

**seeding / determinism** — Fixing `torch`, `numpy`, `random` RNGs; full bitwise determinism additionally requires `torch.use_deterministic_algorithms(True)` and disabling cuDNN benchmarking, with real caveats across hardware/versions.

**shape / stride** — Shape: logical per-dimension sizes. Stride: memory-elements-to-skip per dimension step; together with dtype/device they fully describe a tensor's view into storage.

**state_dict** — `OrderedDict` of names→tensors for a module's (or optimizer's) parameters/buffers; the portable, class-independent save/load unit.

**SyncBatchNorm** — BatchNorm variant synchronizing statistics across all ranks in distributed training.

**tensor** — PyTorch's core n-dimensional array type, integrating with autograd and accelerator devices.

**TorchDynamo** — Bytecode-level tracing frontend for `torch.compile`; captures FX graphs and installs shape/type/value guards, recompiling when they fail.

**torch.compile** — JIT compilation API (Dynamo → AOTAutograd → TorchInductor) for hardware-optimized kernels with minimal code change; modes `default`/`reduce-overhead`/`max-autotune`.

**torch.export** — Produces a strict, fully-traced, portable `ExportedProgram` (`.pt2`) with zero Python fallback; foundation for AOTInductor, ExecuTorch, and PT2E quantization.

**TorchInductor** — `torch.compile`'s default codegen backend; lowers FX graphs to Triton (GPU) or C++ (CPU) with fusion and autotuning.

**TorchScript (legacy)** — `torch.jit.script`/`trace`; PyTorch's original static-compilation path, deprecated in favor of `torch.export`.

**TorchServe** — Managed model-serving framework; REST/gRPC endpoints, versioning, batching, packaged as `.mar` archives.

**torchrun** — Modern distributed launcher; sets `RANK`/`LOCAL_RANK`/`WORLD_SIZE`/`MASTER_ADDR`/`MASTER_PORT`, replacing `torch.distributed.launch`.

**train mode** — `model.train()` (default post-construction); Dropout active, BatchNorm uses batch statistics.

**view** — Zero-copy reshape sharing storage; requires contiguity, raises otherwise (use `reshape` when contiguity is uncertain).

**weights_only** — `torch.load` argument restricting deserialization to tensors/primitives, preventing arbitrary code execution via pickle; default `True` since PyTorch 2.6.

**zero_grad** — Resets `.grad` to `None` (with `set_to_none=True`, the modern default) before each new backward pass; omitting it accumulates gradients across steps.
