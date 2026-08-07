# PyTorch: Tools

> The staff engineer's instrument panel for training deep learning models — the handful of instruments that turn "the loss looks weird" into "here is the op, on this device, at this step, that broke."

Most PyTorch debugging failures are not failures of skill. They are failures of *instrumentation*: you reach the incident with no gradient norms logged, no memory high-water mark recorded, no profiler trace of a healthy step to compare against. This document is the panel of instruments a staff engineer keeps warm — what each one answers, how it is actually used in anger (not the tutorial usage), the one move that earns its keep, and the blind spot that will burn you if you trust it too far.

If the concepts on the [ladder](./concepts.md) are the theory, these are the meters bolted to the machine.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| `torch.autograd.detect_anomaly` | *Which op first produced a NaN/Inf, and on what line?* | The instant loss goes NaN/Inf and you can't eyeball the cause |
| `torch.profiler` (+ trace viewer / TensorBoard) | *Where does a training step actually spend its time — GPU compute, kernels, or waiting on data?* | Throughput is lower than the hardware should deliver; GPU looks idle |
| `torch.cuda.max_memory_allocated` / `memory_summary` | *What is my real peak memory, and did a change move it?* | Before an OOM (baseline) and after (diagnosis); sizing batch/accumulation |
| Gradient-norm logging (`clip_grad_norm_` return value / manual `.norm()`) | *Are gradients exploding, vanishing, or dead in specific layers?* | Loss diverges, plateaus, or a sub-network won't learn |
| `nvidia-smi` / `torch.cuda.utilization` | *Is the GPU busy at all, and how hot/full is it right now?* | First 10 seconds of any "training is slow" or OOM report |
| TensorBoard (scalars, histograms) | *How are loss, LR, grad norms, and weight distributions moving across steps?* | Always-on during real runs; the flight recorder you wish you had |
| `torch.compile` diagnostics (`TORCH_LOGS`, `torch._dynamo.explain`) | *Where does the compiled graph break and fall back to Python?* | `torch.compile` gave less speedup than expected |
| `torch.utils.bottleneck` / a plain Python profiler | *Is the hot path even in PyTorch, or in my Python glue / dataset code?* | Slow step but the GPU trace looks fine — the cost is on the CPU side |

---

## Core tools, deeply

### `torch.autograd.detect_anomaly`

**What it is.** A context manager (and a global toggle) that re-runs the forward pass with bookkeeping enabled so that when a NaN or Inf appears in a gradient during `.backward()`, PyTorch raises at the *originating* operation and prints the forward-pass stack trace that created that tensor. It turns "loss is NaN somewhere in a 40-layer network" into "the `log` at model.py line 212 produced it."

**How a staff engineer actually uses it.** Not wrapped permanently around training — it roughly doubles work and serializes the graph, so it is a *diagnostic scalpel*, not a seatbelt. You reproduce the NaN as early as possible (lower the LR so it takes a few steps instead of hundreds, shrink the batch, fix the seed), then wrap only the offending step in the anomaly context and let it name the op. The staff move is pairing it with a *deterministic* repro: seed everything (see [L07](./lessons/L07-saving-loading-and-reproducibility.md)) so the NaN lands on the same step every run, then bisect around it.

**One power move.** When the NaN appears in the *backward* but the forward looks clean, anomaly mode's forward-stack print is the tell: it points you at the op whose *gradient* is undefined (a `sqrt(0)`, a `log` of something that rounds to zero, a `pow` with a negative base) even though the forward value looked finite. That gradient-vs-value distinction is exactly the thing that eats hours without this tool.

**Blind spot.** It tells you *where* the NaN was born, not *why the input was bad*. A `log(0)` gets flagged at the `log`, but the actual bug — a softmax that underflowed three layers up, a label of the wrong dtype, an un-clamped probability — is upstream. Anomaly mode gives you the crime scene, not the motive. It also cannot see numerical trouble that stays finite but wrong (a silently-saturating `sigmoid`), because those never produce a NaN.

---

### `torch.profiler`

**What it is.** The sampling+tracing profiler that records CPU and CUDA operator time, kernel launches, memory events, and shapes, and emits a trace you can open in TensorBoard or a Chrome-style trace viewer. Configured with a `schedule` of `wait` / `warmup` / `active` phases so it skips the noisy first steps and captures a steady-state slice.

**How a staff engineer actually uses it.** The tutorial usage profiles one step and reads the top-10 table. The real usage is *comparative and steady-state*. You always give it a `schedule` — the first few steps of training include cuDNN autotuning, allocator warmup, and lazy initialization that will lie to you if you profile them. You capture a `warmup`-then-`active` window, then you read the *timeline*, not just the table: the question is almost never "which kernel is slowest" but "is there a gap on the GPU row where it sits idle waiting for the CPU or the dataloader to hand it the next batch." That gap is the story. A staff engineer keeps a trace of a *healthy* run so that when throughput regresses, the diff between the two traces localizes the regression in minutes.

**One power move.** Enable shape recording and stack traces in the profiler, then sort by CUDA time grouped by input shape. This surfaces the case where one oddly-shaped batch (a ragged final batch, an unexpected sequence length) triggers a slow kernel path or a recompile — invisible in aggregate numbers, obvious once you group by shape.

**Blind spot.** The profiler shows you *time*, not *correctness* or *cause*. It will happily show a perfectly efficient training step that is optimizing the wrong loss. And because CUDA is asynchronous, wall-clock attribution can mislead unless you account for the async queue — a kernel that "takes" a long time may just be where the CPU finally blocked waiting for the whole queue to drain. Read GPU-side timing for compute questions; do not trust CPU-side op durations as compute cost.

---

### GPU memory instrumentation (`max_memory_allocated`, `memory_summary`, `reset_peak_memory_stats`)

**What it is.** PyTorch's caching-allocator counters. `max_memory_allocated()` reports the high-water mark of memory actually handed to tensors; `memory_summary()` prints a human-readable breakdown of allocated vs reserved vs fragmentation; `reset_peak_memory_stats()` zeroes the watermark so you can measure a specific region.

**How a staff engineer actually uses it.** OOM is not a bug, it is *information* (as [L06](./lessons/L06-devices-memory-and-mixed-precision.md) puts it) — and this is how you read the information. The move is *bracketing*: reset the peak, run one representative step (including backward, because activations for backward are the bulk of the cost), read the peak. Now you have a number you can do arithmetic on: params + grads + optimizer states + activations. When you change batch size, precision, or add gradient checkpointing, you re-measure and watch the number move, rather than guessing. Reserved-minus-allocated tells you about *fragmentation*, which is a different disease with a different cure than simply "too big."

**One power move.** When memory grows step-over-step (a slow leak that ends in OOM at step 900, not step 1), snapshot `memory_allocated()` every N steps and plot it. A rising baseline almost always means you are accumulating graph history — holding a loss tensor in a list without `.item()`/`.detach()`, so every step's graph stays alive. The plot turns a mysterious late OOM into an obvious linear ramp.

**Blind spot.** These counters describe the *PyTorch caching allocator's* view. They do not see memory held by other libraries in the process, by the CUDA context itself, or by fragmentation inside the driver. `nvidia-smi` may show far more used than `max_memory_allocated` reports, and that gap is real memory you cannot ignore when you are near the ceiling.

---

### Gradient-norm logging

**What it is.** Not a single API but a discipline: recording the L2 norm of gradients — globally and per-layer — every step. `clip_grad_norm_` conveniently *returns* the total norm it measured (before clipping), so you can log it for free if you already clip; otherwise a short loop over `named_parameters()` summing `p.grad.norm()` does it.

**How a staff engineer actually uses it.** This is the single highest-leverage thing you can instrument, because gradient norms are a leading indicator: they spike *before* the loss goes NaN, and they collapse toward zero *before* a layer stops learning. A staff engineer logs the global norm as a scalar every step and, periodically, per-layer norms as a histogram. The shape of that curve is diagnostic — a norm that climbs geometrically means you are one step from divergence (clip harder, lower LR); a norm that is healthy everywhere except one sub-network means that block's initialization or LR is wrong; a norm that is dead-zero in early layers of a deep net is vanishing-gradient, and tells you the problem is architectural, not a typo.

**One power move.** Log the *ratio* of gradient norm to weight norm per layer. Absolute gradient magnitude is hard to interpret across layers of different scale, but the update-to-weight ratio is roughly scale-invariant — a healthy value sits in a narrow band, and any layer far outside it is the one mis-tuned. This turns a wall of numbers into "layer 7 is the problem."

**Blind spot.** Norms are a summary statistic and hide *direction*. Two runs can have identical gradient norms while one is descending and one is orbiting a bad minimum. And a healthy norm does not mean healthy learning if the loss itself is mis-specified (a logits-vs-probabilities mismatch from [L05](./lessons/L05-the-training-loop-losses-and-optimizers.md) can produce plausible norms and useless gradients).

---

### `nvidia-smi` and live utilization

**What it is.** The vendor's out-of-process view: per-GPU utilization percentage, memory used/total, temperature, power, and which processes hold the device. `torch.cuda.utilization()` exposes a similar instantaneous number in-process.

**How a staff engineer actually uses it.** This is the *first* instrument, before anything sophisticated, because it disambiguates the two completely different worlds a "slow training" report can live in. If utilization is pinned near 100%, you are compute-bound and the profiler is your next stop. If it is sawtoothing between 100% and near-zero, the GPU is *starving* — it finishes a batch and sits idle waiting for the dataloader — and the fix is in the input pipeline ([L04](./lessons/L04-datasets-dataloaders-and-the-input-pipeline.md)), not the model. If memory is near total, you are one bad batch from OOM. Watching `nvidia-smi` on a one-second refresh for ten seconds tells you which of these three universes you are in, before you spend an hour in the wrong one.

**One power move.** In multi-GPU jobs, watch *per-GPU* utilization side by side. One rank consistently lower than the others is the signature of a load imbalance or a straggler — an uneven `DistributedSampler` split, a rank doing extra logging/checkpointing, or a slow NIC — and it caps the whole job's throughput to the slowest rank (see [L09](./lessons/L09-scaling-out-distributed-training.md)).

**Blind spot.** The utilization percentage means "a kernel was running during the sample window," *not* "the GPU was doing useful work efficiently." A memory-bound kernel that uses 5% of compute still reports high utilization. It is a coarse liveness signal, not an efficiency measure — trust it to answer "is the GPU busy?" and never "is the GPU busy *well*?"

---

### TensorBoard (as flight recorder)

**What it is.** A logging and visualization layer for scalars, histograms, images, and profiler traces over the course of a run. In this context its value is less "pretty dashboards" and more "the black box you can read after the crash."

**How a staff engineer actually uses it.** The staff framing is *setup that pays rent*: you instrument loss (train and val), learning rate, gradient norm, and throughput on every real run *by default*, so that when something goes wrong at 3am on step 40,000 you are reading history instead of re-running for two hours to reproduce. Histograms of weights and gradients over time reveal slow pathologies — a weight distribution creeping outward toward divergence, an activation distribution collapsing toward dead-ReLU — that no single-step snapshot would show.

**One power move.** Log the learning-rate scalar alongside the loss. A shocking fraction of "the loss did something weird at step X" incidents line up *exactly* with a scheduler event — a warmup ending, a cosine restart, a step decay — and overlaying the two curves makes the causation visible instead of coincidental.

**Blind spot.** It shows what you *chose* to log and nothing else. The failure you did not instrument is invisible, which is why the instrumentation decision has to be made *before* the incident, not during it.

---

## Choosing under pressure

You rarely have time to run everything. The right *first* instrument depends on the symptom:

- **Loss went to NaN/Inf.** First: gradient-norm history (did it spike just before?) — if you already log it, the answer may be sitting there. Then `detect_anomaly` on a deterministic repro to name the exact op. Do *not* start by staring at the model code; let the tools point you.
- **Training is slower than the hardware should allow.** First: `nvidia-smi` for ten seconds to classify — compute-bound, data-starved, or memory-thrashing. *Only then* pick the deep tool: `torch.profiler` for compute-bound, dataloader inspection for starvation. Reaching for the profiler before the utilization check routinely sends people optimizing kernels when the real problem was `num_workers=0`.
- **CUDA out of memory.** First: `nvidia-smi` to see how close to the ceiling you actually are, then bracket one step with `reset_peak_memory_stats` + `max_memory_allocated` to get the real number. If the peak *grows* over steps, it is a graph-retention leak, not a sizing problem — plot allocated memory over time.
- **`torch.compile` didn't speed things up.** First: the Dynamo explain/`TORCH_LOGS` graph-break report ([L10](./lessons/L10-compilation-inference-and-deployment.md)). Speedup lost to graph breaks is the common case; chase the breaks before you touch anything else.

The meta-move: **classify before you localize.** The cheap coarse instrument (utilization, memory ceiling, existing norm logs) tells you *which world you are in* so the expensive precise instrument is aimed at the right target.

---

## Setup that pays rent

The staff move is that **the incident is not the time to add logging.** Everything below is configured on healthy runs, so the flight recorder is already rolling when something breaks:

- **Log the four vitals every run, by default:** train/val loss, learning rate, global gradient norm, and steady-state throughput (steps or samples per second). These four catch the majority of training pathologies as *trends* before they become *crashes*.
- **Keep a golden profiler trace of a healthy step.** A `schedule(wait, warmup, active)` capture from a known-good run is the baseline that makes a future regression a five-minute diff instead of an afternoon.
- **Bake in a deterministic-repro path.** Seed `torch`, `numpy`, and `random` and expose a one-flag "small, fixed, fast" config ([L07](./lessons/L07-saving-loading-and-reproducibility.md)). Half of the value of `detect_anomaly` and the profiler evaporates if you cannot make the bug land on the same step twice.
- **Instrument memory bracketing you can turn on cheaply.** A `reset_peak_memory_stats` at the top of the step and a periodic `max_memory_allocated` log cost almost nothing and turn every OOM into arithmetic instead of archaeology.
- **Checkpoint enough to bisect in time.** Full checkpoints (model + optimizer + scheduler + scaler + epoch) mean that when a run degrades at step N you can resume from N-1000 and watch it happen, rather than restarting from zero.
- **Decide the mitigate-first triggers in advance.** Know, before the run, the gradient-norm or loss threshold at which you auto-clip harder, checkpoint, or halt — so the automated flight recorder can catch a diverging run at 3am instead of wasting a night of compute.

Instrument on the calm day. The whole point is that when the pager goes off, you are *reading* instruments, not *installing* them.

---

## See also

- [Debugging at staff level](./debug.md) — the playbook that consumes these instruments
- [Concepts ladder](./concepts.md) — the theory these meters are bolted to
- [L08: debugging and profiling training](./lessons/L08-debugging-and-profiling-training.md) — the hands-on rung
- [Profiling and benchmarking](../profiling-benchmarking/_index.md) — the general discipline, framework-agnostic
- [Python](../python/_index.md) — for when the bottleneck is in the glue, not the graph
