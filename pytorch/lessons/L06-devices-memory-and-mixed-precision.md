# L06 — Devices, Memory, and Mixed Precision
> **Stop treating the GPU as a black box**: manage device placement explicitly, understand what causes OOM, and apply mixed precision correctly with the modern `torch.amp` API.

**Tier:** Intermediate  ·  **Lesson handle:** Take the rung-5 training run and make it device-agnostic and memory-efficient: add `torch.amp` autocast + GradScaler (verify loss/accuracy holds), add gradient accumulation, and deliberately trigger then diagnose a CUDA OOM, reporting peak memory before and after.

---

## Intuition

Think of your GPU as a very fast, very small desk. Your CPU RAM is the filing cabinet across the room — enormous, but slow to reach. Training happens on the desk. Before you can work on a tensor, you have to carry it from the cabinet to the desk. Once the desk is full, everything grinds to a halt — that is a CUDA Out of Memory error.

Mixed precision is like switching from filing in full binders to filing in thin folders. The same number of pages fits, but each document takes less space. You still need some full binders (critical numerical operations stay in 32-bit), but most of the desk is now occupied by thinner folders. You move faster, you fit more on the desk, and — on GPUs with Tensor Cores — the math itself runs faster because the hardware has dedicated circuitry for the thin-folder format.

Gradient accumulation is a scheduling trick. Instead of clearing the desk and presenting results to the boss (the optimizer) after every batch, you stack several batches' worth of work in a corner, then present the whole pile at once. The boss sees a larger effective batch without the desk ever having to hold it all simultaneously.

---

## What's actually happening

### Device objects and tensors

Every PyTorch tensor lives on exactly one device. The device is part of the tensor's metadata — alongside dtype, shape, and stride — and operations require both operands to be on the same device. The canonical representation is a string like `"cuda"`, `"cuda:1"`, `"cpu"`, or `"mps"` (Apple Silicon), but PyTorch also accepts `torch.device` objects.

```python
device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
```

`.to(device)` moves a tensor or an entire `nn.Module` to the target device. For modules it is in-place; for tensors it returns a new tensor (the original is unchanged). Parameters and buffers registered with a module all move together when you call `model.to(device)`.

### The CUDA memory model

CUDA does not allocate and free GPU memory for every tensor individually — that would require slow round-trips to the driver. Instead, PyTorch maintains a **caching allocator**: it requests large blocks of memory from CUDA up front and carves them up internally. The two key numbers are:

- **Allocated memory**: bytes currently occupied by live tensors.
- **Reserved memory**: bytes PyTorch has claimed from CUDA (includes free chunks inside its cache).

`torch.cuda.memory_allocated()` and `torch.cuda.memory_reserved()` expose these live. `torch.cuda.max_memory_allocated()` gives the peak since last reset. You can also call `torch.cuda.memory_summary()` for a human-readable breakdown.

OOM happens when the allocator cannot satisfy a new request and has no cache to reclaim. The error message always tells you how much it tried to allocate, how much is already allocated, and how much is reserved. The gap between reserved and allocated often points to fragmentation — memory is technically free inside PyTorch's cache but not contiguous enough for the new request. Setting the environment variable `PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True` lets the allocator grow segments incrementally and is frequently the first thing to try before touching batch size.

### The computation graph and memory pressure

The training loop from L05 builds a computation graph on every forward pass. That graph is needed for backprop, so all intermediate activations are kept alive until `.backward()` completes. This means memory peaks during the backward pass, not during the forward pass. After `optimizer.step()` and `optimizer.zero_grad()`, the graph is released and allocated memory drops sharply. If you forget `zero_grad`, gradients accumulate in `.grad` buffers and memory climbs monotonically across steps.

Another common source of leakage: storing `loss` or `outputs` in a Python list across steps without calling `.item()` or `.detach()`. Every tensor carries a reference to its computation graph; storing the tensor stores the graph.

### `non_blocking` transfers

When a DataLoader uses `pin_memory=True`, the host tensors are allocated in page-locked (pinned) RAM that the GPU's DMA engine can read directly without OS involvement. Calling `.to(device, non_blocking=True)` then starts the DMA transfer asynchronously — the CPU continues to the next line immediately while the GPU copies data in the background. Computation that depends on the data will correctly wait (the CUDA stream serializes it). The result: data loading and GPU computation can overlap in time.

Use `pin_memory=True` in the DataLoader and `non_blocking=True` in the transfer call together. Using `non_blocking=True` without pinned memory falls back to a synchronous copy.

### Mixed precision: the mechanism

Modern GPUs (NVIDIA Volta and later, AMD CDNA, Apple M-series) have Tensor Cores — dedicated matrix-multiply units that run at roughly double throughput when inputs are 16-bit floats. The trade-off is precision: 16-bit types have a narrower range and less mantissa resolution than 32-bit.

PyTorch's `torch.amp` module automates this with two cooperating tools:

**`torch.amp.autocast(device_type, dtype)`** — a context manager (and decorator) that intercepts eligible operations (matmuls, convolutions, linear layers) and casts their inputs to the target dtype automatically, leaving sensitive operations (loss computation, reductions, softmax) in float32. You do not need to cast anything manually.

**`torch.amp.GradScaler(device)`** — addresses the core problem with float16 specifically: gradients that would be representable in float32 may underflow to zero in float16. GradScaler multiplies the loss by a large scale factor before `.backward()`, making gradients large enough to survive float16 arithmetic, then divides them back before the optimizer step. It monitors for `inf`/`NaN` gradients and skips the optimizer step (discarding the batch) when detected, reducing the scale factor. When batches are clean, it gradually increases the factor back up.

**bfloat16 vs float16**: bfloat16 has the same exponent width as float32 (so the same dynamic range) but only 7 mantissa bits versus float32's 23. This means gradients rarely underflow, and **GradScaler is not needed or recommended with bfloat16**. float16 has more mantissa bits (10) but a much narrower exponent range, making underflow a genuine problem and GradScaler essential. Which one to use: bfloat16 is generally preferred on Ampere and later NVIDIA GPUs and on TPUs; float16 may still be preferred on older hardware or when Tensor Core throughput for bf16 is lower — check the spec sheet for your hardware.

The modern, unified API (as of recent PyTorch releases — the older `torch.cuda.amp.autocast` and `torch.cuda.amp.GradScaler` are deprecated):

```python
# Preferred: device-type-agnostic
with torch.amp.autocast(device_type="cuda", dtype=torch.float16):
    ...

scaler = torch.amp.GradScaler("cuda")
```

### Gradient accumulation

Gradient accumulation simulates a large batch size when memory prevents you from fitting it directly. You run `N` forward/backward passes without calling `optimizer.step()`, letting gradients accumulate in `.grad` tensors. After `N` steps you call `step()` and `zero_grad()`. The effective batch size seen by the optimizer is `N × micro_batch_size`.

The critical detail with loss scaling: divide the loss by `accumulation_steps` before scaling and calling `.backward()`. Without this, the gradient magnitude grows proportionally to `N`, which throws off the optimizer's calibration (weight decay, momentum history, and adaptive second moments were all tuned for a certain gradient scale).

With GradScaler, call `scaler.step(optimizer)` and `scaler.update()` only at the accumulation boundary — not at every micro-step. If you call `update()` mid-accumulation, you change the scale factor mid-batch, making your accumulated gradients inconsistent.

---

## The workflow (copy this)

### 1. Resolve device once at startup

```python
device = torch.device("cuda" if torch.cuda.is_available() else
                      "mps"  if torch.backends.mps.is_available() else
                      "cpu")
print(f"Using device: {device}")
```

### 2. Move model and data to device

```python
model = MyModel().to(device)

# In the training loop:
inputs, labels = inputs.to(device, non_blocking=True), \
                 labels.to(device, non_blocking=True)
```

### 3. Decide your dtype and configure AMP

```python
# float16 requires GradScaler; bfloat16 does not
use_amp = device.type == "cuda"   # AMP via Tensor Cores; not useful on CPU
amp_dtype = torch.bfloat16        # prefer bf16 on Ampere+; use float16 on older GPUs

scaler = torch.amp.GradScaler("cuda", enabled=(use_amp and amp_dtype == torch.float16))
```

### 4. Write the device-agnostic training step with gradient accumulation

```python
ACCUM_STEPS = 4   # effective batch = ACCUM_STEPS × loader batch_size

optimizer.zero_grad()

for step, (inputs, labels) in enumerate(train_loader):
    inputs = inputs.to(device, non_blocking=True)
    labels = labels.to(device, non_blocking=True)

    with torch.amp.autocast(device_type=device.type,
                            dtype=amp_dtype,
                            enabled=use_amp):
        outputs = model(inputs)
        loss = criterion(outputs, labels)

    loss = loss / ACCUM_STEPS          # normalize before accumulating

    scaler.scale(loss).backward()      # accumulates scaled grads

    if (step + 1) % ACCUM_STEPS == 0:
        scaler.step(optimizer)         # unscales grads internally, then steps
        scaler.update()                # adjusts scale factor
        optimizer.zero_grad()
```

### 5. Instrument memory

```python
if device.type == "cuda":
    torch.cuda.reset_peak_memory_stats()

# ... run training epoch ...

if device.type == "cuda":
    allocated_mb = torch.cuda.max_memory_allocated() / 1024**2
    reserved_mb  = torch.cuda.max_memory_reserved()  / 1024**2
    print(f"Peak allocated: {allocated_mb:.1f} MB  |  Peak reserved: {reserved_mb:.1f} MB")
```

### 6. Deliberately trigger and diagnose OOM

To trigger OOM intentionally for learning purposes, temporarily set an absurdly large batch size or allocate a giant tensor before your training loop:

```python
# Trigger OOM deliberately:
try:
    bomb = torch.zeros(100_000, 100_000, device=device)   # ~40 GB of floats
except torch.cuda.OutOfMemoryError as e:
    print("OOM caught:", e)
    torch.cuda.empty_cache()    # release unreferenced cached blocks back to CUDA
```

Read the error message carefully — it always tells you three numbers: (1) what you tried to allocate, (2) what is already allocated, and (3) total GPU memory. The gap between (3) and (2) is what the caching allocator is holding in reserve.

---

## Produce the artifact

Below is a self-contained training script that builds directly on L05. Fill in the `# TODO` sections.

```python
"""
L06 artifact: device-agnostic training with AMP and gradient accumulation.
Trains a small CNN on FashionMNIST and reports peak GPU memory before/after AMP.
"""

import torch
import torch.nn as nn
import torch.optim as optim
from torch.utils.data import DataLoader
from torchvision import datasets, transforms

# ── 0. Config ────────────────────────────────────────────────────────────────
EPOCHS        = 3
BATCH_SIZE    = 64          # micro-batch (per accumulation step)
ACCUM_STEPS   = 4           # effective batch = 256
LR            = 1e-3
USE_AMP       = True        # toggle this to compare
AMP_DTYPE     = torch.bfloat16   # change to torch.float16 on older GPUs

# ── 1. Device ─────────────────────────────────────────────────────────────────
device = torch.device(
    "cuda" if torch.cuda.is_available() else
    "mps"  if torch.backends.mps.is_available() else
    "cpu"
)
print(f"Device: {device}")

# Disable AMP on devices that don't benefit
use_amp   = USE_AMP and device.type in ("cuda", "mps")
need_scaler = use_amp and AMP_DTYPE == torch.float16

# ── 2. Data ───────────────────────────────────────────────────────────────────
transform = transforms.Compose([
    transforms.ToTensor(),
    transforms.Normalize((0.5,), (0.5,)),
])

train_ds = datasets.FashionMNIST("data", train=True,  download=True, transform=transform)
val_ds   = datasets.FashionMNIST("data", train=False, download=True, transform=transform)

# pin_memory only meaningful when moving to CUDA
train_loader = DataLoader(train_ds, batch_size=BATCH_SIZE, shuffle=True,
                          num_workers=2, pin_memory=(device.type == "cuda"))
val_loader   = DataLoader(val_ds,   batch_size=256,        shuffle=False,
                          num_workers=2, pin_memory=(device.type == "cuda"))

# ── 3. Model ──────────────────────────────────────────────────────────────────
class SmallCNN(nn.Module):
    def __init__(self):
        super().__init__()
        self.features = nn.Sequential(
            nn.Conv2d(1, 32, 3, padding=1), nn.ReLU(),
            nn.Conv2d(32, 64, 3, padding=1), nn.ReLU(),
            nn.MaxPool2d(2),
            nn.Conv2d(64, 128, 3, padding=1), nn.ReLU(),
            nn.MaxPool2d(2),
        )
        self.classifier = nn.Sequential(
            nn.Flatten(),
            nn.Linear(128 * 7 * 7, 256), nn.ReLU(),
            nn.Dropout(0.3),
            nn.Linear(256, 10),
        )

    def forward(self, x):
        return self.classifier(self.features(x))

model     = SmallCNN().to(device)
criterion = nn.CrossEntropyLoss()
optimizer = optim.AdamW(model.parameters(), lr=LR)
scaler    = torch.amp.GradScaler("cuda", enabled=need_scaler)

# ── 4. Memory baseline ────────────────────────────────────────────────────────
if device.type == "cuda":
    torch.cuda.reset_peak_memory_stats()

# ── 5. Training loop ──────────────────────────────────────────────────────────
def train_one_epoch(epoch):
    model.train()
    optimizer.zero_grad()
    running_loss = 0.0

    for step, (inputs, labels) in enumerate(train_loader):
        inputs = inputs.to(device, non_blocking=True)
        labels = labels.to(device, non_blocking=True)

        with torch.amp.autocast(device_type=device.type,
                                dtype=AMP_DTYPE,
                                enabled=use_amp):
            outputs = model(inputs)
            loss    = criterion(outputs, labels)

        loss = loss / ACCUM_STEPS            # ← normalize
        scaler.scale(loss).backward()

        if (step + 1) % ACCUM_STEPS == 0:
            scaler.step(optimizer)
            scaler.update()
            optimizer.zero_grad()

        running_loss += loss.item() * ACCUM_STEPS

    avg_loss = running_loss / len(train_loader)
    print(f"Epoch {epoch}  train loss: {avg_loss:.4f}")

def evaluate():
    model.eval()
    correct = total = 0
    with torch.no_grad():
        for inputs, labels in val_loader:
            inputs = inputs.to(device, non_blocking=True)
            labels = labels.to(device, non_blocking=True)
            # TODO: also wrap inference in autocast for consistency
            outputs = model(inputs)
            correct += (outputs.argmax(1) == labels).sum().item()
            total   += labels.size(0)
    acc = correct / total
    print(f"  val acc: {acc:.4f}")
    return acc

for epoch in range(1, EPOCHS + 1):
    train_one_epoch(epoch)
    evaluate()

# ── 6. Memory report ──────────────────────────────────────────────────────────
if device.type == "cuda":
    peak_alloc   = torch.cuda.max_memory_allocated()  / 1024**2
    peak_reserve = torch.cuda.max_memory_reserved()   / 1024**2
    print(f"\nPeak allocated : {peak_alloc:.1f} MB")
    print(f"Peak reserved  : {peak_reserve:.1f} MB")
    print()
    print(torch.cuda.memory_summary(abbreviated=True))

# ── 7. Deliberate OOM demo ────────────────────────────────────────────────────
print("\n--- Triggering deliberate OOM ---")
try:
    # This will OOM on any consumer GPU
    bomb = torch.zeros(200_000, 200_000, dtype=torch.float32, device=device)
except torch.cuda.OutOfMemoryError as e:
    print("Caught OOM:", e)
    torch.cuda.empty_cache()
    print("Cache cleared. Resumed normally.")
```

**What to observe:**
- Run with `USE_AMP = False` first. Record peak allocated memory and final val accuracy.
- Run with `USE_AMP = True, AMP_DTYPE = torch.bfloat16`. Record the same.
- Optionally try `AMP_DTYPE = torch.float16` (with GradScaler active).
- Compare the three peak-memory numbers and val-accuracy numbers in a comment at the top of the file. The accuracy should be essentially identical; memory savings vary by hardware.

---

## Pitfalls

### 1. Calling `scaler.update()` inside the accumulation loop

**Mistake:**
```python
for step, (inputs, labels) in enumerate(train_loader):
    ...
    scaler.scale(loss).backward()
    scaler.step(optimizer)   # ← called every micro-step
    scaler.update()          # ← scale changes mid-accumulation
    optimizer.zero_grad()    # ← gradients wiped early
```

**Fix:** Call `scaler.step`, `scaler.update`, and `optimizer.zero_grad` only at the accumulation boundary (`if (step + 1) % ACCUM_STEPS == 0`). All micro-steps in between just call `.backward()`.

---

### 2. Forgetting to divide loss by `ACCUM_STEPS`

**Mistake:** Accumulating `N` un-normalized losses before a single optimizer step. The effective learning rate is multiplied by `N`.

**Fix:** `loss = loss / ACCUM_STEPS` before `.backward()`. This keeps gradient magnitudes consistent with what the optimizer expects.

---

### 3. `autocast` around the loss, not just the model

Wrapping `criterion(outputs, labels)` inside `autocast` is intentional — the cross-entropy loss works fine in float32 or bf16. What you must not do is wrap `loss.backward()` inside `autocast`; keep `autocast` on the forward pass only.

---

### 4. Using `torch.cuda.amp.autocast` (deprecated)

The old namespace `torch.cuda.amp.autocast` and `torch.cuda.amp.GradScaler` are deprecated as of recent PyTorch releases. Use `torch.amp.autocast(device_type=...)` and `torch.amp.GradScaler(device)`. This matters for code that may run on MPS or CPU — the new API is device-type-agnostic. Check current PyTorch release notes for the exact deprecation timeline.

---

### 5. OOM is not always "the batch is too big"

Fragmentation can cause OOM even when nominally enough memory is available. Before reducing batch size, try:

1. `PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True` (environment variable before import).
2. `torch.cuda.empty_cache()` at epoch boundaries (releases unreferenced cache blocks; does not free live tensors).
3. Check for tensor accumulation bugs: are you storing `.loss` history without `.item()`?
4. Check that you are calling `optimizer.zero_grad()`. Forgetting it causes `.grad` buffers to grow.

---

### 6. Inference with `autocast` off causes dtype mismatch

If you train with float16 weights (some workflows freeze weights in half precision) and run inference without `autocast`, you may encounter dtype errors. The safe default: always wrap `model.eval()` inference in the same `autocast` context you used during training.

---

### 7. `pin_memory=True` on CPU-only systems causes a warning

`pin_memory=True` is a no-op on CPU-only systems, but on some configurations it emits warnings. Guard it:

```python
pin = (device.type == "cuda")
DataLoader(..., pin_memory=pin)
```

---

### 8. `GradScaler` with bfloat16

You do not need and should not use `GradScaler` with bfloat16 — the dynamic range of bf16 matches float32, so gradient underflow is not a problem. Using GradScaler with bf16 wastes computation (the scaler still runs its inf/NaN checks) and adds no benefit. Conditionally enable the scaler:

```python
need_scaler = use_amp and AMP_DTYPE == torch.float16
scaler = torch.amp.GradScaler("cuda", enabled=need_scaler)
```

---

## Terms used

**Device** — the compute unit a tensor lives on: `"cpu"`, `"cuda"` (NVIDIA GPU), `"mps"` (Apple Silicon GPU), or `"cuda:N"` for a specific GPU index.

**`.to(device)`** — moves a tensor or `nn.Module` to the given device, returning a new tensor or mutating the module in place.

**`non_blocking=True`** — hint to start a host-to-device (or device-to-device) copy asynchronously when the source is in pinned memory, allowing CPU execution to continue while the DMA transfer proceeds.

**Pinned memory** — page-locked CPU RAM that bypasses OS virtual memory paging and can be accessed directly by the GPU's DMA engine. Enabled via `pin_memory=True` in DataLoader.

**CUDA caching allocator** — PyTorch's internal memory manager that requests large blocks from the CUDA driver and sub-allocates from them, avoiding per-tensor driver calls.

**Allocated memory** — bytes currently held by live tensors (`torch.cuda.memory_allocated()`).

**Reserved memory** — bytes claimed from CUDA by PyTorch's caching allocator, including free chunks not yet returned to CUDA (`torch.cuda.memory_reserved()`).

**`torch.cuda.OutOfMemoryError`** — raised when the caching allocator cannot satisfy a new allocation request even after trying to consolidate free cache blocks.

**`torch.cuda.empty_cache()`** — releases unreferenced free blocks from PyTorch's cache back to CUDA. Does not free memory held by live tensors.

**Mixed precision / AMP** — training strategy that uses 16-bit floats for compute-heavy operations and 32-bit floats for numerically sensitive ones, implemented by `torch.amp.autocast`.

**`torch.amp.autocast(device_type, dtype)`** — context manager that automatically casts eligible operations to a lower-precision dtype. The unified, device-agnostic replacement for `torch.cuda.amp.autocast`.

**float16 (FP16)** — 16-bit IEEE float with 10 mantissa bits and 5 exponent bits. Fast on Tensor Cores; narrow dynamic range requires loss scaling.

**bfloat16 (BF16)** — Brain Float 16: 7 mantissa bits, 8 exponent bits (matching float32's range). Gradient underflow is rare; GradScaler typically not needed.

**Tensor Cores** — dedicated hardware units in NVIDIA Volta+ (and equivalents on AMD/Apple) that compute matrix multiplications at higher throughput in 16-bit formats.

**Loss scaling** — multiplying the loss by a large constant before `.backward()` to bring FP16 gradients out of the underflow range, then dividing before the optimizer step.

**`torch.amp.GradScaler(device)`** — manages dynamic loss scaling: increases the scale factor when gradients are clean, decreases it and skips the optimizer step when `inf`/`NaN` is detected. Required with float16; unnecessary with bfloat16.

**Gradient accumulation** — running multiple forward/backward passes before a single optimizer step to simulate a larger batch size without holding the full batch in memory simultaneously.

**Effective batch size** — `micro_batch_size × accumulation_steps`. The optimizer sees one gradient update whose magnitude corresponds to this many samples.

**`torch.cuda.reset_peak_memory_stats()`** — resets the peak counters so `max_memory_allocated()` reflects only subsequent usage.

---

## Going deeper

- **Official AMP tutorial** — [`docs.pytorch.org/tutorials/recipes/recipes/amp_recipe.html`](https://docs.pytorch.org/tutorials/recipes/recipes/amp_recipe.html) — the authoritative source with full working code and the current API.
- **Memory visualization** — `torch.cuda.memory._record_memory_history()` + `_dump_snapshot()` + the interactive viewer at `pytorch.org/memory_viz`. Essential for understanding fragmentation.
- **`PYTORCH_CUDA_ALLOC_CONF`** — the environment variable that controls the allocator; `expandable_segments:True` is the most impactful single option for fragmentation. See current docs for the full option list.
- **`torch.backends.cuda.matmul.allow_tf32`** — on Ampere GPUs, TF32 mode gives a third option between float32 and float16 for matrix multiplications with essentially no code change.

**Bridge to L07 — Saving, Loading, and Reproducibility:** You now have a full training run that may span hours or days. The next rung covers how to checkpoint not just the model weights but the entire training state — optimizer, scaler, scheduler, RNG state — so you can resume without losing progress, and how to load checkpoints safely across devices and PyTorch versions.
