# Inside the Cache
> How the cache decides where a line lives, which line dies, and why some "innocent" strides make a fast cache behave like it barely exists.

**Tier:** 5/10 - Inside the Cache | **Lesson handle:** `inside-the-cache`

So far you've treated the cache as a magic box: bring in a 64-byte line, keep it warm, win. This lesson opens the box. Once you see the mapping machinery — where a line is *allowed* to live, and what has to be thrown out to make room — a whole family of previously spooky slowdowns becomes mechanical and predictable: why a benchmark falls off a cliff at exactly a power-of-two stride, why "my data fits in cache" isn't the same as "my data stays in cache," and why writes have their own separate set of rules.

## Intuition

Picture a parking garage for cache lines.

- A **direct-mapped** cache is a garage where your license plate determines your spot. Plate ending in 42? You park in spot 42. Period. If someone else with a plate ending in 42 shows up, they don't circle the garage looking for another space — they tow *your* car out first, even if the rest of the garage is empty. Fast to find your car (look in exactly one spot), but two commuters with clashing plates can spend all day towing each other while 90% of the garage sits vacant.
- A **fully associative** cache is a valet garage: any car can go in any spot. Nobody ever gets towed while empty spots exist. But the valet has to check *every* ticket to find your car, which gets slow and expensive as the garage grows.
- A **set-associative** cache is the compromise every real CPU uses: your plate determines your *floor* (the set), and on that floor there are, say, 8 spots (the ways). You can park in any of the 8. Finding your car means checking 8 tickets, not thousands. Towing only happens when your floor is full — and the attendant tries to tow whichever car on that floor has sat unused the longest.

Hold onto the towing image. Every "mysterious" conflict-miss pathology in this lesson is just a lot of cars with clashing plates fighting over one floor of a mostly empty garage.

## What's actually happening

### How an address becomes a cache location

A cache doesn't look things up by "variable name" — it carves the memory address into three fields. For a cache with 64-byte lines:

- **Offset** (low bits): which byte within the 64-byte line. 64 = 2⁶, so the bottom 6 bits.
- **Index** (middle bits): which *set* the line must go into. A cache with S sets uses the next log₂(S) bits.
- **Tag** (all remaining high bits): stored alongside the line so the cache can tell *which* of the many addresses that map to this set is actually present.

A lookup is: use the index bits to select a set, then compare the tag against the tag of every line currently in that set (all the ways, in parallel, in hardware). Tag matches and the line is valid → **hit**. No match → **miss**, go to the next level, and when the line arrives, install it in this set — evicting something if the set is full.

```mermaid
flowchart TD
    A["Memory address"] --> B["Split: tag | index | offset"]
    B --> C["Index bits select ONE set"]
    C --> D{"Compare tag against\nevery way in that set\n(in parallel)"}
    D -- "match + valid" --> E["HIT: offset picks the byte\nwithin the 64B line"]
    D -- "no match" --> F["MISS: fetch line from\nnext level (L2/L3/DRAM)"]
    F --> G{"Set full?"}
    G -- "no" --> H["Install line in a free way"]
    G -- "yes" --> I["Evict a victim (≈LRU),\nwrite it back if dirty,\nthen install new line"]
    I --> H
```

**Every lookup is a two-step: index bits pick exactly one set, then tags disambiguate among the few ways in it — misses that land in a full set force an eviction.**

Note what this design implies: an address can *only ever* live in the one set its index bits name. The cache never "searches elsewhere." That single fact is the root of everything else in this lesson.

### The associativity spectrum

**Direct-mapped (1-way):** each set holds exactly one line. Simplest and fastest hardware — one tag compare per lookup — but any two addresses sharing index bits evict each other on every alternation, no matter how empty the rest of the cache is. This pathological alternation is called **thrashing**.

**Fully associative:** one giant set; a line can live anywhere. No conflict evictions at all, but every lookup must compare against every tag. Practical only for tiny structures — TLBs (lesson 7's subject) are the classic example, because they hold on the order of tens to a couple thousand entries, not tens of thousands of lines.

**N-way set-associative:** the cache is divided into sets of N lines. Real CPU caches live here. L1 data caches on mainstream x86 parts have typically been 8-way or more in recent generations; outer levels (L2, L3) usually have higher associativity still. (Exact sizes and way counts vary by microarchitecture — check your CPU's documentation rather than memorizing one vendor's numbers.) The engineering logic: going from 1-way to 2-way removes most thrashing; each further doubling of ways helps less and costs more in comparator hardware, power, and potentially latency. Hennessy & Patterson summarize decades of measurement in rules of thumb like: a direct-mapped cache of size N has roughly the miss rate of a 2-way cache of size N/2. Associativity buys you *effective* capacity by reducing self-inflicted evictions.

| | Direct-mapped | N-way set-associative | Fully associative |
|---|---|---|---|
| Places a line can live | exactly 1 | N | anywhere |
| Tag compares per lookup | 1 | N (parallel) | all lines |
| Conflict misses | worst | rare for modest N | none |
| Hardware cost / latency | cheapest, fastest | moderate | expensive; tiny structures only |
| Where you meet it | teaching examples, some simple embedded caches | virtually all CPU L1/L2/L3 | TLBs, small victim buffers |

**The table is the tradeoff: associativity trades comparator hardware for freedom of placement, and real caches sit in the middle.**

### Eviction: who gets towed

When a miss lands in a full set, the cache must pick a victim. The ideal is Belady's OPT — evict the line whose next use is furthest in the future — but that requires knowing the future, so it exists only as a yardstick in simulators. The practical policy is **LRU** (least recently used): evict the way that has gone longest without being touched, on the bet that temporal locality (lesson 3) makes the recent past a decent predictor.

Two honest footnotes on LRU:

1. **Real hardware approximates it.** Exact LRU needs to maintain a full ordering of N ways per set, which gets expensive as N grows. Real caches use **pseudo-LRU** schemes (e.g., a small tree of bits per set that tracks "which half was touched more recently") that pick a *probably*-old victim with far less bookkeeping. Modern last-level caches use more exotic adaptive policies still. The mental model "roughly LRU per set" is what you should carry; the exact bits are the microarchitect's problem.
2. **LRU has a famous worst case.** Loop repeatedly over a working set just *slightly* bigger than what a set can hold and LRU evicts each line just before you come back to it — a 100% miss rate on data that *almost* fits. This is the scan/looping pathology, and it's part of why last-level caches deviate from pure LRU. For you the takeaway is sharper: "fits in cache" is a cliff, not a slope, and the cliff edge is a bit earlier than the raw byte count suggests because sets fill unevenly.

### The three C's: a taxonomy of misses

When a load misses, it's worth asking *which kind* of miss it was, because each kind has a different fix. The classic taxonomy — the **three C's**, due to Mark Hill's dissertation work and popularized by Hennessy & Patterson — classifies every miss:

- **Compulsory (cold) misses:** the first-ever touch of a line. No cache of any size or shape avoids these; the line has simply never been loaded. Mitigations: fetch fewer lines total (denser data, lesson 9), or hide the latency with prefetching (lesson 6).
- **Capacity misses:** the working set is bigger than the cache, so lines get evicted before reuse *even in a fully associative cache*. Mitigations: shrink the working set, or restructure the computation so you finish with a chunk of data before moving on — this is exactly what loop tiling (lesson 4) does.
- **Conflict misses:** the line was evicted *not* because the cache was full overall, but because too many active addresses mapped to the same set. These are the misses a fully associative cache of the same size would not have had. Mitigations: this lesson's specialty — break up the power-of-two address alignment causing the pileup.

The diagnostic question that separates them: *would a bigger cache have helped? would a more associative cache of the same size have helped?* Bigger-helps → capacity. Same-size-but-associative-helps → conflict. Nothing-helps-first-touch → compulsory.

```mermaid
flowchart TD
    M["A load missed. Why?"] --> Q1{"First time this line\nwas ever touched?"}
    Q1 -- yes --> C1["COMPULSORY miss\nFix: denser data, prefetching"]
    Q1 -- no --> Q2{"Would it have hit in a\nfully associative cache\nof the same size?"}
    Q2 -- no --> C2["CAPACITY miss\nWorking set > cache\nFix: tile / shrink / split hot-cold"]
    Q2 -- yes --> C3["CONFLICT miss\nToo many lines in one set\nFix: break the power-of-two\nstride or alignment"]
```

**Classify the miss before choosing the fix — tiling cures capacity misses but does nothing for conflict misses, and vice versa.**

(A fourth C — **coherence** misses, caused by other cores invalidating your lines — joins the taxonomy in multicore systems. That's lesson 8's subject; park it for now.)

### Writes: the other half of the traffic

Everything so far described reads. Writes force two extra design decisions, and both leak into performance you can observe.

**Decision 1 — when does a modified line reach memory?**

- **Write-through:** every store updates the cache *and* pushes down to the next level immediately. Simple, and memory is always current — but every store costs downstream bandwidth, so write-through designs pair with write buffers to avoid stalling.
- **Write-back:** stores update only the cache line and set a **dirty bit**. The modification reaches the next level only when the line is eventually evicted (the eviction then includes a "write back the dirty line" step — that's the extra work in the flowchart above). This coalesces many stores to the same line into one downstream write, which is why write-back is the standard choice for CPU data caches. The cost: eviction of dirty lines is more expensive than eviction of clean ones, and "who has the current copy of this line" becomes a real question — the seed of the coherence machinery in lesson 8.

**Decision 2 — what happens on a store that misses?**

- **Write-allocate:** fetch the line into the cache first, then modify it. Pairs naturally with write-back. The startling consequence: *a write miss causes a read from memory.* Storing one byte to a cold line pulls the whole 64-byte line up the hierarchy first, because the cache can only hold whole lines and must merge your byte into the rest.
- **No-write-allocate:** send the store downstream without caching the line. Pairs naturally with write-through.

Most general-purpose CPU caches you'll program against are write-back + write-allocate. The practical wrinkle worth knowing: for large streaming writes (memset-style fills of buffers you won't read soon), the read-for-ownership traffic of write-allocate is pure waste, which is why ISAs offer **non-temporal stores** that bypass the cache — Drepper's memory paper covers these at length, and lesson 9 returns to when they're justified.

### The power-of-two-stride conflict cliff

Now the star pathology — the one that makes conflict misses concrete.

Recall the address split: for a cache with 64-byte lines and S sets, the set index is bits [6, 6+log₂S) of the address. Two addresses that differ *only* in bits above the index field land in **the same set**. And addresses differ only in high bits exactly when they're separated by a multiple of (line size × number of sets) — the cache's **way span**: the stretch of addresses that cycles through every set exactly once.

So consider walking memory with a large power-of-two stride — the canonical case being a column walk of a matrix whose row length in bytes is a power of two (lesson 4 met this trap from the stride side; here's its mapping-side explanation). If your stride is a multiple of the way span, then *every single element you touch maps to the same set*. Your entire multi-kilobyte cache collapses, for this access pattern, to N lines — the associativity of one set. Touch more than N such elements before reusing any and every access is a conflict miss, while the other S−1 sets sit idle. The garage is empty; everyone is fighting over one floor.

This produces one of the most recognizable shapes in systems benchmarking: plot time-per-element against stride, and instead of degrading smoothly, performance falls off a **cliff** at specific power-of-two strides, often recovering if you nudge the stride by one cache line. Programmers meet the cliff in the wild as:

- Matrices or images with power-of-two row pitch (512, 1024, 2048 elements) traversed column-wise.
- Arrays of structs where the struct size is a power of two and only one hot field is touched.
- Multiple large power-of-two-sized buffers allocated at aligned addresses, accessed in lockstep (buffer A[i], B[i], C[i] can all collide if the allocator hands back same-alignment blocks).
- Hash tables or slab allocators that place same-class objects at power-of-two spacing.

The fixes are all shape-changes to the address stream, and they're delightfully cheap:

- **Pad the row / pitch.** Make the row length 1024 + a-few elements instead of 1024. Consecutive rows now land in different sets. Graphics and HPC code has done this for decades (image libraries call the padded row length "pitch" or "stride" precisely so it can differ from width).
- **Offset the buffers.** Stagger the starting addresses of lockstep-accessed arrays by a line or a few lines each.
- **Change the traversal** so you don't take the giant stride at all (loop interchange, tiling — lesson 4's tools; note that tiling fixes the *capacity* component of a bad traversal, while padding fixes the *conflict* component — a really bad matrix loop needs both diagnoses).

> **Common misconception:** "My working set is smaller than my cache, so it fits, so I'm getting hits." Fitting *in bytes* is necessary but not sufficient — the data must also spread across sets. A working set a fraction of the cache's size can still miss constantly if its addresses collide in a handful of sets. Conversely, people burn days "optimizing memory usage" of a workload whose misses were conflict misses all along, where a one-line padding change was the whole fix. Capacity and conflict are different diseases; measure before treating.

One more honest wrinkle before the cliff story feels *too* clean: some modern L1 designs are more forgiving of exact-page-multiple strides than the textbook model predicts, because of how they overlap indexing with virtual-memory translation, and hardware prefetchers (lesson 6) can partially paper over regular strides. The cliff is real and reproducible — Drepper's paper and every architecture textbook demonstrate it — but its exact location and depth vary by microarchitecture. Which is precisely why the workflow below says *measure on your machine* rather than compute from specs alone.

### Why this level of detail earns its keep

You will almost never choose a cache's associativity — the hardware vendor did. So why learn the machinery? Because it converts three classes of production mystery into ten-minute diagnoses:

1. "This benchmark is 10x slower at size 1024 than at 1000 and 1048" → conflict cliff; pad.
2. "I halved my data structure size and misses barely moved" → they were conflict or compulsory misses, not capacity; resize was the wrong lever.
3. "Writes to this cold buffer are inexplicably generating *read* memory traffic" → write-allocate; consider non-temporal stores or restructure.

And it sets up the next lessons: pseudo-LRU and set indexing are what hardware prefetchers navigate around (lesson 6), the index/tag split reappears in the TLB (lesson 7), and the dirty bit is the opening move of cache coherence (lesson 8).

## The workflow (copy this)

When you suspect cache misses are the problem, run this diagnosis before touching code:

1. **Get your cache geometry.** Linux: `lscpu` for sizes; `lstopo` (hwloc) for the full picture; `/sys/devices/system/cpu/cpu0/cache/index*/` exposes `size`, `ways_of_associativity`, `number_of_sets`, and `coherency_line_size` per level. Windows: `Get-CimInstance Win32_CacheMemory`, or CPU-Z / the vendor's spec page. Write down, for L1d and L2: size, ways, sets, line size.
2. **Compute the way span** = line size × number of sets (equivalently, cache size ÷ ways). Any stride that's a multiple of this is a same-set stride for that cache level. Flag every power-of-two dimension, struct size, and buffer alignment in your hot path against this number.
3. **Estimate the hot working set** of the loop under suspicion: bytes actually touched between reuses (not the size of the allocation — the size of what's *live* in the reuse window).
4. **Classify with the three C's decision tree.** Working set clearly bigger than the cache level in question → treat as capacity (tile, shrink, hot/cold split — lessons 4 and 9). Working set fits but strides/alignments hit the way-span multiples → treat as conflict (pad, offset, re-traverse). First-touch-dominated (streaming, startup) → compulsory (densify, prefetch — lesson 6).
5. **Confirm with counters, not vibes.** `perf stat -e L1-dcache-load-misses,LLC-load-misses ./prog` on Linux (VTune or AMD uProf on Windows). For a suspected conflict problem, the signature is: misses collapse when you pad by one line, while total bytes touched barely changed. For capacity, the signature is: misses scale with working-set size and padding does nothing.
6. **Apply the matched fix, re-measure, and keep the counter diff** as the evidence trail. If the fix that "should" work doesn't move the counters, your classification was wrong — go back to step 4, don't stack more fixes.

For write-heavy paths, add: check whether the destination is read afterward. Written-then-read-soon → normal cached stores are right. Written-once-streamed-out → investigate non-temporal stores / the equivalent in your language's runtime, and confirm with a memory-bandwidth counter that read-for-ownership traffic disappeared.

## Produce the artifact

**Build the conflict cliff on your own machine, then fix it with padding.** This is the single most convincing artifact in the whole guide, because the "fix" changes almost nothing about the program *except* the address arithmetic.

1. **Record your geometry** (workflow step 1) at the top of a short notes file: L1d size, ways, sets, line size, and the computed way span.
2. **Write the probe** (C, C++, Rust, or Zig — anything without a bounds-checking or GC layer muddying the timing): allocate a 2-D array of floats as one flat buffer, dimensions R rows × C columns, laid out row-major with an adjustable **pitch** P ≥ C (elements between row starts — this is the knob). Time this loop: for each column j, for each row i, sum `a[i*P + j]` — a column-major walk, deliberately stride-P.
3. **Run the sweep:** fix R and C so the touched data is a few times larger than L1d but comfortably smaller than L3. Time the loop for P = C (a power of two, e.g. 1024) and P = C+16 (one 64-byte line of padding, for 4-byte floats). Repeat each measurement several times, take the median, and touch the buffer once before timing to exclude page-fault noise.
4. **Capture counters** for both runs: `perf stat -e L1-dcache-loads,L1-dcache-load-misses` (or your platform's equivalent).
5. **Write the artifact:** a half-page note containing (a) your machine's geometry and way span, (b) the timing and miss-rate table for padded vs. unpadded, (c) two sentences explaining the result *in terms of sets*: with P a multiple of the way span, every row's element in column j shares one set, so at most `ways` rows coexist; with P offset by a line, consecutive rows walk different sets. (d) One sentence on anything that *didn't* match the textbook prediction, with your best hypothesis (prefetcher? L2 catching what L1 dropped? measure again at a stride that's a way-span multiple for L2).

You have produced the rung's proof: a measured, explained, and *repaired* conflict-miss pathology, with the mapping arithmetic shown. Predict the cliff's location from your own cache's geometry *before* running the sweep — a correct prediction is the real test that you've internalized index-bit thinking, and a wrong one is even more instructive.

## Pitfalls

- **Treating conflict misses as capacity misses.** The #1 wasted effort at this level: shrinking data, upgrading hardware, or agonizing over "cache size" when the working set fit fine and a padding one-liner was the fix. If halving the data doesn't halve the misses, stop and reclassify.
- **Benchmarking only power-of-two sizes.** Benchmark suites love 512/1024/4096 because they're tidy — which means they preferentially sit *on* the conflict cliff and misrepresent typical performance in both directions. Always sweep a few off-power-of-two sizes.
- **Forgetting that "fits in cache" is per-set, not just total bytes** — and that associativity is per *level*. A stride can be harmless in your 8-way L1 and pathological in some other structure (or vice versa). Compute the way span per level.
- **Ignoring write-allocate on streaming writes.** A "write-only" loop that generates massive *read* bandwidth is the tell. Don't hand-wave it as "memory is slow" — it's a specific, fixable mechanism.
- **Padding by less than a cache line.** Padding a row by 4 bytes changes the offset bits, not the index bits — same sets, same collisions. Pad in whole lines (and when fighting L2/L3 or 4 KB-aliasing effects, consider padding by a line *plus* ensuring the pitch isn't a multiple of the page size).
- **Assuming exact LRU.** Pseudo-LRU can evict a recently used line occasionally; adaptive LLC policies deliberately deviate from LRU. Don't build a mental model (or a software cache-simulation) that assumes perfect per-set recency ordering explains every last miss.
- **Extrapolating one microarchitecture to all.** Way counts, set counts, indexing details, and replacement policies differ across vendors and generations. The *method* (compute way span, sweep strides, read counters) transfers; the specific numbers don't.

## Terms used

- **Set:** a group of cache line slots that a given address range maps into; the index bits select exactly one.
- **Way:** one line slot within a set; an N-way cache has N slots per set.
- **Tag:** the high address bits stored with a line so the cache can tell which address it holds.
- **Index / offset bits:** address bits selecting the set / the byte within the line, respectively.
- **Direct-mapped:** 1-way; each address has exactly one legal slot.
- **Fully associative:** one set; any line can occupy any slot.
- **Thrashing:** repeated mutual eviction between lines contending for the same set (or cache).
- **Eviction / victim:** removal of a line to make room; the line chosen for removal.
- **LRU / pseudo-LRU:** evict the least-recently-used way / a cheap hardware approximation of that.
- **Belady's OPT:** the unimplementable ideal policy — evict the line reused furthest in the future.
- **Three C's:** compulsory (first touch), capacity (working set too big even fully associative), conflict (set collisions) — the standard miss taxonomy.
- **Write-through / write-back:** store to next level immediately / only on eviction of the dirty line.
- **Dirty bit:** per-line flag meaning "modified since fetched; must be written back."
- **Write-allocate:** on a store miss, fetch the line into the cache before modifying it.
- **Non-temporal store:** a store instruction that bypasses the cache for write-once streaming data.
- **Way span:** line size × number of sets; the address distance at which the set index repeats.
- **Pitch (padding):** the allocated distance between row starts, deliberately made larger than the row's data to break set alignment.

## Going deeper

- **Ulrich Drepper, "What Every Programmer Should Know About Memory" (2007), §3** — the cache-internals section: associativity, write policies, and measured stride/size sweeps showing exactly the cliffs this lesson describes. The canonical practitioner treatment.
- **Hennessy & Patterson, *Computer Architecture: A Quantitative Approach*** — the memory-hierarchy appendix/chapter: the three C's data, associativity rules of thumb, write-policy tradeoffs, and the cache-optimization catalog. The canonical academic treatment.
- **Mark Hill, "Aspects of Cache Memory and Instruction Buffer Performance" (PhD dissertation, UC Berkeley, 1987)** — origin of the three C's classification and the associated direct-mapped-vs-associative analysis.
- **Patterson & Hennessy, *Computer Organization and Design*** — gentler on-ramp to the same material if *A Quantitative Approach* is too dense a first pass.
- **Agner Fog's microarchitecture manuals (agner.org)** — per-microarchitecture cache organization details for x86, kept current; where to check what *your* CPU actually does.
- **Brendan Gregg, *Systems Performance*** — the observability side: using hardware counters to attribute misses in production systems (previewing lesson 10).

## Check yourself

1. An address arrives at a 64-byte-line, 8-way set-associative cache with 64 sets. Which bits pick the set, which pick the byte, and what is stored to disambiguate — and in how many places could this line legally reside?
2. A colleague's loop misses constantly even though its working set is one quarter of L1d. What class of miss do you suspect, what address-pattern property almost certainly causes it, and what's the cheapest fix?
3. State the three C's and, for each, the question you'd ask (in terms of hypothetical bigger or more-associative caches) to identify it — plus one mitigation each.
4. Why does a write-back, write-allocate cache turn a store to a cold line into a memory *read*? When is that behavior wasteful, and what mechanism exists to avoid it?
5. Why does padding a 1024-element float row by 16 elements (one 64-byte line) break a column-walk conflict pathology, while padding by one element (4 bytes) does not?

<details><summary>Answers</summary>

1. Bottom 6 bits (2⁶ = 64) are the byte offset; the next 6 bits (2⁶ = 64 sets) are the set index; all remaining high bits are the tag, stored with the line for comparison. The line can reside in exactly 8 places: any of the 8 ways of its single, index-selected set.
2. Conflict misses. The hot addresses are almost certainly separated by a multiple of the cache's way span (line size × sets) — typically a power-of-two stride, pitch, or buffer alignment — so they pile into a handful of sets and exceed the associativity there while other sets sit empty. Cheapest fix: pad the pitch or offset the buffers by at least one cache line so consecutive elements walk different sets.
3. Compulsory: first-ever touch of a line — no cache configuration avoids it; mitigate with denser layouts or prefetching. Capacity: would still miss in a fully associative cache of the same size because the reuse window's working set exceeds capacity; mitigate by tiling/shrinking the working set. Conflict: would have hit in a same-size fully associative cache — the eviction was due to set collisions; mitigate by breaking the power-of-two alignment (padding, offsets, changed traversal).
4. The cache holds only whole lines, so before your store can be merged in, the missing 64-byte line must be fetched (write-allocate) so its untouched bytes are correct; the modification then sits in cache under a dirty bit until eviction (write-back). It's wasteful for write-once streaming (large fills you won't read soon) — you pay read bandwidth for data you're about to fully overwrite. Non-temporal (streaming) stores bypass the cache to avoid it.
5. With 4-byte floats and 64-byte lines, one element of padding only changes the low (offset) bits of successive rows' addresses — they still share set indexes and still collide. Sixteen elements = 64 bytes = one full line shifts each successive row's addresses into the next set, spreading the column walk across many sets instead of stacking it in one.

</details>

## TL;DR

- An address is split tag | index | offset: index bits pick exactly one set, tags disambiguate among that set's N ways, offset picks the byte — a line can *only* live in its indexed set.
- Direct-mapped = 1 way (cheap, thrash-prone); fully associative = anywhere (expensive, TLB-sized only); real caches are N-way set-associative, the tradeoff point.
- Eviction is approximately LRU per set (pseudo-LRU in real hardware); "almost fits" working sets are LRU's worst case — fitting in cache is a cliff, not a slope.
- Every miss is one of the three C's: compulsory (first touch → densify/prefetch), capacity (too big even fully associative → tile/shrink), conflict (set collisions → pad/offset). Classify before fixing.
- Write-back + write-allocate is the norm: stores dirty the line, dirty lines cost extra at eviction, and a store *miss* triggers a line *read* — use non-temporal stores for write-once streams.
- The way span (line size × sets) is the magic distance: strides that are multiples of it stack everything into one set, collapsing the cache to N lines — the power-of-two conflict cliff.
- Fix the cliff by padding the pitch by ≥ one cache line, offsetting lockstep buffers, or changing the traversal; padding less than a line changes nothing.
- Verify with hardware counters: conflict signature = padding collapses misses; capacity signature = misses track working-set size and padding is inert.
- Numbers (ways, sets, policies) vary per CPU — the method (compute way span, sweep strides, read counters) is what transfers.
