---
title: "Linux/Unix — Systems Programming and Production Operations: CONCEPTS Ladder"
tags: [linux, unix, concepts, ladder, systems, operations]
---

# Linux/Unix — Systems Programming and Production Operations: CONCEPTS Ladder

Linux is the substrate almost everything you ship runs on, and it is the layer most application engineers never look at directly. That works right up until it does not: the container dies with exit 137 and no logs, the disk is full but nothing is on it, p99 latency triples while the CPU graph sits at 30%. Every one of those is legible if you know the model underneath, and inscrutable if you do not.

This ladder takes you from the kernel boundary to a systematic production debugging method. Each rung is a prerequisite for the one above it; resist the urge to skip. The container material at rung 9 is the payoff of rungs 1 through 8, and it will not land without them.

---

## 1. [Beginner] The Unix Model and the Kernel Boundary

**Cluster:** Everything is a file (and where that leaks); user mode vs kernel mode; the syscall mechanism (syscall number, argument registers, negative-errno return); libc as a userspace wrapper; glibc vs musl; the vDSO; `errno`; static vs dynamic linking; `strace` as the way to see the boundary; the kernel ABI stability promise vs userspace library instability.

The kernel owns the hardware and your process owns nothing — every file read, every byte sent, every page of memory is a request across a privilege boundary. A syscall is that request: a specific machine instruction that traps into the kernel, hands over a number and some arguments, and returns a value where negative means an error code. Almost everything you call in C, Go, Node, or .NET eventually bottoms out in one of roughly three hundred of these, which is why `strace` is the single most clarifying tool a newcomer can run: it makes the invisible boundary into a scrolling list.

"Everything is a file" is a real design commitment rather than a slogan — devices, pipes, and the kernel's own state in `/proc` all present the same read/write/close interface — but it leaks honestly at the edges, and knowing where (sockets need their own calls; `ioctl` is the junk drawer) is more useful than believing the slogan.

**Handle:** Write the same operation twice — once through libc, once as a raw syscall — run both under `strace`, and explain the difference between the kernel's negative-errno return and libc's `errno`.

---

## 2. [Beginner] Processes, fork/exec, and Signals

**Cluster:** The process as address space + fd table + credentials; `fork()` and copy-on-write; why fork-then-exec is two steps; `posix_spawn`; the process tree, PPID, orphan reparenting, subreapers; zombies and reaping via `wait`/`waitpid`/`SIGCHLD`; process groups, sessions, controlling terminals, `SIGHUP`; the signal set, default dispositions, uncatchable `SIGKILL`/`SIGSTOP`; async-signal-safety; `EINTR`; exit codes and the 128+N convention; PID 1 and its missing default dispositions.

Unix creates processes by cloning one and then replacing its program — a design that looks wasteful until you notice that the gap between `fork` and `exec` is exactly where the child can rearrange its file descriptors, and that this is the entire mechanism behind shell redirection and pipes. Copy-on-write makes the clone cheap: the pages are shared until someone writes.

Signals are the kernel's crude interrupt mechanism for processes, and their crudeness is the point — they carry almost no information, they can arrive at any instruction, and two of them cannot be caught at all. The production-critical consequence lives at PID 1: the kernel gives PID 1 no default signal dispositions, so a process that inherits that slot and never installs a `SIGTERM` handler simply ignores it. That single invariant explains why so many containers take ten seconds to die and lose data on the way out.

**Handle:** Write a program that forks, execs, deliberately leaves a zombie, then reaps it via `SIGCHLD` — observing state `Z` in `ps` before and after.

---

## 3. [Novice] File Descriptors, Pipes, and Redirection

**Cluster:** The three-level model (fd table → open file description → inode); fds 0/1/2; `open`/`read`/`write`/`close`/`dup2`/`pipe`/`fcntl`; `O_APPEND` atomicity; `O_CLOEXEC` and fd leaks; shell redirection desugared into `dup2`; pipes as kernel ring buffers; `SIGPIPE`/`EPIPE`; `PIPE_BUF`; named pipes; stdio buffering (line vs block); `RLIMIT_NOFILE` and `EMFILE`; `/proc/PID/fd`; `lsof`.

A file descriptor is a small integer indexing a per-process table, but the table entry points at a *shared* kernel object — the open file description — which is where the offset actually lives. That indirection is the whole model, and almost every surprising I/O behaviour follows from it: two independent `open()` calls get separate offsets, a `dup2` or a `fork` gets a shared one. Once you can draw the three levels, shell redirection stops being syntax and becomes obvious mechanism.

Pipes are fixed-size kernel buffers with an EOF protocol, and the protocol has teeth: write to a pipe whose read end is closed and you get `SIGPIPE`, whose default disposition kills you. That is a feature — it is how `head` stops a producer — and it is a production incident when the producer was your service. Meanwhile stdio quietly switches from line-buffered to block-buffered the moment stdout is a pipe rather than a terminal, which is the real reason logs vanish under `docker logs` and reappear the moment you attach a TTY.

**Handle:** Implement `ls | wc -l` by hand with `pipe`, `fork`, `dup2`, and `exec`, closing every fd correctly, and explain what hangs if you skip any single close.

---

## 4. [Novice] The Filesystem: Inodes, Links, and Mounts

**Cluster:** Inodes as file identity; directories as name→inode tables; link counts; `unlink()` vs delete; the deleted-but-open file; hard links vs symlinks; `rename()` atomicity and `EXDEV`; the durable-write idiom (temp, `fsync`, `rename`, `fsync` the directory); the single tree vs drive letters; `mount`, bind mounts, tmpfs, overlayfs; `df` vs `du`; inode exhaustion; permission bits and their meaning on directories; sticky bit; setuid/setgid; umask; path resolution; TOCTOU and `openat`/`O_NOFOLLOW`; case sensitivity.

The filename is not the file. The inode is the file; a directory entry is just a link pointing at it, and the data survives until the link count *and* the open-fd count both reach zero. That one fact is worth more than any amount of filesystem trivia, because it is the direct explanation of the most common disk incident in production: someone `rm`'d the log, `df` still reports full, and the answer is a daemon holding an fd to a file with no name left.

Directories carry permissions that mean something different from files — execute traverses, read lists, and write means create-and-delete, so write permission on a directory lets you remove a file you have no ability to write. Mounts assemble one tree rather than presenting separate volumes, which is why `rename()` across a mount point fails with `EXDEV` even though it looks like the same filesystem from the path alone.

**Handle:** Reclaim space from a deleted-but-open file — create it, hold it open, `rm` it, prove `df` is unchanged, find it with `lsof +L1`, and truncate it through `/proc/PID/fd/N`.

---

## 5. [Intermediate] Users, Groups, and the Real Security Model

**Cluster:** uid/gid as integers; `/etc/passwd` as userspace name lookup; real/effective/saved uid; setuid binaries; root as uid 0; the capability sets (permitted, effective, inheritable, bounding, ambient); file capabilities and `setcap`; `CAP_NET_BIND_SERVICE`; `CAP_SYS_ADMIN` as the new root; `no_new_privs`; seccomp-bpf; LSMs (SELinux, AppArmor) as an orthogonal check; user namespaces and uid mapping; rootless containers; `sudo`, PAM; the honest limits of container isolation.

The kernel does not know your username. It compares integers, and `/etc/passwd` is a userspace convenience for turning those integers into names — which is precisely why a container running as uid 1000 with no passwd entry works fine while `whoami` fails, and why a bind-mounted host directory shows ownership that looks wrong. The uid is the same number on both sides of the boundary; only the name lookup differs.

Root is not magic, it is uid 0 with a kernel special case, and capabilities are the decomposition of that special case into roughly forty separate privileges you can grant individually. The permission check is a chain of independent gates ANDed together — discretionary bits, then capabilities, then the LSM, then seccomp — and any one of them can deny you. That is why "the mode bits are right and it is still `EACCES`" is a solvable puzzle rather than a mystery: something further down the chain said no, and it wrote about it in the audit log.

**Handle:** Bind port 80 as a non-root user — fail with `EACCES`, grant `CAP_NET_BIND_SERVICE` with `setcap`, verify with `getcap` and `getpcaps`, and express the same thing as a container's `--cap-drop=ALL --cap-add=NET_BIND_SERVICE`.

---

## 6. [Intermediate] Memory: Virtual Memory, Page Cache, and the OOM Killer

**Cluster:** Virtual address spaces, page tables, the MMU; minor vs major page faults; demand paging and overcommit; VIRT/RES/SHR and why RSS double-counts; PSS and `smaps_rollup`; the page cache; `free -h` and the `available` column; the OOM killer, `oom_score_adj`, and the `dmesg` report; the cgroup OOM killer vs the global one; exit 137; swap and swappiness; `memory.max` vs `memory.high`; PSI; cgroup-unaware runtimes reading host memory; allocator arenas and RSS growth that is not a leak.

Linux overcommits: `malloc` returns success without reserving anything, because most programs ask for far more than they touch. That decision buys enormous efficiency and creates one obligation — when the promises come due and the memory is not there, someone has to die. The OOM killer is not a bug or a failure of tuning; it is the necessary consequence of a deliberate lie, and understanding it that way makes its behaviour predictable rather than capricious.

The container case is where this bites hardest. Your cgroup's limit is reached long before the host's, so the cgroup OOM killer fires and kills a process inside the cgroup — usually PID 1, usually your application, with no application log because the process was executed rather than notified. What you see is exit 137 and silence. What you should reach for is `dmesg -T`, `memory.events`, and the knowledge that page cache counts against that limit too, so a file-reading service can be killed for the crime of reading files.

**Handle:** Run an allocator inside a cgroup with `memory.max` set, trigger the OOM kill, and dissect the `dmesg` report line by line — then explain exit 137 and `oom_kill` in `memory.events` from the evidence.

---

## 7. [Advanced] Networking: Sockets, Ports, and DNS

**Cluster:** Sockets as fds; `socket`/`bind`/`listen`/`accept`/`connect`; the SYN queue and the accept queue; `somaxconn` and backlog; listen overflows; binding 127.0.0.1 vs 0.0.0.0; ephemeral port exhaustion; TIME_WAIT and why `tcp_tw_recycle` is gone; `SO_REUSEADDR` vs `SO_REUSEPORT`; blocking vs non-blocking; `select`/`poll`/`epoll`, edge vs level triggered; the resolution path (`getaddrinfo` → `nsswitch.conf` → hosts/dns → `resolv.conf`); systemd-resolved; the `ndots:5` trap; musl vs glibc resolvers; the absence of DNS caching; `ss`, `ip`, `dig`, `getent`, `tcpdump`.

A socket is an fd, so everything from rung 3 applies — but `listen()` hides a detail that costs people entire afternoons: there are two queues, one for half-open handshakes and one for connections ready to be accepted, and when the accept queue overflows the kernel silently drops the SYN-ACK. The client sees a timeout. The server logs nothing, because from the application's perspective nothing happened. `ss -lnt` and the listen-overflow counter are the only witnesses.

Name resolution is the other place where the obvious tool lies to you. `dig` talks to a DNS server directly; your application calls `getaddrinfo`, which consults `nsswitch.conf`, which may check `/etc/hosts` first, apply search domains from `resolv.conf`, and behave differently depending on whether you linked glibc or musl. "`dig` works but the app does not" is not a paradox — it means you asked the wrong question. Ask `getent hosts` instead.

**Handle:** Write a TCP server with an explicit small backlog, drive it until the accept queue overflows, and catch it in `ss -lnt` Recv-Q and the kernel's listen-overflow counter.

---

## 8. [Advanced] Observability: /proc, strace, and Tracing

**Cluster:** `/proc` as exported kernel state; `/proc/PID/{status,cmdline,fd,maps,smaps_rollup,limits,io,stack}`; `/proc/loadavg` and what load average actually counts; `/proc/pressure/*` (PSI); process state codes and D state; `top`/`htop` reading discipline; `vmstat`, `iostat`, `pidstat`, `sar`; `strace` and its `ptrace` overhead; `lsof`; `dmesg -T`; journald and its rate limiting; `perf` and flame graphs; eBPF, `bpftrace`, and the bcc tools; `/proc` not being namespaced and what that does to containers.

`/proc` is rung 1's promise cashed in: the kernel exports its own internal state as a filesystem you can read with `cat`. That design decision is why Linux observability is grep-able rather than API-gated, and it is why every tool in this rung is ultimately a formatter over files you could read yourself.

Two corrections matter more than any tool. First: load average counts uninterruptible tasks, not just runnable ones, so it measures runnable-plus-blocked and a load of 8 on 8 cores may mean the disk is dying rather than the CPU is busy. Second: `/proc` is mostly not namespaced, so `top`, `free`, and `nproc` inside a container cheerfully report the host's resources — which is exactly why runtimes size thread pools from the wrong number and then throttle themselves. `strace` deserves its own warning: it is `ptrace`-based, it can slow a process by one to two orders of magnitude, and attaching it to a hot production path is a way to cause the incident you were investigating. That is what eBPF is for.

**Handle:** Take a mysteriously slow process, diagnose it end to end — state from `ps`, then `/proc`, then `strace -c` to find the syscall storm — and prove the fix with a measurement.

---

## 9. [Expert] Namespaces and cgroups: What a Container Actually Is

**Cluster:** The namespace types (mnt, pid, net, ipc, uts, user, cgroup, time); `clone` flags, `unshare`, `setns`, `/proc/PID/ns/*`; PID namespaces and one-way visibility; net namespaces, veth pairs, bridges, NAT, the pause container; mount namespaces, `pivot_root`, overlayfs and copy-on-write; user namespaces and uid mapping; rootless containers; cgroups v2's unified hierarchy; `cpu.max`, `cpu.weight`, `memory.max`/`memory.high`, `pids.max`, `io.max`; `cpu.stat` and throttling; systemd as cgroup manager; what containers do *not* isolate; gVisor, Kata, Firecracker.

There is no such thing as a container. There is a process — an ordinary one, visible in `ps aux` on the host — that has been given a private view of the world through namespaces and a resource budget through cgroups. Namespaces control what it can *see*; cgroups control what it can *use*. Everything else the container ecosystem sells you is packaging around those two kernel features plus a pivot-rooted filesystem, some dropped capabilities, and a seccomp filter. Build one by hand with `unshare` and the mystique evaporates permanently.

The highest-value consequence is CPU throttling, and it is the most misdiagnosed condition in modern production. `cpu.max` is a quota per 100ms period, not a speed limit — so a service with a one-CPU limit and a thread pool sized from the host's 64 cores burns its entire quota in the first 20ms of each period and then sits frozen for the remaining 80. The p99 is catastrophic. The average CPU utilisation reads 30%. Every dashboard says "not CPU bound," and every dashboard is wrong. `cpu.stat`'s `nr_throttled` is the witness.

The other consequence is honesty about the boundary: one kernel, shared. A kernel vulnerability is a container escape, which is why the "I want an actual VM" projects exist.

**Handle:** Build a container from scratch with no Docker — `unshare` the namespaces, supply a rootfs, `pivot_root`, wire a veth pair, apply a cgroup scope with `cpu.max` and `memory.max` — then find your "contained" process in `ps aux` on the host and explain why it was never contained at all.

---

## 10. [Master] Production Debugging: The Systematic Method

**Cluster:** Stabilise vs diagnose as an explicit choice; snapshot before restart; the USE method (utilisation, saturation, errors per resource); the RED method (rate, errors, duration per service); the 60-second checklist; the resource ladder; saturation as latency before utilisation looks bad; PSI; differential diagnosis and "what changed"; container-first questions (OOMKilled, throttled, `/proc` lying); symptom→cause playbooks; evidence hygiene; correlation vs causation; knowing when to escalate; the blameless postmortem and the systemic fix.

Everything below this rung was mechanism. This one is method, and method is what actually saves you, because at 3am with a pager going off your intuition is a liability and a checklist is not. The anti-pattern has a name and it is the default human behaviour: change something and see if it helps. It destroys the evidence and frequently creates a second, more interesting incident on top of the first.

The first decision is always explicit: stabilise or diagnose. Mitigate first — that is almost always correct — but understand that a restart is an evidence-destroying operation, so grab the snapshot before you pull the trigger. After that, sweep systematically rather than guessing: utilisation, saturation, and errors for each resource in turn, working the ladder from CPU through memory, disk, network, and into the application. Saturation is the signal that matters, because it shows up as latency long before any utilisation gauge looks alarming, which is the whole argument for reading pressure rather than percentages.

Then ask what changed before you ask what is broken, hold your hypotheses to the standard of *tested* rather than *plausible*, change one thing at a time, and close the incident with the systemic fix — the limit, the alert, the changed default — rather than the patch that makes this particular instance go away.

**Handle:** Work a real incident end to end under the method — p99 at 4s with CPU at 30% — and reach cgroup throttling from the evidence, including at least one hypothesis you killed on the way, then prove the fix with a measurement.
