Pytorch. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/pytorch/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/pytorch/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/pytorch/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/pytorch/high-level-lesson.md)
5. [Tensors As The Substrate](https://github.com/benstrumeyer/Study-Guide/blob/main/pytorch/lessons/L01-tensors-as-the-substrate.md)
6. [Autograd And The Computation Graph](https://github.com/benstrumeyer/Study-Guide/blob/main/pytorch/lessons/L02-autograd-and-the-computation-graph.md)
7. [The Nn Module Model](https://github.com/benstrumeyer/Study-Guide/blob/main/pytorch/lessons/L03-the-nn-module-model.md)
8. [Datasets Dataloaders And The Input Pipeline](https://github.com/benstrumeyer/Study-Guide/blob/main/pytorch/lessons/L04-datasets-dataloaders-and-the-input-pipeline.md)
9. [The Training Loop Losses And Optimizers](https://github.com/benstrumeyer/Study-Guide/blob/main/pytorch/lessons/L05-the-training-loop-losses-and-optimizers.md)
10. [Devices Memory And Mixed Precision](https://github.com/benstrumeyer/Study-Guide/blob/main/pytorch/lessons/L06-devices-memory-and-mixed-precision.md)
11. [Saving Loading And Reproducibility](https://github.com/benstrumeyer/Study-Guide/blob/main/pytorch/lessons/L07-saving-loading-and-reproducibility.md)
12. [Debugging And Profiling Training](https://github.com/benstrumeyer/Study-Guide/blob/main/pytorch/lessons/L08-debugging-and-profiling-training.md)
13. [Scaling Out Distributed Training](https://github.com/benstrumeyer/Study-Guide/blob/main/pytorch/lessons/L09-scaling-out-distributed-training.md)
14. [Compilation Inference And Deployment](https://github.com/benstrumeyer/Study-Guide/blob/main/pytorch/lessons/L10-compilation-inference-and-deployment.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/pytorch/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/pytorch/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/pytorch/dictionary.md)


Part 1. Index.

PyTorch, Deep Learning.
From "I ran a tutorial notebook" to "I build, train, and debug models and reason about performance."

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: tensors as the substrate
L02: autograd and the computation graph
L03: the nn module model
L04: datasets dataloaders and the input pipeline
L05: the training loop losses and optimizers
L06: devices memory and mixed precision
L07: saving loading and reproducibility
L08: debugging and profiling training
L09: scaling out distributed training
L10: compilation inference and deployment


Part 2. Rubric.

PyTorch, Deep Learning: Self Assessment Rubric (1, 10).

How to use this.

Be honest. PyTorch rewards depth over breadth, someone solid at level 5 who actually understands gradients will outperform someone who has touched level 8 but only by copy pasting code. Pick the highest level where you can do the thing without Googling the concept, then drop one level if you can't explain why it works. That's your number.

Verified against PyTorch 2.11.0 (current stable as of March 2026). Where exact behavior or limits matter, check the official docs, APIs in this space move fast.

Rubric.


Part 3. Concepts.

PyTorch, Deep Learning: Concepts Ladder.

PyTorch is the dominant research to production deep learning framework: dynamic computation graphs that feel like plain Python, a seamless path from single GPU experiments to multi GPU distributed training, and an increasingly complete compiler and deployment stack. The ladder below is the fastest honest route from "what is a tensor" to shipping a compiled, deployed model. Each rung builds on the one before it, skip one and the next will feel arbitrary.

Rung 1, Beginner Tensors as the Substrate.

Cluster: Tensor creation, dtype/shape/device attributes, indexing and slicing, elementwise math, reshape/view/permute, broadcasting rules, NumPy interop, contiguity.

A tensor is just a typed n dimensional array whose data lives in a contiguous (or strided) block of memory, with metadata, dtype, shape, stride, device, describing how to interpret it. PyTorch tensors look like NumPy arrays but carry device awareness (CPU, CUDA, MPS) and the machinery for automatic differentiation. Broadcasting lets you write math over entire batches with no Python loops, which is not just convenient but essential for GPU efficiency.

Handle: Build a tiny image normalization utility from scratch: load a batch of images into a tensor, reshape to, normalize per channel using broadcasting (no Python loops), and convert to/from NumPy, proving you can move data around in tensor space without reaching for a framework helper.

Rung 2, Beginner Autograd and the Computation Graph.

Cluster: requires grad, the dynamic computation graph, accumulation, leaf vs non leaf tensors, and, why gradients accumulate and must be zeroed. Reverse mode autodiff conceptually.

Every tensor op that involves a leaf records itself into a directed acyclic graph of Function nodes. Calling on a scalar loss walks that graph in reverse (reverse mode autodiff / backprop), accumulating on each leaf. Because PyTorch builds the graph dynamically, each forward pass constructs a fresh graph, Python control flow works naturally, at the cost of needing you to zero each step and use no grad/inference mode when you don't want the graph built at all.

Handle: Hand implement gradient descent on a scalar function and then on a one layer linear regression using only tensors + autograd (no nn, no optimizer): call, read, update weights manually, zero grads each step, and watch loss fall.

Rung 3, Novice The nn.Module Model.

Cluster: nn.Module, init vs forward, registered parameters and buffers, nn.Linear/Conv2d/activation/normalization layers, nn.Sequential, parameters and named parameters, train vs eval mode and how it changes Dropout/BatchNorm.

nn.Module is PyTorch's composable building block: you declare learnable tensors as nn.Parameter (or let sub modules do it), and the module system tracks them all so gives you everything an optimizer needs. Critically, train and eval are not cosmetic, Dropout actually drops activations in train mode and is a no op in eval; BatchNorm uses running statistics in eval and batch statistics in train. Confusing these is one of the most common silent bugs in PyTorch code.

Handle: Build an MLP and a small CNN as nn.Module subclasses, inspect every registered parameter and buffer by name, and demonstrate the train/eval toggle changing BatchNorm and Dropout behavior on the same input.

Rung 4, Novice Datasets, DataLoaders, and the Input Pipeline.

Cluster: Dataset (map style vs IterableDataset), len / getitem, DataLoader, batching, shuffle, collate fn, transforms, num workers and multiprocessing, pin memory, drop last, samplers.

The gap between a model that trains and one that trains efficiently almost always lives in the input pipeline. DataLoader abstracts batching and shuffling, but the real knobs are num workers (spawns separate processes to prefetch while the GPU trains) and (allocates tensors in pinned host memory for faster host to device transfers). A collate fn lets you handle variable length inputs that can't be naively stacked into a single tensor.

Handle: Write a custom Dataset for a folder of labeled examples with a transform pipeline and a custom collate fn for variable length inputs, then wire a DataLoader with and and confirm batches arrive correctly shaped on the GPU.

Rung 5, Intermediate The Training Loop, Losses, and Optimizers.

Cluster: The canonical loop (forward becomes loss becomes zero grad becomes backward becomes step), loss functions (CrossEntropyLoss vs, MSELoss, BCEWithLogitsLoss) and which expect raw logits, optimizers (SGD + momentum, Adam, AdamW), learning rate schedulers, gradient clipping, train/val split and metric tracking.

The canonical PyTorch training loop is five lines of intent with a hundred ways to get subtly wrong. The single most common mistake: using a loss that expects logits (e.g., CrossEntropyLoss, BCEWithLogitsLoss) after already applying softmax or sigmoid, producing numerically unstable or simply incorrect gradients. AdamW (Adam with decoupled weight decay) is the current default for most tasks. LR schedulers (CosineAnnealingLR, StepLR, OneCycleLR) sit outside the optimizer and must be ed at the right point in the loop.

Handle: Train the rung 3 CNN end to end on a real dataset: a clean train/validate loop with the correct logits aware loss, AdamW, a scheduler (cosine or step), gradient clipping via torch.nn.utils.clip grad norm, and per epoch validation metrics plotted to show convergence.

Rung 6, Intermediate Devices, Memory, and Mixed Precision.

Cluster: CUDA/MPS/CPU device management, and non blocking transfers, GPU memory model and the meaning of CUDA OOM, torch.amp.autocast + GradScaler, float16 vs bfloat16, when AMP helps (Tensor Cores) and when it doesn't, gradient accumulation to fit larger effective batches.

CUDA OOM is not a bug, it is information: your activation tensors, parameters, gradients, and optimizer states together exceed device memory. Mixed precision via torch.amp.autocast runs eligible ops (linear layers, convolutions) in float16 or bfloat16 (check current docs for hardware recommendations, bfloat16 is generally preferred on Ampere+ for its larger dynamic range), while keeping numerically sensitive ops in float32. GradScaler compensates for float16's limited range by scaling the loss up before backward and unscaling before the optimizer step. Gradient accumulation lets you simulate larger batch sizes by accumulating across N micro steps before calling.

Handle: Take the rung 5 training run and make it device agnostic and memory efficient: add torch.amp.autocast + GradScaler (verify loss and accuracy hold), add gradient accumulation, and deliberately trigger then diagnose a CUDA OOM, reporting peak memory via before and after.

Rung 7, Advanced Saving, Loading, and Reproducibility.

Cluster: state dict for model and optimizer, full training checkpoints (epoch, scheduler, scaler), torch.save/torch.load and the weights only security shift, map location for cross device loading, safetensors as a pickle free format, seeding (torch/numpy/python) and determinism caveats, strict vs non strict load state dict.

state dict is a plain OrderedDict of tensor names to tensors, it is the portable, version stable unit of model state. torch.load defaults to pickle based deserialization, which can execute arbitrary code on load; as of PyTorch 2.x the flag (which restricts deserialization to safe types) is strongly recommended and will eventually become the default. safetensors (from Hugging Face, now with native PyTorch distributed checkpointing support) is a zero pickle alternative that is also faster to load. Reproducibility requires seeding torch, numpy, and random and accepting that full determinism on CUDA may require at the cost of speed.

Handle: Implement resumable training: checkpoint model + optimizer + scheduler + scaler + epoch, kill the process mid run, and resume to bit similar continuation; load the same weights onto CPU via map location and with, noting why the insecure pickle default changed.

Rung 8, Advanced Debugging and Profiling Training.

Cluster: Diagnosing NaN/Inf loss, exploding/vanishing gradients, autograd.detect anomaly, gradient and activation inspection, the loss not decreasing checklist (LR, data leak, label/logit mismatch, frozen params), torch.profiler with the schedule (wait/warmup/active), reading CPU vs GPU time, finding dataloader bottlenecks and GPU underutilization.

NaN loss is almost never random, it has a cause: exploding gradients, a division by zero in a custom loss, a log of a negative number after bad initialization. re runs the forward pass with anomaly detection enabled, identifying the exact op that first produced a NaN and printing the Python stack trace. torch.profiler with a captures a steady state slice of training (skipping the noisy first steps) and produces a trace you can view in TensorBoard or Chrome trace viewer, revealing whether the GPU is starved waiting for data (fix: increase num workers, pin memory) or truly compute bound.

Handle: Take a deliberately broken training run (NaN loss + a starved GPU) and fix it methodically: use detect anomaly and gradient norm logging to localize the NaN, then use torch.profiler to prove the GPU is dataloader bound and raise utilization by tuning the input pipeline.

Rung 9, Expert Scaling Out, Distributed Training.

Cluster: Data parallelism vs model/parameter sharding, DistributedDataParallel (DDP) and the process group model, torchrun and rank/world size/local rank, DistributedSampler, gradient all reduce, when a model no longer fits one GPU and you need FSDP2 (sharded params/grads/optimizer states, DTensor/DeviceMesh), and the tradeoffs vs DDP.

DDP is the starting point: every rank holds a full model replica, processes its shard of the batch, and syncs gradients via all reduce after each backward pass. It scales well as long as a single replica fits in GPU memory. FSDP2 (the DTensor based successor to the original FSDP, available in recent PyTorch 2.x releases) shards parameters, gradients, and optimizer states across ranks, making it possible to train models that are a multiple of single GPU size. torchrun is the current launcher (replacing the deprecated torch.distributed.launch); it sets RANK, LOCAL RANK, and WORLD SIZE automatically. DistributedSampler ensures each rank sees a non overlapping partition of the dataset.

Handle: Convert the single GPU run to multi GPU DDP launched with torchrun (correct DistributedSampler, per rank logging, only rank 0 checkpointing), confirm near linear throughput scaling, then articulate exactly when you'd reach for FSDP2 instead and what it shards.

Rung 10, Master Compilation, Inference, and Deployment.

Cluster: torch.compile (TorchDynamo graph capture, AOTAutograd, TorchInductor) and graph breaks, eval/inference mode serving patterns, torch.export producing a portable strict graph, AOTInductor for ahead of time compiled shared library artifacts, ExecuTorch for edge/on device ( files via lightweight C++ runtime), TorchServe for HTTP based managed serving, quantization for inference, and why TorchScript is considered legacy.

torch.compile is a JIT path: TorchDynamo captures Python bytecode into an FX graph using CPython frame evaluation hooks, AOTAutograd traces the backward ahead of time, and TorchInductor emits fused kernels (via OpenAI Triton on NVIDIA/AMD GPUs). Graph breaks, points where Dynamo can't trace and falls back to Python, are the main source of compile overhead and reduced speedup; the goal is to eliminate them. torch.export is the strict, portable alternative: it produces a fully serializable graph (no Python fallback) that can be handed off to AOTInductor (compiles to a shared library for server side non Python runtimes), TorchServe (HTTP serving with autoscaling), or ExecuTorch (edge devices and microcontrollers via a tiny C++ runtime). TorchScript  predates this stack and is in maintenance mode, prefer torch.export for new work.

Handle: Take a trained model to a deployable artifact: accelerate it with torch.compile and measure the speedup, capture a portable graph with torch.export, and pick the right serving target (AOTInductor compiled artifact, TorchServe, or ExecuTorch for edge) for a stated latency/footprint budget, justifying the choice.


Part 4. High Level Lesson.

PyTorch, The Complete Deep Learning Ladder.

PyTorch is the dominant research to production deep learning framework: dynamic computation graphs that feel like plain Python, a smooth path from single GPU experiments to multi GPU distributed training, and an increasingly complete compiler and deployment stack. This lesson takes you from "what is a tensor" to shipping a compiled, deployed model, in ten levels. Each level builds on the one before it, the mental model from Level 1 (memory + metadata) recurs all the way through Level 10 (compiled graphs are just another layer of metadata on top of the same tensors).

By the end you will be able to: build and inspect any model as a tree of nn.Modules, feed it efficiently with Dataset/DataLoader, train it correctly with the right loss/optimizer/scheduler contract, run it fast and memory safely with mixed precision, checkpoint and resume it safely, debug and profile it when it breaks, scale it across many GPUs, and finally compile, export, and deploy it to a server or an edge device.

How to use this lesson: Read it top to bottom once, then use it as a spoken Q&A reference, ask to go deeper on any concept, ask for the code pattern for any pitfall, or ask to be quizzed level by level. Everything you need is self contained here; no other file is required.

The 10 Level Map.

Level 1, Beginner Tensors as the Substrate.

Cluster: Tensor creation, dtype/shape/device attributes, indexing and slicing, elementwise math, reshape/view/permute, broadcasting rules, NumPy interop, contiguity.

Teaching.

A tensor is not magic, it's a typed n dimensional view into a flat block of memory. Picture a long strip of numbers laid end to end: that strip is the Storage, a raw byte buffer. A "frame" laid over the strip, four numbers called shape, stride, dtype, device, tells PyTorch how to read that flat strip as an n dimensional array. Reshaping, transposing, slicing are mostly manipulations of the frame, not the strip, which is why they're often instantaneous and zero copy.

Shape and stride. shape gives the logical dimensions, e.g. stride says how many elements to skip in memory to advance one position along each dimension; for a contiguous row major float32 tensor, stride is. Transpose it (x.T) and you get shape with stride, same storage, zero copy, but now non contiguous: the stride no longer matches what row major layout for that shape would produce.

Contiguity matters because requires it (it demands a genuine zero copy reinterpretation) while will silently copy if needed. forces a fresh, standard layout copy when one is required, and is a no op otherwise. When in doubt, use reshape; use view when you want a hard guarantee that no copy happened.

dtype encodes the element type: float32 (4 bytes, the default for weights), float16/bfloat16 (2 bytes, used in mixed precision, more on this in Level 6), int64/long (indices, class labels), uint8 (raw pixels), bool (masks). Python floats default to float32 in PyTorch, not 64 bit, a deliberate memory/compute tradeoff. Watch for integer division: performs integer division and silently returns garbage; cast to float first.

device is part of a tensor's identity. Tensors on different devices (cpu, cuda, mps) cannot be combined, PyTorch errors loudly rather than silently moving data. Always resolve a device once  and move both model and data to it explicitly.

Broadcasting lets you write math over batches with zero Python loops, essential for GPU efficiency. The rule, applied right to left: prepend 1s to the shorter shape; two dimensions are compatible if equal or one of them is 1 (the size 1 dimension "stretches" for free, no copy); anything else errors. A tensor plus a tensor broadcasts to without ever materializing a bigger intermediate array. The classic trap is misplacing the singleton dimension: a per channel mean will not broadcast correctly against an image tensor, you must reshape it to first so the broadcast aligns on the channel axis rather than the trailing (width) axis.

NumPy interop has a sharp edge: always copies; shares memory (zero copy, CPU only, mutating one mutates the other). Going the other way, fails on a CUDA tensor or a tensor that requires grad, the fix is always the same chain.

Prove it: Build a tiny image normalization utility from scratch, load a batch of images into a tensor, reshape to, normalize per channel using broadcasting (no Python loops), and convert to/from NumPy.

Level 2, Beginner Autograd and the Computation Graph.

Cluster: requires grad, the dynamic computation graph, accumulation, leaf vs non leaf tensors, and, why gradients accumulate and must be zeroed, reverse mode autodiff conceptually.

Teaching.

Think of training as descending a foggy mountain by feel: you can't see the whole valley, only the slope under your feet, so you take a small step downhill and re evaluate. The "slope" is the derivative of the loss with respect to every parameter simultaneously, and the loss is a composition of hundreds of operations. PyTorch computes all those derivatives at once using reverse mode automatic differentiation (autograd).

requires grad is the flag: any tensor with causes autograd to record every subsequent operation into a computation graph, a directed acyclic graph where nodes are Function objects (e.g. MulBackward0) and edges are tensor dependencies. This graph is built dynamically, define by run, there's no separate compile step; ordinary Python control flow (loops, conditionals) just works, and a fresh graph is constructed on every forward pass.

Leaf vs non leaf. A leaf tensor is one you created directly (not the output of an operation) with, these are your parameters, and after their gradients land in. A non leaf tensor is the output of an operation; it has a grad fn pointing to the Function that produced it, but its is None by default (call before backward if you need to inspect it).

and the chain rule. Calling on a scalar loss walks the graph in reverse, starting from, applying the chain rule at every node: if, then. This is efficient precisely because there's one scalar output (the loss) and millions of inputs (the parameters), reverse mode computes all of them in a single backward pass. Calling on a non scalar tensor without a gradient argument raises an error; in practice this usually means you forgot a or.

Gradients accumulate, this is the single most important fact in this level. Every call adds to whatever is already in; it does not replace it. This is deliberate (it's what makes gradient accumulation across micro batches possible in Level 6), but it means you must call (or ) before every new backward pass, or gradients silently become the sum of all previous steps and training destabilizes.

The three grad modes. Default (grad mode) records everything. disables recording for a block, the resulting tensors can still be fed into later autograd tracked code. is stricter and faster: it also skips view tracking and version counter bookkeeping, but tensors created inside it cannot later be used in a graph outside it. Rule of thumb: use inference mode for pure inference/serving, no grad when you need the resulting "plain" tensors elsewhere (e.g., manual parameter updates).

severs a single tensor from the graph (shares storage, no grad fn, ), useful for pulling one value out of a computation without wrapping a whole block in no grad.

The manual training loop (no nn, no optimizer) makes the ritual explicit:

Step 4 must be wrapped in no grad, otherwise creates a brand new non leaf tensor named w, and next iteration's gradients flow through the update arithmetic itself, which is wrong and grows the graph unboundedly.

Prove it: Hand implement gradient descent on a scalar function, then on a one layer linear regression, using only tensors + autograd (no nn, no optimizer): call, read, update weights manually, zero grads each step, and watch loss fall.

Level 3, Novice The nn.Module Model.

Cluster: nn.Module, init vs forward, registered parameters and buffers, nn.Linear/Conv2d/activation/normalization layers, nn.Sequential, parameters and named parameters, train vs eval mode and how it changes Dropout/BatchNorm.

Teaching.

nn.Module is a Matryoshka doll: every model is a tree of modules, each of which may contain more modules. Assign a sub module or nn.Parameter as an attribute in init, and nn.Module's setattr machinery auto registers it into one of four internal dicts ( parameters, buffers, modules, hooks). This registration is why, and / all work recursively across the whole tree with zero extra code from you, as long as you obey the contract: declare structure in init, do computation in forward, never assign a raw tensor when you mean to register it.

Parameters vs buffers. A parameter (nn.Parameter) has by default and appears in, exactly what an optimizer consumes; change it, it learns. A buffer  is part of model state, saved in state dict, moved by, but never touched by the optimizer. BatchNorm's running mean/running var are the canonical buffer: updated during the forward pass itself, not by gradient descent. The most common beginner bug: assigning a plain tensor  instead of registering it as a buffer, it becomes invisible to, silently staying on CPU after, and the next forward pass either crashes with a device mismatch or, worse, silently computes something wrong.

init vs forward. init declares structure only, no data flows. forward runs the computation and is invoked via, never directly, calling bypasses call, which is what fires registered hooks.

train/eval recursively flip a self.training boolean across the entire module tree. This is not cosmetic: Dropout randomly zeroes activations (scaling survivors by ) only in train mode; it's a no op in eval. BatchNorm normalizes using the current batch's statistics in train mode (and updates its running mean/var buffers via an exponential moving average as a side effect), but uses the frozen running statistics in eval mode, giving a single eval sample the same normalization it would have received in a large batch. Forgetting before validation or serving means Dropout adds noise to predictions and BatchNorm computes statistics from a single sample "batch," both silent correctness bugs.

The standard toolkit: (registers and ), nn.Conv2d, activations (nn.ReLU, nn.GELU), nn.LayerNorm. nn.Sequential chains layers that each take and return exactly one tensor, it cannot express branching (e.g., a residual ), which requires a proper nn.Module subclass with custom forward.

walks every parameter and buffer in the tree and moves the underlying storage; a plain unregistered tensor is left behind, silently. It moves the model, you must separately move every input tensor in the training loop, or you'll hit a device mismatch RuntimeError.

Freezing a submodule: set for its parameters. This removes it from the graph (no gradient computed) but it still shows up in, filter it out explicitly when constructing the optimizer, or the frozen params just sit there uselessly (harmless, but wasteful).

Prove it: Build an MLP and a small CNN as nn.Module subclasses, inspect every registered parameter and buffer by name via named parameters/named buffers, and demonstrate the train/eval toggle changing BatchNorm and Dropout behavior on the same input.

Level 4, Novice Datasets, DataLoaders, and the Input Pipeline.

Cluster: Dataset (map style vs IterableDataset), len / getitem, DataLoader, batching, shuffle, collate fn, transforms, num workers and multiprocessing, pin memory, drop last, samplers.

Teaching.

Picture a sushi chef (your GPU) who can plate twenty pieces a minute, fed by a single messenger walking fish over one at a time. The chef finishes, looks up, and waits. The bottleneck is never the chef, it's the supply chain. Dataset and DataLoader are that supply chain, and getting them wrong means a $10,000 GPU sits idle most of the time.

Map style Dataset (the common case) implements len and, random access, which is what enables shuffling and worker splitting. IterableDataset implements iter instead, for streams too large or unindexable to random access (live sensors, database cursors); it has no built in shuffle (you shuffle inside iter yourself) and each parallel worker gets its own copy of the iterator, so you must manually shard the stream with get worker info to avoid duplicating data.

What DataLoader actually does, per iteration: draws indices (sequential, shuffled, or via a custom Sampler) becomes calls for each, possibly in parallel worker processes becomes passes the resulting list through collate fn to assemble a batch becomes optionally pins memory becomes yields the batch.

num workers spawns subprocesses that prefetch data while the GPU trains on the previous batch, overlapping I/O with compute. On Linux/macOS workers are forked (cheap, copy on write); on Windows they are spawned, a fresh interpreter re imports your whole script, which makes the guard mandatory on Windows (its absence causes infinite recursive worker spawning) and merely good practice on Linux. More workers isn't always faster, each has startup and memory cost; profile with num workers in rather than assuming.

allocates batch tensors in page locked (non swappable) host RAM, letting the GPU's DMA engine copy directly without an intermediate buffer, and it's the prerequisite for transfers, which let the host to device copy overlap with GPU computation instead of blocking. Only meaningful with CUDA; guard it with.

collate fn merges a list of getitem outputs into a batch. The default recursively torch.stacks same shaped tensors, it breaks the instant samples differ in shape (variable length sequences, differently sized images), raising. A custom collate fn pads (e.g. via pad sequence) or otherwise reconciles shapes before stacking.

Samplers control index order: RandomSampler (shuffle), SequentialSampler, WeightedRandomSampler (oversamples minority classes for imbalanced data), DistributedSampler (non overlapping per rank partition, covered in Level 9). Note on the DataLoader is incompatible with providing a custom sampler, shuffling responsibility belongs to one or the other, never both.

Other knobs: drop last discards a small final batch (important if the model uses BatchNorm, which is unstable on tiny batches); keeps worker processes alive across epochs (avoids re spawn cost, valuable on Windows or when init is expensive); prefetch factor controls how many batches each worker queues ahead of time.

Prove it: Write a custom Dataset for a folder of labeled examples with a transform pipeline and a custom collate fn for variable length inputs, then wire a DataLoader with and and confirm batches arrive correctly shaped on the GPU.

Level 5, Intermediate The Training Loop, Losses, and Optimizers.

Cluster: The canonical loop (forward becomes loss becomes zero grad becomes backward becomes step), loss functions (CrossEntropyLoss vs, MSELoss, BCEWithLogitsLoss) and which expect raw logits, optimizers (SGD + momentum, Adam, AdamW), learning rate schedulers, gradient clipping, train/val split and metric tracking.

Teaching.

Coaching an athlete has a ritual: show a challenge, score the failure, wipe the whiteboard, diagnose why, give corrections. Skip wiping the whiteboard and today's corrections tangle with yesterday's. That's the training loop:

The loss function contract is where most silent bugs live. The model's raw output is called logits, unnormalized scores, not probabilities. nn.CrossEntropyLoss internally fuses log softmax + NLLLoss and expects raw logits with integer class index targets; if you pre apply softmax yourself, you're feeding near 0/near 1 probabilities through an internal log softmax a second time, which mangles the gradient signal, the loss still decreases, just toward the wrong objective, with no error raised. nn.NLLLoss is the explicit two step version, it wants log probabilities (output of log softmax yourself), useful when you need those log probs for something else (e.g. beam search). nn.BCEWithLogitsLoss fuses sigmoid + binary cross entropy for binary/multi label problems and, likewise, expects raw logits, never pre apply sigmoid, and never confuse it with the plain nn.BCELoss, which wants probabilities and is numerically less stable. nn.MSELoss is for regression with no activation constraint. Dtype matters too: CrossEntropyLoss wants long integer targets; BCEWithLogitsLoss and MSELoss want float targets.

Optimizers read and apply an update rule. SGD with momentum accumulates a velocity vector that smooths noisy gradients, competitive with Adam on vision tasks when well tuned, but sensitive to learning rate. Adam maintains per parameter running means of gradients (first moment) and squared gradients (second moment) for an adaptive per parameter learning rate, much more forgiving of LR choice. AdamW fixes a subtle Adam bug: Adam's weight decay was entangled with its adaptive scaling, so larger gradient parameters got disproportionately less regularization; AdamW decouples weight decay, applying it directly to the parameters. AdamW is the current default for both transformers and CNNs.

LR schedulers live in torch.optim.lr scheduler and step after. StepLR multiplies LR by gamma every step size epochs, blunt but predictable. CosineAnnealingLR decays smoothly along a cosine curve to eta min over T max steps, a strong default when you know your epoch count. OneCycleLR ramps LR up then back down within a single run and, the exception to the rule, steps per batch, not per epoch, requiring steps per epoch at construction. Stepping the wrong scheduler at the wrong cadence (per batch vs per epoch) is a real and easy mistake.

Gradient clipping  computes the global L2 norm across all gradients and, if it exceeds max norm, rescales all of them proportionally (preserving relative magnitudes), called after, before. It guards against a single bad batch sending parameters somewhere the model never recovers from. Its return value (the pre clip norm) is itself a valuable health signal worth logging, silent clipping can mask an ongoing explosion.

Train/val discipline: for the training loop (Dropout active, BatchNorm uses batch stats), + for validation (Dropout off, BatchNorm uses running stats, no graph built). Track training loss (is it fitting?), validation loss (is it generalizing?), and validation accuracy. Training loss falling while validation loss rises means overfitting.

Prove it: Train the Level 3 CNN end to end on a real dataset: a clean train/validate loop with the correct logits aware loss, AdamW, a scheduler (cosine or step), gradient clipping, and per epoch validation metrics plotted to show convergence.

Level 6, Intermediate Devices, Memory, and Mixed Precision.

Cluster: CUDA/MPS/CPU device management, and non blocking transfers, GPU memory model and the meaning of CUDA OOM, torch.amp.autocast + GradScaler, float16 vs bfloat16, when AMP helps (Tensor Cores) and when it doesn't, gradient accumulation to fit larger effective batches.

Teaching.

Your GPU is a small, blazingly fast desk; CPU RAM is the filing cabinet across the room. Training happens on the desk; a CUDA OOM is simply the desk being full, it is information, not mysterious failure: your activations, parameters, gradients, and optimizer states together exceed device memory.

The CUDA memory model. PyTorch uses a caching allocator: it requests large blocks from CUDA up front and sub allocates internally, avoiding slow per tensor driver round trips. Allocated memory is bytes held by live tensors; reserved memory is everything PyTorch has claimed from CUDA, including free chunks still sitting in its cache. gives the peak since the last reset; the gap between reserved and allocated often signals fragmentation, memory technically free but not contiguous enough to satisfy a new request (try before reducing batch size). Memory peaks during backward, not forward, the graph keeps all forward activations alive until backprop consumes them; after /zero grad, the graph is released and allocation drops sharply. Forgetting zero grad, or accumulating loss (a graph attached tensor) instead of in a Python list, silently grows memory across steps.

non blocking transfers. With upstream, starts the host to device DMA asynchronously, the CPU moves on immediately, and the GPU correctly waits via CUDA stream ordering when the data is actually needed. This overlaps data movement with compute. Without pinned memory, silently degrades to a synchronous copy.

Mixed precision: the mechanism. Modern GPUs (Volta+) have Tensor Cores, dedicated matmul units roughly 2x faster on 16 bit inputs. is a context manager that automatically casts eligible ops (matmuls, convolutions, linear layers) to the lower precision dtype while leaving numerically sensitive ops (reductions, softmax, loss computation) in float32, you never cast anything by hand. float16 has 10 mantissa bits but a narrow exponent range, so gradients can genuinely underflow to zero, this is what GradScaler exists to fix: it multiplies the loss by a dynamic scale factor before (making gradients survive fp16 arithmetic), then unscales before the optimizer step; it also detects inf/NaN gradients, skips that step, and shrinks the scale factor, growing it back when batches are clean. bfloat16 has the same 8 bit exponent width as float32 (so the same dynamic range, underflow is rare) but fewer mantissa bits; it does not need and should not use GradScaler, bfloat16 is generally preferred on Ampere+ GPUs and TPUs, while float16 may still edge out on older Tensor Core hardware. The modern unified API is device agnostic: and, the older namespace is deprecated.

Gradient accumulation simulates a larger batch than fits in memory: run N forward/backward passes without calling, letting accumulate, then step once, effective batch size =. Critically, divide the loss by N before, otherwise gradient magnitude scales with N and throws off everything the optimizer was calibrated for (momentum, weight decay, adaptive moments). With GradScaler, call / only at the accumulation boundary, never mid accumulation, changing the scale factor partway through corrupts the accumulated gradients' consistency.

Prove it: Take the Level 5 training run and make it device agnostic and memory efficient: add torch.amp.autocast + GradScaler (verify loss/accuracy hold), add gradient accumulation, and deliberately trigger then diagnose a CUDA OOM, reporting peak memory via before and after.

Level 7, Advanced Saving, Loading, and Reproducibility.

Cluster: state dict for model and optimizer, full training checkpoints (epoch, scheduler, scaler), torch.save/torch.load and the weights only security shift, map location for cross device loading, safetensors as a pickle free format, seeding (torch/numpy/python) and determinism caveats, strict vs non strict load state dict.

Teaching.

Copying a novel by hand, if your pen runs dry mid chapter, you can resume from the last sentence, if you also noted the chapter, the style guide, and your bookmark. A training run has the equivalent state beyond the weights: the optimizer's momentum (built over thousands of steps), the scheduler's internal step counter, the AMP scaler's calibrated scale factor, and the epoch counter. Lose any of them and you don't resume, you silently restart with degraded state.

state dict is the portable unit: returns a plain OrderedDict mapping names to tensors, no class references, no bytecode, so it survives class renames and Python version drift in a way saving the whole model object cannot. Save state dict, never the raw model object ( ties the file to the exact importable class path forever). (the default) demands exact key correspondence, raising on any mismatch; returns instead of raising, useful for loading a pretrained backbone under a different head, dangerous as a silent default in production. Optimizers, schedulers, and GradScaler all have their own state dict/load state dict too, and skipping any of them means Adam restarts with zero momentum (a visible loss spike) or the scheduler resets its clock.

torch.save/torch.load and the security shift. torch.save serializes via Python's pickle, which can embed arbitrary callables, deserializing an untrusted file can execute arbitrary code, equivalent to running an unsigned executable. As of PyTorch 2.6, is the default for torch.load, it restricts deserialization to tensors and primitive types/containers, raising on anything else. This addressed a real vulnerability (CVE 2025 32434 affected ≤2.5.1's pickle based loading). If your checkpoint contains only tensors/primitives (as a well structured one should), just works; for a custom class you must explicitly allowlist it via rather than falling back to, which throws away the protection.

map location redirects device placement on load, e.g. loads a GPU saved checkpoint onto a CPU only machine. The idiomatic pattern: load onto CPU, load state dict, then call, but note that after loading optimizer state on CPU, its internal tensors (momentum buffers) stay on CPU and must be moved explicitly by looping over, since on the model doesn't touch the optimizer.

safetensors (Hugging Face) is a zero pickle format: a JSON header plus raw tensor data at fixed offsets, memory mappable, fast, supports lazy/partial loading, cross language. Its limitation: it stores only tensors, not the integers/Python scalars a full checkpoint dict needs (epoch, best val loss), store weights as and small metadata separately.

Seeding and determinism, honestly. Reproducibility requires seeding four independent generators: Python's random, NumPy, torch.manual seed (CPU + current device CUDA), and torch.cuda.manual seed all (all devices), plus a worker init fn to seed each DataLoader worker independently, since they don't inherit the main process's RNG state automatically. Even with identical seeds, GPU ops are not bitwise deterministic by default: floating point reduction order varies with parallelism, cuDNN autotunes and may pick a different algorithm run to run, cuBLAS workspace algorithms depend on runtime memory alignment. (plus, and the CUBLAS WORKSPACE CONFIG env var set before importing torch) requests strict determinism, raising on any op lacking a deterministic kernel. The honest caveat: determinism is not guaranteed across PyTorch versions, CUDA versions, or hardware generations, track your environment (torch. version, CUDA version, GPU model) alongside experiment logs; that is the reproducibility that actually matters for most purposes. For truly bit identical resume you must also save/restore RNG state itself (, plus Python's and NumPy's).

Resumable training pattern: checkpoint model + optimizer + scheduler + scaler + epoch + best val loss in one flat dict; write atomically (temp file + os.replace) so a mid write crash can't corrupt the checkpoint; on resume, (an off by one here silently re runs the last completed epoch).

Prove it: Implement resumable training: checkpoint model + optimizer + scheduler + scaler + epoch, kill the process mid run, and resume to bit similar continuation; load the same weights onto CPU via map location and with, noting why the insecure pickle default changed.

Level 8, Advanced Debugging and Profiling Training.

Cluster: Diagnosing NaN/Inf loss, exploding/vanishing gradients, autograd.detect anomaly, gradient and activation inspection, the loss not decreasing checklist (LR, data leak, label/logit mismatch, frozen params), torch.profiler with the schedule (wait/warmup/active), reading CPU vs GPU time, finding dataloader bottlenecks and GPU underutilization.

Teaching.

An experienced mechanic diagnosing a car that won't start has a checklist, battery, then fuel, then spark, because every symptom has a finite cause set. Training failures split into two families requiring completely different tools: numerical failures (NaN/Inf loss, exploding/vanishing gradients, bugs in the graph itself) and throughput failures (the model learns, but slowly, because the GPU sits idle waiting for data). Using the profiler to chase a NaN is like checking tyre pressure for a transmission fault.

How NaNs propagate. PyTorch evaluates eagerly, so a NaN born mid graph (e.g., then ) silently flows forward through every downstream op. By the time runs, every parameter's gradient is NaN, and one overwrites every weight with NaN, the loop keeps printing forever with no crash. The NaN's origin may be several layers upstream of where you first notice it.

solves this: it re runs the backward pass with extra bookkeeping so every backward function checks its own output for NaN/Inf and, if found, raises a RuntimeError with a stack trace pointing at the forward operation that produced the corresponding problematic node, e.g. "LogBackward0 returned nan" pointing straight at your line. This roughly doubles compute/memory cost, use only for debugging, gate it behind a flag, never leave it on in production. When the traceback is unhelpfully generic, bisect manually: run one sample forward, print after each layer until True appears.

Gradient norms as a health signal. The L2 norm of a parameter's gradient tells you how hard it's being pushed. In a healthy run, norms are roughly stable or slowly decreasing and similar in magnitude across layers; a sudden spike to inf means an explosion in progress, a sudden drop to zero means gradient flow stopped there (often from an accidental or stray no grad block upstream, the loss still falls, but only downstream parameters ever learn, a subtle bug). clip grad norm conveniently returns the pre clip total norm, log it every step; clipping without watching this number can silently mask an ongoing explosion, making training look stable while taking tiny, wrong direction steps.

The loss not decreasing checklist (work through in order before assuming a deep bug): (1) learning rate wrong, too high oscillates/explodes, too low crawls or stalls; (2) data leak, fit any statistics (mean/std/vocab) on train only, split before computing anything; (3) label/logit mismatch, the silent killer from Level 5: feeding softmax output into CrossEntropyLoss; (4) frozen parameters, check after the first backward to catch an accidentally frozen layer; (5) wrong reduction, instead of scales the loss (and gradients) by batch size, causing apparent explosions that are really just a scale mismatch; (6) zero grad ordering, called after step instead of before accumulates gradients across batches.

torch.profiler attaches to PyTorch's dispatch layer and CUDA event system, recording per operator CPU time (Python call to kernel return) and, separately, CUDA time (actual GPU kernel execution, asynchronous, so these two numbers diverge meaningfully). The schedule (wait, warmup, active, repeat) controls which steps get recorded: wait steps run normally (profiler off), warmup steps trace but discard (draining CUDA context/JIT startup noise), active steps are the ones you actually analyze. A typical setting is. must be called once per iteration, after, calling it elsewhere desynchronizes the schedule.

Reading CPU vs GPU time distinguishes the two situations that matter: if GPU kernel time ≈ wall time and CPU time is small, you're compute bound, optimize the model. If CPU time dominates with visible gaps between GPU kernel bursts, you're data bound, the tell tale trace pattern is a long DataLoader. iter /collate fn span, a brief GPU burst, then another long idle gap. gives real time utilization; 20 30% during training screams dataloader bound, while a well fed run should sustain 80 95%+. The fix is the Level 4 toolkit: raise num workers, enable pin memory, add (its absence causes a worker respawn stall at the top of every epoch, invisible unless you're looking for it).

Prove it: Take a deliberately broken training run (NaN loss + a starved GPU) and fix it methodically: use detect anomaly and gradient norm logging to localize the NaN, then use torch.profiler to prove the GPU is dataloader bound and raise utilization by tuning the input pipeline.

Level 9, Expert Scaling Out, Distributed Training.

Cluster: Data parallelism vs model/parameter sharding, DistributedDataParallel (DDP) and the process group model, torchrun and rank/world size/local rank, DistributedSampler, gradient all reduce, when a model no longer fits one GPU and you need FSDP2 (sharded params/grads/optimizer states, DTensor/DeviceMesh), and the tradeoffs vs DDP.

Teaching.

Baking hundreds of loaves for a banquet: hire more bakers, give each the identical recipe, split the dough, and at day's end average everyone's technique notes, that's DDP: every worker holds a full model replica, processes its own data shard, and gradients are averaged (all reduced) after backward. Now imagine the recipe itself is too big to fit on any one workbench, you tear it into pages and hand different bakers different pages, who must coordinate mid bake, that's FSDP2: each worker owns only a shard of parameters, gradients, and optimizer state. The dividing line is memory: if the model fits on one GPU with room for activations and optimizer state, start with DDP; if it doesn't, reach for FSDP2.

The process group model. Every distributed process calls, which connects all processes into a process group, the scope within which collective operations (all reduce, all gather, broadcast, barrier) happen. Each process gets a rank (0 to world size−1, globally unique) and knows the world size; on a single machine, local rank maps directly to a physical GPU index. nccl is the standard GPU backend (fast, NVLink/PCIe aware); gloo is the CPU fallback, useful for debugging without GPUs. torchrun (replacing the deprecated torch.distributed.launch) sets RANK, LOCAL RANK, WORLD SIZE, MASTER ADDR, MASTER PORT automatically, your script just reads them from the environment.

DDP mechanics. At construction, DDP broadcasts rank 0's weights to every other rank so all replicas start identical, then registers backward hooks on every parameter. During backward, as each gradient becomes ready, DDP groups them into fixed size buckets (default 25 MB) and launches an asynchronous all reduce per bucket as soon as it fills, averaging that bucket's gradients across all ranks and writing the mean back everywhere. Because bucket all reduces fire while earlier layers are still computing their gradients, communication overlaps with compute, this overlap is what makes DDP fast. By the time backward finishes, every rank holds identical averaged gradients, so a plain on each rank keeps replicas in lockstep with zero explicit synchronization. Access the raw underlying module via ddp model.module, essential for checkpointing (saving directly prefixes every key with module., breaking later loads into a plain model).

DistributedSampler partitions dataset indices so each rank sees a disjoint slice per epoch. Two non negotiable rules: pass to the DataLoader itself (the sampler owns shuffling), and call at the top of every epoch loop, the sampler seeds its shuffle from the epoch number, so skipping this means every epoch sees the identical permutation, silently defeating shuffling for the entire run.

FSDP2 (torch.distributed.fsdp.fully shard, stable since 2.4+) represents sharded parameters as DTensors, a distributed tensor abstraction carrying placement metadata across a DeviceMesh. It shards parameters, gradients, and optimizer states per parameter across ranks (unlike FSDP1's flat buffer approach, which is deprecated as of 2.11). Mechanically: pre forward hooks all gather the full parameter tensors from all shards just before they're needed, the forward runs normally, the unsharded copy is immediately freed, you're back to holding only your shard. The same gather and free cycle repeats for backward; afterward gradients are reduce scattered (reduced and re sharded in one op) and the optimizer step runs on the local shard only. Peak memory at the gather window briefly touches full parameter size per layer, but with prefetching this overlaps with compute of the previous layer, keeping steady state peak well below full model cost. Critical ordering pitfall: the optimizer must be constructed after, constructing it first hands the optimizer references to the pre sharding (unsharded) parameters, which go stale once sharding happens.

When to reach for which: model comfortably fits + margin for activations/optimizer state becomes DDP (simpler, lower overhead). Model barely fits but optimizer state tips it over becomes FSDP2, potentially sharding just the outer module. Model doesn't fit at all becomes FSDP2, full shard. Frozen parameters (PEFT/LoRA) becomes FSDP2's per parameter sharding handles this more cleanly than FSDP1 ever did.

Practical pitfalls beyond the mechanics: log and checkpoint only from rank 0, guarded by so other ranks don't race ahead of a write; scaling GPU count scales effective batch size too (per rank batch no world size), decide your target effective batch size first and divide, and consider scaling learning rate accordingly; is required for models with conditional/branching forward paths but adds a real per step graph traversal cost, prefer restructuring the model to avoid it, or use when the graph truly never changes shape.

Prove it: Convert the single GPU run to multi GPU DDP launched with torchrun (correct DistributedSampler, per rank logging, only rank 0 checkpointing), confirm near linear throughput scaling, then articulate exactly when you'd reach for FSDP2 instead and what it shards.

Level 10, Master Compilation, Inference, and Deployment.

Cluster: torch.compile (TorchDynamo graph capture, AOTAutograd, TorchInductor) and graph breaks, eval/inference mode serving patterns, torch.export producing a portable strict graph, AOTInductor for ahead of time compiled shared library artifacts, ExecuTorch for edge/on device ( files via lightweight C++ runtime), TorchServe for HTTP based managed serving, quantization for inference, and why TorchScript is considered legacy.

Teaching.

A trained model is a recipe written in Python, flexible for iterating, not how you run a restaurant kitchen at scale. Deployment translates the recipe into a standard operating procedure. Every choice here trades off four quantities: latency (one request, end to end), throughput (requests/second, batching raises this but raises per item latency too), footprint (binary size + memory), and portability (which hardware/OS the artifact runs on).

torch.compile is three cooperating layers, not one thing. TorchDynamo intercepts your function at the Python bytecode level (via CPython frame evaluation hooks), traces the ops it sees into an FX graph, and installs guards, runtime assertions about shapes/dtypes/values that were true at capture time. Later calls check the guards; if they hold, Python is skipped entirely in favor of the cached compiled kernel; if a guard fails (e.g., a new batch size), Dynamo recompiles. AOTAutograd sits below Dynamo, jointly tracing forward and backward ahead of time (via joint graph tracing) so the next layer can fuse optimizations across both directions, for inference only compilation the backward graph is simply discarded. TorchInductor is the code generation backend: it lowers the ATen level FX graph into Triton kernels (CUDA/AMD) or C++/OpenMP (CPU), performing operator fusion and, in mode, benchmarking multiple kernel candidates to pick the fastest for your specific hardware.

Graph breaks happen when Dynamo hits Python it can't trace, data dependent control flow like, calls into unsupported C extensions, print side effects mid forward. Dynamo compiles what it captured, drops to Python for the untraceable piece, resumes tracing after. Breaks aren't fatal but they're boundaries that block cross boundary kernel fusion, a model riddled with breaks may see near zero speedup because the GPU keeps getting starved by Python round trips. Diagnose with; demand zero tolerance with, which raises loudly instead of silently splitting.

torch.export takes the opposite stance from torch.compile: no guards, no Python fallback, ever. It traces exhaustively and produces an ExportedProgram, a self contained, serializable, portable data structure (an ATen level graph + state dict + shape metadata) that can be saved to a file and reloaded anywhere. If the model contains anything Dynamo would treat as a graph break, export raises an error instead of silently splitting, a portable artifact must be fully captured or it isn't portable. Dynamic dimensions are declared explicitly via.

From an ExportedProgram, three deployment targets:
AOTInductor compiles it ahead of time into a hardware specific shared library  exposing a stable C ABI, callable from C++ with zero Python runtime and zero JIT warmup, the highest throughput server path. Critically, the artifact is hardware specific: a built for an A100 gives undefined behavior (or silently wrong results) on an H100; recompile per target hardware, treat files as build artifacts, not portable weights.
ExecuTorch targets edge and mobile (ARM CPU, Apple Neural Engine, Qualcomm Hexagon): a pure C++ executor with no Python, statically planned memory allocation (essential for devices without virtual memory), and hardware specific delegation, subgraphs a backend SDK can handle are handed off at export time, the rest runs on the default executor. Produces a artifact. The delegation API evolves quickly; always check current ExecuTorch docs for your target backend.
TorchServe is managed serving: wraps the model in a Python handler (pre/post processing + inference), packages everything into a archive, and exposes REST/gRPC inference, a management API (register/scale workers), and Prometheus compatible metrics. It wraps Python runtime inference (it can serve compiled artifacts too) rather than eliminating Python the way AOTInductor/ExecuTorch do.

Quantization reduces weight/activation precision (INT8/INT4/FP8) to cut memory bandwidth, the dominant inference cost for large models, and unlock specialized low precision compute paths. The modern API lives in TorchAO (torch.ao), a tensor subclass approach that composes cleanly with compile/export. Post training quantization (PTQ) applies after training with no retraining, fast, but can meaningfully degrade accuracy under aggressive (INT4) quantization. Quantization aware training (QAT) inserts fake quantization nodes during training so the model adapts to the precision loss, recovering much of PTQ's accuracy cost, at the price of a training run. Always re validate accuracy on a held out set after quantizing, a silent correctness bug otherwise.

Why TorchScript is legacy. torch.jit.script/torch.jit.trace was the original export mechanism, a restricted Python subset that was painful to author, tracing that silently baked in concrete values, and a PyTorch internal IR downstream compilers struggled to consume. torch.export supersedes it for all new work; TorchScript is officially deprecated as of PyTorch 2.9+, and the two systems produce incompatible artifacts that cannot be mixed.

The workflow, concretely: always first (compiling/exporting in train mode bakes in Dropout/BatchNorm training behavior); benchmark an eager baseline with warmup iterations excluded (the first call to a compiled model triggers compilation, which can take minutes, including it in timing makes torch.compile look like a regression); use (strictly stronger than no grad, it also skips version counter tracking) in all serving code; check graph breaks with torch. dynamo.explain; export with explicit Dim bounds for any dynamic dimension; sanity check the exported program's output against eager with torch.allclose before shipping; pick AOTInductor/TorchServe/ExecuTorch based on your stated latency/footprint/portability constraint.

Prove it: Take a trained model to a deployable artifact: accelerate it with torch.compile and measure the speedup, capture a portable graph with torch.export, and pick the right serving target (AOTInductor compiled artifact, TorchServe, or ExecuTorch for edge) for a stated latency/footprint budget, justifying the choice.

Glossary.

activation function, Non linear function (ReLU, GELU, SiLU) applied element wise; without it, stacking layers collapses to one linear transform.

AdamW, Adam with weight decay decoupled from the adaptive gradient update, applied directly to weights. Current default optimizer for most tasks.

all reduce, Collective op: every process contributes a tensor, all receive the element wise sum/mean. DDP's mechanism for averaging gradients across ranks.

all gather, Collective op: each process contributes a shard, all receive the full concatenated result. FSDP2's mechanism for reconstructing full parameters before forward/backward.

reduce scatter, Inverse of all gather: each process contributes a full tensor, a reduction is applied, each receives only its shard of the result. FSDP2 uses this to re shard gradients after backward.

AOTInductor, Compiles an ExportedProgram ahead of time into a hardware specific shared library, callable from C++ with no Python runtime.

AOTAutograd, Component between Dynamo and Inductor; jointly traces forward and backward ahead of time for cross pass optimization.

autocast; casts eligible ops to a lower precision dtype while keeping sensitive ops in float32.

autograd, PyTorch's automatic differentiation engine; records ops on tensors and computes gradients via reverse mode differentiation on.

backpropagation, The chain rule algorithm, implemented by autograd, that populates every parameter's.

batch, A subset of training data processed together in one forward/backward pass.

BatchNorm, Normalizes activations across the batch dimension; uses batch statistics in train mode, running statistics in eval mode. SyncBatchNorm synchronizes stats across distributed ranks.

BCEWithLogitsLoss, Fused sigmoid + binary cross entropy; expects raw logits, numerically stable.

bfloat16 (bf16), 16 bit float, same 8 bit exponent as float32 (wide range, rare underflow), 7 mantissa bits. No GradScaler needed. Native on Ampere+ and TPUs.

broadcasting, Automatic expansion of compatible but different tensor shapes for elementwise ops; dimensions match if equal or one is 1.

buffer, A tensor registered via register buffer; saved in state dict, moved by, but not trainable (no, not in parameters).

checkpoint (training), Serialized model/optimizer/scheduler/scaler state for resuming training. Distinct from gradient/activation checkpointing (torch.utils.checkpoint), which trades compute for memory by recomputing activations during backward instead of storing them.

collate fn, Callable that merges a list of Dataset samples into a batch; custom versions handle variable length/irregular data.

computation graph, The DAG autograd builds dynamically as ops execute on tensors; walked in reverse by.

contiguity, Whether a tensor's memory layout matches row major traversal order of its logical shape. requires it; produces it (copying if needed).

CrossEntropyLoss, Fused log softmax + NLLLoss; expects raw logits and integer class targets.

CUDA, NVIDIA's GPU compute platform; tensors move there via.

CUDA OOM, torch.cuda.OutOfMemoryError; allocator can't satisfy a request. Diagnose via allocated/reserved memory gap (fragmentation) before assuming batch size is the only lever.

DataLoader, Wraps a Dataset; handles batching, shuffling, multi process prefetch, pin memory transfer.

Dataset, Abstract base requiring len + getitem (map style) or iter (IterableDataset, streaming).

detach; new tensor sharing storage but severed from the graph.

detect anomaly; re runs backward with NaN/Inf checks, raising with a traceback to the originating forward op.

device, Hardware location of a tensor (cpu, cuda, mps); cross device ops error.

DistributedDataParallel (DDP), Wraps a model so each process holds a full replica, processes a data shard, and gradients are all reduced (bucketed, overlapped with backward) after each backward pass.

DistributedSampler, Partitions a dataset so each rank sees a non overlapping subset; requires each epoch for correct shuffling.

Dropout, Randomly zeroes activations (scaled to preserve expectation) in train mode only; no op in eval.

dtype, Element type (float32, float16, bfloat16, int64, bool, etc.).

DTensor, Distributed tensor type carrying sharding/placement metadata across a DeviceMesh; how FSDP2 represents sharded parameters.

embedding, Learned lookup table (nn.Embedding) mapping integer indices to dense vectors.

epoch, One full pass through the training dataset.

eval mode; Dropout disabled, BatchNorm uses running stats. Does not itself disable gradient tracking, pair with no grad/inference mode.

ExecuTorch, On device inference runtime; takes an ExportedProgram, applies hardware specific delegation, produces a artifact runnable without Python.

float8 (fp8), 8 bit float for training/inference on Hopper+ hardware via torchao; higher throughput than bf16, more numerically delicate.

forward pass, Execution of nn.Module.forward; during training, also records ops into the autograd graph.

FSDP2, torch.distributed.fsdp.fully shard; shards parameters, gradients, and optimizer states as DTensors across ranks, all gathering full params just before use and freeing immediately after.

GradScaler, torch.amp.GradScaler; scales the loss up before backward (preventing float16 underflow), unscales before the optimizer step, skips the step and shrinks the scale on inf/NaN.

gradient, stored in after; accumulates additively by default.

gradient accumulation, Running several forward/backward passes without to simulate a larger effective batch size; divide loss by the accumulation count first.

gradient clipping, clip grad norm; rescales all gradients so their global L2 norm doesn't exceed a threshold, preserving relative magnitudes.

graph break, Point where TorchDynamo can't trace further and falls back to eager Python, splitting the compiled graph and limiting fusion.

hook, Callable firing at a specific forward/backward moment (register forward hook, tensor.register hook) for inspection or modification without touching model code.

inference mode; disables gradient computation and autograd bookkeeping (view/version tracking) more aggressively than no grad. Output tensors cannot be used in later tracked computation.

LayerNorm, Normalizes across feature dimensions per sample, independent of batch size; same behavior in train and eval.

leaf tensor, Root of the graph (user created, not an op's output); gradients accumulate here.

learning rate scheduler, Adjusts optimizer LR over training (CosineAnnealingLR, OneCycleLR, StepLR, ReduceLROnPlateau); stepped after (except OneCycleLR, per batch).

logits, Raw, unnormalized final layer output; the required input form for CrossEntropyLoss/BCEWithLogitsLoss.

loss function, Scalar measure of prediction vs target discrepancy; must reduce to scalar before.

map location, torch.load argument redirecting device placement on load (e.g., GPU checkpoint becomes CPU).

max/average pooling, Spatial dimension reduction taking the max or mean per window (MaxPool2d, AvgPool2d; variants target an output size directly).

MPS, Apple Silicon GPU backend; some ops may fall back to CPU.

mixed precision, Training with both 16 bit and 32 bit arithmetic, via autocast (+ GradScaler for float16).

module (nn.Module), Base class for network components; tracks parameters/buffers/submodules, supports, state dict, train/eval, hooks.

no grad; disables gradient tracking for a block; resulting tensors remain usable in later tracked code.

num workers, DataLoader subprocess count for parallel loading; 0 means synchronous. Windows requires the main guard when nonzero.

optimizer / optimizer state, Applies based update rules (SGD, Adam, AdamW); optimizer state (e.g. Adam's moment estimates) must be checkpointed for correct resumption.

parameter (nn.Parameter), Trainable tensor ( by default) registered in.

pin memory, Allocates DataLoader batches in page locked host RAM for faster async DMA transfer; pairs with.

process group, Set of processes participating in collective communication, initialized via dist.init process group.

quantization / PTQ / QAT, Reducing weight/activation precision (int8/int4/fp8) for smaller, faster inference; PTQ applies post hoc, QAT simulates quantization during training for better accuracy retention. Centered on torchao.

requires grad, Flag causing autograd to track and differentiate a tensor's operations.

reshape vs view, reshape copies if needed (never errors on valid target size); view requires contiguity and errors otherwise, guaranteeing zero copy.

safetensors, Pickle free tensor serialization format (Hugging Face); memory mappable, safe for untrusted sources.

seeding / determinism, Fixing torch, numpy, random RNGs; full bitwise determinism additionally requires and disabling cuDNN benchmarking, with real caveats across hardware/versions.

shape / stride, Shape: logical per dimension sizes. Stride: memory elements to skip per dimension step; together with dtype/device they fully describe a tensor's view into storage.

state dict, OrderedDict of names becomes tensors for a module's (or optimizer's) parameters/buffers; the portable, class independent save/load unit.

SyncBatchNorm, BatchNorm variant synchronizing statistics across all ranks in distributed training.

tensor, PyTorch's core n dimensional array type, integrating with autograd and accelerator devices.

TorchDynamo, Bytecode level tracing frontend for torch.compile; captures FX graphs and installs shape/type/value guards, recompiling when they fail.

torch.compile, JIT compilation API (Dynamo becomes AOTAutograd becomes TorchInductor) for hardware optimized kernels with minimal code change; modes default//.

torch.export, Produces a strict, fully traced, portable ExportedProgram  with zero Python fallback; foundation for AOTInductor, ExecuTorch, and PT2E quantization.

TorchInductor, torch.compile's default codegen backend; lowers FX graphs to Triton (GPU) or C++ (CPU) with fusion and autotuning.

TorchScript (legacy), torch.jit.script/trace; PyTorch's original static compilation path, deprecated in favor of torch.export.

TorchServe, Managed model serving framework; REST/gRPC endpoints, versioning, batching, packaged as archives.

torchrun, Modern distributed launcher; sets RANK/LOCAL RANK/WORLD SIZE/MASTER ADDR/MASTER PORT, replacing torch.distributed.launch.

train mode, (default post construction); Dropout active, BatchNorm uses batch statistics.

view, Zero copy reshape sharing storage; requires contiguity, raises otherwise (use reshape when contiguity is uncertain).

weights only, torch.load argument restricting deserialization to tensors/primitives, preventing arbitrary code execution via pickle; default True since PyTorch 2.6.

zero grad, Resets to None (with, the modern default) before each new backward pass; omitting it accumulates gradients across steps.


Part 5. Tensors As The Substrate.

Tensors as the Substrate.
Memory plus metadata: A tensor is not magic, it is a typed, n dimensional view into a flat block of memory, decorated with a shape, a stride, a dtype, and a device.

Tier: Beginner Lesson handle: Build a tiny image normalization utility from scratch, load a batch of images into a tensor, reshape to (N, C, H, W), normalize per channel using broadcasting (no Python loops), and convert to/from NumPy.

Intuition.

Imagine a long strip of graph paper. You write 24 numbers on it, one after another:

That strip is your storage, one flat, contiguous block of memory. Now imagine sliding a cardboard frame over it. The frame says: "read this strip as 2 rows and 12 columns." You haven't moved any numbers; you've only changed how the frame describes the strip. Slide a different frame: "2 batches, 3 channels, 2 rows, 2 columns." Same 24 numbers, completely different shape.

A PyTorch tensor is exactly this. The flat strip is a Storage object (a raw byte buffer managed by PyTorch). The cardboard frame is four numbers: shape, stride, dtype, and device. Everything you do with tensors, reshaping, transposing, slicing, broadcasting, is mostly a manipulation of the frame, not the strip. That's why so many operations are instantaneous and zero copy.

This mental model will save you from dozens of bugs. When a reshape mysteriously fails, it's because the frame rules aren't satisfied for the current strip layout. When a call errors, it's because the strip lives on a GPU, not CPU RAM. Once you see the strip and the frame separately, everything else clicks.

What's Actually Happening.

The storage layer.

Every tensor has a storage, a one dimensional array of raw bytes on a specific device. When you create a float32 tensor, PyTorch allocates bytes on the target device (4 bytes per float32 element). All 12 elements sit in that contiguous block.

Shape and stride.

shape is, the logical dimensions. stride is, to move one step in dimension 0 (rows), skip 4 elements; to move one step in dimension 1 (columns), skip 1 element. This is standard row major (C style) layout.

Now transpose it:

Same storage. Only the stride changed. That's why is free, no data movement. But now the tensor is non contiguous: stride doesn't match the row major expectation for a tensor. This matters when you call.

dtype.

dtype encodes the element type. Common choices:

float32 is the safe default. bfloat16 has the same exponent range as float32 (important for stability) but less mantissa precision, you'll encounter it in Lesson 6 (mixed precision).

device.

torch.device specifies where the storage lives, (NVIDIA GPU), (Apple Silicon), or others. Tensors on different devices cannot be used in the same operation, PyTorch will error, not silently move data.

Check availability before assuming a device:

Contiguity.

A tensor is contiguous when its elements are laid out in memory in the same order you'd visit them by iterating from the outermost to the innermost dimension. The formula: for a tensor with shape, it is contiguous if stride i equals the product of all sizes after it.

requires contiguity; tries to use a view, and if it can't, silently copies. When in doubt, call first, it copies if needed.

Broadcasting.

Broadcasting is PyTorch's mechanism for performing binary operations on tensors with different (but compatible) shapes by expanding dimensions on the fly, without copying data.

Rules (applied right to left on the shapes):
If the tensors have different numbers of dimensions, prepend 1s to the shape of the smaller one.
Sizes along each dimension must be equal, or one of them must be 1. A size 1 dimension is "stretched" to match the other.
If neither of the above holds, it's an error.

No 4 no 3 intermediate array is allocated for a or b, the stride trick handles it.

The Workflow (copy this).

This is the exact sequence you'll repeat whenever you handle tensor data.

Step 1, Create tensors

Step 2, Inspect attributes

Step 3, Reshape

Step 4, Permute dimensions

Step 5, Broadcast normalize per channel

Step 6, Convert back to NumPy

Produce the Artifact.

Here is a complete, self contained image normalization utility. Fill in the comments, then run it.

Expected output:

Exercises to solidify:
Add a device parameter. Move the tensor to (or skip if unavailable). Show that fails on a CUDA tensor and that fixes it.
Replace with hard coded ImageNet means and stds. Reshape them manually and confirm the broadcast works.
Add an assertion that the input is uint8, practice writing defensive tensor code.

Pitfalls.
view on a non contiguous tensor.

Symptom:

Cause: You transposed, sliced, or permuted the tensor, making the stride non standard. requires the storage layout to match a logical traversal.

Fix: Call before, or just use.
Shape mismatch in broadcasting: the "trailing dimension" trap.

Symptom:

Cause: You intended to broadcast over channels but the singleton dimension is in the wrong position.

Fix: Always reshape the stats tensor to match the target's rank, placing 1s everywhere you want broadcasting.
Accidental copy vs. shared storage with NumPy.

Symptom: You modify the NumPy array and expect the tensor to update (or vice versa), but it doesn't.

Cause: always copies. Only shares storage.

Fix: Be deliberate. Use from numpy when you want zero copy and accept the coupling. Use torch.tensor when you want independence.
Integer tensors and division.

Symptom: returns all zeros for a uint8 tensor.

Cause: Integer division. PyTorch performs integer division when both operands are integer types.

Fix: Cast first, then divide.
fails on a CUDA or grad tracked tensor.

Symptom: or.

Fix: Chain. removes the autograd link (safe, it doesn't change the values). moves data to CPU RAM. Only then can NumPy access it.
Default dtype is float32, not float64.

Python floats are 64 bit, but gives you float32, not float64. This is intentional, float64 is rarely needed in deep learning and wastes memory and compute.

If you mix NumPy float64 arrays with PyTorch, you may get unintended upcasts. Keep everything in float32 unless you have a specific reason.
reshape with only works when the total element count divides evenly.

Symptom:

Fix: Verify that before reshaping.

Terms Used.

Storage, The raw byte buffer that backs a tensor. Multiple tensors can point to the same storage (views).

Shape, A tuple giving the size of each dimension. Accessed via or.

Stride, A tuple where si is the number of storage elements to skip when incrementing index i by 1. Defines how the 1D storage maps to the n D logical layout.

dtype, The scalar element type (torch.float32, torch.int64, etc.). Controls memory cost per element and which operations are valid.

device, Where the storage lives (, etc.). Cross device operations error at runtime.

Contiguous, A tensor is contiguous if its stride matches C order (row major) layout: stride equals the suffix product of the shape. Non contiguous tensors arise from transpose, permute, and non unit step slicing.

View, A tensor that shares the same underlying storage as another tensor but has a different shape/stride. Zero copy. Requires the source to be contiguous (for ).

Broadcasting, The rule by which PyTorch automatically expands size 1 dimensions to match an operation partner, applied right to left, without copying data.

torch.from numpy, Creates a tensor sharing memory with a NumPy array. Changes to one affect the other. Only valid on CPU; array must be a supported dtype.

torch.tensor, Always copies data into a new tensor. Safe and predictable; the right default when you don't need shared storage.

permute, Reorders dimensions, returning a non contiguous view. Use when converting between layout conventions (e.g., HWC becomes CHW).

reshape vs view, Both change shape; reshape is the safe default (copies if needed). view is explicit, it errors rather than silently copying, which can be useful as a correctness assertion.

contiguous, Returns a new tensor with C order memory layout. No op if already contiguous; copies if not.

Going Deeper.

Immediate experiments:
Run and stare at the strides until they make sense.
Try slicing with a step. Check. Now you know why strided slicing can create non contiguous tensors.
Read the official Broadcasting semantics page, it has edge case tables worth bookmarking.
Read Tensor Views for the full list of view returning operations.

What to study next:

The next rung, Autograd and the Computation Graph, builds directly on tensors. Every tensor carries an optional grad fn attribute pointing at the operation that created it. When you call, PyTorch walks those function pointers from output back to inputs, accumulating. Now that you see tensors as memory + metadata, you'll see the graph as a second layer of metadata, pointers that record not where the data is, but how it was produced. That's the model the entire framework rests on.

Lesson L01 of 10, PyTorch Deep Learning study guide.


Part 6. Autograd And The Computation Graph.

Autograd and the Computation Graph.
PyTorch remembers every operation so it can undo them: the framework builds a graph of your math on the fly, then walks it backward to give each parameter its gradient.

Tier: Beginner Lesson handle: Hand implement gradient descent on a scalar function and then on a one layer linear regression using only tensors + autograd (no nn, no optimizer): call backward, read, update weights manually, zero grads each step, and watch loss fall.

Intuition.

Imagine you are hiking down a foggy mountain. You cannot see the whole valley at once, you can only feel the slope under your feet right now. To find the lowest point (minimum loss), you take a small step in whatever downhill direction the ground tilts, then re evaluate. That is gradient descent.

But how do you measure the tilt? If the mountain is defined by a mathematical function, you need its derivative. In deep learning, that function is a composition of hundreds of operations, matrix multiplies, activations, norms, and you need a derivative with respect to every single trainable parameter simultaneously.

PyTorch solves this with reverse mode automatic differentiation (autograd). The key insight is simple: every time your code performs a math operation on a tensor that has, PyTorch quietly records that operation in a computation graph, a directed acyclic graph of nodes (tensors) and edges (the functions that produced them). When you call on a scalar loss at the end, PyTorch walks this graph in reverse, applying the chain rule hop by hop, and deposits the resulting gradient into the attribute of every leaf tensor.

The graph is built dynamically, operation by operation, as your Python code runs. There is no compile step, no declaration of a graph in advance. Write ordinary Python, loops, conditionals, anything, and the graph follows. This is what PyTorch means by define by run (also called eager mode).

What's Actually Happening.

Tensors carry metadata.

Every tensor has two autograd relevant flags you can inspect:
requires grad, True means "I am a participant in gradient computation." Trainable parameters need this; data tensors usually do not.
grad fn, If the tensor was produced by an operation, this points to the Function object that produced it. If the tensor was created directly by the user and has, grad fn is None and is leaf is True.

The graph as a chain of Function objects.

Each Function object stored in grad fn knows two things:
The forward computation it performed (e.g., multiplication).
The backward rule, its local derivative, so it knows how to pass gradient information back to the tensors that fed it.

When you write, PyTorch does not store the expression as a string. It stores a linked chain: loss.grad fn becomes PowBackward0 becomes SubBackward0 becomes (branches to pred's and y true's histories). Each node holds references to the inputs it consumed (via saved tensors) so it can compute its local Jacobian during the backward pass.

The forward pass builds this DAG live, left to right; walks it right to left, applying the chain rule at each node.

Reverse mode autodiff and the chain rule.

The chain rule says: if, then. Forward we composed functions; backward we multiply their local derivatives in reverse order.

Reverse mode is efficient when one scalar output (the loss) depends on many inputs (millions of parameters). PyTorch starts with and propagates backward through each Function node, accumulating at every node. When a gradient arrives at a leaf tensor with, it is added to that tensor's.

The word "accumulates" is deliberate and important, see Pitfalls below.

Leaf vs. non leaf: where gradients live.

After:
Leaf tensors with have their gradients stored in. These are your parameters.
Non leaf tensors (intermediate results) do not retain by default. You can call on a non leaf before the backward pass if you need to inspect it.

(At, so. The minimum is right there.)

The three grad modes.

PyTorch has three modes that control whether operations are recorded in the graph:

is the classic choice for evaluation loops, you can still use the resulting tensors in subsequent operations that do track gradients if needed. is stricter: tensors produced inside it are marked as inference tensors and cannot be used as inputs to autograd tracked computations outside the context. This lets PyTorch skip even more bookkeeping (view tracking, version counter bumps), making it faster and lower memory for pure inference.

Rule of thumb: use for eval/inference where you will never need to differentiate through the outputs; use in training when you want to compute things without tracking (e.g., manually updating parameters) but still need those tensors to be "normal."

detach.

returns a new tensor that shares the same storage (no copy) but is severed from the computation graph. requires grad is False on the result; it has no grad fn. Changes to the detached tensor's values will affect the original memory, but autograd will not see them.

Use detach when you need to take a tensor out of the graph for one off purposes (e.g., logging a loss value, feeding it to a metric) without entering a full no grad context.

The Workflow (copy this).

This is the canonical autograd loop. Memorize this cycle, it is the skeleton of every training step.

In code that looks like:

Produce the Artifact.

Work through both exercises below in a fresh Python file or notebook. No torch.nn, no torch.optim, just tensors and autograd.

Exercise 1: Gradient descent on a scalar function.

We will minimize. This has a local minimum near. Starting from, gradient descent should find it.

Verify you see the gradient at step 0: evaluated at gives. Check it.

Exercise 2: One layer linear regression.

Now solve a real problem: fit a line to noisy data using only tensors + autograd.

Expected outcome: loss drops over 100 steps (a healthy training curve), and w converges toward, b toward.

Try deliberately breaking it:
Remove (or ) and watch gradients explode because they accumulate.
Remove the block and observe that the update itself gets tracked, leading to a graph building on top of a graph.
Call twice without zeroing and see the doubled gradients.

Pitfalls.
Forgetting to zero gradients (the most common bug).

Symptom: Loss oscillates or diverges, or gradients seem absurdly large after a few steps.

Why it happens: accumulates. PyTorch adds each backward pass's contribution to whatever is already in. The first time is None; PyTorch sets it. The second time, it adds to the existing value. After 10 steps without zeroing, your gradient is the sum of 10 gradients.

Fix: Call (in place, zero the tensor) or (slightly more efficient, PyTorch will re allocate on next backward) after every update. When using torch.optim, this is.

Why does it accumulate at all? It is a deliberate design choice, useful for gradient accumulation over micro batches (when you can't fit a full batch in memory, you accumulate gradients over several small forward passes before updating).
Updating parameters inside the graph.

Symptom: RuntimeError about trying to backpropagate through an operation that modified a leaf, or the graph grows unboundedly.

Why it happens: If you write without, PyTorch sees as an operation and creates a new non leaf tensor. The original w leaf is no longer w; you have a new tensor with a grad fn. Next iteration, gradients flow through the update itself, which is wrong.

Fix: Always wrap manual parameter updates in.
Calling on a non scalar without a gradient argument.

Symptom.

Why it happens: By default, assumes the tensor is a scalar (shape ). For vector or matrix outputs, PyTorch needs a "seed gradient", a tensor of the same shape that specifies how much each output element contributes to the ultimate scalar you care about.

Fix: Reduce to a scalar before calling backward, or pass to. In practice, loss functions are always scalars, so this is usually a sign you forgot to call or.
Trying to access on a non leaf tensor.

Symptom: is None on an intermediate tensor even after.

Why it happens: PyTorch only stores gradients on leaf tensors (direct user created tensors with ). Intermediate results are freed to save memory.

Fix: Call on the tensor before running.
Confusing detach and.
/ are context managers that affect an entire block of code. No new graph nodes are created inside.
acts on a single tensor at a single point, it snips that specific tensor out of the current graph. Code after it may still be tracked.

Use no grad to gate a whole evaluation loop. Use detach when you need to extract a single tensor mid computation (e.g., to use it as a "target" without propagating gradients through that branch).
Reusing a computation graph (calling twice).

Symptom.

Why it happens: After, PyTorch frees all intermediate tensors stored in the graph to conserve memory. The graph is gone.

Fix: If you genuinely need to backward through the same graph twice (rare), pass to the first call. Otherwise, just run your forward pass again.
inference mode tensors leaking into grad tracked code.

Symptom.

Why it happens: Tensors created inside are marked as "inference tensors." If you pass one into a computation that is being tracked by autograd, PyTorch raises an error because it cannot save the tensor for backward.

Fix: Keep inference mode tensors inside inference mode contexts. If you need to convert, call outside the context (though that defeats the performance purpose).

Terms Used.

autograd
PyTorch's automatic differentiation engine. It records operations on tensors and computes derivatives via reverse mode differentiation.

requires grad
A boolean flag on a tensor. When True, operations on this tensor are recorded for gradient computation.

computation graph (dynamic graph)
A directed acyclic graph PyTorch builds on the fly as operations execute. Nodes are tensors; edges are the Function objects that produced them.

grad fn
A reference stored on non leaf tensors that points to the Function (e.g., MulBackward0, AddBackward0) that produced the tensor. None on leaf tensors.

leaf tensor
A tensor created directly by user code (not as the result of an operation). If, its gradient will be stored in after.

non leaf tensor
A tensor produced by an operation. Has a grad fn. Does not retain by default after backward.

Triggers reverse traversal of the computation graph from the calling tensor, computing and accumulating gradients into each leaf's.

The attribute on a leaf tensor where gradients are accumulated. None until the first call; then added to on subsequent calls unless zeroed.

In place operation that zeros the tensor, resetting accumulated gradients. Must be called each step or gradients accumulate across steps.

Returns a new tensor sharing storage with the original but severed from the computation graph. No requires grad, no grad fn.

Context manager / decorator that disables gradient tracking for all operations inside it. Tensors produced can still be used in tracked code outside.

Stricter, faster variant of no grad. Tensors produced inside are "inference tensors" and cannot participate in tracked autograd computations outside the context.

gradient accumulation
Intentional technique: run multiple calls without zeroing, summing gradients across micro batches before a single weight update. The flip side of the zeroing bug.

reverse mode autodiff
The algorithm underlying backpropagation. Propagates gradient from one scalar output backward to all inputs, efficiently computing for all parameters in one pass. Efficient when outputs are few (one loss) and inputs are many (millions of parameters).

chain rule
The calculus rule that makes backpropagation work: if, then. Each grad fn applies its piece of this chain.

Going Deeper.

Inspect the graph directly. PyTorch ships a torchviz package (install separately) that can render the computation graph as a Graphviz diagram. Actually seeing the graph once cements the mental model.

Gradient accumulation in practice. If your GPU cannot hold a batch of 512, run 8 steps of batch 64 without zeroing gradients, then update. The accumulated gradient approximates the full batch gradient. This is a standard trick for large model training.

Higher order gradients. You can differentiate through itself by passing. This is used for meta learning (MAML) and second order optimization. The mechanics are exactly the same, PyTorch just treats the backward pass as another forward pass to record.

torch.func (functorch). For vectorized gradient computation and functional transforms (vmap, grad, jacrev), PyTorch now ships torch.func. This is the functional API for autograd, worth knowing once the imperative API is fluent.

Next rung: nn.Module. Manually carrying w, b, and their tensors works for toy problems but breaks down the moment you have ten layers. The next lesson introduces nn.Module, the compositional unit that registers parameters automatically, handles device movement, and exposes them to optimizers, so you never write by hand again.


Part 7. The Nn Module Model.

The nn.Module Model.
The compositional unit: every PyTorch model is a tree of nn.Module objects that register parameters, buffers, and sub modules, and that tree is how training, device movement, and serialization all work.

Tier: Novice Lesson handle: Build an MLP and a small CNN as nn.Module subclasses, inspect every registered parameter and buffer by name, and demonstrate the train/eval toggle changing BatchNorm and Dropout behavior on the same input.

Intuition.

Think of nn.Module the way you think of a Russian nesting doll (Matryoshka). Each doll can hold smaller dolls inside it. The outermost doll is your whole model. Open it and you find a torso layer, an attention block, a normalization layer, each one is itself a module that may contain more modules. The whole tree is connected; you never have to manually hunt for individual pieces.

When you call, PyTorch walks the entire tree and moves every tensor in every doll. When you call, it walks the tree and collects every learnable weight. When you call, it flips a flag on every doll simultaneously. You get this for free the moment you subclass nn.Module and obey two rules:
Declare sub modules as attributes in init.
Do the forward computation in forward, not anywhere else.

That is the entire contract.

What's actually happening.

The registry under the hood.

nn.Module maintains four ordered dictionaries internally:

When you write inside init, Python's setattr override in nn.Module detects that fc is an nn.Module instance and places it in. If you write, it goes into. A raw tensor assigned as goes into neither, it is a plain Python attribute, invisible to, and. This is one of the most common beginner bugs.

Parameters vs. buffers.

A parameter is a tensor that (a) has by default and (b) appears in, which is exactly what the optimizer receives. Change it: it learns.

A buffer is a tensor that is part of the model's state, it gets moved with, saved in state dict, loaded by load state dict, but the optimizer never touches it. BatchNorm's running mean and running var are the canonical example. They are updated inside the forward pass (by PyTorch's BatchNorm implementation), not by gradient descent.

Register a buffer explicitly:

init vs. forward.

init is where you declare structure: create layers, register buffers, set hyperparameters. No data flows here.

forward is where you run computation: call sub modules, apply activations, do arithmetic. PyTorch calls forward when you write, that call goes through call, which wraps forward and fires any registered hooks.

Never call directly. Always use.

How train and eval change behavior.

nn.Module carries a boolean self.training. When you call, it sets on the module and recursively on every child. sets it to False everywhere.

Two built in layers use this flag to change their runtime behavior:

Dropout: in training mode, randomly zeroes elements of the input tensor with the given probability, then scales survivors up by to keep the expected value the same. In eval mode, it is a no op, the tensor passes through unchanged.

BatchNorm (e.g., nn.BatchNorm1d, nn.BatchNorm2d): in training mode, it normalizes each mini batch using the current batch's mean and variance, then updates running mean and running var via an exponential moving average. In eval mode, it uses the stored running mean / running var instead, so a single sample gets the same normalization it would have seen in a large batch, ensuring stable, deterministic inference.

If you forget to call before inference, Dropout is still active (adding noise to predictions) and BatchNorm is computing statistics from each single sample "batch" (which are terrible estimates). Both are silent correctness bugs.

The whole module tree is in exactly one mode at a time, train/eval flips it recursively on every child.

How.to(device) works.

visits every entry in parameters and buffers of every module in the tree, moves the underlying storage to the target device, and updates the tensor in place. Child modules are visited recursively. Plain tensors that were never registered are not moved. This is why register buffer matters: it is the correct way to declare state that is not a learnable parameter.

The workflow (copy this).
Subclass nn.Module and call in your init.
Declare layers as etc. in init. Any nn.Module or nn.Parameter assigned to self is auto registered.
Implement. Return a tensor.
Inspect the tree: call and to see exactly what is registered and under what names.
Move the model, do this before the training loop, not inside it.
Flip the mode flag at the right time: before every training epoch, (plus ) before every validation/inference pass.
Feed data, never.

Produce the artifact.

Part 1: A plain MLP.

Expected output (abbreviated):

Notice: the BatchNorm weight and bias (the learnable scale and shift parameters, also called gamma and beta) are parameters. The running statistics are buffers. The optimizer will update gamma/beta; the forward pass updates the running stats.

Part 2: A small CNN.

Part 3: Demonstrating train vs. eval on the same input.

Expected output:

Part 4: Device movement.

Pitfalls.
Assigning a plain tensor instead of registering a buffer.

Why it matters: if you forget register buffer, the tensor stays on CPU after. The next forward pass that touches it raises a device mismatch error, or worse, silently computes something wrong if you use to extract a scalar.
Forgetting to call model.eval before inference.

If you omit when running validation or serving:
Dropout randomly zeros activations, your loss and accuracy metrics are noisy, and you can't reproduce them.
BatchNorm uses the current (tiny) batch's statistics rather than the accumulated running statistics, with a batch size of 1 this is essentially random.

Fix: make it a ritual. After every training loop, write before the validation loop. After validation, write again.
Calling model.forward(x) directly instead of model(x).

bypasses call, which means registered forward hooks, gradient hooks, and other machinery that PyTorch adds around forward are silently skipped. Always use.
Using nn.Sequential with complex inter layer dependencies.

nn.Sequential expects each layer to take exactly one tensor and return one tensor; it chains them linearly. If you need to branch (residual connections, multi head outputs), you cannot express that with nn.Sequential alone, you need a proper nn.Module subclass with a custom forward.
Not freezing/unfreezing parameters correctly.

To freeze a sub module (e.g., a pretrained feature extractor):

Setting on a parameter removes it from the computational graph, it will not receive gradients, but it is still counted in. The optimizer only skips it if you filter explicitly:
Forgetting super. init.

nn.Module. init sets up the internal dictionaries. Without it, every attribute assignment that tries to register a sub module raises an AttributeError. This is one of the fastest errors to introduce and easiest to miss on code review.
Moving only the model and not the data.

Move both model and input tensors to the same device. The usual pattern:
Modifying BatchNorm running stats during eval mode.

In eval mode, running mean and running var are frozen. If you manually write to them (e.g., trying to do online adaptation), you need to switch back to train mode, update, then switch to eval again. Mutating them while in eval mode without going through the normal forward pass will produce inconsistent results.

Terms used.

nn.Module
The base class for all neural network components in PyTorch. Provides parameter/buffer registration, recursive device movement, mode toggling, and state serialization.

nn.Parameter
A Tensor subclass that, when assigned as a module attribute, is automatically registered in parameters and returned by. Has by default.

register buffer(name, tensor)
Registers a tensor as a non learnable part of the module state. Included in state dict and moved by, but not returned by parameters.

forward
The method you override to define the computation. Called via, do not call forward directly.

parameters / named parameters
Iterators over all nn.Parameter tensors in the module tree. named parameters also yields the string path from root to leaf (e.g., ).

buffers / named buffers
Iterators over all registered buffers. Same naming convention as parameters.

modules / named modules
Iterators over every nn.Module in the tree, including the root. Useful for applying a function to all layers.

children / named children
Iterators over only the direct child modules (one level deep, non recursive).

train / eval
Recursively set self.training to True or False on the entire module tree. Affects Dropout, BatchNorm, and any custom layer that checks self.training.

nn.Linear(in features, out features)
A fully connected layer. Registers weight (shape ) and bias (shape ) as parameters.

nn.Conv2d(in channels, out channels, kernel size.)
A 2D convolution layer. Registers weight (shape ) and optional bias.

nn.BatchNorm1d / nn.BatchNorm2d
Batch normalization layers. Register weight (gamma) and bias (beta) as parameters; running mean, running var, and num batches tracked as buffers.

nn.Dropout(p)
Randomly zeroes elements with probability p during training. Identity during eval.

nn.Sequential
A container module that chains layers in order. Each layer must accept and return a single tensor.

state dict
Returns an OrderedDict mapping string keys to tensors for all parameters and buffers. This is what you save to disk and load back.to(device)
Moves all parameters and buffers in the module tree to the specified device (or dtype). Returns self, so is idiomatic.

running mean / running var
Buffers maintained by BatchNorm layers. Exponentially smoothed statistics accumulated during training mode forward passes. Used as normalization constants during eval.

inplace=True
A flag on activation functions (e.g., ) that modifies the input tensor rather than allocating a new one. Saves memory; can sometimes interact poorly with autograd, use with care and check docs if you see unexpected gradient issues.

Going deeper.

Now that you have a model object that knows its own structure, you need data to feed it: the Dataset and DataLoader abstraction (Lesson 4). A Dataset defines how to fetch one example; a DataLoader batches, shuffles, and parallelizes loading across workers. The model you just built is the consumer; the DataLoader is the producer. The next lesson closes the loop so you can run a real forward pass on real data.

For deeper study of nn.Module itself:
Official docs: torch.nn.Module reference at docs.pytorch.org, read the full method list, especially apply, extra repr, and half.
nn.ModuleList and nn.ModuleDict: when you need a list or dict of sub modules (e.g., a stack of N identical blocks), these containers ensure proper registration. A plain Python list of modules is not registered.
Custom nn.Parameter registration: for advanced cases (e.g., a parameter whose shape depends on runtime input), you can call explicitly.
torch.nn.utils.parametrize: the modern API for reparameterizing parameters (e.g., weight normalization, spectral normalization) without hacking setattr.


Part 8. Datasets Dataloaders And The Input Pipeline.

Datasets, DataLoaders, and the Input Pipeline.
Feed the beast: build a data pipeline that keeps the GPU busy instead of starving it.

Tier: Novice Lesson handle: Write a custom Dataset for a folder of labeled examples with a transform pipeline and a custom collate fn for variable length inputs, then wire a DataLoader with and and confirm batches arrive correctly shaped on the GPU.

Intuition.

Imagine a sushi restaurant. The chef (your GPU) can plate twenty pieces per minute. The problem is the fish arrives from the dock on foot, one fish at a time, delivered personally by a single messenger. The chef finishes a plate, looks up, and waits. Waits. Finally the next fish arrives. The chef plates it in two seconds and waits again. The bottleneck is not the chef; it is the messenger.

PyTorch's Dataset and DataLoader are the restaurant's supply chain. The Dataset is the dock, it knows where each fish lives and how to retrieve one when asked. The DataLoader is the courier network. It dispatches multiple messengers (num workers) in parallel so fish arrive in batches just as the chef finishes the previous one. is the refrigerated conveyor belt that speeds up the last meter from the kitchen counter to the chef's hands.

Get the supply chain right and the GPU runs at near 100% utilization. Get it wrong and a $10,000 GPU sits idle 70% of the time waiting for data.

What's actually happening.

The two kinds of Dataset.

PyTorch's torch.utils.data module defines two abstract base classes.

Map style Dataset, The common case. You subclass torch.utils.data.Dataset and implement exactly two methods, how many items exist, return the item at position idx

The DataLoader treats this like a random access array: it asks for index 42, you return sample 42. This lets the loader shuffle freely, split into train/val, and assign chunks to different worker processes without coordination.

IterableDataset, Used when random access is impossible: live sensor streams, database cursors, infinite generators, sharded files too large to index. You subclass torch.utils.data.IterableDataset and implement iter. There is no len by default. Shuffling must happen inside your iterator because the loader cannot index individual items. Parallel workers each get their own copy of the iterator, so you must manually shard the stream per worker (via ) to avoid duplicating data.

This lesson focuses on map style, which covers the overwhelming majority of real workloads.

The DataLoader's job.

DataLoader wraps a Dataset and turns it into an iterable of batches. On each iteration it:
Draws a list of indices (either sequentially, shuffled, or via a custom Sampler)
Calls for each index, possibly in parallel worker processes
Passes the resulting list of samples through collate fn to assemble them into tensors
Optionally copies those tensors to pinned (page locked) memory
Yields the batch to your training loop

Each step is configurable. Understanding which knob controls which step is the whole lesson.

With, the worker's fetch and transform overlaps the GPU's compute on the previous batch, that overlap is the entire point.

Workers and multiprocessing.

With (the default), all data loading happens in the same process as your training loop, sequentially. While the GPU runs backward pass on batch N, your process is single threadedly loading batch N+1. Those two tasks cannot overlap.

With, the DataLoader spawns that many worker processes at construction time. Each worker maintains its own copy of the Dataset object. The main process dispatches indices to workers through a queue; workers call getitem, run the transform, and push the result back. The main process assembles batches from completed results.

Platform difference that bites Windows users. On Linux/macOS, workers are forked (copy on write, fast startup, shared memory). On Windows, workers are spawned (a fresh Python interpreter starts from scratch, imports your whole script, then connects). This means:
On Windows, the guard is mandatory. Without it, each worker re executes the top level script, which launches more workers, which launch more workers, infinite recursion and a crash.
Windows worker startup time can be significant when num workers is large. Start with 2, 4 workers and measure; you may hit diminishing returns faster than on Linux.
You can set explicitly on Linux if you need spawn semantics (e.g., for CUDA in workers), though the default fork is usually faster there.

Pinned memory.

Normal CPU tensors live in pageable RAM, the OS can move them to disk (swap) any time it likes. Copying a pageable tensor to the GPU requires the CUDA driver to first copy it to a temporary pinned buffer, then DMA it across PCIe.

When, the DataLoader allocates tensors directly in page locked (pinned) RAM, which cannot be swapped. The GPU can then DMA from this memory directly, skipping the intermediate copy. The result is faster host to device transfers and, crucially, the ability to use when calling, this lets the transfer overlap with computation on the GPU.

The cost: pinned memory is a finite OS resource. Allocating too much of it degrades overall system performance. In practice, is almost always the right choice when training on a CUDA GPU; leave it off for CPU only training or when loading to mps (Apple Silicon).

Collating.

Your getitem returns one sample, maybe a dict with a tensor and an integer label. The DataLoader collects batch size of these into a list and passes it to collate fn. The default collate function recursively stacks tensors of the same shape (torch.stack), and leaves non tensor values as lists.

The default breaks the moment samples have different shapes, e.g., variable length sequences, images of different sizes, point clouds with different numbers of points. Your collate fn handles this: pad sequences to the max length in the batch, or pack them, or do whatever your model expects.

Samplers.

By default, DataLoader uses SequentialSampler (no shuffle) or RandomSampler (with ). You can provide a custom Sampler for more exotic strategies: weighted sampling for class imbalance, distributed sampling for DDP (L09 will cover this), or curriculum sampling that presents hard examples more often as training progresses.

The WeightedRandomSampler in torch.utils.data handles the common class imbalance case: you provide a weight per sample and it samples proportionally.

Other DataLoader knobs.

is worth enabling when worker startup is expensive (common on Windows and when init does heavy I/O). The workers stay alive between epochs instead of being destroyed and respawned.

prefetch factor controls how many batches each worker queues up ahead of time. The default of 2 means 2 no num workers batches are in flight at all times. Raising it can help when individual samples take variable time to load (e.g., decoding large images), at the cost of more RAM.

The workflow (copy this).
Lay out your data on disk. A clean folder structure makes getitem straightforward. A common convention for classification:
Write the Dataset. Subclass torch.utils.data.Dataset. In init, build the index (e.g., walk the directory and record file paths + labels). In getitem, load one sample, apply the transform, and return it. Keep init fast, no heavy I/O there.
Write transforms. Use torchvision.transforms.v2 (the modern API that handles images, bounding boxes, and masks uniformly). Compose them with. Separate train transforms (with augmentation) from val transforms (resize + normalize only).
Write a custom collate fn if needed. If samples have variable length dimensions, write a function that takes and returns a batched tensor, padding as needed.
Construct the DataLoader. Pass the dataset, set batch size, for train, num workers (start with 2, 4), (CUDA only), and your collate fn if you wrote one.
Wrap with on Windows, or always, it is harmless on Linux.
Smoke test. Iterate one batch and print shapes. Then time an epoch with and without workers to confirm speedup.
Move batches to device. In the training loop call on each tensor after fetching from the loader.

Produce the artifact.

Below is the full, working implementation. It covers a folder of labeled text files (variable length sequences) with a custom collate function that pads them.

What to verify after running:
input ids.shape is where T max is the longest sequence in the batch (not the whole dataset).
labels.shape is.
No RuntimeError about workers. On Windows, if you forget you will get a confusing recursive import error, the guard fixes it.
If CUDA is available, tensors should report after the call.

Pitfalls.

Pitfall 1: Doing heavy work in init.

init runs once per worker process. If you load data there, every worker loads the entire dataset into memory, multiplying RAM usage by num workers. Keep init to building the index (list of paths and labels). Load the actual data in getitem.

Pitfall 2: Forgetting.

On Windows, worker processes are spawned, they re import your script. If the DataLoader construction is at module level, each worker spawns more workers, recursively. The fix is wrapping all training code in. On Linux this is technically unnecessary (workers are forked), but it is still good practice.

Pitfall 3: Returning non tensor types that confuse default collate.

The default collate can handle int, float, numpy arrays, and tensors. It cannot handle irregular containers like lists of different length tensors. Symptom. Fix: write a collate fn that pads or packs, or return tensors of the same shape from getitem (by truncating/padding per sample).

Pitfall 4: on a non CUDA device.

On macOS with MPS or on CPU only machines, may raise a warning or silently have no effect. Guard it.

Pitfall 5: Transforms with state that isn't picklable.

Workers pickle the dataset to send to the child process. If your transform holds a file handle, a database connection, or a non picklable random state, workers will crash at startup with a cryptic pickling error. Solutions: open resources lazily inside getitem rather than storing them in init, or use on Linux to sidestep pickling entirely.

Pitfall 6: Shuffling an IterableDataset by shuffling the DataLoader.

on a DataLoader backed by an IterableDataset raises ValueError, IterableDatasets do not support random access indexing, so the DataLoader cannot shuffle indices. Shuffling must happen inside your iter (e.g., maintain a buffer and shuffle it, or pre shuffle file lists before streaming).

Pitfall 7: Workers not speeding things up.

More workers is not always faster. Each worker has startup cost (especially on Windows) and memory overhead. Profile first:

If is slower than, you have hit the overhead ceiling for your dataset's I/O pattern. For tiny in memory datasets, is often fastest.

Pitfall 8: Forgetting after the loader.

Data coming out of the DataLoader is always on CPU (even with; pinned memory is still CPU memory). You must explicitly move it to the device in your training loop. Use to allow the transfer to overlap with GPU computation:

Pitfall 9: with highly variable last batch.

If your model uses batch statistics (BatchNorm) and the last batch is much smaller than the rest, training can become unstable or raise dimension errors. Set to discard the final incomplete batch. For small datasets where dropping a batch hurts, use torch.nn.SyncBatchNorm or switch to LayerNorm.

Pitfall 10: Reusing a DataLoader iterator across epochs.

Each call creates a fresh iterator, re shuffles (if ), and re dispatches workers. Do not manually call and cache it across epochs, you will not get re shuffling and epoch boundaries will be wrong. Always use the DataLoader in a fresh for loop per epoch.

Terms used.

torch.utils.data.Dataset, Abstract base class for map style datasets. Requires len and getitem.

torch.utils.data.IterableDataset, Abstract base class for stream style datasets. Requires iter. No random access, no built in shuffle.

torch.utils.data.DataLoader, The iterator that wraps a Dataset, draws indices via a Sampler, calls getitem (optionally in worker processes), and assembles batches via collate fn.

collate fn, A callable that merges a list of individual samples into a batched tensor. The default handles uniform shapes; you write a custom one for variable length inputs.

num workers, Number of subprocess workers the DataLoader spawns for parallel data loading. means single process (synchronous).

pin memory, When True, allocates batch tensors in page locked (pinned) CPU RAM, enabling faster PCIe DMA transfers to GPU and allowing device placement.

persistent workers, When True, worker processes persist between epochs instead of being destroyed and respawned. Reduces per epoch startup overhead.

prefetch factor, How many batches each worker pre loads into the queue ahead of consumption. Default is 2 when workers 0.

drop last, When True, the DataLoader discards the final batch if it is smaller than batch size.

Sampler, Controls the order in which indices are drawn. RandomSampler (shuffle), SequentialSampler (no shuffle), WeightedRandomSampler (class rebalancing), DistributedSampler (DDP sharding).

torch.nn.utils.rnn.pad sequence, Utility that takes a list of variable length 1 D tensors and returns a 2 D padded tensor (or with )., Flag on and that issues the host to device copy asynchronously, allowing it to overlap with GPU computation. Only effective when the source tensor is in pinned memory.

get worker info, Function available inside worker processes that returns info about the current worker (its id, total number of workers, the dataset copy). Used to manually shard an IterableDataset across workers.

Map style vs Iterable style, Map style: random access by index, supports shuffle. Iterable style: sequential stream, no random access, must shard manually in multi worker settings.

Spawn vs Fork, Two multiprocessing start methods. Fork (Linux/macOS default) duplicates the parent process state cheaply. Spawn (Windows mandatory, Linux opt in) starts a fresh interpreter and re imports the script, requires the main guard and is slower to initialize.

Going deeper.

You now have the data side of training working. The next rung assembles the full loop: loss functions, optimizers, and learning rate schedulers that actually update the model's parameters.

A few topics to pursue beyond this lesson:

torchvision.transforms.v2, The modern transform API that handles images, bounding boxes, segmentation masks, and videos with a unified interface. It is the successor to torchvision.transforms (v1). See the official torchvision migration guide for the differences.

WeightedRandomSampler, When your classes are imbalanced (10,000 cats, 100 dogs), weighted sampling over samples the minority class during training so the model sees a balanced distribution per batch.

WebDataset / streaming formats, For massive datasets (millions of images) that do not fit on a single disk, the webdataset library provides an IterableDataset over tar archives stored on S3 or GCS. It integrates with PyTorch DataLoader and supports shuffle buffers.

NVIDIA DALI, A GPU accelerated data loading library that moves decode, augmentation, and normalization onto the GPU, removing the CPU from the hot path entirely. Worth investigating when the CPU is the bottleneck even with many workers.

torch.utils.data.random split, Splits a Dataset into non overlapping subsets (train/val/test) without copying data. Cleaner than manually indexing.

Next rung (L05, The Training Loop, Losses, and Optimizers): You have data arriving in batches. L05 connects those batches to a model and a loss function, explains the contract between logits and cross entropy (the source of one of the most common silent training bugs), and shows how to close the full training loop with an optimizer step.

Sources consulted: PyTorch 2.12 torch.utils.data docs Writing Custom Datasets tutorial Windows FAQ, PyTorch DataLoader spawn issue number 153594


Part 9. The Training Loop Losses And Optimizers.

The Training Loop, Losses, and Optimizers.
The contract: every part of training has a role, and breaking the contract (wrong loss input, stale gradients, wrong mode) produces silent bugs that look like learning.

Tier: Intermediate Lesson handle: Train the rung 3 CNN end to end on a real dataset: a clean train/validate loop with the correct logits aware loss, AdamW, a cosine scheduler, gradient clipping, and per epoch validation metrics plotted to show convergence.

Intuition.

Imagine you're coaching an athlete. Each training session has a ritual:
Show them a challenge (forward pass, run the input through the model).
Score how badly they did (compute the loss).
Wipe the whiteboard from last session (zero grad, clear stale gradients).
Figure out why they failed (backward, compute gradients).
Give corrective instructions (optimizer.step, nudge parameters).

If you skip step 3, today's corrections get tangled with yesterday's, the athlete receives contradictory signals. If you score them on the wrong rubric (wrong loss function), they optimize for the wrong thing entirely. If your instructions are too aggressive on day one and too timid by month three, progress stalls.

That's the full training loop. It's a ritual, not a suggestion. The order matters. The loss choice matters. The optimizer and scheduler together decide how fast and how confidently the athlete learns.

What's Actually Happening.

The canonical five step loop.

Each step has a precise role, By default, PyTorch accumulates gradients into across calls to. This is useful for gradient accumulation tricks (L09), but destructive if you forget it between batches. Calling zero grad resets every to zero before the new forward pass. Call it first, not last, putting it last works but invites confusion when you introduce gradient accumulation later.

Forward pass, runs your method, building the autograd computation graph along the way (see L02). The output is usually called logits, raw, unnormalized scores. They are not probabilities yet. This distinction is the most common silent bug in PyTorch.

Loss computation, reduces the batch of predictions to a single scalar. The loss function you choose determines what "wrong" means. Its input contract (logits vs. probabilities vs. log probabilities) must be respected exactly., Walks the computation graph backward, computing the gradient of the loss with respect to every parameter. After this call, param.grad is populated for every parameter in the model., Reads the tensors and applies the update rule (SGD, Adam, AdamW, etc.) to the parameter. After this call the model's weights have moved one step in the direction that reduces the loss.

Loss functions and their contracts.

This is where most beginner bugs hide. Each loss function expects its inputs in a specific form. Feeding the wrong form produces a numerically plausible looking loss that trains toward the wrong objective.

nn.CrossEntropyLoss, multi class classification.

This is the workhorse for single label classification. Internally it applies log softmax then NLLLoss. Because it applies log softmax itself, you must NOT apply softmax to the model output first. Passing probabilities (values that sum to 1) into CrossEntropyLoss is a silent bug: the function will take the log of values near 1 (giving near zero) and log of values near 0 (giving large negatives), producing a mangled loss signal that still decreases, just toward the wrong thing.

Label smoothing is available as a constructor argument, which softens hard targets slightly and often improves generalization.

Class weights can be passed as to handle imbalanced datasets.

nn.NLLLoss, when you want explicit log softmax control.

NLLLoss expects log probabilities, not logits and not raw probabilities. This two step form is equivalent to CrossEntropyLoss but is occasionally useful when you need the log probs for another purpose (e.g., beam search). Prefer CrossEntropyLoss otherwise.

nn.BCEWithLogitsLoss, binary or multi label classification.

For binary classification (one output neuron, is it A or B?) or multi label (one output neuron per label, each independently on or off). Applies sigmoid internally. Do not apply sigmoid before passing to this function, same class of bug as above.

Do not confuse with nn.BCELoss, which expects probabilities (sigmoid already applied) and is numerically less stable.

nn.MSELoss, regression.

For regression tasks where the target is a continuous value. No activation constraint, whatever your final layer outputs is fine as long as it's the same shape as the target.

Optimizers.

An optimizer reads from each parameter and applies an update rule. All PyTorch optimizers live in torch.optim and share the same interface: construct with, then call.

SGD with momentum.

The classic. SGD accumulates a velocity vector across steps (momentum), which smooths out noisy gradients and accelerates training in consistent directions. Requires careful learning rate tuning, too high and it diverges, too low and it crawls. Still competitive with Adam on image classification when tuned well; some papers report better final accuracy.

Adam.

Adaptive moment estimation. Maintains a per parameter running mean of gradients (first moment) and a running mean of squared gradients (second moment), using them to compute an adaptive per parameter learning rate. Much less sensitive to learning rate choice than SGD. The default is a reasonable starting point for most tasks.

AdamW, preferred default.

Adam had a subtle bug: its weight decay (L2 regularization) was entangled with the adaptive scaling, meaning larger gradient parameters got less regularization than intended. AdamW decouples weight decay from the gradient update, applying it directly to the parameters. This is the current standard for transformers and works well for CNNs too. Use AdamW over Adam by default.

Learning rate schedulers.

A fixed learning rate is rarely optimal. You want a large rate early (cover ground fast) and a smaller rate later (converge precisely without overshooting). Schedulers automate this.

All schedulers live in torch.optim.lr scheduler and are stepped after.

StepLR, simple decay.

Multiplies the LR by gamma every step size epochs. Blunt but predictable.

CosineAnnealingLR, smooth decay to near zero.

Decays the LR following a cosine curve from the initial LR to eta min (default 0) over T max steps. Smooth, well motivated, and widely used. A good default when you know your total epoch count.

OneCycleLR, warmup + anneal in one.

Ramps the LR up from a low value to max lr over the first 30% of training, then anneals it back down. Steps per batch, not per epoch. Powerful for fast convergence; requires knowing max lr (find with a learning rate range test or start at 10x your intended base LR).

Important: always call after, never before. The order matters for the LR that gets applied on the next iteration.

Gradient clipping.

Gradients can explode, especially in deep networks or early training when the loss landscape is steep. A single bad batch can produce enormous gradients that send parameters flying into a region the model never recovers from.

This computes the global L2 norm of all gradients concatenated into a single vector, and if it exceeds max norm, scales all gradients down proportionally so the norm equals max norm. The relative magnitudes of individual parameter gradients are preserved. is a common default; is sometimes used for RNNs and transformers. Check current docs for the full parameter list.

Train/validation split and metric tracking.

Training loss tells you whether the model is fitting the training data. It tells you nothing about generalization. You need a validation set, data the model never trains on, to measure whether learned patterns transfer.

The standard epoch structure:

enables dropout and batch norm running stats. disables them. disables gradient tracking, saving memory and compute during validation (you're not backpropagating).

Track at minimum:
Training loss, is the model fitting?
Validation loss, is it generalizing?
Validation accuracy (or task appropriate metric), is it actually right?

If training loss decreases but validation loss plateaus or rises, the model is overfitting. If both stay high, it's underfitting.

The Workflow (copy this).
Prepare your data, create a DataLoader for train and val splits (see L04).
Instantiate model, loss, optimizer, scheduler:
Write the training epoch function, forward, loss, zero grad, backward, clip, step.
Write the validation epoch function, model.eval, no grad, accumulate metrics.
Outer epoch loop, call train epoch, call val epoch, call scheduler.step, log metrics.
Plot train loss vs. val loss per epoch, verify they both decrease.
Diagnose, if val loss diverges from train loss, add regularization or reduce model size. If both are high, increase model capacity or learning rate.

Produce the Artifact.

Below is a complete, runnable training loop for a CNN on CIFAR 10, using the rung 3 nn.Module CNN pattern. Fill in your model from L03; the loop is the deliverable.

What to look for in the plots:
Both losses should trend down for the first several epochs.
Val loss that diverges upward while train loss keeps falling = overfitting. Reduce model size, add dropout, increase weight decay.
Both losses flat from epoch 1 = learning rate too low, or a gradient/loss bug. Add a print of inside the loop.
Val accuracy should reach 70, 80%+ on CIFAR 10 with this architecture after 20 epochs without exotic tricks.

Pitfalls.
Applying softmax before CrossEntropyLoss.

CrossEntropyLoss applies log softmax internally. If you pre apply softmax, you're passing probabilities in 0, 1 through log softmax again, which compresses everything toward zero and destroys the gradient signal. Training "works" (loss decreases) but toward a wrong objective. The model converges slowly to a bad solution and you never get an error.
Forgetting.

Without zero grad, each call to adds to existing tensors. After two batches, the gradients represent both batches. After ten, they represent ten. This is intentional for gradient accumulation (sum across N mini batches then call once), but catastrophic when you mean to step every batch.
Calling in training (or forgetting it in validation).

/ toggle two behaviors: dropout (on in train, off in eval) and batch normalization (uses batch stats in train, running stats in eval). Forgetting eval mode during validation makes metrics noisy and understated. Forgetting train mode makes training nondeterministic in the wrong direction.
Stepping the scheduler at the wrong time or in the wrong place.

OneCycleLR is the exception, it steps per batch, and its constructor takes steps per epoch to know total steps. Read the scheduler's docs before deciding when to call.
Logging loss instead of.

loss is a tensor with a computation graph attached. Accumulating tensors across batches keeps every graph alive simultaneously, exhausting GPU memory. extracts the Python scalar and releases the graph.
Using BCELoss instead of BCEWithLogitsLoss.

BCEWithLogitsLoss combines sigmoid and BCE in a single numerically stable operation. Always prefer it over manually calling sigmoid + BCELoss.
Targets are the wrong dtype for the loss.

Type mismatches raise a RuntimeError and are easy to fix, but "fix" means knowing which dtype each loss expects. Keep this mapping in your mental model.
Not separating train and val metrics correctly.

A surprisingly common bug: computing val accuracy from where logits came from the training loop (still in mode with dropout active). Always compute val metrics inside +. Even more subtle: computing running accuracy as (batch average) instead of (sample average). With variable batch sizes or a partial final batch, these differ.

Terms Used.

Logits, The raw, unnormalized output of a neural network's final linear layer, before any activation function. Values can be any real number. Loss functions like CrossEntropyLoss and BCEWithLogitsLoss expect logits, not probabilities., Resets all tensors on parameters to zero. Required before each call in a standard training loop, because PyTorch accumulates gradients by default., Applies the optimizer's update rule to each parameter using its current. Moves parameters in the direction that reduces the loss.

Learning rate (LR), A scalar that controls how large a step the optimizer takes in parameter space each iteration. Too large: diverges. Too small: trains slowly or stalls.

Learning rate scheduler, A wrapper around an optimizer that modifies the learning rate over training (typically decaying it). Examples: StepLR, CosineAnnealingLR, OneCycleLR.

Gradient clipping, Rescaling gradients so their global norm does not exceed a threshold before the optimizer step. Prevents exploding gradients from destabilizing training. Implemented by torch.nn.utils.clip grad norm.

Weight decay, A regularization technique that adds a penalty proportional to the magnitude of parameters. Encourages smaller weights. In SGD this is equivalent to L2 regularization; in AdamW it is decoupled from the adaptive scaling.

AdamW, The preferred variant of the Adam optimizer that decouples weight decay from the adaptive gradient scaling. Standard choice for modern deep learning.

CosineAnnealingLR, A scheduler that decays the learning rate following a cosine curve from the initial value to eta min over T max steps.

CrossEntropyLoss, PyTorch's combined function for multi class single label classification. Expects raw logits as input.

BCEWithLogitsLoss, Binary cross entropy loss that applies sigmoid internally. Used for binary or multi label classification. Numerically more stable than.

NLLLoss, Negative log likelihood loss. Expects log probabilities (i.e., the output of log softmax). Equivalent to CrossEntropyLoss when paired with log softmax.

Overfitting, When training loss decreases but validation loss plateaus or increases, meaning the model has memorized the training data without learning generalizable patterns.

/, Methods that toggle training specific behavior in modules like Dropout (on/off) and BatchNorm (batch stats vs. running stats). Must be set correctly before each phase., Context manager that disables gradient computation. Use during validation and inference to save memory and speed up forward passes.

Epoch, One complete pass through the training dataset. Training loss and validation metrics are typically logged once per epoch.

Going Deeper.

With the training loop solid, the next frontier is squeezing more out of your hardware. You've been training on whatever device PyTorch found, next you'll manage it explicitly.

Rung 6, Devices, Memory, and Mixed Precision covers:
Moving tensors and models between CPU and GPU deliberately, not by accident.
Understanding why OOM errors happen and how to read the memory budget.
Applying torch.amp mixed precision (float16/bfloat16) to get a significant speedup for free, with no accuracy loss on most tasks.

Bridge: you've already called on the model and tensors, rung 6 explains what that actually means in memory, what happens when the GPU runs out, and how halving the numerical precision of activations more than halves the memory you need.

Additional topics to explore before moving on:
Gradient accumulation, simulating a large batch size on a small GPU by accumulating gradients over multiple micro batches before calling.
Learning rate range test (LR finder), a technique for finding a good max lr for OneCycleLR or a baseline LR for any optimizer.
Early stopping, halting training when validation loss has not improved for N epochs, to save time and avoid overfitting.
PyTorch Lightning / Fabric, thin wrappers that encode the training loop best practices (correct mode switching, logging, device movement) into a reusable structure so you stop writing the same boilerplate.


Part 10. Devices Memory And Mixed Precision.

L06, Devices, Memory, and Mixed Precision.
Stop treating the GPU as a black box: manage device placement explicitly, understand what causes OOM, and apply mixed precision correctly with the modern torch.amp API.

Tier: Intermediate Lesson handle: Take the rung 5 training run and make it device agnostic and memory efficient: add torch.amp autocast + GradScaler (verify loss/accuracy holds), add gradient accumulation, and deliberately trigger then diagnose a CUDA OOM, reporting peak memory before and after.

Intuition.

Think of your GPU as a very fast, very small desk. Your CPU RAM is the filing cabinet across the room, enormous, but slow to reach. Training happens on the desk. Before you can work on a tensor, you have to carry it from the cabinet to the desk. Once the desk is full, everything grinds to a halt, that is a CUDA Out of Memory error.

Mixed precision is like switching from filing in full binders to filing in thin folders. The same number of pages fits, but each document takes less space. You still need some full binders (critical numerical operations stay in 32 bit), but most of the desk is now occupied by thinner folders. You move faster, you fit more on the desk, and, on GPUs with Tensor Cores, the math itself runs faster because the hardware has dedicated circuitry for the thin folder format.

Gradient accumulation is a scheduling trick. Instead of clearing the desk and presenting results to the boss (the optimizer) after every batch, you stack several batches' worth of work in a corner, then present the whole pile at once. The boss sees a larger effective batch without the desk ever having to hold it all simultaneously.

What's actually happening.

Device objects and tensors.

Every PyTorch tensor lives on exactly one device. The device is part of the tensor's metadata, alongside dtype, shape, and stride, and operations require both operands to be on the same device. The canonical representation is a string like, or (Apple Silicon), but PyTorch also accepts torch.device objects.

moves a tensor or an entire nn.Module to the target device. For modules it is in place; for tensors it returns a new tensor (the original is unchanged). Parameters and buffers registered with a module all move together when you call.

The CUDA memory model.

CUDA does not allocate and free GPU memory for every tensor individually, that would require slow round trips to the driver. Instead, PyTorch maintains a caching allocator: it requests large blocks of memory from CUDA up front and carves them up internally. The two key numbers are:
Allocated memory: bytes currently occupied by live tensors.
Reserved memory: bytes PyTorch has claimed from CUDA (includes free chunks inside its cache).

and expose these live. gives the peak since last reset. You can also call for a human readable breakdown.

OOM happens when the allocator cannot satisfy a new request and has no cache to reclaim. The error message always tells you how much it tried to allocate, how much is already allocated, and how much is reserved. The gap between reserved and allocated often points to fragmentation, memory is technically free inside PyTorch's cache but not contiguous enough for the new request. Setting the environment variable lets the allocator grow segments incrementally and is frequently the first thing to try before touching batch size.

The computation graph and memory pressure.

The training loop from L05 builds a computation graph on every forward pass. That graph is needed for backprop, so all intermediate activations are kept alive until completes. This means memory peaks during the backward pass, not during the forward pass. After and, the graph is released and allocated memory drops sharply. If you forget zero grad, gradients accumulate in buffers and memory climbs monotonically across steps.

Another common source of leakage: storing loss or outputs in a Python list across steps without calling or. Every tensor carries a reference to its computation graph; storing the tensor stores the graph.

non blocking transfers.

When a DataLoader uses, the host tensors are allocated in page locked (pinned) RAM that the GPU's DMA engine can read directly without OS involvement. Calling then starts the DMA transfer asynchronously, the CPU continues to the next line immediately while the GPU copies data in the background. Computation that depends on the data will correctly wait (the CUDA stream serializes it). The result: data loading and GPU computation can overlap in time.

Use in the DataLoader and in the transfer call together. Using without pinned memory falls back to a synchronous copy.

Mixed precision: the mechanism.

Modern GPUs (NVIDIA Volta and later, AMD CDNA, Apple M series) have Tensor Cores, dedicated matrix multiply units that run at roughly double throughput when inputs are 16 bit floats. The trade off is precision: 16 bit types have a narrower range and less mantissa resolution than 32 bit.

PyTorch's torch.amp module automates this with two cooperating tools, a context manager (and decorator) that intercepts eligible operations (matmuls, convolutions, linear layers) and casts their inputs to the target dtype automatically, leaving sensitive operations (loss computation, reductions, softmax) in float32. You do not need to cast anything manually., addresses the core problem with float16 specifically: gradients that would be representable in float32 may underflow to zero in float16. GradScaler multiplies the loss by a large scale factor before, making gradients large enough to survive float16 arithmetic, then divides them back before the optimizer step. It monitors for inf/NaN gradients and skips the optimizer step (discarding the batch) when detected, reducing the scale factor. When batches are clean, it gradually increases the factor back up.

bfloat16 vs float16: bfloat16 has the same exponent width as float32 (so the same dynamic range) but only 7 mantissa bits versus float32's 23. This means gradients rarely underflow, and GradScaler is not needed or recommended with bfloat16. float16 has more mantissa bits (10) but a much narrower exponent range, making underflow a genuine problem and GradScaler essential. Which one to use: bfloat16 is generally preferred on Ampere and later NVIDIA GPUs and on TPUs; float16 may still be preferred on older hardware or when Tensor Core throughput for bf16 is lower, check the spec sheet for your hardware.

The modern, unified API (as of recent PyTorch releases, the older torch.cuda.amp.autocast and torch.cuda.amp.GradScaler are deprecated):

Gradient accumulation.

Gradient accumulation simulates a large batch size when memory prevents you from fitting it directly. You run N forward/backward passes without calling, letting gradients accumulate in tensors. After N steps you call step and zero grad. The effective batch size seen by the optimizer is.

The critical detail with loss scaling: divide the loss by accumulation steps before scaling and calling. Without this, the gradient magnitude grows proportionally to N, which throws off the optimizer's calibration (weight decay, momentum history, and adaptive second moments were all tuned for a certain gradient scale).

With GradScaler, call and only at the accumulation boundary, not at every micro step. If you call update mid accumulation, you change the scale factor mid batch, making your accumulated gradients inconsistent.

The workflow (copy this).
Resolve device once at startup.
Move model and data to device.
Decide your dtype and configure AMP.
Write the device agnostic training step with gradient accumulation.
Instrument memory.
Deliberately trigger and diagnose OOM.

To trigger OOM intentionally for learning purposes, temporarily set an absurdly large batch size or allocate a giant tensor before your training loop:

Read the error message carefully, it always tells you three numbers: (1) what you tried to allocate, (2) what is already allocated, and (3) total GPU memory. The gap between (3) and (2) is what the caching allocator is holding in reserve.

Produce the artifact.

Below is a self contained training script that builds directly on L05. Fill in the sections.

What to observe:
Run with first. Record peak allocated memory and final val accuracy.
Run with. Record the same.
Optionally try (with GradScaler active).
Compare the three peak memory numbers and val accuracy numbers in a comment at the top of the file. The accuracy should be essentially identical; memory savings vary by hardware.

Pitfalls.
Calling inside the accumulation loop.

Mistake:

Fix: Call scaler.step, scaler.update, and optimizer.zero grad only at the accumulation boundary. All micro steps in between just call.
Forgetting to divide loss by ACCUM STEPS.

Mistake: Accumulating N un normalized losses before a single optimizer step. The effective learning rate is multiplied by N.

Fix: before. This keeps gradient magnitudes consistent with what the optimizer expects.
autocast around the loss, not just the model.

Wrapping inside autocast is intentional, the cross entropy loss works fine in float32 or bf16. What you must not do is wrap inside autocast; keep autocast on the forward pass only.
Using torch.cuda.amp.autocast (deprecated).

The old namespace torch.cuda.amp.autocast and torch.cuda.amp.GradScaler are deprecated as of recent PyTorch releases. Use and. This matters for code that may run on MPS or CPU, the new API is device type agnostic. Check current PyTorch release notes for the exact deprecation timeline.
OOM is not always "the batch is too big".

Fragmentation can cause OOM even when nominally enough memory is available. Before reducing batch size, try:
(environment variable before import).
at epoch boundaries (releases unreferenced cache blocks; does not free live tensors).
Check for tensor accumulation bugs: are you storing history without?
Check that you are calling. Forgetting it causes buffers to grow.
Inference with autocast off causes dtype mismatch.

If you train with float16 weights (some workflows freeze weights in half precision) and run inference without autocast, you may encounter dtype errors. The safe default: always wrap inference in the same autocast context you used during training.
on CPU only systems causes a warning.

is a no op on CPU only systems, but on some configurations it emits warnings. Guard it:
GradScaler with bfloat16.

You do not need and should not use GradScaler with bfloat16, the dynamic range of bf16 matches float32, so gradient underflow is not a problem. Using GradScaler with bf16 wastes computation (the scaler still runs its inf/NaN checks) and adds no benefit. Conditionally enable the scaler:

Terms used.

Device, the compute unit a tensor lives on, (NVIDIA GPU), (Apple Silicon GPU), or for a specific GPU index., moves a tensor or nn.Module to the given device, returning a new tensor or mutating the module in place., hint to start a host to device (or device to device) copy asynchronously when the source is in pinned memory, allowing CPU execution to continue while the DMA transfer proceeds.

Pinned memory, page locked CPU RAM that bypasses OS virtual memory paging and can be accessed directly by the GPU's DMA engine. Enabled via in DataLoader.

CUDA caching allocator, PyTorch's internal memory manager that requests large blocks from the CUDA driver and sub allocates from them, avoiding per tensor driver calls.

Allocated memory, bytes currently held by live tensors.

Reserved memory, bytes claimed from CUDA by PyTorch's caching allocator, including free chunks not yet returned to CUDA.

torch.cuda.OutOfMemoryError, raised when the caching allocator cannot satisfy a new allocation request even after trying to consolidate free cache blocks., releases unreferenced free blocks from PyTorch's cache back to CUDA. Does not free memory held by live tensors.

Mixed precision / AMP, training strategy that uses 16 bit floats for compute heavy operations and 32 bit floats for numerically sensitive ones, implemented by torch.amp.autocast., context manager that automatically casts eligible operations to a lower precision dtype. The unified, device agnostic replacement for torch.cuda.amp.autocast.

float16 (FP16), 16 bit IEEE float with 10 mantissa bits and 5 exponent bits. Fast on Tensor Cores; narrow dynamic range requires loss scaling.

bfloat16 (BF16), Brain Float 16: 7 mantissa bits, 8 exponent bits (matching float32's range). Gradient underflow is rare; GradScaler typically not needed.

Tensor Cores, dedicated hardware units in NVIDIA Volta+ (and equivalents on AMD/Apple) that compute matrix multiplications at higher throughput in 16 bit formats.

Loss scaling, multiplying the loss by a large constant before to bring FP16 gradients out of the underflow range, then dividing before the optimizer step., manages dynamic loss scaling: increases the scale factor when gradients are clean, decreases it and skips the optimizer step when inf/NaN is detected. Required with float16; unnecessary with bfloat16.

Gradient accumulation, running multiple forward/backward passes before a single optimizer step to simulate a larger batch size without holding the full batch in memory simultaneously.

Effective batch size. The optimizer sees one gradient update whose magnitude corresponds to this many samples., resets the peak counters so max memory allocated reflects only subsequent usage.

Going deeper.
Official AMP tutorial, (https://docs.pytorch.org/tutorials/recipes/recipes/amp recipe.html), the authoritative source with full working code and the current API.
Memory visualization, + dump snapshot + the interactive viewer at. Essential for understanding fragmentation.
PYTORCH CUDA ALLOC CONF, the environment variable that controls the allocator; is the most impactful single option for fragmentation. See current docs for the full option list.
torch.backends.cuda.matmul.allow tf32, on Ampere GPUs, TF32 mode gives a third option between float32 and float16 for matrix multiplications with essentially no code change.

Bridge to L07, Saving, Loading, and Reproducibility: You now have a full training run that may span hours or days. The next rung covers how to checkpoint not just the model weights but the entire training state, optimizer, scaler, scheduler, RNG state, so you can resume without losing progress, and how to load checkpoints safely across devices and PyTorch versions.


Part 11. Saving Loading And Reproducibility.

Saving, Loading, and Reproducibility.
Checkpoint everything, trust nothing by default: persist and restore complete training state safely, portably, and with honest expectations about determinism.

Tier: Advanced Lesson handle: Implement resumable training: checkpoint model+optimizer+scheduler+scaler+epoch, kill the process mid run, and resume to bit similar continuation; load the same weights onto CPU via map location and with, noting why the insecure pickle default changed.

Intuition.

Imagine you are copying a novel by hand. Halfway through chapter 14, your pen runs out of ink. If all you saved was the last complete sentence you wrote, you can pick up from there. But if you also forgot to note which chapter you were in, which style guide you were following, and where you left your bookmark, you have to start over from page one.

Training a neural network is the same problem. The model weights are the sentences you have written. But the optimizer has accumulated momentum, a kind of "velocity" that has taken thousands of steps to build up. The learning rate scheduler has its own internal clock. The AMP gradient scaler has calibrated its scale factor. The epoch counter tells you where in the data you stopped. Lose any of these and you do not resume training, you restart it, silently, with no error message.

There is a second problem layered on top: the file format. PyTorch's default serialization uses Python's pickle module, which can execute arbitrary code when loaded. Loading a checkpoint from an untrusted source, a downloaded model, a collaborator's file, with torch.load and no safety flags is equivalent to running an unsigned executable. The framework has been tightening this since version 2.0, and as of PyTorch 2.6 (January 2025) the default for weights only was flipped to True. Code written before that version that relied on the old default now emits errors or warnings. Understanding why that happened tells you exactly what the safe alternatives are.

Reproducibility is the third thread. You want runs to be deterministic: same seed, same result. In practice, GPU operations are not guaranteed to be bitwise deterministic unless you go out of your way to enable deterministic algorithms, and even then, there are genuine caveats across hardware, driver versions, and PyTorch releases. This lesson is honest about those limits so you stop chasing phantom non determinism and start managing it deliberately.

What's actually happening.

state dict: the portable slice of a module.

Every nn.Module exposes, which returns an OrderedDict mapping string keys (parameter and buffer names) to tensors. This is just Python data, no references to your class, no bytecode, no closure. Because of that, it survives Python version changes, class renames, and partial loads in ways that saving the whole model object cannot.

loads those tensors back. With (the default), every key in the checkpoint must match a key in the model and vice versa, any mismatch raises a RuntimeError. With, missing or unexpected keys are silently skipped and returned in the result object:

Use when fine tuning a pretrained backbone that has a different head, or when loading a checkpoint that predates a minor architecture change. Use in production, silent key mismatches are a real source of "it loaded but the model is garbage" bugs.

Optimizers also have and. The optimizer state includes the step count and, for adaptive methods like Adam, the first and second moment estimates for every parameter. Without these, Adam restarts from zero momentum, your loss curve will spike before recovering. Same for (which holds the step counter and last computed LR) and (which holds the current scale factor and the count of consecutive non infinite gradient steps).

torch.save and torch.load: pickle under the hood.

serializes obj with pickle. obj can be anything: a tensor, a dict, a module, a tuple. deserializes it. The security issue is that pickle can embed arbitrary callable objects, and deserializing them runs code. A malicious file can execute shell commands on load.

PyTorch's response was weights only:
restricts deserialization to tensors, primitive Python types (int, float, bool, str), and basic containers (dict, list, tuple). Anything else raises an error. This is now the default as of PyTorch 2.6.
restores the old behavior. You must pass this explicitly if you saved non tensor objects (like a full nn.Module instance or a custom class).

If you have a checkpoint that contains only tensors and standard Python scalars, which all well structured checkpoints should, works perfectly.

If you saved something non standard, you can allowlist specific classes:

map location: loading onto a different device.

When a checkpoint is saved on a GPU machine, every tensor in it records its device (e.g., ). If you load that checkpoint on a CPU only machine, or on a machine with a different GPU index, PyTorch will try to restore to the original device, which may not exist.

map location tells PyTorch to redirect device placement on load:

The most common pattern: load with, then call and after. This keeps loading device agnostic.

safetensors: a pickle free format.

The safetensors library (maintained by Hugging Face) stores tensors in a simple binary format with no pickle at all. The header is a JSON blob; the body is raw tensor data at fixed offsets. It is memory mappable (fast partial loads), supports lazy loading (load only the tensors you need), and is cross language (Python, Rust, JavaScript bindings all exist).

For whole model convenience, safetensors.torch also exposes save model and load model which handle shared tensors (tensors that share storage) correctly, something save file does not do automatically.

The main limitation: safetensors stores only tensors. You cannot use it to store your full checkpoint dict that includes integers (epoch, step) and Python scalars. The standard practice is to store the model weights as and a small metadata dict (epoch, loss, scheduler state, scaler state) as a separate or file.

Seeding and determinism.

PyTorch draws random numbers from several independent generators:

also seeds the CUDA generator on the current device; manual seed all seeds all devices. For reproducibility you typically set all four.

Even with identical seeds, GPU operations are not guaranteed to be bitwise reproducible by default because:
CUDA kernels use floating point reductions that may execute in different orders depending on parallelism.
cuDNN selects algorithms at runtime via an autotuning pass ( by default in some contexts), and the fastest algorithm may vary by run.
cuBLAS uses workspace based algorithms that depend on memory alignment at runtime.

To request deterministic behavior:

is the strong version: it will raise a RuntimeError if any operation does not have a deterministic implementation. This is useful for auditing a codebase, but it may break models that use ops without deterministic CUDA kernels. Use to get warnings instead of errors while you audit.

The honest caveats:
Determinism is not guaranteed across PyTorch versions, CUDA versions, or hardware.
Determinism is not guaranteed across CPU and GPU even with the same seed.
Full bitwise reproducibility is not the same as scientifically reproducible results. For most research purposes, logging hyperparameters, seeds, and framework versions is sufficient.
Check the current PyTorch reproducibility documentation before relying on any specific behavior, it changes as new ops are added.

The workflow (copy this).

Goal: A training loop that saves a complete checkpoint every N epochs, resumes correctly after interruption, and loads weights safely for inference.
Decide what goes in the checkpoint. For resumable training: model weights, optimizer state, scheduler state, scaler state (if using AMP), current epoch, and the best validation metric seen so far. Keep it to a flat dict.
Write a save checkpoint function. Call state dict on each stateful object. Save with torch.save to a temp file, then atomically rename it to the real path, this prevents a corrupted checkpoint from a mid write crash.
Write a load checkpoint function. Load with and. Call load state dict on each stateful object. Return the epoch to resume from.
Hook save and load into the training loop. At the top of the loop, check for an existing checkpoint and load it. At the end of each epoch (or every N steps), save.
Set seeds before training starts. Set all four generators with the same seed. If you need deterministic GPU ops, set the CUBLAS env var and call torch.use deterministic algorithms.
Verify the resume. Train for 5 epochs, kill the process at epoch 3, resume, confirm the loss at epoch 4 matches what it would have been without interruption (at least approximately, exact bitwise match requires also saving/restoring RNG state).

Produce the artifact.

Inference only loading (no optimizer, no scaler).

Using safetensors for weights only.

For models with shared tensors (e.g., weight tied language models), prefer:

Pitfalls.

Pitfall 1: Saving the whole model object instead of state dict.

Loading the whole model object requires the class to be importable at load time with the same module path. If you rename the class, move the file, or load in a different project, you get a ModuleNotFoundError or silently load the wrong class.

Pitfall 2: Forgetting to move optimizer state after loading on CPU.

After, the optimizer's internal tensors (momentum buffers, second moment estimates) are on CPU if you loaded with. They will not automatically move when you call. You must loop over optimizer.state and move them explicitly, as shown in load checkpoint above, or you will get device mismatch errors on the first backward pass.

Pitfall 3: Off by one on the resume epoch.

If you save at the end of epoch E and resume by restoring, your loop will re run epoch E instead of starting at. Always save the epoch that just completed and resume at. See load checkpoint above.

Pitfall 4: breaks on complex checkpoint objects.

If you saved a checkpoint containing a non tensor, non primitive object, a defaultdict, a custom dataclass, a pathlib.Path, will raise. Fix this in two ways:
Restructure the checkpoint to contain only tensors, dicts, lists, and Python primitives (the right long term fix).
Allowlist the specific class: before calling torch.load.

Do not reach for as the default fix, that undoes the security benefit.

Pitfall 5: Seeding only torch.manual seed and missing other RNGs.

DataLoader shuffling uses Python's random module via the sampler. NumPy operations in transforms use np.random. If you seed only torch.manual seed, data order and augmentation will differ across runs. Set all four generators.

Additionally, DataLoader workers have their own RNG state. Pass a worker init fn to seed each worker:

Pitfall 6: Expecting bitwise reproducibility across PyTorch versions.

makes a given run deterministic on a given machine with a given PyTorch version. It does not guarantee the same numbers if you upgrade PyTorch or move to different GPU hardware. Track your environment with torch. version, the CUDA version, and your GPU model alongside experiment logs. That is the reproducibility that matters for science.

Pitfall 7: Not testing resume before needing it.

The first time you discover a resume bug should not be when your 72 hour training run crashes at hour 71. Write a smoke test: train for 5 steps, save, load, train 5 more steps, compare the loss to a reference run that trained 10 steps uninterrupted. The two should be numerically close (exact match requires also saving/restoring RNG state, see below).

Pitfall 8: Forgetting to save RNG state for exact bitwise resume.

For truly bit identical continuation you must also save and restore the RNG states:

Note: returns a ByteTensor, which is a tensor and is safe under. The NumPy and Python RNG states are plain Python objects; store them separately (e.g., in a small JSON file) if you want to stay pure tensor in the checkpoint.

Terms used.

state dict, An OrderedDict mapping parameter/buffer names to tensors, returned by. The portable, class independent way to persist model weights., Loads a state dict back into a module. requires exact key matching; allows missing or unexpected keys and returns them for inspection.

torch.save / torch.load, Serialize/deserialize Python objects using pickle. torch.load accepts weights only and map location keyword arguments.

weights only, A torch.load parameter. True restricts deserialization to tensors and primitives, safe against malicious pickle payloads. Default changed from False to True in PyTorch 2.6.

map location, A torch.load parameter. Redirects tensor device placement during load, allowing a GPU checkpoint to be loaded on CPU or on a different GPU., Serializes the AMP scaler's current scale factor and step tracking, necessary for resumable mixed precision training.

safetensors, A Hugging Face binary format that stores tensors without pickle. Fast, memory mappable, cross language, and safe by construction., Instructs PyTorch to use only ops with deterministic CUDA implementations, raising RuntimeError (or warning with ) on non deterministic ops.

CUBLAS WORKSPACE CONFIG, An environment variable that controls cuBLAS workspace allocation mode. Must be set to (or similar) to enable deterministic cuBLAS behavior on CUDA 10.2+. Set it before importing torch.

add safe globals, allowlists non standard Python types so they can be deserialized with.

Atomic write, Writing to a temporary file then calling os.replace to rename it to the target path, ensuring the checkpoint is never partially written.

Going deeper.

Save the RNG states for exact resume. The artifact above produces a numerically close resume; for bit identical you must also checkpoint and restore, and. This is most important in stochastic data augmentation pipelines.

Explore torch.distributed.checkpoint (DCP). For distributed training (covered in L09), torch.save on a single rank is a bottleneck. DCP lets each rank save its own shard and reconstructs a coherent checkpoint on load, the right tool once you move beyond single GPU.

Read the official reproducibility page. The PyTorch docs maintain a current list of non deterministic operations and their status. Given that this changes with each release, it is worth checking: https://pytorch.org/docs/stable/notes/randomness.html

Next rung, L08: Debugging and Profiling Training. You now know how to persist and restore state correctly. L08 teaches you how to read what is happening inside a running (or broken) training loop: localizing NaN sources, reading gradient statistics, and using the PyTorch profiler to tell a compute bottleneck from a data feeding bottleneck. The skill of debugging assumes you can reproduce a bad run, which is exactly what this lesson equipped you to do.


Part 12. Debugging And Profiling Training.

L08, Debugging and Profiling Training.
Systematic over superstitious: localize NaNs with the computation graph, read gradient statistics, and use the profiler to tell a compute bottleneck from a starved GPU.

Tier: Advanced Lesson handle: Take a deliberately broken training run (NaN loss + a starved GPU) and fix it methodically, use detect anomaly and gradient norm logging to localize the NaN, then use torch.profiler to prove the GPU is dataloader bound and raise utilization by tuning the input pipeline.

Intuition.

Imagine a car that sometimes fails to start. A novice opens the hood, wiggles wires at random, and tries again. An experienced mechanic has a checklist: battery voltage first, then fuel pressure, then spark. The checklist works because every symptom has a finite list of causes, and each test eliminates half the search space.

A PyTorch training run that produces NaN loss, flat learning curves, or slow throughput is the same kind of problem. The gap between a struggling practitioner and a confident one is not cleverness, it is having a checklist and knowing which instrument to reach for first.

This lesson gives you two instruments:
The gradient debugger, a suite of tools (detect anomaly, norm logging, isnan/isinf checks) that let you localize numerical failures to a specific layer and operation.
The profiler, torch.profiler, which measures where wall clock time actually goes so you can distinguish "the GPU is the bottleneck" from "the GPU is sitting idle waiting for data."

By the end you will have both instruments in hand and a repeatable procedure for using them.

What's Actually Happening.

The two failure modes.

Training failures cluster into two broad families:

Numerical failures, loss becomes NaN or Inf, gradients explode or vanish, the model learns nothing even though the loop runs without error. These are bugs in the computation graph: a division by zero, a log of a negative number, a weight initialization that sends activations into saturation.

Throughput failures, the model does learn, but slowly, not because the learning algorithm is wrong, but because the GPU is idle most of the time waiting for data, or because an inefficient operation inside the loop serializes work that could be parallel. The GPU utilization gauge reads 20 % when it should read 90 %+.

These two families require completely different diagnostics. Using the profiler to debug a NaN is like measuring tyre pressure to diagnose a transmission fault. The checklist below keeps the tools matched to the symptom.

How NaNs propagate.

PyTorch evaluates operations eagerly. When a NaN enters the computation graph, say, returns, and returns NaN, it propagates forward through every downstream operation silently. By the time runs, the gradient at every parameter is NaN, and replaces every weight with NaN. The run continues, the loop prints every step, and nothing learns.

The tricky part: the NaN may originate several layers before it surfaces. You need to trace backward through the forward pass to find the source.

torch.autograd.detect anomaly does this automatically. When enabled, PyTorch re runs the backward pass with extra bookkeeping: every backward function checks whether its output contains NaN or Inf, and if so raises a RuntimeError with a stack trace pointing at the forward operation that created the problematic backward node. This is invaluable, without it, you only know the loss is NaN; with it, you know it was F.log softmax on line 47.

The cost: detect anomaly roughly doubles training time and memory. Use it only during debugging, never in production.

How the computation graph accumulates gradients.

Recall from L02: PyTorch builds a DAG of Function nodes during the forward pass. Each leaf tensor with accumulates its gradient in. Calling backward walks the DAG in reverse, applying the chain rule at each node.

Two consequences for debugging:
Gradients accumulate by default. If you forget, every backward pass adds to the existing. After a few steps the gradients are enormous, this is one cause of exploding gradients that has nothing to do with the model architecture.
Detaching breaks gradient flow. If you accidentally detach a tensor mid forward (, converting to numpy and back, or wrapping in a block), parameters upstream of the detach get zero gradients. The loss goes down but only the downstream parameters learn, a subtle, hard to spot bug.

Gradient norms as a health signal.

The L2 norm of the gradient vector for a parameter tells you how strongly that parameter is being pushed. In a healthy run:
Norms should be roughly stable across steps, or slowly decreasing.
They should be similar across layers (very deep networks sometimes have orders of magnitude differences, a symptom of vanishing/exploding gradients by layer depth).
A sudden spike to inf means an explosion is in progress.
A sudden drop to zero means gradients stopped flowing through that part of the graph.

torch.nn.utils.clip grad norm returns the pre clip total norm as a float. Log that number every step (or every N steps) before clipping. It is the single most useful training health metric after loss and validation accuracy.

How torch.profiler works.

The profiler attaches hooks to PyTorch's dispatch layer and CUDA event system. For every operator call it records:
CPU time: time from when Python calls the op to when the C++ kernel returns to Python.
CUDA time (if ProfilerActivity.CUDA is requested): time the CUDA kernel actually ran on the GPU, measured with CUDA events. This is independent of CPU time, CUDA is asynchronous, so a CPU call returns immediately while the GPU kernel is still running.

The schedule controls which training steps are recorded, because profiling adds overhead you do not want on every step:
wait: profiler is off. Steps pass normally.
warmup: profiler traces but discards results. This drains any initialisation overhead (CUDA context creation, JIT compilation) that would skew the measurement.
active: profiler traces and keeps results. These are the steps you analyse.
repeat: how many wait becomes warmup becomes active cycles to run. means repeat indefinitely.

A typical setting, skip step 0, warm up on step 1, record steps 2, 4.

Reading CPU vs GPU time.

The profiler output distinguishes two fundamentally different situations:

The dead giveaway for a dataloader bottleneck: in the profiler trace, you see a long DataLoader. iter or collate fn span on the CPU, followed by a brief GPU kernel burst, followed by another long idle CPU span. The GPU is starving: it finishes a batch in milliseconds, then waits hundreds of milliseconds for the next one.

(run in a separate terminal: ) gives a real time GPU utilisation percentage. If it reads 20, 30 % during training, the GPU is data bound. A well fed training run on a modern GPU should sustain 80, 95 % utilisation on large batches.

The Workflow (copy this).

Phase 1, Triage the symptom.

Numerical failures and throughput failures need different instruments, this triage routes you to the right one before you touch either.

Phase 2, Profile throughput.

Produce the Artifact.

Below is a complete, runnable script that deliberately contains two bugs, a NaN producing operation and a starved dataloader (num workers=0), and then fixes both. Read the comments; they are part of the lesson.

What to look for in the profiler output.

After running both profile dataloader calls, open TensorBoard and compare:
broken (num workers=0): the DataLoader. iter span dominates the timeline. The GPU kernel (if using CUDA) or forward and loss block is a tiny sliver. CPU time for data ops CPU time for model ops.
fixed (num workers=4): the data spans shrink dramatically. forward and loss and backward now fill most of the timeline. GPU utilisation (if measured) climbs to a much higher percentage.

In the key averages table, look at the cpu time total column. In the broken version, SlowDataset. getitem (or / collate) will be near the top. In the fixed version, it will drop below the model operators.

Pitfalls.
Loss not decreasing checklist (before reaching for the debugger).

Before you assume there is a bug in your model, run through this list in order. Each item has caught experienced practitioners:

Learning rate is wrong.
Too high: loss oscillates wildly or explodes in the first few steps. Too low: loss decreases at the pace of geological time or not at all. Symptom: validation loss tracks training loss (good sign, not overfitting) but both are stuck.
Fix: try LR = 1e 3 (Adam) or 1e 2 (SGD with momentum) as starting points. Use a learning rate finder if unsure.

Data is leaking from the validation set into training.
You shuffled the full dataset before splitting, or you fit a scaler on train+val combined. The model looks like it generalises because it has seen the validation examples.
Fix: split first, then fit any statistics (mean, std, vocabulary) on the training split only.

Label/logit mismatch (the silent killer).
CrossEntropyLoss expects raw logits (unnormalised). NLLLoss expects log probabilities from log softmax. If you pass softmax outputs to CrossEntropyLoss, it applies softmax again, the result is mathematically wrong but does not raise an error. Loss will be higher than expected and accuracy will plateau.
Fix: know which loss function expects what. CrossEntropyLoss = softmax + NLL internally. NLLLoss = NLL only. Never apply softmax before CrossEntropyLoss.

Frozen parameters.
You called on a layer (or loaded pretrained weights with ) and forgot to re enable gradients. The layer never updates.
Fix: add a sanity check after the first backward:

zero grad called after step instead of before.
Gradients accumulate across batches. By step 2, the effective gradient is the sum of step 1 and step 2. Training appears to work but is numerically wrong and unstable.
Fix: always zero grad becomes forward becomes loss becomes backward becomes step, in that order.

Wrong reduction in the loss function.
(instead of the default ) scales the loss by the batch size. With large batches, the loss is enormous, the gradients explode, and weights blow up in one step.
Fix: prefer unless you have a specific reason to use.
detect anomaly gives an unhelpful traceback.

Sometimes the traceback points to an internal autograd node (MulBackward0) with no obvious user code in the stack.

Fix: run the forward pass under detect anomaly with a single sample and step through the model layer by layer, printing after each operation. Bisect to the offending line.
detect anomaly enabled in production.

It is 2, 5x slower and uses substantially more memory. Always wrap it in a flag:

Or enable it globally only when a flag is set:
Profiling too few or too many steps.

Too few active steps: the profiler captures the warmup effects (JIT compilation, first batch CUDA kernel launch) and the results are misleading.
Too many: the trace JSON becomes enormous and TensorBoard slows to a crawl.
Rule of thumb: to is almost always sufficient for diagnosing a pattern. If you need statistical confidence, use to collect multiple windows.
called in the wrong place.

must be called once per training iteration, at the end of the iteration, after. Calling it inside the data loop, or at the top of the iteration, desynchronises the schedule and produces empty or malformed traces.
Forgetting when raising num workers.

With, each DataLoader epoch spawns new worker processes unless. The spawn overhead (hundreds of milliseconds) appears in the first batch of every epoch as a spike, and can dominate short epochs. Always pair with for iterative training.
on a CPU only machine.

pin memory pins host tensors into non pageable memory so the CUDA DMA engine can transfer them to GPU without an intermediate copy. On a CPU only machine it has no benefit and adds allocation overhead. Guard it:
Gradient clipping masking an explosion.

clip grad norm silently clips gradients without any warning. If the total norm is thousands and you clip to 1.0, training appears stable but the model is making tiny steps when it should be making large corrections. Always log the pre clip norm (the return value of clip grad norm ) and alert when it is consistently large.

Terms Used.

torch.autograd.detect anomaly
A context manager (also available as ) that instruments the backward pass to detect NaN/Inf in gradient outputs and raise a RuntimeError with a traceback pointing at the originating forward operation.

Gradient norm
The L2 norm of the gradient tensor for a parameter. Used as a health signal, spikes indicate explosion, zeros indicate vanishing or detached flow.

torch.nn.utils.clip grad norm
Clips the total gradient norm of all model parameters to a maximum value. Returns the pre clip total norm. In place on tensors.

torch.profiler.profile
The main profiler context manager. Wraps a training loop and records operator level CPU and CUDA timing data.

torch.profiler.schedule
A callable that returns a ProfilerAction (SKIP, WARMUP, RECORD, RECORD AND SAVE) for each training step. Controlled by wait, warmup, active, and repeat arguments.

ProfilerActivity.CPU / ProfilerActivity.CUDA
Flags passed to to select which timers to enable. CUDA activity requires a CUDA capable device and adds CUDA event overhead.

tensorboard trace handler
A callback passed to on trace ready that serialises the profiler trace to a TensorBoard compatible JSON file at the end of each active window.

record function
A context manager  that adds a named annotation to the profiler trace, making it easy to identify user defined code regions in the TensorBoard timeline.

GPU starvation / dataloader bottleneck
The condition where the GPU finishes processing a batch faster than the CPU can prepare the next one, leaving the GPU idle. Symptom: low GPU utilisation (e.g. 20, 30 %) despite a training loop that appears to be running.

num workers
DataLoader parameter controlling how many subprocesses are spawned to load data in parallel. means synchronous, single process loading (the main bottleneck cause). A common starting value is 4, adjusted upward until GPU utilisation stops climbing.

pin memory
DataLoader parameter that allocates tensors in pinned (page locked) host memory, enabling faster asynchronous DMA transfers to the GPU. Only meaningful when a CUDA device is in use.

persistent workers
DataLoader parameter (requires ) that keeps worker processes alive across epochs, eliminating the process spawn overhead at the start of each epoch.

prefetch factor
DataLoader parameter (requires ) controlling how many batches each worker pre fetches. Higher values hide I/O latency at the cost of memory.

Label/logit mismatch
A class of silent bug where the output of the model is in the wrong space for the chosen loss function (e.g., softmax normalised probabilities passed to CrossEntropyLoss, which applies softmax internally). Produces no error, just a wrong training signal.

Gradient accumulation
When is omitted, PyTorch adds each backward pass's gradients to the existing values (by default). Intentional gradient accumulation is used for effective batch size scaling; unintentional accumulation is a bug.

Going Deeper.

Read next in the PyTorch docs:
torch.autograd.detect anomaly
torch.profiler tutorial
DataLoader performance

Adjacent topics worth exploring:
TensorBoard's Profiler plugin, the trace view, kernel view, and memory view each answer a different question; spend time with all three.
torch.compile and profiling, once you switch to compiled mode (L10), the profiler trace looks different (fused kernels, triton ops); learn to read it in that context.
Weights & Biases / MLflow gradient histograms, logging histograms per layer per epoch gives a richer signal than the scalar norm alone; useful for diagnosing depth related vanishing gradients in transformers.
CUDA event synchronisation, is sometimes needed before timing GPU operations manually (without the profiler); understanding why reveals the asynchronous execution model.

Bridge to L09, Scaling Out (Distributed Training):
The debugging skills from this lesson transfer directly to distributed runs, but failures become harder to diagnose because they may manifest on only one rank. Before scaling out, make sure a single GPU run is numerically clean and GPU bound. A distributed training run built on a broken single GPU run is dramatically harder to debug.


Part 13. Scaling Out Distributed Training.

Scaling Out, Distributed Training.
Many GPUs, one model: replicate parameters across workers with DDP when the model fits; shard them with FSDP2 when it doesn't.

Tier: Expert Lesson handle: Convert the single GPU run to multi GPU DDP launched with torchrun (correct DistributedSampler, per rank logging, only rank 0 checkpointing), confirm near linear throughput scaling, then articulate exactly when you'd reach for FSDP2 instead and what it shards.

Intuition.

Imagine you are baking hundreds of loaves of bread for a banquet. One baker (one GPU) can only handle so many loaves per hour. The obvious fix: hire more bakers, give each the same recipe, split the raw dough evenly, and at the end of the day synchronize on the single best technique by averaging everyone's notes. That is DistributedDataParallel (DDP) in a sentence, every worker holds a full copy of the recipe (model weights) and works on a different slice of the data.

Now imagine the recipe itself is so massive it doesn't fit on any single workbench. You have to tear the recipe apart and give different pages to different bakers, who must coordinate mid bake. That is Fully Sharded Data Parallel (FSDP2), each worker owns only a shard of the parameters, gradients, and optimizer state, and they all gather what they need just before they need it.

The dividing line between the two strategies is almost always memory: if your model fits on one GPU with room to spare for activations and optimizer state, start with DDP. If it doesn't, reach for FSDP2.

What's actually happening.

The process group model.

PyTorch distributed training is built around the concept of a process group: a set of processes that can communicate with one another through a collective communication library. Before any distributed work can happen, every process calls, which connects them, elects a coordinator, and establishes a shared communication context.

Each process is assigned two integers:
rank, its globally unique ID (0 to world size − 1).
world size, total number of processes across all nodes.

On a single machine you also see local rank, the rank within that machine, which maps directly to a physical GPU index.

The dominant backends in practice:
nccl, NVIDIA's Collective Communications Library. Fast, GPU native, the standard choice for any training that touches CUDA.
gloo, CPU friendly fallback, also useful for debugging on machines without GPUs.

You almost never set these environment variables manually. torchrun (the modern launcher that replaced torch.distributed.launch) sets RANK, LOCAL RANK, WORLD SIZE, MASTER ADDR, and MASTER PORT before your script starts. Your script only needs to read them.

DDP: replicate and all reduce.

DistributedDataParallel wraps an nn.Module. At construction time it:
Broadcasts the model's parameters from rank 0 to all other ranks so every worker starts from identical weights.
Registers backward hooks on every parameter.

During the backward pass those hooks fire as each gradient becomes ready. DDP collects gradients into fixed size buckets (default 25 MB) and launches an asynchronous on each bucket as it fills. computes the mean gradient across all ranks and writes the result back to every rank simultaneously. By the time the backward pass finishes, every worker has exactly the same averaged gradients, so one optimizer step on each worker keeps all replicas in lock step, no explicit sync needed after that.

The bucket strategy is what makes DDP fast: while the backward pass is still computing gradients for layer N, the gradients from layers N+1 and beyond are already being averaged over the network. Compute and communication overlap.

Every rank ends the step with identical averaged gradients, so identical optimizer steps keep the replicas in lock step with no extra sync.

After wrapping with DDP, you access your underlying module as ddp model.module (for saving checkpoints, for example).

DistributedSampler: non overlapping data splits.

With N workers you want each worker to see a different N th of the dataset per epoch, and you want no sample to be counted twice or skipped. DistributedSampler does this automatically: given and, it computes an index subset for each process. Two rules to remember:
Pass to the DataLoader when using DistributedSampler; put your shuffle logic in the sampler itself.
Call at the start of each epoch. Without this, every epoch gets the same shuffled order (the sampler seeds from epoch, which defaults to 0).

FSDP2: shard everything.

FSDP2 (available as torch.distributed.fsdp.fully shard since PyTorch 2.x, stable in 2.4+) uses DTensor, a distributed tensor abstraction, to shard each parameter on dimension 0 across data parallel workers. Where FSDP1 flattened and concatenated groups of parameters into a single flat buffer, FSDP2 shards on a per parameter basis, which makes frozen parameter scenarios and sharded state dicts much cleaner.

What gets sharded:
Parameters, each rank holds 1/world size of each weight tensor.
Gradients, only the local shard is kept after the backward pass.
Optimizer states, momentum buffers, second moment estimates, etc., are also sharded.

Before a forward pass, FSDP2 inserts pre forward hooks that all gather the full parameter tensors from all shards and temporarily assemble the full weight on each rank. The forward runs normally. Immediately after, the unsharded copy is freed, you're back to holding only your shard. The same gather and free cycle happens at the start of the backward pass. After the backward pass, gradients are reduced and re sharded. Then the optimizer step runs on the local shard only.

The memory cost of FSDP2 at peak (during forward/backward) is approximately 1/world size of parameter memory for the held shards, plus the full parameter memory temporarily during the all gather window. In practice, with careful prefetching you can overlap the all gather for the next layer with the compute of the current one, keeping peak memory well below the full model cost.

The FSDP1 FullyShardedDataParallel class is deprecated as of PyTorch 2.11. New code should use fully shard from torch.distributed.fsdp.

When DDP, when FSDP2.

The workflow (copy this).

Goal: a single script that runs correctly on 1 GPU and on N GPUs without modification, launched with torchrun.
Scaffold the distributed boilerplate.

Key points:
for GPU training; falls back to if you test on CPU.
is mandatory, each process must own exactly one GPU.
is main returns True only on rank 0. Use it to gate logging, checkpointing, and any one time I/O.
Build the model and wrap with DDP.

DDP broadcasts rank 0 weights to all other ranks at construction time, you do not need to do this manually.
Build the DataLoader with DistributedSampler.
Write the training loop.

is where the magic is silent: DDP's hooks fire, fill buckets, launch all reduce operations, and by the time is called every rank has averaged gradients. You write nothing extra.
Save checkpoints from rank 0 only.

Always use, not. The latter works but includes DDP's internal prefix which makes loading awkward.

after the save ensures all ranks wait before any of them proceed to load (if a resume is happening in the same run).
Wire it all together and launch.

Launch command, single node, 4 GPUs:

Multi node (2 nodes, 4 GPUs each):

is a shorthand for single node runs that sets master addr and master port automatically.

Produce the artifact.

Here is the complete skeleton for a DDP training script. Fill in MyModel, MyDataset, and hyperparameters.

Launch:

Extending to FSDP2.

When the model no longer fits a single GPU, replace the DDP wrap with fully shard:

The forward, backward, and optimizer step calls look identical to single GPU code. FSDP2's hooks handle all gather and reduce scatter automatically.

For saving FSDP2 checkpoints, use the distributed state dict API to collect a consistent view:

Because the checkpoint API for fully shard is still maturing rapidly, always consult the current PyTorch docs (docs.pytorch.org) for the exact state dict collection pattern.

Pitfalls.
Forgetting.

What happens: The sampler seeds its shuffle from the epoch number. If you never update it, every epoch sees the same permutation, effectively no shuffling over training time. Models trained this way can overfit to early epoch ordering patterns.

Fix: Always call as the very first line of your epoch loop, before iterating the loader.
Logging or printing from every rank.

What happens: Every rank prints, and you see the same line four or eight times, interleaved and garbled.

Fix: Gate all logging, tqdm bars, and print calls with. For loss reporting, first all reduce the loss tensor across ranks (using ) so rank 0's logged value represents the true average, not just its local batch.
Saving checkpoints from all ranks.

What happens: All ranks race to write checkpoint.pt simultaneously. The file is corrupted or multiple files clobber each other.

Fix: Guard the torch.save call with, then call so other ranks don't proceed until the file is safely written.
Using instead of.

What happens: The saved keys are prefixed with module. (e.g., module.net.0.weight). When you load into a plain nn.Module later, the keys don't match and load state dict raises errors or silently misses keys.

Fix: Always save. When loading for inference, construct the unwrapped model and load directly.
in DataLoader alongside DistributedSampler.

What happens: DataLoader's own shuffle overrides the sampler's ordering, or raises an error depending on PyTorch version.

Fix: Set in DataLoader whenever you pass a sampler. All shuffling responsibility belongs to the sampler.
Calling dist.init process group before torch.cuda.set device.

What happens: NCCL may choose an unexpected GPU or fail initialization on multi GPU nodes.

Fix: Call immediately after init process group. Some engineers do it first; either order is safe as long as both happen before any CUDA allocations.
Batch size semantics under DDP.

What happens: You double the number of GPUs and get doubled throughput, but the effective batch size also doubled because each GPU is processing its full per rank batch. If you had batch size=64 on 1 GPU you now have an effective batch of 256 on 4 GPUs. The loss landscape changes because gradient averaging over a bigger batch has different statistical properties.

Fix: Decide your effective batch size first, then set per rank. If you scale up GPUs, scale up learning rate proportionally (the linear scaling rule is a common heuristic, though its validity depends on your specific model and optimizer; check recent literature).
kills performance.

What happens: DDP's default assumes all parameters produce gradients during every backward pass (any that don't causes a hang). If your model has branches that don't always fire, you must pass, but this adds a traversal of the computation graph after each backward, which is expensive.

Fix: Restructure the model to avoid conditional paths when possible. If unavoidable, set and accept the cost. You can also pass if your model graph is literally identical every iteration, this disables the dynamic detection entirely for a performance boost.
Forgetting at synchronization points.

What happens: If rank 0 writes a file and rank 1 tries to read it before the write finishes, you get a race. If rank 0 does an expensive download and others proceed to training, data may be missing.

Fix: Explicitly insert before any action that requires all ranks to be in sync: after checkpoint writes, after one time data downloads, before evaluation.
FSDP2 and stateful optimizers initialized before fully shard.

What happens: If you construct your optimizer before calling fully shard, the optimizer holds references to the original unsharded parameters. After sharding, the optimizer's parameter references are stale.

Fix: Always call before constructing the optimizer. The optimizer then receives DTensor parameters and correctly operates on shards.

Terms used.

Process group, the collective of processes registered with torch.distributed. All collective operations (all reduce, broadcast, barrier, all gather) happen within a process group. Multiple independent groups can coexist.

rank, the globally unique integer ID of a process within a process group (0 indexed).

world size, total number of processes in the default process group.

local rank, the rank of a process within its machine. On a 4 GPU node, local ranks are 0, 3. Typically maps 1:1 to a GPU index.

torchrun, the modern launcher for distributed PyTorch scripts (replaces torch.distributed.launch). Sets environment variables (RANK, LOCAL RANK, WORLD SIZE, MASTER ADDR, MASTER PORT) and manages process lifecycle. Use for single node runs.

nccl, NVIDIA Collective Communications Library. The standard backend for GPU to GPU communication in PyTorch distributed. Optimized for NVLink and PCIe.

gloo, CPU based collective communication backend. Useful for debugging or non CUDA environments.

all reduce, a collective operation where every process contributes a tensor, an operation (usually sum or average) is applied element wise across all contributions, and the result is distributed back to every process. DDP uses all reduce to average gradients.

DistributedSampler, a PyTorch sampler that partitions a dataset's indices across num replicas processes so each process sees a non overlapping subset. Requires for correct shuffling.

gradient bucket, DDP groups parameters into fixed size buckets (configurable via bucket cap mb, default 25 MB). An all reduce is launched per bucket as soon as all its gradients are ready, overlapping communication with the remainder of the backward pass.

DistributedDataParallel (DDP). Wraps an nn.Module, replicates it across all ranks, and averages gradients via all reduce after each backward pass. Each rank holds the full model.

FSDP2, Fully Sharded Data Parallel v2, accessed via torch.distributed.fsdp.fully shard. Shards parameters, gradients, and optimizer states across data parallel workers using DTensor. Parameters are all gathered just before use and immediately freed after.

DTensor, torch.distributed.tensor.DTensor. A distributed tensor abstraction that tracks how a tensor is sharded across a device mesh. FSDP2 uses it to represent sharded model parameters natively.

all gather, a collective operation where each process contributes a shard and all processes receive the full concatenated result. FSDP2 uses all gather to reconstruct full parameter tensors before forward and backward passes.

reduce scatter, the inverse of all gather: each process contributes a full tensor, reduction (usually sum) is applied, and each process receives only its corresponding shard of the result. FSDP2 uses reduce scatter during the backward pass to reduce and re shard gradients.

device mesh, a logical N dimensional arrangement of devices used by DTensor and FSDP2 to describe how tensors are distributed. For simple data parallelism, the mesh is 1D with one dimension for the data parallel workers.

ddp model.module, the attribute on a DDP wrapped model that gives access to the underlying unwrapped nn.Module. Required for checkpoint saving and any code that must interact with the raw model.

static graph, a DDP constructor flag  that tells DDP the computation graph will be identical on every iteration, enabling optimizations that skip dynamic graph analysis.

find unused parameters, a DDP constructor flag  that instructs DDP to traverse the computation graph after each backward pass to detect parameters with no gradient. Necessary for models with conditional branches; expensive at scale.

Going deeper.
PyTorch official DDP tutorial, the canonical walkthrough, kept up to date with each release.
FSDP2 getting started tutorial, covers fully shard, device mesh construction, and checkpoint APIs.
DDP notes: deep dives into the bucket algorithm, the constructor options, and performance tuning.
DTensor docs: understand the sharding primitives underlying FSDP2.
Torch Titan / torchtitan: Meta's research training framework is a reference implementation of FSDP2 at scale. Worth reading for production patterns.
torch.compile + DDP/FSDP2: compilation (L10) interacts with distributed wrappers, torch.compile can be applied after DDP/FSDP2 wrapping for further speed gains.

The next rung, L10 (Compilation, Inference, and Deployment), closes the loop from research to production: torch.compile to speed up the training and inference graphs, torch.export to produce portable representations, and the deployment targets (TorchServe, AOTInductor, ExecuTorch) for serving. The distributed skills from this lesson compose directly: you compile a DDP or FSDP2 wrapped model the same way you compile a single GPU model.


Part 14. Compilation Inference And Deployment.

Compilation, Inference, and Deployment.
Close the loop: Take a trained model from a Python script to a deployable artifact, fast, portable, and right sized for its target.

Tier: Master Lesson handle: Accelerate a trained model with torch.compile, capture a portable graph with torch.export, and choose the right serving target (AOTInductor, TorchServe, or ExecuTorch) for a stated latency/footprint budget.

Intuition.

Imagine you've spent weeks training a model. It achieves great accuracy. Now someone asks: "Can we ship it?" That question opens a completely different problem space, one that training loops don't prepare you for.

Think of a trained model as a recipe written in Python. Python is flexible and easy to iterate on, but it's not how you run a restaurant kitchen at scale. To serve hundreds of diners efficiently, you translate the recipe into a kitchen's standard operating procedure: pre cut the vegetables, pre heat the stations, automate the plating. The kitchen runs faster because the decisions are made in advance.

That's exactly what PyTorch's compilation and export stack does. The compilation step (torch.compile) is like optimizing the recipe while you're still in the same kitchen, you keep the Python interface but the underlying computation is rewritten for speed. The export step (torch.export) goes further: it photographs the recipe as a data structure that any runtime can execute, not just Python.

Once you have that photograph, you choose where to serve it:
A high throughput server that can saturate a data center GPU (TorchServe or AOTInductor)
A phone or microcontroller with tight memory and no Python runtime (ExecuTorch)

Each choice is a trade off among four quantities: latency (how long a single request takes), throughput (requests per second), footprint (binary size + memory), and portability (which hardware and OS the artifact runs on). There is no universally correct answer, you reason about the constraint that bites hardest in your deployment environment.

What's Actually Happening.

The compilation stack: three layers stacked on top of each other.

torch.compile is not one thing, it is three cooperating components that run in sequence every time you call a compiled function for the first time with a new input shape.

TorchDynamo sits at the Python bytecode level. It intercepts execution of your Python function, traces the operations it sees into an FX graph, and installs guards, assertions about the input properties (shapes, dtypes, device, concrete values) that were true when the graph was captured. On subsequent calls, Dynamo checks the guards. If they still hold, it skips Python entirely and dispatches the cached compiled kernel. If they fail (because you passed a different batch size, for example), Dynamo retraces and recompiles, a recompile.

AOTAutograd sits below Dynamo. It takes the forward FX graph and, using a technique called joint graph tracing, expands it to include the backward pass ahead of time. This lets the next layer optimize both directions together, enabling fusions that wouldn't be visible if forward and backward were compiled separately. For inference only use, AOTAutograd still runs but the backward graph is discarded.

TorchInductor is the code generation backend. It lowers the ATen level FX graph into either Triton kernels (for CUDA/ROCm) or C++ with OpenMP (for CPU). Inductor performs operator fusion, selects memory layouts, and (in mode) benchmarks multiple kernel implementations to pick the fastest one for your specific hardware. The result is a compiled artifact cached on disk so subsequent Python restarts skip recompilation.

Graph breaks: where the optimization stops.

A graph break happens when Dynamo encounters Python it cannot trace into the graph, data dependent control flow like, calls into unsupported C extensions, or Python side effects like print. When a break occurs, Dynamo compiles what it captured up to that point, drops back into Python for the untraceable piece, then resumes tracing afterward. The compiled graph is split in two.

Graph breaks are not fatal, but they limit how much Inductor can optimize. Every break is a boundary that prevents cross boundary kernel fusion. A model with many breaks may see little or no speedup because the GPU is repeatedly starved by Python round trips between segments.

Every graph break is a fusion boundary, the more of them, the closer torch.compile's output looks like eager mode.

You diagnose breaks with:

And you can demand a single unbroken graph, failing loudly if any break exists, with:

torch.export: a photograph of the graph.

torch.compile keeps Python in the loop. The compiled artifact is still invoked through Python; Dynamo guards run in Python; recompiles happen in Python. This is fast enough for many server workloads, but it has caveats: Python must be present, and the model is not truly portable.

torch.export takes a different stance. It traces the model exhaustively, no guards, no fallback to Python, and produces an ExportedProgram: a self contained data structure holding the ATen level graph, the model's state dict, and metadata about which inputs are dynamic. This is the artifact you hand to downstream runtimes.

If the model contains untraceable Python, anything that would be a graph break in Dynamo, torch.export raises an error rather than silently splitting the graph. This strict by default behavior is intentional: a portable artifact must be fully captured or it isn't portable.

The result can be saved and reloaded:

AOTInductor: ahead of time compilation for server C++ deployment.

Given an ExportedProgram, AOTInductor compiles it ahead of time into a shared library ( on Linux). No Python, no JIT warmup, no Dynamo guards at inference time. The exposes a C ABI that you call from a C++ serving process.

AOTInductor is the deployment path when you need maximum throughput on a server GPU without a Python process. The tradeoff is that the artifact is hardware specific: a library compiled for an A100 will not run correctly on an H100 without recompilation.

ExecuTorch: on device deployment.

ExecuTorch is PyTorch's answer to mobile, embedded, and edge deployment. It takes the same ExportedProgram as input and compiles it into a (PTE, "portable executable") artifact that runs on hardware backends including ARM CPU, Apple Neural Engine, Qualcomm Hexagon, and others.

The key properties that make ExecuTorch viable for edge:
No Python runtime: The executor is pure C++, making the binary small enough for microcontrollers.
No dynamic allocation at inference time: Memory is planned statically during export, which is critical for devices without virtual memory.
Delegation to hardware accelerators: Operations that a hardware backend (like the Apple Neural Engine) can handle are delegated, handed off to the vendor SDK at export time, while the rest runs on the default executor.

The ExecuTorch API is evolving, always consult the current ExecuTorch documentation for the exact delegation workflow for your target backend.

TorchServe: managed serving on the server.

TorchServe is PyTorch's production serving framework for the case where you want REST and gRPC endpoints, model versioning, batching, autoscaling, and observability without building that infrastructure yourself. It wraps your model in a handler, a Python class that implements preprocessing, inference, and postprocessing, and packages everything into a (Model Archive) file.

TorchServe exposes:
Inference API on port 8080 (REST) and 7070 (gRPC):
Management API on port 8081: register, unregister, scale workers, update configuration dynamically
Metrics API on port 8082: Prometheus compatible endpoint

TorchServe handles worker lifecycle (multiple processes per model, one model per process), request batching (adaptive batch size with configurable timeout), and can run on Kubernetes with the TorchServe Kubernetes operator.

Quantization: shrink the model before deployment.

Quantization represents weights and activations in lower precision numeric types, INT8, INT4, FP8, rather than FP32 or FP16. This reduces memory bandwidth pressure (the dominant cost for large models at inference time) and enables specialized low precision compute paths on hardware that supports them.

The modern quantization API in PyTorch lives in TorchAO (torch.ao), which provides a tensor subclass based approach that composes cleanly with torch.compile and torch.export.

Post training quantization (PTQ), the most common path, applies quantization after training without touching the training loop:

Quantization aware training (QAT) inserts fake quantization nodes during training so the model learns to be robust to the precision loss. It recovers significant accuracy relative to PTQ when aggressive quantization (INT4 or lower) is needed. Check current TorchAO documentation for the exact QAT workflow, as the API continues to evolve.

Supported types in TorchAO as of mid 2026 include INT4, INT8, FP8, MXFP4/6/8, with backend specific kernel availability. Check current docs for which types have efficient kernels on your target hardware.

Why TorchScript is legacy (and what replaced it).

TorchScript (torch.jit.script, torch.jit.trace) was PyTorch's original "export to a portable graph" mechanism, introduced before PyTorch 2.x. It had fundamental limitations: the scripting compiler was a restricted Python subset that was painful to write, the tracing path silently baked in concrete values, and the resulting IR was PyTorch internal, making it hard for downstream compilers to consume.

torch.export supersedes TorchScript for all new workflows. TorchScript is officially deprecated in PyTorch 2.9+. If you maintain code that uses torch.jit.script or torch.jit.trace, migrate to torch.export. The ONNX exporter has also switched to the torch.export pipeline by default.

The Workflow (copy this).

This is the end to end procedure for taking a trained model to a deployed artifact.

1. Start in eval mode with inference mode

Before anything else, put the model in eval mode and verify it runs correctly. Use in your serving path, it is faster than because it also disables version counting on tensors.

2. Benchmark the eager baseline

You cannot claim a speedup without a baseline. Measure wall clock time for a batch of forward passes, discarding the first few (GPU warmup):

3. Apply torch.compile and benchmark again

Mode guide, fast compilation, moderate optimization. Good for development., uses CUDA graphs to eliminate Python/CUDA synchronization overhead. Best for fixed batch sizes., exhaustive kernel search. Takes minutes to compile but gives maximum throughput. Use in long running serving processes.

4. Check for graph breaks

If you find breaks, decide whether to fix them (refactor the offending Python) or accept them (if the broken region is small and CPU bound).

5. Export a portable graph (if needed for deployment outside Python)

6. Choose your deployment target and compile/package

Option A, AOTInductor (C++ server, no Python):

Option B, TorchServe (managed REST/gRPC serving):

Option C, ExecuTorch (edge/mobile):

7. Quantize (if footprint or bandwidth is a constraint)

Apply before export:

Produce the Artifact.

Below is a complete, runnable skeleton you can fill in. It demonstrates the full path from a trained model to either a compiled Python model (for server use) or an exported file (for AOTInductor or ExecuTorch).

Pitfalls.
Measuring speedup before the model is warm.

The first call to a compiled model triggers compilation, which takes seconds or even minutes. If you include this call in your benchmark, you'll see a massive slowdown and conclude torch.compile isn't worth it. Always run at least one warmup pass, ideally more, before timing.

Fix: Structure your benchmark as shown: call the compiled model once outside the timing loop to trigger compilation, then benchmark only subsequent calls.
Using torch.no grad instead of torch.inference mode.

disables gradient computation but still maintains tensor version counters used by autograd's version tracking. is strictly stronger: it disables autograd entirely and skips version counting, making it measurably faster and a better signal that the code path is inference only.

Fix: Use in all serving code. Reserve only for cases where you need requires grad tensors to "pass through" (uncommon in serving).
Expecting torch.compile to eliminate all graph breaks automatically.

torch.compile does not fix graph breaks, it works around them by splitting the graph. If your model has a for loop over a list of tensors with data dependent length, or calls numpy mid forward, or uses Python builtins that Dynamo can't trace, each of those is a break. The more breaks, the less optimization benefit.

Fix: Use to locate breaks. Common fixes: replace comparisons with torch.where, avoid numpy mid forward (keep data on GPU), and use torch.cond for dynamic control flow instead of Python if on tensor values.
Exporting a model that has untraceable code, then being surprised by the error.

torch.export is strict. If your model's forward pass calls, reads a file, or branches on a Python variable that isn't a tensor, export will raise an error. This is by design, a portable artifact cannot capture side effects.

Fix: Audit your model's forward method. Move any stateful Python logic outside the model boundary (e.g., into the data pipeline). Use torch.export.Dim to declare dynamic dimensions rather than conditioning on directly.
Reusing an AOTInductor artifact on different hardware.

An AOTInductor is compiled for a specific GPU architecture. Copying it from an A100 machine to an H100 machine and running it is undefined behavior, at best it silently gives wrong results, at worst it crashes.

Fix: Recompile AOTInductor artifacts on the target hardware (or a hardware identical machine in your CI pipeline). Treat files as hardware specific build artifacts, not portable weights.
Forgetting to call model.eval before compilation or export.

If you compile or export in training mode, the model's behavior includes dropout and batch norm in training mode, the artifact captures that behavior. Deploying it will give noisier, less accurate results.

Fix: Always call before benchmarking, compiling, or exporting. Make this the first line of any deployment script.
Applying quantization and not re validating accuracy.

Quantization is lossy. INT8 weight only quantization often has negligible accuracy impact; INT4 can degrade meaningfully for some models. Applying quantization and shipping without checking accuracy metrics is a silent correctness bug.

Fix: After quantizing, run the model on a held out validation set and compare against the full precision baseline. Set an acceptable degradation threshold (e.g., ≤ 0.5% top 1 accuracy) and fail the deployment pipeline if the threshold is crossed.
Mixing TorchScript and torch.export idioms.

TorchScript and torch.export produce incompatible artifacts. A file saved with torch.jit.save cannot be loaded with torch.export.load, and vice versa. New code that loads a torch.jit model and then tries to re export it via torch.export will not work without a full rewrite of the export step.

Fix: Do not mix the two systems. If you're on PyTorch 2.x, use torch.export exclusively. If you have legacy TorchScript artifacts that you cannot retrain, keep them on the old serving path until you can retrain and re export.

Terms Used.

TorchDynamo
The bytecode level Python interpreter that intercepts function execution, traces operations into an FX graph, and installs guards. The entry point when you call torch.compile.

FX Graph
A data structure representing a PyTorch computation as a directed acyclic graph of nodes, each corresponding to an operation (function call, attribute access, output). TorchDynamo captures graphs in this format; TorchInductor consumes them.

AOTAutograd
The component that sits between Dynamo and Inductor. It jointly traces the forward and backward passes ahead of time, enabling cross pass optimizations and producing a flattened ATen level graph.

TorchInductor
The code generation backend that lowers an ATen FX graph to Triton (GPU) or C++ (CPU) kernels, with operator fusion and autotuning.

Guard
A runtime assertion installed by TorchDynamo that verifies the properties (shapes, dtypes, etc.) that were true when a graph was compiled. If a guard fails, Dynamo recompiles.

Recompile
What happens when a guard fails: TorchDynamo traces and compiles a new version of the graph for the new input properties. Frequent recompiles indicate input shapes that vary too much; use dynamic shapes or export to avoid them.

Graph Break
A point in the model where TorchDynamo cannot trace further and must drop back to Python. Breaks limit the scope of optimization by splitting the graph.

torch.export / ExportedProgram
The modern (PyTorch 2.x) API for capturing a fully traced, portable, ATen level graph with no Python fallback. The result is an ExportedProgram object that downstream tools (AOTInductor, ExecuTorch) consume.

Dynamic Shapes (Dim)
A mechanism in torch.export for declaring that certain input dimensions are variable within a stated range. Without dynamic shapes, the exported graph is specialized to exact shapes.

AOTInductor
Ahead of time Inductor: compiles an ExportedProgram into a hardware specific shared library, eliminating Python and JIT overhead at inference time. Best for high throughput C++ serving.

ExecuTorch
PyTorch's edge deployment stack. Takes an ExportedProgram, delegates operations to hardware specific backends (ARM, ANE, Hexagon), and produces a binary that runs without Python, with static memory allocation.

TorchServe
PyTorch's managed model serving framework. Wraps models in handlers, exposes REST/gRPC inference and management APIs, handles batching, model versioning, and worker lifecycle.

file (Model Archive)
TorchServe's packaging format: a zip containing the serialized model, handler code, dependencies, and metadata.

TorchAO
The torch.ao library providing tensor subclass based quantization and sparsity primitives. The modern replacement for the older torch.quantization eager mode API.

Post Training Quantization (PTQ)
Quantizing a trained model's weights (and optionally activations) without retraining. Fast to apply; may reduce accuracy under aggressive quantization.

Quantization Aware Training (QAT)
Inserting fake quantization nodes during training so the optimizer learns to compensate for precision loss. Recovers accuracy lost by PTQ, at the cost of a training run.

TorchScript (legacy)
PyTorch's original graph capture and serialization mechanism (torch.jit.script, torch.jit.trace). Deprecated in PyTorch 2.9+. Superseded by torch.export.

mode
A torch.compile mode that uses CUDA graphs to batch CUDA kernel launches, eliminating Python level launch overhead for fixed input shapes.

mode
A torch.compile mode that exhaustively benchmarks multiple kernel implementations for each operation, selecting the fastest. Slower to compile; faster at runtime.

A torch.compile flag that demands a single unbroken graph. Raises an error on any graph break rather than silently splitting.

A context manager that disables autograd entirely (stronger than ). Use in all production inference paths.

Latency vs. Throughput
Latency: time for one request end to end. Throughput: requests served per second. These are often in tension: batching increases throughput but increases latency for early items in the batch.

Going Deeper.

Read the PyTorch compiler documentation. The official "torch.compiler" user guide (docs.pytorch.org) is the authoritative source and is updated with each release. Particularly useful: the graph breaks index, the FAQ, and the troubleshooting guide.

Explore TorchAO. The repository contains tutorials for INT4, FP8, and MXFP quantization, as well as integration guides with torch.compile and torch.export. Quantization is the single highest leverage knob for reducing inference cost on large models.

Study ExecuTorch delegation. The ExecuTorch documentation walks through backend specific delegation (XNNPACK, CoreML, Qualcomm AI Stack, Vulkan). The delegation step, deciding which subgraphs run on the accelerator vs. the fallback executor, has a large effect on on device performance.

Learn the serving operator patterns. TorchServe's example model zoo covers common patterns: streaming inference, async handlers, ensembles. These are the patterns that production serving engineers reach for before building custom infrastructure.

Profile before you optimize. Everything in this lesson, compilation, quantization, AOTInductor, produces speedups that are highly hardware and model specific. The profiling discipline from Lesson 8 applies here too: measure, locate the bottleneck, apply the right tool, measure again. Compilation accelerates compute bound models; quantization addresses memory bandwidth bound models; batching addresses throughput bound services. Knowing which you're facing is the difference between a 4 no improvement and a 1.05 no improvement.
This is the final rung of the ladder. The full PyTorch mental model, tensors (L1), autograd (L2), modules (L3), data pipelines (L4), training loops (L5), GPU memory (L6), checkpointing (L7), debugging (L8), distributed training (L9), and now compilation and deployment (L10), is complete. The next horizon is framework adjacent: ONNX for cross framework portability, Triton for custom GPU kernel authorship, and the model architecture literature that gives you something worth deploying in the first place.


Part 15. Debug.

PyTorch: Debugging at Staff Level.
Training bugs rarely announce themselves as crashes, they show up as a loss that plateaus, a NaN at step 900, or a GPU that's mysteriously idle. This is the ordered playbook for cornering them fast, and for knowing when to stop root causing and stabilize.

Debugging a PyTorch training run is unlike debugging ordinary software in one decisive way: most bugs do not throw. The program runs to completion and produces a number. The number is just wrong, the loss won't fall, the accuracy is at chance, the memory creeps until it OOMs on a random step. There is no stack trace pointing at the defect, because from Python's perspective nothing went wrong. That is the whole difficulty, and this document is organized around it.

If tools.md is the instrument panel, this is how a staff engineer flies by those instruments when the model is on fire.

How this layer fails.

The failure modes here are specific to the shape of the problem, a numerical optimization running asynchronously on a device, fed by a multi process pipeline. Learn the taxonomy and half of debugging becomes pattern matching:
Silent correctness bugs. The run completes, the loss looks plausible, and the model is quietly useless. The archetype is a logits/probabilities mismatch, applying softmax or sigmoid before a loss that already expects raw logits (CrossEntropyLoss, BCEWithLogitsLoss), from L05. Gradients are wrong but finite; nothing crashes.
Numerical instability. NaN or Inf loss from exploding gradients, a log of something that underflowed to zero, a whose gradient is infinite even though the value is fine, or float16 range overflow in mixed precision (L06).
The train/eval mode trap. Forgetting at validation leaves Dropout dropping and BatchNorm using batch statistics, so val metrics are noisy and pessimistic; forgetting afterward silently freezes those behaviors. A pure state bug with no exception (L03).
Autograd graph mistakes. Forgetting zero grad so gradients accumulate across steps; retaining the graph by stashing a loss tensor without /, which leaks memory step over step; updating weights inside an autograd tracked region (L02).
Device and dtype mismatches. A tensor on CPU meeting one on CUDA; a long label where a float was expected; a model moved to device after the optimizer captured its CPU parameters. Some throw, some silently break the math.
Input pipeline defects. A Dataset that returns the wrong label, a transform that normalizes twice, a collate fn that mis stacks variable length inputs, a shuffle that leaks val into train (L04). The model faithfully learns your bug.
Performance "failures." The run is correct but far slower than the hardware allows, a data starved GPU, an accidental host device sync every step, a torch.compile graph break defeating the compiler (L10).
Distributed only failures. Deadlocks when ranks disagree on collective calls, silent divergence from a mis split DistributedSampler, or throughput capped by one straggler rank (L09).

The triage sequence.

The first fifteen minutes decide whether you spend an hour or a day. The order below is not arbitrary, each step is chosen to cheaply eliminate the largest class of causes before you commit to expensive investigation.
Read the symptom's category first. Crash vs NaN vs won't learn vs slow are four different playbooks. Do not start typing until you know which one you are in, the single most common waste is debugging a performance problem as if it were a correctness one, or vice versa.
Reproduce small and deterministic. Before anything else, shrink the problem: fix the seed, cut to a tiny subset, drop the batch size, lower the LR so a NaN lands in a few steps instead of hundreds. A bug you can reproduce in ten seconds is a bug you can bisect; a bug that takes an hour to recur is a bug you will fumble. This step is the debugging on many runs.
Look at the vitals you already logged. If gradient norm, loss, and LR are in TensorBoard, read them before touching code. A grad norm spike right before the NaN, a loss step that lines up exactly with a scheduler event, a memory line that ramps linearly, the answer is often already recorded, and re deriving it by hand is wasted motion.
Classify the resource state. Ten seconds of: is the GPU compute bound, starving, or at the memory ceiling? This routes every "slow" or "OOM" investigation to the right half of the tool shelf and stops you from optimizing kernels when the real problem was.
Overfit a single batch. The most powerful correctness probe in deep learning: can the model drive the loss to near zero on one batch it sees repeatedly? If yes, the architecture, loss, and optimizer are wired correctly and the bug is in the data pipeline or generalization. If no, the bug is in the model, loss, or training loop, and you have just cut the search space in half without instrumentation.

The logic of the order: steps 2 and 5 are cheap tests that partition the space of causes. Reproducing small makes every later step faster; overfitting one batch splits "model bug" from "data bug" in under a minute. You earn the right to expensive tools (profiler, anomaly mode) only after these cheap partitions have aimed them.

Localizing the fault.

Deep learning gives you unusually powerful bisection moves, because the pipeline is a chain of independently testable stages:
Bisect the pipeline, not the code. The chain is data becomes forward becomes loss becomes backward becomes step. Test each seam: print a batch's shapes, dtypes, devices, and label range (catches half of all data bugs); check the loss is finite and its magnitude sane for a random init model (CrossEntropy on N classes should start near, a wildly different value means a loss/logits mismatch); check gradient norms are finite and nonzero. Whichever seam first looks wrong is where the bug lives.
Overfit one batch as a binary partition. As in triage: success isolates the bug to data/generalization, failure isolates it to model/loss/loop. This is the single highest value cut in the whole domain, run it early, every time.
Ablate to bisect numerics. For a NaN, disable mixed precision first: if the NaN vanishes in full float32, it is a range problem (float16 overflow) and belongs to GradScaler/bf16 territory, not a logic bug. If it persists in float32, it is a genuine math error (a, a bad init) and detect anomaly will name the op.
Bisect in time via checkpoints. For a bug that appears at step N, resume from the step N 1000 checkpoint and watch the approach in slow motion with extra logging enabled. This converts "it broke overnight" into a reproducible window.
Bisect the distributed axis. For a multi GPU bug, first run the exact same code single process. If it works on one rank and fails on many, the bug is in the distributed layer, sampler split, collective ordering, or checkpoint racing, not the model. Never debug DDP and the model at the same time.
Swap real data for synthetic. Feed random tensors of the right shape and a fixed label. If training becomes healthy, the defect is in the dataset/transform/collate stage; if it stays broken, the data is exonerated.

The hard bugs.

Every domain has its nightmare bugs, the ones that cost days. Here are the classics of PyTorch training and how a staff engineer corners each.

The step over step memory leak that OOMs late. Memory climbs slowly and the process dies at step 900, not step 1, so it does not look like a sizing problem. The cause is almost always retained graph history: a loss or metric tensor appended to a list without or, so every step's computation graph stays alive and accumulates. Corner it by plotting memory allocated over steps, a linear ramp is the fingerprint, then grep for any tensor you keep across iterations and confirm it is detached. A flat memory line after the fix confirms the diagnosis.

The NaN whose value looked fine. The forward pass produces finite numbers, but a gradient is NaN, because an op's derivative is undefined where its value is not (sqrt at zero, pow with a negative base, log/div near zero). Corner it by reproducing deterministically at low LR, then wrapping the failing step in detect anomaly, which prints the forward stack of the op whose gradient exploded. The fix is upstream, clamp, add an epsilon, or use the numerically stable fused variant (log softmax instead of, BCEWithLogitsLoss instead of sigmoid + BCELoss).

The num workers heisenbug. A bug that appears only with and vanishes at. Because workers are separate processes, the culprit is shared mutable state, non fork safe libraries, per worker RNG that isn't offset by worker id (so every worker draws identical "random" augmentations), or an unpicklable object in the dataset. Corner it by setting to confirm the pipeline is the axis, then reason about what crosses the process boundary, RNG seeding per worker and global mutable state are the first two suspects.

The train/eval statistics mismatch. Validation accuracy is worse than training in a way that makes no sense, or eval results swing run to run. The cause is a missing (BatchNorm using batch stats and Dropout still active during validation) or its mirror, a missing afterward. Corner it by asserting the mode explicitly at the top of each phase and confirming BatchNorm/Dropout modules report the expected mode. This bug is pure state, throws nothing, and hides behind "the model just isn't that good."

The distributed deadlock. The job hangs with no error, GPUs at 0% or 100% but making no progress. Almost always the ranks disagree on collective operations, one rank hit a conditional branch that called an all reduce (or a checkpoint, or a logging barrier) that the others skipped, so everyone waits forever for a rendezvous that never completes. Corner it by auditing every rank conditional block  for hidden collectives, and confirming all ranks execute the same sequence of synchronizations. The fix is making the collective calls unconditional even when only rank 0 uses the result.

False trails.

Some symptoms in this domain reliably point people at the wrong cause. Knowing them saves the hours everyone else loses:
"The loss is NaN, so the learning rate is too high." Sometimes. But an equally common cause is a numerical op (log/sqrt/div near zero) or a data problem (a corrupt label, an un normalized input). Lowering the LR when the real cause is a just delays the NaN and wastes a training run. Confirm with detect anomaly before you touch the LR.
"Training is slow, so the model is too big / the GPU is too weak." The far more common cause is a starved GPU waiting on the dataloader, a compute problem misdiagnosed as a capacity problem. Ten seconds of showing sawtooth utilization redirects you from "buy a bigger GPU" to "raise num workers."
"Accuracy is at chance, so the architecture is wrong." Usually the architecture is fine and the labels are wrong, a shifted index, a mis mapped class, a transform applied to the image but not the mask. Overfit one batch: if it can't memorize even a single batch, suspect the data wiring before redesigning the network.
"The compiled model isn't faster, so torch.compile doesn't help here." Almost always it is graph breaks silently fragmenting the compiled region back into eager Python. The speedup is there once the breaks are removed; the compiler is not the problem, the un traceable Python in the forward pass is.
"Val loss is higher than train loss, so we're overfitting." Check first. Active Dropout and batch stat BatchNorm during validation inflate val loss for reasons that have nothing to do with generalization. Rule out the mode bug before you reach for regularization.
"CUDA OOM means a leak." Often it just means the batch (times activations for backward) genuinely does not fit, a sizing fact, not a leak. Distinguish them by whether peak memory is stable across steps (sizing) or rising (leak). Treating a sizing problem as a leak sends you hunting a bug that isn't there.

When to stop debugging.

Root causing is a luxury of a stable situation. A staff engineer knows when to stop diagnosing and start stabilizing, and, crucially, how to preserve evidence while doing it.

Mitigate first when the cost of continuing exceeds the cost of the bug. If a distributed run has burned hours of expensive compute and is diverging, you stop it, you do not let it run "to see what happens." If a nightly training job that feeds a production model is producing NaNs, you roll back to the last good checkpoint and serve that, then investigate on a separate reproduction, because a stale but correct model beats a fresh but broken one. If a torch.compile upgrade destabilized inference in production, you disable compilation (fall back to eager) to restore service first and reproduce the graph break offline second.

The rollback here is unusually clean, which is why it should be your reflex. Because model state lives in a state dict and full checkpoints capture optimizer, scheduler, and scaler (L07), reverting to a known good training state is a load, not a rebuild. That cheapness is exactly why "stabilize first, root cause second" is almost always the right order in this domain, the mitigation costs you minutes and buys you a calm environment to debug in.

Preserve evidence while you stabilize. The move is to snapshot before you revert. Save the broken checkpoint (the exact weights and optimizer state that produced the NaN), the seed, the config, the input batch if you can capture it, and the last window of logged vitals. A deterministic repro built from that snapshot lets you root cause offline, on a small scale, without holding the production or the expensive cluster hostage. The failure you cannot reproduce is the failure you cannot fix, so the price of a safe rollback is one snapshot, and you always pay it.

The judgment call in one line: stop root causing the moment continuing costs more than the bug, snapshot enough to reproduce, roll back to known good, and finish the diagnosis where it can't hurt anyone.

See also.
Tools: the instrument panel, the instruments this playbook flies by
Concepts ladder, the theory behind every failure mode above
L08: debugging and profiling training, the hands on rung
Debugging (general discipline), systematic debugging beyond PyTorch
Profiling and benchmarking, for the performance failure branch
Python, for bugs that turn out to live in the glue code


Part 16. Tools.

PyTorch: Tools.
The staff engineer's instrument panel for training deep learning models, the handful of instruments that turn "the loss looks weird" into "here is the op, on this device, at this step, that broke."

Most PyTorch debugging failures are not failures of skill. They are failures of instrumentation: you reach the incident with no gradient norms logged, no memory high water mark recorded, no profiler trace of a healthy step to compare against. This document is the panel of instruments a staff engineer keeps warm, what each one answers, how it is actually used in anger (not the tutorial usage), the one move that earns its keep, and the blind spot that will burn you if you trust it too far.

If the concepts on the ladder are the theory, these are the meters bolted to the machine.

The toolbox at a glance.

Core tools, deeply.

torch.autograd.detect anomaly.

What it is. A context manager (and a global toggle) that re runs the forward pass with bookkeeping enabled so that when a NaN or Inf appears in a gradient during, PyTorch raises at the originating operation and prints the forward pass stack trace that created that tensor. It turns "loss is NaN somewhere in a 40 layer network" into "the log at model.py line 212 produced it."

How a staff engineer actually uses it. Not wrapped permanently around training, it roughly doubles work and serializes the graph, so it is a diagnostic scalpel, not a seatbelt. You reproduce the NaN as early as possible (lower the LR so it takes a few steps instead of hundreds, shrink the batch, fix the seed), then wrap only the offending step in the anomaly context and let it name the op. The staff move is pairing it with a deterministic repro: seed everything (see L07) so the NaN lands on the same step every run, then bisect around it.

One power move. When the NaN appears in the backward but the forward looks clean, anomaly mode's forward stack print is the tell: it points you at the op whose gradient is undefined (a, a log of something that rounds to zero, a pow with a negative base) even though the forward value looked finite. That gradient vs value distinction is exactly the thing that eats hours without this tool.

Blind spot. It tells you where the NaN was born, not why the input was bad. A gets flagged at the log, but the actual bug, a softmax that underflowed three layers up, a label of the wrong dtype, an un clamped probability, is upstream. Anomaly mode gives you the crime scene, not the motive. It also cannot see numerical trouble that stays finite but wrong (a silently saturating sigmoid), because those never produce a NaN.

torch.profiler.

What it is. The sampling+tracing profiler that records CPU and CUDA operator time, kernel launches, memory events, and shapes, and emits a trace you can open in TensorBoard or a Chrome style trace viewer. Configured with a schedule of wait / warmup / active phases so it skips the noisy first steps and captures a steady state slice.

How a staff engineer actually uses it. The tutorial usage profiles one step and reads the top 10 table. The real usage is comparative and steady state. You always give it a schedule, the first few steps of training include cuDNN autotuning, allocator warmup, and lazy initialization that will lie to you if you profile them. You capture a warmup then active window, then you read the timeline, not just the table: the question is almost never "which kernel is slowest" but "is there a gap on the GPU row where it sits idle waiting for the CPU or the dataloader to hand it the next batch." That gap is the story. A staff engineer keeps a trace of a healthy run so that when throughput regresses, the diff between the two traces localizes the regression in minutes.

One power move. Enable shape recording and stack traces in the profiler, then sort by CUDA time grouped by input shape. This surfaces the case where one oddly shaped batch (a ragged final batch, an unexpected sequence length) triggers a slow kernel path or a recompile, invisible in aggregate numbers, obvious once you group by shape.

Blind spot. The profiler shows you time, not correctness or cause. It will happily show a perfectly efficient training step that is optimizing the wrong loss. And because CUDA is asynchronous, wall clock attribution can mislead unless you account for the async queue, a kernel that "takes" a long time may just be where the CPU finally blocked waiting for the whole queue to drain. Read GPU side timing for compute questions; do not trust CPU side op durations as compute cost.

GPU memory instrumentation (max memory allocated, memory summary, reset peak memory stats).

What it is. PyTorch's caching allocator counters. max memory allocated reports the high water mark of memory actually handed to tensors; memory summary prints a human readable breakdown of allocated vs reserved vs fragmentation; zeroes the watermark so you can measure a specific region.

How a staff engineer actually uses it. OOM is not a bug, it is information (as L06 puts it), and this is how you read the information. The move is bracketing: reset the peak, run one representative step (including backward, because activations for backward are the bulk of the cost), read the peak. Now you have a number you can do arithmetic on: params + grads + optimizer states + activations. When you change batch size, precision, or add gradient checkpointing, you re measure and watch the number move, rather than guessing. Reserved minus allocated tells you about fragmentation, which is a different disease with a different cure than simply "too big."

One power move. When memory grows step over step (a slow leak that ends in OOM at step 900, not step 1), snapshot memory allocated every N steps and plot it. A rising baseline almost always means you are accumulating graph history, holding a loss tensor in a list without /, so every step's graph stays alive. The plot turns a mysterious late OOM into an obvious linear ramp.

Blind spot. These counters describe the PyTorch caching allocator's view. They do not see memory held by other libraries in the process, by the CUDA context itself, or by fragmentation inside the driver. may show far more used than max memory allocated reports, and that gap is real memory you cannot ignore when you are near the ceiling.

Gradient norm logging.

What it is. Not a single API but a discipline: recording the L2 norm of gradients, globally and per layer, every step. clip grad norm conveniently returns the total norm it measured (before clipping), so you can log it for free if you already clip; otherwise a short loop over named parameters summing does it.

How a staff engineer actually uses it. This is the single highest leverage thing you can instrument, because gradient norms are a leading indicator: they spike before the loss goes NaN, and they collapse toward zero before a layer stops learning. A staff engineer logs the global norm as a scalar every step and, periodically, per layer norms as a histogram. The shape of that curve is diagnostic, a norm that climbs geometrically means you are one step from divergence (clip harder, lower LR); a norm that is healthy everywhere except one sub network means that block's initialization or LR is wrong; a norm that is dead zero in early layers of a deep net is vanishing gradient, and tells you the problem is architectural, not a typo.

One power move. Log the ratio of gradient norm to weight norm per layer. Absolute gradient magnitude is hard to interpret across layers of different scale, but the update to weight ratio is roughly scale invariant, a healthy value sits in a narrow band, and any layer far outside it is the one mis tuned. This turns a wall of numbers into "layer 7 is the problem."

Blind spot. Norms are a summary statistic and hide direction. Two runs can have identical gradient norms while one is descending and one is orbiting a bad minimum. And a healthy norm does not mean healthy learning if the loss itself is mis specified (a logits vs probabilities mismatch from L05 can produce plausible norms and useless gradients).

and live utilization.

What it is. The vendor's out of process view: per GPU utilization percentage, memory used/total, temperature, power, and which processes hold the device. exposes a similar instantaneous number in process.

How a staff engineer actually uses it. This is the first instrument, before anything sophisticated, because it disambiguates the two completely different worlds a "slow training" report can live in. If utilization is pinned near 100%, you are compute bound and the profiler is your next stop. If it is sawtoothing between 100% and near zero, the GPU is starving, it finishes a batch and sits idle waiting for the dataloader, and the fix is in the input pipeline (L04), not the model. If memory is near total, you are one bad batch from OOM. Watching on a one second refresh for ten seconds tells you which of these three universes you are in, before you spend an hour in the wrong one.

One power move. In multi GPU jobs, watch per GPU utilization side by side. One rank consistently lower than the others is the signature of a load imbalance or a straggler, an uneven DistributedSampler split, a rank doing extra logging/checkpointing, or a slow NIC, and it caps the whole job's throughput to the slowest rank (see L09).

Blind spot. The utilization percentage means "a kernel was running during the sample window," not "the GPU was doing useful work efficiently." A memory bound kernel that uses 5% of compute still reports high utilization. It is a coarse liveness signal, not an efficiency measure, trust it to answer "is the GPU busy?" and never "is the GPU busy well?"

TensorBoard (as flight recorder).

What it is. A logging and visualization layer for scalars, histograms, images, and profiler traces over the course of a run. In this context its value is less "pretty dashboards" and more "the black box you can read after the crash."

How a staff engineer actually uses it. The staff framing is setup that pays rent: you instrument loss (train and val), learning rate, gradient norm, and throughput on every real run by default, so that when something goes wrong at 3am on step 40,000 you are reading history instead of re running for two hours to reproduce. Histograms of weights and gradients over time reveal slow pathologies, a weight distribution creeping outward toward divergence, an activation distribution collapsing toward dead ReLU, that no single step snapshot would show.

One power move. Log the learning rate scalar alongside the loss. A shocking fraction of "the loss did something weird at step X" incidents line up exactly with a scheduler event, a warmup ending, a cosine restart, a step decay, and overlaying the two curves makes the causation visible instead of coincidental.

Blind spot. It shows what you chose to log and nothing else. The failure you did not instrument is invisible, which is why the instrumentation decision has to be made before the incident, not during it.

Choosing under pressure.

You rarely have time to run everything. The right first instrument depends on the symptom:
Loss went to NaN/Inf. First: gradient norm history (did it spike just before?), if you already log it, the answer may be sitting there. Then detect anomaly on a deterministic repro to name the exact op. Do not start by staring at the model code; let the tools point you.
Training is slower than the hardware should allow. First: for ten seconds to classify, compute bound, data starved, or memory thrashing. Only then pick the deep tool: torch.profiler for compute bound, dataloader inspection for starvation. Reaching for the profiler before the utilization check routinely sends people optimizing kernels when the real problem was.
CUDA out of memory. First: to see how close to the ceiling you actually are, then bracket one step with reset peak memory stats + max memory allocated to get the real number. If the peak grows over steps, it is a graph retention leak, not a sizing problem, plot allocated memory over time.
torch.compile didn't speed things up. First: the Dynamo explain/TORCH LOGS graph break report (L10). Speedup lost to graph breaks is the common case; chase the breaks before you touch anything else.

The meta move: classify before you localize. The cheap coarse instrument (utilization, memory ceiling, existing norm logs) tells you which world you are in so the expensive precise instrument is aimed at the right target.

Setup that pays rent.

The staff move is that the incident is not the time to add logging. Everything below is configured on healthy runs, so the flight recorder is already rolling when something breaks:
Log the four vitals every run, by default: train/val loss, learning rate, global gradient norm, and steady state throughput (steps or samples per second). These four catch the majority of training pathologies as trends before they become crashes.
Keep a golden profiler trace of a healthy step. A capture from a known good run is the baseline that makes a future regression a five minute diff instead of an afternoon.
Bake in a deterministic repro path. Seed torch, numpy, and random and expose a one flag "small, fixed, fast" config (L07). Half of the value of detect anomaly and the profiler evaporates if you cannot make the bug land on the same step twice.
Instrument memory bracketing you can turn on cheaply. A reset peak memory stats at the top of the step and a periodic max memory allocated log cost almost nothing and turn every OOM into arithmetic instead of archaeology.
Checkpoint enough to bisect in time. Full checkpoints (model + optimizer + scheduler + scaler + epoch) mean that when a run degrades at step N you can resume from N 1000 and watch it happen, rather than restarting from zero.
Decide the mitigate first triggers in advance. Know, before the run, the gradient norm or loss threshold at which you auto clip harder, checkpoint, or halt, so the automated flight recorder can catch a diverging run at 3am instead of wasting a night of compute.

Instrument on the calm day. The whole point is that when the pager goes off, you are reading instruments, not installing them.

See also.
Debugging at staff level, the playbook that consumes these instruments
Concepts ladder, the theory these meters are bolted to
L08: debugging and profiling training, the hands on rung
Profiling and benchmarking, the general discipline, framework agnostic
Python, for when the bottleneck is in the glue, not the graph


Part 17. Dictionary.

PyTorch, Deep Learning Dictionary.

Exhaustive alphabetically sorted glossary of PyTorch and deep learning terms of art. Factually grounded against PyTorch 2.x documentation (stable branch, June 2026). Where exact numbers change across releases, the entry says "check current docs."

A.

activation function, A non linear function applied element wise to a layer's output (e.g., ReLU, GELU, SiLU) that gives neural networks their expressive power. Without non linearities, stacking layers collapses to a single linear transformation. Common choices: torch.nn.ReLU, torch.nn.GELU, torch.nn.SiLU.

AdamW, The preferred variant of Adam that decouples weight decay from the gradient update, applying L2 regularization directly to the weights rather than folding it into the adaptive gradient. Use. This is now the default optimizer for most transformer fine tuning recipes.

all reduce, A collective communication operation used in distributed training where every participating process contributes a tensor and all processes receive the element wise sum (or mean) of all contributions. DDP uses all reduce to average gradients across ranks after the backward pass, typically via NCCL on CUDA hardware.

AOTInductor, A deployment path for torch.export ed models that uses TorchInductor to compile ahead of time into a self contained shared library ( on Linux) with no Python runtime dependency. The compiled artifact is callable from C++ via a stable ABI, making it suitable for latency critical server inference. Distinct from ExecuTorch, which targets edge/mobile runtimes.

autocast, A context manager  that automatically casts eligible operations to a lower precision dtype (typically float16 or bfloat16) while keeping precision sensitive ops in float32. It does not change stored parameter dtypes; it only affects how activations flow through ops in the forward pass. Use with GradScaler when training in float16 on CUDA.

autograd, PyTorch's automatic differentiation engine. When tensors with participate in operations, autograd records those operations in a dynamic computation graph. Calling traverses the graph in reverse to compute gradients via the chain rule.

average pooling, A pooling operation that reduces spatial dimensions by computing the mean of values in each window. torch.nn.AvgPool2d and torch.nn.AdaptiveAvgPool2d are common variants; the adaptive version lets you specify the desired output size rather than the kernel stride.

B.

backpropagation, The algorithm for computing gradients of the loss with respect to all parameters, implemented by PyTorch's autograd. It applies the chain rule layer by layer from the output back to the inputs, populating each parameter's attribute.

backward, The method called on a scalar loss tensor to trigger backpropagation. It traverses the computation graph in reverse and accumulates gradients into on all leaf tensors that have. Non scalar tensors require a gradient argument.

batch, A subset of the training dataset processed together in a single forward and backward pass. Batching amortizes the overhead of GPU kernel launches and produces a gradient estimate that is less noisy than a single sample but cheaper than the full dataset.

BatchNorm (Batch Normalization), A layer (torch.nn.BatchNorm1d, BatchNorm2d, etc.) that normalizes activations across the batch dimension, then applies a learned scale (γ) and shift (β). It uses running statistics during eval mode and minibatch statistics during train mode, this behavioral split is a common source of bugs. SyncBatchNorm is the distributed variant that gathers statistics across all ranks.

BCEWithLogitsLoss, torch.nn.BCEWithLogitsLoss combines a sigmoid activation with binary cross entropy in a numerically stable single operation. Preferred over manually applying sigmoid then BCELoss because it avoids floating point overflow in the exponent. Used for binary classification or multi label problems.

bfloat16 (bf16), A 16 bit floating point format with the same 8 bit exponent as float32 but only 7 mantissa bits (versus float16's 10). The wide exponent range means gradients rarely underflow, so bfloat16 training generally does not need GradScaler. It is the native dtype for Google TPUs and is natively supported on NVIDIA Ampere (A100) and later GPUs.

broadcasting, The automatic expansion of tensors with compatible but different shapes to match each other for element wise operations. Two dimensions are compatible if they are equal or one of them is 1. Example: adding a tensor to a tensor broadcasts the first along the second dimension without copying data.

buffer, A tensor registered with an nn.Module via that is saved in state dict and moved with but is not treated as a trainable parameter. Typical uses: running mean/variance in BatchNorm, positional embeddings, class frequency arrays.

C.

checkpoint (training), A serialized snapshot of model and optimizer state saved during training so that training can resume from that point after interruption. Typically created by saving via torch.save. Gradient checkpointing (activation checkpointing) is a separate memory saving technique, see gradient checkpointing.

checkpoint (activation / gradient), A memory saving technique (torch.utils.checkpoint.checkpoint) that does not store intermediate activations during the forward pass, recomputing them during the backward pass instead. This trades compute for memory, useful for fitting larger models or batch sizes in GPU memory.

collate fn, A callable passed to DataLoader that defines how to combine a list of individual samples (returned by Dataset. getitem ) into a single batched tensor. The default collate stacks tensors and pads nothing; custom collate functions handle variable length sequences, nested structures, or non tensor data.

computation graph, The directed acyclic graph (DAG) autograd builds as you execute operations on tensors with. Each node is an operation (e.g., MmBackward); each edge represents a tensor dependency. PyTorch builds this graph dynamically at runtime (define by run), which means the graph can change each iteration.

contiguity, Whether a tensor's elements are laid out sequentially in memory according to its logical shape and strides. A tensor is contiguous if traversing it in row major order visits consecutive memory addresses. Many CUDA kernels require contiguous input; call to get a new tensor that is (copying only if needed).

CrossEntropyLoss, torch.nn.CrossEntropyLoss combines LogSoftmax and NLLLoss in a numerically stable single pass. It expects raw logits (not softmax'd outputs) and integer class indices as targets. The weight, ignore index, and label smoothing arguments cover most classification variants.

CUDA, NVIDIA's parallel computing platform and API for running code on NVIDIA GPUs. In PyTorch, tensors are moved to CUDA with or. The current device is queried with. PyTorch requires a matching CUDA toolkit version; check compatibility at pytorch.org.

CUDA OOM (Out of Memory), A torch.cuda.OutOfMemoryError raised when an allocation on the GPU fails because available VRAM is exhausted. Common causes: batch size too large, activations not freed, accumulated gradients, memory fragmentation. Mitigations: reduce batch size, use torch.utils.checkpoint, enable mixed precision, call between phases (though this does not free memory held by live tensors).

D.

DataLoader, torch.utils.data.DataLoader wraps a Dataset and handles batching, shuffling, multi process data loading, and pin memory transfer to GPU. Key arguments: batch size, shuffle, num workers, collate fn, pin memory, sampler, drop last.

Dataset, The abstract base class torch.utils.data.Dataset that subclasses must implement: len (number of samples) and getitem (retrieve one sample by index). IterableDataset is the streaming variant for datasets too large to index.

detach, returns a new tensor that shares the same storage as the original but is detached from the computation graph, it has no gradient function. Use it when you want to use a tensor's values as input to another computation without backpropagating through its history. Example: stopping gradients from flowing into a target network in RL.

detect anomaly, context manager that makes autograd check for nan or inf in gradients and, when found, prints a stack trace pointing to the forward operation that produced them. Expensive (disables optimizations); use only for debugging.

device, The hardware location of a tensor, etc. Tensors on different devices cannot be combined directly. Move tensors with or /. nn.Module carries its parameters to a device when you call.

DistributedDataParallel (DDP), wraps a model so that each process holds a full copy of the parameters and processes a different shard of the minibatch. Gradients are all reduced across all ranks after the backward pass, keeping replicas in sync. DDP is the standard data parallel strategy for multi GPU training that fits the model on a single GPU.

DistributedSampler, partitions the dataset so each rank receives a non overlapping subset per epoch. Must call before each epoch so shuffling differs between epochs across ranks.

Dropout, randomly zeros each element with probability p during training, scaling surviving activations by to preserve expected magnitude. During eval mode it becomes a no op. Applied after activations in most architectures as a regularizer. Dropout2d zeroes entire channels.

dtype, The element data type of a tensor: torch.float32, torch.float16, torch.bfloat16, torch.int64, torch.bool, etc. Check with tensor.dtype; cast with or. Mixed precision training exploits multiple dtypes within one training step.

DTensor, torch.distributed.tensor.DTensor is a first class PyTorch tensor type that carries placement metadata describing how the tensor is distributed (sharded or replicated) across a DeviceMesh. FSDP2 internally represents sharded parameters as DTensors, enabling composable parallelism strategies and sharded checkpointing without extra communication.

E.

embedding, A learned lookup table  that maps integer indices (e.g., token IDs) to dense float vectors. The weight matrix has shape and is trained by backpropagation. EmbeddingBag aggregates embeddings for variable length sequences efficiently.

epoch, One full pass through the training dataset. Multiple epochs are required for convergence; the number is a hyperparameter. Each epoch typically shuffles the data differently (via DistributedSampler.set epoch in distributed training).

eval mode, The behavioral state of a module set by. Layers like Dropout and BatchNorm behave differently in eval mode (Dropout is disabled; BatchNorm uses running statistics). Contrast with train mode. Does not affect gradient computation, wrap eval inference in or separately.

ExecuTorch, PyTorch's on device inference runtime targeting edge and mobile hardware (iOS, Android, microcontrollers). Takes a model exported via torch.export, applies hardware specific passes, and produces a artifact runnable without libtorch or Python. Distinct from TorchServe (server) and AOTInductor (server shared lib).

F.

float8 (fp8), 8 bit floating point format used for training and inference on NVIDIA Hopper (H100) and later hardware. PyTorch supports fp8 training (via torchao) as an extension to mixed precision, enabling higher throughput than bf16 at some cost to numeric stability. Requires careful scaling; not yet part of the base torch.amp API as of mid 2026, use torchao.

forward pass, The execution of a model's computation from inputs to outputs, following the data flow defined in nn.Module.forward. During training this also records operations into the autograd graph. The output is typically a loss value that drives the backward pass.

FSDP2 (Fully Sharded Data Parallel 2), The second generation fully sharded data parallel API (torch.distributed.fsdp.fully shard). Unlike the original FSDP, FSDP2 represents sharded parameters as DTensors, provides cleaner composability with other parallelism strategies (tensor parallel, pipeline parallel), and has an improved state dict API. Call to apply it; all public APIs are exposed through FSDPModule.

G.

GradScaler, torch.amp.GradScaler multiplies the loss by a dynamic scale factor before the backward pass when training in float16, preventing gradients from underflowing to zero. After the backward pass, it checks for inf/nan in gradients; if found it skips the optimizer step and reduces the scale. Typical usage. Not needed for bfloat16 training.

gradient, The partial derivative of the loss scalar with respect to a tensor, computed by autograd during the backward pass. Stored in tensor.grad after. Gradients accumulate additively by default, call before each step to clear them.

gradient accumulation, A technique for simulating larger batch sizes when GPU memory is limited. Run several forward/backward passes without calling, allowing tensors to accumulate, then step once. With DDP, use context to suppress gradient all reduces on accumulation steps.

gradient clipping, Capping gradient magnitude to prevent exploding gradients. rescales all parameter gradients so their global L2 norm does not exceed max norm. Call after and before. Transformers typically use.

gradient checkpointing, See checkpoint (activation / gradient).

graph break, A point in a torch.compile d function where TorchDynamo cannot continue tracing and falls back to eager execution. Graph breaks reduce compilation benefit and increase overhead. Common causes: data dependent control flow, unsupported Python constructs, calls into non traceable code. reports where breaks occur.

H.

hook, A callable registered on a module or tensor that fires at specific moments during the forward or backward pass. fires after forward; fires when a gradient is computed for that tensor. Useful for inspection, gradient modification, or feature extraction without modifying model code.

I.

inference mode, context manager (available since PyTorch 1.9) that disables gradient computation and also prevents autograd from tracking any tensor metadata (view tracking, version counter). It is faster than no grad for pure inference because it removes more overhead. Tensors created inside inference mode cannot be used in a computation graph.

L.

LayerNorm, normalizes across the feature dimensions of each individual sample, so it is independent of batch size. Unlike BatchNorm, its statistics are computed per sample at both train and eval time, making it well suited for sequence models and small batch regimes.

leaf tensor, A tensor at the root of the computation graph, either created directly (not the result of an operation on other requires grad tensors) or explicitly detached. Gradients accumulate into on leaf tensors only. tensor.is leaf is True for these.

learning rate scheduler, An object from torch.optim.lr scheduler that adjusts the optimizer's learning rate during training. Common schedulers: CosineAnnealingLR, OneCycleLR, LinearLR, ReduceLROnPlateau. Call after each optimizer step (or epoch, depending on the scheduler). LR schedulers also have state dict and should be checkpointed.

logits, The raw, unnormalized scores output by the final linear layer of a model before any activation function. Passing logits directly to loss functions (e.g., CrossEntropyLoss, BCEWithLogitsLoss) is numerically preferred because the loss function applies softmax or sigmoid internally with log sum exp tricks for stability.

loss function, A scalar valued function that measures the discrepancy between model predictions and targets, providing the signal that drives gradient descent. PyTorch provides many in torch.nn: CrossEntropyLoss, MSELoss, BCEWithLogitsLoss, etc. The output must be scalar (or reduced to scalar) before calling.

M.

map location, An argument to that remaps storage locations when loading a checkpoint onto a different device than it was saved from. Example: loads a GPU checkpoint to CPU; remaps in distributed settings.

max pooling, A pooling operation (torch.nn.MaxPool2d) that reduces spatial dimensions by taking the maximum value in each window. Preserves the most prominent feature in each region. AdaptiveMaxPool2d lets you specify the desired output size.

MPS (Metal Performance Shaders), Apple's GPU framework used by PyTorch to accelerate computation on Apple Silicon (M series) Macs. Use to place tensors and models on the Apple GPU. MPS support is ongoing; some operations may fall back to CPU.

mixed precision, Training that uses both 16 bit (float16 or bfloat16) and 32 bit (float32) arithmetic. The forward pass and most of the backward pass run in 16 bit for throughput; gradient updates and master weights are kept in 32 bit for numerical stability. Implemented via torch.autocast + GradScaler (for fp16) or torch.autocast alone (for bf16).

module, See nn.Module.

N.

nn.Module, The base class for all neural network components in PyTorch (torch.nn.Module). Subclasses define layers as attributes in init and implement. Modules track parameters, buffers, and submodules; they support, train, eval, and hook registration. Every layer is a subclass.

no grad, context manager that disables gradient computation within its scope. Tensors created inside do not require gradients and no autograd graph is built, reducing memory usage and compute. Prefer inference mode for pure inference; no grad is appropriate when you need to use results in a graph later.

num workers, The number of subprocesses DataLoader spawns for parallel data loading. loads data synchronously in the main process. Non zero values overlap data loading with GPU compute. On Windows, requires the guard. Too many workers can saturate CPU or cause memory pressure.

O.

optimizer, An object that updates model parameters based on their accumulated values. All PyTorch optimizers inherit from torch.optim.Optimizer. Call before each backward pass, on the loss, then. Common: SGD, Adam, AdamW, RMSprop.

optimizer state, Internal tensors maintained by the optimizer (e.g., Adam's first and second moment estimates per parameter). Included in and must be saved/restored alongside model state for correct training resumption.

P.

parameter, A tensor registered with an nn.Module as a trainable weight (torch.nn.Parameter), meaning it has and is included in and. Assigned as an attribute of a Module (e.g., ).

pin memory, When in DataLoader, CPU tensors are allocated in pinned (page locked) memory, enabling faster asynchronous transfer to CUDA via DMA. Only beneficial when the data loading bottleneck is the CPU to GPU copy. Do not use on systems without CUDA.

process group, A set of processes that participate in a collective communication operation together. Initialized with where backend is typically (CUDA GPUs) or (CPUs). The default group contains all ranks; subgroups can be created for model/pipeline parallelism.

Q.

quantization, The process of reducing model weight and/or activation precision from float32/bfloat16 to lower bit integer or float formats (int8, int4, fp8, etc.) to reduce model size, memory bandwidth, and latency. PyTorch's quantization ecosystem is centered on torchao (formerly torch.ao), which supports post training quantization (PTQ) and quantization aware training (QAT) via the PT2E (PyTorch 2 Export) flow. Common targets: int8 activations + int4 weights  for LLM inference.

quantization aware training (QAT), Training that simulates quantization error (via fake quantization ops) during the forward pass, allowing the model to adapt its weights to minimize accuracy loss from quantization. In PyTorch, QAT uses torchao's PT2E flow: export with torch.export, insert fake quant nodes, train, then finalize. Can recover a significant portion of accuracy lost by PTQ.

post training quantization (PTQ), Quantization applied to a trained model without retraining, the weights are directly quantized and an optional calibration dataset is used to determine activation scales. Simpler than QAT but may degrade accuracy more for small models. torchao supports weight only PTQ and dynamic/static activation PTQ.

R.

requires grad, A boolean tensor attribute (tensor.requires grad) that, when True, causes autograd to track operations on the tensor and compute its gradient during the backward pass. Set via or the keyword at creation. Only floating point tensors can have.

reshape, returns a view if possible, otherwise a copy, it never raises an error for a contiguous compatible reshape. Contrast with view, which raises if the tensor is not contiguous. Prefer reshape when you are not sure about contiguity; use view when you need the guarantee that no copy is made.

S.

safetensors, A file format developed by Hugging Face that serializes only raw tensor data (no Python pickle, no executable code), making checkpoints safe to load from untrusted sources. PyTorch's torch.distributed.checkpoint has native HuggingFace format readers/writers. Note: torch.load does not natively read files; use the safetensors library directly or the HF from pretrained API.

seeding / determinism, Making training reproducible by fixing all random number generators. Additionally set and. Perfect determinism across GPU counts/hardware generations is not always achievable; check current docs for.

shape, A torch.Size object describing the size of each dimension of a tensor. Access via tensor.shape or. A scalar has shape, a 1 D tensor of 5 elements has shape.

state dict, An OrderedDict mapping parameter/buffer names to their tensor values, returned by. Used to save and restore model weights. copies values from the dict into the model; pass to allow missing or extra keys.

stride, A tuple describing, for each dimension, how many elements in memory must be skipped to step one position along that dimension. A contiguous float32 tensor has strides. view and transpose create tensors with non standard strides sharing the same storage; creates a new tensor with standard strides.

SyncBatchNorm, torch.nn.SyncBatchNorm is a variant of BatchNorm that synchronizes batch statistics across all ranks in a distributed process group. Convert a model's BatchNorm layers for DDP training with.

T.

tensor, The fundamental data structure in PyTorch, a multidimensional array of a single numeric type stored on a specific device. Tensors generalize scalars (0 D), vectors (1 D), matrices (2 D), and higher dimensional arrays. Unlike numpy arrays, tensors integrate with autograd and can live on GPU or other accelerators.

TorchDynamo, The Python level tracing frontend for torch.compile. It hooks into CPython's frame evaluation API to intercept Python bytecode execution, extract sequences of PyTorch operations into an FX graph, and pass that graph to a compiler backend (typically TorchInductor). Dynamo handles control flow by "guarding", recompiling when guards (shape, type, value conditions) are violated.

torch.compile, The primary API for model compilation in PyTorch 2.x. It uses TorchDynamo to trace, then TorchInductor to generate optimized GPU kernels (Triton on CUDA, C++ on CPU). Modes: (balanced), (CUDA graphs, good for small models), (exhaustive kernel search). Returns a compiled version of the module with identical API.

torch.export, produces a fully traced, device independent ExportedProgram, a serializable graph with no Python dynamism, explicit input/output signatures, and guaranteed shape constraints. It is the foundation for all ahead of time deployment paths: AOTInductor, ExecuTorch, and PT2E quantization.

TorchInductor, The default compiler backend for torch.compile. Takes an FX graph from TorchDynamo and generates efficient Triton kernels for CUDA or C++/OpenMP code for CPU. It applies optimizations like operator fusion, loop tiling, and memory layout transformations.

TorchScript (legacy), An older static compilation path (torch.jit.script, torch.jit.trace) that compiles a subset of Python into a self contained graph. Now largely superseded by torch.compile and torch.export for most use cases. Still relevant for some production mobile/server deployments, but new code should prefer the PyTorch 2 export stack.

TorchServe, A serving framework for deploying PyTorch models as REST/gRPC endpoints at scale. Handles model versioning, batching, multi model serving, A/B testing, and metrics. Models are packaged as (Model Archive) files. Distinct from AOTInductor and ExecuTorch in that it wraps Python runtime inference; it can serve compiled models too.

torchrun, The recommended launcher for multi process distributed training. It sets environment variables (RANK, LOCAL RANK, WORLD SIZE, MASTER ADDR, MASTER PORT) consumed by torch.distributed.init process group. Replaces the older torch.distributed.launch utility.

train mode, The behavioral state of a module set by (the default after construction). Layers like Dropout zero activations randomly; BatchNorm uses minibatch statistics. Call at the start of the training loop if you have called for validation.

V.

view, returns a new tensor with a different shape but sharing the same memory as the original, zero copy. It raises a RuntimeError if the tensor is not contiguous. Use reshape if you are unsure about contiguity; use view to make it explicit that no copy should occur.

W.

weights only, An argument to that restricts deserialization to tensors and primitive types, preventing arbitrary code execution via Python pickle. Default was changed to True in PyTorch 2.6 for security. Always prefer (or use safetensors) when loading untrusted checkpoints.

Z.

zero grad, (or ) resets parameter gradients before the next backward pass. (now the default) sets to None rather than filling it with zeros, which is slightly more memory efficient and can be faster. Forgetting zero grad causes gradient accumulation across steps.

Sources consulted: PyTorch stable documentation (pytorch.org/docs/stable), PyTorch tutorials (pytorch.org/tutorials), TorchAO GitHub and ICML 2025 paper, FSDP2 TorchTitan docs, ezyang's blog on torch.compile (August 2025), PyTorch developer mailing list on deployment paths, HuggingFace safetensors documentation.
