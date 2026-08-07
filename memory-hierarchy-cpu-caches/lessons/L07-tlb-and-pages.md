# TLB and Virtual Memory
> Every address your program touches is a lie that must be translated — and the TLB is the cache that makes the lie affordable.

**Tier:** 7/10 - Pages and the TLB | **Lesson handle:** `tlb-and-pages`

## Intuition

Imagine you work in a company where nobody uses real street addresses. Every document says things like "Building 7, per the facilities ledger." To actually visit Building 7, you must walk to the facilities office, look up "Building 7" in a ledger, which points you to a second ledger, which points to a third, which finally gives you the street address. Four ledger lookups before you can even *start* your trip.

You would go insane doing this for every errand. So you do what any sane person does: you keep a sticky note on your monitor with the twenty or so buildings you visit constantly, already resolved to street addresses. Most trips, you glance at the sticky note and go. Only when you visit somewhere new do you pay the four-ledger tax.

That sticky note is the **TLB** — the Translation Lookaside Buffer. The ledgers are the **page table**. And the punchline of this lesson is that the sticky note is *small*. It covers a surprisingly modest amount of memory, and when your working set outgrows it, you start paying the ledger tax on memory accesses that you thought were cheap — accesses that hit in L1 or L2 cache can still stall on *translation*. Your data cache can be doing everything right while the TLB quietly bleeds you.

Up to now in this guide, we've treated an address as a thing the CPU simply *has*. Rung 7 removes that simplification: the addresses your program uses are virtual, every single load and store requires a translation before the cache hierarchy can even be consulted properly, and that translation has its own cache, its own misses, and its own miss penalty.

## What's actually happening

### Virtual addresses: the pervasive indirection

Every mainstream OS gives each process its own **virtual address space**. The pointer `0x7ffe1234a000` in your process and the same pointer value in another process refer to completely different physical memory (or to nothing at all). This indirection buys three enormous things:

- **Isolation** — process A physically cannot name process B's memory, because no translation exists for it.
- **Illusion of abundance** — each process sees a huge flat address space regardless of how much RAM exists or how fragmented it is.
- **Flexibility** — the OS can move pages, share them between processes (shared libraries, copy-on-write after `fork`), swap them to disk, or map files into memory, all without the program noticing.

The cost is that *every* memory access — every load, every store, every instruction fetch — needs its virtual address translated to a physical one. There is no opting out. The hardware unit that does this is the **MMU** (memory management unit), and the data structure it consults is the page table.

### Pages: translation is done in chunks

Translating individual bytes would require a mapping entry per byte, which is absurd. Instead, memory is divided into fixed-size **pages** — on x86-64 and most Linux/Windows configurations, 4 KiB (some ARM systems use 16 KiB or 64 KiB base pages; Apple Silicon uses 16 KiB). A virtual address splits into two parts:

- the **virtual page number** (the high bits) — this is what gets translated
- the **page offset** (the low bits — 12 bits for a 4 KiB page) — this passes through unchanged

Translation maps virtual page number → **physical frame number**, then the offset is glued back on. One mapping entry covers 4 KiB of memory, which is what makes the bookkeeping tractable.

Notice the structural echo of the cache line from rung 3: just as the cache line is the atomic unit of data traffic, the page is the atomic unit of *translation and protection*. Each page table entry also carries permission bits (readable, writable, executable), a dirty bit, an accessed bit — this is where segfaults, copy-on-write, and mprotect actually live.

### The page table: a radix tree, not a flat array

A naive flat table for a 48-bit address space at 4 KiB granularity would need billions of entries per process — dead on arrival. So real page tables are **multi-level radix trees**. On x86-64 with the classic 48-bit virtual addressing, the virtual page number is chopped into four 9-bit indexes, each selecting an entry in a 512-entry table, each table exactly one 4 KiB page itself:

```mermaid
graph TD
    VA["Virtual address<br/>(48-bit, 4 KiB pages)"] --> S["Split into: 9 + 9 + 9 + 9 index bits + 12 offset bits"]
    S --> L4["Level 4 table (PML4)<br/>indexed by bits 47-39"]
    L4 -->|"entry points to next table"| L3["Level 3 table (PDPT)<br/>bits 38-30"]
    L3 -->|"entry"| L2["Level 2 table (PD)<br/>bits 29-21"]
    L2 -->|"entry"| L1["Level 1 table (PT)<br/>bits 20-12"]
    L1 -->|"entry = physical frame + permission bits"| PF["Physical frame"]
    PF --> PA["Physical address = frame + 12-bit offset"]
    L3 -.->|"1 GiB huge page: stop here"| PF
    L2 -.->|"2 MiB huge page: stop here"| PF
```

**A full translation on x86-64 walks four dependent table lookups — each one a real memory access — and huge pages win partly by cutting the walk short.**

The tree shape means sparsely-used address spaces cost almost nothing: unused subtrees simply don't exist. But it also means a full **page walk** is four *dependent* memory accesses (five, on CPUs configured with 5-level paging for larger address spaces). Dependent is the killer word — each lookup needs the previous one's result, so they serialize, exactly like the pointer chasing you learned to fear in rung 4. And each of those four accesses is itself a memory access that may hit or miss in the regular data caches.

### The TLB: a cache for translations

Paying a four-access walk on every load would be catastrophic, so the MMU caches completed translations in the TLB. It's a genuine hardware cache, organized much like the caches from rung 5 — small, set-associative, with its own hierarchy:

- **L1 TLBs** — separate ones for instructions and data, tiny (on the order of tens of entries) and fast enough to not slow down the L1 cache pipeline.
- **L2 TLB** (often called the STLB) — unified, larger (on the order of a thousand-plus entries on modern x86 cores).

Do the arithmetic that makes this rung matter. Take a representative modern core with roughly 1,500 L2 TLB entries at 4 KiB per page: that's about **6 MiB of address space covered by cached translations**. Your L3 data cache alone is likely several times that size. This is the structural imbalance to internalize: *TLB reach is routinely smaller than data cache capacity*. A working set can fit comfortably in L3 and still thrash the TLB if it's spread across enough distinct pages.

The full lookup flow for a single load:

```mermaid
flowchart TD
    A["CPU issues load for virtual address VA"] --> B{"L1 TLB hit?"}
    B -->|yes| C["Physical address ready<br/>~zero added latency"]
    B -->|no| D{"L2 TLB hit?"}
    D -->|yes| E["Physical address ready<br/>small penalty (a few cycles)"]
    D -->|no| F["Hardware page walker starts:<br/>up to 4 dependent memory reads"]
    F --> G{"Page table entry valid<br/>and present?"}
    G -->|yes| H["Install translation in TLB,<br/>retry access — tens to hundreds<br/>of cycles lost"]
    G -->|"no (not present / no permission)"| I["Page fault: trap to OS kernel"]
    I --> J{"OS decides"}
    J -->|"lazily allocated / COW /<br/>swapped-out page"| K["Minor or major fault:<br/>fix mapping, resume —<br/>microseconds to milliseconds"]
    J -->|"genuinely invalid access"| L["SIGSEGV / access violation"]
    C --> M["Proceed to L1 data cache lookup"]
    E --> M
    H --> M
```

**Three tiers of pain: TLB hit is free, a TLB miss costs a hardware page walk of dependent memory reads, and a page fault escalates all the way into the operating system.**

A few honest refinements to that picture:

- On x86, the page walk is done **in hardware** by a dedicated page-walker unit — no OS involvement for a plain TLB miss. (Some architectures historically trapped to software; mainstream x86/ARM do hardware walks.)
- The walker's four reads go through the normal data caches, and CPUs additionally keep **paging-structure caches** that remember upper levels of the tree, so a typical miss often needs only the last level or two from cache. Best case, a TLB miss costs a handful of cycles; worst case — cold page tables, walks missing all the way to DRAM — it costs hundreds. A TLB miss whose walk hits DRAM is *at least as bad as a data cache miss*, stacked on top of whatever the data access itself costs.
- Modern L1 caches are typically designed (virtually indexed, physically tagged) so the TLB lookup happens *in parallel* with the cache index — which is why a TLB hit is effectively free, and why the TLB must be brutally small and fast.

### TLB miss vs. page fault: do not conflate these

This is the single most common confusion at this rung, so let's be blunt:

> **Common misconception:** "A TLB miss causes a page fault." No. A **TLB miss** means the *cached* translation is missing — the hardware walks the page table, finds a perfectly valid entry, refills the TLB, and continues. The OS never wakes up. Cost: tens to a few hundred cycles. A **page fault** means the page table itself says the page isn't present or the access isn't permitted — the CPU traps into the kernel. Cost: microseconds for a minor fault (e.g., first touch of lazily-allocated memory, copy-on-write), *milliseconds* for a major fault (page must come from disk), or your process's life for an invalid access. They differ by three to six orders of magnitude and belong to different layers of the system.

Worth knowing while we're here: `malloc` of a large block typically returns *unmapped promises* — the kernel installs actual pages lazily, one minor fault per page, on first touch. That first pass over a fresh giant array is slow for a reason that has nothing to do with data caches, and everything to do with faulting in pages one by one. (This "first-touch" behavior is also the lever NUMA placement uses — rung 8.)

### Context switches and TLB invalidation

Translations are per-process, so what happens to the TLB on a context switch? Historically: flush everything, and the incoming process pays cold-TLB misses for a while — part of the true cost of context switching that never shows up in the scheduler's accounting. Modern CPUs mitigate this by tagging TLB entries with an address-space identifier (**PCID** on x86, **ASID** on ARM), letting entries from multiple processes coexist.

On multicore systems there's a nastier cousin: when the OS changes or removes a mapping (e.g., `munmap`, page migration), every core that might have that translation cached must be told to invalidate it — a **TLB shootdown**, implemented with inter-processor interrupts. Frequent mapping churn across many cores is a genuine scalability cost in real systems (memory allocators that aggressively return pages to the OS, for instance, can trigger shootdown storms).

### Huge pages: buying TLB reach

If the problem is that each TLB entry covers only 4 KiB, the fix writes itself: make entries cover more. x86-64 supports **2 MiB** and **1 GiB** huge pages (ARM has analogous large-page sizes); a 2 MiB entry covers 512× the address space of a 4 KiB entry, and terminates the page walk one level early (see the dashed arrows in the tree diagram — the level-2 entry *is* the frame).

The wins, concretely:

1. **Reach** — the same number of TLB entries covers 512× (or 262,144×) more memory. Random access over a multi-GiB heap can go from TLB-miss-per-access to TLB-hits.
2. **Shorter walks** — misses that do happen resolve in fewer levels.
3. **Fewer faults on first touch** — one fault populates 2 MiB, not 4 KiB.

The costs, equally concretely:

| | 4 KiB pages | 2 MiB huge pages | 1 GiB huge pages |
|---|---|---|---|
| TLB reach per entry | 4 KiB | 2 MiB | 1 GiB |
| Page walk depth on miss | 4 levels | 3 levels | 2 levels |
| Allocation granularity / waste | fine-grained | up to ~2 MiB wasted per mapping tail | severe internal fragmentation risk |
| Needs contiguous physical memory | trivially | 2 MiB contiguous — hard on fragmented systems | 1 GiB contiguous — usually must reserve at boot |
| Swapping / memory management flexibility | full | reduced (Linux THP pages must be split to swap) | effectively pinned |
| Typical consumer | default everything | databases, JVM heaps, big hash tables | hypervisors, huge in-memory stores |

**Huge pages trade management flexibility and fragmentation risk for translation reach — a classic capacity-vs-granularity bargain.**

On Linux there are two roads to huge pages, with very different personalities:

- **Explicit huge pages** (`hugetlbfs`, `mmap` with `MAP_HUGETLB`, or `madvise(MADV_HUGEPAGE)` on a THP-enabled range): you ask, you get (or fail), behavior is predictable. This is what PostgreSQL's `huge_pages` setting and JVM `-XX:+UseLargePages` use.
- **Transparent Huge Pages (THP)**: the kernel opportunistically promotes 4 KiB regions to 2 MiB behind your back, including a background daemon (`khugepaged`) that compacts and merges. Free wins for many workloads — but THP has a documented history of pathological cases: latency spikes from compaction stalls, and memory bloat when sparse heaps get rounded up to 2 MiB chunks. This is why several database vendors (Redis among them, in its startup warning; similar guidance has existed for MongoDB and others) have long advised disabling THP or setting it to `madvise` mode for their workloads. The honest takeaway isn't "THP bad" — it's that *automatic* promotion trades predictability for convenience, and latency-sensitive systems tend to prefer explicit control.

### When the TLB is your actual bottleneck

Signature symptoms, so you can recognize the crime scene:

- Random access across a **large footprint** (think: giant hash table, graph traversal over gigabytes) where profiling shows memory stalls but the data-cache miss counts alone don't explain the slowdown.
- Performance falls off a cliff as working set crosses TLB reach (a few MiB with 4 KiB pages) even though it still fits in L3.
- Hardware counters say so directly: `dTLB-load-misses` high relative to loads, or cycles attributed to page walks (`perf stat -e dTLB-load-misses,dTLB-loads ...` on Linux; VTune and AMD uProf expose walk-cycle counters).
- Binary with a huge, hot code footprint missing in the *instruction* TLB — the reason large services care about code layout, hot/cold function splitting, and huge pages for `.text` (Meta/Google have both published about huge-page-backed text segments; tooling like BOLT attacks the same problem from the layout side).

And the classic aggravator, tying back to rung 5: **large power-of-two strides**. Striding through memory at 4 KiB touches a new page every access — one TLB entry consumed per element touched, plus potential set conflicts within the TLB itself, on top of the cache-set conflicts you already know about. Column-order traversal of a large row-major matrix isn't just a cache-line crime (rung 4) — with big rows it's a *page-per-access* crime too.

## The workflow (copy this)

When you suspect translation costs, or you're designing something with a multi-GiB hot footprint:

1. **Size the exposure.** Estimate distinct *pages* your hot loop touches per unit time: footprint ÷ 4 KiB, discounted by locality. Compare to rough TLB capacity (order of ~1.5–2K L2 TLB entries ≈ single-digit MiB of 4 KiB reach). Footprint ≫ reach + random access = you are exposed.
2. **Measure, don't infer.** On Linux: `perf stat -e dTLB-loads,dTLB-load-misses,iTLB-load-misses <prog>`. A dTLB miss rate that's a substantial fraction of a percent on a memory-bound loop is worth attention; also grab minor/major fault counts (`/usr/bin/time -v`) to separate faulting from TLB missing.
3. **Fix with locality first.** Everything from rungs 3–4 applies verbatim one level up: sequential beats random, packed beats sparse, sorting your accesses by address turns page-hopping into page-streaming. The cheapest TLB optimization is the cache optimization you already owed.
4. **Then fix with bigger pages.** If the access pattern is irreducibly random over a big footprint (hash tables, ML embedding lookups, in-memory DB buffer pools): try `madvise(MADV_HUGEPAGE)` on the big allocation, or explicit huge pages for the main arena. Re-run step 2. Expect wins specifically when dTLB misses were high; expect nothing when they weren't.
5. **Mind the faults on startup.** For latency-critical services, pre-fault memory deliberately (touch every page, or `mmap` with `MAP_POPULATE`, or `mlock`) so minor faults happen at boot, not on the first customer request.
6. **Re-measure and record the delta.** Same binary, same input, counters before/after. If huge pages didn't move dTLB misses *and* wall time, revert — you paid fragmentation risk for nothing.

## Produce the artifact

**Build a TLB-reach demonstrator and write up the cliff.** (Linux or WSL2; you need `perf`.)

1. Write a small C (or Rust) program that allocates a large array (say, parameterized from 1 MiB up to 4 GiB), then performs a fixed number of dependent random accesses within it (a random pointer-chase, exactly like a rung-2 latency benchmark — the dependency defeats overlap so you measure true latency).
2. Run it across a sweep of footprints. For each size record: wall time per access, `dTLB-load-misses`, `dTLB-loads`, and `LLC-load-misses` from `perf stat`.
3. Now run the identical sweep with the buffer backed by 2 MiB pages: either `madvise(MADV_HUGEPAGE)` after an aligned `mmap`, or `mmap(..., MAP_HUGETLB, ...)` with hugepages reserved (`sysctl vm.nr_hugepages`).
4. Produce a two-line chart (ns/access vs. footprint, 4 KiB vs. 2 MiB pages) and a short table of the counter deltas.
5. Write five sentences of interpretation: where the 4 KiB line bends that the 2 MiB line doesn't, what the dTLB counters did at that bend, and where *both* lines bend together (that's DRAM, not the TLB — be honest about which cliff is which).

The artifact proves the rung if a reader can point at your chart and say "that divergence is translation, not data." Keep every number you report as a measured output of *your* run — machine-specific, dated, with CPU model noted.

## Pitfalls

- **Blaming the data cache for a TLB problem** (or vice versa). Both produce "memory-bound" profiles. Only counters distinguish them; fixes differ (layout/packing vs. page size/locality-of-pages).
- **Conflating TLB misses with page faults** — see the misconception above. If your fix for "TLB pressure" involves the kernel, you were probably chasing faults.
- **Benchmarking a fresh allocation without warmup** and measuring first-touch minor faults instead of steady-state behavior. Touch the memory once before timing, or you're benchmarking the kernel's page allocator.
- **Enabling THP system-wide as a "free win" on a latency-sensitive box** and eating compaction stalls and memory bloat later. Prefer `madvise` mode plus explicit opt-in from the allocations that benefit.
- **Assuming huge pages help every big-memory program.** Sequential streaming over gigabytes barely TLB-misses (the prefetcher's friend is also the TLB's friend, and one 4 KiB entry serves 64 consecutive cache lines). Huge pages pay for *random* access over big footprints.
- **Forgetting the instruction side.** A sprawling, hot code footprint misses in the iTLB; no amount of data-structure work fixes that. Measure `iTLB-load-misses` too.
- **Ignoring TLB shootdowns in multi-threaded services** that frequently `munmap`/`madvise(MADV_DONTNEED)` — allocator tuning (e.g., how eagerly memory is returned to the OS) is sometimes the real fix.
- **Quoting TLB sizes from an old blog post as universal truths.** Entry counts, level structure, and page-size support vary by microarchitecture. State your CPU model; look its numbers up.

## Terms used

- **Virtual address / physical address** — the per-process address a program uses vs. the actual DRAM location; the MMU translates between them.
- **MMU** — memory management unit; the hardware that performs translation and enforces page permissions.
- **Page** — the fixed-size unit of translation and protection (commonly 4 KiB).
- **Page frame** — a page-sized slot of physical memory.
- **Page table** — the per-process radix-tree data structure mapping virtual pages to physical frames, with permission bits.
- **Page walk** — the multi-level traversal of the page table performed (in hardware, on x86/ARM) on a TLB miss.
- **TLB (Translation Lookaside Buffer)** — the small hardware cache of recent virtual→physical translations; typically two levels (L1 I/D TLBs + unified L2 "STLB").
- **TLB reach** — total address space covered by the TLB's entries (entries × page size).
- **Page fault** — a trap to the OS because the page table entry is absent or forbids the access; *minor* (fixable from RAM) vs. *major* (requires disk).
- **First touch** — the moment a lazily-allocated page is first written, triggering a minor fault that actually allocates the frame.
- **Huge page / large page** — a bigger translation unit (2 MiB / 1 GiB on x86-64) that multiplies TLB reach and shortens walks.
- **THP (Transparent Huge Pages)** — Linux's automatic promotion of regions to huge pages, with well-known latency/bloat caveats.
- **PCID / ASID** — per-address-space tags on TLB entries that avoid full flushes on context switch.
- **TLB shootdown** — cross-core TLB invalidation via inter-processor interrupts when mappings change.
- **Paging-structure caches** — hidden CPU caches for upper page-table levels that shorten typical walks.

## Going deeper

- **Ulrich Drepper, *What Every Programmer Should Know About Memory* (2007)** — Section 4 covers virtual memory, multi-level page tables, TLB behavior, and the cost model; the canonical practitioner treatment.
- **Hennessy & Patterson, *Computer Architecture: A Quantitative Approach*** — the virtual memory and address-translation coverage (and the classic "cache and TLB in parallel" pipeline discussion) for the architectural ground truth.
- **Intel 64 and IA-32 Architectures Software Developer's Manual, Vol. 3** — chapter on paging: the actual 4-level/5-level formats, PCID, and huge-page encodings, from the horse's mouth.
- **Linux kernel documentation:** `Documentation/admin-guide/mm/transhuge.rst` (THP modes and khugepaged) and `Documentation/admin-guide/mm/hugetlbpage.rst` (explicit huge pages) — read these before flipping either switch in production.
- **Brendan Gregg, *Systems Performance* (2nd ed.)** — practical chapters on memory, page faults, and using `perf` counters to attribute stalls.
- The Norvig/Dean latency-numbers tradition (rung 2's canon) deliberately omits TLB miss cost — Drepper's measurements and your rung's artifact fill that gap for your own machine.

## Check yourself

1. A TLB miss and a page fault differ in who handles them, what they cost, and what they mean. Spell out all three differences.
2. Why is a full page walk on x86-64 particularly expensive *structurally* — what property of the four accesses prevents the CPU from overlapping them?
3. Your working set is 40 MiB of randomly-accessed data. It fits in your L3 cache. Why might it still be slow, and what two categories of fix apply, in what order?
4. Name two costs or risks of 2 MiB huge pages that explain why they aren't simply the default for everything.
5. A freshly `malloc`'d 8 GiB buffer is slow on its first sequential pass and fast on the second. TLB misses are roughly the same both times. What explains the first pass, and how would you eliminate it for a latency-critical service?

<details><summary>Answers</summary>

1. **TLB miss:** handled entirely by the hardware page walker; costs tens to a few hundred cycles; means only that the cached translation was absent — the mapping itself is valid. **Page fault:** handled by the OS kernel via a trap; costs microseconds (minor — mapping fixable from RAM, e.g., first touch or copy-on-write) to milliseconds (major — data must come from disk); means the page table entry was not present or the access violated permissions. Three-plus orders of magnitude and a different layer of the system separate them.
2. The four lookups are *dependent*: each level's entry contains the address of the next level's table, so lookup N+1 cannot start until lookup N completes. It's hardware pointer chasing — no memory-level parallelism is available within one walk (mitigated in practice by paging-structure caches and by the walker's reads hitting in data caches).
3. TLB reach with 4 KiB pages is only single-digit MiB on typical cores — far less than L3 capacity — so a 40 MiB random-access working set can hit in L3 for data while missing constantly in the TLB for translation. Fixes, in order: (1) improve page-level locality — pack the hot data denser, sort/batch accesses by address; (2) if the pattern is irreducibly random, back the allocation with 2 MiB huge pages to multiply TLB reach, and verify with dTLB-miss counters before/after.
4. Any two of: internal fragmentation / memory bloat (allocations rounded up to 2 MiB, painful for sparse heaps); need for physically contiguous 2 MiB regions, which fragmented systems struggle to supply (and compaction to create them causes latency stalls, the classic THP complaint); reduced management flexibility (huge pages must be split to swap; 1 GiB pages are effectively pinned and often reserved at boot).
5. The first pass pays one **minor page fault per page** — the kernel allocated address space lazily at `malloc` time and installs physical frames on first touch. The second pass finds pages already present. Eliminate it by pre-faulting at startup: touch every page during initialization, or `mmap` with `MAP_POPULATE`, or `mlock` the region. (Huge pages also reduce the fault *count* 512-fold, but pre-faulting removes it from the critical path entirely.)

</details>

## TL;DR

- Every load/store uses a **virtual address** that the MMU must translate to physical via the **page table** — a per-process radix tree, 4 dependent lookups deep on x86-64.
- The **TLB** caches translations so most accesses translate for free; it's small, and its **reach** (entries × 4 KiB) is typically *less than your L3 cache* — a working set can fit in cache and still thrash the TLB.
- **TLB miss ≠ page fault**: a miss is a silent hardware page walk (tens–hundreds of cycles); a fault is an OS trap (microseconds to milliseconds). Different layer, different cost, different fix.
- The page walk is hardware pointer chasing: four *dependent* reads, softened by paging-structure caches — but a cold walk to DRAM stacks on top of your data access.
- Big random footprints, 4 KiB-stride access, and huge hot code segments are the classic TLB killers; sequential streaming barely notices the TLB.
- **Huge pages** (2 MiB / 1 GiB) multiply reach and shorten walks — the right tool for random access over gigabytes (databases, big hash tables, JVM heaps) — at the price of fragmentation, contiguity pressure, and management rigidity.
- Prefer explicit huge pages or `madvise` mode over blanket **THP** on latency-sensitive systems; THP's compaction stalls and bloat are the reason database vendors warn about it.
- First touch of fresh allocations pays a **minor fault per page** — pre-fault (`MAP_POPULATE`, touch-at-boot) for latency-critical paths.
- Diagnose with counters, not vibes: `perf stat -e dTLB-load-misses,iTLB-load-misses`, plus fault counts — then fix locality first, page size second, and re-measure.
