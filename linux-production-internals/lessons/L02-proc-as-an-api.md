# /proc as an API

> top and ps are just fancy `cat`s of /proc — learn the source and no missing tool can blind you.

**Tier:** Rung 2 — The Source Reader
**Lesson handle:** *top and ps are just fancy `cat`s of /proc — learn the source and no missing tool can blind you.*

## Intuition

Imagine every process on the box is a tenant in a building, and the building manager (the kernel) keeps a live folder on each tenant, updated in real time, sitting in a filing cabinet in the lobby. `top` and `ps` aren't investigators — they're just clerks who walk to the cabinet, pull a folder, reformat a couple of numbers into columns, and hand you a printout. The folder was never theirs. It belongs to the kernel, and it's always been open to you too — you just never walked over and opened the drawer yourself.

That filing cabinet is `/proc`. It is a real, mounted filesystem — `mount | grep proc` will show you `proc on /proc type proc` — but nothing under it lives on disk. There's no spinning platter or SSD block holding `/proc/4821/status`; the moment you open that path, the kernel generates the content on the spot from its own in-memory bookkeeping about process 4821, and the moment you close it, that snapshot is gone. `/proc` is not a place files are stored. It's a place questions get answered.

This matters more than it sounds like it should, because at 3am, half your tools have already failed you. Maybe the container image is `distroless` and doesn't ship `ps`. Maybe `top` reports numbers that contradict what your monitoring says, and you don't know which one is lying. Maybe the one tool you need was never installed and you don't have permission to install it now, mid-incident, on a production box. In every one of those situations, `/proc` is still there, because it isn't a package — it's the kernel talking directly to you through the one interface it can never be missing. Rung 1 taught you what a process *is*. This rung teaches you where the kernel *writes that down*, so that no missing tool can ever leave you blind again.

## What's actually happening

Every tool you've used to inspect a running system — `ps`, `top`, `htop`, `lsof`, `free`, even parts of `systemctl status` — is, underneath, opening files in `/proc` and parsing them. There is no separate, secret kernel API that only `top` gets to call. `/proc` *is* the API. It happens to be exposed as a filesystem because that lets any programming language, and any human with a terminal, read it with the same primitives they already know: `cat`, `open()`, `read()`. No special syscall, no library, no root required for most of it. You are one `cat` away from exactly the same ground truth `top` is reading.

### Two neighborhoods: per-process and system-wide

`/proc` has two kinds of content, and knowing the difference is the map you need.

**Per-process**, under `/proc/<pid>/` — one directory per living process, named by its PID, containing files and subdirectories that describe *that process specifically*:

```
$ ls /proc/4821/
cmdline  cwd  environ  exe  fd/  limits  maps  root  stack  status  ...
```

**System-wide**, directly under `/proc/` — files that describe the *whole machine*, not any one process:

```
$ ls /proc/ | grep -v '^[0-9]*$'
meminfo  loadavg  stat  cpuinfo  version  uptime  sys/  net/  ...
```

That `grep -v '^[0-9]*$'` filters out the numeric entries — because every numeric name you see when you `ls /proc/` *is* a PID. `ls /proc/` and you're looking at the live roster of every process on the box, for free, with no tool at all.

### The per-process files worth knowing cold

**`status`** — the human-readable summary. State, memory, thread count, context-switch counts:

```
$ cat /proc/4821/status
Name:   nginx
State:  S (sleeping)
Tgid:   4821
Pid:    4821
PPid:   1
FDSize: 256
VmPeak:    62144 kB
VmSize:    62144 kB
VmRSS:      8420 kB
Threads:        1
voluntary_ctxt_switches:     1042
nonvoluntary_ctxt_switches:     3
```

`State: S (sleeping)` is the same R/S/D/Z vocabulary from Rung 1's process states, now sourced straight from the kernel instead of a `ps` column. `VmRSS` is the actual resident memory — the number that matters more than `VmSize` (you'll use this distinction hard in Rung 6). And the context-switch pair at the bottom is a preview of Rung 3: a process with a high *voluntary* count is yielding politely (blocking on I/O, waiting on a lock); a high *involuntary* count means the scheduler is yanking the CPU away from it mid-work because something else needs it.

**`cmdline`** — the exact command line the process was launched with, NUL-separated instead of space-separated:

```
$ cat /proc/4821/cmdline | tr '\0' ' '
nginx: worker process
```

That `tr '\0' ' '` matters — `cmdline`'s arguments are separated by null bytes, not spaces, so a raw `cat` can print them running together with no visible gap. This is also the file that answers "wait, what was this process actually invoked with?" when `ps aux` truncates a long command line in its terminal width and you need the whole thing.

**`environ`** — the process's environment variables at the moment it started, also NUL-separated:

```
$ cat /proc/4821/environ | tr '\0' '\n'
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin
NODE_ENV=production
PORT=3000
```

This is how you answer "what config did this process actually start with" without trusting a deploy script's claims or a `.env` file that might have changed since launch — the running process's own environment, read straight from the kernel, settles the argument.

**`cwd`** — a symlink to the process's current working directory:

```
$ ls -la /proc/4821/cwd
lrwxrwxrwx 1 www-data www-data 0 Aug  7 09:12 /proc/4821/cwd -> /var/www/app
```

Useful the moment a process is writing files somewhere unexpected, or a relative path in a log message doesn't make sense until you know where "relative" meant for that process.

**`fd/`** — a directory of symlinks, one per open file descriptor, each pointing at what it's actually open on:

```
$ ls -la /proc/4821/fd/
lrwx------ 1 www-data www-data 64 Aug  7 09:12 0 -> /dev/null
lrwx------ 1 www-data www-data 64 Aug  7 09:12 3 -> socket:[884213]
lrwx------ 1 www-data www-data 64 Aug  7 09:12 4 -> /var/log/nginx/access.log
lrwx------ 1 www-data www-data 64 Aug  7 09:12 5 -> socket:[884219]
```

This is Rung 4's whole toolbox in one directory: `ls /proc/4821/fd | wc -l` is the fastest fd-leak check that exists — count the entries, wait, count again, and a climbing number *is* a leak, no `lsof` required. Reading the symlink targets tells you *what* is leaking — a socket opened once and reused, or the same log file reopened ten thousand times.

**`limits`** — the *actually enforced* soft and hard limits for this running process, right now, regardless of what any config file claims:

```
$ cat /proc/4821/limits | grep -i "open files"
Max open files            1024                 4096                 files
```

That single line settles "did my `ulimit` change actually take effect on the process that's running" — a question that config files, deploy scripts, and fresh shells all answer with confident guesses, and `/proc/<pid>/limits` answers with fact.

**`stack`** (root-only on most systems) — a snapshot of the process's kernel-space call stack, useful when a process is stuck *inside* the kernel and you need to know where.

### The system-wide files worth knowing cold

**`meminfo`** — the raw numbers `free` is formatting for you:

```
$ cat /proc/meminfo | head -6
MemTotal:       16165484 kB
MemFree:          421832 kB
MemAvailable:   12582912 kB
Buffers:          201044 kB
Cached:          9871232 kB
SwapTotal:              0 kB
```

`free -h`'s entire output is this file, unit-converted and column-aligned. When Rung 6 teaches you why `MemFree` looks alarming and `MemAvailable` is the number that actually matters, this is the file that number comes from.

**`loadavg`** — the three numbers `uptime` and the `top` header show you:

```
$ cat /proc/loadavg
8.12 6.03 2.41 3/812 19204
```

The first three fields are your 1/5/15-minute load averages — Rung 3's whole subject. The fourth field, `3/812`, is runnable-or-blocked processes over total processes currently on the box. The fifth is the most recently created PID.

**`stat`** — system-wide CPU time counters, the source for `%us`/`%sy`/`%wa`/`%id`:

```
$ cat /proc/stat | head -1
cpu  231208 342 56218 4522918 8291 0 1823 0 0 0
```

Those fields are cumulative jiffies in user, nice, system, idle, iowait, and a few interrupt categories — `top` diffs two reads of this file a second apart and turns the delta into the percentages you're used to seeing.

**`sys/`** — a much deeper tree, the tunable and reportable knobs of the kernel itself (`sys/fs/`, `sys/net/`, `sys/vm/`, and more). You'll meet its cgroup-relevant corner in Rung 8, when `/sys/fs/cgroup/` becomes the interface for reading and setting container resource limits — a filesystem-as-API in exactly the same spirit as `/proc`.

### Why this beats the tool, not just supplements it

Three separate reasons, and they compound:

1. **The tool can be missing.** A minimal container image often doesn't ship `ps`, `top`, or `lsof` at all. `/proc` requires nothing installed — it's part of the kernel's contract with userspace, present as long as the kernel is running.
2. **The tool can be lying, or summarizing away exactly the detail you need.** `ps aux` truncates long command lines. `top`'s memory column may not distinguish RSS from shared pages the way you need it to in the moment. The tool made an editorial choice about what to show you; `/proc` didn't.
3. **The tool can misreport inside a container.** An unaware `top` running inside a cgroup-limited container can report the *host's* CPU count and memory total rather than the container's actual allowance — the single most common way `top` lies, and a preview of the whole of Rung 8. `/proc/meminfo` inside that same container reflects what the container's view of memory actually is (subject to its own caveats you'll meet later), and the cgroup files under `/sys/fs/cgroup/` are the real authority once you get there.

None of this means throw away `top` and `ps` — they're faster for the 90% case and you'll use them constantly. It means: when they disagree with each other, when one is missing, or when the incident has gotten past the point where a summary is good enough, you already know exactly which file answers your question, and you don't need permission or an install to read it.

```mermaid
flowchart LR
    K["Kernel<br/>in-memory process/system state"] --> P["/proc filesystem<br/>(generated on read, nothing on disk)"]
    P --> PS["ps"]
    P --> TOP["top / htop"]
    P --> LSOF["lsof"]
    P --> FREE["free"]
    P --> YOU["You, with cat"]
    YOU -.->|"same source, zero translation layer"| K
```

*Every tool in that diagram is downstream of `/proc`. You reading it directly isn't a workaround — it's the shortest possible path to the same truth.*

## The workflow (copy this)

This is the sequence for "I need to know what a specific process is actually doing, right now, without trusting any tool's summary of it."

1. **Confirm the PID.** `pgrep -f nginx` or `ps aux | grep nginx` if `ps` is available; if not, `ls /proc/` and eyeball the numeric directories against process names via step 2.
2. **Read `status` first.** `cat /proc/<pid>/status` — state, PPid, RSS, thread count, context-switch counts. This is your one-file overview; almost everything else is a drill-down from something you notice here.
3. **Confirm identity and origin.** `cat /proc/<pid>/cmdline | tr '\0' ' '` and `ls -la /proc/<pid>/cwd` — what was it launched as, and from where. Settles "is this even the process I think it is."
4. **Check what it's holding.** `ls /proc/<pid>/fd | wc -l` for a count, `ls -la /proc/<pid>/fd` for the targets. Compares against `limits` in the next step.
5. **Check what it's allowed to hold.** `cat /proc/<pid>/limits | grep -i "open files"`. If the fd count from step 4 is climbing toward this ceiling, you've found your incident before you opened a second tool.
6. **Zoom out to the machine.** `cat /proc/meminfo`, `cat /proc/loadavg`, `cat /proc/stat` — is this process's behavior a symptom of a machine-wide condition, or is it the whole story by itself?
7. **Sample, don't just snapshot.** Any of steps 2-6, read twice a few seconds apart, diffed by eye or by `diff <(cat file) <(sleep 3; cat file)`. A single read is a photograph; two reads is a rate, and a rate is what actually diagnoses a leak or a thrash.

## Produce the artifact

The artifact for this rung is a two-minute investigation of a real, currently-running process on any Linux box you have shell access to (a VM, a container, WSL — anything with `/proc`), written up as a short transcript. Do this now, not hypothetically:

```
$ pgrep -f sshd | head -1
712

$ cat /proc/712/status | grep -E "^(Name|State|VmRSS|Threads|PPid):"
Name:   sshd
State:  S (sleeping)
VmRSS:      6812 kB
Threads:        1
PPid:   1

$ cat /proc/712/cmdline | tr '\0' ' '; echo
sshd: /usr/sbin/sshd -D [listener]

$ ls /proc/712/fd | wc -l
6

$ cat /proc/712/limits | grep -i "open files"
Max open files            1024                 524288               files
```

Six lines of real command, six blocks of real output — no tool but `cat`, `pgrep`, `ls`, and `grep` (all of which are themselves just talking to `/proc` or reading its structure). If you can produce this transcript on demand, on any box, for any process, you've cleared this rung — you no longer need `top` or `ps` to be *installed*, only the kernel to be *running*.

## Pitfalls

- **Treating `/proc` reads as a stable snapshot across multiple files.** Each file you open is generated at the moment you open it — but you're not opening all of them atomically. If you `cat status` and then `cat fd/` a second later, the process may have changed state in between. For anything you need internally consistent, read fast and treat small windows as noise, not truth.
- **Forgetting the NUL-separator trap on `cmdline` and `environ`.** A raw `cat /proc/<pid>/cmdline` with arguments that contain no spaces of their own can look like one word when it's actually several arguments run together — always pipe through `tr '\0' ' '` or `tr '\0' '\n'` before trusting what you're reading.
- **Reading `VmSize` (virtual memory) when you meant `VmRSS` (resident memory).** A process can show a `VmSize` in the tens of gigabytes and still be using a few hundred megabytes of actual RAM — this exact confusion is the seed of Rung 6's entire lesson on memory panic, and it starts right here in `status`.
- **Assuming a PID directory you just listed still exists by the time you read it.** Processes exit between your `ls /proc/` and your `cat /proc/<pid>/status` — you'll occasionally get "No such file or directory" on a perfectly correct path, and that's not a bug in your command, it's the process having exited a moment earlier. Handle it as an expected outcome, not a mystery.
- **Not knowing a container can make `/proc` itself partially lie.** Depending on how a container's `/proc` is mounted, some system-wide files (`meminfo`, `stat`) can reflect the *host's* totals rather than the container's cgroup-limited view. You'll get the full, precise story in Rung 8 — for now, just know that "I read it straight from `/proc`" is strong evidence, not an absolute guarantee, inside a container.
- **Using `strace` or heavier tools before checking `/proc` first.** `/proc` costs nothing to read and slows nothing down. Reaching for a tracer or profiler before you've read the free, zero-overhead answer that was sitting in `/proc` the whole time is exactly the tool-hopping Rung 9 will later tell you to stop doing.

## Terms used

- **`/proc`** — a pseudo-filesystem, generated live by the kernel on each read, that exposes process and system state as files; the source every inspection tool ultimately reads from.
- **PID** — process ID; also the name of each process's directory under `/proc/`.
- **`/proc/<pid>/status`** — human-readable per-process summary: state, memory, thread count, context-switch counts.
- **`/proc/<pid>/cmdline`** — the exact, NUL-separated argument list a process was launched with.
- **`/proc/<pid>/environ`** — the process's environment variables at launch, NUL-separated.
- **`/proc/<pid>/cwd`** — symlink to the process's current working directory.
- **`/proc/<pid>/fd/`** — directory of symlinks, one per open file descriptor, pointing at what each is open on.
- **`/proc/<pid>/limits`** — the actually-enforced soft/hard resource limits for that running process.
- **`/proc/<pid>/stack`** — kernel-space call stack snapshot for a process (often root-only).
- **`/proc/meminfo`** — system-wide memory statistics; the source `free` formats.
- **`/proc/loadavg`** — the 1/5/15-minute load averages plus runnable/total process counts.
- **`/proc/stat`** — system-wide cumulative CPU time counters, the source of `%us`/`%sy`/`%wa`/`%id`.
- **`/sys/`** — a sibling pseudo-filesystem for kernel tunables and reportable state, including the cgroup interface met in Rung 8.
- **RSS (resident set size)** — the memory a process actually has resident in RAM right now, as opposed to virtual size.

## Going deeper

- Rung 1 ([concepts.md](../concepts.md)) if process states (R/S/D/Z) or the fork/exec model aren't solid yet — this rung assumes them.
- Rung 3 ([concepts.md](../concepts.md)) picks up `/proc/loadavg` and `/proc/stat` and teaches you to actually decode them against the scheduler.
- Rung 4 ([concepts.md](../concepts.md)) goes deep on `/proc/<pid>/fd/` and `/proc/<pid>/limits` as the core of fd-leak hunting.
- Rung 8 ([concepts.md](../concepts.md)) is where `/proc`'s occasional container blind spot gets fully explained, and `/sys/fs/cgroup/` takes over as the authority on resource limits.
- [tools.md](../tools.md) — the `/proc/<pid>/` entry in the toolbox table lays out exactly which file answers which question, side by side with every other instrument in the panel.
- [rubric.md](../rubric.md) — Level 2 is the self-check for this rung; if every bullet is true without hedging, you're ready for Rung 3.
- Michael Kerrisk, *The Linux Programming Interface* — the canonical, exhaustive reference for every file under `/proc`, if you want the man-page-level detail this lesson intentionally left out.
