# Tensors as the Substrate

> **Memory plus metadata**: A tensor is not magic — it is a typed, n-dimensional view into a flat block of memory, decorated with a shape, a stride, a dtype, and a device.

**Tier:** Beginner  ·  **Lesson handle:** Build a tiny image-normalization utility from scratch — load a batch of images into a tensor, reshape to (N, C, H, W), normalize per-channel using broadcasting (no Python loops), and convert to/from NumPy.

---

## Intuition

Imagine a long strip of graph paper. You write 24 numbers on it, one after another:

```
0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23
```

That strip is your **storage** — one flat, contiguous block of memory. Now imagine sliding a cardboard frame over it. The frame says: "read this strip as 2 rows and 12 columns." You haven't moved any numbers; you've only changed how the frame describes the strip. Slide a different frame: "2 batches, 3 channels, 2 rows, 2 columns." Same 24 numbers, completely different shape.

A PyTorch tensor is exactly this. The flat strip is a `Storage` object (a raw byte buffer managed by PyTorch). The cardboard frame is four numbers: `shape`, `stride`, `dtype`, and `device`. Everything you do with tensors — reshaping, transposing, slicing, broadcasting — is mostly a manipulation of the frame, not the strip. That's why so many operations are instantaneous and zero-copy.

This mental model will save you from dozens of bugs. When a reshape mysteriously fails, it's because the frame rules aren't satisfied for the current strip layout. When a `.numpy()` call errors, it's because the strip lives on a GPU, not CPU RAM. Once you see the strip and the frame separately, everything else clicks.

---

## What's Actually Happening

### The storage layer

Every tensor has a `storage()` — a one-dimensional array of raw bytes on a specific device. When you create a `(3, 4)` float32 tensor, PyTorch allocates `3 × 4 × 4 = 48` bytes on the target device (4 bytes per float32 element). All 12 elements sit in that contiguous block.

```python
import torch

x = torch.arange(12, dtype=torch.float32).reshape(3, 4)
print(x.storage())         # shows the 12 raw floats
print(x.storage_offset())  # 0 — tensor starts at byte 0 of storage
```

### Shape and stride

`shape` is `(3, 4)` — the logical dimensions. `stride` is `(4, 1)` — to move one step in dimension 0 (rows), skip 4 elements; to move one step in dimension 1 (columns), skip 1 element. This is standard row-major (C-style) layout.

```python
print(x.shape)   # torch.Size([3, 4])
print(x.stride()) # (4, 1)
```

Now transpose it:

```python
xt = x.T
print(xt.shape)   # torch.Size([4, 3])
print(xt.stride()) # (1, 4)
```

Same storage. Only the stride changed. That's why `.T` is free — no data movement. But now the tensor is **non-contiguous**: stride `(1, 4)` doesn't match the row-major expectation for a `(4, 3)` tensor. This matters when you call `.view()`.

### dtype

`dtype` encodes the element type. Common choices:

| dtype | Alias | Size | Typical use |
|---|---|---|---|
| `torch.float32` | `torch.float` | 4 bytes | Default for model weights |
| `torch.float16` | `torch.half` | 2 bytes | Half-precision GPU inference |
| `torch.bfloat16` | — | 2 bytes | Training stability on modern GPUs |
| `torch.int64` | `torch.long` | 8 bytes | Indices, class labels |
| `torch.uint8` | — | 1 byte | Raw image pixels from disk |
| `torch.bool` | — | 1 byte | Masks |

`float32` is the safe default. `bfloat16` has the same exponent range as `float32` (important for stability) but less mantissa precision — you'll encounter it in Lesson 6 (mixed precision).

### device

`torch.device` specifies where the storage lives: `"cpu"`, `"cuda"` (NVIDIA GPU), `"mps"` (Apple Silicon), or others. Tensors on different devices cannot be used in the same operation — PyTorch will error, not silently move data.

```python
cpu_t = torch.tensor([1.0, 2.0])          # lives in CPU RAM
gpu_t = cpu_t.to("cuda")                  # new tensor in GPU VRAM
cpu_t + gpu_t                             # RuntimeError: device mismatch
```

Check availability before assuming a device:

```python
device = "cuda" if torch.cuda.is_available() else "cpu"
# On Apple Silicon: "mps" if torch.backends.mps.is_available()
```

### Contiguity

A tensor is **contiguous** when its elements are laid out in memory in the same order you'd visit them by iterating from the outermost to the innermost dimension. The formula: for a tensor with shape `(s0, s1, ..., sn)`, it is contiguous if stride `i` equals the product of all sizes after it — `stride[i] = s[i+1] * s[i+2] * ... * s[n]`.

`.view()` requires contiguity; `.reshape()` tries to use a view, and if it can't, silently copies. When in doubt, call `.contiguous()` first — it copies if needed.

```python
xt = x.T                        # non-contiguous
# xt.view(12)                   # RuntimeError
xt.contiguous().view(12)        # works — made a fresh contiguous copy
xt.reshape(12)                  # also works — reshape handled the copy
```

### Broadcasting

Broadcasting is PyTorch's mechanism for performing binary operations on tensors with different (but compatible) shapes by expanding dimensions on the fly — without copying data.

**Rules (applied right-to-left on the shapes):**
1. If the tensors have different numbers of dimensions, prepend 1s to the shape of the smaller one.
2. Sizes along each dimension must be equal, or one of them must be 1. A size-1 dimension is "stretched" to match the other.
3. If neither of the above holds, it's an error.

```python
# Shape (4, 1) + Shape (1, 3) -> Shape (4, 3)
a = torch.tensor([[1], [2], [3], [4]])   # (4, 1)
b = torch.tensor([[10, 20, 30]])         # (1, 3)
print((a + b).shape)                     # torch.Size([4, 3])
```

No 4×3 intermediate array is allocated for `a` or `b` — the stride trick handles it.

---

## The Workflow (copy this)

This is the exact sequence you'll repeat whenever you handle tensor data.

**Step 1 — Create tensors**

```python
import torch
import numpy as np

# From a Python list (always copies data)
t = torch.tensor([1.0, 2.0, 3.0])

# From NumPy — shares memory if same dtype and on CPU
arr = np.array([1.0, 2.0, 3.0], dtype=np.float32)
t_shared = torch.from_numpy(arr)   # zero-copy, shared storage
t_copy   = torch.tensor(arr)       # always copies

# Factories
zeros = torch.zeros(3, 4)
ones  = torch.ones(3, 4)
rng   = torch.rand(3, 4)           # uniform [0, 1)
rng_n = torch.randn(3, 4)          # standard normal
seq   = torch.arange(12)           # 0..11
```

**Step 2 — Inspect attributes**

```python
print(t.shape)    # torch.Size([3])
print(t.dtype)    # torch.float32
print(t.device)   # device(type='cpu')
print(t.stride()) # (1,)
print(t.is_contiguous())  # True
```

**Step 3 — Reshape**

```python
x = torch.arange(24, dtype=torch.float32)
# Target: batch=2, channels=3, height=2, width=2
x = x.reshape(2, 3, 2, 2)   # (N, C, H, W)
print(x.shape)               # torch.Size([2, 3, 2, 2])
```

**Step 4 — Permute dimensions**

```python
# If incoming data is (N, H, W, C) — e.g., from PIL/OpenCV
x_hwc = torch.rand(2, 2, 2, 3)           # (N, H, W, C)
x_chw = x_hwc.permute(0, 3, 1, 2)        # (N, C, H, W)
print(x_chw.shape)                        # torch.Size([2, 3, 2, 2])
```

**Step 5 — Broadcast-normalize per channel**

```python
# mean and std are per-channel: shape (C,) -> need (1, C, 1, 1) to broadcast
mean = x_chw.mean(dim=(0, 2, 3))         # (C,)  = mean over N, H, W
std  = x_chw.std(dim=(0, 2, 3))          # (C,)

mean = mean.reshape(1, -1, 1, 1)         # (1, C, 1, 1)
std  = std.reshape(1, -1, 1, 1)          # (1, C, 1, 1)

normalized = (x_chw - mean) / (std + 1e-8)   # broadcasts over N, H, W
print(normalized.shape)                       # torch.Size([2, 3, 2, 2])
```

**Step 6 — Convert back to NumPy**

```python
# Must be: CPU, no grad, contiguous (or call .contiguous())
arr_out = normalized.detach().cpu().numpy()
print(type(arr_out))   # <class 'numpy.ndarray'>
print(arr_out.shape)   # (2, 3, 2, 2)
```

---

## Produce the Artifact

Here is a complete, self-contained image-normalization utility. Fill in the comments, then run it.

```python
"""
image_norm.py
-------------
Normalizes a batch of images (N, H, W, C) uint8 per-channel to float32
using only PyTorch broadcasting — no Python loops.
"""

import torch
import numpy as np


def load_fake_batch(n: int = 4, h: int = 32, w: int = 32, c: int = 3) -> np.ndarray:
    """Simulate loading N images from disk as uint8 numpy arrays (N, H, W, C)."""
    rng = np.random.default_rng(42)
    return rng.integers(0, 256, size=(n, h, w, c), dtype=np.uint8)


def normalize_batch(images_np: np.ndarray) -> torch.Tensor:
    """
    Given a numpy uint8 array of shape (N, H, W, C),
    return a float32 tensor of shape (N, C, H, W) normalized per channel.
    """
    # --- Step 1: bring into PyTorch, cast to float32, scale to [0, 1] ---
    # torch.from_numpy shares memory (no copy). Cast gives us a new tensor.
    t = torch.from_numpy(images_np).float() / 255.0   # (N, H, W, C), float32

    # --- Step 2: reorder to (N, C, H, W) — the PyTorch convention ---
    t = t.permute(0, 3, 1, 2).contiguous()             # (N, C, H, W)

    # --- Step 3: compute per-channel mean and std (over N, H, W) ---
    #   mean/std shape is (C,) after reducing dims 0, 2, 3
    mean = t.mean(dim=(0, 2, 3))    # (C,)
    std  = t.std(dim=(0, 2, 3))     # (C,)

    # --- Step 4: reshape for broadcasting: (1, C, 1, 1) ---
    mean = mean.reshape(1, -1, 1, 1)
    std  = std.reshape(1, -1, 1, 1)

    # --- Step 5: normalize — broadcasting handles N and spatial dims ---
    normalized = (t - mean) / (std + 1e-8)

    return normalized   # (N, C, H, W), float32


def tensor_to_numpy(t: torch.Tensor) -> np.ndarray:
    """
    Convert a CPU float32 tensor back to a numpy array.
    Detach from autograd graph, ensure CPU, then call .numpy().
    """
    return t.detach().cpu().numpy()


if __name__ == "__main__":
    images_np = load_fake_batch()
    print(f"Input  shape: {images_np.shape}, dtype: {images_np.dtype}")

    normed = normalize_batch(images_np)
    print(f"Output shape: {normed.shape}, dtype: {normed.dtype}")
    print(f"Channel means (should be ~0): {normed.mean(dim=(0,2,3)).tolist()}")
    print(f"Channel stds  (should be ~1): {normed.std(dim=(0,2,3)).tolist()}")

    back_to_numpy = tensor_to_numpy(normed)
    print(f"Back to numpy: {back_to_numpy.shape}, dtype: {back_to_numpy.dtype}")
```

**Expected output:**

```
Input  shape: (4, 32, 32, 3), dtype: uint8
Output shape: (4, 3, 32, 32), dtype: torch.float32
Channel means (should be ~0): [~0.0, ~0.0, ~0.0]
Channel stds  (should be ~1): [~1.0, ~1.0, ~1.0]
Back to numpy: (4, 3, 32, 32), dtype: float32
```

**Exercises to solidify:**

1. Add a `device` parameter. Move the tensor to `"cuda"` (or skip if unavailable). Show that `.numpy()` fails on a CUDA tensor and that `.cpu().numpy()` fixes it.
2. Replace `mean(dim=(0,2,3))` with hard-coded ImageNet means `[0.485, 0.456, 0.406]` and stds `[0.229, 0.224, 0.225]`. Reshape them manually and confirm the broadcast works.
3. Add an assertion that the input is `uint8` — practice writing defensive tensor code.

---

## Pitfalls

### 1. `view()` on a non-contiguous tensor

**Symptom:** `RuntimeError: view size is not compatible with input tensor's size and stride — use reshape or contiguous().view()`

**Cause:** You transposed, sliced, or permuted the tensor, making the stride non-standard. `.view()` requires the storage layout to match a logical traversal.

**Fix:** Call `.contiguous()` before `.view()`, or just use `.reshape()`.

```python
# Wrong
xt = x.T
xt.view(-1)         # RuntimeError

# Right
xt.contiguous().view(-1)    # explicit contiguous copy
xt.reshape(-1)              # reshape handles it
```

---

### 2. Shape mismatch in broadcasting: the "trailing dimension" trap

**Symptom:** `RuntimeError: The size of tensor a (3) must match the size of tensor b (4) at non-singleton dimension 1`

**Cause:** You intended to broadcast over channels but the singleton dimension is in the wrong position.

```python
mean = torch.tensor([0.485, 0.456, 0.406])   # shape (3,)
imgs = torch.rand(4, 3, 32, 32)              # shape (N, C, H, W)
imgs - mean          # ERROR: tries to broadcast (3,) against last dim=32, then fails on dim 1=3
```

**Fix:** Always reshape the stats tensor to match the target's rank, placing 1s everywhere you want broadcasting.

```python
mean = mean.reshape(1, 3, 1, 1)   # (1, C, 1, 1)
imgs - mean                        # broadcasts over N=4, H=32, W=32  ✓
```

---

### 3. Accidental copy vs. shared storage with NumPy

**Symptom:** You modify the NumPy array and expect the tensor to update (or vice versa), but it doesn't.

**Cause:** `torch.tensor(arr)` always copies. Only `torch.from_numpy(arr)` shares storage.

```python
arr = np.array([1.0, 2.0, 3.0], dtype=np.float32)
t_copy   = torch.tensor(arr)       # independent copy
t_shared = torch.from_numpy(arr)   # shares storage

arr[0] = 99.0
print(t_copy[0])    # 1.0  — unaffected
print(t_shared[0])  # 99.0 — shared!
```

**Fix:** Be deliberate. Use `from_numpy` when you want zero-copy and accept the coupling. Use `torch.tensor` when you want independence.

---

### 4. Integer tensors and division

**Symptom:** `(imgs / 255)` returns all zeros for a uint8 tensor.

**Cause:** Integer division. PyTorch performs integer division when both operands are integer types.

```python
t = torch.tensor([100, 200], dtype=torch.uint8)
t / 255     # tensor([0, 0], dtype=torch.uint8)  — integer div!
```

**Fix:** Cast first, then divide.

```python
t.float() / 255.0    # tensor([0.3922, 0.7843])  ✓
```

---

### 5. `.numpy()` fails on a CUDA or grad-tracked tensor

**Symptom:** `RuntimeError: can't convert a CUDA tensor to a numpy array` or `RuntimeError: Can't call numpy() on Tensor that requires grad`.

**Fix:** Chain `.detach().cpu().numpy()`. `.detach()` removes the autograd link (safe — it doesn't change the values). `.cpu()` moves data to CPU RAM. Only then can NumPy access it.

```python
t = some_model_output.detach().cpu().numpy()
```

---

### 6. Default dtype is float32 — not float64

Python floats are 64-bit, but `torch.tensor([1.0])` gives you float32, not float64. This is intentional — float64 is rarely needed in deep learning and wastes memory and compute.

```python
torch.tensor([1.0]).dtype          # torch.float32
torch.tensor([1.0], dtype=torch.float64).dtype   # torch.float64
```

If you mix NumPy float64 arrays with PyTorch, you may get unintended upcasts. Keep everything in float32 unless you have a specific reason.

---

### 7. `reshape` with `-1` only works when the total element count divides evenly

**Symptom:** `RuntimeError: shape '[-1, 5]' is invalid for input of size 12`

**Fix:** Verify that `total_elements % (product_of_known_dims) == 0` before reshaping.

---

## Terms Used

**Storage** — The raw byte buffer that backs a tensor. Multiple tensors can point to the same storage (views).

**Shape** — A tuple `(d0, d1, ..., dn)` giving the size of each dimension. Accessed via `.shape` or `.size()`.

**Stride** — A tuple `(s0, s1, ..., sn)` where `si` is the number of storage elements to skip when incrementing index `i` by 1. Defines how the 1D storage maps to the n-D logical layout.

**dtype** — The scalar element type (`torch.float32`, `torch.int64`, etc.). Controls memory cost per element and which operations are valid.

**device** — Where the storage lives (`"cpu"`, `"cuda"`, `"mps"`, etc.). Cross-device operations error at runtime.

**Contiguous** — A tensor is contiguous if its stride matches C-order (row-major) layout: stride equals the suffix-product of the shape. Non-contiguous tensors arise from transpose, permute, and non-unit-step slicing.

**View** — A tensor that shares the same underlying storage as another tensor but has a different shape/stride. Zero-copy. Requires the source to be contiguous (for `.view()`). 

**Broadcasting** — The rule by which PyTorch automatically expands size-1 dimensions to match an operation partner, applied right-to-left, without copying data.

**`torch.from_numpy`** — Creates a tensor sharing memory with a NumPy array. Changes to one affect the other. Only valid on CPU; array must be a supported dtype.

**`torch.tensor`** — Always copies data into a new tensor. Safe and predictable; the right default when you don't need shared storage.

**`permute`** — Reorders dimensions, returning a non-contiguous view. Use when converting between layout conventions (e.g., HWC → CHW).

**`reshape` vs `view`** — Both change shape; `reshape` is the safe default (copies if needed). `view` is explicit — it errors rather than silently copying, which can be useful as a correctness assertion.

**`contiguous()`** — Returns a new tensor with C-order memory layout. No-op if already contiguous; copies if not.

---

## Going Deeper

**Immediate experiments:**

- Run `python -c "import torch; x = torch.arange(24).reshape(2,3,4); print(x.stride(), x.T.stride())"` and stare at the strides until they make sense.
- Try slicing with a step: `x[::2]`. Check `.is_contiguous()`. Now you know why strided slicing can create non-contiguous tensors.
- Read the official [Broadcasting semantics](https://pytorch.org/docs/stable/notes/broadcasting.html) page — it has edge-case tables worth bookmarking.
- Read [Tensor Views](https://pytorch.org/docs/stable/tensor_view.html) for the full list of view-returning operations.

**What to study next:**

The next rung — **Autograd and the Computation Graph** — builds directly on tensors. Every tensor carries an optional `grad_fn` attribute pointing at the operation that created it. When you call `.backward()`, PyTorch walks those function pointers from output back to inputs, accumulating `.grad`. Now that you see tensors as memory + metadata, you'll see the graph as a second layer of metadata — pointers that record not where the data is, but how it was produced. That's the model the entire framework rests on.

---

*Lesson L01 of 10 — PyTorch Deep Learning study guide.*
