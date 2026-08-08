# The nn.Module Model
> **The compositional unit**: every PyTorch model is a tree of nn.Module objects that register parameters, buffers, and sub-modules — and that tree is how training, device movement, and serialization all work.

**Tier:** Novice  ·  **Lesson handle:** Build an MLP and a small CNN as nn.Module subclasses, inspect every registered parameter and buffer by name, and demonstrate the train()/eval() toggle changing BatchNorm and Dropout behavior on the same input.

---

## Intuition

Think of `nn.Module` the way you think of a **Russian nesting doll (Matryoshka)**. Each doll can hold smaller dolls inside it. The outermost doll is your whole model. Open it and you find a torso layer, an attention block, a normalization layer — each one is itself a module that may contain more modules. The whole tree is connected; you never have to manually hunt for individual pieces.

When you call `model.to(device)`, PyTorch walks the entire tree and moves every tensor in every doll. When you call `model.parameters()`, it walks the tree and collects every learnable weight. When you call `model.train()`, it flips a flag on every doll simultaneously. You get this for free the moment you subclass `nn.Module` and obey two rules:

1. Declare sub-modules as **attributes** in `__init__`.
2. Do the forward computation in **`forward()`**, not anywhere else.

That is the entire contract.

---

## What's actually happening

### The registry under the hood

`nn.Module` maintains four ordered dictionaries internally:

| Dict name | What goes in it |
|---|---|
| `_parameters` | `nn.Parameter` tensors — the learnable weights |
| `_buffers` | Plain tensors registered with `register_buffer` — part of model state but not learnable |
| `_modules` | Child `nn.Module` instances — sub-layers |
| `_backward_hooks`, `_forward_hooks`, etc. | Hooks (not relevant yet) |

When you write `self.fc = nn.Linear(128, 64)` inside `__init__`, Python's `__setattr__` override in `nn.Module` detects that `fc` is an `nn.Module` instance and places it in `_modules['fc']`. If you write `self.weight = nn.Parameter(torch.randn(10, 5))`, it goes into `_parameters['weight']`. A raw tensor assigned as `self.bias = torch.zeros(5)` goes into **neither** — it is a plain Python attribute, invisible to `.to()`, `.state_dict()`, and `.parameters()`. This is one of the most common beginner bugs.

### Parameters vs. buffers

A **parameter** is a tensor that (a) has `requires_grad=True` by default and (b) appears in `model.parameters()`, which is exactly what the optimizer receives. Change it: it learns.

A **buffer** is a tensor that is part of the model's state — it gets moved with `.to(device)`, saved in `state_dict()`, loaded by `load_state_dict()` — but the optimizer never touches it. BatchNorm's `running_mean` and `running_var` are the canonical example. They are updated inside the forward pass (by PyTorch's BatchNorm implementation), not by gradient descent.

Register a buffer explicitly:

```python
self.register_buffer('running_mean', torch.zeros(num_features))
```

### __init__ vs. forward

`__init__` is where you **declare structure**: create layers, register buffers, set hyperparameters. No data flows here.

`forward()` is where you **run computation**: call sub-modules, apply activations, do arithmetic. PyTorch calls `forward` when you write `output = model(input)` — that call goes through `__call__`, which wraps `forward` and fires any registered hooks.

Never call `model.forward(x)` directly. Always use `model(x)`.

### How train() and eval() change behavior

`nn.Module` carries a boolean `self.training`. When you call `model.train()`, it sets `self.training = True` on the module **and recursively on every child**. `model.eval()` sets it to `False` everywhere.

Two built-in layers use this flag to change their runtime behavior:

**Dropout**: in training mode, randomly zeroes elements of the input tensor with the given probability, then scales survivors up by `1/(1-p)` to keep the expected value the same. In eval mode, it is a no-op — the tensor passes through unchanged.

**BatchNorm** (e.g., `nn.BatchNorm1d`, `nn.BatchNorm2d`): in training mode, it normalizes each mini-batch using the *current batch's* mean and variance, then updates `running_mean` and `running_var` via an exponential moving average. In eval mode, it uses the stored `running_mean` / `running_var` instead — so a single sample gets the same normalization it would have seen in a large batch, ensuring stable, deterministic inference.

If you forget to call `model.eval()` before inference, Dropout is still active (adding noise to predictions) and BatchNorm is computing statistics from each single-sample "batch" (which are terrible estimates). Both are silent correctness bugs.

```mermaid
stateDiagram-v2
    [*] --> Eval
    Eval --> Train : model.train()
    Train --> Eval : model.eval()
    Train : Dropout drops + scales activations<br/>BatchNorm normalizes with batch stats,<br/>updates running_mean/running_var
    Eval : Dropout is a no-op<br/>BatchNorm normalizes with<br/>frozen running_mean/running_var
```

*The whole module tree is in exactly one mode at a time — `train()`/`eval()` flips it recursively on every child.*

### How .to(device) works

`.to(device)` visits every entry in `_parameters` and `_buffers` of every module in the tree, moves the underlying storage to the target device, and updates the tensor in place. Child `_modules` are visited recursively. Plain tensors that were never registered are **not moved**. This is why `register_buffer` matters: it is the correct way to declare state that is not a learnable parameter.

---

## The workflow (copy this)

1. **Subclass `nn.Module`** and call `super().__init__()` in your `__init__`.
2. **Declare layers** as `self.xxx = nn.Linear(...)` etc. in `__init__`. Any `nn.Module` or `nn.Parameter` assigned to `self` is auto-registered.
3. **Implement `forward(self, x)`**. Return a tensor.
4. **Inspect the tree**: call `model.named_parameters()` and `model.named_buffers()` to see exactly what is registered and under what names.
5. **Move the model**: `model.to(device)` — do this before the training loop, not inside it.
6. **Flip the mode flag** at the right time: `model.train()` before every training epoch, `model.eval()` (plus `torch.no_grad()`) before every validation/inference pass.
7. **Feed data**: `output = model(x)` — never `model.forward(x)`.

---

## Produce the artifact

### Part 1: A plain MLP

```python
import torch
import torch.nn as nn
import torch.nn.functional as F


class MLP(nn.Module):
    """Three-layer MLP: input -> hidden1 -> hidden2 -> output."""

    def __init__(self, in_features: int, hidden: int, out_features: int, dropout: float = 0.3):
        super().__init__()
        # Each of these is auto-registered in _modules
        self.fc1 = nn.Linear(in_features, hidden)
        self.fc2 = nn.Linear(hidden, hidden)
        self.fc3 = nn.Linear(hidden, out_features)
        self.bn1 = nn.BatchNorm1d(hidden)
        self.bn2 = nn.BatchNorm1d(hidden)
        self.drop = nn.Dropout(p=dropout)

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        x = self.bn1(F.relu(self.fc1(x)))
        x = self.drop(x)
        x = self.bn2(F.relu(self.fc2(x)))
        x = self.drop(x)
        return self.fc3(x)   # raw logits — no softmax here


# --- Build and inspect ---
model = MLP(in_features=784, hidden=256, out_features=10)

print("=== Parameters ===")
total = 0
for name, param in model.named_parameters():
    print(f"  {name:30s}  shape={list(param.shape)}  requires_grad={param.requires_grad}")
    total += param.numel()
print(f"  Total trainable: {total:,}\n")

print("=== Buffers ===")
for name, buf in model.named_buffers():
    print(f"  {name:30s}  shape={list(buf.shape)}")
```

Expected output (abbreviated):

```
=== Parameters ===
  fc1.weight                      shape=[256, 784]  requires_grad=True
  fc1.bias                        shape=[256]       requires_grad=True
  fc2.weight                      shape=[256, 256]  requires_grad=True
  fc2.bias                        shape=[256]       requires_grad=True
  fc3.weight                      shape=[10, 256]   requires_grad=True
  fc3.bias                        shape=[10]        requires_grad=True
  bn1.weight                      shape=[256]       requires_grad=True
  bn1.bias                        shape=[256]       requires_grad=True
  bn2.weight                      shape=[256]       requires_grad=True
  bn2.bias                        shape=[256]       requires_grad=True
  Total trainable: 269,322

=== Buffers ===
  bn1.running_mean                shape=[256]
  bn1.running_var                 shape=[256]
  bn1.num_batches_tracked         shape=[]
  bn2.running_mean                shape=[256]
  bn2.running_var                 shape=[256]
  bn2.num_batches_tracked         shape=[]
```

Notice: the BatchNorm `weight` and `bias` (the learnable scale-and-shift parameters, also called gamma and beta) **are** parameters. The running statistics are **buffers**. The optimizer will update gamma/beta; the forward pass updates the running stats.

### Part 2: A small CNN

```python
class SmallCNN(nn.Module):
    """
    Tiny CNN for 28x28 grayscale images (e.g., MNIST).
    Conv -> BN -> ReLU -> Pool, repeated, then MLP head.
    """

    def __init__(self, num_classes: int = 10):
        super().__init__()
        # nn.Sequential groups layers; still a proper nn.Module
        self.features = nn.Sequential(
            nn.Conv2d(in_channels=1, out_channels=16, kernel_size=3, padding=1),
            nn.BatchNorm2d(16),
            nn.ReLU(inplace=True),
            nn.MaxPool2d(kernel_size=2, stride=2),          # -> 16 x 14 x 14

            nn.Conv2d(16, 32, kernel_size=3, padding=1),
            nn.BatchNorm2d(32),
            nn.ReLU(inplace=True),
            nn.MaxPool2d(2, 2),                              # -> 32 x 7 x 7
        )
        self.classifier = nn.Sequential(
            nn.Flatten(),                                    # -> 32*7*7 = 1568
            nn.Linear(32 * 7 * 7, 128),
            nn.ReLU(inplace=True),
            nn.Dropout(0.4),
            nn.Linear(128, num_classes),
        )
        # Custom buffer example: a fixed per-channel normalization constant
        self.register_buffer('input_scale', torch.tensor(1.0 / 255.0))

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        # x is expected as float already; input_scale is on the same device
        x = x * self.input_scale
        x = self.features(x)
        return self.classifier(x)


cnn = SmallCNN()

# --- Verify the tree ---
print("=== All named modules ===")
for name, module in cnn.named_modules():
    print(f"  {name or '(root)':40s}  {type(module).__name__}")

print("\n=== Buffers (should include input_scale and BN stats) ===")
for name, buf in cnn.named_buffers():
    print(f"  {name:45s}  shape={list(buf.shape)}")
```

### Part 3: Demonstrating train() vs. eval() on the same input

```python
import torch

torch.manual_seed(42)
cnn.train()                         # training mode

x = torch.randn(4, 1, 28, 28)      # batch of 4
out_train_1 = cnn(x)
out_train_2 = cnn(x)               # BN batch stats differ each call in principle;
                                   # with same input and no weight update they match here,
                                   # but Dropout will make them differ

print("Training mode — two forward passes on identical input differ due to Dropout:")
print("  Max abs diff:", (out_train_1 - out_train_2).abs().max().item())

# --- switch to eval ---
cnn.eval()                          # disables Dropout, freezes BN running stats

with torch.no_grad():               # disables gradient tracking (important for inference)
    out_eval_1 = cnn(x)
    out_eval_2 = cnn(x)

print("\nEval mode — two forward passes on identical input are identical:")
print("  Max abs diff:", (out_eval_1 - out_eval_2).abs().max().item())

# --- demonstrate BN running stats updating only in train mode ---
cnn.train()
pre_mean = cnn.features[1].running_mean.clone()   # BN2d at index 1

_ = cnn(x)                          # one forward pass in train mode
post_mean = cnn.features[1].running_mean

print("\nrunning_mean changed after training-mode forward pass?",
      not torch.allclose(pre_mean, post_mean))

cnn.eval()
pre_mean_eval = cnn.features[1].running_mean.clone()
_ = cnn(x)                          # forward pass in eval mode
post_mean_eval = cnn.features[1].running_mean

print("running_mean changed after eval-mode forward pass?",
      not torch.allclose(pre_mean_eval, post_mean_eval))
```

Expected output:

```
Training mode — two forward passes on identical input differ due to Dropout:
  Max abs diff: 3.xxxx   (non-zero: dropout randomizes outputs)

Eval mode — two forward passes on identical input are identical:
  Max abs diff: 0.0

running_mean changed after training-mode forward pass? True
running_mean changed after eval-mode forward pass? False
```

### Part 4: Device movement

```python
device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')

cnn = SmallCNN().to(device)    # moves all parameters AND buffers

# Verify
print("Parameter device:", next(cnn.parameters()).device)
print("Buffer device:   ", cnn.input_scale.device)

# Data must be on the same device
x = torch.randn(4, 1, 28, 28, device=device)
with torch.no_grad():
    out = cnn(x)
print("Output device:   ", out.device)
```

---

## Pitfalls

### 1. Assigning a plain tensor instead of registering a buffer

```python
# WRONG — invisible to .to(), .state_dict(), .parameters()
self.normalization_mean = torch.tensor([0.485, 0.456, 0.406])

# RIGHT
self.register_buffer('normalization_mean', torch.tensor([0.485, 0.456, 0.406]))
```

**Why it matters**: if you forget `register_buffer`, the tensor stays on CPU after `model.to('cuda')`. The next forward pass that touches it raises a device mismatch error — or worse, silently computes something wrong if you use `.item()` to extract a scalar.

### 2. Forgetting to call model.eval() before inference

If you omit `model.eval()` when running validation or serving:
- Dropout randomly zeros activations — your loss and accuracy metrics are noisy, and you can't reproduce them.
- BatchNorm uses the current (tiny) batch's statistics rather than the accumulated running statistics — with a batch size of 1 this is essentially random.

**Fix**: make it a ritual. After every training loop, write `model.eval()` before the validation loop. After validation, write `model.train()` again.

### 3. Calling model.forward(x) directly instead of model(x)

`model.forward(x)` bypasses `__call__`, which means registered forward hooks, gradient hooks, and other machinery that PyTorch adds around `forward` are silently skipped. Always use `model(x)`.

### 4. Using nn.Sequential with complex inter-layer dependencies

`nn.Sequential` expects each layer to take exactly one tensor and return one tensor; it chains them linearly. If you need to branch (residual connections, multi-head outputs), you cannot express that with `nn.Sequential` alone — you need a proper `nn.Module` subclass with a custom `forward`.

```python
# WRONG — residual add cannot be expressed in Sequential
self.block = nn.Sequential(nn.Linear(64, 64), nn.ReLU(), ??? + x)

# RIGHT — write a ResidualBlock(nn.Module) with forward that does x = x + self.layer(x)
```

### 5. Not freezing/unfreezing parameters correctly

To freeze a sub-module (e.g., a pretrained feature extractor):

```python
for param in model.features.parameters():
    param.requires_grad = False
```

Setting `requires_grad = False` on a parameter removes it from the computational graph — it will not receive gradients, but it is still counted in `model.parameters()`. The optimizer only skips it if you filter explicitly:

```python
optimizer = torch.optim.Adam(
    filter(lambda p: p.requires_grad, model.parameters()), lr=1e-3
)
# or more cleanly:
optimizer = torch.optim.Adam(
    [p for p in model.parameters() if p.requires_grad], lr=1e-3
)
```

### 6. Forgetting super().__init__()

```python
class MyModel(nn.Module):
    def __init__(self):
        # MISSING: super().__init__()
        self.fc = nn.Linear(10, 5)   # AttributeError: cannot assign 'fc' before calling super().__init__
```

`nn.Module.__init__` sets up the internal dictionaries. Without it, every attribute assignment that tries to register a sub-module raises an `AttributeError`. This is one of the fastest errors to introduce and easiest to miss on code review.

### 7. Moving only the model and not the data

```python
model = model.to('cuda')
x = torch.randn(4, 784)            # still on CPU
output = model(x)                  # RuntimeError: expected all tensors to be on the same device
```

Move both model **and** input tensors to the same device. The usual pattern:

```python
x = x.to(device)
labels = labels.to(device)
output = model(x)
```

### 8. Modifying BatchNorm running stats during eval mode

In eval mode, `running_mean` and `running_var` are frozen. If you manually write to them (e.g., trying to do online adaptation), you need to switch back to train mode, update, then switch to eval again. Mutating them while in eval mode without going through the normal forward pass will produce inconsistent results.

---

## Terms used

**nn.Module**  
The base class for all neural network components in PyTorch. Provides parameter/buffer registration, recursive device movement, mode toggling, and state serialization.

**nn.Parameter**  
A `Tensor` subclass that, when assigned as a module attribute, is automatically registered in `_parameters` and returned by `module.parameters()`. Has `requires_grad=True` by default.

**register_buffer(name, tensor)**  
Registers a tensor as a non-learnable part of the module state. Included in `state_dict()` and moved by `.to()`, but not returned by `parameters()`.

**forward()**  
The method you override to define the computation. Called via `module(input)` — do not call `forward()` directly.

**parameters() / named_parameters()**  
Iterators over all `nn.Parameter` tensors in the module tree. `named_parameters()` also yields the string path from root to leaf (e.g., `"features.1.weight"`).

**buffers() / named_buffers()**  
Iterators over all registered buffers. Same naming convention as parameters.

**modules() / named_modules()**  
Iterators over every `nn.Module` in the tree, including the root. Useful for applying a function to all layers.

**children() / named_children()**  
Iterators over only the **direct** child modules (one level deep, non-recursive).

**train() / eval()**  
Recursively set `self.training` to `True` or `False` on the entire module tree. Affects Dropout, BatchNorm, and any custom layer that checks `self.training`.

**nn.Linear(in_features, out_features)**  
A fully-connected layer. Registers `weight` (shape `[out, in]`) and `bias` (shape `[out]`) as parameters.

**nn.Conv2d(in_channels, out_channels, kernel_size, ...)**  
A 2D convolution layer. Registers `weight` (shape `[out_channels, in_channels, kH, kW]`) and optional `bias`.

**nn.BatchNorm1d / nn.BatchNorm2d**  
Batch normalization layers. Register `weight` (gamma) and `bias` (beta) as parameters; `running_mean`, `running_var`, and `num_batches_tracked` as buffers.

**nn.Dropout(p)**  
Randomly zeroes elements with probability `p` during training. Identity during eval.

**nn.Sequential**  
A container module that chains layers in order: `output = layer_N(...layer_1(input)...)`. Each layer must accept and return a single tensor.

**state_dict()**  
Returns an `OrderedDict` mapping string keys to tensors for all parameters and buffers. This is what you save to disk and load back.

**.to(device)**  
Moves all parameters and buffers in the module tree to the specified device (or dtype). Returns `self`, so `model = model.to(device)` is idiomatic.

**running_mean / running_var**  
Buffers maintained by BatchNorm layers. Exponentially smoothed statistics accumulated during training-mode forward passes. Used as normalization constants during eval.

**inplace=True**  
A flag on activation functions (e.g., `nn.ReLU(inplace=True)`) that modifies the input tensor rather than allocating a new one. Saves memory; can sometimes interact poorly with autograd — use with care and check docs if you see unexpected gradient issues.

---

## Going deeper

Now that you have a model object that knows its own structure, you need **data** to feed it: the `Dataset` and `DataLoader` abstraction (Lesson 4). A `Dataset` defines how to fetch one example; a `DataLoader` batches, shuffles, and parallelizes loading across workers. The model you just built is the consumer; the DataLoader is the producer. The next lesson closes the loop so you can run a real forward pass on real data.

For deeper study of `nn.Module` itself:

- **Official docs**: `torch.nn.Module` reference at [docs.pytorch.org](https://docs.pytorch.org/docs/stable/generated/torch.nn.Module.html) — read the full method list, especially `apply()`, `extra_repr()`, and `half()`.
- **`nn.ModuleList` and `nn.ModuleDict`**: when you need a list or dict of sub-modules (e.g., a stack of N identical blocks), these containers ensure proper registration. A plain Python list of modules is **not** registered.
- **Custom `nn.Parameter` registration**: for advanced cases (e.g., a parameter whose shape depends on runtime input), you can call `self.register_parameter(name, param)` explicitly.
- **`torch.nn.utils.parametrize`**: the modern API for reparameterizing parameters (e.g., weight normalization, spectral normalization) without hacking `__setattr__`.
