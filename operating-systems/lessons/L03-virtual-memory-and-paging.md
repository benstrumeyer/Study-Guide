# L03 — Virtual Memory and Paging: Why Every Process Thinks It Owns the Machine

> **The comfortable lie**: Every process is handed a deed to a mansion with infinite rooms; the building manager (kernel + MMU) quietly maps each room to whatever real space actually exists — and you never need to know the difference, until you do.

**Tier:** Novice  ·  **Lesson handle:** A written memory-reading note for a real process — its VSZ, its RSS, the gap between them explained, and a description of what a page fault does and what would happen to that process under swap pressure.

---

## Intuition

Imagine you are a tenant moving into a new apartment building. The landlord hands you a key ring with 1,000 numbered keys. "Room 1 through Room 1,000 — they're all yours," he says. You go to try Room 1 and it opens onto a real, furnished room. You try Room 47 and there's another real room behind it. You try Room 400 and the door opens, but the room behind it is just a storeroom borrowed from the neighbor — repainted to match your wallpaper so you'd never notice.

Rooms 600 through 900 you haven't touched yet. Those doors don't lead anywhere at all, but you don't know that; you don't need to until you try to open them. When you do, the landlord races down the hall ahead of you, flings open a storage closet somewhere else in the building, slaps some wallpaper up in five seconds flat, and by the time you turn the handle the room is ready. From your perspective: seamless. From the landlord's perspective: frantic just-in-time provisioning.

That landlord is the combination of your operating system kernel and a piece of hardware called the Memory Management Unit. The keys are virtual addresses. The actual rooms are physical RAM. The wallpaper-hanging trick is a page fault. The storage closet borrowed from the neighbor is copy-on-write. And the storeroom in the basement they use when they run out of real closets is the swap partition.

This is the story of virtual memory — the single most important sleight of hand your operating system performs, the one that makes every process feel like it is the only process, the one that lets you run programs larger than physical RAM, and the one that, once you understand it, makes every memory-related metric suddenly legible.

---

## What's Actually Happening

### Virtual Addresses vs. Physical Addresses and the MMU

Every variable in your program has an address. That address is a number — on a 64-bit system, a number that can go up to somewhere around 2^48 or 2^57 depending on the architecture, an almost incomprehensibly large space. When your program says "give me the value at address 0x7fff5e3a10b8," it is using a *virtual* address. That number has no direct relationship to any slot in physical RAM.

Physical RAM is finite and shared. On a machine with 16 GB of RAM, there are roughly 4 billion 32-bit slots, or equivalently, 2^34 bytes of real storage. Every process on that machine, plus the kernel itself, must share those 2^34 bytes. But each of those processes may have virtual address spaces that are individually much larger than 16 GB — and they certainly cannot all be crammed in at once.

The resolution to this apparent paradox is translation. Every time your program accesses a virtual address, the CPU does not go directly to physical RAM. Instead, it asks a dedicated hardware unit — the Memory Management Unit, or MMU — to translate the virtual address into a physical one. The MMU checks a data structure called the page table (maintained by the kernel, stored in RAM, cached in a hardware structure called the TLB) and produces the corresponding physical address. That physical address is then used to fetch or store the actual byte.

From your program's perspective, none of this is visible. You write to address X; the byte ends up somewhere in physical RAM. You read from address X; you get it back. The translation is completely transparent.

This transparency is the foundational trick. Because each process has its own page table — its own private map from virtual to physical — two processes can both use virtual address 0x400000 and end up accessing completely different physical locations. Neither can reach the other's memory, even by accident. Memory isolation, which Rung 1 described as one of the defining properties of a process, is implemented here, at the hardware level, in the MMU.

### Pages: The Unit of Everything

Translation does not happen one byte at a time. That would be impossibly expensive. Instead, the address space is carved into fixed-size chunks called *pages*. On almost all modern systems, a page is 4,096 bytes — 4 KB. Physical RAM is likewise divided into *page frames* of the same size. The page table maps virtual pages to physical page frames.

When you access a virtual address, the MMU splits it conceptually into two parts: the high bits identify the page (the "room number"), and the low bits are the offset within that page (where in the room you are standing). The page table translates the room number from virtual to physical; the offset stays the same. The result is the physical address.

4 KB may sound small, but consider: a single page holds 4,096 characters of text, or 1,024 32-bit integers, or 512 64-bit pointers. Most allocations, most stack frames, most small objects fit within a handful of pages. For large allocations — a big array, a memory-mapped file, a shared library — many pages are mapped. The granularity is fine enough to be efficient; the unit is large enough that page table overhead stays manageable.

There is one more important detail: the page table entry for a virtual page doesn't just store the physical frame number. It also stores permission bits — readable, writable, executable — and a present bit that says whether this mapping currently points to real physical RAM. When the present bit is zero, the MMU raises an exception. That exception is the page fault, and it is the mechanism behind almost everything interesting in this lesson.

### Page Faults: The Three Kinds

A page fault is not an error. It is a signal from the hardware to the kernel saying: "I was asked to translate a virtual address, but the page table entry says there is nothing here yet. You handle it." The kernel's page fault handler wakes up, figures out what kind of fault occurred, and takes the appropriate action. There are three importantly different cases.

**Minor page fault.** The page is already in physical RAM — it just isn't mapped yet. This is the most common case. The kernel allocates a new zero-filled page (or finds the already-resident page in its internal cache), updates the page table entry to point to it, and returns. Your program resumes without ever knowing it paused. This happens thousands of times during normal startup as your program touches memory for the first time after calling malloc or mmap. A minor fault costs roughly a microsecond. Running a process generates many thousands of them; this is completely normal.

**Major page fault.** The page exists but is not in physical RAM. It might be sitting on the swap partition (evicted earlier because the system was under memory pressure), or it might be a memory-mapped file whose data hasn't been loaded yet. The kernel must issue a disk read — it asks the storage subsystem to fetch the relevant block, waits for the I/O to complete, places the page in RAM, updates the page table, and returns. This is orders of magnitude slower than a minor fault: a disk read to a spinning drive could be a millisecond; even an SSD might be tens to hundreds of microseconds. If a program is taking major faults frequently, it is thrashing — repeatedly evicting and reloading pages, turning what should be RAM-speed operations into disk-speed operations.

**Segmentation fault (SIGSEGV).** The page is not mapped at all in the process's address space, or the access violated the permission bits — writing to a read-only page, or executing data memory. The kernel has no recourse but to send the process a signal: SIGSEGV, signal 11. If the process has no handler for it, it terminates with the message "Segmentation fault (core dumped)." We will cover signals in detail in Rung 7; for now, the important point is that a segfault is what happens when a page fault has no legitimate resolution — the access was genuinely illegal.

You can observe the cumulative minor and major fault counts for any process in `/proc/<pid>/stat` (fields 10 and 12) or in the output of `ps -o min_flt,maj_flt`. On most running servers, you will see large minor counts and near-zero major counts. The moment major counts start climbing, something has gone wrong with memory sizing.

### Over-Commit: Promising More Than You Have

Here is something that surprises many developers when they first encounter it: the kernel will happily grant you a virtual address space far larger than the physical RAM available. This is called over-commit, and it is the default behavior on Linux.

When your program calls malloc for 1 GB, the C library expands the heap and the kernel notes in the page table that 1 GB of virtual address space is now nominally allocated. But it does not actually touch physical RAM. It does not zero out a gigabyte. It makes a promise: "When you first write to each page within that region, I will find you a physical frame." This lazy materialization is sometimes called demand paging.

The practical payoff is enormous. Programs that reserve large buffers but only use a fraction of them — a common pattern in dynamic languages, JVMs, and anything with a garbage collector — pay no physical memory cost for the unused portions. Shared libraries loaded by many processes each have their own virtual mapping to the same set of physical pages (until one of them writes, triggering copy-on-write). The OS can run more programs than would fit if everything were eagerly materialized.

The risk is equally real. Because the kernel promises more physical frames than exist, it is possible for a system to reach a state where it has promised memory it cannot deliver. If a process actually touches every page it was promised — a large matrix operation, an in-memory sort over a massive dataset — the kernel must find physical frames. If RAM is full and swap is also full, the kernel's last resort is the OOM killer: it selects a process (roughly the one with the largest memory footprint and lowest "don't kill me" score) and terminates it, freeing its pages for everyone else. From the program's perspective: it's running, and then it's not, and there's a line in the kernel log about "Out of Memory: Kill process X."

Over-commit is not a bug. It is a deliberate design. But it means that a successful malloc call does not guarantee that the memory will be available when you actually use it.

### Swapping: When RAM Is Full

When physical RAM fills up, the kernel needs to evict pages — move them somewhere else to free up frames for new allocations. That somewhere else is the *swap* partition (or swap file), a reserved area on disk.

The kernel runs a page replacement algorithm — broadly, it tries to evict pages that have not been accessed recently (cold pages) and keep pages that are actively in use (hot pages). An evicted page is written to swap; its page table entry is updated to record its location on disk with the present bit cleared. When something accesses that virtual address again, a major page fault occurs, the page is read back from disk into a free frame, and the page table is updated.

This mechanism allows a machine to "run" more data than fits in RAM, in the same way a juggler can keep more balls "in the air" than their hands can hold. But the analogy reveals the cost: the moment a ball goes to the floor, you have to stoop and pick it up. Disk I/O is the stoop. If only occasional pages need to be evicted and re-read, the system hums along. If the working set — the set of pages your programs actively need at any moment — exceeds physical RAM, you enter a death spiral called *thrashing*: the kernel evicts a page, a program immediately faults it back, evicting another page, which is immediately faulted back, and so on. The CPU spends nearly all its time handling major faults, and effective throughput collapses to near zero.

The tell for a swapping machine is high major fault counts, high `si` and `so` values in the output of vmstat (swap-in and swap-out rates), slow response times across the board, and disk activity at near-100% even though nothing obviously disk-heavy is happening. A machine that swaps occasionally is coping. A machine that swaps continuously is drowning.

### Copy-on-Write: A Payoff of Indirection

One elegant benefit of the virtual-to-physical indirection deserves mention here, even though we will explore it more deeply in Rung 7 when we cover fork.

When a process calls fork, the OS creates a child process. The child needs its own address space — it should not see the parent's future writes. But copying all of the parent's resident pages would be expensive, especially if the child immediately calls exec and throws most of that memory away.

Instead, the kernel sets up the child with page table entries that point to all the same physical frames as the parent, but marks those entries read-only. Both parent and child share the same physical pages. Only when either one attempts to write to a shared page does the kernel intervene: it makes a copy of that single page, gives the writer its own private copy, and marks it writable. The other process's mapping still points to the original. This is copy-on-write (COW): physical copying is deferred until a write actually happens, and only the written page is copied, not the whole address space.

This is only possible because of the indirection layer. Virtual addresses let parent and child share the same page without either knowing the other exists. The permission bits trigger the copy at the last possible moment. The result is that fork is cheap, exec-after-fork is very cheap, and memory is shared until it genuinely needs to diverge.

### The Spectrum: Four States a Page Can Be In

Understanding virtual memory fully means understanding that a virtual page can exist in four meaningful states:

**Untouched-mapped.** The kernel has created a page table entry — perhaps because malloc was called, or mmap was called, or a shared library was loaded — but the page has never been accessed. The present bit is zero. There is no physical frame backing it. It contributes to VSZ but not RSS. It costs almost nothing.

**Resident.** The page has been accessed at least once. A physical frame has been assigned. It contributes to both VSZ and RSS. It is in RAM, readable and writable at hardware speed.

**Swapped-out.** The page was once resident but was evicted under memory pressure. The kernel wrote it to swap and reclaimed the frame. It still contributes to VSZ (the mapping exists) but not to RSS (the frame is gone). Accessing it will cause a major page fault.

**Shared / copy-on-write.** The page is resident and backed by a physical frame, but the frame is also mapped by one or more other processes. Typical examples: shared library code, forked child before first write. It contributes to RSS (in the sense that the frame is in use) but accounting gets complicated — each process counts the page in its RSS, even though only one physical frame exists. Tools like `pmap -x` and smaps-based accounting (proportional set size, PSS) try to attribute shared pages fairly.

---

## Reading the Numbers: VSZ vs RSS

Open a terminal and run `top`. Look at the VIRT and RES columns. Those are VSZ and RSS.

**VSZ (Virtual Size)** — the total size of the process's virtual address space. Every mapping is included: the program text (executable code), all loaded shared libraries, the heap (all of it, including the parts malloc has given out but never been touched), the stack, memory-mapped files whether they've been read or not, and any other mmap regions. VSZ can be enormous. A JVM starting up may show 4–8 GB of VSZ on a machine with only 16 GB of RAM. A Node.js server may show 1–2 GB of VSZ. This is not a problem. Most of that VSZ is untouched mappings, shared library code, and garbage collector metadata structures that were reserved but not materialized.

**RSS (Resident Set Size)** — the number of physical page frames currently backing that process's virtual pages. This is the number that actually matters for "is this process eating my RAM." RSS only counts pages that are currently in RAM, not pages swapped out and not pages that have never been touched. It does double-count shared pages: if a 50 MB shared library is used by 100 processes, each of those 100 processes will show 50 MB of RSS attributed to that library, but only one copy of the library exists in physical RAM.

The gap between VSZ and RSS is usually large and usually benign. A large gap means:
- Shared libraries mapped but counted once in physical RAM, many times in VSZ.
- Heap or mmap regions allocated by the allocator but not yet written to (over-committed).
- Memory-mapped files partially resident.
- Stack pages reserved but only the top few actually touched.

Panic about RSS when it grows unboundedly over time, especially if you're not allocating more data. That is a memory leak. Panic about RSS when it approaches the machine's available RAM — that's when you start to risk swap pressure. Ignore VSZ for capacity planning purposes.

There is a more accurate metric than RSS called **PSS (Proportional Set Size)**, visible via `/proc/<pid>/smaps_rollup` on Linux. PSS divides shared pages proportionally: if a page is shared by 10 processes, each gets 1/10 of it attributed to their PSS. PSS gives a fairer picture of what each process "truly costs." But for day-to-day diagnostics, RSS is the right first number to look at.

You can read memory numbers in several ways:

```
# In top or htop: VIRT = VSZ, RES = RSS
top -p <pid>

# In /proc for a specific process:
cat /proc/<pid>/status
# Look for: VmSize (VSZ), VmRSS (RSS), VmSwap (swapped pages)

# For a per-mapping breakdown:
cat /proc/<pid>/smaps
```

The `smaps` output is rich: each mapping (shared library, heap, stack, anonymous mmap) gets its own entry showing Size (VSZ contribution), Rss (resident), Pss (proportional), Shared_Clean, Shared_Dirty, Private_Clean, Private_Dirty, and Swap. Reading smaps for a process that is using more memory than expected is one of the most effective debugging moves in this domain.

---

## The Workflow (Copy This)

This is a reproducible procedure for understanding a process's memory footprint. Run it against any server process you care about.

1. **Pick your process.** Find its PID with `pgrep -f <process-name>` or by looking in `top`. Let's call it `$PID`.

2. **Read the headline numbers.** Run `cat /proc/$PID/status | grep -E 'VmSize|VmRSS|VmSwap'`. Note three values: VmSize (VSZ, total virtual), VmRSS (resident), VmSwap (currently swapped out). Alternatively, in `top`, press `1` to see per-CPU usage, find your process, and read VIRT and RES.

3. **Calculate the gap.** Subtract RSS from VSZ. If the gap is large (common: 10x or more), make a mental note of whether this is expected. A JVM, Python runtime, or Node process will always show a large gap because of shared library mappings and reserved-but-untouched heap.

4. **Check for swap.** If VmSwap is non-zero, this process has pages on swap. Even a small amount is worth noting — it means the kernel judged some of this process's pages cold enough to evict. Under memory pressure, those pages will need to be re-read from disk before they can be used again.

5. **Look at fault counts.** Run `cat /proc/$PID/stat | awk '{print "minor:", $10, "major:", $12}'`. Minor faults accumulate over a process's lifetime; a large number is normal for a long-running process. Major faults are the concern: even a few hundred can indicate intermittent swap or disk-backed mmap activity. A number in the thousands or climbing is a red flag.

6. **Drill into mappings.** Run `cat /proc/$PID/smaps | grep -A 12 'heap'` to see the heap mapping specifically. What is its Size vs Rss? A large Size with small Rss means the allocator has reserved space that hasn't been used. That's normal for most allocators. If both are large and growing over time, that's a leak candidate.

7. **Write your memory-reading note.** Use the artifact template below.

---

## Produce the Artifact

Copy and fill this template for any process you observe. The act of filling it forces you to actually look at the numbers and articulate what you see, which is more valuable than any automated monitoring chart.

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
Fix: VSZ is almost always misleading in isolation. Shared library mappings, JVM heap reservations, memory-mapped file regions, and allocator-reserved-but-untouched space all inflate VSZ without using RAM. Always look at RSS. If RSS is stable and reasonable, VSZ is irrelevant to your capacity concerns. Report both numbers together and explain the gap before drawing any conclusions.

**Pitfall 2: Assuming RSS Equals Memory Allocated by Your Language**
The tell: your application's internal allocator says it's using 200 MB, but RSS shows 400 MB, and you conclude there's a 200 MB mystery leak.
Fix: RSS counts all physical pages backing the process, including shared library code (libc, libstdc++, your framework's .so files), the stack, memory-mapped configuration files, and any JIT-compiled code pages. The allocator's reported usage reflects only heap objects. The "extra" RSS is almost certainly legitimate and shared with other processes on the system. Use smaps or a heap profiler to account for the difference before concluding there is a leak.

**Pitfall 3: Thinking free() Instantly Returns Memory to the OS**
The tell: you call free() or delete[] on a large buffer, check RSS immediately, and see it hasn't dropped. You conclude the runtime is leaking memory.
Fix: This is a deep topic we will cover in Rung 4, but briefly: most allocators maintain a pool of freed-but-not-yet-returned memory for reuse. Returning pages to the OS via brk or madvise MADV_FREE costs a syscall and potentially a TLB flush, so allocators batch that operation or do it lazily. RSS often drops only after the allocator returns pages to the OS, which may be delayed by seconds or never happen if the process will likely allocate again soon. To verify a true leak, watch RSS trend over time and across multiple allocation cycles — not point-in-time snapshots.

**Pitfall 4: Reading Swap Usage as Healthy Caching (Conflating with Page Cache)**
The tell: you see swap usage and conclude "the OS is just using swap as extra cache, that's fine."
Fix: The OS does use RAM as a page cache for disk files — keeping recently read file data in memory so future reads are fast. That behavior is healthy and the numbers appear in `free` as "buff/cache." Swap is different: it holds pages that were evicted *from process working sets* because RAM ran short. Swap usage means your processes have live data sitting on disk. Any access to those pages incurs a major fault. Never mistake swap utilization for healthy caching behavior. They are structurally different phenomena with different performance implications.

**Pitfall 5: Equating Page Fault with Error**
The tell: you see thousands of page faults in profiling output or in `/proc/<pid>/stat` and immediately assume the application has a bug.
Fix: Minor page faults are the normal, expected mechanism by which a process acquires physical memory on first touch. Every newly allocated page, every stack frame expansion, every shared library page first accessed will generate a minor fault. A long-running server might accumulate millions of minor faults over its lifetime, almost all of them at startup or during initial workload ramp. Minor faults at steady state that are *stable* are nothing to worry about. Concern is warranted only when major faults are nonzero and growing (indicating swap activity), or when minor fault rate is inexplicably high at steady state (which can indicate a workload pattern that keeps touching cold memory).

**Pitfall 6: Forgetting That RSS Double-Counts Shared Pages**
The tell: you add up RSS across all processes on a machine, get a number larger than total physical RAM, and conclude the machine is in a terrible state.
Fix: RSS is per-process and counts shared pages (shared libraries, forked children with unwritten COW pages) once per process, even though only one physical frame exists. If three processes each report 100 MB RSS and share a 60 MB library, the combined RSS is 300 MB but physical RAM consumed is only 300 - 2*60 = 180 MB for the non-shared portions plus 60 MB shared = 240 MB. The true physical RAM committed is what `free` shows as "used" minus "buff/cache." Use PSS (from smaps) for accurate per-process attribution.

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

## Going Deeper

**Read:**
- The `proc(5)` man page — especially the `/proc/<pid>/status` and `/proc/<pid>/smaps` sections — is the authoritative reference for what every field means. Reading it once carefully is worth more than ten blog posts.
- Brendan Gregg's *Systems Performance* (chapters on memory) covers these metrics in production context, including how to use `vmstat`, `sar`, and tracing tools to diagnose memory pressure. His blog posts on page fault tracing are freely available and precise.
- The kernel documentation on memory overcommit (`Documentation/vm/overcommit-accounting.rst` in the Linux source tree) explains the three overcommit modes and when to change them.

**Practice:**
- Run a long-lived process (a local server, a JVM process) and observe its RSS over time. Does it grow? Stabilize? At what point?
- Write a small program (any language) that allocates a large buffer and compare VSZ and RSS before and after you actually write to each page. Watch RSS jump the moment you touch memory.
- Read `/proc/self/smaps` from a running process (you can do this in any language by opening the file and reading it). Identify the heap, stack, and shared library mappings. Note their Size vs Rss.

**Bridge to Rung 4:**
Now that you know every process has a virtual address space, the natural next question is: what is *inside* that address space? How is it organized? Where does your code live? Where do local variables go? Where do heap allocations go, and why does a stack overflow crash differently from a heap overflow?

Rung 4 — *The Stack, the Heap, and Where Your Variables Live* — answers exactly that. It picks up where this lesson ends: we have an address space; now we will see the regions it is divided into (text, data, BSS, heap, stack, mmap), understand why the stack grows downward and the heap grows upward, and explain why `free()` doesn't always return memory to the OS immediately (the answer lives at the boundary between the heap allocator and the kernel's brk/mmap calls). Everything in Rung 4 is built on the foundation laid here.
