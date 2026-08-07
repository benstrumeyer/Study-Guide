# PyTorch: Debugging at Staff Level

> Training bugs rarely announce themselves as crashes — they show up as a loss that plateaus, a NaN at step 900, or a GPU that's mysteriously idle. This is the ordered playbook for cornering them fast, and for knowing when to stop root-causing and stabilize.

Debugging a PyTorch training run is unlike debugging ordinary software in one decisive way: **most bugs do not throw.** The program runs to completion and produces a number. The number is just wrong — the loss won't fall, the accuracy is at chance, the memory creeps until it OOMs on a random step. There is no stack trace pointing at the defect, because from Python's perspective nothing went wrong. That is the whole difficulty, and this document is organized around it.

If [tools.md](./tools.md) is the instrument panel, this is how a staff engineer flies by those instruments when the model is on fire.

---

## How this layer fails

The failure modes here are specific to the shape of the problem — a numerical optimization running asynchronously on a device, fed by a multi-process pipeline. Learn the taxonomy and half of debugging becomes pattern-matching:

- **Silent correctness bugs.** The run completes, the loss looks plausible, and the model is quietly useless. The archetype is a **logits/probabilities mismatch** — applying softmax or sigmoid *before* a loss that already expects raw logits (`CrossEntropyLoss`, `BCEWithLogitsLoss`), from [L05](./lessons/L05-the-training-loop-losses-and-optimizers.md). Gradients are wrong but finite; nothing crashes.
- **Numerical instability.** NaN or Inf loss from exploding gradients, a `log` of something that underflowed to zero, a `sqrt(0)` whose *gradient* is infinite even though the value is fine, or float16 range overflow in mixed precision ([L06](./lessons/L06-devices-memory-and-mixed-precision.md)).
- **The `train()`/`eval()` mode trap.** Forgetting `model.eval()` at validation leaves Dropout dropping and BatchNorm using batch statistics, so val metrics are noisy and pessimistic; forgetting `model.train()` afterward silently freezes those behaviors. A pure-state bug with no exception ([L03](./lessons/L03-the-nn-module-model.md)).
- **Autograd-graph mistakes.** Forgetting `zero_grad()` so gradients accumulate across steps; retaining the graph by stashing a loss tensor without `.detach()`/`.item()`, which leaks memory step-over-step; updating weights inside an autograd-tracked region ([L02](./lessons/L02-autograd-and-the-computation-graph.md)).
- **Device and dtype mismatches.** A tensor on CPU meeting one on CUDA; a `long` label where a `float` was expected; a model moved to device *after* the optimizer captured its CPU parameters. Some throw, some silently break the math.
- **Input-pipeline defects.** A `Dataset` that returns the wrong label, a transform that normalizes twice, a `collate_fn` that mis-stacks variable-length inputs, a shuffle that leaks val into train ([L04](./lessons/L04-datasets-dataloaders-and-the-input-pipeline.md)). The model faithfully learns your bug.
- **Performance "failures."** The run is correct but far slower than the hardware allows — a data-starved GPU, an accidental host-device sync every step, a `torch.compile` graph break defeating the compiler ([L10](./lessons/L10-compilation-inference-and-deployment.md)).
- **Distributed-only failures.** Deadlocks when ranks disagree on collective calls, silent divergence from a mis-split `DistributedSampler`, or throughput capped by one straggler rank ([L09](./lessons/L09-scaling-out-distributed-training.md)).

---

## The triage sequence

The first fifteen minutes decide whether you spend an hour or a day. The order below is not arbitrary — each step is chosen to *cheaply eliminate the largest class of causes* before you commit to expensive investigation.

1. **Read the symptom's category first.** Crash vs NaN vs won't-learn vs slow are four different playbooks. Do not start typing until you know which one you are in — the single most common waste is debugging a *performance* problem as if it were a *correctness* one, or vice versa.
2. **Reproduce small and deterministic.** Before anything else, shrink the problem: fix the seed, cut to a tiny subset, drop the batch size, lower the LR so a NaN lands in a few steps instead of hundreds. A bug you can reproduce in ten seconds is a bug you can bisect; a bug that takes an hour to recur is a bug you will fumble. This step *is* the debugging on many runs.
3. **Look at the vitals you already logged.** If gradient norm, loss, and LR are in TensorBoard, read them *before* touching code. A grad-norm spike right before the NaN, a loss step that lines up exactly with a scheduler event, a memory line that ramps linearly — the answer is often already recorded, and re-deriving it by hand is wasted motion.
4. **Classify the resource state.** Ten seconds of `nvidia-smi`: is the GPU compute-bound, starving, or at the memory ceiling? This routes every "slow" or "OOM" investigation to the right half of the tool shelf and stops you from optimizing kernels when the real problem was `num_workers=0`.
5. **Overfit a single batch.** The most powerful correctness probe in deep learning: can the model drive the loss to near-zero on *one* batch it sees repeatedly? If yes, the architecture, loss, and optimizer are wired correctly and the bug is in the *data pipeline or generalization*. If no, the bug is in the *model, loss, or training loop* — and you have just cut the search space in half without instrumentation.

The logic of the order: steps 2 and 5 are *cheap tests that partition the space of causes*. Reproducing small makes every later step faster; overfitting one batch splits "model bug" from "data bug" in under a minute. You earn the right to expensive tools (profiler, anomaly mode) only after these cheap partitions have aimed them.

---

## Localizing the fault

Deep learning gives you unusually powerful bisection moves, because the pipeline is a chain of independently-testable stages:

- **Bisect the pipeline, not the code.** The chain is data → forward → loss → backward → step. Test each seam: print a batch's shapes, dtypes, devices, and label range (catches half of all data bugs); check the loss is finite and its magnitude sane for a random-init model (`CrossEntropy` on N classes should start near `ln(N)` — a wildly different value means a loss/logits mismatch); check gradient norms are finite and nonzero. Whichever seam first looks wrong is where the bug lives.
- **Overfit-one-batch as a binary partition.** As in triage: success isolates the bug to data/generalization, failure isolates it to model/loss/loop. This is the single highest-value cut in the whole domain — run it early, every time.
- **Ablate to bisect numerics.** For a NaN, disable mixed precision first: if the NaN vanishes in full float32, it is a *range* problem (float16 overflow) and belongs to `GradScaler`/bf16 territory, not a logic bug. If it persists in float32, it is a genuine math error (a `log(0)`, a bad init) and `detect_anomaly` will name the op.
- **Bisect in time via checkpoints.** For a bug that appears at step N, resume from the step N-1000 checkpoint and watch the approach in slow motion with extra logging enabled. This converts "it broke overnight" into a reproducible window.
- **Bisect the distributed axis.** For a multi-GPU bug, *first run the exact same code single-process.* If it works on one rank and fails on many, the bug is in the distributed layer — sampler split, collective ordering, or checkpoint racing — not the model. Never debug DDP and the model at the same time.
- **Swap real data for synthetic.** Feed random tensors of the right shape and a fixed label. If training becomes healthy, the defect is in the dataset/transform/collate stage; if it stays broken, the data is exonerated.

---

## The hard bugs

Every domain has its nightmare bugs — the ones that cost days. Here are the classics of PyTorch training and how a staff engineer corners each.

**The step-over-step memory leak that OOMs late.** Memory climbs slowly and the process dies at step 900, not step 1 — so it does not look like a sizing problem. The cause is almost always *retained graph history*: a loss or metric tensor appended to a list without `.item()` or `.detach()`, so every step's computation graph stays alive and accumulates. **Corner it** by plotting `memory_allocated` over steps — a linear ramp is the fingerprint — then grep for any tensor you keep across iterations and confirm it is detached. A flat memory line after the fix confirms the diagnosis.

**The NaN whose value looked fine.** The forward pass produces finite numbers, but a gradient is NaN — because an op's *derivative* is undefined where its value is not (`sqrt` at zero, `pow` with a negative base, `log`/`div` near zero). **Corner it** by reproducing deterministically at low LR, then wrapping the failing step in `detect_anomaly`, which prints the forward stack of the op whose gradient exploded. The fix is upstream — clamp, add an epsilon, or use the numerically-stable fused variant (`log_softmax` instead of `log(softmax(...))`, `BCEWithLogitsLoss` instead of `sigmoid` + `BCELoss`).

**The `num_workers` heisenbug.** A bug that appears only with `num_workers > 0` and vanishes at `num_workers = 0`. Because workers are separate processes, the culprit is shared mutable state, non-fork-safe libraries, per-worker RNG that isn't offset by worker id (so every worker draws identical "random" augmentations), or an unpicklable object in the dataset. **Corner it** by setting `num_workers = 0` to confirm the pipeline is the axis, then reason about what crosses the process boundary — RNG seeding per worker and global mutable state are the first two suspects.

**The train/eval statistics mismatch.** Validation accuracy is worse than training in a way that makes no sense, or eval results swing run to run. The cause is a missing `model.eval()` (BatchNorm using batch stats and Dropout still active during validation) or its mirror, a missing `model.train()` afterward. **Corner it** by asserting the mode explicitly at the top of each phase and confirming BatchNorm/Dropout modules report the expected mode. This bug is pure state, throws nothing, and hides behind "the model just isn't that good."

**The distributed deadlock.** The job hangs with no error, GPUs at 0% or 100% but making no progress. Almost always the ranks *disagree on collective operations* — one rank hit a conditional branch that called an all-reduce (or a checkpoint, or a logging barrier) that the others skipped, so everyone waits forever for a rendezvous that never completes. **Corner it** by auditing every rank-conditional block (`if rank == 0:`) for hidden collectives, and confirming all ranks execute the same sequence of synchronizations. The fix is making the collective calls unconditional even when only rank 0 uses the result.

---

## False trails

Some symptoms in this domain reliably point people at the wrong cause. Knowing them saves the hours everyone else loses:

- **"The loss is NaN, so the learning rate is too high."** Sometimes. But an equally common cause is a numerical op (`log`/`sqrt`/`div` near zero) or a data problem (a corrupt label, an un-normalized input). Lowering the LR when the real cause is a `log(0)` just delays the NaN and wastes a training run. Confirm with `detect_anomaly` before you touch the LR.
- **"Training is slow, so the model is too big / the GPU is too weak."** The far more common cause is a *starved* GPU waiting on the dataloader — a compute problem misdiagnosed as a capacity problem. Ten seconds of `nvidia-smi` showing sawtooth utilization redirects you from "buy a bigger GPU" to "raise `num_workers`."
- **"Accuracy is at chance, so the architecture is wrong."** Usually the architecture is fine and the *labels* are wrong — a shifted index, a mis-mapped class, a transform applied to the image but not the mask. Overfit one batch: if it can't memorize even a single batch, suspect the data wiring before redesigning the network.
- **"The compiled model isn't faster, so `torch.compile` doesn't help here."** Almost always it is *graph breaks* silently fragmenting the compiled region back into eager Python. The speedup is there once the breaks are removed; the compiler is not the problem, the un-traceable Python in the forward pass is.
- **"Val loss is higher than train loss, so we're overfitting."** Check `model.eval()` first. Active Dropout and batch-stat BatchNorm during validation inflate val loss for reasons that have nothing to do with generalization. Rule out the mode bug before you reach for regularization.
- **"CUDA OOM means a leak."** Often it just means the batch (times activations for backward) genuinely does not fit — a sizing fact, not a leak. Distinguish them by whether peak memory is *stable* across steps (sizing) or *rising* (leak). Treating a sizing problem as a leak sends you hunting a bug that isn't there.

---

## When to stop debugging

Root-causing is a luxury of a *stable* situation. A staff engineer knows when to stop diagnosing and start stabilizing — and, crucially, how to preserve evidence while doing it.

**Mitigate-first when the cost of continuing exceeds the cost of the bug.** If a distributed run has burned hours of expensive compute and is diverging, you *stop it* — you do not let it run "to see what happens." If a nightly training job that feeds a production model is producing NaNs, you roll back to the last-good checkpoint and serve that, *then* investigate on a separate reproduction, because a stale-but-correct model beats a fresh-but-broken one. If a `torch.compile` upgrade destabilized inference in production, you disable compilation (fall back to eager) to restore service first and reproduce the graph break offline second.

**The rollback here is unusually clean, which is why it should be your reflex.** Because model state lives in a `state_dict` and full checkpoints capture optimizer, scheduler, and scaler ([L07](./lessons/L07-saving-loading-and-reproducibility.md)), reverting to a known-good training state is a load, not a rebuild. That cheapness is exactly why "stabilize first, root-cause second" is almost always the right order in this domain — the mitigation costs you minutes and buys you a calm environment to debug in.

**Preserve evidence while you stabilize.** The move is to *snapshot before you revert.* Save the broken checkpoint (the exact weights and optimizer state that produced the NaN), the seed, the config, the input batch if you can capture it, and the last window of logged vitals. A deterministic repro built from that snapshot lets you root-cause offline, on a small scale, without holding the production or the expensive cluster hostage. The failure you cannot reproduce is the failure you cannot fix — so the price of a safe rollback is one snapshot, and you always pay it.

The judgment call in one line: **stop root-causing the moment continuing costs more than the bug, snapshot enough to reproduce, roll back to known-good, and finish the diagnosis where it can't hurt anyone.**

---

## See also

- [Tools: the instrument panel](./tools.md) — the instruments this playbook flies by
- [Concepts ladder](./concepts.md) — the theory behind every failure mode above
- [L08: debugging and profiling training](./lessons/L08-debugging-and-profiling-training.md) — the hands-on rung
- [Debugging (general discipline)](../debugging/_index.md) — systematic debugging beyond PyTorch
- [Profiling and benchmarking](../profiling-benchmarking/_index.md) — for the performance-failure branch
- [Python](../python/_index.md) — for bugs that turn out to live in the glue code
