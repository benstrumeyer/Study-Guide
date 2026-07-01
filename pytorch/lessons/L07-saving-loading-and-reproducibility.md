# Saving, Loading, and Reproducibility
> **Checkpoint everything, trust nothing by default**: persist and restore complete training state safely, portably, and with honest expectations about determinism.

**Tier:** Advanced  ·  **Lesson handle:** Implement resumable training: checkpoint model+optimizer+scheduler+scaler+epoch, kill the process mid-run, and resume to bit-similar continuation; load the same weights onto CPU via `map_location` and with `weights_only=True`, noting why the insecure-pickle default changed.

---

## Intuition

Imagine you are copying a novel by hand. Halfway through chapter 14, your pen runs out of ink. If all you saved was the last complete sentence you wrote, you can pick up from there. But if you also forgot to note which chapter you were in, which style guide you were following, and where you left your bookmark — you have to start over from page one.

Training a neural network is the same problem. The model weights are the sentences you have written. But the optimizer has accumulated momentum — a kind of "velocity" that has taken thousands of steps to build up. The learning-rate scheduler has its own internal clock. The AMP gradient scaler has calibrated its scale factor. The epoch counter tells you where in the data you stopped. Lose any of these and you do not resume training — you restart it, silently, with no error message.

There is a second problem layered on top: the file format. PyTorch's default serialization uses Python's `pickle` module, which can execute arbitrary code when loaded. Loading a checkpoint from an untrusted source — a downloaded model, a collaborator's file — with `torch.load` and no safety flags is equivalent to running an unsigned executable. The framework has been tightening this since version 2.0, and as of PyTorch 2.6 (January 2025) the default for `weights_only` was flipped to `True`. Code written before that version that relied on the old default now emits errors or warnings. Understanding *why* that happened tells you exactly what the safe alternatives are.

Reproducibility is the third thread. You want runs to be deterministic: same seed, same result. In practice, GPU operations are not guaranteed to be bitwise deterministic unless you go out of your way to enable deterministic algorithms — and even then, there are genuine caveats across hardware, driver versions, and PyTorch releases. This lesson is honest about those limits so you stop chasing phantom non-determinism and start managing it deliberately.

---

## What's actually happening

### `state_dict`: the portable slice of a module

Every `nn.Module` exposes `.state_dict()`, which returns an `OrderedDict` mapping string keys (parameter and buffer names) to tensors. This is just Python data — no references to your class, no bytecode, no closure. Because of that, it survives Python version changes, class renames, and partial loads in ways that saving the whole model object cannot.

```python
# model.state_dict() looks like:
# OrderedDict([
#   ('conv1.weight', tensor([...])),
#   ('conv1.bias',   tensor([...])),
#   ('fc.weight',    tensor([...])),
#   ...
# ])
```

`nn.Module.load_state_dict(state_dict, strict=True)` loads those tensors back. With `strict=True` (the default), every key in the checkpoint must match a key in the model and vice versa — any mismatch raises a `RuntimeError`. With `strict=False`, missing or unexpected keys are silently skipped and returned in the result object:

```python
missing, unexpected = model.load_state_dict(ckpt, strict=False)
```

Use `strict=False` when fine-tuning a pretrained backbone that has a different head, or when loading a checkpoint that predates a minor architecture change. Use `strict=True` in production — silent key mismatches are a real source of "it loaded but the model is garbage" bugs.

Optimizers also have `.state_dict()` and `.load_state_dict()`. The optimizer state includes the step count and, for adaptive methods like Adam, the first and second moment estimates for every parameter. Without these, Adam restarts from zero momentum — your loss curve will spike before recovering. Same for `lr_scheduler.state_dict()` (which holds the step counter and last computed LR) and `GradScaler.state_dict()` (which holds the current scale factor and the count of consecutive non-infinite gradient steps).

### `torch.save` and `torch.load`: pickle under the hood

`torch.save(obj, path)` serializes `obj` with pickle. `obj` can be anything: a tensor, a dict, a module, a tuple. `torch.load(path)` deserializes it. The security issue is that pickle can embed arbitrary callable objects, and deserializing them runs code. A malicious `.pt` file can execute shell commands on load.

PyTorch's response was `weights_only`:

- `torch.load(path, weights_only=True)` restricts deserialization to tensors, primitive Python types (int, float, bool, str), and basic containers (dict, list, tuple). Anything else raises an error. This is now the default as of PyTorch 2.6.
- `torch.load(path, weights_only=False)` restores the old behavior. You must pass this explicitly if you saved non-tensor objects (like a full `nn.Module` instance or a custom class).

If you have a checkpoint that contains only tensors and standard Python scalars — which all well-structured checkpoints should — `weights_only=True` works perfectly.

If you saved something non-standard, you can allowlist specific classes:

```python
import torch
torch.serialization.add_safe_globals([MyCustomClass])
ckpt = torch.load("checkpoint.pt", weights_only=True)
```

### `map_location`: loading onto a different device

When a checkpoint is saved on a GPU machine, every tensor in it records its device (e.g., `cuda:0`). If you load that checkpoint on a CPU-only machine — or on a machine with a different GPU index — PyTorch will try to restore to the original device, which may not exist.

`map_location` tells PyTorch to redirect device placement on load:

```python
# Load a GPU checkpoint on a CPU machine
ckpt = torch.load("checkpoint.pt", map_location="cpu", weights_only=True)

# Load on the current default GPU regardless of what device it was saved on
ckpt = torch.load("checkpoint.pt", map_location=lambda storage, loc: storage.cuda())

# Map to a specific device
ckpt = torch.load("checkpoint.pt", map_location={"cuda:0": "cuda:1"}, weights_only=True)
```

The most common pattern: load with `map_location="cpu"`, then call `model.to(device)` and `optimizer.load_state_dict(...)` after. This keeps loading device-agnostic.

### safetensors: a pickle-free format

The `safetensors` library (maintained by Hugging Face) stores tensors in a simple binary format with no pickle at all. The header is a JSON blob; the body is raw tensor data at fixed offsets. It is memory-mappable (fast partial loads), supports lazy loading (load only the tensors you need), and is cross-language (Python, Rust, JavaScript bindings all exist).

```python
from safetensors.torch import save_file, load_file

# Save
save_file(model.state_dict(), "model.safetensors")

# Load
state_dict = load_file("model.safetensors", device="cpu")
model.load_state_dict(state_dict)
```

For whole-model convenience, `safetensors.torch` also exposes `save_model` and `load_model` which handle shared tensors (tensors that share storage) correctly — something `save_file` does not do automatically.

The main limitation: safetensors stores only tensors. You cannot use it to store your full checkpoint dict that includes integers (epoch, step) and Python scalars. The standard practice is to store the model weights as `.safetensors` and a small metadata dict (epoch, loss, scheduler state, scaler state) as a separate `.json` or `.pt` file.

### Seeding and determinism

PyTorch draws random numbers from several independent generators:

| Generator | Seed call |
|---|---|
| Python built-in `random` | `random.seed(seed)` |
| NumPy | `np.random.seed(seed)` |
| PyTorch CPU | `torch.manual_seed(seed)` |
| PyTorch CUDA | `torch.cuda.manual_seed_all(seed)` |

`torch.manual_seed(seed)` also seeds the CUDA generator on the current device; `manual_seed_all` seeds all devices. For reproducibility you typically set all four.

Even with identical seeds, GPU operations are not guaranteed to be bitwise reproducible by default because:

1. CUDA kernels use floating-point reductions that may execute in different orders depending on parallelism.
2. cuDNN selects algorithms at runtime via an autotuning pass (`cudnn.benchmark = True` by default in some contexts), and the fastest algorithm may vary by run.
3. cuBLAS uses workspace-based algorithms that depend on memory alignment at runtime.

To request deterministic behavior:

```python
import os
os.environ["CUBLAS_WORKSPACE_CONFIG"] = ":4096:8"  # must be set before torch import on some systems

torch.use_deterministic_algorithms(True)   # raises on non-deterministic ops
torch.backends.cudnn.deterministic = True
torch.backends.cudnn.benchmark = False
```

`torch.use_deterministic_algorithms(True)` is the strong version: it will raise a `RuntimeError` if any operation does not have a deterministic implementation. This is useful for auditing a codebase, but it may break models that use ops without deterministic CUDA kernels. Use `warn_only=True` to get warnings instead of errors while you audit.

**The honest caveats:**

- Determinism is not guaranteed across PyTorch versions, CUDA versions, or hardware.
- Determinism is not guaranteed across CPU and GPU even with the same seed.
- Full bitwise reproducibility is not the same as scientifically reproducible results. For most research purposes, logging hyperparameters, seeds, and framework versions is sufficient.
- Check the current PyTorch reproducibility documentation before relying on any specific behavior — it changes as new ops are added.

---

## The workflow (copy this)

**Goal:** A training loop that saves a complete checkpoint every N epochs, resumes correctly after interruption, and loads weights safely for inference.

1. **Decide what goes in the checkpoint.** For resumable training: model weights, optimizer state, scheduler state, scaler state (if using AMP), current epoch, and the best validation metric seen so far. Keep it to a flat dict.

2. **Write a `save_checkpoint` function.** Call `state_dict()` on each stateful object. Save with `torch.save` to a temp file, then atomically rename it to the real path — this prevents a corrupted checkpoint from a mid-write crash.

3. **Write a `load_checkpoint` function.** Load with `weights_only=True` and `map_location="cpu"`. Call `load_state_dict` on each stateful object. Return the epoch to resume from.

4. **Hook save and load into the training loop.** At the top of the loop, check for an existing checkpoint and load it. At the end of each epoch (or every N steps), save.

5. **Set seeds before training starts.** Set all four generators with the same seed. If you need deterministic GPU ops, set the CUBLAS env var and call `torch.use_deterministic_algorithms`.

6. **Verify the resume.** Train for 5 epochs, kill the process at epoch 3, resume, confirm the loss at epoch 4 matches what it would have been without interruption (at least approximately — exact bitwise match requires also saving/restoring RNG state).

---

## Produce the artifact

```python
# resumable_training.py
# Full example: save and resume a training run.

import os
import random
import tempfile

import numpy as np
import torch
import torch.nn as nn
from torch.amp import GradScaler, autocast


# ── Seeding ─────────────────────────────────────────────────────────────────

def seed_everything(seed: int) -> None:
    """Seed all relevant RNGs for reproducibility."""
    random.seed(seed)
    np.random.seed(seed)
    torch.manual_seed(seed)
    torch.cuda.manual_seed_all(seed)
    # Optional: enable deterministic GPU ops (may raise on some ops).
    # os.environ["CUBLAS_WORKSPACE_CONFIG"] = ":4096:8"
    # torch.use_deterministic_algorithms(True)
    # torch.backends.cudnn.deterministic = True
    # torch.backends.cudnn.benchmark = False


# ── Checkpointing ────────────────────────────────────────────────────────────

def save_checkpoint(
    path: str,
    epoch: int,
    model: nn.Module,
    optimizer: torch.optim.Optimizer,
    scheduler,          # any LRScheduler
    scaler: GradScaler,
    best_val_loss: float,
) -> None:
    """Atomically save full training state."""
    checkpoint = {
        "epoch": epoch,
        "model_state_dict":     model.state_dict(),
        "optimizer_state_dict": optimizer.state_dict(),
        "scheduler_state_dict": scheduler.state_dict(),
        "scaler_state_dict":    scaler.state_dict(),
        "best_val_loss":        best_val_loss,
    }
    # Write to a temp file in the same directory, then rename — atomic on POSIX,
    # best-effort on Windows (os.replace is atomic where supported).
    dir_ = os.path.dirname(os.path.abspath(path))
    tmp_fd, tmp_path = tempfile.mkstemp(dir=dir_, suffix=".tmp")
    try:
        os.close(tmp_fd)
        torch.save(checkpoint, tmp_path)
        os.replace(tmp_path, path)
    except Exception:
        os.unlink(tmp_path)
        raise
    print(f"  [ckpt] saved epoch {epoch} → {path}")


def load_checkpoint(
    path: str,
    model: nn.Module,
    optimizer: torch.optim.Optimizer,
    scheduler,
    scaler: GradScaler,
    device: str = "cpu",
) -> tuple[int, float]:
    """
    Load full training state from checkpoint.
    Returns (start_epoch, best_val_loss).
    """
    # weights_only=True: only tensors + primitives; safe against malicious pickles.
    # map_location="cpu": device-agnostic load; move tensors afterward with .to(device).
    ckpt = torch.load(path, map_location="cpu", weights_only=True)

    model.load_state_dict(ckpt["model_state_dict"])
    model.to(device)

    optimizer.load_state_dict(ckpt["optimizer_state_dict"])
    # After loading optimizer state onto CPU, move internal tensors to the right device.
    for state in optimizer.state.values():
        for k, v in state.items():
            if isinstance(v, torch.Tensor):
                state[k] = v.to(device)

    scheduler.load_state_dict(ckpt["scheduler_state_dict"])
    scaler.load_state_dict(ckpt["scaler_state_dict"])

    start_epoch  = ckpt["epoch"] + 1      # resume from the NEXT epoch
    best_val_loss = ckpt["best_val_loss"]

    print(f"  [ckpt] resumed from epoch {ckpt['epoch']}, best_val_loss={best_val_loss:.4f}")
    return start_epoch, best_val_loss


# ── Tiny model for demonstration ─────────────────────────────────────────────

class TinyNet(nn.Module):
    def __init__(self):
        super().__init__()
        self.net = nn.Sequential(
            nn.Linear(16, 64), nn.ReLU(),
            nn.Linear(64, 64), nn.ReLU(),
            nn.Linear(64, 1),
        )

    def forward(self, x):
        return self.net(x)


# ── Training loop ─────────────────────────────────────────────────────────────

def train(
    checkpoint_path: str = "checkpoint.pt",
    num_epochs: int      = 10,
    seed: int            = 42,
    resume: bool         = True,
    save_every: int      = 1,
) -> None:
    seed_everything(seed)

    device    = "cuda" if torch.cuda.is_available() else "cpu"
    model     = TinyNet().to(device)
    optimizer = torch.optim.AdamW(model.parameters(), lr=1e-3)
    scheduler = torch.optim.lr_scheduler.CosineAnnealingLR(optimizer, T_max=num_epochs)
    scaler    = GradScaler()                # no-op on CPU; active on CUDA
    loss_fn   = nn.MSELoss()

    start_epoch   = 0
    best_val_loss = float("inf")

    # ── Resume if checkpoint exists ──
    if resume and os.path.exists(checkpoint_path):
        start_epoch, best_val_loss = load_checkpoint(
            checkpoint_path, model, optimizer, scheduler, scaler, device
        )

    # ── Fake dataset (replace with a real DataLoader) ──
    rng = torch.Generator().manual_seed(seed)
    X   = torch.randn(256, 16, generator=rng)
    y   = torch.randn(256, 1,  generator=rng)
    X, y = X.to(device), y.to(device)

    # ── Epoch loop ──
    for epoch in range(start_epoch, num_epochs):
        model.train()

        with autocast(device_type=device, enabled=(device == "cuda")):
            preds = model(X)
            loss  = loss_fn(preds, y)

        scaler.scale(loss).backward()
        scaler.step(optimizer)
        scaler.update()
        optimizer.zero_grad()
        scheduler.step()

        val_loss = loss.item()   # in a real loop, evaluate on a held-out set
        if val_loss < best_val_loss:
            best_val_loss = val_loss

        print(f"Epoch {epoch:3d}  loss={loss.item():.4f}  lr={scheduler.get_last_lr()[0]:.2e}")

        if (epoch + 1) % save_every == 0:
            save_checkpoint(
                checkpoint_path, epoch, model, optimizer, scheduler, scaler, best_val_loss
            )

    print("Training complete.")


if __name__ == "__main__":
    train()
```

### Inference-only loading (no optimizer, no scaler)

```python
def load_weights_for_inference(
    path: str,
    model: nn.Module,
    device: str = "cpu",
    strict: bool = True,
) -> nn.Module:
    """Load model weights only — for eval/deployment."""
    ckpt = torch.load(path, map_location=device, weights_only=True)
    # Checkpoint dict: grab the nested state_dict
    state = ckpt.get("model_state_dict", ckpt)   # handles both checkpoint dicts and raw state_dicts
    missing, unexpected = model.load_state_dict(state, strict=strict)
    if strict and (missing or unexpected):
        raise RuntimeError(f"Key mismatch: missing={missing}, unexpected={unexpected}")
    model.eval()
    return model
```

### Using safetensors for weights only

```python
from safetensors.torch import save_file, load_file

# Save weights in pickle-free format
save_file(model.state_dict(), "model.safetensors")

# Load weights from safetensors
state_dict = load_file("model.safetensors", device="cpu")
model.load_state_dict(state_dict)
model.to(device)
```

For models with shared tensors (e.g., weight-tied language models), prefer:

```python
from safetensors.torch import save_model, load_model
save_model(model, "model.safetensors")
load_model(model, "model.safetensors")
```

---

## Pitfalls

### Pitfall 1: Saving the whole model object instead of `state_dict`

```python
# WRONG — ties the saved file to the exact class definition and Python version
torch.save(model, "model.pt")

# RIGHT — portable, class-independent
torch.save(model.state_dict(), "model.pt")
```

Loading the whole model object requires the class to be importable at load time with the same module path. If you rename the class, move the file, or load in a different project, you get a `ModuleNotFoundError` or silently load the wrong class.

### Pitfall 2: Forgetting to move optimizer state after loading on CPU

After `optimizer.load_state_dict(ckpt["optimizer_state_dict"])`, the optimizer's internal tensors (momentum buffers, second-moment estimates) are on CPU if you loaded with `map_location="cpu"`. They will not automatically move when you call `model.to(device)`. You must loop over `optimizer.state` and move them explicitly — as shown in `load_checkpoint` above — or you will get device-mismatch errors on the first backward pass.

### Pitfall 3: Off-by-one on the resume epoch

If you save at the end of epoch `E` and resume by restoring `epoch = E`, your loop will re-run epoch `E` instead of starting at `E+1`. Always save the epoch that just *completed* and resume at `epoch + 1`. See `load_checkpoint` above: `start_epoch = ckpt["epoch"] + 1`.

### Pitfall 4: `weights_only=True` breaks on complex checkpoint objects

If you saved a checkpoint containing a non-tensor, non-primitive object — a `defaultdict`, a custom dataclass, a `pathlib.Path` — `weights_only=True` will raise. Fix this in two ways:

1. Restructure the checkpoint to contain only tensors, dicts, lists, and Python primitives (the right long-term fix).
2. Allowlist the specific class: `torch.serialization.add_safe_globals([MyClass])` before calling `torch.load`.

Do not reach for `weights_only=False` as the default fix — that undoes the security benefit.

### Pitfall 5: Seeding only `torch.manual_seed` and missing other RNGs

DataLoader shuffling uses Python's `random` module via the sampler. NumPy operations in transforms use `np.random`. If you seed only `torch.manual_seed`, data order and augmentation will differ across runs. Set all four generators.

Additionally, DataLoader workers have their own RNG state. Pass a `worker_init_fn` to seed each worker:

```python
def worker_init_fn(worker_id):
    seed = torch.initial_seed() % (2**32)
    np.random.seed(seed)
    random.seed(seed)

loader = DataLoader(dataset, num_workers=4, worker_init_fn=worker_init_fn)
```

### Pitfall 6: Expecting bitwise reproducibility across PyTorch versions

`torch.use_deterministic_algorithms(True)` makes a given run deterministic on a given machine with a given PyTorch version. It does not guarantee the same numbers if you upgrade PyTorch or move to different GPU hardware. Track your environment with `torch.__version__`, the CUDA version, and your GPU model alongside experiment logs. That is the reproducibility that matters for science.

### Pitfall 7: Not testing resume before needing it

The first time you discover a resume bug should not be when your 72-hour training run crashes at hour 71. Write a smoke test: train for 5 steps, save, load, train 5 more steps, compare the loss to a reference run that trained 10 steps uninterrupted. The two should be numerically close (exact match requires also saving/restoring RNG state — see below).

### Pitfall 8: Forgetting to save RNG state for exact bitwise resume

For truly bit-identical continuation you must also save and restore the RNG states:

```python
# Save RNG states
checkpoint["rng_state"] = {
    "python": random.getstate(),
    "numpy":  np.random.get_state(),
    "torch":  torch.get_rng_state(),
    "cuda":   torch.cuda.get_rng_state_all() if torch.cuda.is_available() else None,
}

# Restore
rng = checkpoint["rng_state"]
random.setstate(rng["python"])
np.random.set_state(rng["numpy"])
torch.set_rng_state(rng["torch"])
if rng["cuda"] is not None:
    torch.cuda.set_rng_state_all(rng["cuda"])
```

Note: `torch.get_rng_state()` returns a `ByteTensor`, which is a tensor and is safe under `weights_only=True`. The NumPy and Python RNG states are plain Python objects; store them separately (e.g., in a small JSON file) if you want to stay pure-tensor in the checkpoint.

---

## Terms used

**`state_dict`** — An `OrderedDict` mapping parameter/buffer names to tensors, returned by `nn.Module.state_dict()`. The portable, class-independent way to persist model weights.

**`load_state_dict(strict=True/False)`** — Loads a state dict back into a module. `strict=True` requires exact key matching; `strict=False` allows missing or unexpected keys and returns them for inspection.

**`torch.save` / `torch.load`** — Serialize/deserialize Python objects using pickle. `torch.load` accepts `weights_only` and `map_location` keyword arguments.

**`weights_only`** — A `torch.load` parameter. `True` restricts deserialization to tensors and primitives — safe against malicious pickle payloads. Default changed from `False` to `True` in PyTorch 2.6.

**`map_location`** — A `torch.load` parameter. Redirects tensor device placement during load, allowing a GPU checkpoint to be loaded on CPU or on a different GPU.

**`GradScaler.state_dict()`** — Serializes the AMP scaler's current scale factor and step tracking, necessary for resumable mixed-precision training.

**safetensors** — A Hugging Face binary format that stores tensors without pickle. Fast, memory-mappable, cross-language, and safe by construction.

**`torch.use_deterministic_algorithms(True)`** — Instructs PyTorch to use only ops with deterministic CUDA implementations, raising `RuntimeError` (or warning with `warn_only=True`) on non-deterministic ops.

**`CUBLAS_WORKSPACE_CONFIG`** — An environment variable that controls cuBLAS workspace allocation mode. Must be set to `:4096:8` (or similar) to enable deterministic cuBLAS behavior on CUDA 10.2+. Set it before importing torch.

**`add_safe_globals`** — `torch.serialization.add_safe_globals([MyClass])` allowlists non-standard Python types so they can be deserialized with `weights_only=True`.

**Atomic write** — Writing to a temporary file then calling `os.replace` to rename it to the target path, ensuring the checkpoint is never partially written.

---

## Going deeper

**Save the RNG states for exact resume.** The artifact above produces a numerically close resume; for bit-identical you must also checkpoint and restore `random.getstate()`, `np.random.get_state()`, `torch.get_rng_state()`, and `torch.cuda.get_rng_state_all()`. This is most important in stochastic data augmentation pipelines.

**Explore `torch.distributed.checkpoint` (DCP).** For distributed training (covered in L09), `torch.save` on a single rank is a bottleneck. DCP lets each rank save its own shard and reconstructs a coherent checkpoint on load — the right tool once you move beyond single-GPU.

**Read the official reproducibility page.** The PyTorch docs maintain a current list of non-deterministic operations and their status. Given that this changes with each release, it is worth checking: https://pytorch.org/docs/stable/notes/randomness.html

**Next rung — L08: Debugging and Profiling Training.** You now know how to persist and restore state correctly. L08 teaches you how to read what is happening inside a running (or broken) training loop: localizing NaN sources, reading gradient statistics, and using the PyTorch profiler to tell a compute bottleneck from a data-feeding bottleneck. The skill of debugging assumes you can reproduce a bad run — which is exactly what this lesson equipped you to do.
