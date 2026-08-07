# L03 — Virtual Memory and Paging: Why Every Process Thinks It Owns the Machine

> **The comfortable lie**: Every process is handed a deed to a mansion with infinite rooms; the building manager (kernel + MMU) quietly maps each room to whatever real space actually exists — and you never need to know the difference, until you do.

**Tier:** Novice  ·  **Lesson handle:** A written memory-reading note for a real process — its VSZ, its RSS, the gap between them explained, and a description of what a page fault does and what would happen to that process under swap pressure.

---

## Intuition

Imagine moving into an apartment building. The landlord hands you 1,000 numbered keys: "Rooms 1 through 1,000 — all yours." Room 1 opens onto a real, furnished room. Room 400 opens too, but the room behind it is a storeroom borrowed from the neighbor — repainted to match your wallpaper so you'd never notice.

Rooms 600 through 900 you haven't touched. Those doors lead nowhere at all — but you don't need to know that until you try one. When you do, the landlord races ahead of you, flings open a storage closet elsewhere in the building, slaps up wallpaper in five seconds, and by the time you turn the handle the room is ready. From your perspective: seamless. From the landlord's: frantic just-in-time provisioning.

That landlord is your kernel plus a piece of hardware called the Memory Management Unit. The keys are virtual addresses. The rooms are physical RAM. The wallpaper trick is a page fault. The borrowed storeroom is copy-on-write. The basement they use when real closets run out is the swap partition.

This is virtual memory — the sleight of hand that makes every process feel like the only process, lets you run programs larger than physical RAM, and, once you understand it, makes every memory metric suddenly legible.

---

## What's Actually Happening

### Virtual Addresses vs. Physical Addresses and the MMU

Every variable in your program has an address. On a 64-bit system that address can range up to roughly 2^48 or 2^57 depending on the architecture — an almost incomprehensibly large space. When your program says "give me the value at address 0x7fff5e3a10b8," it is using a *virtual* address. That number has no direct relationship to any slot in physical RAM.

Physical RAM is finite and shared. A machine with 16 GB has 2^34 bytes of real storage, shared by every process plus the kernel — yet each process may have a virtual address space individually much larger than that.

The resolution is translation. On every memory access, the CPU asks the Memory Management Unit (MMU) to translate the virtual address into a physical one. The MMU consults the page table — maintained by the kernel, stored in RAM, cached in a hardware structure called the TLB — and produces the physical address actually used to fetch or store the byte.

From your program's perspective, none of this is visible. You write to address X; the byte lands somewhere in physical RAM. You read from X; you get it back. The translation is completely transparent.

This transparency is the foundational trick. Because each process has its own page table — its own private map from virtual to physical — two processes can both use virtual address 0x400000 and access completely different physical locations. Neither can reach the other's memory, even by accident. Memory isolation, which Rung 1 described as a defining property of a process, is implemented here, at the hardware level, in the MMU.

### Pages: The Unit of Everything

Translation does not happen one byte at a time — that would be impossibly expensive. Instead, the address space is carved into fixed-size chunks called *pages*. On almost all modern systems a page is 4,096 bytes (4 KB). Physical RAM is likewise divided into *page frames* of the same size, and the page table maps virtual pages to physical frames.

The MMU splits each virtual address into two parts: the high bits identify the page (the "room number"), the low bits are the offset within it (where in the room you stand). The page table translates the page number; the offset stays the same. The result is the physical address.

4 KB is a good compromise: a single page holds 4,096 characters, 1,024 32-bit integers, or 512 64-bit pointers, so most allocations and stack frames fit in a handful of pages, while the unit is large enough that page-table overhead stays manageable. Large allocations — a big array, a memory-mapped file, a shared library — simply map many pages.

One more important detail: a page table entry stores more than the physical frame number. It also holds permission bits — readable, writable, executable — and a *present* bit that says whether this mapping currently points to real physical RAM. When the present bit is zero, the MMU raises an exception. That exception is the page fault, and it is the mechanism behind almost everything interesting in this lesson.

### Page Faults: The Three Kinds

A page fault is not an error. It is the hardware telling the kernel: "I was asked to translate a virtual address, but the page table entry says there is nothing here yet. You handle it." The kernel's fault handler figures out which of three importantly different cases occurred.

> **Common misconception:** "Page faults mean my program is broken." Minor faults are the *normal* mechanism by which a process acquires physical memory on first touch. Only major faults (disk I/O) and segfaults signal trouble.

**Minor page fault.** The page can be resolved without disk I/O — most commonly it has never been touched, so the kernel allocates a new zero-filled frame (or finds an already-resident page in its cache), updates the page table entry, and returns. Your program resumes without knowing it paused. This happens thousands of times at startup as a program first touches memory obtained from malloc or mmap. A minor fault costs roughly a microsecond; many thousands of them per process is completely normal.

**Major page fault.** The page exists but is not in physical RAM — it was evicted to swap under memory pressure, or it belongs to a memory-mapped file whose data hasn't been loaded. The kernel must issue a disk read, wait for the I/O, place the page in RAM, and update the page table. This is orders of magnitude slower than a minor fault: roughly a millisecond on a spinning disk, tens to hundreds of microseconds even on an SSD. A program taking major faults frequently is thrashing — turning RAM-speed operations into disk-speed operations.

**Segmentation fault (SIGSEGV).** The address is not mapped at all, or the access violated permission bits — writing a read-only page, executing data. There is no legitimate resolution, so the kernel sends SIGSEGV (signal 11); with no handler installed, the process dies with "Segmentation fault (core dumped)." Signals are covered in detail in Rung 7.

```mermaid
flowchart TD
    A[CPU accesses virtual address] --> B{Present bit set,\npermissions OK?}
    B -- yes --> C[MMU translates,\naccess proceeds at RAM speed]
    B -- no --> D{Is the address mapped\nand access legal?}
    D -- no --> E[SIGSEGV → process killed\nunless handled]
    D -- yes --> F{Is the data already\nin RAM or zero-fill?}
    F -- yes --> G[Minor fault: map frame,\nresume ~1 µs later]
    F -- no --> H[Major fault: read from\ndisk/swap, then resume\nmilliseconds later]
```

**The takeaway: every memory access either translates instantly, resolves cheaply in RAM (minor), pays a disk read (major), or kills the process (segfault).**

You can observe cumulative minor and major fault counts for any process in `/proc/<pid>/stat` (fields 10 and 12) or via `ps -o min_flt,maj_flt`. Healthy servers show large minor counts and near-zero major counts. When major counts start climbing, memory sizing has gone wrong.

### Over-Commit: Promising More Than You Have

The kernel will happily grant you a virtual address space far larger than the physical RAM available. This is called over-commit, and it is the default behavior on Linux.

When your program mallocs 1 GB, the C library expands the heap and the kernel records that 1 GB of virtual address space is nominally allocated — but it does not touch physical RAM or zero out a gigabyte. It makes a promise: "When you first write to each page in that region, I will find you a physical frame." This lazy materialization is called demand paging.

The payoff is enormous. Programs that reserve large buffers but use a fraction — common in dynamic languages, JVMs, anything garbage-collected — pay no physical cost for the unused portions. Shared libraries loaded by many processes map to the same physical pages (until a write triggers copy-on-write). The OS runs more programs than would fit if everything were eagerly materialized.

The risk is equally real. Because the kernel promises more frames than exist, the system can reach a state where it cannot deliver. If a process actually touches every promised page while RAM and swap are both full, the kernel's last resort is the OOM killer: it selects a victim (roughly, largest footprint weighted by an adjustable "don't kill me" score) and terminates it. From the program's perspective: it's running, and then it's not, with a line in the kernel log reading "Out of memory: Kill process X."

> **Common misconception:** "malloc succeeded, so the memory is mine." Under over-commit, a successful malloc only reserves address space. The physical frame is found at first *write* — and that is when an over-committed system can OOM-kill you.

### Swapping: When RAM Is Full

When physical RAM fills, the kernel must evict pages to free frames. The destination is the *swap* partition (or swap file), a reserved area on disk.

A page replacement algorithm picks victims — broadly, it evicts pages not accessed recently (cold) and keeps actively used pages (hot). An evicted page is written to swap; its page table entry records the disk location with the present bit cleared. The next access to that virtual address triggers a major fault, and the page is read back into a free frame.

This lets a machine "run" more data than fits in RAM, the way a juggler keeps more balls in the air than their hands can hold — but every ball that hits the floor costs a stoop, and disk I/O is the stoop. If the *working set* — the pages your programs actively need right now — exceeds physical RAM, you enter a death spiral called *thrashing*: every eviction is immediately faulted back in, evicting another page that is immediately faulted back in. The CPU spends nearly all its time servicing major faults and throughput collapses.

The tell for a swapping machine: high major fault counts, high `si`/`so` in `vmstat` (swap-in/swap-out rates), slow response across the board, and near-100% disk activity with nothing obviously disk-heavy running. A machine that swaps occasionally is coping. A machine that swaps continuously is drowning.

### Copy-on-Write: A Payoff of Indirection

One elegant benefit of the virtual-to-physical indirection deserves mention here, ahead of the deeper treatment of fork in Rung 7.

When a process forks, the child needs its own address space — it must not see the parent's future writes. But copying every resident page would be expensive, especially if the child immediately calls exec and discards it all. So the kernel gives the child page table entries pointing at the *same* physical frames as the parent, marked read-only. Only when either side writes to a shared page does the kernel copy that single page, give the writer a private writable copy, and leave the other mapping on the original. This is copy-on-write (COW): copying deferred to the last possible moment, one page at a time.

Only the indirection layer makes this possible: virtual addresses let parent and child share frames without knowing the other exists, and the permission bits trigger the copy exactly when needed. The result is that fork is cheap, exec-after-fork is very cheap, and memory is shared until it genuinely needs to diverge.

### The Spectrum: Four States a Page Can Be In

**Untouched-mapped.** A page table entry exists — from malloc, mmap, or a library load — but the page has never been accessed. Present bit zero, no physical frame. Contributes to VSZ but not RSS. Costs almost nothing.

**Resident.** Accessed at least once; a physical frame is assigned. Contributes to both VSZ and RSS. Readable and writable at hardware speed.

**Swapped-out.** Once resident, then evicted under memory pressure to swap. Still contributes to VSZ (the mapping exists) but not RSS (the frame is gone). Accessing it causes a major fault.

**Shared / copy-on-write.** Resident, but the frame is also mapped by other processes — shared library code, a forked child before first write. Each process counts the page in its RSS even though one physical frame exists; tools like `pmap -x` and smaps-based PSS accounting attribute shared pages fairly.

```mermaid
stateDiagram-v2
    [*] --> Untouched : malloc / mmap / library load
    Untouched --> Resident : first access (minor fault)
    Resident --> SwappedOut : evicted under memory pressure
    SwappedOut --> Resident : access (major fault, disk read)
    Resident --> SharedCOW : fork / shared mapping
    SharedCOW --> Resident : write (COW copies this one page)
```

**The takeaway: a page moves between four states, and only the transitions that touch disk (swap-out and major-fault-back-in) are expensive.**

---

## Reading the Numbers: VSZ vs RSS

Open a terminal and run `top`. The VIRT and RES columns are VSZ and RSS.

| | VSZ (VIRT) | RSS (RES) |
|---|---|---|
| Counts | Entire virtual address space: code, libraries, whole heap (touched or not), stack, all mmap regions | Only pages currently backed by physical frames |
| Typical size | Often huge (JVM: 4–8 GB at startup; Node: 1–2 GB) | The real footprint |
| Shared pages | Counted fully | Counted fully *per process* (double-counted across processes) |
| Use it for | Almost nothing in isolation | "Is this process eating my RAM" |

**VSZ (Virtual Size)** is the total virtual address space: program text, all loaded shared libraries, the entire heap including parts never touched, the stack, and every mmap region whether read or not. A huge VSZ is usually untouched mappings, shared library code, and reserved-but-unmaterialized runtime structures — not a problem.

**RSS (Resident Set Size)** counts physical frames currently backing the process's pages. It excludes swapped-out and never-touched pages. It does double-count shared pages: a 50 MB shared library used by 100 processes shows up as 50 MB in each process's RSS, though only one physical copy exists.

The gap between VSZ and RSS is usually large and usually benign. Contributors:
- Shared libraries mapped in many processes' VSZ, resident once.
- Heap or mmap regions allocated but never written (over-committed).
- Memory-mapped files partially resident.
- Stack pages reserved but only the top few touched.

Worry about RSS when it grows unboundedly without corresponding load — that's a leak — or when it approaches available RAM, which risks swap pressure. Ignore VSZ for capacity planning.

A fairer metric than RSS is **PSS (Proportional Set Size)**, visible in `/proc/<pid>/smaps_rollup`: a page shared by 10 processes contributes 1/10 to each one's PSS. PSS shows what each process "truly costs," but for day-to-day diagnostics RSS is the right first number.

Ways to read the numbers:

```
# In top or htop: VIRT = VSZ, RES = RSS
top -p <pid>

# In /proc for a specific process:
cat /proc/<pid>/status
# Look for: VmSize (VSZ), VmRSS (RSS), VmSwap (swapped pages)

# For a per-mapping breakdown:
cat /proc/<pid>/smaps
```

The `smaps` output is rich: each mapping (shared library, heap, stack, anonymous mmap) shows Size (VSZ contribution), Rss, Pss, Shared_Clean, Shared_Dirty, Private_Clean, Private_Dirty, and Swap. Reading smaps for a process using more memory than expected is one of the most effective debugging moves in this domain.

---

## The Workflow (Copy This)

A reproducible procedure for understanding a process's memory footprint. Run it against any server process you care about.

1. **Pick your process.** Find its PID with `pgrep -f <process-name>` or in `top`. Call it `$PID`.

2. **Read the headline numbers.** Run `cat /proc/$PID/status | grep -E 'VmSize|VmRSS|VmSwap'`. Note VmSize (VSZ), VmRSS (resident), VmSwap (currently swapped out). Or read VIRT and RES for the process in `top`.

3. **Calculate the gap.** Subtract RSS from VSZ. If the gap is large (10x or more is common), note whether that's expected — a JVM, Python, or Node process always shows a large gap from shared library mappings and reserved-but-untouched heap.

4. **Check for swap.** If VmSwap is non-zero, the kernel judged some of this process's pages cold enough to evict. Those pages will each cost a disk read (major fault) before they can be used again.

5. **Look at fault counts.** Run `cat /proc/$PID/stat | awk '{print "minor:", $10, "major:", $12}'`. Large minor counts are normal for a long-running process. Major faults are the concern: even a few hundred can indicate intermittent swap or disk-backed mmap activity; thousands, or a climbing count, is a red flag.

6. **Drill into mappings.** Run `cat /proc/$PID/smaps | grep -A 12 'heap'` to see the heap mapping. Large Size with small Rss means the allocator reserved space it hasn't used — normal. Both large and growing over time — leak candidate.

7. **Write your memory-reading note.** Use the artifact template below.

---

## Produce the Artifact

Copy and fill this template for any process you observe. Filling it forces you to actually look at the numbers and articulate what you see — more valuable than any monitoring chart.

```
Memory Reading Note
===================
Date/Time:          [timestamp]
Process:            [name and PID]
Machine context:    [total RAM, other major processes, load average from top]

Headline Numbers
----------------
VSZ:    [VmSize value, e.g., 2.1 GB]
RSS:    [VmRSS value, e.g., 180 MB]
Swap:   [VmSwap value, e.g., 0 kB / or: 24 MB]
VSZ-to-RSS gap: [VSZ minus RSS, e.g., ~1.9 GB]

Gap Explanation
---------------
[Why is the gap this size? List the likely contributors:
 e.g., "Shared libraries account for ~200 MB of VSZ; the JVM reserved 1.5 GB
  of heap but only ~80 MB has been touched; stack space reserved but not used."]

Fault Counts (from /proc/<pid>/stat)
-------------------------------------
Minor faults:  [e.g., 843,210 — normal accumulation over uptime]
Major faults:  [e.g., 3 — negligible, all at startup]
Assessment:    [Is major fault count concerning? Stable, growing slowly, or spiking?]

Swap Assessment
---------------
[No swap = healthy. Some swap = worth watching. Growing swap = investigate urgently.]
[If swap is non-zero: what would happen if this process accessed those pages?
 Answer: a major page fault per evicted page, each requiring a disk read.]

Simulated Swap Pressure Scenario
----------------------------------
[Describe what would happen to this process if RAM filled up and the kernel needed
 to evict pages from it. Which pages would be cold candidates? What would the user
 experience be — latency spike? OOM kill? How would you detect it?]

Trend
-----
[Is RSS stable, growing slowly, or growing without bound? How long has the process
 been running? If RSS grows with time, is it proportional to load, or is it leaking?]

Next Action
-----------
[No action needed / Watch RSS over 24h / Investigate smaps for top allocations /
 Add memory limits / Tune allocator settings / Increase RAM / other]
```

---

## Pitfalls

**Pitfall 1: Panicking at a Huge VSZ**
The tell: you see a process with 4 GB VIRT in top and immediately file a ticket saying "process is leaking memory and needs to be killed."
Fix: VSZ is almost always misleading in isolation. Shared library mappings, JVM heap reservations, memory-mapped files, and allocator-reserved-but-untouched space all inflate VSZ without using RAM. Look at RSS. If RSS is stable and reasonable, VSZ is irrelevant to capacity concerns. Report both numbers and explain the gap before drawing conclusions.

**Pitfall 2: Assuming RSS Equals Memory Allocated by Your Language**
The tell: your application's internal allocator says 200 MB, RSS shows 400 MB, and you conclude there's a 200 MB mystery leak.
Fix: RSS counts all physical pages backing the process — shared library code (libc, libstdc++, framework .so files), the stack, memory-mapped files, JIT-compiled code pages — while the allocator reports only heap objects. The "extra" RSS is almost certainly legitimate and partly shared with other processes. Use smaps or a heap profiler to account for the difference before concluding leak.

**Pitfall 3: Thinking free() Instantly Returns Memory to the OS**
The tell: you free a large buffer, check RSS immediately, see it hasn't dropped, and conclude the runtime is leaking.
Fix: A deep topic for Rung 4, but briefly: allocators keep freed memory pooled for reuse, because returning pages to the OS (via brk or madvise) costs syscalls and potentially TLB flushes, so they batch or defer it — sometimes indefinitely if the process will likely allocate again. To verify a true leak, watch the RSS trend across multiple allocation cycles, not point-in-time snapshots.

**Pitfall 4: Reading Swap Usage as Healthy Caching (Conflating with Page Cache)**
The tell: you see swap usage and conclude "the OS is just using swap as extra cache, that's fine."
Fix: The OS does cache file data in spare RAM — that's the page cache, shown in `free` as "buff/cache," and it's healthy. Swap is the opposite: pages evicted *from process working sets* because RAM ran short. Swap usage means live process data is sitting on disk, and every access to it costs a major fault. Structurally different phenomena with opposite performance implications.

**Pitfall 5: Equating Page Fault with Error**
The tell: you see thousands of page faults in profiling output or `/proc/<pid>/stat` and assume the application has a bug.
Fix: Minor faults are the normal mechanism for acquiring physical memory on first touch — every fresh allocation, stack growth, and first-touched library page generates one, and a long-running server accumulates millions, mostly at startup or workload ramp. Concern is warranted only when major faults are nonzero and growing (swap activity), or when the minor fault rate is inexplicably high at steady state (a workload pattern that keeps touching cold memory).

**Pitfall 6: Forgetting That RSS Double-Counts Shared Pages**
The tell: you sum RSS across all processes, get a number larger than total physical RAM, and conclude the machine is in a terrible state.
Fix: RSS counts shared pages once *per process*, though only one physical frame exists. If three processes each report 100 MB RSS and share a 60 MB library, combined RSS is 300 MB but actual physical RAM used is 300 − 2×60 = 180 MB (three 40 MB private portions plus one 60 MB shared copy). True machine-level consumption is what `free` shows as "used." Use PSS (from smaps) for accurate per-process attribution.

---

## Terms Used

- **Virtual memory** — an abstraction in which each process sees a private address space that does not directly correspond to physical RAM; addresses are translated by the MMU before reaching hardware.

- **Physical memory (RAM)** — the actual silicon chips that store data; finite, shared across all processes and the kernel.

- **Address space** — the range of virtual addresses a process may use; on a 64-bit system, this is an enormous range, most of which may be unmapped or mapped but untouched.

- **MMU (Memory Management Unit)** — a hardware component inside the CPU that intercepts every memory access and translates virtual addresses to physical ones using the page table.

- **Page** — the fixed-size unit (typically 4 KB) in which virtual address space and physical RAM are divided for mapping purposes.

- **Page table** — a kernel-maintained data structure that records, for each virtual page, the corresponding physical frame number and permission/status bits; one per process.

- **Address translation** — the act of converting a virtual address to a physical address, performed by the MMU on every memory access using the page table.

- **Page fault (minor/major)** — an exception raised by the MMU when a virtual address is accessed but its page table entry has the present bit clear; minor faults are resolved in RAM; major faults require disk I/O.

- **Segmentation fault (SIGSEGV)** — what happens when a page fault cannot be legitimately resolved — the virtual address is unmapped, or the access violated permission bits; the kernel sends SIGSEGV to the process.

- **Over-commit** — the kernel's practice of promising more virtual memory than physical RAM exists, on the assumption that much of the promised space will never be touched.

- **Swapping / swap** — the process of evicting pages from physical RAM to a disk-backed swap partition or file, and later re-reading them on major fault; turns RAM-speed access into disk-speed access.

- **Copy-on-write (COW)** — an optimization used at fork time (and elsewhere) where parent and child share physical pages until one writes; the write triggers a copy of only that page.

- **VSZ (Virtual Size)** — the total size of a process's virtual address space, including untouched, shared, and swapped pages; visible as VIRT in top.

- **RSS (Resident Set Size)** — the number of physical page frames currently in RAM backing the process's virtual pages; visible as RES in top; the primary metric for physical memory consumption.

- **Process** — a running instance of a program with its own isolated virtual address space and system resources.

- **Memory isolation** — the guarantee that one process cannot read or write another process's memory; enforced by the MMU through per-process page tables.

- **/proc filesystem** — a Linux virtual filesystem exposing kernel data structures as readable files; `/proc/<pid>/status` and `/proc/<pid>/smaps` are the primary sources of per-process memory metrics.

---

## Check yourself

1. A process shows VSZ 3.2 GB and RSS 190 MB. Name three legitimate contributors to that gap.
2. What distinguishes a minor page fault, a major page fault, and a segmentation fault — and roughly what does each cost?
3. Under Linux's default over-commit, what does a successful `malloc(1 GB)` actually guarantee, and when can the process still be killed for memory?
4. Why can summing RSS across all processes exceed total physical RAM, and which metric fixes the attribution?
5. What is thrashing, and what three observable signals tell you a machine is doing it?

<details><summary>Answers</summary>

1. Shared library mappings (resident once, counted in every process's VSZ); heap/mmap regions allocated but never written (demand paging); memory-mapped files only partially resident; stack space reserved but mostly untouched.
2. Minor: resolvable without disk I/O — kernel maps a frame that's already available (zero-fill or cached), ~1 µs. Major: page must be read from disk (swap or file-backed mmap), ~tens of µs to ms. Segfault: no legal resolution — unmapped address or permission violation — kernel sends SIGSEGV and the process typically dies.
3. It only reserves virtual address space; physical frames are found at first write to each page. If RAM and swap are exhausted when those writes happen, the OOM killer may terminate this (or another) process — so malloc success does not guarantee usable memory.
4. RSS counts shared pages (libraries, unwritten COW pages) fully in every process that maps them, though one physical frame exists. PSS divides each shared page by its number of sharers for fair attribution.
5. Thrashing: the working set exceeds RAM, so every eviction is immediately faulted back in and the CPU spends its time servicing major faults. Signals: climbing major fault counts, high `si`/`so` in vmstat, and near-100% disk activity with system-wide slowness despite no obvious disk-heavy work.

</details>

---

## Going Deeper

**Read:**
- The `proc(5)` man page — especially the `/proc/<pid>/status` and `/proc/<pid>/smaps` sections — is the authoritative reference for what every field means. Reading it once carefully is worth more than ten blog posts.
- Brendan Gregg's *Systems Performance* (chapters on memory) covers these metrics in production context, including how to use `vmstat`, `sar`, and tracing tools to diagnose memory pressure. His blog posts on page fault tracing are freely available and precise.
- The Linux kernel's overcommit-accounting documentation (in the kernel source tree's admin documentation) explains the three overcommit modes and when to change them.

**Practice:**
- Run a long-lived process (a local server, a JVM process) and observe its RSS over time. Does it grow? Stabilize? At what point?
- Write a small program (any language) that allocates a large buffer and compare VSZ and RSS before and after you actually write to each page. Watch RSS jump the moment you touch memory.
- Read `/proc/self/smaps` from a running process (open the file and read it in any language). Identify the heap, stack, and shared library mappings. Note their Size vs Rss.

**Bridge to Rung 4:**
Now that you know every process has a virtual address space, the natural next question is: what is *inside* that address space? How is it organized? Where does your code live? Where do local variables go? Where do heap allocations go, and why does a stack overflow crash differently from a heap overflow?

Rung 4 — *The Stack, the Heap, and Where Your Variables Live* — answers exactly that. It picks up where this lesson ends: we have an address space; now we will see the regions it is divided into (text, data, BSS, heap, stack, mmap), understand why the stack grows downward and the heap grows upward, and explain why `free()` doesn't always return memory to the OS immediately (the answer lives at the boundary between the heap allocator and the kernel's brk/mmap calls). Everything in Rung 4 is built on the foundation laid here.

## TL;DR

- Every memory access uses a **virtual address**; the **MMU** translates it to physical via the per-process **page table** (cached in the TLB). Per-process tables = memory isolation for free.
- Memory is managed in 4 KB **pages**; each page table entry carries a frame number, permission bits, and a **present bit**.
- **Minor fault** = mapped in RAM without disk I/O (~1 µs, normal). **Major fault** = disk read (slow; frequent ones = trouble). **SIGSEGV** = illegal access, process dies.
- Linux **over-commits**: malloc reserves address space only; frames appear at first write — and the **OOM killer** is the backstop when promises can't be kept.
- **Swap** holds evicted process pages; working set > RAM ⇒ **thrashing** (watch major faults, vmstat `si`/`so`, saturated disk).
- **Copy-on-write** lets fork share pages read-only and copy only what's written — indirection's biggest payoff.
- **VSZ** = whole virtual address space (usually huge, usually harmless). **RSS** = pages actually in RAM (the number that matters). RSS double-counts shared pages; **PSS** attributes them fairly.
- Diagnose with `/proc/<pid>/status` (VmSize/VmRSS/VmSwap), `/proc/<pid>/stat` (fault counts), and `/proc/<pid>/smaps` (per-mapping breakdown).
