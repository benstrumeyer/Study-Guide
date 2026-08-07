# Linux/Unix — Systems Programming and Production Operations: Exhaustive Dictionary

> Alphabetically sorted glossary of every significant term of art in this guide. Each entry is defined plainly in 1–3 sentences with a brief example where it clarifies. Specifics such as default buffer sizes, sysctl names, and cgroup file layouts drift between kernel versions and distros — they are stated qualitatively where they are likely to change. Verify current figures against the kernel documentation, `man7.org`, and the box in front of you.

---

## A

**ABI (Application Binary Interface)**
The binary-level contract between two pieces of compiled code — register usage, calling convention, struct layout, syscall numbers. Linux's kernel ABI is stable by policy ("we do not break userspace"); userspace library ABIs like glibc's are not, which is why a binary built on a new distro often fails on an old one.

**Accept queue**
The kernel queue of fully-established TCP connections waiting for the application to call `accept()`. If it overflows, the kernel silently drops the connection and the client sees a timeout while the server logs nothing. Visible as `Recv-Q` on a listening socket in `ss -lnt`.

**ACL (Access Control List)**
An extension to the classic owner/group/other permission bits allowing per-user and per-group entries on a file (`getfacl`, `setfacl`). More expressive than mode bits, less commonly used, and easy to miss when debugging a permission denial.

**Address space**
The range of virtual addresses a process can use, private to that process and mapped to physical memory by the kernel via page tables. Two processes can hold the same virtual address pointing at entirely different physical memory.

**Ambient capability set**
A capability set that survives `execve()` of a non-setuid, non-file-capability binary, filling a long-standing gap where capabilities were otherwise lost across `exec`. Requires `no_new_privs`.

**Anonymous memory**
Memory not backed by a file — heap, stack, `MAP_ANONYMOUS` mappings. When under pressure, the kernel can only reclaim it by swapping it out; with swap disabled, it cannot be reclaimed at all, which is why anonymous growth leads to OOM kills.

**AppArmor**
A Linux Security Module that confines programs by path-based profiles. Like SELinux, it is an independent gate ANDed with the normal permission check, so it can deny access that the mode bits allow.

**`available` (in `free -h`)**
The kernel's estimate of memory obtainable without swapping, accounting for reclaimable page cache. It is the only column in `free` worth reading; `free` proper is misleading because page cache is not a loss.

---

## B

**Backlog**
The argument to `listen()` requesting an accept-queue depth. The effective value is capped by `net.core.somaxconn`, so the smaller of the two wins — a common reason a large backlog in application code has no effect.

**Bind mount**
A mount that grafts an existing directory tree onto another point in the filesystem, making the same files visible at two paths. The mechanism behind container volumes.

**Block buffering**
stdio's default buffering mode when stdout is not a terminal: output accumulates in a userspace buffer (typically a few kilobytes) before being written. This is why logs vanish when piped and reappear under a TTY, and why a crash loses the buffer entirely.

**Bounding capability set**
A per-process ceiling on which capabilities can ever be acquired, including across `exec`. Dropping a capability from the bounding set is irreversible for that process and its descendants.

**bpftrace**
A high-level tracing language built on eBPF, suitable for one-liners against live production traffic. The safe modern alternative to attaching `strace` to a hot process.

---

## C

**Capability**
One of roughly forty discrete privileges the kernel carved out of "root can do anything" — `CAP_NET_BIND_SERVICE`, `CAP_SYS_ADMIN`, `CAP_NET_RAW`, and so on. Granting a capability instead of root is the correct way to let a non-root process do one privileged thing.

**`CAP_SYS_ADMIN`**
The capability that accumulated so many unrelated privileges it is effectively equivalent to root. Treat any request for it as a request for root.

**cgroup (control group)**
A kernel mechanism that limits, accounts for, and isolates the resource usage of a group of processes — CPU, memory, I/O, PIDs. Cgroups control what a process can *use*; namespaces control what it can *see*.

**cgroups v2**
The unified-hierarchy rewrite of cgroups, default on current distributions, with v1 deprecated. Key files include `cpu.max`, `cpu.stat`, `memory.max`, `memory.high`, `memory.current`, `memory.events`, and `pids.max`.

**chroot**
An older mechanism that changes a process's apparent root directory. Weaker than a mount namespace with `pivot_root` and not a security boundary on its own.

**Controlling terminal**
The terminal a session is attached to. When it goes away, the kernel sends `SIGHUP` to the foreground process group — which is why background jobs die when you close the SSH session, and why `nohup`, `setsid`, `disown`, and `tmux` exist.

**Copy-on-write (COW)**
Sharing memory pages between processes read-only and copying a page only when one of them writes. Makes `fork()` cheap; also the mechanism behind overlayfs's writable layer.

**Core dump**
A snapshot of a crashed process's memory written to disk (subject to `RLIMIT_CORE` and `kernel.core_pattern`). Frequently disabled by default, which you discover at the worst moment.

**`cpu.max`**
The cgroups v2 file expressing a CPU quota as an amount of runtime per period (commonly 100ms). It is a quota, not a speed limit — burn it early in the period and the group is frozen for the remainder.

**CPU throttling**
The forced stall that occurs when a cgroup exhausts its `cpu.max` quota before the period ends. Produces catastrophic p99 latency with unremarkable average CPU utilisation; diagnose via `nr_throttled` and `throttled_time` in `cpu.stat`.

---

## D

**D state (uninterruptible sleep)**
A process state indicating a blocking kernel operation, usually storage or network filesystem I/O, during which the process cannot be killed — not even by `SIGKILL`. Counts toward load average, which is why load can be high with idle CPUs.

**DAC (Discretionary Access Control)**
The classic uid/gid/mode-bits permission model, "discretionary" because the owner controls it. The first gate in the permission chain; capabilities, LSMs, and seccomp are additional gates ANDed after it.

**`dmesg`**
The kernel ring buffer — the kernel's own account of what it did, including OOM kills, segfaults, and hardware errors. Use `dmesg -T` for human timestamps. It is ground truth when application logs are silent.

**`dup2`**
The syscall that makes one file descriptor number refer to the same open file description as another, closing the target first if needed. The mechanism underneath every shell redirection.

---

## E

**eBPF**
A kernel-side virtual machine that runs verified, sandboxed programs attached to kernel events, enabling low-overhead production tracing with in-kernel aggregation. The reason `strace`'s overhead is no longer an acceptable excuse.

**`EACCES`**
The errno for permission denied. Because permission is a chain of gates, `EACCES` with correct-looking mode bits means something further down — capabilities, an LSM, seccomp — denied it.

**`EINTR`**
The errno returned when a blocking syscall is interrupted by a signal. Either restart the call, or install the handler with `SA_RESTART` and let the kernel restart it for you.

**`EMFILE`**
The errno for "too many open files" — the process hit `RLIMIT_NOFILE`. Usually an fd leak; find it with `ls /proc/PID/fd | wc -l` and `lsof -p`.

**Ephemeral port**
A short-lived local port the kernel assigns to outbound connections, drawn from `net.ipv4.ip_local_port_range`. Exhausting the range under high connection churn produces connection failures that look like a remote problem.

**`errno`**
The thread-local variable libc sets when a wrapped syscall fails. The kernel itself returns a negative error code in a register; the libc wrapper converts that into a `-1` return plus `errno`.

**`EXDEV`**
The errno from `rename()` across a filesystem boundary. `rename()` is only atomic within one filesystem, which is why the write-temp-then-rename idiom requires the temp file to live on the same mount as the target.

**Exit code**
The 8-bit status a process returns. 0 is success; 128+N conventionally indicates death by signal N (so 137 is SIGKILL, commonly an OOM kill); 127 is command-not-found; 126 is found-but-not-executable.

---

## F

**File descriptor (fd)**
A small non-negative integer indexing a per-process table of open files. fd 0, 1, and 2 are stdin, stdout, and stderr by convention. On Linux a socket is also an fd, which is why the same read/write/close vocabulary works on it.

**fd table**
The per-process array mapping fd numbers to open file descriptions. Duplicated on `fork()` — but the entries point at the *same* open file descriptions, which is why parent and child share offsets.

**`fork()`**
The syscall that creates a new process as a copy-on-write clone of the caller, returning 0 in the child and the child's PID in the parent. Paired with `exec` to launch programs; the gap between them is where the child rearranges its fds.

**`fsync()`**
The syscall that forces a file's buffered writes to durable storage. Durability also requires `fsync` on the *directory* after a `rename`, or the new name may not survive a power loss.

---

## G

**`getaddrinfo`**
The libc function applications actually call to resolve names. It consults `nsswitch.conf`, `/etc/hosts`, `resolv.conf`, and search domains — which is why its result can differ from `dig`'s. `getent hosts` exercises the same path.

**glibc**
The GNU C Library, the default libc on mainstream distributions. Uses symbol versioning, which is the direct cause of "GLIBC_2.xx not found" when running a binary on an older system than it was built on.

---

## H

**Hard link**
An additional directory entry pointing at an existing inode, indistinguishable from the original name. Cannot cross filesystems and cannot target directories. Increments the inode's link count.

---

## I

**Inode**
The on-disk structure that *is* the file: metadata, permissions, link count, and pointers to data blocks. The filename is merely a link to it. Inodes are a finite resource — `df -i` can read 100% while `df` shows free space.

**`ioctl`**
The catch-all syscall for device-specific operations that do not fit read/write. The honest admission that "everything is a file" does not cover everything.

---

## J

**journald**
systemd's structured logging daemon, queried with `journalctl`. Storage may be volatile (lost on reboot) unless `/var/log/journal` exists, and it will silently rate-limit a chatty service — dropping the logs you need.

---

## K

**Kernel space / user space**
The privilege split: kernel space owns hardware and runs in a privileged CPU mode; user space asks for everything via syscalls. Crossing the boundary is the fundamental cost model of systems programming.

---

## L

**Line buffering**
stdio's buffering mode when stdout is a terminal: flush on every newline. Switches to block buffering on a pipe, which is the mechanism behind the "my logs disappeared" class of bug.

**Load average**
The 1/5/15-minute averages of runnable *plus uninterruptible* tasks. It is not CPU utilisation — a load of 8 on 8 cores may mean the disk is saturated. This is the single most widely misread number on a Linux box.

**LSM (Linux Security Module)**
The framework hosting SELinux, AppArmor, and others: an additional access check applied after the normal permission check. Its denials appear in the audit log or `dmesg`, not your application log.

**`lsof`**
Lists open files by process. `lsof +L1` finds deleted-but-open files — the fix for "disk full but `du` shows nothing." `lsof -i :8080` finds who holds a port.

---

## M

**Major page fault**
A page fault requiring disk I/O to satisfy. Distinguished from a minor fault (satisfiable from memory). A rising major-fault rate is the honest signal that you are thrashing.

**`memory.high`**
The cgroups v2 soft limit: exceeding it triggers reclaim and throttling rather than an OOM kill. Underused — it converts a hard crash into a slowdown you can observe.

**`memory.max`**
The cgroups v2 hard memory limit. Exceeding it invokes the cgroup OOM killer. Includes page cache, which is why a file-reading service can be killed for reading files.

**mount namespace**
The namespace type that gives a process a private view of the filesystem tree. Combined with `pivot_root` and overlayfs, it is what makes a container appear to have its own root filesystem.

**musl**
A lightweight libc implementation, notably used by Alpine Linux. Differs from glibc in resolver behaviour, thread stack sizes, and allocator characteristics — which is why "works on Debian, fails on Alpine" is a real and recurring category of bug.

---

## N

**Namespace**
A kernel mechanism giving a process a private view of some global resource. Types include mount, PID, network, IPC, UTS, user, cgroup, and time. Namespaces control what a process can *see*; cgroups control what it can *use*.

**`ndots`**
A `resolv.conf` option setting how many dots a name must contain to be tried as-is before search domains are appended. Kubernetes commonly sets `ndots:5`, causing several failed lookups before every external resolution — real latency and real DNS load.

**`no_new_privs`**
A process flag guaranteeing that no `execve()` can grant additional privilege, disabling setuid escalation for the process and its descendants. Required for ambient capabilities and for unprivileged seccomp.

**`nsswitch.conf`**
The configuration deciding which sources — files, dns, and others — libc consults for name lookups, and in what order. The reason `getent hosts` and `dig` can legitimately disagree.

---

## O

**`O_APPEND`**
An open flag making each write atomically seek to end-of-file and write. The correct way for multiple processes to share a log file; a manual seek-then-write races.

**`O_CLOEXEC`**
An open flag closing the fd automatically on `exec`. Without it, fds leak into every child, which causes both security exposure and hangs (a leaked pipe write end means the reader never sees EOF).

**OOM killer**
The kernel's mechanism for freeing memory when allocation promises come due and cannot be met — it selects a victim by `oom_score` and kills it. It exists because of overcommit; it is a consequence of a design decision, not a malfunction.

**`oom_score_adj`**
The per-process knob biasing OOM victim selection, from -1000 (effectively exempt) to 1000 (kill first).

**Open file description**
The kernel object shared between fds created by `dup`/`dup2`/`fork`, holding the file offset and status flags. The middle level of the three-level fd model, and the reason shared offsets behave the way they do.

**Overcommit**
The kernel's practice of granting more memory than it can back, on the correct assumption that most of it will never be touched. Makes `malloc` failure essentially theoretical and an OOM killer essential.

**overlayfs**
A union filesystem stacking a writable upper layer over read-only lower layers, with copy-on-write on first write. The mechanism behind container image layers and the writable container layer that fills host disks.

---

## P

**Page cache**
The kernel's cache of file contents in otherwise-free memory. Free memory is wasted memory, so the kernel fills it — and it counts against a cgroup's memory limit, which surprises people.

**Page fault**
The trap taken when a process touches a virtual page not currently mapped to physical memory. Minor faults are satisfied from memory; major faults require I/O.

**PID 1**
The first process, ancestor of everything, and the reaper of orphans. Uniquely, it has *no* default signal dispositions — so a PID 1 with no `SIGTERM` handler ignores it, which is the root cause of containers that take ten seconds to die.

**PID namespace**
The namespace giving a process tree its own PID numbering, so the container's PID 1 is some other PID on the host. Visibility is one-way: the host sees in, the container cannot see out.

**Pipe**
A unidirectional kernel ring buffer with an EOF protocol. Writing to one whose read end is closed raises `SIGPIPE`; this is how `head` stops its producer, and how your service dies unexpectedly.

**`pivot_root`**
The syscall that replaces a mount namespace's root filesystem. The real mechanism behind a container's apparent root, and stronger than `chroot`.

**PSI (Pressure Stall Information)**
The `/proc/pressure/*` interface reporting how much time tasks were stalled waiting on CPU, memory, or I/O. The saturation signal that reads correctly, unlike utilisation gauges.

**PSS (Proportional Set Size)**
A memory metric dividing each shared page's cost among the processes sharing it, so PSS values sum honestly across processes. Available in `/proc/PID/smaps_rollup`. Use it instead of summing RSS.

**`ptrace`**
The syscall underlying `strace` and debuggers, allowing one process to observe and control another. Stops the target on every traced event, which is why `strace` can slow a process by orders of magnitude.

---

## R

**RED method**
A service-level sweep: Rate, Errors, Duration. Complements USE, which is resource-level.

**`rename()`**
The syscall that atomically replaces a name within one filesystem — the basis of safe file updates. Returns `EXDEV` across filesystems, and needs a directory `fsync` afterward for durability.

**RLIMIT_NOFILE**
The per-process limit on open file descriptors (`ulimit -n`). Hitting it yields `EMFILE`, a common failure mode for servers with fd leaks or high connection counts.

**RSS (Resident Set Size)**
The physical memory currently occupied by a process — including shared pages, counted in full for every process sharing them. Summing RSS across processes therefore overcounts; use PSS.

---

## S

**Saturation**
The degree to which a resource has queued work it cannot service immediately. It manifests as latency long before utilisation looks alarming, which is why it, not utilisation, is the signal that catches problems early.

**seccomp-bpf**
A filter restricting which syscalls a process may make. Container runtimes apply a default profile blocking a substantial set of rarely-needed calls, and a seccomp denial can look like an inexplicable error deep in a library.

**SELinux**
A mandatory access control LSM using labels and policy. Its denials are invisible to your application logs — check `getenforce`, `dmesg`, and the audit log before concluding the mode bits are wrong.

**Session / process group**
Process groupings used for job control and signal delivery. The unit `SIGHUP` is delivered to when a controlling terminal disappears.

**setuid**
A file bit causing a program to run with the file owner's uid rather than the caller's. The classic privilege-escalation mechanism, largely superseded by file capabilities for narrow grants.

**Signal**
An asynchronous notification delivered to a process, carrying essentially no payload. Each has a default disposition; `SIGKILL` and `SIGSTOP` cannot be caught, blocked, or ignored.

**`SIGPIPE`**
The signal raised when writing to a pipe or socket whose peer has closed. Its default disposition is termination, which is why a producer dies silently when its consumer exits.

**`SIGTERM`**
The polite termination request. Catchable — which is the entire point, and exactly why a PID 1 that does not handle it turns a graceful shutdown into a ten-second wait followed by `SIGKILL`.

**Sticky bit**
A directory bit restricting deletion to a file's owner, regardless of directory write permission. Why `/tmp` is world-writable without being a free-for-all.

**`strace`**
The syscall tracer. It shows the kernel boundary directly, which makes it the best teaching tool in this guide and a genuine production hazard on a hot path. Use `-c` for a summary; use eBPF on live traffic.

**Symbolic link (symlink)**
A file whose contents are a path to another file, resolved at lookup time. Unlike a hard link it can cross filesystems and point at directories — and it can dangle.

**SYN queue**
The kernel queue of half-open TCP connections awaiting handshake completion, distinct from the accept queue. The first of the two queues behind `listen()`.

**Syscall**
The mechanism by which user space requests a service from the kernel: a trap instruction carrying a call number and arguments, returning a value where negative indicates an error code. The boundary everything crosses.

---

## T

**TIME_WAIT**
The state a TCP connection's *initiating* side holds after closing, ensuring stray segments cannot corrupt a later connection reusing the tuple. Large counts almost always indicate a connection-pooling problem rather than a sysctl to tune; `tcp_tw_recycle` was removed and is not the answer.

**tmpfs**
A filesystem living in memory (and swap, if present). Fast, volatile, and counted against the memory limit of whatever cgroup it belongs to — which occasionally causes an OOM kill nobody expected.

**TOCTOU (Time-Of-Check to Time-Of-Use)**
The race between validating a path and acting on it, exploitable via symlink swaps. Mitigated by operating on fds — `openat`, `O_NOFOLLOW` — rather than re-resolving paths.

---

## U

**uid / gid**
Integer user and group identifiers. The kernel compares these numbers and knows nothing about names; `/etc/passwd` is a userspace lookup, which is why uid 1000 works in a container with no passwd entry and why bind-mount ownership looks wrong.

**`unlink()`**
The syscall that removes a directory entry. It is not delete: the data survives until the link count *and* the open-fd count both reach zero, which is why `rm` on an open log file frees no space.

**`unshare`**
Both a syscall and a command-line tool for creating new namespaces. The fastest way to prove to yourself that a container is just a process with a private view.

**USE method**
Brendan Gregg's systematic sweep: for every resource, check Utilisation, Saturation, and Errors. The primary structured alternative to guessing.

**User namespace**
The namespace mapping uids and gids between the container and the host, so uid 0 inside can be an unprivileged uid outside. The foundation of rootless containers.

---

## V

**vDSO (virtual dynamic shared object)**
A small library the kernel maps into every process so a few frequent calls — notably clock reads — can be serviced without a full kernel transition. The reason `clock_gettime` often does not appear in `strace` output.

**veth pair**
A virtual Ethernet cable: two linked interfaces, one placed in a container's network namespace and one attached to a host bridge. The physical-layer analogue that makes container networking work.

**Virtual memory**
The per-process illusion of a private, contiguous address space, maintained by the kernel and MMU via page tables. Enables overcommit, copy-on-write, shared libraries, and the page cache.

---

## Z

**Zombie**
A process that has exited but whose exit status has not been reaped by its parent, so its PID-table entry persists. It consumes a PID, not memory — the leak is of process IDs, and a PID-namespace-wide accumulation is a real outage. Reaped via `wait`/`waitpid`, usually from a `SIGCHLD` handler.
