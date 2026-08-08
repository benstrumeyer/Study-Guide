# Autograd and the Computation Graph

> **PyTorch remembers every operation so it can undo them**: the framework builds a graph of your math on the fly, then walks it backward to give each parameter its gradient.

**Tier:** Beginner  ·  **Lesson handle:** Hand-implement gradient descent on a scalar function and then on a one-layer linear regression using only tensors + autograd (no `nn`, no optimizer): call `backward()`, read `.grad`, update weights manually, zero grads each step, and watch loss fall.

---

## Intuition

Imagine you are hiking down a foggy mountain. You cannot see the whole valley at once — you can only feel the slope under your feet right now. To find the lowest point (minimum loss), you take a small step in whatever downhill direction the ground tilts, then re-evaluate. That is gradient descent.

But how do you measure the tilt? If the mountain is defined by a mathematical function, you need its derivative. In deep learning, that function is a composition of hundreds of operations — matrix multiplies, activations, norms — and you need a derivative with respect to every single trainable parameter simultaneously.

PyTorch solves this with **reverse-mode automatic differentiation** (autograd). The key insight is simple: every time your code performs a math operation on a tensor that has `requires_grad=True`, PyTorch quietly records that operation in a **computation graph** — a directed acyclic graph of nodes (tensors) and edges (the functions that produced them). When you call `.backward()` on a scalar loss at the end, PyTorch walks this graph in reverse, applying the chain rule hop-by-hop, and deposits the resulting gradient into the `.grad` attribute of every leaf tensor.

The graph is built dynamically, operation by operation, as your Python code runs. There is no compile step, no declaration of a graph in advance. Write ordinary Python — loops, conditionals, anything — and the graph follows. This is what PyTorch means by **define-by-run** (also called eager mode).

---

## What's Actually Happening

### Tensors carry metadata

Every tensor has two autograd-relevant flags you can inspect:

- **`requires_grad`** — `True` means "I am a participant in gradient computation." Trainable parameters need this; data tensors usually do not.
- **`grad_fn`** — If the tensor was produced by an operation, this points to the `Function` object that produced it. If the tensor was created directly by the user and has `requires_grad=True`, `grad_fn` is `None` and `is_leaf` is `True`.

```python
import torch

# A leaf tensor — created by the user, requires grad
w = torch.tensor(2.0, requires_grad=True)
print(w.grad_fn)    # None  (it's a leaf)
print(w.is_leaf)    # True

# A non-leaf tensor — produced by an operation
y = w * 3
print(y.grad_fn)    # <MulBackward0 object>
print(y.is_leaf)    # False
```

### The graph as a chain of Function objects

Each `Function` object stored in `grad_fn` knows two things:

1. The **forward computation** it performed (e.g., multiplication).
2. The **backward rule** — its local derivative — so it knows how to pass gradient information back to the tensors that fed it.

When you write `loss = (pred - y_true) ** 2`, PyTorch does not store the expression as a string. It stores a linked chain: `loss.grad_fn` → `PowBackward0` → `SubBackward0` → (branches to pred's and y_true's histories). Each node holds references to the inputs it consumed (via `saved_tensors`) so it can compute its local Jacobian during the backward pass.

```mermaid
flowchart LR
    W["w (leaf, requires_grad=True)"] --> Mul["MulBackward0<br/>(w * x)"]
    X["x (leaf, no grad)"] --> Mul
    Mul --> Sub["SubBackward0<br/>(result - 6.0)"]
    Sub --> Pow["PowBackward0<br/>(result ** 2)"]
    Pow --> Loss["loss (scalar)"]
```

*The forward pass builds this DAG live, left to right; `.backward()` walks it right to left, applying the chain rule at each node.*

### Reverse-mode autodiff and the chain rule

The chain rule says: if `L = f(g(x))`, then `dL/dx = (dL/df) * (df/dg) * (dg/dx)`. Forward we composed functions; backward we multiply their local derivatives in reverse order.

Reverse mode is efficient when one scalar output (the loss) depends on many inputs (millions of parameters). PyTorch starts with `dL/dL = 1.0` and propagates backward through each `Function` node, accumulating `dL/d(input)` at every node. When a gradient arrives at a leaf tensor with `requires_grad=True`, it is added to that tensor's `.grad`.

The word "accumulates" is deliberate and important — see Pitfalls below.

### Leaf vs. non-leaf: where gradients live

After `.backward()`:

- **Leaf tensors** with `requires_grad=True` have their gradients stored in `.grad`. These are your parameters.
- **Non-leaf tensors** (intermediate results) do not retain `.grad` by default. You can call `.retain_grad()` on a non-leaf before the backward pass if you need to inspect it.

```python
w = torch.tensor(2.0, requires_grad=True)
x = torch.tensor(3.0)          # no requires_grad — pure data

loss = (w * x - 6.0) ** 2

# Peek at grad_fn chain before backward
print(loss.grad_fn)            # PowBackward0

loss.backward()
print(w.grad)                  # tensor(-0.) — correct: d/dw of (3w - 6)^2 at w=2 is 0
```

(At `w=2`: `3w - 6 = 0`, so `d/dw (3w-6)^2 = 2(3w-6)*3 = 0`. The minimum is right there.)

### The three grad modes

PyTorch has three modes that control whether operations are recorded in the graph:

| Mode | Recorded in graph? | Output tensors usable in later autograd ops? | Overhead |
|---|---|---|---|
| **Default (grad mode)** | Yes, if any input has `requires_grad=True` | Yes | Full |
| **`torch.no_grad()`** | No | Yes (they just won't have history) | Small saving |
| **`torch.inference_mode()`** | No | No — they are "inference tensors" | Largest saving |

`torch.no_grad()` is the classic choice for evaluation loops — you can still use the resulting tensors in subsequent operations that do track gradients if needed. `torch.inference_mode()` is stricter: tensors produced inside it are marked as inference tensors and cannot be used as inputs to autograd-tracked computations outside the context. This lets PyTorch skip even more bookkeeping (view tracking, version counter bumps), making it faster and lower-memory for pure inference.

Rule of thumb: use `torch.inference_mode()` for eval/inference where you will never need to differentiate through the outputs; use `torch.no_grad()` in training when you want to compute things without tracking (e.g., manually updating parameters) but still need those tensors to be "normal."

### `detach()`

`tensor.detach()` returns a new tensor that shares the same storage (no copy) but is severed from the computation graph. `requires_grad` is `False` on the result; it has no `grad_fn`. Changes to the detached tensor's values will affect the original memory, but autograd will not see them.

Use `detach()` when you need to take a tensor out of the graph for one-off purposes (e.g., logging a loss value, feeding it to a metric) without entering a full `no_grad` context.

---

## The Workflow (copy this)

This is the canonical autograd loop. Memorize this cycle — it is the skeleton of every training step.

```
1. Compute predictions (forward pass)
2. Compute loss (scalar)
3. Call loss.backward()        ← fills .grad on all leaves
4. Update parameters manually  ← use torch.no_grad() to avoid tracking the update
5. Zero gradients              ← optimizer.zero_grad() or w.grad.zero_() or w.grad = None
6. Repeat
```

In code that looks like:

```python
for step in range(num_steps):
    # 1 + 2: forward
    pred = X @ w + b
    loss = ((pred - y) ** 2).mean()

    # 3: backward
    loss.backward()

    # 4: parameter update — must not be tracked
    with torch.no_grad():
        w -= lr * w.grad
        b -= lr * b.grad

    # 5: zero grads AFTER the update
    w.grad.zero_()
    b.grad.zero_()
```

---

## Produce the Artifact

Work through both exercises below in a fresh Python file or notebook. No `torch.nn`, no `torch.optim` — just tensors and autograd.

### Exercise 1: Gradient descent on a scalar function

We will minimize `f(x) = x^4 - 4x^2 + x`. This has a local minimum near `x ≈ -1.3`. Starting from `x = 0`, gradient descent should find it.

```python
import torch

# Starting point
x = torch.tensor(0.0, requires_grad=True)

lr = 0.01
num_steps = 200

for step in range(num_steps):
    # Forward: compute f(x)
    f = x**4 - 4 * x**2 + x

    # Backward: compute df/dx
    f.backward()

    # Inspect gradient
    if step % 50 == 0:
        print(f"step {step:3d} | x={x.item():.4f} | f={f.item():.4f} | grad={x.grad.item():.4f}")

    # Update x (outside autograd tracking)
    with torch.no_grad():
        x -= lr * x.grad

    # Zero grad for next step
    x.grad.zero_()

print(f"\nFinal x: {x.item():.4f}")
# Should be near -1.3 (the local minimum)
```

Verify you see the gradient at step 0: `df/dx = 4x^3 - 8x + 1` evaluated at `x=0` gives `1`. Check it.

### Exercise 2: One-layer linear regression

Now solve a real problem: fit a line `y = w*x + b` to noisy data using only tensors + autograd.

```python
import torch

torch.manual_seed(42)

# --- Data (not trainable) ---
# True relationship: y = 3x + 1 + noise
X = torch.linspace(-1, 1, 100).unsqueeze(1)   # shape (100, 1)
y = 3 * X + 1 + 0.2 * torch.randn_like(X)     # shape (100, 1)

# --- Parameters (trainable) ---
w = torch.zeros(1, 1, requires_grad=True)      # weight
b = torch.zeros(1,    requires_grad=True)      # bias

lr = 0.1
num_steps = 100

for step in range(num_steps):
    # 1. Forward pass
    pred = X @ w + b                           # shape (100, 1)

    # 2. Loss: mean squared error
    loss = ((pred - y) ** 2).mean()

    # 3. Backward
    loss.backward()

    # 4. Manual SGD step
    with torch.no_grad():
        w -= lr * w.grad
        b -= lr * b.grad

    # 5. Zero gradients
    w.grad.zero_()
    b.grad.zero_()

    if step % 10 == 0:
        print(f"step {step:3d} | loss={loss.item():.4f} | w={w.item():.3f} | b={b.item():.3f}")

print(f"\nFinal: w={w.item():.3f} (true=3), b={b.item():.3f} (true=1)")
```

Expected outcome: loss drops over 100 steps (a healthy training curve), and `w` converges toward `3.0`, `b` toward `1.0`.

Try deliberately breaking it:
- Remove `x.grad.zero_()` (or `w.grad.zero_()`) and watch gradients explode because they accumulate.
- Remove the `with torch.no_grad():` block and observe that the update itself gets tracked, leading to a graph building on top of a graph.
- Call `loss.backward()` twice without zeroing and see the doubled gradients.

---

## Pitfalls

### 1. Forgetting to zero gradients (the most common bug)

**Symptom:** Loss oscillates or diverges, or gradients seem absurdly large after a few steps.

**Why it happens:** `.grad` accumulates. PyTorch adds each backward pass's contribution to whatever is already in `.grad`. The first time `.grad` is `None`; PyTorch sets it. The second time, it adds to the existing value. After 10 steps without zeroing, your gradient is the sum of 10 gradients.

**Fix:** Call `w.grad.zero_()` (in-place, zero the tensor) or `w.grad = None` (slightly more efficient — PyTorch will re-allocate on next backward) after every update. When using `torch.optim`, this is `optimizer.zero_grad()`.

```python
# Correct
loss.backward()
with torch.no_grad():
    w -= lr * w.grad
w.grad.zero_()      # <-- do this every step
```

**Why does it accumulate at all?** It is a deliberate design choice, useful for gradient accumulation over micro-batches (when you can't fit a full batch in memory, you accumulate gradients over several small forward passes before updating).

### 2. Updating parameters inside the graph

**Symptom:** RuntimeError about trying to backpropagate through an operation that modified a leaf, or the graph grows unboundedly.

**Why it happens:** If you write `w = w - lr * w.grad` without `torch.no_grad()`, PyTorch sees `w - lr * w.grad` as an operation and creates a new non-leaf tensor. The original `w` leaf is no longer `w`; you have a new tensor with a `grad_fn`. Next iteration, gradients flow through the update itself, which is wrong.

**Fix:** Always wrap manual parameter updates in `with torch.no_grad():`.

```python
# Wrong — creates a new non-leaf tensor named w
w = w - lr * w.grad

# Correct — in-place update, stays a leaf
with torch.no_grad():
    w -= lr * w.grad
```

### 3. Calling `.backward()` on a non-scalar without a `gradient` argument

**Symptom:** `RuntimeError: grad can be implicitly created only for scalar outputs`.

**Why it happens:** By default, `.backward()` assumes the tensor is a scalar (shape `[]`). For vector or matrix outputs, PyTorch needs a "seed gradient" — a tensor of the same shape that specifies how much each output element contributes to the ultimate scalar you care about.

**Fix:** Reduce to a scalar before calling backward (`loss.mean()`, `loss.sum()`), or pass `gradient=torch.ones_like(loss)` to `.backward()`. In practice, loss functions are always scalars, so this is usually a sign you forgot to call `.mean()` or `.sum()`.

### 4. Trying to access `.grad` on a non-leaf tensor

**Symptom:** `.grad` is `None` on an intermediate tensor even after `.backward()`.

**Why it happens:** PyTorch only stores gradients on leaf tensors (direct user-created tensors with `requires_grad=True`). Intermediate results are freed to save memory.

**Fix:** Call `.retain_grad()` on the tensor before running `.backward()`.

```python
h = w * x     # non-leaf
h.retain_grad()
loss = h.sum()
loss.backward()
print(h.grad)  # now works
```

### 5. Confusing `detach()` and `torch.no_grad()`

- `torch.no_grad()` / `torch.inference_mode()` are context managers that affect an entire block of code. No new graph nodes are created inside.
- `.detach()` acts on a single tensor at a single point — it snips that specific tensor out of the current graph. Code after it may still be tracked.

Use `no_grad` to gate a whole evaluation loop. Use `detach()` when you need to extract a single tensor mid-computation (e.g., to use it as a "target" without propagating gradients through that branch).

### 6. Reusing a computation graph (calling `.backward()` twice)

**Symptom:** `RuntimeError: Trying to backward through the graph a second time`.

**Why it happens:** After `.backward()`, PyTorch frees all intermediate tensors stored in the graph to conserve memory. The graph is gone.

**Fix:** If you genuinely need to backward through the same graph twice (rare), pass `retain_graph=True` to the first `.backward()` call. Otherwise, just run your forward pass again.

### 7. `inference_mode` tensors leaking into grad-tracked code

**Symptom:** `RuntimeError: Inference tensors cannot be saved for backward`.

**Why it happens:** Tensors created inside `torch.inference_mode()` are marked as "inference tensors." If you pass one into a computation that is being tracked by autograd, PyTorch raises an error because it cannot save the tensor for backward.

**Fix:** Keep inference-mode tensors inside inference-mode contexts. If you need to convert, call `.clone()` outside the context (though that defeats the performance purpose).

---

## Terms Used

**autograd**
PyTorch's automatic differentiation engine. It records operations on tensors and computes derivatives via reverse-mode differentiation.

**requires_grad**
A boolean flag on a tensor. When `True`, operations on this tensor are recorded for gradient computation.

**computation graph (dynamic graph)**
A directed acyclic graph PyTorch builds on the fly as operations execute. Nodes are tensors; edges are the `Function` objects that produced them.

**`grad_fn`**
A reference stored on non-leaf tensors that points to the `Function` (e.g., `MulBackward0`, `AddBackward0`) that produced the tensor. `None` on leaf tensors.

**leaf tensor**
A tensor created directly by user code (not as the result of an operation). If `requires_grad=True`, its gradient will be stored in `.grad` after `.backward()`.

**non-leaf tensor**
A tensor produced by an operation. Has a `grad_fn`. Does not retain `.grad` by default after backward.

**`.backward()`**
Triggers reverse traversal of the computation graph from the calling tensor, computing and accumulating gradients into each leaf's `.grad`.

**`.grad`**
The attribute on a leaf tensor where gradients are accumulated. `None` until the first `.backward()` call; then added to on subsequent calls unless zeroed.

**`.grad.zero_()`**
In-place operation that zeros the `.grad` tensor, resetting accumulated gradients. Must be called each step or gradients accumulate across steps.

**`.detach()`**
Returns a new tensor sharing storage with the original but severed from the computation graph. No `requires_grad`, no `grad_fn`.

**`torch.no_grad()`**
Context manager / decorator that disables gradient tracking for all operations inside it. Tensors produced can still be used in tracked code outside.

**`torch.inference_mode()`**
Stricter, faster variant of `no_grad`. Tensors produced inside are "inference tensors" and cannot participate in tracked autograd computations outside the context.

**gradient accumulation**
Intentional technique: run multiple `.backward()` calls without zeroing `.grad`, summing gradients across micro-batches before a single weight update. The flip side of the zeroing bug.

**reverse-mode autodiff**
The algorithm underlying backpropagation. Propagates gradient from one scalar output backward to all inputs, efficiently computing `dL/d(parameter)` for all parameters in one pass. Efficient when outputs are few (one loss) and inputs are many (millions of parameters).

**chain rule**
The calculus rule that makes backpropagation work: if `L = f(g(x))`, then `dL/dx = (dL/df)(df/dg)(dg/dx)`. Each `grad_fn` applies its piece of this chain.

---

## Going Deeper

**Inspect the graph directly.** PyTorch ships a `torchviz` package (install separately) that can render the computation graph as a Graphviz diagram: `from torchviz import make_dot; make_dot(loss, params={'w': w}).render('graph', format='png')`. Actually seeing the graph once cements the mental model.

**Gradient accumulation in practice.** If your GPU cannot hold a batch of 512, run 8 steps of batch 64 without zeroing gradients, then update. The accumulated gradient approximates the full batch gradient. This is a standard trick for large-model training.

**Higher-order gradients.** You can differentiate through `.backward()` itself by passing `create_graph=True`. This is used for meta-learning (MAML) and second-order optimization. The mechanics are exactly the same — PyTorch just treats the backward pass as another forward pass to record.

**`torch.func` (functorch).** For vectorized gradient computation and functional transforms (`vmap`, `grad`, `jacrev`), PyTorch now ships `torch.func`. This is the functional API for autograd — worth knowing once the imperative API is fluent.

**Next rung: `nn.Module`.** Manually carrying `w`, `b`, and their `.grad` tensors works for toy problems but breaks down the moment you have ten layers. The next lesson introduces `nn.Module` — the compositional unit that registers parameters automatically, handles device movement, and exposes them to optimizers — so you never write `w.grad.zero_()` by hand again.
