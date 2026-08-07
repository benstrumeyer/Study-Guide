# Memory: Virtual Memory, Page Cache, and the OOM Killer

> **Linux promises memory it does not have**: every allocation succeeds on credit, and when the bill comes due the kernel picks a process and kills it.

**Tier:** Intermediate  ·  **Lesson handle:** Take a container that exits 137 with no application logs and prove, from `dmesg` and the cgroup's `memory.events`, exactly what was killed and why.

---

## Intuition

Think of a bank that hands out account balances on request. You ask for a $10 billion balance, the teller says yes, writes the number in your passbook, and waves you out. She has not moved a cent. The passbook is a promise, not money. Only when you try to *withdraw* — a hundred dollars at a time — does the bank go find real cash. This works because almost nobody withdraws their whole balance, so the bank can promise far more than it holds.

That is `malloc`. When your process asks for a gigabyte, the kernel updates a map — "you may use these addresses" — and returns a pointer. No physical memory changed hands. The first time you *write* to one of those addresses, the CPU faults, the kernel finds a free physical page, wires it into your address space, and lets the write proceed. Allocation is a promise; touching is a withdrawal. A C program can `malloc` more RAM than the machine has and look fine right up until it doesn't.

Now the problem. The bank promised more than it holds, and one day enough customers show up at once. A real bank would fail your withdrawal and hand you an error. The kernel cannot. Your withdrawal is a *memory write* — a `mov` instruction — and there is no way to return an error code from `mov`. The instruction must complete or the process must die. So the kernel does the only thing left: it looks around the room, picks somebody, and shoots them. The OOM killer exists as the direct, unavoidable consequence of having said "yes" earlier.

Meanwhile the bank lends out the idle cash. Every file you read gets kept in RAM in case you read it again — the page cache. This is why `free -h` on a healthy box looks alarming: almost nothing is "free," because free memory is memory doing nothing, and the kernel considers that waste. Nearly all of it is cache, and cache is instantly reclaimable. The number that matters is `available`, not `free`. Most Linux memory panics are somebody reading the wrong column.

Here is where the model breaks in a container. A container is not a VM — it is a set of accounting rules applied to ordinary host processes, and your cgroup counts *your page cache against your limit*. So a process that reads a large file, touching nothing but the kernel's own cache, walks `memory.current` up to `memory.max` and gets killed. Not for allocating. For reading. And because the cgroup OOM killer usually finds PID 1 — your app — the container dies with exit 137 and writes nothing to its own logs: no exception, no stack, no chance. Just a SIGKILL from outside. That symptom is the most common production memory incident you will meet, and the rest of this lesson is about reading the evidence it leaves.

---

## What's actually happening

### Every process gets its own fictional universe

A process does not see physical RAM. It sees a **virtual address space** — on x86-64, 128 TiB of user addresses that are its own private fiction. Two processes can both hold a valid pointer to `0x7f0000000000` pointing at entirely different physical bytes. The mapping is per-process.

```
 Virtual address space of one process (x86-64, simplified)

 0xffffffffffffffff ┌────────────────────────────┐
                    │       kernel space         │ mapped in every process,
                    │                            │ inaccessible from ring 3
 0x00007fffffffffff ├────────────────────────────┤
                    │          [stack]  ↓        │ grows DOWN (ulimit -s)
                    │     (huge unmapped gap)    │ a fault here = SIGSEGV
                    │        mmap region ↑       │ ← grows UP: libc.so,
                    │  MAP_ANONYMOUS big allocs, │   thread stacks,
                    │  malloc arenas             │   malloc arenas
                    ├────────────────────────────┤
                    │          [heap]   ↑        │ grows UP via brk/sbrk
                    ├────────────────────────────┤
                    │  .bss  .data .rodata .text │ statics / globals /
                    │                            │ constants / code (r-x)
 0x0000000000400000 ├────────────────────────────┤
 0x0000000000000000 └────────────────────────────┘ NULL page: unmapped on
                                                   purpose, so *NULL faults
```

Each line of `/proc/self/maps` is one **VMA** (virtual memory area) — a contiguous run of addresses with one set of permissions and one backing. `/proc/self/smaps_rollup` gives you the same thing summed: `Rss`, `Pss`, `Shared_*`, `Private_*`.

Note what the layout tells you: `.text` is `r-x` and file-backed by your binary, so it lives in the **page cache**, and every copy of your process shares those exact physical pages. Heap and anonymous `mmap` regions are backed by nothing until touched.

### Virtual → physical, and where the page cache lives

The **MMU** translates every access using **page tables** the kernel builds — a 4- or 5-level radix tree on x86-64, rooted in `CR3`, reloaded on context switch. Translations cache in the **TLB**; a miss costs a page-table walk, in hardware, invisible to you. What is visible is what happens when there is no valid translation: a **page fault**, a hardware trap into the kernel.

```
   Process A                 Process B                Process C
  ┌───┬───┬───┐             ┌───┬───┬───┐            ┌───┬───┬───┐
  │ a │ b │ c │             │ d │ e │ f │            │ g │ h │ i │
  └─┬─┴─┬─┴─┬─┘             └─┬─┴─┬─┴─┬─┘            └─┬─┴─┬─┴─┬─┘
    │   │   └──── page tables (per process, walked by the MMU) ─────┘
    ▼   ▼                     ▼   ▼                    ▼   ▼
 ┌──────────────────────────────────────────────────────────────────┐
 │                      PHYSICAL RAM (frames)                       │
 │  ┌────────────┐  ┌────────────┐   ┌───────────────────────────┐  │
 │  │ ANONYMOUS  │  │ ANONYMOUS  │   │        PAGE CACHE         │  │
 │  │ private A  │  │ private B  │   │  libc.so ◄── shared by    │  │
 │  │ heap/stack │  │ heap/stack │   │              A, B, and C  │  │
 │  │ backed by  │  │ backed by  │   │  app .text, data.parquet  │  │
 │  │ SWAP only  │  │ SWAP only  │   │  backed by DISK — kernel  │  │
 │  └────────────┘  └────────────┘   │  can DROP these for free  │  │
 │                                   └───────────────────────────┘  │
 └──────────────────────────────────────────────────────────────────┘
      ▲                                      ▲
      │ under pressure: must go to swap      │ under pressure: if clean, just
      │ first, or (no swap) the OOM          │ freed. If dirty, written back,
      │ killer runs                          │ then freed. Always reclaimable.
```

That asymmetry is the whole game. **Anonymous** pages (heap, stack, `MAP_ANONYMOUS`) have nowhere to go except swap. **File-backed** pages can always be dropped, because disk holds the authoritative copy. With swap off, anonymous memory is *unreclaimable*, and pressure has exactly one release valve: killing something.

### Minor faults, major faults, and thrashing

A **minor fault** means the page is in RAM but not in *your* page table — first touch of a fresh anonymous page, or mapping a file already cached. Microseconds; thousands per second is normal. A **major fault** means the page is not in RAM at all: the kernel does disk I/O and your thread *blocks*. Milliseconds — four orders of magnitude worse. That is a read from swap, or a first read of an uncached file.

```bash
ps -o pid,comm,min_flt,maj_flt -p $(pgrep -f node | head -1)   # cumulative since start
# the RATE is the signal, the total is not — sample twice, ten seconds apart
```

A steady stream of major faults after warmup means **thrashing**: the working set no longer fits, so pages get evicted and immediately faulted back. Throughput collapses while CPU looks *idle*, because everyone is blocked on I/O. High minor faults are a non-event; major faults per second is what tells you.

### Demand paging and overcommit — why the OOM killer must exist

Large `malloc` calls `mmap(NULL, size, PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_ANONYMOUS, -1, 0)`, which creates a VMA and returns. No physical pages. This is **demand paging**. Small allocations come from the heap via `brk`/`sbrk`; glibc's `M_MMAP_THRESHOLD` is ~128 KiB, above which it goes straight to `mmap`.

```bash
sysctl vm.overcommit_memory     # 0 = heuristic (default): refuse only absurd requests
                                # 1 = always overcommit, never refuse
                                # 2 = strict: commit ≤ swap + overcommit_ratio% of RAM
grep -E 'CommitLimit|Committed_AS' /proc/meminfo
```

Mode 0 — the default nearly everywhere — means `malloc` essentially never returns `NULL`. Your careful `if (!p) return -ENOMEM;` is dead code. That is the trade: lazy allocation, cheap `fork`, and sparse arrays for free; the price is that failure cannot be delivered at allocation time, so it arrives later, by SIGKILL, to a process the kernel chooses. **Only mode 2 gives honest allocation failures**, and almost nobody runs it, because it makes fork-heavy and sparse workloads fail constantly.

### VIRT vs RES vs SHR, and why you must not sum RSS

**VIRT** is total virtual address space mapped — untouched allocations, every shared library, file mappings never read. Essentially meaningless; the Go runtime reserves huge VIRT by design. **RES/RSS** is the resident set: physical pages in this process's page tables, closer to real but counting *every* shared page at full weight. **SHR** is the shareable portion of RSS. Three Node processes at 300 MB RSS each are not using 900 MB. They each map the same ~40 MB of libc, V8 `.text`, and binary pages, and each RSS counts all of it. Sum RSS across a tree and you overcount, sometimes wildly. Use **PSS** — proportional set size — which divides each shared page by its sharer count, and is therefore summable:

```bash
grep -E '^(Rss|Pss|Shared_Clean|Private_Dirty)' /proc/1234/smaps_rollup

for p in $(pgrep -f myapp); do
  awk '/^Pss:/ {s+=$2} END {print s}' /proc/$p/smaps_rollup 2>/dev/null
done | awk '{t+=$1} END {printf "PSS total: %.1f MiB\n", t/1024}'
```

`Private_Dirty` is the other honest number: pages only this process has, which cannot be dropped. That is what a real leak grows.

### Free memory is wasted memory

```bash
free -h
#               total        used        free      shared  buff/cache   available
# Mem:           31Gi       6.1Gi       412Mi       210Mi        25Gi        24Gi
```

`free` is 412 MiB and people file a ticket. Do not. That 25 GiB of `buff/cache` is page cache the kernel holds because holding it is free and dropping it takes microseconds. **`available` is the only column that matters** — the kernel's estimate of what a new workload could get without swapping, roughly free plus reclaimable cache. 24 GiB available is a healthy box. In `/proc/meminfo`, `AnonPages` is the part that *cannot* be reclaimed without swap. The container twist: **a cgroup's `memory.current` includes its page cache.** Reading a 2 GiB file in a 512 MiB container drives it toward the limit. The kernel will normally reclaim that clean cache instead of killing you — but if you also hold anonymous memory near the limit, reclaim runs out of easy targets and the OOM killer fires. Your container dies while "just reading files."

### The OOM killer: global vs cgroup

Two different killers; confusing them costs hours. The **global OOM killer** fires when the whole machine is out of memory and reclaim failed. The kernel scores *every* process, roughly proportional to RSS+swap as a fraction of total, adjusted by `oom_score_adj` (`/proc/PID/oom_score` is the resulting 0–1000 rank; `oom_score_adj` is your ±1000 thumb on the scale). It is rare on a healthy node, and it usually kills something *other* than the process at fault, because it targets the biggest, not the guiltiest.

The **cgroup OOM killer** fires when your cgroup hit `memory.max`, in-cgroup reclaim failed, and the kernel kills a process *inside that cgroup only*. The host is fine; nothing else notices. In a container the cgroup limit is hit long before the host runs out, so **this is the one you will meet** — and since a container often has exactly one real process, the victim is PID 1. PID 1 dies to SIGKILL → container exits 137 (128 + 9) → the orchestrator restarts it → your logs contain nothing, because SIGKILL is not catchable and nothing unwound.

Cgroup *mechanics* — hierarchy, controllers, delegation, enforcement — are L09's subject; here you use them as instruments. For where to *set* limits, see [`../../docker/_index.md`](../../docker/_index.md) and [`../../kubernetes/_index.md`](../../kubernetes/_index.md).

### memory.max vs memory.high, and PSI

```bash
CG=/sys/fs/cgroup           # inside a container this is your own cgroup root
cat $CG/memory.current      # bytes in use RIGHT NOW — includes page cache
cat $CG/memory.peak         # high-water mark; write anything to reset
cat $CG/memory.max          # hard ceiling. Exceed → reclaim → OOM kill in cgroup
cat $CG/memory.high         # soft ceiling. Exceed → throttle + reclaim, NEVER OOM
cat $CG/memory.events       # low/high/max/oom/oom_kill counters
cat $CG/memory.pressure     # PSI, scoped to this cgroup
```

`memory.max` is the hard limit — what `docker run -m` and a Kubernetes memory *limit* set. Breach it and the kernel reclaims; if reclaim cannot keep up, it kills. **`memory.high` is the underused good idea**: breach it and processes are throttled and put under heavy reclaim pressure — the OOM killer is never invoked. The workload goes slow instead of dying, giving monitoring, an autoscaler, or on-call a window to react. Set `memory.high` below `memory.max` and you convert a hard kill into an observable slowdown with a hard backstop. In `memory.events`, **`oom_kill` counts processes killed by any OOM killer in this cgroup** — the cleanest post-mortem signal there is. **PSI** (pressure stall information) is the modern "am I in trouble" signal, at `/proc/pressure/memory` globally and `memory.pressure` per cgroup:

```
some avg10=0.00 avg60=0.12 avg300=0.31 total=1290334
full avg10=0.00 avg60=0.00 avg300=0.05 total=112893
```

`some` is the share of time at least one task was stalled on memory; `full` is the share where *every* non-idle task was stalled — that is thrashing, with wasted CPU cycles. Load average tells you nothing about memory. `full avg10` climbing above zero tells you precisely that you are about to have a bad time, minutes before the kill. Alert on it.

### Swap and swappiness

Swap lets anonymous pages be evicted to disk. Without it, anon memory is pinned and pressure has one outlet: the killer.

```bash
swapon --show
sysctl vm.swappiness    # 0..200; 60 typical. Higher = more willing to evict anon
                        # rather than page cache. It is a RATIO, not a switch.
```

Swap is not evil; *thrashing* is evil, and swap makes thrashing possible where it wasn't. **zswap** is the good middle: a compressed RAM cache in front of the swap device, so cold pages get compressed rather than written to disk, and only the genuinely cold spill. Kubernetes historically required swap off — the kubelet refuses to start on a swap-enabled node — because swap makes limits and QoS unpredictable. **This changed.** `NodeSwap` went GA in Kubernetes v1.34, but read the defaults: swap is still **disabled for workloads by default** (`memorySwap.swapBehavior: NoSwap`), the kubelet still **won't start on a swap node unless you set `failSwapOn: false`**, `LimitedSwap` requires cgroup v2, and even then only Burstable-QoS, non-high-priority pods may swap, with their allowance derived from their memory request. The capability is stable; your cluster almost certainly still has swap off.

### Runtimes reading the wrong number

`/proc/meminfo` inside a container **shows the host's memory** — it is not namespaced. So `free`, `os.totalmem()` in Node, and anything else naively reading it sees 128 GiB while your limit is 512 MiB. A runtime sizing its heap from that will grow past the cgroup limit and be killed. Modern runtimes are cgroup-aware, and you should know exactly *how*:

- **Node.js** has been container-aware since v12; it reads the cgroup limit (`memory.max` on v2) and sizes V8's old space at roughly **50% of the container limit, plateauing near 2 GB** (1 Gi → ~520 Mi heap; 4 Gi → ~2080 Mi; 8 Gi → still ~2080 Mi). Node 24 adds `--max-old-space-size-percentage`. Caveats that bite: older Node bundled a libuv without cgroup **v2** support and read *host* memory instead (nodejs#47259) — a real trap on pinned old images; `os.totalmem()` reports the host in every version; and **V8 heap is not RSS** — `Buffer`s, worker threads, and native addons live outside old space.
- **.NET Core 3.0+** sets `GCHeapHardLimit` to **max(20 MB, 75% of the container limit)** and throws a clean `OutOfMemoryException` rather than being killed — provided nothing else eats the other 25%. Tunable via `GCHeapHardLimitPercent`.

The classic incident is now usually self-inflicted. Limit 512 Mi, someone sets `--max-old-space-size=512` "to use the whole container," V8 now believes it may fill the entire limit, and RSS = heap + Buffers + native + stacks blows past it. The kernel kills PID 1 before V8 hits its own ceiling, so you get exit 137 instead of the clean `JavaScript heap out of memory` you expected. Leave headroom: heap ≈ 70–75% of the limit, less with heavy Buffer use.

### RSS growth that is not a leak

glibc `malloc` creates a **per-thread arena** when it detects mutex contention, up to **8 × CPU cores** by default. Each arena is its own region that grows and is *not returned to the OS* when a thread exits — it is marked free and retained. A 64-core box plus a thread pool plus a fragmenting workload gives sawtooth-then-plateau RSS that looks exactly like a leak. `MALLOC_ARENA_MAX=2 ./myapp` trades allocator contention for RSS predictability; `malloc_trim(0)` can return freed-but-retained memory, but only when fragmentation permits. **musl** (Alpine) has a simpler allocator, far less arena bloat, nothing like `malloc_trim` to lean on, and materially worse multithreaded allocation throughput — Alpine "using less memory" and "being mysteriously slower under thread pressure" are the same fact. The test for a real leak is `Private_Dirty` growing monotonically across load cycles, not RSS.

---

## The workflow (copy this)

The box or container is OOMing. Run these in order; stop when the evidence is conclusive.

1. **Read the right column.** `free -h` — ignore `free`, look at `available`. If `available` is healthy, the host is not your problem and you are chasing a cgroup limit. Go to step 3.

2. **Ask the kernel whether it killed anyone.** `dmesg -T | grep -i -E 'oom|killed process'` — ground truth, and `-T` gives wall-clock timestamps to correlate with the incident. Nothing here means nothing was OOM-killed; look for a segfault or a clean exit instead.

3. **Check the cgroup's own counters.** Inside the container:
   ```bash
   cat /sys/fs/cgroup/memory.current /sys/fs/cgroup/memory.max /sys/fs/cgroup/memory.peak
   cat /sys/fs/cgroup/memory.events   # oom_kill > 0 → confirmed, and how many times
   ```
   From the host: `docker inspect <id> --format '{{.State.OOMKilled}} {{.State.ExitCode}}'`, or `kubectl describe pod <p>` → `Last State: Terminated, Reason: OOMKilled`.

4. **Find who actually holds the memory** — with PSS, not RSS:
   ```bash
   for p in $(ls /proc | grep -E '^[0-9]+$'); do
     [ -r /proc/$p/smaps_rollup ] && awk -v p=$p '/^Pss:/ {s+=$2} END \
       {if (s>10000) printf "%8.1f MiB  pid %s\n", s/1024, p}' /proc/$p/smaps_rollup
   done 2>/dev/null | sort -rn
   ```
   Then `grep Private_Dirty /proc/<pid>/smaps_rollup` on the winner — the unreclaimable part.

5. **Check pressure, not load.** `cat /proc/pressure/memory` (or the cgroup's `memory.pressure`). `full avg10` above ~5 means you are thrashing right now; `some avg60` trending up means you are heading there. Load average will not tell you this.

6. **Confirm thrashing with major faults.** `ps -o pid,comm,min_flt,maj_flt -p <pid>` twice, ten seconds apart. Rising `maj_flt` after warmup = the working set does not fit. Rising `min_flt` alone = normal.

7. **Separate cache from anon.** `grep -E '^(anon|file|slab) ' /sys/fs/cgroup/memory.stat`. If `file` dominates, your "memory problem" is page cache and the limit is too tight for your I/O pattern — raise it, or use `posix_fadvise(POSIX_FADV_DONTNEED)`. If `anon` dominates, it is your heap and you have a real allocation problem.

8. **Install the early-warning valve.** Set `memory.high` to ~80% of `memory.max` so the next occurrence throttles and shows up in `memory.events` `high` before it kills anything.

---

## Produce the artifact

A program that allocates and *touches* memory, run under a hard cgroup limit, so you can watch every signal fire. **`eat.c`** allocates 10 MiB at a time and writes to every page — touching is the point; without the write, nothing is charged:

```c
// gcc -O0 -o eat eat.c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>

#define CHUNK (10 * 1024 * 1024)

int main(void) {
    long total = 0;
    setvbuf(stdout, NULL, _IONBF, 0);
    for (;;) {
        char *p = malloc(CHUNK);
        if (!p) { printf("malloc returned NULL at %ld MiB\n", total); return 1; }
        memset(p, 1, CHUNK);          // ← the withdrawal. Faults in 2560 pages.
        total += CHUNK / (1024*1024);
        printf("touched %ld MiB\n", total);
        usleep(100000);
    }
}
```

Run it under a 100 MiB hard limit:

```bash
gcc -O0 -o eat eat.c

# systemd (no Docker needed):
systemd-run --user --scope -p MemoryMax=100M -p MemorySwapMax=0 ./eat; echo "exit=$?"

# or Docker:
docker run --rm -m 100m --memory-swap 100m -v "$PWD:/w" -w /w gcc:13 \
  bash -c 'gcc -O0 -o eat eat.c && ./eat'; echo "exit=$?"

# touched 10 MiB ... touched 90 MiB
# Killed
# exit=137
```

Note what did **not** happen: `malloc` never returned NULL. The program was never told anything. It was executing `memset` and ceased to exist. Collect the evidence:

```bash
dmesg -T | grep -i -A2 'killed process' | tail -5
# [Thu Jul 16 09:14:22 2026] Memory cgroup out of memory: Killed process 48211 (eat)
#   total-vm:106284kB, anon-rss:100120kB, file-rss:1284kB, shmem-rss:0kB,
#   UID:1000 pgtables:264kB oom_score_adj:0

cat /sys/fs/cgroup/user.slice/.../[the scope]/memory.events
# low 0 / high 0
# max 187          ← hit the ceiling 187 times; reclaim bought time, then ran out
# oom 1
# oom_kill 1       ← this line is the whole investigation
```

Then prove `memory.high` changes the outcome:

```bash
systemd-run --user --scope -p MemoryHigh=60M -p MemoryMax=100M -p MemorySwapMax=0 ./eat
```

It crawls past 60 MiB — throttled, heavily reclaimed, `memory.events` `high` climbing — instead of dying at the wall. It still eventually dies at 100 MiB (this program is unreclaimable by construction), but a real workload with reclaimable pages would slow down and survive, and your alert would fire on `high` long before `oom_kill`.

### Step-by-step trace

Dissecting that `dmesg` line field by field, because this is the artifact you paste into an incident channel:

- **`Memory cgroup out of memory`** — the decisive words. **Cgroup** killer, not global. The host had memory to spare; *your limit* was the binding constraint. Had it read `Out of memory: Killed process ...` with no `Memory cgroup` prefix, the whole machine was exhausted and you would be investigating the node, not the app.
- **`Killed process 48211 (eat)`** — the victim's PID and comm. In a container this is very often PID 1 as seen inside the namespace (dmesg prints the host PID). If the name surprises you — you expected the memory hog and got something else — that is the global killer's signature, choosing the biggest rather than the guiltiest.
- **`total-vm:106284kB`** — virtual size. Cosmetic. Do not reason from it. **`pgtables:264kB`** — the page tables themselves cost memory, and are charged to you.
- **`anon-rss:100120kB`** — **the number that mattered.** ~97.8 MiB of anonymous, unreclaimable, un-swappable (we set `MemorySwapMax=0`) pages against a 100 MiB limit. With swap, these would have been paged out and the process would have limped on.
- **`file-rss:1284kB`** — file-backed resident: the binary's `.text`, libc. Tiny, and reclaimable, which is why the kernel dropped it and still could not get enough.
- **`shmem-rss:0kB`** — shared memory / tmpfs. Worth checking in real incidents: a `/dev/shm` write is charged to your cgroup and is *not* reclaimable like ordinary page cache. Silent killer for anyone using tmpfs for scratch.
- **`oom_score_adj:0`** — the victim's thumb-on-scale value. Default. If you see `-998` here, something the orchestrator marked near-exempt died anyway, which is a much more serious finding.

Above these lines the kernel also dumps a task table with every candidate's `rss`, `pgtables_bytes`, and `oom_score_adj`. When the victim looks wrong, that table shows the kernel's actual scoring and usually reveals the real hog one row up.

The kill sequence end to end: `memset` writes an untouched page → MMU finds no translation → **page fault** → kernel tries to charge one page to the cgroup → `memory.current` would exceed `memory.max` → in-cgroup reclaim runs (`memory.events` `max` increments) → nothing reclaimable left, since anon with no swap has nowhere to go → cgroup OOM killer scores the cgroup's tasks → SIGKILL → `oom_kill` increments → PID 1 dies → container exits **137 = 128 + 9**. No handler ran. No log line was written. Nothing in your application could have caught this.

---

## Pitfalls

**1. Exit 137 and empty application logs**

**Symptom:** Container dies and restarts on a loop. Logs end mid-normal-operation with no error, no stack, no shutdown message. Exit code 137.

**What happens:** SIGKILL from the cgroup OOM killer. SIGKILL cannot be caught, blocked, or handled — no `process.on('SIGTERM')`, no `finally`, no flush. 137 = 128 + 9 is the shell's encoding of "died to signal 9."

**Fix:** Treat 137 as a kernel event, not an app event. `docker inspect --format '{{.State.OOMKilled}}'`, `kubectl describe pod` → `Reason: OOMKilled`, `dmesg -T | grep -i oom`, cgroup `memory.events` `oom_kill`. Confirm before reading a line of application code.

---

**2. Page cache counted against the container limit**

**Symptom:** A container that mostly reads files — log shipper, backup job, static file server — gets OOM-killed. Its heap profile is flat and tiny.

**What happens:** `memory.current` includes page cache. Reading a 5 GiB file in a 512 MiB container drives usage to the ceiling. The kernel usually reclaims that clean cache rather than killing, but combine it with anonymous memory near the limit and reclaim runs out of easy targets.

**Fix:** `grep -E '^(anon|file) ' /sys/fs/cgroup/memory.stat` — if `file` dominates, this is cache, not a leak. Raise the limit to fit the I/O pattern, or use `posix_fadvise(POSIX_FADV_DONTNEED)` / `O_DIRECT` for streaming reads you will never re-read.

---

**3. The runtime reads host memory, not your limit**

**Symptom:** Node in a 512 Mi pod reports `os.totalmem()` = 128 GiB. Or a pinned old image OOM-kills at defaults that work fine on newer tags.

**What happens:** `/proc/meminfo` is not namespaced — inside a container it shows the host. Modern Node reads the cgroup limit for heap sizing, but older builds shipped a libuv without cgroup **v2** support and fell back to host memory (nodejs#47259). `os.totalmem()` reports the host in every version.

**Fix:** Never size anything from `os.totalmem()` or `free` inside a container; read `/sys/fs/cgroup/memory.max`. Keep runtimes current. Set heap explicitly rather than trusting inference on old images.

---

**4. Summing RSS and panicking**

**Symptom:** "Our 8 workers use 300 MB each — 2.4 GB, we are about to blow the limit." The container's actual `memory.current` is 700 MB.

**What happens:** RSS counts every shared page at full weight in every process. Eight forked workers share one copy of libc, the runtime `.text`, and copy-on-write parent pages. You counted them eight times.

**Fix:** Sum **PSS** from `/proc/PID/smaps_rollup`, which divides shared pages by sharer count and is additive. Cross-check against the cgroup's `memory.current` — the number the kernel actually enforces.

---

**5. Assuming a failed allocation will be reported**

**Symptom:** Your `if (ptr == NULL)` / `catch (OutOfMemoryError)` path has never executed in production, yet you keep getting killed.

**What happens:** `vm.overcommit_memory=0` means the kernel says yes to nearly everything. Failure is not delivered at `malloc` — it arrives later, by SIGKILL, to a process the kernel picks, possibly not yours.

**Fix:** Stop designing for graceful allocation failure on Linux; it does not arrive. Design for being killed: idempotent work, checkpoints, fast restarts. Use a cgroup limit *plus* `memory.high` as the real backpressure. Runtimes with their own hard heap limit (.NET's `GCHeapHardLimit`, V8's old-space cap) can give a catchable error — but only if the runtime limit sits *below* the cgroup limit with headroom.

---

**6. Swap off means no grace period**

**Symptom:** Memory looks fine, then the process is gone with zero warning. No slow degradation, no chance to alert.

**What happens:** With swap off, anonymous pages are unreclaimable. The kernel's only options are "reclaim page cache" and "kill." Once cache is drained it goes from healthy to dead with no intermediate state. Kubernetes nodes are still this way by default — `NodeSwap` is GA as of v1.34, but the default is `NoSwap` and the kubelet still refuses to start on a swap node without `failSwapOn: false`.

**Fix:** Do not fix this by casually enabling swap on a k8s node. Get your grace period from `memory.high` (throttle before kill) and PSI alerting on `memory.pressure` — both give the warning window swap used to provide, without the thrashing.

---

**7. Allocator arena growth mistaken for a leak**

**Symptom:** RSS climbs over hours and plateaus. Heap profiler shows flat live-object counts. Restarting "fixes" it. Worse on high-core hosts.

**What happens:** glibc `malloc` spawns up to **8 × CPU cores** arenas under thread contention, each an independent region. Freed memory returns to its arena, not to the OS; arenas of exited threads are retained, not unmapped.

**Fix:** Confirm with `Private_Dirty` in `smaps_rollup` — a true leak grows it monotonically across load cycles; arena bloat plateaus. Then `MALLOC_ARENA_MAX=2` (or 4), or `malloc_trim(0)` at idle, or switch to jemalloc/tcmalloc. musl/Alpine has far less arena bloat but materially worse multithreaded allocation throughput — that is the trade, not a free win.

---

**8. Setting memory.max without memory.high**

**Symptom:** Every memory incident is a hard kill. You learn about it from the restart count, never in advance.

**What happens:** `docker run -m` and a Kubernetes memory limit set only `memory.max`. That is a cliff: fine, fine, fine, dead. Nothing observes the approach.

**Fix:** Set `memory.high` to ~80% of `memory.max` (`docker run --memory-reservation`, systemd `MemoryHigh=`, or write the file directly). Breaching `high` throttles and reclaims and **never invokes the OOM killer**, converting a cliff into a slope. Alert on `memory.events` `high` incrementing and on PSI `some avg60` — both fire minutes before `oom_kill` would.

---

## Coming from Windows

**The headline: Windows reserves, then refuses. Linux promises, then executes.**

Windows tracks **commit charge** — a global budget equal to physical RAM plus the pagefile. Every private allocation is charged against it *at allocation time*. When the commit limit is reached, `VirtualAlloc` returns NULL, `new` throws `bad_alloc`, C# throws `OutOfMemoryException`. The allocation *fails*, in your code, on your thread, at the point of the call, and you can catch it and do something reasonable. This is why **Windows has no OOM killer and does not need one**: it never made a promise it could not keep. The cost is that Windows must reserve pagefile space it will probably never use — which is why "Windows needs a pagefile even with 64 GB of RAM" is true. The pagefile is backing for *commit*, not just for paging.

Linux inverted the trade. It says yes to everything, gets lazy allocation and cheap `fork` in exchange, and pays by having to kill somebody later. `vm.overcommit_memory=2` is essentially Windows' model — strict commit accounting, honest `malloc` failures — and almost nobody runs it, because it breaks the fork-heavy and sparse workloads that depend on the lie. Near-equivalents worth naming, because the mapping is mostly sound:

- **Working set** ≈ **RSS.** Both mean "physical pages this process currently has resident." Windows' working-set trimmer actively shrinks it under pressure; Linux reclaim does the analogous job less visibly.
- **Standby list** ≈ **page cache.** Both are cached file pages held speculatively and reclaimable on demand. Task Manager's "Cached" and Linux's `buff/cache` are the same idea, and both alarm people for the same wrong reason. Task Manager shows "Available" prominently — exactly the number `free -h`'s `available` column gives you, and exactly the one people ignore on Linux.
- **Task Manager's "Memory" column** is working set — closest to `top`'s RES, with the same shared-page double-counting problem. **"Commit size"** has no clean Linux equivalent; VIRT is nearest and far less meaningful, because Linux VIRT includes address space never committed to anything.
- **Private Bytes** ≈ `Private_Dirty` in `smaps_rollup` — the honest leak metric on both platforms. And **Job Objects** with `JOB_OBJECT_LIMIT_JOB_MEMORY` are the closest thing to a cgroup memory limit — true to form, they make the allocation *fail* inside the job rather than killing the process.

The concrete consequence: your .NET service on Windows logged `OutOfMemoryException` with a full stack trace. The same service in a Linux container logs nothing and exits 137. Same code, same bug, and the entire diagnostic surface you relied on is gone. That surface now lives in `dmesg` and `memory.events`, outside the container, on the host. Not a regression in your app — a different memory contract.

---

## Terms used

**Virtual address space** — the private, per-process fiction of memory addresses; 128 TiB of user space on x86-64, mapped to physical frames by page tables the MMU walks.

**Page fault** — a trap when a virtual address has no valid translation. **Minor** = in RAM, just not mapped to you (microseconds, normal). **Major** = requires disk I/O and blocks the thread (milliseconds; the rate is the thrashing signal).

**Demand paging / overcommit** — physical pages supplied on first touch, not at allocation; the kernel promises more than it can back. `vm.overcommit_memory`: 0 = heuristic (default, `malloc` never fails), 1 = always, 2 = strict accounting with honest failures.

**RSS vs PSS** — resident set size counts every shared page at full weight and is *not* summable across processes; proportional set size divides shared pages by their sharer count and therefore is. Both in `/proc/PID/smaps_rollup`.

**Anonymous memory** — heap, stack, `MAP_ANONYMOUS`. Backed by nothing but swap. Unreclaimable when swap is off, which is what makes the OOM killer necessary.

**Page cache** — file-backed pages held in RAM. Always droppable (clean) or writable-back-then-droppable (dirty). Counted against a cgroup's `memory.current`. **MemAvailable** (≈ free + reclaimable cache) is the kernel's estimate of what a new workload could get without swapping — the only column in `free -h` worth reading.

**oom_score / oom_score_adj** — the global OOM killer's victim ranking (0–1000) and your ±1000 adjustment. Irrelevant to which cgroup gets hit; relevant to who dies inside it.

**Cgroup OOM killer** — kills a process inside a cgroup that breached `memory.max` while the host is perfectly healthy. The one you meet in production; usually kills PID 1 → exit 137.

**memory.max / memory.high** — hard ceiling (breach → reclaim → OOM kill) vs soft ceiling (breach → throttle + heavy reclaim, never OOM). Setting only `max` gives you a cliff.

**PSI** — pressure stall information at `/proc/pressure/memory`. `some` = at least one task stalled; `full` = all non-idle tasks stalled, i.e. thrashing. The signal load average cannot give you.

**malloc arena** — a per-thread allocation region glibc creates under contention, up to 8 × cores, retained after thread exit. Plateauing RSS growth that is not a leak. Cap with `MALLOC_ARENA_MAX`.

---

## Going deeper

### Immediately relevant

- [cgroup v2 memory controller (kernel docs)](https://docs.kernel.org/admin-guide/cgroup-v2.html) — authoritative on `memory.max`, `memory.high`, `memory.events`, `memory.stat`; read the Memory Interface Files section and you own this topic.
- [PSI — Pressure Stall Information](https://docs.kernel.org/accounting/psi.html) — how `some` and `full` are computed, and how to set poll-based triggers that fire before a kill rather than after.
- [Overcommit accounting](https://docs.kernel.org/mm/overcommit-accounting.html) — the three `vm.overcommit_memory` modes in the kernel's own words, plus `CommitLimit` / `Committed_AS`.
- [proc(5) man page](https://man7.org/linux/man-pages/man5/proc.5.html) — field-by-field reference for `/proc/PID/smaps`, `smaps_rollup`, `status`, `stat`. The lookup you reach for mid-incident.

### Variations worth building

- Rerun `eat.c` with `-p MemorySwapMax=200M` and watch `maj_flt` climb and PSI `full` spike while the process survives — swap converts a kill into thrashing. Decide which you prefer.
- Change `memset` to `malloc` alone with no touch and let it run past your limit. It never dies — overcommit proved in one edit. Then write a 2 GiB file, read it inside a 256 MiB container, and watch `memory.stat`'s `file` counter track `memory.current` to the ceiling; add `posix_fadvise(POSIX_FADV_DONTNEED)` and watch it flatten.
- Fork 8 copies of a 200 MB process. Sum RSS (≈1.6 GB), sum PSS (far less), compare both to `memory.current`. Learn which one lied. Then run a threaded allocator benchmark on `debian:bookworm-slim` vs `alpine:3`, and again with `MALLOC_ARENA_MAX=2`, charting RSS against throughput.

### Further reading

- [Node.js 20+ memory management in containers (Red Hat)](https://developers.redhat.com/articles/2025/10/10/nodejs-20-memory-management-containers) — the actual default-heap-vs-container-size table, and why heap is not RSS.
- [.NET garbage collector config settings (Microsoft Learn)](https://learn.microsoft.com/en-us/dotnet/core/runtime-config/garbage-collector) — `GCHeapHardLimit`, `GCHeapHardLimitPercent`, and the 75%-of-limit default that makes .NET fail more honestly than most runtimes in a container.
- [Kubernetes swap memory management](https://kubernetes.io/docs/concepts/cluster-administration/swap-memory-management/) — current GA-era behavior: `NoSwap` default, `failSwapOn`, `LimitedSwap` and its QoS restrictions.
- [Tuning Linux swap for Kubernetes: a deep dive](https://kubernetes.io/blog/2025/08/19/tuning-linux-swap-for-kubernetes-a-deep-dive/) — swappiness, zswap, and the pressure-vs-predictability trade at node scale.
- [Wrong memory ceiling in cgroup v2 (nodejs#47259)](https://github.com/nodejs/node/issues/47259) — the libuv gap that made older Node read host memory inside a v2 container. Read it if you run pinned base images.
- [mallopt(3)](https://man7.org/linux/man-pages/man3/mallopt.3.html) — `M_ARENA_MAX`, `M_MMAP_THRESHOLD`, `M_TRIM_THRESHOLD`, and their env-var equivalents; pair it with [kernel memory-management concepts](https://docs.kernel.org/admin-guide/mm/concepts.html) for the conceptual tour of reclaim and the OOM killer.

### Bridge to L07

You can now explain why a process dies without a word, and read the kernel's account of it. L07 turns to the other resource your container shares with the host and mostly does not control: **the network**. Sockets as file descriptors — the "everything is a file" idea paying off again — ports and who may bind them, `ss` as the tool that replaced `netstat`, connection states and what a pile of `TIME_WAIT` or `CLOSE_WAIT` actually tells you, and the full DNS resolution path: `/etc/nsswitch.conf` → `/etc/hosts` → `/etc/resolv.conf` → the resolver, plus why DNS inside a container resolves through a path you did not configure and why that is where so many "it works on my machine" incidents actually live.
