# L08 — Debugging and Profiling Training
> **Systematic over superstitious**: localize NaNs with the computation graph, read gradient statistics, and use the profiler to tell a compute bottleneck from a starved GPU.

**Tier:** Advanced  ·  **Lesson handle:** Take a deliberately broken training run (NaN loss + a starved GPU) and fix it methodically — use `detect_anomaly` and gradient-norm logging to localize the NaN, then use `torch.profiler` to prove the GPU is dataloader-bound and raise utilization by tuning the input pipeline.

---

## Intuition

Imagine a car that sometimes fails to start. A novice opens the hood, wiggles wires at random, and tries again. An experienced mechanic has a checklist: battery voltage first, then fuel pressure, then spark. The checklist works because every symptom has a finite list of causes, and each test eliminates half the search space.

A PyTorch training run that produces NaN loss, flat learning curves, or slow throughput is the same kind of problem. The gap between a struggling practitioner and a confident one is not cleverness — it is having a checklist and knowing which instrument to reach for first.

This lesson gives you two instruments:

1. **The gradient debugger** — a suite of tools (`detect_anomaly`, norm logging, `isnan`/`isinf` checks) that let you localize numerical failures to a specific layer and operation.
2. **The profiler** — `torch.profiler`, which measures where wall-clock time actually goes so you can distinguish "the GPU is the bottleneck" from "the GPU is sitting idle waiting for data."

By the end you will have both instruments in hand and a repeatable procedure for using them.

---

## What's Actually Happening

### The two failure modes

Training failures cluster into two broad families:

**Numerical failures** — loss becomes NaN or Inf, gradients explode or vanish, the model learns nothing even though the loop runs without error. These are bugs in the computation graph: a division by zero, a log of a negative number, a weight initialization that sends activations into saturation.

**Throughput failures** — the model does learn, but slowly — not because the learning algorithm is wrong, but because the GPU is idle most of the time waiting for data, or because an inefficient operation inside the loop serializes work that could be parallel. The GPU utilization gauge reads 20 % when it should read 90 %+.

These two families require completely different diagnostics. Using the profiler to debug a NaN is like measuring tyre pressure to diagnose a transmission fault. The checklist below keeps the tools matched to the symptom.

### How NaNs propagate

PyTorch evaluates operations eagerly. When a NaN enters the computation graph — say, `log(0.0)` returns `-inf`, and `-inf * 0.0` returns `NaN` — it propagates forward through every downstream operation silently. By the time `loss.backward()` runs, the gradient at every parameter is NaN, and `optimizer.step()` replaces every weight with NaN. The run continues, the loop prints `loss=nan` every step, and nothing learns.

The tricky part: the NaN may originate several layers before it surfaces. You need to trace backward through the forward pass to find the source.

**`torch.autograd.detect_anomaly`** does this automatically. When enabled, PyTorch re-runs the backward pass with extra bookkeeping: every backward function checks whether its output contains NaN or Inf, and if so raises a `RuntimeError` with a stack trace pointing at the **forward** operation that created the problematic backward node. This is invaluable — without it, you only know the loss is NaN; with it, you know it was `F.log_softmax` on line 47.

The cost: `detect_anomaly` roughly doubles training time and memory. Use it only during debugging, never in production.

### How the computation graph accumulates gradients

Recall from L02: PyTorch builds a DAG of `Function` nodes during the forward pass. Each leaf tensor with `requires_grad=True` accumulates its gradient in `.grad`. Calling `backward()` walks the DAG in reverse, applying the chain rule at each node.

Two consequences for debugging:

- **Gradients accumulate by default.** If you forget `optimizer.zero_grad()`, every backward pass adds to the existing `.grad`. After a few steps the gradients are enormous — this is one cause of exploding gradients that has nothing to do with the model architecture.
- **Detaching breaks gradient flow.** If you accidentally detach a tensor mid-forward (`.detach()`, converting to numpy and back, or wrapping in a `torch.no_grad()` block), parameters upstream of the detach get zero gradients. The loss goes down but only the downstream parameters learn — a subtle, hard-to-spot bug.

### Gradient norms as a health signal

The L2 norm of the gradient vector for a parameter tells you how strongly that parameter is being pushed. In a healthy run:

- Norms should be roughly stable across steps, or slowly decreasing.
- They should be similar across layers (very deep networks sometimes have orders-of-magnitude differences — a symptom of vanishing/exploding gradients by layer depth).
- A sudden spike to `inf` means an explosion is in progress.
- A sudden drop to zero means gradients stopped flowing through that part of the graph.

`torch.nn.utils.clip_grad_norm_` returns the pre-clip total norm as a float. Log that number every step (or every N steps) before clipping. It is the single most useful training health metric after loss and validation accuracy.

### How `torch.profiler` works

The profiler attaches hooks to PyTorch's dispatch layer and CUDA event system. For every operator call it records:

- **CPU time**: time from when Python calls the op to when the C++ kernel returns to Python.
- **CUDA time** (if `ProfilerActivity.CUDA` is requested): time the CUDA kernel actually ran on the GPU, measured with CUDA events. This is independent of CPU time — CUDA is asynchronous, so a CPU call returns immediately while the GPU kernel is still running.

The **schedule** controls which training steps are recorded, because profiling adds overhead you do not want on every step:

```
schedule(wait=W, warmup=K, active=A, repeat=R)
```

- **wait**: profiler is off. Steps pass normally.
- **warmup**: profiler traces but discards results. This drains any initialisation overhead (CUDA context creation, JIT compilation) that would skew the measurement.
- **active**: profiler traces and keeps results. These are the steps you analyse.
- **repeat**: how many wait→warmup→active cycles to run. `0` means repeat indefinitely.

A typical setting: `wait=1, warmup=1, active=3` — skip step 0, warm up on step 1, record steps 2–4.

### Reading CPU vs GPU time

The profiler output distinguishes two fundamentally different situations:

| Situation | What you see | Root cause |
|---|---|---|
| GPU-bound | GPU kernel time ≈ wall time; CPU time is small | Computation is the bottleneck — optimize the model |
| CPU/data-bound | CPU time dominates; GPU is idle between kernels | Data loading or host-side processing is the bottleneck — fix the pipeline |

The dead giveaway for a dataloader bottleneck: in the profiler trace, you see a long `DataLoader.__iter__` or `collate_fn` span on the CPU, followed by a brief GPU kernel burst, followed by another long idle CPU span. The GPU is starving: it finishes a batch in milliseconds, then waits hundreds of milliseconds for the next one.

`nvidia-smi` (run in a separate terminal: `nvidia-smi dmon -s u`) gives a real-time GPU utilisation percentage. If it reads 20–30 % during training, the GPU is data-bound. A well-fed training run on a modern GPU should sustain 80–95 % utilisation on large batches.

---

## The Workflow (copy this)

### Phase 1 — Triage the symptom

```
Step 1. Check for NaN/Inf in loss after the first backward pass.
Step 2. If NaN: enable detect_anomaly, run ONE batch, read the traceback.
Step 3. If gradients explode (loss spikes then NaN): log gradient norms, find the layer.
Step 4. If loss is flat (not NaN): work through the no-learning checklist (see Pitfalls).
Step 5. If loss is fine but training is slow: move to Phase 2.
```

```mermaid
flowchart TD
    Start["Training run looks wrong"] --> Q1{"Loss is NaN or Inf?"}
    Q1 -->|Yes| A1["Enable detect_anomaly,<br/>run one batch, read the traceback"]
    Q1 -->|No| Q2{"Loss is flat<br/>(not decreasing)?"}
    Q2 -->|Yes| A2["Work through the<br/>no-learning checklist"]
    Q2 -->|No| Q3{"Training is just slow?"}
    Q3 -->|Yes| A3["Move to Phase 2:<br/>profile with torch.profiler"]
    Q3 -->|No| Done["Run is healthy"]
```

*Numerical failures and throughput failures need different instruments — this triage routes you to the right one before you touch either.*

### Phase 2 — Profile throughput

```
Step 6.  Wrap the training loop with torch.profiler using the schedule pattern.
Step 7.  Run for enough steps to cover at least one active window.
Step 8.  Export the trace (on_trace_ready=torch.profiler.tensorboard_trace_handler(...)).
Step 9.  Open TensorBoard, go to the PyTorch Profiler tab.
Step 10. Look at the "Overview" tab: compare CPU vs GPU time.
Step 11. Look at "Trace": find long CPU-side spans between GPU kernels.
Step 12. If dataloader-bound: increase num_workers, add pin_memory=True, raise batch size.
Step 13. Re-profile to confirm the fix.
```

---

## Produce the Artifact

Below is a complete, runnable script that deliberately contains two bugs — a NaN-producing operation and a starved dataloader (num_workers=0) — and then fixes both. Read the comments; they are part of the lesson.

```python
"""
L08 artifact: broken_then_fixed_training.py

Bugs planted:
  1. F.log_softmax(...) fed to F.nll_loss with raw logits that include
     a deliberate log(0) pathway, causing NaN loss.
  2. DataLoader with num_workers=0 (synchronous, CPU-bound loading).

Fixes applied:
  1. Replace the broken log pathway; use detect_anomaly to find it first.
  2. Raise num_workers, add pin_memory=True, verify with torch.profiler.
"""

import math
import time
import torch
import torch.nn as nn
import torch.nn.functional as F
from torch.utils.data import Dataset, DataLoader
import torch.profiler

# ---------------------------------------------------------------------------
# Toy dataset — simulates slow loading (time.sleep) to make the bottleneck
# obvious without needing real images.
# ---------------------------------------------------------------------------

class SlowDataset(Dataset):
    """Returns random (input, label) pairs with artificial I/O latency."""
    def __init__(self, size: int = 512, input_dim: int = 128, num_classes: int = 10,
                 sleep_ms: float = 5.0):
        self.size = size
        self.input_dim = input_dim
        self.num_classes = num_classes
        self.sleep_ms = sleep_ms
        torch.manual_seed(42)
        self.data = torch.randn(size, input_dim)
        self.labels = torch.randint(0, num_classes, (size,))

    def __len__(self):
        return self.size

    def __getitem__(self, idx):
        # Simulate slow disk I/O
        time.sleep(self.sleep_ms / 1000.0)
        return self.data[idx], self.labels[idx]


# ---------------------------------------------------------------------------
# Model with a deliberate NaN bug
# ---------------------------------------------------------------------------

class BrokenModel(nn.Module):
    """
    BUG: the forward pass manually computes log(softmax(x)), but uses
    torch.log directly. When softmax outputs a near-zero probability,
    log(~0) = -inf, and -inf propagates to NaN in the loss.
    """
    def __init__(self, input_dim: int = 128, num_classes: int = 10):
        super().__init__()
        self.fc1 = nn.Linear(input_dim, 64)
        self.fc2 = nn.Linear(64, num_classes)

    def forward(self, x):
        x = F.relu(self.fc1(x))
        logits = self.fc2(x)
        # BUG: torch.log(F.softmax(...)) is numerically unstable.
        # For peaky distributions, softmax -> near 0, log -> -inf -> NaN.
        probs = F.softmax(logits, dim=-1)
        log_probs = torch.log(probs)          # <-- NaN factory
        return log_probs


class FixedModel(nn.Module):
    """
    FIX: use F.log_softmax, which computes log(softmax(x)) in a single
    numerically stable fused operation (log-sum-exp trick).
    """
    def __init__(self, input_dim: int = 128, num_classes: int = 10):
        super().__init__()
        self.fc1 = nn.Linear(input_dim, 64)
        self.fc2 = nn.Linear(64, num_classes)

    def forward(self, x):
        x = F.relu(self.fc1(x))
        logits = self.fc2(x)
        return F.log_softmax(logits, dim=-1)   # numerically stable


# ---------------------------------------------------------------------------
# Gradient norm logger
# ---------------------------------------------------------------------------

def log_gradient_norms(model: nn.Module, step: int):
    """
    After loss.backward(), before optimizer.step(), print the L2 gradient
    norm for each parameter. Spike -> explosion. Zero -> vanishing/detached.
    """
    for name, param in model.named_parameters():
        if param.grad is not None:
            norm = param.grad.detach().norm(2).item()
            if not math.isfinite(norm):
                print(f"  [step {step}] WARN: {name} grad norm = {norm}")
            else:
                print(f"  [step {step}] {name}: grad norm = {norm:.4f}")


# ---------------------------------------------------------------------------
# Step 1 — Reproduce the NaN with detect_anomaly
# ---------------------------------------------------------------------------

def demo_detect_anomaly():
    print("=" * 60)
    print("PHASE 1: Localise NaN with detect_anomaly")
    print("=" * 60)
    dataset = SlowDataset(size=64, sleep_ms=0)
    loader = DataLoader(dataset, batch_size=32)
    model = BrokenModel()
    optimizer = torch.optim.Adam(model.parameters(), lr=1e-3)

    with torch.autograd.detect_anomaly():
        for x, y in loader:
            optimizer.zero_grad()
            out = model(x)
            loss = F.nll_loss(out, y)
            print(f"  loss = {loss.item():.4f}")
            loss.backward()   # <-- detect_anomaly will raise here with traceback
            optimizer.step()
            break  # one batch is enough to trigger the error

    # If you run this you will see a RuntimeError with a message like:
    #   "Function 'LogBackward0' returned nan values in its 0th output."
    # and a stack trace pointing at: log_probs = torch.log(probs)


# ---------------------------------------------------------------------------
# Step 2 — Verify the fix and log gradient norms
# ---------------------------------------------------------------------------

def train_fixed_model_no_profiler(num_steps: int = 20):
    print("\n" + "=" * 60)
    print("PHASE 1 FIX: FixedModel, gradient norm logging (no profiler)")
    print("=" * 60)
    dataset = SlowDataset(size=256, sleep_ms=0)          # fast data for this check
    # BUG: num_workers=0 — we will profile this separately
    loader = DataLoader(dataset, batch_size=32, num_workers=0)
    model = FixedModel()
    optimizer = torch.optim.Adam(model.parameters(), lr=1e-3)

    for step, (x, y) in enumerate(loader):
        if step >= num_steps:
            break
        optimizer.zero_grad()
        out = model(x)
        loss = F.nll_loss(out, y)
        loss.backward()

        # Log norms every 5 steps
        if step % 5 == 0:
            # clip_grad_norm_ returns the pre-clip total norm — log it.
            total_norm = torch.nn.utils.clip_grad_norm_(
                model.parameters(), max_norm=float('inf')
            )
            print(f"  step {step:3d}  loss={loss.item():.4f}  "
                  f"total_grad_norm={total_norm:.4f}")

        optimizer.step()


# ---------------------------------------------------------------------------
# Step 3 — Profile the starved dataloader, then fix it
# ---------------------------------------------------------------------------

def profile_dataloader(num_workers: int, pin_memory: bool, label: str):
    """
    Run a short training loop under torch.profiler to measure how much time
    is spent in the dataloader vs on the GPU.
    """
    print(f"\n{'=' * 60}")
    print(f"PHASE 2: Profiling — {label}")
    print(f"{'=' * 60}")

    dataset = SlowDataset(size=512, sleep_ms=5)  # 5 ms simulated I/O per sample
    loader = DataLoader(
        dataset,
        batch_size=32,
        num_workers=num_workers,
        pin_memory=pin_memory,
        # prefetch_factor only meaningful when num_workers > 0
        prefetch_factor=2 if num_workers > 0 else None,
        persistent_workers=True if num_workers > 0 else False,
    )
    model = FixedModel()
    optimizer = torch.optim.Adam(model.parameters(), lr=1e-3)

    trace_dir = f"./profiler_traces/{label.replace(' ', '_')}"

    # Schedule: skip 1 step (wait), warm up 1 step, record 3 steps.
    # on_trace_ready writes a TensorBoard-compatible JSON trace.
    schedule = torch.profiler.schedule(wait=1, warmup=1, active=3, repeat=1)

    with torch.profiler.profile(
        activities=[
            torch.profiler.ProfilerActivity.CPU,
            # torch.profiler.ProfilerActivity.CUDA,  # uncomment if GPU available
        ],
        schedule=schedule,
        on_trace_ready=torch.profiler.tensorboard_trace_handler(trace_dir),
        record_shapes=True,
        profile_memory=True,
        with_stack=True,
    ) as prof:
        for step, (x, y) in enumerate(loader):
            if step >= 6:  # wait(1) + warmup(1) + active(3) + 1 buffer
                break
            optimizer.zero_grad()
            with torch.profiler.record_function("forward_and_loss"):
                out = model(x)
                loss = F.nll_loss(out, y)
            with torch.profiler.record_function("backward"):
                loss.backward()
            optimizer.step()
            prof.step()   # <-- MUST call after each training step

    # Print a text summary (top ops by CPU time)
    print(prof.key_averages().table(
        sort_by="cpu_time_total", row_limit=10
    ))
    print(f"\nTrace written to: {trace_dir}")
    print("Open TensorBoard with:  tensorboard --logdir ./profiler_traces")


# ---------------------------------------------------------------------------
# Main — run all three phases in sequence
# ---------------------------------------------------------------------------

if __name__ == "__main__":
    # Comment out demo_detect_anomaly() after you've seen the traceback once —
    # it raises an exception by design.
    # demo_detect_anomaly()

    train_fixed_model_no_profiler(num_steps=20)
    profile_dataloader(num_workers=0, pin_memory=False, label="broken num_workers=0")
    profile_dataloader(num_workers=4, pin_memory=True,  label="fixed  num_workers=4")
```

### What to look for in the profiler output

After running both `profile_dataloader` calls, open TensorBoard and compare:

- **broken (num_workers=0)**: the `DataLoader.__iter__` span dominates the timeline. The GPU kernel (if using CUDA) or `forward_and_loss` block is a tiny sliver. CPU time for data ops >> CPU time for model ops.
- **fixed (num_workers=4)**: the data spans shrink dramatically. `forward_and_loss` and `backward` now fill most of the timeline. GPU utilisation (if measured) climbs to a much higher percentage.

In the `key_averages()` table, look at the `cpu_time_total` column. In the broken version, `SlowDataset.__getitem__` (or `aten::stack` / `collate`) will be near the top. In the fixed version, it will drop below the model operators.

---

## Pitfalls

### 1. Loss-not-decreasing checklist (before reaching for the debugger)

Before you assume there is a bug in your model, run through this list in order. Each item has caught experienced practitioners:

**Learning rate is wrong.**
Too high: loss oscillates wildly or explodes in the first few steps. Too low: loss decreases at the pace of geological time or not at all. Symptom: validation loss tracks training loss (good sign — not overfitting) but both are stuck.
Fix: try LR = 1e-3 (Adam) or 1e-2 (SGD with momentum) as starting points. Use a learning-rate finder if unsure.

**Data is leaking from the validation set into training.**
You shuffled the full dataset before splitting, or you fit a scaler on train+val combined. The model looks like it generalises because it has seen the validation examples.
Fix: split first, then fit any statistics (mean, std, vocabulary) on the training split only.

**Label/logit mismatch (the silent killer).**
`CrossEntropyLoss` expects raw logits (unnormalised). `NLLLoss` expects log-probabilities from `log_softmax`. If you pass softmax outputs to `CrossEntropyLoss`, it applies softmax again — the result is mathematically wrong but does not raise an error. Loss will be higher than expected and accuracy will plateau.
Fix: know which loss function expects what. `CrossEntropyLoss` = softmax + NLL internally. `NLLLoss` = NLL only. Never apply softmax before `CrossEntropyLoss`.

**Frozen parameters.**
You called `param.requires_grad_(False)` on a layer (or loaded pretrained weights with `requires_grad=False`) and forgot to re-enable gradients. The layer never updates.
Fix: add a sanity check after the first backward:
```python
for name, param in model.named_parameters():
    if param.grad is None:
        print(f"WARNING: {name} has no gradient — may be frozen or detached")
```

**`zero_grad()` called after `step()` instead of before.**
Gradients accumulate across batches. By step 2, the effective gradient is the sum of step 1 and step 2. Training appears to work but is numerically wrong and unstable.
Fix: always `zero_grad()` → `forward` → `loss` → `backward` → `step()`, in that order.

**Wrong reduction in the loss function.**
`reduction='sum'` (instead of the default `'mean'`) scales the loss by the batch size. With large batches, the loss is enormous, the gradients explode, and weights blow up in one step.
Fix: prefer `reduction='mean'` unless you have a specific reason to use `'sum'`.

---

### 2. `detect_anomaly` gives an unhelpful traceback

Sometimes the traceback points to an internal autograd node (`MulBackward0`) with no obvious user code in the stack.

Fix: run the forward pass under `detect_anomaly` with a single sample and step through the model layer by layer, printing `torch.isnan(activation).any()` after each operation. Bisect to the offending line.

```python
# Manual NaN bisection
with torch.autograd.detect_anomaly():
    x = sample_input
    x = model.fc1(x);  print("after fc1:", torch.isnan(x).any())
    x = F.relu(x);     print("after relu:", torch.isnan(x).any())
    x = model.fc2(x);  print("after fc2:", torch.isnan(x).any())
    # ... keep going until True appears
```

---

### 3. `detect_anomaly` enabled in production

It is 2–5x slower and uses substantially more memory. Always wrap it in a flag:

```python
with torch.autograd.detect_anomaly(check_nan=True):  # only during debug runs
    loss.backward()
```

Or enable it globally only when a flag is set:

```python
torch.autograd.set_detect_anomaly(args.debug_anomaly)
```

---

### 4. Profiling too few or too many steps

Too few active steps: the profiler captures the warmup effects (JIT compilation, first-batch CUDA kernel launch) and the results are misleading.
Too many: the trace JSON becomes enormous and TensorBoard slows to a crawl.
Rule of thumb: `active=3` to `active=5` is almost always sufficient for diagnosing a pattern. If you need statistical confidence, use `repeat=3` to collect multiple windows.

---

### 5. `prof.step()` called in the wrong place

`prof.step()` must be called **once per training iteration, at the end of the iteration**, after `optimizer.step()`. Calling it inside the data loop, or at the top of the iteration, desynchronises the schedule and produces empty or malformed traces.

---

### 6. Forgetting `persistent_workers=True` when raising `num_workers`

With `num_workers > 0`, each DataLoader epoch spawns new worker processes unless `persistent_workers=True`. The spawn overhead (hundreds of milliseconds) appears in the first batch of every epoch as a spike, and can dominate short epochs. Always pair `num_workers > 0` with `persistent_workers=True` for iterative training.

---

### 7. `pin_memory=True` on a CPU-only machine

`pin_memory` pins host tensors into non-pageable memory so the CUDA DMA engine can transfer them to GPU without an intermediate copy. On a CPU-only machine it has no benefit and adds allocation overhead. Guard it:

```python
pin_memory = torch.cuda.is_available()
```

---

### 8. Gradient clipping masking an explosion

`clip_grad_norm_` silently clips gradients without any warning. If the total norm is thousands and you clip to 1.0, training appears stable but the model is making tiny steps when it should be making large corrections. Always **log the pre-clip norm** (the return value of `clip_grad_norm_`) and alert when it is consistently large.

---

## Terms Used

**`torch.autograd.detect_anomaly`**
A context manager (also available as `set_detect_anomaly(bool)`) that instruments the backward pass to detect NaN/Inf in gradient outputs and raise a `RuntimeError` with a traceback pointing at the originating forward operation.

**Gradient norm**
The L2 norm of the gradient tensor for a parameter: `param.grad.norm(2)`. Used as a health signal — spikes indicate explosion, zeros indicate vanishing or detached flow.

**`torch.nn.utils.clip_grad_norm_`**
Clips the total gradient norm of all model parameters to a maximum value. Returns the pre-clip total norm. In-place on `.grad` tensors.

**`torch.profiler.profile`**
The main profiler context manager. Wraps a training loop and records operator-level CPU and CUDA timing data.

**`torch.profiler.schedule`**
A callable that returns a `ProfilerAction` (SKIP, WARMUP, RECORD, RECORD_AND_SAVE) for each training step. Controlled by `wait`, `warmup`, `active`, and `repeat` arguments.

**`ProfilerActivity.CPU` / `ProfilerActivity.CUDA`**
Flags passed to `torch.profiler.profile(activities=[...])` to select which timers to enable. CUDA activity requires a CUDA-capable device and adds CUDA event overhead.

**`tensorboard_trace_handler`**
A callback passed to `on_trace_ready` that serialises the profiler trace to a TensorBoard-compatible JSON file at the end of each active window.

**`record_function`**
A context manager (`with torch.profiler.record_function("label"):`) that adds a named annotation to the profiler trace, making it easy to identify user-defined code regions in the TensorBoard timeline.

**GPU starvation / dataloader bottleneck**
The condition where the GPU finishes processing a batch faster than the CPU can prepare the next one, leaving the GPU idle. Symptom: low GPU utilisation (e.g. 20–30 %) despite a training loop that appears to be running.

**`num_workers`**
DataLoader parameter controlling how many subprocesses are spawned to load data in parallel. `0` means synchronous, single-process loading (the main bottleneck cause). A common starting value is 4, adjusted upward until GPU utilisation stops climbing.

**`pin_memory`**
DataLoader parameter that allocates tensors in pinned (page-locked) host memory, enabling faster asynchronous DMA transfers to the GPU. Only meaningful when a CUDA device is in use.

**`persistent_workers`**
DataLoader parameter (requires `num_workers > 0`) that keeps worker processes alive across epochs, eliminating the process-spawn overhead at the start of each epoch.

**`prefetch_factor`**
DataLoader parameter (requires `num_workers > 0`) controlling how many batches each worker pre-fetches. Higher values hide I/O latency at the cost of memory.

**Label/logit mismatch**
A class of silent bug where the output of the model is in the wrong space for the chosen loss function (e.g., softmax-normalised probabilities passed to `CrossEntropyLoss`, which applies softmax internally). Produces no error, just a wrong training signal.

**Gradient accumulation**
When `optimizer.zero_grad()` is omitted, PyTorch adds each backward pass's gradients to the existing `.grad` values (by default). Intentional gradient accumulation is used for effective batch size scaling; unintentional accumulation is a bug.

---

## Going Deeper

**Read next in the PyTorch docs:**
- [torch.autograd.detect_anomaly](https://pytorch.org/docs/stable/autograd.html#torch.autograd.detect_anomaly)
- [torch.profiler tutorial](https://pytorch.org/tutorials/recipes/recipes/profiler_recipe.html)
- [DataLoader performance](https://pytorch.org/docs/stable/data.html#multi-process-data-loading)

**Adjacent topics worth exploring:**
- **TensorBoard's Profiler plugin** — the trace view, kernel view, and memory view each answer a different question; spend time with all three.
- **`torch.compile` and profiling** — once you switch to compiled mode (L10), the profiler trace looks different (fused kernels, triton ops); learn to read it in that context.
- **Weights & Biases / MLflow gradient histograms** — logging `.grad` histograms per layer per epoch gives a richer signal than the scalar norm alone; useful for diagnosing depth-related vanishing gradients in transformers.
- **CUDA event synchronisation** — `torch.cuda.synchronize()` is sometimes needed before timing GPU operations manually (without the profiler); understanding why reveals the asynchronous execution model.

**Bridge to L09 — Scaling Out (Distributed Training):**
The debugging skills from this lesson transfer directly to distributed runs, but failures become harder to diagnose because they may manifest on only one rank. Before scaling out, make sure a single-GPU run is numerically clean and GPU-bound. A distributed training run built on a broken single-GPU run is dramatically harder to debug.
