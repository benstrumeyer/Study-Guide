# Scaling Out — Distributed Training
> **Many GPUs, one model**: replicate parameters across workers with DDP when the model fits; shard them with FSDP2 when it doesn't.

**Tier:** Expert  ·  **Lesson handle:** Convert the single-GPU run to multi-GPU DDP launched with torchrun (correct DistributedSampler, per-rank logging, only rank-0 checkpointing), confirm near-linear throughput scaling, then articulate exactly when you'd reach for FSDP2 instead and what it shards.

---

## Intuition

Imagine you are baking hundreds of loaves of bread for a banquet. One baker (one GPU) can only handle so many loaves per hour. The obvious fix: hire more bakers, give each the same recipe, split the raw dough evenly, and at the end of the day synchronize on the single best technique by averaging everyone's notes. That is **DistributedDataParallel (DDP)** in a sentence — every worker holds a full copy of the recipe (model weights) and works on a different slice of the data.

Now imagine the recipe itself is so massive it doesn't fit on any single workbench. You have to tear the recipe apart and give different pages to different bakers, who must coordinate mid-bake. That is **Fully Sharded Data Parallel (FSDP2)** — each worker owns only a shard of the parameters, gradients, and optimizer state, and they all-gather what they need just before they need it.

The dividing line between the two strategies is almost always memory: if your model fits on one GPU with room to spare for activations and optimizer state, start with DDP. If it doesn't, reach for FSDP2.

---

## What's actually happening

### The process-group model

PyTorch distributed training is built around the concept of a **process group**: a set of processes that can communicate with one another through a collective communication library. Before any distributed work can happen, every process calls `torch.distributed.init_process_group(backend=...)`, which connects them, elects a coordinator, and establishes a shared communication context.

Each process is assigned two integers:
- **rank** — its globally unique ID (0 to world_size − 1).
- **world_size** — total number of processes across all nodes.

On a single machine you also see **local_rank** — the rank within that machine, which maps directly to a physical GPU index.

The dominant backends in practice:
- **nccl** — NVIDIA's Collective Communications Library. Fast, GPU-native, the standard choice for any training that touches CUDA.
- **gloo** — CPU-friendly fallback, also useful for debugging on machines without GPUs.

You almost never set these environment variables manually. **torchrun** (the modern launcher that replaced `torch.distributed.launch`) sets `RANK`, `LOCAL_RANK`, `WORLD_SIZE`, `MASTER_ADDR`, and `MASTER_PORT` before your script starts. Your script only needs to read them.

### DDP: replicate and all-reduce

DistributedDataParallel wraps an `nn.Module`. At construction time it:
1. Broadcasts the model's parameters from rank 0 to all other ranks so every worker starts from identical weights.
2. Registers backward hooks on every parameter.

During the backward pass those hooks fire as each gradient becomes ready. DDP collects gradients into fixed-size **buckets** (default 25 MB) and launches an asynchronous `all-reduce` on each bucket as it fills. `all-reduce` computes the mean gradient across all ranks and writes the result back to every rank simultaneously. By the time the backward pass finishes, every worker has exactly the same averaged gradients, so one optimizer step on each worker keeps all replicas in lock-step — no explicit sync needed after that.

The bucket strategy is what makes DDP fast: while the backward pass is still computing gradients for layer N, the gradients from layers N+1 and beyond are already being averaged over the network. Compute and communication overlap.

```mermaid
sequenceDiagram
    participant R0 as Rank 0
    participant R1 as Rank 1
    participant NCCL as NCCL all-reduce

    R0->>R1: broadcast initial weights
    Note over R0,R1: DDP construction — every rank starts identical
    R0->>R0: forward + backward on its data shard
    R1->>R1: forward + backward on its data shard
    R0->>NCCL: gradient bucket ready
    R1->>NCCL: gradient bucket ready
    NCCL-->>R0: averaged gradients
    NCCL-->>R1: averaged gradients
    R0->>R0: optimizer.step()
    R1->>R1: optimizer.step()
```

*Every rank ends the step with identical averaged gradients, so identical optimizer steps keep the replicas in lock-step with no extra sync.*

After wrapping with DDP, you access your underlying module as `ddp_model.module` (for saving checkpoints, for example).

### DistributedSampler: non-overlapping data splits

With N workers you want each worker to see a different N-th of the dataset per epoch, and you want no sample to be counted twice or skipped. `DistributedSampler` does this automatically: given `num_replicas=world_size` and `rank=rank`, it computes an index subset for each process. Two rules to remember:
- Pass `shuffle=False` to the `DataLoader` when using `DistributedSampler`; put your shuffle logic in the sampler itself.
- Call `sampler.set_epoch(epoch)` at the start of each epoch. Without this, every epoch gets the same shuffled order (the sampler seeds from `epoch`, which defaults to 0).

### FSDP2: shard everything

FSDP2 (available as `torch.distributed.fsdp.fully_shard` since PyTorch 2.x, stable in 2.4+) uses **DTensor** — a distributed tensor abstraction — to shard each parameter on dimension 0 across data-parallel workers. Where FSDP1 flattened and concatenated groups of parameters into a single flat buffer, FSDP2 shards on a per-parameter basis, which makes frozen-parameter scenarios and sharded state dicts much cleaner.

What gets sharded:
- **Parameters** — each rank holds 1/world_size of each weight tensor.
- **Gradients** — only the local shard is kept after the backward pass.
- **Optimizer states** — momentum buffers, second-moment estimates, etc., are also sharded.

Before a forward pass, FSDP2 inserts pre-forward hooks that **all-gather** the full parameter tensors from all shards and temporarily assemble the full weight on each rank. The forward runs normally. Immediately after, the unsharded copy is freed — you're back to holding only your shard. The same gather-and-free cycle happens at the start of the backward pass. After the backward pass, gradients are reduced and re-sharded. Then the optimizer step runs on the local shard only.

The memory cost of FSDP2 at peak (during forward/backward) is approximately 1/world_size of parameter memory for the held shards, plus the full parameter memory temporarily during the all-gather window. In practice, with careful prefetching you can overlap the all-gather for the next layer with the compute of the current one, keeping peak memory well below the full-model cost.

The FSDP1 `FullyShardedDataParallel` class is deprecated as of PyTorch 2.11. New code should use `fully_shard` from `torch.distributed.fsdp`.

### When DDP, when FSDP2

| Situation | Strategy |
|---|---|
| Model fits on one GPU with margin for activations + optimizer state | DDP — simpler code, lower overhead |
| Model barely fits on one GPU but optimizer state tips it over | FSDP2 — shard optimizer state only (wrapping only the outermost module is an option) |
| Model does not fit on one GPU at all | FSDP2 — shard params, grads, and optimizer state across all ranks |
| Frozen parameters (PEFT / LoRA) | FSDP2 preferred — per-parameter sharding handles frozen tensors cleanly |
| Debugging / quick prototype | DDP — easier to reason about |

---

## The workflow (copy this)

**Goal:** a single script that runs correctly on 1 GPU and on N GPUs without modification, launched with `torchrun`.

### 1. Scaffold the distributed boilerplate

```python
# train_ddp.py
import os
import torch
import torch.distributed as dist
from torch.nn.parallel import DistributedDataParallel as DDP
from torch.utils.data import DataLoader, DistributedSampler

def setup():
    # torchrun sets these; init_process_group reads them via "env://"
    dist.init_process_group(backend="nccl")
    torch.cuda.set_device(int(os.environ["LOCAL_RANK"]))

def cleanup():
    dist.destroy_process_group()

def is_main():
    return dist.get_rank() == 0
```

Key points:
- `backend="nccl"` for GPU training; falls back to `"gloo"` if you test on CPU.
- `torch.cuda.set_device(LOCAL_RANK)` is mandatory — each process must own exactly one GPU.
- `is_main()` returns `True` only on rank 0. Use it to gate logging, checkpointing, and any one-time I/O.

### 2. Build the model and wrap with DDP

```python
def build_model():
    local_rank = int(os.environ["LOCAL_RANK"])
    device = torch.device(f"cuda:{local_rank}")

    model = MyModel().to(device)
    ddp_model = DDP(model, device_ids=[local_rank])
    return ddp_model, device
```

DDP broadcasts rank-0 weights to all other ranks at construction time — you do not need to do this manually.

### 3. Build the DataLoader with DistributedSampler

```python
def build_loader(dataset, batch_size):
    sampler = DistributedSampler(
        dataset,
        num_replicas=dist.get_world_size(),
        rank=dist.get_rank(),
        shuffle=True,
        seed=42,
    )
    return DataLoader(
        dataset,
        batch_size=batch_size,
        sampler=sampler,
        shuffle=False,        # DistributedSampler owns shuffling
        num_workers=4,
        pin_memory=True,
    ), sampler
```

### 4. Write the training loop

```python
def train(model, loader, sampler, optimizer, epochs, device):
    for epoch in range(epochs):
        sampler.set_epoch(epoch)          # shuffles differently each epoch

        model.train()
        for batch_idx, (x, y) in enumerate(loader):
            x, y = x.to(device), y.to(device)

            optimizer.zero_grad()
            logits = model(x)
            loss = torch.nn.functional.cross_entropy(logits, y)
            loss.backward()               # all-reduce happens here, async per bucket
            optimizer.step()

        # Only log from rank 0 to avoid duplicated output
        if is_main():
            print(f"Epoch {epoch} | loss {loss.item():.4f}")
```

`loss.backward()` is where the magic is silent: DDP's hooks fire, fill buckets, launch all-reduce operations, and by the time `optimizer.step()` is called every rank has averaged gradients. You write nothing extra.

### 5. Save checkpoints from rank 0 only

```python
def save_checkpoint(ddp_model, optimizer, epoch, path):
    if is_main():
        torch.save({
            "epoch": epoch,
            "model": ddp_model.module.state_dict(),   # .module strips DDP wrapper
            "optimizer": optimizer.state_dict(),
        }, path)
    # Barrier so other ranks don't read a partially-written file
    dist.barrier()
```

Always use `ddp_model.module.state_dict()`, not `ddp_model.state_dict()`. The latter works but includes DDP's internal prefix which makes loading awkward.

`dist.barrier()` after the save ensures all ranks wait before any of them proceed to load (if a resume is happening in the same run).

### 6. Wire it all together and launch

```python
def main():
    setup()
    local_rank = int(os.environ["LOCAL_RANK"])
    device = torch.device(f"cuda:{local_rank}")

    dataset = MyDataset(...)
    loader, sampler = build_loader(dataset, batch_size=32)

    ddp_model, device = build_model()
    optimizer = torch.optim.AdamW(ddp_model.parameters(), lr=3e-4)

    train(ddp_model, loader, sampler, optimizer, epochs=10, device=device)
    cleanup()

if __name__ == "__main__":
    main()
```

**Launch command — single node, 4 GPUs:**
```bash
torchrun --standalone --nproc_per_node=4 train_ddp.py
```

**Multi-node (2 nodes, 4 GPUs each):**
```bash
# On node 0 (the rendezvous host):
torchrun \
  --nnodes=2 \
  --nproc_per_node=4 \
  --node_rank=0 \
  --master_addr=<node0_ip> \
  --master_port=29500 \
  train_ddp.py

# On node 1:
torchrun \
  --nnodes=2 \
  --nproc_per_node=4 \
  --node_rank=1 \
  --master_addr=<node0_ip> \
  --master_port=29500 \
  train_ddp.py
```

`--standalone` is a shorthand for single-node runs that sets master_addr and master_port automatically.

---

## Produce the artifact

Here is the complete skeleton for a DDP training script. Fill in `MyModel`, `MyDataset`, and hyperparameters.

```python
# train_ddp.py — complete DDP skeleton

import os
import torch
import torch.distributed as dist
from torch.nn.parallel import DistributedDataParallel as DDP
from torch.utils.data import DataLoader, DistributedSampler
from torch import nn


# ── Distributed helpers ─────────────────────────────────────────────────────

def setup():
    dist.init_process_group(backend="nccl")
    torch.cuda.set_device(int(os.environ["LOCAL_RANK"]))

def cleanup():
    dist.destroy_process_group()

def rank():
    return dist.get_rank()

def world_size():
    return dist.get_world_size()

def is_main():
    return rank() == 0


# ── Model ────────────────────────────────────────────────────────────────────

class MyModel(nn.Module):
    def __init__(self):
        super().__init__()
        self.net = nn.Sequential(
            nn.Linear(784, 256),
            nn.ReLU(),
            nn.Linear(256, 10),
        )

    def forward(self, x):
        return self.net(x)


# ── Data ─────────────────────────────────────────────────────────────────────

def build_loader(dataset, batch_size, seed=42):
    sampler = DistributedSampler(
        dataset,
        num_replicas=world_size(),
        rank=rank(),
        shuffle=True,
        seed=seed,
    )
    loader = DataLoader(
        dataset,
        batch_size=batch_size,
        sampler=sampler,
        shuffle=False,
        num_workers=4,
        pin_memory=True,
    )
    return loader, sampler


# ── Training loop ────────────────────────────────────────────────────────────

def train_one_epoch(model, loader, sampler, optimizer, epoch, device):
    sampler.set_epoch(epoch)
    model.train()
    total_loss = torch.tensor(0.0, device=device)

    for x, y in loader:
        x, y = x.to(device), y.to(device)
        optimizer.zero_grad()
        loss = nn.functional.cross_entropy(model(x), y)
        loss.backward()
        optimizer.step()
        total_loss += loss.detach()

    # Average loss across ranks for accurate reporting
    dist.all_reduce(total_loss, op=dist.ReduceOp.AVG)
    return total_loss.item()


# ── Checkpointing ────────────────────────────────────────────────────────────

def save_checkpoint(ddp_model, optimizer, epoch, path):
    if is_main():
        torch.save({
            "epoch": epoch,
            "model": ddp_model.module.state_dict(),
            "optimizer": optimizer.state_dict(),
        }, path)
    dist.barrier()


# ── Main ─────────────────────────────────────────────────────────────────────

def main():
    setup()
    local_rank = int(os.environ["LOCAL_RANK"])
    device = torch.device(f"cuda:{local_rank}")

    # --- Replace with your real dataset ---
    from torch.utils.data import TensorDataset
    dummy_x = torch.randn(2048, 784)
    dummy_y = torch.randint(0, 10, (2048,))
    dataset = TensorDataset(dummy_x, dummy_y)
    # --------------------------------------

    loader, sampler = build_loader(dataset, batch_size=64)

    model = MyModel().to(device)
    ddp_model = DDP(model, device_ids=[local_rank])
    optimizer = torch.optim.AdamW(ddp_model.parameters(), lr=3e-4)

    for epoch in range(5):
        avg_loss = train_one_epoch(ddp_model, loader, sampler, optimizer, epoch, device)
        if is_main():
            print(f"[epoch {epoch}] avg_loss={avg_loss:.4f}")
        save_checkpoint(ddp_model, optimizer, epoch, f"ckpt_epoch{epoch}.pt")

    cleanup()


if __name__ == "__main__":
    main()
```

**Launch:**
```bash
torchrun --standalone --nproc_per_node=4 train_ddp.py
```

### Extending to FSDP2

When the model no longer fits a single GPU, replace the DDP wrap with `fully_shard`:

```python
from torch.distributed.fsdp import fully_shard

# Build model on CPU first (avoids allocating a full copy on each GPU)
model = MyLargeModel()

# Optionally wrap submodules first for finer-grained sharding
for layer in model.transformer_layers:
    fully_shard(layer)

# Then wrap the root
fully_shard(model)

model = model.to(device)
optimizer = torch.optim.AdamW(model.parameters(), lr=1e-4)
```

The forward, backward, and optimizer step calls look identical to single-GPU code. FSDP2's hooks handle all-gather and reduce-scatter automatically.

For saving FSDP2 checkpoints, use the distributed state dict API to collect a consistent view:

```python
from torch.distributed.fsdp import (
    FullStateDictConfig,
    StateDictType,
    FullyShardedDataParallel as FSDP,
)
# Check current docs for the FSDP2 / fully_shard checkpoint API —
# it evolves quickly and differs from FSDP1.
```

Because the checkpoint API for `fully_shard` is still maturing rapidly, always consult the current PyTorch docs (`docs.pytorch.org`) for the exact state dict collection pattern.

---

## Pitfalls

### 1. Forgetting `sampler.set_epoch(epoch)`

**What happens:** The sampler seeds its shuffle from the epoch number. If you never update it, every epoch sees the same permutation — effectively no shuffling over training time. Models trained this way can overfit to early-epoch ordering patterns.

**Fix:** Always call `sampler.set_epoch(epoch)` as the very first line of your epoch loop, before iterating the loader.

---

### 2. Logging or printing from every rank

**What happens:** Every rank prints, and you see the same line four or eight times, interleaved and garbled.

**Fix:** Gate all logging, tqdm bars, and `print` calls with `if is_main():`. For loss reporting, first all-reduce the loss tensor across ranks (using `dist.all_reduce(..., op=dist.ReduceOp.AVG)`) so rank 0's logged value represents the true average, not just its local batch.

---

### 3. Saving checkpoints from all ranks

**What happens:** All ranks race to write `checkpoint.pt` simultaneously. The file is corrupted or multiple files clobber each other.

**Fix:** Guard the `torch.save` call with `if is_main():`, then call `dist.barrier()` so other ranks don't proceed until the file is safely written.

---

### 4. Using `ddp_model.state_dict()` instead of `ddp_model.module.state_dict()`

**What happens:** The saved keys are prefixed with `module.` (e.g., `module.net.0.weight`). When you load into a plain `nn.Module` later, the keys don't match and `load_state_dict` raises errors or silently misses keys.

**Fix:** Always save `ddp_model.module.state_dict()`. When loading for inference, construct the unwrapped model and load directly.

---

### 5. `shuffle=True` in DataLoader alongside DistributedSampler

**What happens:** DataLoader's own shuffle overrides the sampler's ordering, or raises an error depending on PyTorch version.

**Fix:** Set `shuffle=False` in `DataLoader` whenever you pass a `sampler`. All shuffling responsibility belongs to the sampler.

---

### 6. Calling `dist.init_process_group` before `torch.cuda.set_device`

**What happens:** NCCL may choose an unexpected GPU or fail initialization on multi-GPU nodes.

**Fix:** Call `torch.cuda.set_device(LOCAL_RANK)` immediately after `init_process_group`. Some engineers do it first; either order is safe as long as both happen before any CUDA allocations.

---

### 7. Batch size semantics under DDP

**What happens:** You double the number of GPUs and get doubled throughput, but the effective batch size also doubled because each GPU is processing its full per-rank batch. If you had batch_size=64 on 1 GPU you now have an effective batch of 256 on 4 GPUs. The loss landscape changes because gradient averaging over a bigger batch has different statistical properties.

**Fix:** Decide your effective batch size first, then set `batch_size = effective_batch // world_size` per rank. If you scale up GPUs, scale up learning rate proportionally (the linear scaling rule is a common heuristic, though its validity depends on your specific model and optimizer; check recent literature).

---

### 8. `find_unused_parameters=True` kills performance

**What happens:** DDP's default assumes all parameters produce gradients during every backward pass (any that don't causes a hang). If your model has branches that don't always fire, you must pass `find_unused_parameters=True` — but this adds a traversal of the computation graph after each backward, which is expensive.

**Fix:** Restructure the model to avoid conditional paths when possible. If unavoidable, set `find_unused_parameters=True` and accept the cost. You can also pass `static_graph=True` if your model graph is literally identical every iteration — this disables the dynamic detection entirely for a performance boost.

---

### 9. Forgetting `dist.barrier()` at synchronization points

**What happens:** If rank 0 writes a file and rank 1 tries to read it before the write finishes, you get a race. If rank 0 does an expensive download and others proceed to training, data may be missing.

**Fix:** Explicitly insert `dist.barrier()` before any action that requires all ranks to be in sync: after checkpoint writes, after one-time data downloads, before evaluation.

---

### 10. FSDP2 and stateful optimizers initialized before `fully_shard`

**What happens:** If you construct your optimizer before calling `fully_shard`, the optimizer holds references to the original unsharded parameters. After sharding, the optimizer's parameter references are stale.

**Fix:** Always call `fully_shard(model)` before constructing the optimizer. The optimizer then receives DTensor parameters and correctly operates on shards.

---

## Terms used

**Process group** — the collective of processes registered with `torch.distributed`. All collective operations (all-reduce, broadcast, barrier, all-gather) happen within a process group. Multiple independent groups can coexist.

**rank** — the globally unique integer ID of a process within a process group (0-indexed).

**world_size** — total number of processes in the default process group.

**local_rank** — the rank of a process within its machine. On a 4-GPU node, local ranks are 0–3. Typically maps 1:1 to a GPU index.

**torchrun** — the modern launcher for distributed PyTorch scripts (replaces `torch.distributed.launch`). Sets environment variables (RANK, LOCAL_RANK, WORLD_SIZE, MASTER_ADDR, MASTER_PORT) and manages process lifecycle. Use `--standalone` for single-node runs.

**nccl** — NVIDIA Collective Communications Library. The standard backend for GPU-to-GPU communication in PyTorch distributed. Optimized for NVLink and PCIe.

**gloo** — CPU-based collective communication backend. Useful for debugging or non-CUDA environments.

**all-reduce** — a collective operation where every process contributes a tensor, an operation (usually sum or average) is applied element-wise across all contributions, and the result is distributed back to every process. DDP uses all-reduce to average gradients.

**DistributedSampler** — a PyTorch sampler that partitions a dataset's indices across `num_replicas` processes so each process sees a non-overlapping subset. Requires `set_epoch(epoch)` for correct shuffling.

**gradient bucket** — DDP groups parameters into fixed-size buckets (configurable via `bucket_cap_mb`, default 25 MB). An all-reduce is launched per bucket as soon as all its gradients are ready, overlapping communication with the remainder of the backward pass.

**DistributedDataParallel (DDP)** — `torch.nn.parallel.DistributedDataParallel`. Wraps an nn.Module, replicates it across all ranks, and averages gradients via all-reduce after each backward pass. Each rank holds the full model.

**FSDP2** — Fully Sharded Data Parallel v2, accessed via `torch.distributed.fsdp.fully_shard`. Shards parameters, gradients, and optimizer states across data-parallel workers using DTensor. Parameters are all-gathered just before use and immediately freed after.

**DTensor** — `torch.distributed.tensor.DTensor`. A distributed tensor abstraction that tracks how a tensor is sharded across a device mesh. FSDP2 uses it to represent sharded model parameters natively.

**all-gather** — a collective operation where each process contributes a shard and all processes receive the full concatenated result. FSDP2 uses all-gather to reconstruct full parameter tensors before forward and backward passes.

**reduce-scatter** — the inverse of all-gather: each process contributes a full tensor, reduction (usually sum) is applied, and each process receives only its corresponding shard of the result. FSDP2 uses reduce-scatter during the backward pass to reduce and re-shard gradients.

**device mesh** — a logical N-dimensional arrangement of devices used by DTensor and FSDP2 to describe how tensors are distributed. For simple data parallelism, the mesh is 1D with one dimension for the data-parallel workers.

**`ddp_model.module`** — the attribute on a DDP-wrapped model that gives access to the underlying unwrapped nn.Module. Required for checkpoint saving and any code that must interact with the raw model.

**`static_graph`** — a DDP constructor flag (`static_graph=True`) that tells DDP the computation graph will be identical on every iteration, enabling optimizations that skip dynamic graph analysis.

**`find_unused_parameters`** — a DDP constructor flag (`find_unused_parameters=True`) that instructs DDP to traverse the computation graph after each backward pass to detect parameters with no gradient. Necessary for models with conditional branches; expensive at scale.

---

## Going deeper

- **PyTorch official DDP tutorial**: `docs.pytorch.org/tutorials/intermediate/ddp_tutorial.html` — the canonical walkthrough, kept up to date with each release.
- **FSDP2 getting-started tutorial**: `docs.pytorch.org/tutorials/intermediate/FSDP_tutorial.html` — covers `fully_shard`, device mesh construction, and checkpoint APIs.
- **DDP notes** (`docs.pytorch.org/docs/stable/notes/ddp.html`): deep-dives into the bucket algorithm, the constructor options, and performance tuning.
- **DTensor docs** (`docs.pytorch.org/docs/stable/distributed.tensor.html`): understand the sharding primitives underlying FSDP2.
- **Torch Titan / torchtitan**: Meta's research training framework is a reference implementation of FSDP2 at scale. Worth reading for production patterns.
- **torch.compile + DDP/FSDP2**: compilation (L10) interacts with distributed wrappers — `torch.compile` can be applied after DDP/FSDP2 wrapping for further speed gains.

The next rung, L10 (Compilation, Inference, and Deployment), closes the loop from research to production: `torch.compile` to speed up the training and inference graphs, `torch.export` to produce portable representations, and the deployment targets (TorchServe, AOTInductor, ExecuTorch) for serving. The distributed skills from this lesson compose directly: you compile a DDP or FSDP2-wrapped model the same way you compile a single-GPU model.
