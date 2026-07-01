# The Training Loop, Losses, and Optimizers
> **The contract**: every part of training has a role — and breaking the contract (wrong loss input, stale gradients, wrong mode) produces silent bugs that look like learning.

**Tier:** Intermediate  ·  **Lesson handle:** Train the rung-3 CNN end-to-end on a real dataset: a clean train/validate loop with the correct logits-aware loss, AdamW, a cosine scheduler, gradient clipping, and per-epoch validation metrics plotted to show convergence.

---

## Intuition

Imagine you're coaching an athlete. Each training session has a ritual:

1. Show them a challenge (forward pass — run the input through the model).
2. Score how badly they did (compute the loss).
3. Wipe the whiteboard from last session (zero_grad — clear stale gradients).
4. Figure out *why* they failed (backward — compute gradients).
5. Give corrective instructions (optimizer.step — nudge parameters).

If you skip step 3, today's corrections get tangled with yesterday's — the athlete receives contradictory signals. If you score them on the wrong rubric (wrong loss function), they optimize for the wrong thing entirely. If your instructions are too aggressive on day one and too timid by month three, progress stalls.

That's the full training loop. It's a ritual, not a suggestion. The order matters. The loss choice matters. The optimizer and scheduler together decide *how fast* and *how confidently* the athlete learns.

---

## What's Actually Happening

### The canonical five-step loop

```
optimizer.zero_grad()   # clear gradients from last step
outputs = model(inputs) # forward: build computation graph
loss = criterion(outputs, targets)  # scalar loss
loss.backward()         # backward: fill .grad on all parameters
optimizer.step()        # update parameters using .grad
```

Each step has a precise role:

**`optimizer.zero_grad()`** — By default, PyTorch *accumulates* gradients into `.grad` across calls to `.backward()`. This is useful for gradient accumulation tricks (L09), but destructive if you forget it between batches. Calling `zero_grad()` resets every `.grad` to zero before the new forward pass. Call it first, not last — putting it last works but invites confusion when you introduce gradient accumulation later.

**Forward pass** — `model(inputs)` runs your `nn.Module.forward()` method, building the autograd computation graph along the way (see L02). The output is usually called *logits* — raw, unnormalized scores. They are not probabilities yet. This distinction is the most common silent bug in PyTorch.

**Loss computation** — `criterion(outputs, targets)` reduces the batch of predictions to a single scalar. The loss function you choose determines what "wrong" means. Its input contract (logits vs. probabilities vs. log-probabilities) must be respected exactly.

**`loss.backward()`** — Walks the computation graph backward, computing the gradient of the loss with respect to every `requires_grad=True` parameter. After this call, `param.grad` is populated for every parameter in the model.

**`optimizer.step()`** — Reads the `.grad` tensors and applies the update rule (SGD, Adam, AdamW, etc.) to the parameter `.data`. After this call the model's weights have moved one step in the direction that reduces the loss.

---

### Loss functions and their contracts

This is where most beginner bugs hide. Each loss function expects its inputs in a specific form. Feeding the wrong form produces a numerically plausible-looking loss that trains toward the wrong objective.

#### `nn.CrossEntropyLoss` — multi-class classification

```python
criterion = nn.CrossEntropyLoss()
# inputs shape: (N, C)  — raw logits, one score per class
# targets shape: (N,)   — integer class indices in [0, C-1]
loss = criterion(logits, targets)
```

This is the workhorse for single-label classification. Internally it applies `log_softmax` then `NLLLoss`. Because it applies `log_softmax` itself, **you must NOT apply softmax to the model output first**. Passing probabilities (values that sum to 1) into `CrossEntropyLoss` is a silent bug: the function will take the log of values near 1 (giving near-zero) and log of values near 0 (giving large negatives), producing a mangled loss signal that still decreases — just toward the wrong thing.

**Label smoothing** is available as a constructor argument (`label_smoothing=0.1`), which softens hard targets slightly and often improves generalization.

**Class weights** can be passed as `weight=torch.tensor([...])` to handle imbalanced datasets.

#### `nn.NLLLoss` — when you want explicit log-softmax control

```python
log_probs = F.log_softmax(logits, dim=1)
loss = nn.NLLLoss()(log_probs, targets)
```

`NLLLoss` expects *log-probabilities*, not logits and not raw probabilities. This two-step form is equivalent to `CrossEntropyLoss` but is occasionally useful when you need the log-probs for another purpose (e.g., beam search). Prefer `CrossEntropyLoss` otherwise.

#### `nn.BCEWithLogitsLoss` — binary or multi-label classification

```python
criterion = nn.BCEWithLogitsLoss()
# inputs shape: (N,) or (N, L)  — raw logits
# targets shape: same            — float 0.0 or 1.0
loss = criterion(logits, targets.float())
```

For binary classification (one output neuron, is it A or B?) or multi-label (one output neuron *per label*, each independently on or off). Applies sigmoid internally. **Do not apply sigmoid before passing to this function** — same class of bug as above.

Do not confuse with `nn.BCELoss`, which expects probabilities (sigmoid already applied) and is numerically less stable.

#### `nn.MSELoss` — regression

```python
criterion = nn.MSELoss()
# inputs and targets: same shape, continuous float values
loss = criterion(predictions, targets)
```

For regression tasks where the target is a continuous value. No activation constraint — whatever your final layer outputs is fine as long as it's the same shape as the target.

---

### Optimizers

An optimizer reads `.grad` from each parameter and applies an update rule. All PyTorch optimizers live in `torch.optim` and share the same interface: construct with `optimizer = SomeOptimizer(model.parameters(), ...)`, then call `optimizer.step()`.

#### SGD with momentum

```python
optimizer = torch.optim.SGD(model.parameters(), lr=0.01, momentum=0.9, weight_decay=1e-4)
```

The classic. SGD accumulates a velocity vector across steps (momentum), which smooths out noisy gradients and accelerates training in consistent directions. Requires careful learning rate tuning — too high and it diverges, too low and it crawls. Still competitive with Adam on image classification when tuned well; some papers report better final accuracy.

#### Adam

```python
optimizer = torch.optim.Adam(model.parameters(), lr=1e-3, betas=(0.9, 0.999), eps=1e-8)
```

Adaptive moment estimation. Maintains a per-parameter running mean of gradients (first moment) and a running mean of squared gradients (second moment), using them to compute an adaptive per-parameter learning rate. Much less sensitive to learning rate choice than SGD. The default `lr=1e-3` is a reasonable starting point for most tasks.

#### AdamW — preferred default

```python
optimizer = torch.optim.AdamW(model.parameters(), lr=1e-3, weight_decay=0.01)
```

Adam had a subtle bug: its weight decay (L2 regularization) was entangled with the adaptive scaling, meaning larger-gradient parameters got less regularization than intended. AdamW *decouples* weight decay from the gradient update, applying it directly to the parameters. This is the current standard for transformers and works well for CNNs too. **Use AdamW over Adam by default.**

---

### Learning rate schedulers

A fixed learning rate is rarely optimal. You want a large rate early (cover ground fast) and a smaller rate later (converge precisely without overshooting). Schedulers automate this.

All schedulers live in `torch.optim.lr_scheduler` and are stepped after `optimizer.step()`.

#### StepLR — simple decay

```python
scheduler = torch.optim.lr_scheduler.StepLR(optimizer, step_size=10, gamma=0.1)
# Call at end of each epoch:
scheduler.step()
```

Multiplies the LR by `gamma` every `step_size` epochs. Blunt but predictable.

#### CosineAnnealingLR — smooth decay to near-zero

```python
scheduler = torch.optim.lr_scheduler.CosineAnnealingLR(optimizer, T_max=num_epochs)
```

Decays the LR following a cosine curve from the initial LR to `eta_min` (default 0) over `T_max` steps. Smooth, well-motivated, and widely used. A good default when you know your total epoch count.

#### OneCycleLR — warmup + anneal in one

```python
scheduler = torch.optim.lr_scheduler.OneCycleLR(
    optimizer,
    max_lr=1e-2,
    steps_per_epoch=len(train_loader),
    epochs=num_epochs
)
# Step EVERY BATCH, not every epoch:
scheduler.step()
```

Ramps the LR up from a low value to `max_lr` over the first ~30% of training, then anneals it back down. Steps per *batch*, not per epoch. Powerful for fast convergence; requires knowing `max_lr` (find with a learning rate range test or start at 10x your intended base LR).

**Important:** always call `scheduler.step()` *after* `optimizer.step()`, never before. The order matters for the LR that gets applied on the next iteration.

---

### Gradient clipping

Gradients can explode — especially in deep networks or early training when the loss landscape is steep. A single bad batch can produce enormous gradients that send parameters flying into a region the model never recovers from.

```python
# After loss.backward(), before optimizer.step():
torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)
```

This computes the global L2 norm of all gradients concatenated into a single vector, and if it exceeds `max_norm`, scales all gradients down proportionally so the norm equals `max_norm`. The relative magnitudes of individual parameter gradients are preserved. `max_norm=1.0` is a common default; `max_norm=5.0` is sometimes used for RNNs and transformers. Check current docs for the full parameter list.

---

### Train/validation split and metric tracking

Training loss tells you whether the model is fitting the training data. It tells you nothing about generalization. You need a validation set — data the model never trains on — to measure whether learned patterns transfer.

The standard epoch structure:

```
for epoch in range(num_epochs):
    model.train()
    # ... training loop over train_loader ...

    model.eval()
    with torch.no_grad():
        # ... validation loop over val_loader ...
```

`model.train()` enables dropout and batch norm running stats. `model.eval()` disables them. `torch.no_grad()` disables gradient tracking, saving memory and compute during validation (you're not backpropagating).

Track at minimum:
- **Training loss** — is the model fitting?
- **Validation loss** — is it generalizing?
- **Validation accuracy** (or task-appropriate metric) — is it actually right?

If training loss decreases but validation loss plateaus or rises, the model is overfitting. If both stay high, it's underfitting.

---

## The Workflow (copy this)

1. **Prepare your data** — create a `DataLoader` for train and val splits (see L04).
2. **Instantiate model, loss, optimizer, scheduler**:
   ```python
   model = MyCNN(num_classes=10).to(device)
   criterion = nn.CrossEntropyLoss()
   optimizer = torch.optim.AdamW(model.parameters(), lr=1e-3, weight_decay=0.01)
   scheduler = torch.optim.lr_scheduler.CosineAnnealingLR(optimizer, T_max=num_epochs)
   ```
3. **Write the training epoch function** — forward, loss, zero_grad, backward, clip, step.
4. **Write the validation epoch function** — model.eval(), no_grad, accumulate metrics.
5. **Outer epoch loop** — call train epoch, call val epoch, call scheduler.step(), log metrics.
6. **Plot train loss vs. val loss per epoch** — verify they both decrease.
7. **Diagnose** — if val loss diverges from train loss, add regularization or reduce model size. If both are high, increase model capacity or learning rate.

---

## Produce the Artifact

Below is a complete, runnable training loop for a CNN on CIFAR-10, using the rung-3 `nn.Module` CNN pattern. Fill in your model from L03; the loop is the deliverable.

```python
import torch
import torch.nn as nn
import torch.optim as optim
from torch.utils.data import DataLoader, random_split
from torchvision import datasets, transforms
import matplotlib.pyplot as plt

# ── Hyperparameters ─────────────────────────────────────────────────────────
NUM_EPOCHS   = 20
BATCH_SIZE   = 64
LR           = 1e-3
WEIGHT_DECAY = 0.01
MAX_GRAD_NORM = 1.0
DEVICE = torch.device("cuda" if torch.cuda.is_available() else "cpu")

# ── Data ─────────────────────────────────────────────────────────────────────
transform_train = transforms.Compose([
    transforms.RandomHorizontalFlip(),
    transforms.RandomCrop(32, padding=4),
    transforms.ToTensor(),
    transforms.Normalize((0.4914, 0.4822, 0.4465),
                         (0.2470, 0.2435, 0.2616)),
])
transform_val = transforms.Compose([
    transforms.ToTensor(),
    transforms.Normalize((0.4914, 0.4822, 0.4465),
                         (0.2470, 0.2435, 0.2616)),
])

train_dataset = datasets.CIFAR10(root="./data", train=True,
                                  download=True, transform=transform_train)
val_dataset   = datasets.CIFAR10(root="./data", train=False,
                                  download=True, transform=transform_val)

train_loader = DataLoader(train_dataset, batch_size=BATCH_SIZE,
                          shuffle=True,  num_workers=2, pin_memory=True)
val_loader   = DataLoader(val_dataset,   batch_size=BATCH_SIZE,
                          shuffle=False, num_workers=2, pin_memory=True)

# ── Model (paste your rung-3 CNN here) ───────────────────────────────────────
class SimpleCNN(nn.Module):
    def __init__(self, num_classes: int = 10):
        super().__init__()
        self.features = nn.Sequential(
            nn.Conv2d(3, 32, kernel_size=3, padding=1), nn.BatchNorm2d(32), nn.ReLU(),
            nn.Conv2d(32, 64, kernel_size=3, padding=1), nn.BatchNorm2d(64), nn.ReLU(),
            nn.MaxPool2d(2),          # 32 → 16
            nn.Conv2d(64, 128, kernel_size=3, padding=1), nn.BatchNorm2d(128), nn.ReLU(),
            nn.MaxPool2d(2),          # 16 → 8
        )
        self.classifier = nn.Sequential(
            nn.Flatten(),
            nn.Linear(128 * 8 * 8, 256), nn.ReLU(), nn.Dropout(0.4),
            nn.Linear(256, num_classes),  # raw logits — no softmax here
        )

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        return self.classifier(self.features(x))

model = SimpleCNN(num_classes=10).to(DEVICE)

# ── Loss, optimizer, scheduler ───────────────────────────────────────────────
criterion = nn.CrossEntropyLoss()  # expects logits, not softmax output
optimizer = optim.AdamW(model.parameters(), lr=LR, weight_decay=WEIGHT_DECAY)
scheduler = optim.lr_scheduler.CosineAnnealingLR(optimizer, T_max=NUM_EPOCHS)

# ── Training epoch ───────────────────────────────────────────────────────────
def train_epoch(model, loader, criterion, optimizer):
    model.train()
    total_loss, total_correct, total_samples = 0.0, 0, 0

    for inputs, targets in loader:
        inputs, targets = inputs.to(DEVICE), targets.to(DEVICE)

        optimizer.zero_grad()               # 1. clear stale gradients
        logits = model(inputs)              # 2. forward pass → raw logits
        loss = criterion(logits, targets)   # 3. compute loss (logits contract!)
        loss.backward()                     # 4. backprop
        torch.nn.utils.clip_grad_norm_(     # 5. clip before step
            model.parameters(), MAX_GRAD_NORM)
        optimizer.step()                    # 6. update weights

        total_loss    += loss.item() * inputs.size(0)
        preds          = logits.argmax(dim=1)
        total_correct += (preds == targets).sum().item()
        total_samples += inputs.size(0)

    avg_loss = total_loss / total_samples
    accuracy = total_correct / total_samples
    return avg_loss, accuracy

# ── Validation epoch ─────────────────────────────────────────────────────────
@torch.no_grad()
def val_epoch(model, loader, criterion):
    model.eval()                            # disable dropout, fix batch norm
    total_loss, total_correct, total_samples = 0.0, 0, 0

    for inputs, targets in loader:
        inputs, targets = inputs.to(DEVICE), targets.to(DEVICE)
        logits = model(inputs)
        loss   = criterion(logits, targets)

        total_loss    += loss.item() * inputs.size(0)
        preds          = logits.argmax(dim=1)
        total_correct += (preds == targets).sum().item()
        total_samples += inputs.size(0)

    return total_loss / total_samples, total_correct / total_samples

# ── Outer loop ───────────────────────────────────────────────────────────────
history = {"train_loss": [], "val_loss": [], "train_acc": [], "val_acc": []}

for epoch in range(1, NUM_EPOCHS + 1):
    tr_loss, tr_acc = train_epoch(model, train_loader, criterion, optimizer)
    va_loss, va_acc = val_epoch(model, val_loader, criterion)
    scheduler.step()                        # step AFTER optimizer.step()

    history["train_loss"].append(tr_loss)
    history["val_loss"].append(va_loss)
    history["train_acc"].append(tr_acc)
    history["val_acc"].append(va_acc)

    current_lr = scheduler.get_last_lr()[0]
    print(f"Epoch {epoch:02d}/{NUM_EPOCHS} | "
          f"Train loss {tr_loss:.4f} acc {tr_acc:.3f} | "
          f"Val loss {va_loss:.4f} acc {va_acc:.3f} | "
          f"LR {current_lr:.6f}")

# ── Plot convergence ─────────────────────────────────────────────────────────
epochs = range(1, NUM_EPOCHS + 1)
fig, (ax1, ax2) = plt.subplots(1, 2, figsize=(12, 4))

ax1.plot(epochs, history["train_loss"], label="Train loss")
ax1.plot(epochs, history["val_loss"],   label="Val loss")
ax1.set_xlabel("Epoch"); ax1.set_ylabel("Loss")
ax1.set_title("Loss convergence"); ax1.legend()

ax2.plot(epochs, history["train_acc"], label="Train acc")
ax2.plot(epochs, history["val_acc"],   label="Val acc")
ax2.set_xlabel("Epoch"); ax2.set_ylabel("Accuracy")
ax2.set_title("Accuracy convergence"); ax2.legend()

plt.tight_layout()
plt.savefig("training_curves.png", dpi=150)
plt.show()
```

**What to look for in the plots:**

- Both losses should trend down for the first several epochs.
- Val loss that diverges upward while train loss keeps falling = overfitting. Reduce model size, add dropout, increase `weight_decay`.
- Both losses flat from epoch 1 = learning rate too low, or a gradient/loss bug. Add a print of `loss.item()` inside the loop.
- Val accuracy should reach 70–80%+ on CIFAR-10 with this architecture after 20 epochs without exotic tricks.

---

## Pitfalls

### 1. Applying softmax before CrossEntropyLoss

```python
# WRONG — silent bug
outputs = torch.softmax(model(inputs), dim=1)
loss = nn.CrossEntropyLoss()(outputs, targets)

# CORRECT
logits = model(inputs)  # raw, no activation on the final layer
loss = nn.CrossEntropyLoss()(logits, targets)
```

`CrossEntropyLoss` applies log-softmax internally. If you pre-apply softmax, you're passing probabilities in [0, 1] through log-softmax again, which compresses everything toward zero and destroys the gradient signal. Training "works" (loss decreases) but toward a wrong objective. The model converges slowly to a bad solution and you never get an error.

---

### 2. Forgetting `optimizer.zero_grad()`

```python
# WRONG — gradients accumulate across batches
for inputs, targets in loader:
    loss = criterion(model(inputs), targets)
    loss.backward()
    optimizer.step()  # gradients are the SUM of all previous batches

# CORRECT
for inputs, targets in loader:
    optimizer.zero_grad()
    loss = criterion(model(inputs), targets)
    loss.backward()
    optimizer.step()
```

Without `zero_grad()`, each call to `.backward()` *adds* to existing `.grad` tensors. After two batches, the gradients represent both batches. After ten, they represent ten. This is intentional for gradient accumulation (sum `loss.backward()` across N mini-batches then call `optimizer.step()` once), but catastrophic when you mean to step every batch.

---

### 3. Calling `model.eval()` in training (or forgetting it in validation)

```python
# In training: model.train() is required
# BatchNorm uses running mean/var in eval mode → wrong statistics during training

# In validation: model.eval() is required
# Dropout randomly zeroes activations in train mode → noisy, pessimistic val metrics
```

`model.train()` / `model.eval()` toggle two behaviors: dropout (on in train, off in eval) and batch normalization (uses batch stats in train, running stats in eval). Forgetting eval mode during validation makes metrics noisy and understated. Forgetting train mode makes training nondeterministic in the wrong direction.

---

### 4. Stepping the scheduler at the wrong time or in the wrong place

```python
# WRONG — stepping before the optimizer step
scheduler.step()    # LR is already updated
optimizer.step()    # uses the NEW LR for this batch

# WRONG — stepping per batch with an epoch scheduler
scheduler = CosineAnnealingLR(optimizer, T_max=num_epochs)
for batch in loader:
    ...
    scheduler.step()  # decays LR num_batches times instead of num_epochs times

# CORRECT — epoch scheduler steps once per epoch, after optimizer.step()
for epoch in range(num_epochs):
    train_epoch(...)
    scheduler.step()   # <-- after the entire epoch
```

`OneCycleLR` is the exception — it steps *per batch*, and its constructor takes `steps_per_epoch` to know total steps. Read the scheduler's docs before deciding when to call `.step()`.

---

### 5. Logging `loss` instead of `loss.item()`

```python
# WRONG — keeps the entire computation graph alive in memory
total_loss += loss
# Correct
total_loss += loss.item()   # extract scalar Python float, releases the graph
```

`loss` is a tensor with a computation graph attached. Accumulating tensors across batches keeps every graph alive simultaneously, exhausting GPU memory. `.item()` extracts the Python scalar and releases the graph.

---

### 6. Using `BCELoss` instead of `BCEWithLogitsLoss`

```python
# WRONG — numerically unstable, expects probabilities
loss = nn.BCELoss()(torch.sigmoid(logits), targets.float())

# CORRECT — numerically stable, expects logits
loss = nn.BCEWithLogitsLoss()(logits, targets.float())
```

`BCEWithLogitsLoss` combines sigmoid and BCE in a single numerically stable operation. Always prefer it over manually calling `sigmoid` + `BCELoss`.

---

### 7. Targets are the wrong dtype for the loss

```python
# CrossEntropyLoss needs Long (int64) targets
targets = targets.long()          # class indices
loss = nn.CrossEntropyLoss()(logits, targets)

# BCEWithLogitsLoss needs Float targets
targets = targets.float()         # 0.0 or 1.0
loss = nn.BCEWithLogitsLoss()(logits, targets)

# MSELoss needs Float targets
targets = targets.float()
loss = nn.MSELoss()(predictions, targets)
```

Type mismatches raise a `RuntimeError` and are easy to fix — but "fix" means knowing which dtype each loss expects. Keep this mapping in your mental model.

---

### 8. Not separating train and val metrics correctly

A surprisingly common bug: computing val accuracy from `argmax(logits)` where `logits` came from the training loop (still in `model.train()` mode with dropout active). Always compute val metrics inside `model.eval()` + `torch.no_grad()`. Even more subtle: computing running accuracy as `correct / num_batches` (batch average) instead of `correct / num_samples` (sample average). With variable batch sizes or a partial final batch, these differ.

---

## Terms Used

**Logits** — The raw, unnormalized output of a neural network's final linear layer, before any activation function. Values can be any real number. Loss functions like `CrossEntropyLoss` and `BCEWithLogitsLoss` expect logits, not probabilities.

**`optimizer.zero_grad()`** — Resets all `.grad` tensors on parameters to zero. Required before each `loss.backward()` call in a standard training loop, because PyTorch accumulates gradients by default.

**`optimizer.step()`** — Applies the optimizer's update rule to each parameter using its current `.grad`. Moves parameters in the direction that reduces the loss.

**Learning rate (LR)** — A scalar that controls how large a step the optimizer takes in parameter space each iteration. Too large: diverges. Too small: trains slowly or stalls.

**Learning rate scheduler** — A wrapper around an optimizer that modifies the learning rate over training (typically decaying it). Examples: `StepLR`, `CosineAnnealingLR`, `OneCycleLR`.

**Gradient clipping** — Rescaling gradients so their global norm does not exceed a threshold before the optimizer step. Prevents exploding gradients from destabilizing training. Implemented by `torch.nn.utils.clip_grad_norm_`.

**Weight decay** — A regularization technique that adds a penalty proportional to the magnitude of parameters. Encourages smaller weights. In SGD this is equivalent to L2 regularization; in AdamW it is decoupled from the adaptive scaling.

**AdamW** — The preferred variant of the Adam optimizer that decouples weight decay from the adaptive gradient scaling. Standard choice for modern deep learning.

**`CosineAnnealingLR`** — A scheduler that decays the learning rate following a cosine curve from the initial value to `eta_min` over `T_max` steps.

**`CrossEntropyLoss`** — PyTorch's combined `log_softmax + NLLLoss` function for multi-class single-label classification. Expects raw logits as input.

**`BCEWithLogitsLoss`** — Binary cross-entropy loss that applies sigmoid internally. Used for binary or multi-label classification. Numerically more stable than `sigmoid + BCELoss`.

**`NLLLoss`** — Negative log-likelihood loss. Expects log-probabilities (i.e., the output of `log_softmax`). Equivalent to `CrossEntropyLoss` when paired with `log_softmax`.

**Overfitting** — When training loss decreases but validation loss plateaus or increases, meaning the model has memorized the training data without learning generalizable patterns.

**`model.train()` / `model.eval()`** — Methods that toggle training-specific behavior in modules like Dropout (on/off) and BatchNorm (batch stats vs. running stats). Must be set correctly before each phase.

**`torch.no_grad()`** — Context manager that disables gradient computation. Use during validation and inference to save memory and speed up forward passes.

**Epoch** — One complete pass through the training dataset. Training loss and validation metrics are typically logged once per epoch.

---

## Going Deeper

With the training loop solid, the next frontier is squeezing more out of your hardware. You've been training on whatever device PyTorch found — next you'll manage it explicitly.

**Rung 6 — Devices, Memory, and Mixed Precision** covers:
- Moving tensors and models between CPU and GPU deliberately, not by accident.
- Understanding why OOM errors happen and how to read the memory budget.
- Applying `torch.amp` mixed precision (float16/bfloat16) to get a significant speedup for free, with no accuracy loss on most tasks.

Bridge: you've already called `.to(device)` on the model and tensors — rung 6 explains what that actually means in memory, what happens when the GPU runs out, and how halving the numerical precision of activations more than halves the memory you need.

Additional topics to explore before moving on:
- **Gradient accumulation** — simulating a large batch size on a small GPU by accumulating gradients over multiple micro-batches before calling `optimizer.step()`.
- **Learning rate range test (LR finder)** — a technique for finding a good `max_lr` for `OneCycleLR` or a baseline LR for any optimizer.
- **Early stopping** — halting training when validation loss has not improved for N epochs, to save time and avoid overfitting.
- **PyTorch Lightning / Fabric** — thin wrappers that encode the training loop best practices (correct mode switching, logging, device movement) into a reusable structure so you stop writing the same boilerplate.
