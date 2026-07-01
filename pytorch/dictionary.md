---
title: "PyTorch — Deep Learning Dictionary"
tags: [pytorch, deep-learning, reference, dictionary]
updated: 2026-06-13
---

# PyTorch — Deep Learning Dictionary

Exhaustive alphabetically sorted glossary of PyTorch and deep-learning terms of art. Factually grounded against PyTorch 2.x documentation (stable branch, June 2026). Where exact numbers change across releases, the entry says "check current docs."

---

## A

**activation function** — A non-linear function applied element-wise to a layer's output (e.g., ReLU, GELU, SiLU) that gives neural networks their expressive power. Without non-linearities, stacking layers collapses to a single linear transformation. Common choices: `torch.nn.ReLU`, `torch.nn.GELU`, `torch.nn.SiLU`.

**AdamW** — The preferred variant of Adam that decouples weight decay from the gradient update, applying L2 regularization directly to the weights rather than folding it into the adaptive gradient. Use `torch.optim.AdamW(model.parameters(), lr=1e-3, weight_decay=0.01)`. This is now the default optimizer for most transformer fine-tuning recipes.

**all-reduce** — A collective communication operation used in distributed training where every participating process contributes a tensor and all processes receive the element-wise sum (or mean) of all contributions. DDP uses all-reduce to average gradients across ranks after the backward pass, typically via NCCL on CUDA hardware.

**AOTInductor** — A deployment path for `torch.export`-ed models that uses TorchInductor to compile ahead-of-time into a self-contained shared library (`.so` on Linux) with no Python runtime dependency. The compiled artifact is callable from C++ via a stable ABI, making it suitable for latency-critical server inference. Distinct from ExecuTorch, which targets edge/mobile runtimes.

**autocast** — A context manager (`torch.autocast(device_type, dtype)`) that automatically casts eligible operations to a lower-precision dtype (typically `float16` or `bfloat16`) while keeping precision-sensitive ops in `float32`. It does not change stored parameter dtypes; it only affects how activations flow through ops in the forward pass. Use with `GradScaler` when training in `float16` on CUDA.

**autograd** — PyTorch's automatic differentiation engine. When tensors with `requires_grad=True` participate in operations, autograd records those operations in a dynamic computation graph. Calling `.backward()` traverses the graph in reverse to compute gradients via the chain rule.

**average pooling** — A pooling operation that reduces spatial dimensions by computing the mean of values in each window. `torch.nn.AvgPool2d` and `torch.nn.AdaptiveAvgPool2d` are common variants; the adaptive version lets you specify the desired output size rather than the kernel stride.

---

## B

**backpropagation** — The algorithm for computing gradients of the loss with respect to all parameters, implemented by PyTorch's autograd. It applies the chain rule layer by layer from the output back to the inputs, populating each parameter's `.grad` attribute.

**backward** — The method `.backward()` called on a scalar loss tensor to trigger backpropagation. It traverses the computation graph in reverse and accumulates gradients into `.grad` on all leaf tensors that have `requires_grad=True`. Non-scalar tensors require a `gradient` argument.

**batch** — A subset of the training dataset processed together in a single forward and backward pass. Batching amortizes the overhead of GPU kernel launches and produces a gradient estimate that is less noisy than a single sample but cheaper than the full dataset.

**BatchNorm (Batch Normalization)** — A layer (`torch.nn.BatchNorm1d`, `BatchNorm2d`, etc.) that normalizes activations across the batch dimension, then applies a learned scale (γ) and shift (β). It uses running statistics during `eval` mode and minibatch statistics during `train` mode — this behavioral split is a common source of bugs. `SyncBatchNorm` is the distributed variant that gathers statistics across all ranks.

**BCEWithLogitsLoss** — `torch.nn.BCEWithLogitsLoss` combines a sigmoid activation with binary cross-entropy in a numerically stable single operation. Preferred over manually applying `sigmoid` then `BCELoss` because it avoids floating-point overflow in the exponent. Used for binary classification or multi-label problems.

**bfloat16 (bf16)** — A 16-bit floating-point format with the same 8-bit exponent as float32 but only 7 mantissa bits (versus float16's 10). The wide exponent range means gradients rarely underflow, so `bfloat16` training generally does not need `GradScaler`. It is the native dtype for Google TPUs and is natively supported on NVIDIA Ampere (A100) and later GPUs.

**broadcasting** — The automatic expansion of tensors with compatible but different shapes to match each other for element-wise operations. Two dimensions are compatible if they are equal or one of them is 1. Example: adding a `(3, 1)` tensor to a `(3, 4)` tensor broadcasts the first along the second dimension without copying data.

**buffer** — A tensor registered with an `nn.Module` via `register_buffer(name, tensor)` that is saved in `state_dict` and moved with `.to(device)` but is not treated as a trainable parameter (no `.grad`). Typical uses: running mean/variance in BatchNorm, positional embeddings, class-frequency arrays.

---

## C

**checkpoint (training)** — A serialized snapshot of model and optimizer state saved during training so that training can resume from that point after interruption. Typically created by saving `{'model': model.state_dict(), 'optimizer': optimizer.state_dict(), 'epoch': n}` via `torch.save`. Gradient checkpointing (activation checkpointing) is a separate memory-saving technique — see *gradient checkpointing*.

**checkpoint (activation / gradient)** — A memory-saving technique (`torch.utils.checkpoint.checkpoint`) that does not store intermediate activations during the forward pass, recomputing them during the backward pass instead. This trades compute for memory, useful for fitting larger models or batch sizes in GPU memory.

**collate_fn** — A callable passed to `DataLoader` that defines how to combine a list of individual samples (returned by `Dataset.__getitem__`) into a single batched tensor. The default collate stacks tensors and pads nothing; custom collate functions handle variable-length sequences, nested structures, or non-tensor data.

**computation graph** — The directed acyclic graph (DAG) autograd builds as you execute operations on tensors with `requires_grad=True`. Each node is an operation (e.g., `MmBackward`); each edge represents a tensor dependency. PyTorch builds this graph dynamically at runtime (define-by-run), which means the graph can change each iteration.

**contiguity** — Whether a tensor's elements are laid out sequentially in memory according to its logical shape and strides. A tensor is contiguous if traversing it in row-major order visits consecutive memory addresses. Many CUDA kernels require contiguous input; call `.contiguous()` to get a new tensor that is (copying only if needed).

**CrossEntropyLoss** — `torch.nn.CrossEntropyLoss` combines `LogSoftmax` and `NLLLoss` in a numerically stable single pass. It expects raw logits (not softmax'd outputs) and integer class indices as targets. The `weight`, `ignore_index`, and `label_smoothing` arguments cover most classification variants.

**CUDA** — NVIDIA's parallel computing platform and API for running code on NVIDIA GPUs. In PyTorch, tensors are moved to CUDA with `.to('cuda')` or `.cuda()`. The current device is queried with `torch.cuda.current_device()`. PyTorch requires a matching CUDA toolkit version; check compatibility at pytorch.org.

**CUDA OOM (Out-of-Memory)** — A `torch.cuda.OutOfMemoryError` raised when an allocation on the GPU fails because available VRAM is exhausted. Common causes: batch size too large, activations not freed, accumulated gradients, memory fragmentation. Mitigations: reduce batch size, use `torch.utils.checkpoint`, enable mixed precision, call `torch.cuda.empty_cache()` between phases (though this does not free memory held by live tensors).

---

## D

**DataLoader** — `torch.utils.data.DataLoader` wraps a `Dataset` and handles batching, shuffling, multi-process data loading, and pin-memory transfer to GPU. Key arguments: `batch_size`, `shuffle`, `num_workers`, `collate_fn`, `pin_memory`, `sampler`, `drop_last`.

**Dataset** — The abstract base class `torch.utils.data.Dataset` that subclasses must implement: `__len__` (number of samples) and `__getitem__` (retrieve one sample by index). `IterableDataset` is the streaming variant for datasets too large to index.

**detach** — `.detach()` returns a new tensor that shares the same storage as the original but is detached from the computation graph — it has no gradient function. Use it when you want to use a tensor's values as input to another computation without backpropagating through its history. Example: stopping gradients from flowing into a target network in RL.

**detect_anomaly** — `torch.autograd.detect_anomaly()` context manager that makes autograd check for `nan` or `inf` in gradients and, when found, prints a stack trace pointing to the forward operation that produced them. Expensive (disables optimizations); use only for debugging.

**device** — The hardware location of a tensor: `'cpu'`, `'cuda'`, `'cuda:1'`, `'mps'`, etc. Tensors on different devices cannot be combined directly. Move tensors with `.to(device)` or `.cuda()` / `.cpu()`. `nn.Module` carries its parameters to a device when you call `model.to(device)`.

**DistributedDataParallel (DDP)** — `torch.nn.parallel.DistributedDataParallel` wraps a model so that each process holds a full copy of the parameters and processes a different shard of the minibatch. Gradients are all-reduced across all ranks after the backward pass, keeping replicas in sync. DDP is the standard data-parallel strategy for multi-GPU training that fits the model on a single GPU.

**DistributedSampler** — `torch.utils.data.distributed.DistributedSampler` partitions the dataset so each rank receives a non-overlapping subset per epoch. Must call `sampler.set_epoch(epoch)` before each epoch so shuffling differs between epochs across ranks.

**Dropout** — `torch.nn.Dropout(p)` randomly zeros each element with probability `p` during training, scaling surviving activations by `1/(1-p)` to preserve expected magnitude. During `eval` mode it becomes a no-op. Applied after activations in most architectures as a regularizer. `Dropout2d` zeroes entire channels.

**dtype** — The element data type of a tensor: `torch.float32`, `torch.float16`, `torch.bfloat16`, `torch.int64`, `torch.bool`, etc. Check with `tensor.dtype`; cast with `tensor.to(torch.float16)` or `tensor.half()`. Mixed-precision training exploits multiple dtypes within one training step.

**DTensor** — `torch.distributed.tensor.DTensor` is a first-class PyTorch tensor type that carries placement metadata describing how the tensor is distributed (sharded or replicated) across a `DeviceMesh`. FSDP2 internally represents sharded parameters as `DTensor`s, enabling composable parallelism strategies and sharded checkpointing without extra communication.

---

## E

**embedding** — A learned lookup table (`torch.nn.Embedding(num_embeddings, embedding_dim)`) that maps integer indices (e.g., token IDs) to dense float vectors. The weight matrix has shape `(num_embeddings, embedding_dim)` and is trained by backpropagation. `EmbeddingBag` aggregates embeddings for variable-length sequences efficiently.

**epoch** — One full pass through the training dataset. Multiple epochs are required for convergence; the number is a hyperparameter. Each epoch typically shuffles the data differently (via `DistributedSampler.set_epoch` in distributed training).

**eval mode** — The behavioral state of a module set by `model.eval()`. Layers like `Dropout` and `BatchNorm` behave differently in eval mode (Dropout is disabled; BatchNorm uses running statistics). Contrast with `train` mode. Does not affect gradient computation — wrap eval inference in `torch.no_grad()` or `torch.inference_mode()` separately.

**ExecuTorch** — PyTorch's on-device inference runtime targeting edge and mobile hardware (iOS, Android, microcontrollers). Takes a model exported via `torch.export`, applies hardware-specific passes, and produces a `.pte` artifact runnable without libtorch or Python. Distinct from TorchServe (server) and AOTInductor (server shared-lib).

---

## F

**float8 (fp8)** — 8-bit floating-point format used for training and inference on NVIDIA Hopper (H100) and later hardware. PyTorch supports fp8 training (via `torchao`) as an extension to mixed-precision, enabling higher throughput than bf16 at some cost to numeric stability. Requires careful scaling; not yet part of the base `torch.amp` API as of mid-2026 — use `torchao`.

**forward pass** — The execution of a model's computation from inputs to outputs, following the data flow defined in `nn.Module.forward`. During training this also records operations into the autograd graph. The output is typically a loss value that drives the backward pass.

**FSDP2 (Fully Sharded Data Parallel 2)** — The second-generation fully sharded data parallel API (`torch.distributed.fsdp.fully_shard`). Unlike the original FSDP, FSDP2 represents sharded parameters as `DTensor`s, provides cleaner composability with other parallelism strategies (tensor parallel, pipeline parallel), and has an improved state-dict API. Call `fully_shard(module)` to apply it; all public APIs are exposed through `FSDPModule`.

---

## G

**GradScaler** — `torch.amp.GradScaler` multiplies the loss by a dynamic scale factor before the backward pass when training in `float16`, preventing gradients from underflowing to zero. After the backward pass, it checks for `inf`/`nan` in gradients; if found it skips the optimizer step and reduces the scale. Typical usage: `scaler.scale(loss).backward(); scaler.step(optimizer); scaler.update()`. Not needed for `bfloat16` training.

**gradient** — The partial derivative of the loss scalar with respect to a tensor, computed by autograd during the backward pass. Stored in `tensor.grad` after `.backward()`. Gradients accumulate additively by default — call `optimizer.zero_grad()` before each step to clear them.

**gradient accumulation** — A technique for simulating larger batch sizes when GPU memory is limited. Run several forward/backward passes without calling `optimizer.step()`, allowing `.grad` tensors to accumulate, then step once. With DDP, use `model.no_sync()` context to suppress gradient all-reduces on accumulation steps.

**gradient clipping** — Capping gradient magnitude to prevent exploding gradients. `torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm)` rescales all parameter gradients so their global L2 norm does not exceed `max_norm`. Call after `.backward()` and before `optimizer.step()`. Transformers typically use `max_norm=1.0`.

**gradient checkpointing** — See *checkpoint (activation / gradient)*.

**graph break** — A point in a `torch.compile`-d function where TorchDynamo cannot continue tracing and falls back to eager execution. Graph breaks reduce compilation benefit and increase overhead. Common causes: data-dependent control flow, unsupported Python constructs, calls into non-traceable code. `torch._dynamo.explain(fn)` reports where breaks occur.

---

## H

**hook** — A callable registered on a module or tensor that fires at specific moments during the forward or backward pass. `module.register_forward_hook(fn)` fires after forward; `tensor.register_hook(fn)` fires when a gradient is computed for that tensor. Useful for inspection, gradient modification, or feature extraction without modifying model code.

---

## I

**inference_mode** — `torch.inference_mode()` context manager (available since PyTorch 1.9) that disables gradient computation and also prevents autograd from tracking any tensor metadata (view tracking, version counter). It is faster than `no_grad` for pure inference because it removes more overhead. Tensors created inside `inference_mode` cannot be used in a computation graph.

---

## L

**LayerNorm** — `torch.nn.LayerNorm(normalized_shape)` normalizes across the feature dimensions of each individual sample, so it is independent of batch size. Unlike `BatchNorm`, its statistics are computed per sample at both train and eval time, making it well-suited for sequence models and small-batch regimes.

**leaf tensor** — A tensor at the root of the computation graph — either created directly (not the result of an operation on other `requires_grad` tensors) or explicitly detached. Gradients accumulate into `.grad` on leaf tensors only. `tensor.is_leaf` is `True` for these.

**learning-rate scheduler** — An object from `torch.optim.lr_scheduler` that adjusts the optimizer's learning rate during training. Common schedulers: `CosineAnnealingLR`, `OneCycleLR`, `LinearLR`, `ReduceLROnPlateau`. Call `scheduler.step()` after each optimizer step (or epoch, depending on the scheduler). LR schedulers also have `state_dict()` and should be checkpointed.

**logits** — The raw, unnormalized scores output by the final linear layer of a model before any activation function. Passing logits directly to loss functions (e.g., `CrossEntropyLoss`, `BCEWithLogitsLoss`) is numerically preferred because the loss function applies softmax or sigmoid internally with log-sum-exp tricks for stability.

**loss function** — A scalar-valued function that measures the discrepancy between model predictions and targets, providing the signal that drives gradient descent. PyTorch provides many in `torch.nn`: `CrossEntropyLoss`, `MSELoss`, `BCEWithLogitsLoss`, etc. The output must be scalar (or reduced to scalar) before calling `.backward()`.

---

## M

**map_location** — An argument to `torch.load(path, map_location=...)` that remaps storage locations when loading a checkpoint onto a different device than it was saved from. Example: `map_location='cpu'` loads a GPU checkpoint to CPU; `map_location=lambda s, l: s.cuda(rank)` remaps in distributed settings.

**max pooling** — A pooling operation (`torch.nn.MaxPool2d`) that reduces spatial dimensions by taking the maximum value in each window. Preserves the most prominent feature in each region. `AdaptiveMaxPool2d` lets you specify the desired output size.

**MPS (Metal Performance Shaders)** — Apple's GPU framework used by PyTorch to accelerate computation on Apple Silicon (M-series) Macs. Use `device = torch.device('mps')` to place tensors and models on the Apple GPU. MPS support is ongoing; some operations may fall back to CPU.

**mixed precision** — Training that uses both 16-bit (float16 or bfloat16) and 32-bit (float32) arithmetic. The forward pass and most of the backward pass run in 16-bit for throughput; gradient updates and master weights are kept in 32-bit for numerical stability. Implemented via `torch.autocast` + `GradScaler` (for fp16) or `torch.autocast` alone (for bf16).

**module** — See *nn.Module*.

---

## N

**nn.Module** — The base class for all neural network components in PyTorch (`torch.nn.Module`). Subclasses define layers as attributes in `__init__` and implement `forward(self, x)`. Modules track parameters, buffers, and submodules; they support `.to(device)`, `.state_dict()`, `.load_state_dict()`, `train()`, `eval()`, and hook registration. Every `nn.*` layer is a subclass.

**no_grad** — `torch.no_grad()` context manager that disables gradient computation within its scope. Tensors created inside do not require gradients and no autograd graph is built, reducing memory usage and compute. Prefer `inference_mode` for pure inference; `no_grad` is appropriate when you need to use results in a graph later.

**num_workers** — The number of subprocesses `DataLoader` spawns for parallel data loading. `num_workers=0` loads data synchronously in the main process. Non-zero values overlap data loading with GPU compute. On Windows, `num_workers > 0` requires the `if __name__ == '__main__':` guard. Too many workers can saturate CPU or cause memory pressure.

---

## O

**optimizer** — An object that updates model parameters based on their accumulated `.grad` values. All PyTorch optimizers inherit from `torch.optim.Optimizer`. Call `optimizer.zero_grad()` before each backward pass, `.backward()` on the loss, then `optimizer.step()`. Common: `SGD`, `Adam`, `AdamW`, `RMSprop`.

**optimizer state** — Internal tensors maintained by the optimizer (e.g., Adam's first and second moment estimates per parameter). Included in `optimizer.state_dict()` and must be saved/restored alongside model state for correct training resumption.

---

## P

**parameter** — A tensor registered with an `nn.Module` as a trainable weight (`torch.nn.Parameter`), meaning it has `requires_grad=True` and is included in `model.parameters()` and `model.state_dict()`. Assigned as an attribute of a Module (e.g., `self.weight = nn.Parameter(torch.randn(10, 10))`).

**pin_memory** — When `pin_memory=True` in `DataLoader`, CPU tensors are allocated in pinned (page-locked) memory, enabling faster asynchronous transfer to CUDA via DMA. Only beneficial when the data-loading bottleneck is the CPU-to-GPU copy. Do not use on systems without CUDA.

**process group** — A set of processes that participate in a collective communication operation together. Initialized with `torch.distributed.init_process_group(backend, ...)` where `backend` is typically `'nccl'` (CUDA GPUs) or `'gloo'` (CPUs). The default group contains all ranks; subgroups can be created for model/pipeline parallelism.

---

## Q

**quantization** — The process of reducing model weight and/or activation precision from float32/bfloat16 to lower-bit integer or float formats (int8, int4, fp8, etc.) to reduce model size, memory bandwidth, and latency. PyTorch's quantization ecosystem is centered on `torchao` (formerly `torch.ao`), which supports post-training quantization (PTQ) and quantization-aware training (QAT) via the PT2E (PyTorch 2 Export) flow. Common targets: int8 activations + int4 weights (`8da4w`) for LLM inference.

**quantization-aware training (QAT)** — Training that simulates quantization error (via fake-quantization ops) during the forward pass, allowing the model to adapt its weights to minimize accuracy loss from quantization. In PyTorch, QAT uses `torchao`'s PT2E flow: export with `torch.export`, insert fake-quant nodes, train, then finalize. Can recover a significant portion of accuracy lost by PTQ.

**post-training quantization (PTQ)** — Quantization applied to a trained model without retraining — the weights are directly quantized and an optional calibration dataset is used to determine activation scales. Simpler than QAT but may degrade accuracy more for small models. `torchao` supports weight-only PTQ and dynamic/static activation PTQ.

---

## R

**requires_grad** — A boolean tensor attribute (`tensor.requires_grad`) that, when `True`, causes autograd to track operations on the tensor and compute its gradient during the backward pass. Set via `tensor.requires_grad_(True)` or the `requires_grad=True` keyword at creation. Only floating-point tensors can have `requires_grad=True`.

**reshape** — `tensor.reshape(new_shape)` returns a view if possible, otherwise a copy — it never raises an error for a contiguous-compatible reshape. Contrast with `view`, which raises if the tensor is not contiguous. Prefer `reshape` when you are not sure about contiguity; use `view` when you need the guarantee that no copy is made.

---

## S

**safetensors** — A file format developed by Hugging Face that serializes only raw tensor data (no Python pickle, no executable code), making checkpoints safe to load from untrusted sources. PyTorch's `torch.distributed.checkpoint` has native HuggingFace-format readers/writers. Note: `torch.load` does not natively read `.safetensors` files; use the `safetensors` library directly or the HF `from_pretrained` API.

**seeding / determinism** — Making training reproducible by fixing all random number generators: `torch.manual_seed(seed)`, `torch.cuda.manual_seed_all(seed)`, `numpy.random.seed(seed)`, `random.seed(seed)`. Additionally set `torch.backends.cudnn.deterministic = True` and `torch.backends.cudnn.benchmark = False`. Perfect determinism across GPU counts/hardware generations is not always achievable; check current docs for `torch.use_deterministic_algorithms(True)`.

**shape** — A `torch.Size` object describing the size of each dimension of a tensor. Access via `tensor.shape` or `tensor.size()`. A scalar has shape `torch.Size([])`, a 1-D tensor of 5 elements has shape `torch.Size([5])`.

**state_dict** — An `OrderedDict` mapping parameter/buffer names to their tensor values, returned by `model.state_dict()`. Used to save and restore model weights. `model.load_state_dict(sd)` copies values from the dict into the model; pass `strict=False` to allow missing or extra keys.

**stride** — A tuple describing, for each dimension, how many elements in memory must be skipped to step one position along that dimension. A contiguous `(3, 4)` float32 tensor has strides `(4, 1)`. `view` and `transpose` create tensors with non-standard strides sharing the same storage; `.contiguous()` creates a new tensor with standard strides.

**SyncBatchNorm** — `torch.nn.SyncBatchNorm` is a variant of BatchNorm that synchronizes batch statistics across all ranks in a distributed process group. Convert a model's BatchNorm layers for DDP training with `torch.nn.SyncBatchNorm.convert_sync_batchnorm(model)`.

---

## T

**tensor** — The fundamental data structure in PyTorch — a multidimensional array of a single numeric type stored on a specific device. Tensors generalize scalars (0-D), vectors (1-D), matrices (2-D), and higher-dimensional arrays. Unlike numpy arrays, tensors integrate with autograd and can live on GPU or other accelerators.

**TorchDynamo** — The Python-level tracing frontend for `torch.compile`. It hooks into CPython's frame evaluation API to intercept Python bytecode execution, extract sequences of PyTorch operations into an FX graph, and pass that graph to a compiler backend (typically TorchInductor). Dynamo handles control flow by "guarding" — recompiling when guards (shape, type, value conditions) are violated.

**torch.compile** — The primary API for model compilation in PyTorch 2.x: `torch.compile(model, mode=..., backend=...)`. It uses TorchDynamo to trace, then TorchInductor to generate optimized GPU kernels (Triton on CUDA, C++ on CPU). Modes: `"default"` (balanced), `"reduce-overhead"` (CUDA graphs, good for small models), `"max-autotune"` (exhaustive kernel search). Returns a compiled version of the module with identical API.

**torch.export** — `torch.export.export(model, args)` produces a fully traced, device-independent `ExportedProgram` — a serializable graph with no Python dynamism, explicit input/output signatures, and guaranteed shape constraints. It is the foundation for all ahead-of-time deployment paths: AOTInductor, ExecuTorch, and PT2E quantization.

**TorchInductor** — The default compiler backend for `torch.compile`. Takes an FX graph from TorchDynamo and generates efficient Triton kernels for CUDA or C++/OpenMP code for CPU. It applies optimizations like operator fusion, loop tiling, and memory layout transformations.

**TorchScript (legacy)** — An older static compilation path (`torch.jit.script`, `torch.jit.trace`) that compiles a subset of Python into a self-contained graph. Now largely superseded by `torch.compile` and `torch.export` for most use cases. Still relevant for some production mobile/server deployments, but new code should prefer the PyTorch 2 export stack.

**TorchServe** — A serving framework for deploying PyTorch models as REST/gRPC endpoints at scale. Handles model versioning, batching, multi-model serving, A/B testing, and metrics. Models are packaged as `.mar` (Model Archive) files. Distinct from AOTInductor and ExecuTorch in that it wraps Python-runtime inference; it can serve compiled models too.

**torchrun** — The recommended launcher for multi-process distributed training (`torchrun --nproc_per_node=N train.py`). It sets environment variables (`RANK`, `LOCAL_RANK`, `WORLD_SIZE`, `MASTER_ADDR`, `MASTER_PORT`) consumed by `torch.distributed.init_process_group`. Replaces the older `torch.distributed.launch` utility.

**train mode** — The behavioral state of a module set by `model.train()` (the default after construction). Layers like `Dropout` zero activations randomly; `BatchNorm` uses minibatch statistics. Call `model.train()` at the start of the training loop if you have called `model.eval()` for validation.

---

## V

**view** — `tensor.view(new_shape)` returns a new tensor with a different shape but sharing the same memory as the original — zero-copy. It raises a `RuntimeError` if the tensor is not contiguous. Use `reshape` if you are unsure about contiguity; use `view` to make it explicit that no copy should occur.

---

## W

**weights_only** — An argument to `torch.load(path, weights_only=True)` that restricts deserialization to tensors and primitive types, preventing arbitrary code execution via Python pickle. Default was changed to `True` in PyTorch 2.6 for security. Always prefer `weights_only=True` (or use `safetensors`) when loading untrusted checkpoints.

---

## Z

**zero_grad** — `optimizer.zero_grad()` (or `optimizer.zero_grad(set_to_none=True)`) resets parameter gradients before the next backward pass. `set_to_none=True` (now the default) sets `.grad` to `None` rather than filling it with zeros, which is slightly more memory-efficient and can be faster. Forgetting `zero_grad` causes gradient accumulation across steps.

---

*Sources consulted: PyTorch stable documentation (pytorch.org/docs/stable), PyTorch tutorials (pytorch.org/tutorials), TorchAO GitHub and ICML 2025 paper, FSDP2 TorchTitan docs, ezyang's blog on torch.compile (August 2025), PyTorch developer mailing list on deployment paths, HuggingFace safetensors documentation.*
