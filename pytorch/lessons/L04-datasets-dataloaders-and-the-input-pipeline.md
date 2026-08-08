# Datasets, DataLoaders, and the Input Pipeline
> **Feed the beast**: build a data pipeline that keeps the GPU busy instead of starving it.

**Tier:** Novice  ·  **Lesson handle:** Write a custom `Dataset` for a folder of labeled examples with a transform pipeline and a custom `collate_fn` for variable-length inputs, then wire a `DataLoader` with `num_workers>0` and `pin_memory=True` and confirm batches arrive correctly shaped on the GPU.

---

## Intuition

Imagine a sushi restaurant. The chef (your GPU) can plate twenty pieces per minute. The problem is the fish arrives from the dock on foot — one fish at a time, delivered personally by a single messenger. The chef finishes a plate, looks up, and waits. Waits. Finally the next fish arrives. The chef plates it in two seconds and waits again. The bottleneck is not the chef; it is the messenger.

PyTorch's `Dataset` and `DataLoader` are the restaurant's supply chain. The `Dataset` is the dock — it knows where each fish lives and how to retrieve one when asked. The `DataLoader` is the courier network. It dispatches multiple messengers (`num_workers`) in parallel so fish arrive in batches just as the chef finishes the previous one. `pin_memory=True` is the refrigerated conveyor belt that speeds up the last meter from the kitchen counter to the chef's hands.

Get the supply chain right and the GPU runs at near-100% utilization. Get it wrong and a $10,000 GPU sits idle 70% of the time waiting for data.

---

## What's actually happening

### The two kinds of Dataset

PyTorch's `torch.utils.data` module defines two abstract base classes.

**Map-style Dataset** — The common case. You subclass `torch.utils.data.Dataset` and implement exactly two methods:

- `__len__(self) -> int` — how many items exist
- `__getitem__(self, idx: int) -> Any` — return the item at position `idx`

The DataLoader treats this like a random-access array: it asks for index 42, you return sample 42. This lets the loader shuffle freely, split into train/val, and assign chunks to different worker processes without coordination.

**IterableDataset** — Used when random access is impossible: live sensor streams, database cursors, infinite generators, sharded files too large to index. You subclass `torch.utils.data.IterableDataset` and implement `__iter__`. There is no `__len__` by default. Shuffling must happen inside your iterator because the loader cannot index individual items. Parallel workers each get their own copy of the iterator, so you must manually shard the stream per worker (via `torch.utils.data.get_worker_info()`) to avoid duplicating data.

This lesson focuses on map-style, which covers the overwhelming majority of real workloads.

### The DataLoader's job

`DataLoader` wraps a `Dataset` and turns it into an iterable of *batches*. On each iteration it:

1. Draws a list of indices (either sequentially, shuffled, or via a custom `Sampler`)
2. Calls `dataset[i]` for each index — possibly in parallel worker processes
3. Passes the resulting list of samples through `collate_fn` to assemble them into tensors
4. Optionally copies those tensors to pinned (page-locked) memory
5. Yields the batch to your training loop

Each step is configurable. Understanding which knob controls which step is the whole lesson.

```mermaid
sequenceDiagram
    participant Main as Training Loop
    participant DL as DataLoader
    participant W as Worker Process
    participant GPU as GPU

    Main->>DL: request next batch
    DL->>W: dispatch indices
    W->>W: call __getitem__, run transform
    W-->>DL: return samples
    DL->>DL: collate_fn assembles batch
    DL-->>Main: yield batch (pinned memory)
    Main->>GPU: to(device, non_blocking=True)
    Note over W,GPU: worker prefetches the next batch while the GPU computes on this one
```

*With `num_workers > 0`, the worker's fetch-and-transform overlaps the GPU's compute on the previous batch — that overlap is the entire point.*

### Workers and multiprocessing

With `num_workers=0` (the default), all data loading happens in the same process as your training loop, sequentially. While the GPU runs backward pass on batch N, your process is single-threadedly loading batch N+1. Those two tasks cannot overlap.

With `num_workers > 0`, the DataLoader spawns that many worker processes at construction time. Each worker maintains its own copy of the `Dataset` object. The main process dispatches indices to workers through a queue; workers call `__getitem__`, run the transform, and push the result back. The main process assembles batches from completed results.

**Platform difference that bites Windows users.** On Linux/macOS, workers are forked (copy-on-write, fast startup, shared memory). On Windows, workers are spawned (a fresh Python interpreter starts from scratch, imports your whole script, then connects). This means:

- On Windows, the `if __name__ == "__main__":` guard is mandatory. Without it, each worker re-executes the top-level script, which launches more workers, which launch more workers — infinite recursion and a crash.
- Windows worker startup time can be significant when `num_workers` is large. Start with 2–4 workers and measure; you may hit diminishing returns faster than on Linux.
- You can set `multiprocessing_context="spawn"` explicitly on Linux if you need spawn semantics (e.g., for CUDA in workers), though the default fork is usually faster there.

### Pinned memory

Normal CPU tensors live in pageable RAM — the OS can move them to disk (swap) any time it likes. Copying a pageable tensor to the GPU requires the CUDA driver to first copy it to a temporary pinned buffer, then DMA it across PCIe.

When `pin_memory=True`, the DataLoader allocates tensors directly in page-locked (pinned) RAM, which cannot be swapped. The GPU can then DMA from this memory directly, skipping the intermediate copy. The result is faster host-to-device transfers and, crucially, the ability to use `non_blocking=True` when calling `.to(device)` — this lets the transfer overlap with computation on the GPU.

The cost: pinned memory is a finite OS resource. Allocating too much of it degrades overall system performance. In practice, `pin_memory=True` is almost always the right choice when training on a CUDA GPU; leave it off for CPU-only training or when loading to `mps` (Apple Silicon).

### Collating

Your `__getitem__` returns one sample — maybe a dict with a tensor and an integer label. The DataLoader collects `batch_size` of these into a list and passes it to `collate_fn`. The default collate function recursively stacks tensors of the same shape (`torch.stack`), and leaves non-tensor values as lists.

The default breaks the moment samples have different shapes — e.g., variable-length sequences, images of different sizes, point clouds with different numbers of points. Your `collate_fn` handles this: pad sequences to the max length in the batch, or pack them, or do whatever your model expects.

### Samplers

By default, `DataLoader` uses `SequentialSampler` (no shuffle) or `RandomSampler` (with `shuffle=True`). You can provide a custom `Sampler` for more exotic strategies: weighted sampling for class imbalance, distributed sampling for DDP (L09 will cover this), or curriculum sampling that presents hard examples more often as training progresses.

The `WeightedRandomSampler` in `torch.utils.data` handles the common class-imbalance case: you provide a weight per sample and it samples proportionally.

### Other DataLoader knobs

| Argument | Default | What it does |
|---|---|---|
| `batch_size` | 1 | Samples per batch |
| `shuffle` | False | Randomly reshuffle at each epoch (incompatible with custom sampler) |
| `num_workers` | 0 | Parallel worker processes |
| `collate_fn` | `default_collate` | Function to merge a list of samples into a batch |
| `pin_memory` | False | Allocate batches in pinned memory |
| `drop_last` | False | Drop the last incomplete batch |
| `prefetch_factor` | 2 (when workers > 0) | Batches each worker pre-loads in advance |
| `persistent_workers` | False | Keep workers alive between epochs |
| `timeout` | 0 | Seconds to wait for a worker batch before raising |

`persistent_workers=True` is worth enabling when worker startup is expensive (common on Windows and when `__init__` does heavy I/O). The workers stay alive between epochs instead of being destroyed and respawned.

`prefetch_factor` controls how many batches each worker queues up ahead of time. The default of 2 means 2 × `num_workers` batches are in flight at all times. Raising it can help when individual samples take variable time to load (e.g., decoding large images), at the cost of more RAM.

---

## The workflow (copy this)

1. **Lay out your data on disk.** A clean folder structure makes `__getitem__` straightforward. A common convention for classification:
   ```
   data/
     train/
       cat/  img001.jpg  img002.jpg ...
       dog/  img001.jpg  img002.jpg ...
     val/
       cat/  ...
       dog/  ...
   ```

2. **Write the Dataset.** Subclass `torch.utils.data.Dataset`. In `__init__`, build the index (e.g., walk the directory and record file paths + labels). In `__getitem__`, load one sample, apply the transform, and return it. Keep `__init__` fast — no heavy I/O there.

3. **Write transforms.** Use `torchvision.transforms.v2` (the modern API that handles images, bounding boxes, and masks uniformly). Compose them with `transforms.Compose([...])`. Separate train transforms (with augmentation) from val transforms (resize + normalize only).

4. **Write a custom `collate_fn` if needed.** If samples have variable-length dimensions, write a function that takes `list[sample]` and returns a batched tensor, padding as needed.

5. **Construct the DataLoader.** Pass the dataset, set `batch_size`, `shuffle=True` for train, `num_workers` (start with 2–4), `pin_memory=True` (CUDA only), and your `collate_fn` if you wrote one.

6. **Wrap with `if __name__ == "__main__":`** on Windows, or always — it is harmless on Linux.

7. **Smoke-test.** Iterate one batch and print shapes. Then time an epoch with and without workers to confirm speedup.

8. **Move batches to device.** In the training loop call `.to(device, non_blocking=True)` on each tensor after fetching from the loader.

---

## Produce the artifact

Below is the full, working implementation. It covers a folder of labeled text files (variable-length sequences) with a custom collate function that pads them.

```python
# dataset.py
import os
import torch
from torch.utils.data import Dataset, DataLoader
from torch.nn.utils.rnn import pad_sequence

# ------------------------------------------------------------------
# 1. Vocabulary (toy char-level tokenizer for illustration)
# ------------------------------------------------------------------
class CharVocab:
    def __init__(self):
        printable = "abcdefghijklmnopqrstuvwxyz "
        self.stoi = {ch: i + 1 for i, ch in enumerate(printable)}  # 0 = PAD
        self.pad_idx = 0

    def encode(self, text: str) -> torch.Tensor:
        ids = [self.stoi.get(ch, self.stoi[" "]) for ch in text.lower()]
        return torch.tensor(ids, dtype=torch.long)


# ------------------------------------------------------------------
# 2. Map-style Dataset
# ------------------------------------------------------------------
class TextFolderDataset(Dataset):
    """
    Expects:
        root/
            label_a/  file1.txt  file2.txt ...
            label_b/  file1.txt  file2.txt ...
    Returns dicts: {"input_ids": LongTensor[T], "label": int}
    """

    def __init__(self, root: str, vocab: CharVocab, transform=None):
        self.vocab = vocab
        self.transform = transform
        self.samples: list[tuple[str, int]] = []
        self.classes: list[str] = sorted(os.listdir(root))
        self.class_to_idx = {cls: i for i, cls in enumerate(self.classes)}

        # Build index in __init__ — fast, just records paths
        for cls in self.classes:
            cls_dir = os.path.join(root, cls)
            if not os.path.isdir(cls_dir):
                continue
            for fname in os.listdir(cls_dir):
                if fname.endswith(".txt"):
                    self.samples.append(
                        (os.path.join(cls_dir, fname), self.class_to_idx[cls])
                    )

    def __len__(self) -> int:
        return len(self.samples)

    def __getitem__(self, idx: int) -> dict:
        path, label = self.samples[idx]

        # Heavy I/O happens here, in the worker process, not in __init__
        with open(path, "r", encoding="utf-8") as f:
            text = f.read().strip()

        input_ids = self.vocab.encode(text)

        if self.transform is not None:
            input_ids = self.transform(input_ids)

        return {"input_ids": input_ids, "label": label}


# ------------------------------------------------------------------
# 3. Custom collate_fn for variable-length sequences
# ------------------------------------------------------------------
def pad_collate(batch: list[dict]) -> dict:
    """
    batch: list of dicts from __getitem__
    Returns:
        input_ids: LongTensor[B, T_max]  — padded to longest in batch
        lengths:   LongTensor[B]         — original lengths (useful for packing)
        labels:    LongTensor[B]
    """
    ids_list = [item["input_ids"] for item in batch]
    labels = torch.tensor([item["label"] for item in batch], dtype=torch.long)
    lengths = torch.tensor([t.shape[0] for t in ids_list], dtype=torch.long)

    # pad_sequence stacks [T1, T2, ...] → [T_max, B], then we transpose
    padded = pad_sequence(ids_list, batch_first=True, padding_value=0)
    # padded shape: [B, T_max]

    return {
        "input_ids": padded,   # [B, T_max]
        "lengths": lengths,    # [B]
        "labels": labels,      # [B]
    }


# ------------------------------------------------------------------
# 4. Wire the DataLoader
# ------------------------------------------------------------------
def make_loader(root: str, vocab: CharVocab, batch_size: int = 32,
                shuffle: bool = True, num_workers: int = 4) -> DataLoader:
    dataset = TextFolderDataset(root=root, vocab=vocab)
    return DataLoader(
        dataset,
        batch_size=batch_size,
        shuffle=shuffle,
        num_workers=num_workers,
        collate_fn=pad_collate,
        pin_memory=torch.cuda.is_available(),  # only useful with CUDA
        persistent_workers=(num_workers > 0),  # keep workers between epochs
        drop_last=False,
    )


# ------------------------------------------------------------------
# 5. Smoke-test — always guard with __name__ == "__main__" on Windows
# ------------------------------------------------------------------
if __name__ == "__main__":
    import tempfile, pathlib, random, string

    # ---- Create a tiny fake dataset on disk ----
    with tempfile.TemporaryDirectory() as tmpdir:
        for cls in ["positive", "negative"]:
            cls_dir = pathlib.Path(tmpdir) / cls
            cls_dir.mkdir()
            for i in range(20):
                length = random.randint(5, 50)
                text = "".join(random.choices(string.ascii_lowercase + " ", k=length))
                (cls_dir / f"{i}.txt").write_text(text)

        vocab = CharVocab()
        loader = make_loader(tmpdir, vocab, batch_size=8, shuffle=True, num_workers=2)

        device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
        print(f"Device: {device}")
        print(f"Batches per epoch: {len(loader)}")

        for batch in loader:
            ids = batch["input_ids"].to(device, non_blocking=True)
            labels = batch["labels"].to(device, non_blocking=True)
            lengths = batch["lengths"].to(device, non_blocking=True)

            print(f"input_ids shape : {ids.shape}")    # [B, T_max]
            print(f"labels shape    : {labels.shape}") # [B]
            print(f"lengths         : {lengths}")      # [B]
            break  # just check the first batch

        print("Smoke test passed.")
```

**What to verify after running:**

- `input_ids.shape` is `[batch_size, T_max]` where `T_max` is the longest sequence in the batch (not the whole dataset).
- `labels.shape` is `[batch_size]`.
- No `RuntimeError` about workers. On Windows, if you forget `if __name__ == "__main__":` you will get a confusing recursive-import error — the guard fixes it.
- If CUDA is available, tensors should report `device='cuda:0'` after the `.to()` call.

---

## Pitfalls

### Pitfall 1: Doing heavy work in `__init__`

```python
# BAD — reads all 50,000 images at startup
def __init__(self, root):
    self.images = [Image.open(p) for p in glob(root + "/**/*.jpg")]
```

`__init__` runs once per worker process. If you load data there, every worker loads the entire dataset into memory, multiplying RAM usage by `num_workers`. Keep `__init__` to building the *index* (list of paths and labels). Load the actual data in `__getitem__`.

### Pitfall 2: Forgetting `if __name__ == "__main__":`

On Windows, worker processes are spawned — they re-import your script. If the DataLoader construction is at module level, each worker spawns more workers, recursively. The fix is wrapping all training code in `if __name__ == "__main__":`. On Linux this is technically unnecessary (workers are forked), but it is still good practice.

### Pitfall 3: Returning non-tensor types that confuse `default_collate`

The default collate can handle `int`, `float`, numpy arrays, and tensors. It cannot handle irregular containers like lists of different-length tensors. Symptom: `RuntimeError: stack expects each tensor to be equal size`. Fix: write a `collate_fn` that pads or packs, or return tensors of the same shape from `__getitem__` (by truncating/padding per-sample).

### Pitfall 4: `pin_memory=True` on a non-CUDA device

On macOS with MPS or on CPU-only machines, `pin_memory=True` may raise a warning or silently have no effect. Guard it: `pin_memory=torch.cuda.is_available()`.

### Pitfall 5: Transforms with state that isn't picklable

Workers pickle the dataset to send to the child process. If your transform holds a file handle, a database connection, or a non-picklable random state, workers will crash at startup with a cryptic pickling error. Solutions: open resources lazily inside `__getitem__` rather than storing them in `__init__`, or use `multiprocessing_context="fork"` on Linux to sidestep pickling entirely.

### Pitfall 6: Shuffling an `IterableDataset` by shuffling the DataLoader

`shuffle=True` on a DataLoader backed by an IterableDataset raises `ValueError` — IterableDatasets do not support random access indexing, so the DataLoader cannot shuffle indices. Shuffling must happen inside your `__iter__` (e.g., maintain a buffer and shuffle it, or pre-shuffle file lists before streaming).

### Pitfall 7: Workers not speeding things up

More workers is not always faster. Each worker has startup cost (especially on Windows) and memory overhead. Profile first:

```python
import time

for num_workers in [0, 2, 4, 8]:
    loader = DataLoader(dataset, batch_size=64, num_workers=num_workers)
    start = time.time()
    for batch in loader:
        pass
    print(f"num_workers={num_workers}: {time.time() - start:.2f}s")
```

If `num_workers=4` is slower than `num_workers=2`, you have hit the overhead ceiling for your dataset's I/O pattern. For tiny in-memory datasets, `num_workers=0` is often fastest.

### Pitfall 8: Forgetting `.to(device)` after the loader

Data coming out of the DataLoader is always on CPU (even with `pin_memory=True`; pinned memory is still CPU memory). You must explicitly move it to the device in your training loop. Use `non_blocking=True` to allow the transfer to overlap with GPU computation:

```python
inputs = batch["input_ids"].to(device, non_blocking=True)
labels = batch["labels"].to(device, non_blocking=True)
```

### Pitfall 9: `drop_last=False` with highly variable last batch

If your model uses batch statistics (BatchNorm) and the last batch is much smaller than the rest, training can become unstable or raise dimension errors. Set `drop_last=True` to discard the final incomplete batch. For small datasets where dropping a batch hurts, use `torch.nn.SyncBatchNorm` or switch to `LayerNorm`.

### Pitfall 10: Reusing a DataLoader iterator across epochs

Each `for batch in loader:` call creates a fresh iterator, re-shuffles (if `shuffle=True`), and re-dispatches workers. Do not manually call `iter(loader)` and cache it across epochs — you will not get re-shuffling and epoch boundaries will be wrong. Always use the DataLoader in a fresh `for` loop per epoch.

---

## Terms used

**`torch.utils.data.Dataset`** — Abstract base class for map-style datasets. Requires `__len__` and `__getitem__`.

**`torch.utils.data.IterableDataset`** — Abstract base class for stream-style datasets. Requires `__iter__`. No random access, no built-in shuffle.

**`torch.utils.data.DataLoader`** — The iterator that wraps a Dataset, draws indices via a Sampler, calls `__getitem__` (optionally in worker processes), and assembles batches via `collate_fn`.

**`collate_fn`** — A callable `(list[sample]) -> batch` that merges a list of individual samples into a batched tensor. The default handles uniform shapes; you write a custom one for variable-length inputs.

**`num_workers`** — Number of subprocess workers the DataLoader spawns for parallel data loading. `0` means single-process (synchronous).

**`pin_memory`** — When `True`, allocates batch tensors in page-locked (pinned) CPU RAM, enabling faster PCIe DMA transfers to GPU and allowing `non_blocking=True` device placement.

**`persistent_workers`** — When `True`, worker processes persist between epochs instead of being destroyed and respawned. Reduces per-epoch startup overhead.

**`prefetch_factor`** — How many batches each worker pre-loads into the queue ahead of consumption. Default is 2 when workers > 0.

**`drop_last`** — When `True`, the DataLoader discards the final batch if it is smaller than `batch_size`.

**Sampler** — Controls the order in which indices are drawn. `RandomSampler` (shuffle), `SequentialSampler` (no shuffle), `WeightedRandomSampler` (class rebalancing), `DistributedSampler` (DDP sharding).

**`torch.nn.utils.rnn.pad_sequence`** — Utility that takes a list of variable-length 1-D tensors and returns a 2-D padded tensor `[B, T_max]` (or `[T_max, B]` with `batch_first=False`).

**`non_blocking=True`** — Flag on `.to(device)` and `.cuda()` that issues the host-to-device copy asynchronously, allowing it to overlap with GPU computation. Only effective when the source tensor is in pinned memory.

**`get_worker_info()`** — Function available inside worker processes that returns info about the current worker (its id, total number of workers, the dataset copy). Used to manually shard an IterableDataset across workers.

**Map-style vs Iterable-style** — Map-style: random access by index, supports shuffle. Iterable-style: sequential stream, no random access, must shard manually in multi-worker settings.

**Spawn vs Fork** — Two multiprocessing start methods. Fork (Linux/macOS default) duplicates the parent process state cheaply. Spawn (Windows mandatory, Linux opt-in) starts a fresh interpreter and re-imports the script — requires the `__main__` guard and is slower to initialize.

---

## Going deeper

You now have the data side of training working. The next rung assembles the full loop: loss functions, optimizers, and learning rate schedulers that actually update the model's parameters.

A few topics to pursue beyond this lesson:

**torchvision.transforms.v2** — The modern transform API that handles images, bounding boxes, segmentation masks, and videos with a unified interface. It is the successor to `torchvision.transforms` (v1). See the official torchvision migration guide for the differences.

**WeightedRandomSampler** — When your classes are imbalanced (10,000 cats, 100 dogs), weighted sampling over-samples the minority class during training so the model sees a balanced distribution per batch.

**WebDataset / streaming formats** — For massive datasets (millions of images) that do not fit on a single disk, the `webdataset` library provides an IterableDataset over tar archives stored on S3 or GCS. It integrates with PyTorch DataLoader and supports shuffle buffers.

**NVIDIA DALI** — A GPU-accelerated data loading library that moves decode, augmentation, and normalization onto the GPU, removing the CPU from the hot path entirely. Worth investigating when the CPU is the bottleneck even with many workers.

**`torch.utils.data.random_split`** — Splits a Dataset into non-overlapping subsets (train/val/test) without copying data. Cleaner than manually indexing.

**Next rung (L05 — The Training Loop, Losses, and Optimizers):** You have data arriving in batches. L05 connects those batches to a model and a loss function, explains the contract between logits and cross-entropy (the source of one of the most common silent training bugs), and shows how to close the full training loop with an optimizer step.

---

*Sources consulted: [PyTorch 2.12 torch.utils.data docs](https://docs.pytorch.org/docs/2.12/data.html) · [Writing Custom Datasets tutorial](https://docs.pytorch.org/tutorials/beginner/data_loading_tutorial.html) · [Windows FAQ — PyTorch](https://docs.pytorch.org/docs/main/notes/windows.html) · [DataLoader spawn issue #153594](https://github.com/pytorch/pytorch/issues/153594)*
