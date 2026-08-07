# Prefetching and Branch Prediction
> Your CPU is a gambler that bets on the future every cycle — feed it predictable patterns and it wins; feed it randomness and you pay for every lost bet in stalled pipelines.

**Tier:** 6/10 - The Speculation Machinery | **Lesson handle:** `prefetching-branch-prediction`

## Intuition

Imagine a short-order cook during the breakfast rush. A great cook doesn't wait for each order to arrive before touching the grill. She watches the line: five construction workers just walked in, so she starts a batch of hash browns *now*, before anyone orders. She's speculating. When she guesses right, food appears the instant it's ordered — latency vanishes. When she guesses wrong, she eats the cost: wasted food, wasted grill space, and a moment of scrambling to restart.

Your CPU runs two of these cooks simultaneously:

- The **hardware prefetcher** is the cook watching the *ingredient* pattern. If you've grabbed eggs from the walk-in fridge three times in a row, moving left to right along the shelf, she sends a runner to fetch the next carton before you ask. She can only do this if your trips follow a pattern. If you fetch eggs, then a random spice, then something from the freezer across the building, she has nothing to bet on — and every trip pays full fridge latency.
- The **branch predictor** is the cook betting on *decisions*. Every `if` statement in your code is a fork in the road, and the CPU's pipeline is so deep that it cannot afford to wait at the fork to see which way the condition resolves. It guesses, barrels ahead executing the guessed path, and — if wrong — throws all that work in the trash and restarts from the fork.

Here is the punchline of this lesson: **the previous lessons taught you that memory is slow; this lesson teaches you that the CPU has machinery to hide that slowness — but only if your code behaves predictably.** The same loop over the same data can run dramatically faster or slower depending on whether the speculation machinery can see the pattern. Big-O sees none of this. The gambler does.

## What's actually happening

### Why speculation exists at all

Recall from Lesson 2 the brutal arithmetic: a load from DRAM costs on the order of a hundred nanoseconds, while the core can issue multiple instructions per cycle at sub-nanosecond cycle times. If the CPU simply waited for every load and every branch to resolve before continuing, it would spend the overwhelming majority of its life idle. Two families of speculation attack the two halves of this problem:

1. **Prefetching** attacks *data latency*: start memory requests before the program asks, so the data is already in cache when the load instruction executes.
2. **Branch prediction** attacks *control latency*: guess the outcome of conditional branches so the pipeline never sits empty waiting for a comparison to resolve.

Both are bets. Both have a payoff when right and a penalty when wrong. Both are driven entirely by *pattern* — the CPU has no understanding of your program, only of the recent history of addresses and branch outcomes it has observed.

### Hardware prefetchers: the address-pattern gamblers

Modern cores carry several prefetchers, watching the stream of memory accesses at different cache levels. The taxonomy that matters to you as a programmer:

- **Next-line (adjacent-line) prefetching:** the simplest bet. You touched cache line N, so line N+1 is fetched too. This alone is why sequential scans feel "free" — by the time you reach the next 64 bytes, they are already on their way or already resident.
- **Stream / stride prefetchers:** these detect that consecutive accesses differ by a constant stride — +64 bytes, +256 bytes, even descending — and start running *ahead* of the program, issuing fetches several lines in advance. A well-trained streamer can keep a sequential loop fed so that it almost never sees a demand miss; the loop's speed becomes limited by memory *bandwidth* rather than memory *latency*. On mainstream Intel cores, Intel's optimization manual describes stride-detecting prefetchers at L1 (the "DCU IP prefetcher") and streaming prefetchers at L2 (the "streamer"), and documents an important limitation: the L2 streamer does not prefetch across 4 KiB page boundaries. Translation for you: very large strides, or patterns that hop between pages, get little or no prefetch help.
- **Software prefetch instructions:** most ISAs expose an explicit hint — `_mm_prefetch` / the x86 `PREFETCHT0`-family instructions, or `__builtin_prefetch` in GCC/Clang — that says "start pulling this address into cache, I'll want it soon." These are a scalpel, not a hammer: to help, the prefetch must be issued early enough to cover the latency, late enough that the line isn't evicted before use, and for an address the hardware couldn't have guessed itself. Ulrich Drepper's *What Every Programmer Should Know About Memory* covers when this is worth doing; the honest summary is *rarely, and only after measurement*, because hardware prefetchers already handle the easy cases and a mistimed software prefetch just wastes bandwidth and cache space.

What *defeats* prefetching is exactly what you'd expect from a pattern gambler:

- **Pointer chasing.** A linked list, a tree walk, a hash-bucket chain: the address of node N+1 is stored *inside* node N. No pattern exists in the address stream to detect, and worse, the next fetch cannot even *begin* until the current one completes — this is a **dependent load chain**, and it serializes memory latency. This is the deep reason Lesson 4's linked-list traversal loses to the array: not just poorer line utilization, but the total blinding of the prefetcher plus full serialization of misses. Arrays let the machine overlap many misses in flight (this is **memory-level parallelism**); pointer chains force one-at-a-time.
- **Random or hash-scattered access.** Hash table probes are *designed* to look random. Every probe is a fresh gamble the prefetcher must sit out.
- **Very large or irregular strides.** Once the stride exceeds what the stride detector tracks — or crosses page boundaries every access — you're back to demand misses.
- **Too many concurrent streams.** Prefetchers track a limited number of independent streams; a loop interleaving reads from many arrays at once can exceed that budget.

One more honest caveat: prefetching is not free even when it works. Prefetched lines consume bandwidth and evict other lines. An overly aggressive prefetcher on a nearly-random workload can make things *worse* — which is why servers expose BIOS/MSR knobs to disable prefetchers, and why databases doing genuinely random I/O sometimes turn them off.

### Branch prediction: the decision gamblers

Modern CPUs are deeply pipelined: an instruction passes through well over a dozen stages between fetch and retirement, and the frontend fetches instructions many cycles before the backend computes results. When the frontend meets a conditional branch, the condition's inputs may not be computed for dozens of cycles. Stalling is unaffordable, so the CPU predicts:

1. The **branch predictor** guesses taken/not-taken based on the branch's history.
2. The **branch target buffer (BTB)** supplies the predicted destination address so fetch can continue immediately.
3. The core **speculatively executes** down the predicted path — real work, real register writes (to renamed registers), real loads.
4. When the branch finally resolves: if the guess was right, the speculative work simply retires, and the branch cost essentially nothing. If wrong, the pipeline is **flushed** — all in-flight speculative work is discarded — and fetch restarts from the correct target. On modern desktop-class cores the mispredict penalty is on the order of 15-20 cycles of lost pipeline work (Agner Fog's microarchitecture guides tabulate per-core figures). At several instructions per cycle, one mispredict can cost you the equivalent of dozens of instructions.

How does the predictor guess? The classic building block is the **two-bit saturating counter**: a tiny state machine per branch (hashed into a table) with four states — strongly not-taken, weakly not-taken, weakly taken, strongly taken. It takes *two* wrong outcomes in a row to flip a "strong" prediction, which means a loop that runs a thousand iterations mispredicts only at the final exit, not at every hiccup.

```mermaid
stateDiagram-v2
    SNT: Strongly Not-Taken
    WNT: Weakly Not-Taken
    WT: Weakly Taken
    ST: Strongly Taken
    SNT --> WNT: taken
    WNT --> WT: taken
    WT --> ST: taken
    ST --> ST: taken
    ST --> WT: not taken
    WT --> WNT: not taken
    WNT --> SNT: not taken
    SNT --> SNT: not taken
```
**The two-bit counter needs two consecutive surprises to change a confident prediction — one-off anomalies (like a loop's final exit) don't destroy a well-trained prediction.**

Real predictors are far more sophisticated. They correlate a branch's outcome with the *history of recent branch outcomes* (two-level adaptive prediction, introduced by Yeh and Patt), letting them learn patterns like "this branch alternates" or "this branch is taken whenever that earlier branch was." State-of-the-art designs are **TAGE-style** predictors (Seznec and Michaud's "TAgged GEometric history length" family), which match against multiple history lengths at once; AMD has publicly described TAGE-based predictors in its Zen cores. The practical consequence for you: modern predictors are *astonishingly* good at anything with structure — loops, alternations, correlated conditions, even fairly long repeating patterns. The one thing no predictor can ever beat is a branch whose outcome is **data-dependent and statistically random**. A 50/50 unpredictable branch mispredicts about half the time, forever, and each miss costs a pipeline flush.

### The sorted-array effect

This is the canonical demonstration — it is the substance of one of the most famous Stack Overflow questions ever asked ("Why is processing a sorted array faster than processing an unsorted array?"). Take a loop like:

```c
long sum = 0;
for (size_t i = 0; i < n; i++) {
    if (data[i] >= 128)      // data[i] is a random byte, 0..255
        sum += data[i];
}
```

With `data` in random order, the branch is a coin flip: the predictor mispredicts roughly half the iterations, and the loop crawls. **Sort the array first**, and the exact same loop runs several times faster: now the branch is not-taken for the entire first half of the array and taken for the entire second half — two long, perfectly predictable runs with a single mispredict at the transition. Same instructions, same data, same big-O, same cache behavior — the *only* difference is branch predictability. (Run it yourself in the artifact section; do not take my word or anyone's numbers for your machine.)

Note carefully what this example is and isn't saying. It is *not* "sort your data before every loop" — sorting costs O(n log n) and usually dwarfs the savings. It is a diagnostic lens: **when a branchy loop over random data is slow, the branch may be the bottleneck, not the memory.**

### Escaping the branch: predication and branchless code

If a branch is inherently unpredictable, the cure is often to remove the branch — compute both outcomes and select one, which is called **predication**:

- **Conditional moves:** x86 `CMOV`, ARM `CSEL` — the hardware selects between two values based on a flag, with no control-flow fork and therefore no prediction and no flush.
- **Arithmetic/masking tricks:** `sum += data[i] & -(data[i] >= 128);` turns the comparison into a 0/-1 mask and the `if` into an AND. Ugly, but branch-free.
- **`std::min`/`max`, ternaries, table lookups:** compilers frequently emit branchless code for these on their own.
- **SIMD:** vector code is inherently predicated — compute all lanes, blend with a mask — which is one reason vectorized loops shrug off data-dependent conditions.

The tradeoff is real and cuts both ways:

| | Branchy (`if`) | Branchless (predicated) |
|---|---|---|
| Predictable condition (e.g., 99% one way) | Nearly free — predictor eats it | *Slower*: you always pay for both sides |
| Unpredictable condition (~50/50) | Mispredict flush ~half the time | Wins: flat, flush-free cost |
| Work per side | Skipped side costs nothing | Both sides always execute |
| Side effects / expensive branches | Fine — untaken side never runs | Unsafe or impossible (can't predicate a store or a function call cheaply) |
| Loads behind the condition | Skipped load never issues | Both loads issue — may add misses |

**Branchless code is insurance: you pay a fixed premium (always doing both sides) to avoid a variable catastrophe (flushes). Buy it only when the catastrophe is actually happening.** Compilers make this call themselves (`if`-conversion), and profile-guided optimization helps them make it with real branch statistics. GCC/Clang's `__builtin_expect` (the kernel's `likely()`/`unlikely()` macros) primarily influences *code layout* — keeping the hot path fall-through and dense in the instruction cache — rather than programming the dynamic predictor directly.

### The two gamblers are the same lesson

Step back and see the unifying principle, because it is the whole rung:

```mermaid
flowchart TD
    A[Your loop's behavior] --> B{Address stream:\npredictable pattern?}
    A --> C{Branch outcomes:\npredictable pattern?}
    B -- "sequential / constant stride" --> D[Prefetcher runs ahead\nlatency hidden, loop is\nbandwidth-bound]
    B -- "pointer chase / random" --> E[Demand misses, serialized\nfull DRAM latency per hop]
    C -- "loops, correlated, skewed" --> F[Predictor near-perfect\nbranches ~free]
    C -- "data-dependent coin flips" --> G[Flush ~every other iteration\npipeline repeatedly restarts]
    E --> H[Fixes: arrays over pointers,\nsort/cluster accesses, batch keys,\nsoftware prefetch as last resort]
    G --> I[Fixes: branchless select,\nSIMD masking, partition data,\nseparate hot/cold paths]
```
**Both machines run on the same fuel — predictability — so the same refactor (make the pattern regular) often feeds both at once.**

The speculation machinery is why "just count the memory accesses" from earlier lessons is still not the full story. Two loops with *identical* miss counts can differ enormously if one exposes its misses to the prefetcher in a pattern (overlapped, latency hidden) and the other hides them behind pointer chases and coin-flip branches (serialized, latency exposed). The hierarchy sets the prices; speculation determines how many of those prices you actually pay.

One cultural footnote you should know: this machinery is also a security story. The Spectre attacks disclosed in 2018 exploit exactly the mechanism described here — the CPU speculatively executes down a mispredicted path, and although the results are discarded architecturally, they leave measurable footprints in the cache. Speculation is powerful enough that its ghosts leak secrets. That's how much work your CPU does on guesses.

## The workflow (copy this)

When a loop is slower than its arithmetic and its cache math say it should be, interrogate the two gamblers:

1. **Classify the address stream.** For each array/structure the loop touches, write down the access pattern: sequential? constant stride? pointer-chased? hash-scattered? Anything not in the first two categories gets no prefetch help.
2. **Classify every branch in the hot loop.** For each `if`/ternary/short-circuit: is its outcome (a) loop-structural (predictable, ignore it), (b) heavily skewed (predictable, ignore it), or (c) data-dependent and near 50/50 (suspect)?
3. **Confirm with counters before changing anything.** On Linux: `perf stat -e branches,branch-misses,cache-references,cache-misses ./prog`. A branch-miss rate in the low single digits per cent is usually fine; a hot loop showing double-digit branch-miss rates is a smoking gun. (On Windows, VTune or AMD uProf expose the same counters; Lesson 10 goes deep on measurement.)
4. **Fix the address stream first** (it's usually the bigger prize): convert pointer chases to contiguous arrays or indexed pools (Lesson 4's toolbox), process keys in batches so multiple independent misses overlap, sort or cluster accesses when you'll make many passes.
5. **Then fix the coin-flip branches:** try a branchless rewrite of just the offending condition (mask, `cmov`-friendly ternary, min/max), or restructure the data so the branch becomes skewed — e.g., partition inputs so each sub-loop handles one case.
6. **Re-measure.** Branchless rewrites *lose* on predictable data; verify the win on realistic input distributions, not just the adversarial one.
7. **Reach for software prefetch last**, only for irregular-but-computable addresses (e.g., you know the next hash bucket a few iterations early), and only if a measured experiment shows a win.

## Produce the artifact

Build the sorted-array demonstration yourself and capture the evidence — this is the single most convincing artifact in the whole guide, because the effect is large and the code is tiny.

1. Create `speculation-lab/branchy.c` (or `.cpp`/Rust — your call):
   - Allocate an array of ~32 million random bytes.
   - Loop A: the branchy conditional sum from this lesson (`if (data[i] >= 128) sum += data[i];`), timed over the whole array, repeated enough times to run for a second or two.
   - Run it twice in one program: once on the shuffled array, once after `qsort`/`std::sort` (time only the summing loop, never the sort).
   - Print both times and the sums (print the sums — otherwise the compiler may delete your loop; compile with `-O2`).
2. Add Loop B, the branchless version (`sum += data[i] & -(long)(data[i] >= 128);` or a ternary), and time it on *both* sorted and unsorted data.
3. Record a 2x2 results table in `speculation-lab/RESULTS.md`: {branchy, branchless} × {unsorted, sorted}, with your machine's actual numbers. Predict the ordering *before* you run it, write the prediction down, then compare.
4. If you have Linux or WSL, rerun under `perf stat -e branches,branch-misses` and add the branch-miss percentages for the branchy-unsorted vs. branchy-sorted runs to the table. Watching the miss rate collapse after sorting is the proof of mechanism, not just of effect.
5. Bonus prefetcher probe: time summing the same total bytes via (a) sequential array scan, (b) the same array visited through a randomly-shuffled index permutation. Same lines touched, same miss *count* in the limit — the gap you measure is prefetching plus memory-level parallelism at work. Add it to `RESULTS.md` with one sentence of interpretation.

The artifact is done when `RESULTS.md` contains your predictions, your measured table, and a three-sentence explanation of each gap in your own words.

> **Common misconception:** "The compiler and CPU handle all this — sorted vs. unsorted can't matter because the instructions are identical." That's precisely backwards: the instructions being identical is *why* the demonstration is so damning. The dynamic behavior of the predictor — a runtime property of the *data* — is the entire difference. No optimizer pass can make a statistically random branch predictable; it can only remove the branch (if-conversion), and compilers are conservative about doing so because branchless loses on predictable data.

## Pitfalls

- **Going branchless everywhere.** The predictor handles 95%+ of real branches essentially for free. Blanket branchless rewrites make code unreadable and frequently *slower* (you always pay both sides). Only the measured, hot, near-50/50 branches deserve the treatment.
- **Benchmarking the trained predictor.** Microbenchmarks that loop over the same small input thousands of times let the predictor memorize patterns it could never learn in production (modern history-based predictors can memorize surprisingly long sequences). Use realistic data sizes and distributions, or your "predictable" branch is an artifact of the harness.
- **Sorting as a cure rather than a diagnosis.** The sorted-array demo shows the *mechanism*; it does not mean pre-sorting is a sensible optimization. Sorting costs more than the branch misses it saves unless the data is reused many times or needed sorted anyway.
- **Sprinkling software prefetches by intuition.** Untimed prefetch hints are somewhere between no-ops and pessimizations: too early and the line is evicted before use, too late and it hides nothing, and every one of them spends bandwidth. Hardware already covers strides; measure before and after, and expect to delete most of them.
- **Blaming the cache for a branch problem (and vice versa).** Both failure modes present identically as "loop is mysteriously slow." Counters disambiguate in thirty seconds; guessing wastes afternoons. High `branch-misses` with low `cache-misses` is a predictor story; the reverse is a locality story; both together usually means pointer-chasing branchy node code — the classic naive tree walk.
- **Forgetting that `__builtin_expect` is a layout hint, not a predictor command.** It tells the compiler which path to keep hot and fall-through; it does not "set" the dynamic predictor. Mis-marking a hot path `unlikely` moves it out of line and hurts the instruction cache.
- **Writing branchless code with side effects.** You cannot predicate a store, an allocation, or a function call by computing "both sides" — the untaken side of a real branch never happens, but in branchless code both sides *always* happen. Predication is for pure value selection.

## Terms used

- **Speculative execution** — executing instructions before knowing they're needed (past unresolved branches), discarding the work if the guess was wrong.
- **Hardware prefetcher** — CPU unit that detects patterns in the address stream and fetches cache lines before the program demands them.
- **Stride** — the constant byte distance between consecutive accesses; what stride prefetchers detect.
- **Software prefetch** — explicit instruction/intrinsic (`__builtin_prefetch`, `_mm_prefetch`) hinting the CPU to load an address early.
- **Dependent load chain** — sequence where each load's address comes from the previous load's result (pointer chasing); serializes memory latency and blinds prefetchers.
- **Memory-level parallelism (MLP)** — having multiple cache misses in flight simultaneously so their latencies overlap.
- **Branch predictor** — CPU unit that guesses conditional-branch outcomes from recorded history.
- **Branch target buffer (BTB)** — cache mapping branch instruction addresses to their predicted target addresses.
- **Two-bit saturating counter** — four-state per-branch predictor requiring two consecutive contrary outcomes to flip a strong prediction.
- **TAGE** — "TAgged GEometric" predictor family (Seznec & Michaud) matching branch history at multiple lengths; the basis of state-of-the-art predictors.
- **Pipeline flush (mispredict penalty)** — discarding all speculative work after a wrong branch guess and refilling the pipeline from the correct path.
- **Predication / branchless code** — replacing control flow with value selection (`CMOV`, masks, blends) so no prediction is needed.
- **If-conversion** — compiler transformation of a branch into predicated/branchless code.
- **Profile-guided optimization (PGO)** — compiling with real execution statistics so the compiler knows actual branch probabilities and hot paths.

## Going deeper

- **Ulrich Drepper, *What Every Programmer Should Know About Memory* (2007)** — Section 6.3 covers prefetching (hardware and software) with the tradeoffs treated honestly; the canonical free reference for this guide.
- **Hennessy & Patterson, *Computer Architecture: A Quantitative Approach*** — the textbook treatment of pipelining, branch prediction (two-bit counters through correlating and tournament predictors), and speculation; the place to see *why* the pipeline depth makes prediction mandatory.
- **Agner Fog, *The Microarchitecture of Intel, AMD and VIA CPUs*** (free, continuously updated at agner.org) — per-core measured detail on predictor behavior and mispredict penalties; the reference practitioners actually consult for real numbers.
- **André Seznec & Pierre Michaud, "A case for (partially) TAgged GEometric history length branch prediction" (JILP, 2006)** — the TAGE paper, if you want to see what modern predictors actually do.
- **Tso-Yu Yeh & Yale Patt, "Two-Level Adaptive Training Branch Prediction" (MICRO 1991)** — the paper that introduced history-correlated prediction.
- **Stack Overflow: "Why is processing a sorted array faster than processing an unsorted array?"** — the famous question; the top answer is one of the best short explanations of branch prediction ever written.
- **Intel 64 and IA-32 Architectures Optimization Reference Manual** — documents the actual prefetchers (DCU, streamer) and their limits, including page-boundary behavior.
- **Kocher et al., "Spectre Attacks: Exploiting Speculative Execution" (2018)** — for how deep the speculation rabbit hole goes.

## Check yourself

1. Why does a linked-list traversal defeat the prefetcher in a way that goes beyond "the nodes are scattered"? Name the two distinct costs.
2. A colleague's loop over random bytes runs 4x faster after sorting the input, with identical instructions. Explain the mechanism, and explain why "always sort first" is the wrong lesson to draw.
3. When does a branchless (predicated) rewrite make code *slower* than the branchy version? Give the two main conditions.
4. You suspect a hot loop is bottlenecked on speculation failures but aren't sure whether it's the prefetcher or the predictor. What do you measure, and what result implicates which machine?
5. Why can't `__builtin_expect(x, 1)` fix a branch that's genuinely 50/50 at runtime?

<details><summary>Answers</summary>

1. First, the address of each node is stored inside the previous node, so the address stream has no detectable pattern — the prefetcher has nothing to bet on. Second, each load *depends* on the previous load's result, so the misses cannot overlap: memory-level parallelism drops to one, and the loop pays full memory latency serially per node. An array with the same miss count would overlap those misses and let the prefetcher run ahead.

2. Unsorted, the `if (data[i] >= 128)` branch is a statistical coin flip, so the predictor mispredicts about half the iterations and each miss flushes the pipeline (roughly 15-20 cycles of lost work on modern desktop cores). Sorted, the branch becomes two long homogeneous runs — near-perfect prediction with essentially one miss at the boundary. The wrong lesson: sorting costs O(n log n) and usually exceeds the savings; the right lesson is that branch *predictability* is a first-class performance property, and the usual fixes are branchless selection or restructuring data so the branch becomes skewed.

3. (a) When the branch is actually predictable (skewed or patterned), the predictor makes it nearly free while the branchless version always pays for computing both sides; (b) when one side is expensive or has effects — extra loads, stores, calls — that a taken branch would have skipped entirely but predication forces to always execute.

4. Run the loop under hardware counters, e.g. `perf stat -e branches,branch-misses,cache-references,cache-misses`. A high branch-miss rate with modest cache misses implicates the predictor; heavy cache misses with a low branch-miss rate implicate locality/prefetching; both high together suggests branchy pointer-chasing structures.

5. `__builtin_expect` is a compile-time layout hint: it tells the compiler which path to make the dense fall-through path and which to move out of line. The dynamic predictor learns from actual runtime outcomes, and no amount of hinting makes a statistically random outcome learnable — the only escapes are removing the branch (predication/SIMD) or changing the data so the outcome is no longer random.

</details>

## TL;DR

- The CPU hides memory and pipeline latency by *gambling*: prefetchers bet on the next address, branch predictors bet on the next decision. Both feed exclusively on patterns.
- Prefetchers handle sequential and constant-stride access superbly, turning latency-bound loops into bandwidth-bound ones; they are defeated by pointer chasing, random access, and page-hopping strides.
- Pointer chasing is doubly cursed: no pattern for the prefetcher *and* dependent loads that serialize misses (zero memory-level parallelism).
- Every branch is predicted; a wrong guess flushes the pipeline at a cost of roughly 15-20 cycles of work on modern desktop cores. Predictable branches (loops, skewed, correlated) are nearly free.
- The sorted-array effect: identical code runs several times faster on sorted input purely because the data-dependent branch becomes predictable. Mechanism lesson, not a "sort everything" prescription.
- The only unfixable branch is a genuinely random one — remove it with branchless selection (CMOV, masks, SIMD blends) but only where measured, because branchless always pays for both sides.
- `__builtin_expect`/`likely()` shapes code layout, not the dynamic predictor.
- Software prefetch is a last resort for computable-but-irregular addresses; measure or don't bother.
- Diagnose with counters (`perf stat`: branch-misses vs. cache-misses) before touching code — the two failure modes look identical from the outside.
- Unifying rung principle: the hierarchy sets memory's prices; *predictability* decides how many of those prices you actually pay.
