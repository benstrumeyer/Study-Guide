Linux Unix. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/linux-unix/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/linux-unix/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/linux-unix/concepts.md)
4. [The Unix Model And The Kernel Boundary](https://github.com/benstrumeyer/Study-Guide/blob/main/linux-unix/lessons/L01-the-unix-model-and-the-kernel-boundary.md)
5. [Processes Fork Exec And Signals](https://github.com/benstrumeyer/Study-Guide/blob/main/linux-unix/lessons/L02-processes-fork-exec-and-signals.md)
6. [File Descriptors Pipes And Redirection](https://github.com/benstrumeyer/Study-Guide/blob/main/linux-unix/lessons/L03-file-descriptors-pipes-and-redirection.md)
7. [The Filesystem Inodes Links And Mounts](https://github.com/benstrumeyer/Study-Guide/blob/main/linux-unix/lessons/L04-the-filesystem-inodes-links-and-mounts.md)
8. [Users Groups And Capabilities](https://github.com/benstrumeyer/Study-Guide/blob/main/linux-unix/lessons/L05-users-groups-and-capabilities.md)
9. [Memory Page Cache And The Oom Killer](https://github.com/benstrumeyer/Study-Guide/blob/main/linux-unix/lessons/L06-memory-page-cache-and-the-oom-killer.md)
10. [Networking Sockets Ports And Dns](https://github.com/benstrumeyer/Study-Guide/blob/main/linux-unix/lessons/L07-networking-sockets-ports-and-dns.md)
11. [Observability Proc Strace And Tracing](https://github.com/benstrumeyer/Study-Guide/blob/main/linux-unix/lessons/L08-observability-proc-strace-and-tracing.md)
12. [Namespaces And Cgroups](https://github.com/benstrumeyer/Study-Guide/blob/main/linux-unix/lessons/L09-namespaces-and-cgroups.md)
13. [Production Debugging The Systematic Method](https://github.com/benstrumeyer/Study-Guide/blob/main/linux-unix/lessons/L10-production-debugging-the-systematic-method.md)
14. [Cheatsheet](https://github.com/benstrumeyer/Study-Guide/blob/main/linux-unix/cheatsheet.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/linux-unix/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/linux-unix/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/linux-unix/dictionary.md)


Part 1. Index.

Linux/Unix, Systems Programming and Production Operations.
From "Linux is the thing inside my container" to "I know what the kernel is doing for me, and I can prove it when the box misbehaves."

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: the Unix model and the kernel boundary
L02: processes, fork/exec, and signals
L03: file descriptors, pipes, and redirection
L04: the filesystem, inodes, links, and mounts
L05: users, groups, and the real security model
L06: memory, virtual memory, page cache, and the OOM killer
L07: networking, sockets, ports, and DNS
L08: observability, /proc, strace, and tracing
L09: namespaces and cgroups, what a container actually is
L10: production debugging, the systematic method

An honest note on what this guide is.

This guide exists because an application form asked how many years you have developed production software on Linux/Unix, and the honest answer was uncomfortable. So read this part first.

This guide builds understanding. It does not manufacture years. Working through all ten lessons will give you a correct mental model of the process model, the kernel boundary, the filesystem, memory, and what a container actually is. It will make you materially better at diagnosing a misbehaving box. It will not make it true that you have operated Linux in production for longer than you have, and no amount of study converts into experience you did not have.

The distinction that matters on an application form is between understanding and exposure:
Understanding is what this guide gives you. You can explain why a container gets OOM killed with no application logs, and you can prove it from dmesg and memory.events. That is real and it is yours to claim.
Exposure is time spent responsible for systems that were breaking in ways you did not choose. That comes from carrying a pager, not from reading. This guide cannot give it to you.

What you can say honestly: you have shipped production software that runs on Linux, in containers, on AWS and Azure, for the span you have actually been doing that. You develop on Windows. You have working knowledge of the runtime environment and you are deepening it deliberately. That is a defensible, accurate, and frankly common answer for a full stack engineer at your level. It is also a better answer than an inflated number that collapses in the first technical screen, because the interviewer's follow up is not "how many years", it is "tell me about a time it broke."

Read the guide so you have a real answer to the second question. Do not let it tempt you into a false answer to the first.

Where this sits relative to the other guides.

This guide covers the layer underneath the container. It deliberately does not duplicate:
Docker, Containers, image authoring, layers, Dockerfiles, Compose. L02 and L09 here explain why the PID 1 and overlayfs behaviours in that guide exist.
Kubernetes, Container Orchestration, the orchestration layer. L06, L07, and L09 here explain what a resources.limits block actually does to a process.

Read this one when you want to know what is happening below the abstraction. Read those when you want to operate the abstraction.


Part 2. Rubric.

Linux/Unix, Systems Programming and Production Operations: 1, 10 Self Assessment Rubric.

Linux punishes the gap between "I have used this" and "I know what this does." The levels below are deliberately concrete: each one names a specific thing you can do, not a vague familiarity claim. Read each description and pick the highest level where you can say "yes, I've done this and understood what was happening." The level above that is your next target.
Note on version specific details: The Linux ecosystem moves, and a lot of widely circulated advice is a decade stale. cgroups v2 is the default on current distros and v1 is on its way out; ss has replaced netstat and ip has replaced ifconfig; nftables has largely displaced iptables; tcp tw recycle was removed outright. Where specifics matter, sysctl names, cgroup file layouts, default limits, verify against the kernel documentation, man7.org, and your actual distro rather than trusting any static source (including this one).
Note on honesty: This rubric measures understanding, not tenure. Level 8 here does not mean "eight years." See the honest framing note before you translate any of this onto an application form.


Part 3. Concepts.

Linux/Unix, Systems Programming and Production Operations: CONCEPTS Ladder.

Linux is the substrate almost everything you ship runs on, and it is the layer most application engineers never look at directly. That works right up until it does not: the container dies with exit 137 and no logs, the disk is full but nothing is on it, p99 latency triples while the CPU graph sits at 30%. Every one of those is legible if you know the model underneath, and inscrutable if you do not.

This ladder takes you from the kernel boundary to a systematic production debugging method. Each rung is a prerequisite for the one above it; resist the urge to skip. The container material at rung 9 is the payoff of rungs 1 through 8, and it will not land without them.
Beginner The Unix Model and the Kernel Boundary.

Cluster: Everything is a file (and where that leaks); user mode vs kernel mode; the syscall mechanism (syscall number, argument registers, negative errno return); libc as a userspace wrapper; glibc vs musl; the vDSO; errno; static vs dynamic linking; strace as the way to see the boundary; the kernel ABI stability promise vs userspace library instability.

The kernel owns the hardware and your process owns nothing, every file read, every byte sent, every page of memory is a request across a privilege boundary. A syscall is that request: a specific machine instruction that traps into the kernel, hands over a number and some arguments, and returns a value where negative means an error code. Almost everything you call in C, Go, Node, or.NET eventually bottoms out in one of roughly three hundred of these, which is why strace is the single most clarifying tool a newcomer can run: it makes the invisible boundary into a scrolling list.

"Everything is a file" is a real design commitment rather than a slogan, devices, pipes, and the kernel's own state in all present the same read/write/close interface, but it leaks honestly at the edges, and knowing where (sockets need their own calls; ioctl is the junk drawer) is more useful than believing the slogan.

Handle: Write the same operation twice, once through libc, once as a raw syscall, run both under strace, and explain the difference between the kernel's negative errno return and libc's errno.
Beginner Processes, fork/exec, and Signals.

Cluster: The process as address space + fd table + credentials; fork and copy on write; why fork then exec is two steps; posix spawn; the process tree, PPID, orphan reparenting, subreapers; zombies and reaping via wait/waitpid/SIGCHLD; process groups, sessions, controlling terminals, SIGHUP; the signal set, default dispositions, uncatchable SIGKILL/SIGSTOP; async signal safety; EINTR; exit codes and the 128+N convention; PID 1 and its missing default dispositions.

Unix creates processes by cloning one and then replacing its program, a design that looks wasteful until you notice that the gap between fork and exec is exactly where the child can rearrange its file descriptors, and that this is the entire mechanism behind shell redirection and pipes. Copy on write makes the clone cheap: the pages are shared until someone writes.

Signals are the kernel's crude interrupt mechanism for processes, and their crudeness is the point, they carry almost no information, they can arrive at any instruction, and two of them cannot be caught at all. The production critical consequence lives at PID 1: the kernel gives PID 1 no default signal dispositions, so a process that inherits that slot and never installs a SIGTERM handler simply ignores it. That single invariant explains why so many containers take ten seconds to die and lose data on the way out.

Handle: Write a program that forks, execs, deliberately leaves a zombie, then reaps it via SIGCHLD, observing state Z in ps before and after.
Novice File Descriptors, Pipes, and Redirection.

Cluster: The three level model (fd table becomes open file description becomes inode); fds 0/1/2; open/read/write/close/dup2/pipe/fcntl; O APPEND atomicity; O CLOEXEC and fd leaks; shell redirection desugared into dup2; pipes as kernel ring buffers; SIGPIPE/EPIPE; PIPE BUF; named pipes; stdio buffering (line vs block); RLIMIT NOFILE and EMFILE; lsof.

A file descriptor is a small integer indexing a per process table, but the table entry points at a shared kernel object, the open file description, which is where the offset actually lives. That indirection is the whole model, and almost every surprising I/O behaviour follows from it: two independent open calls get separate offsets, a dup2 or a fork gets a shared one. Once you can draw the three levels, shell redirection stops being syntax and becomes obvious mechanism.

Pipes are fixed size kernel buffers with an EOF protocol, and the protocol has teeth: write to a pipe whose read end is closed and you get SIGPIPE, whose default disposition kills you. That is a feature, it is how head stops a producer, and it is a production incident when the producer was your service. Meanwhile stdio quietly switches from line buffered to block buffered the moment stdout is a pipe rather than a terminal, which is the real reason logs vanish under and reappear the moment you attach a TTY.

Handle: Implement by hand with pipe, fork, dup2, and exec, closing every fd correctly, and explain what hangs if you skip any single close.
Novice The Filesystem: Inodes, Links, and Mounts.

Cluster: Inodes as file identity; directories as name becomes inode tables; link counts; unlink vs delete; the deleted but open file; hard links vs symlinks; rename atomicity and EXDEV; the durable write idiom (temp, fsync, rename, fsync the directory); the single tree vs drive letters; mount, bind mounts, tmpfs, overlayfs; df vs du; inode exhaustion; permission bits and their meaning on directories; sticky bit; setuid/setgid; umask; path resolution; TOCTOU and openat/O NOFOLLOW; case sensitivity.

The filename is not the file. The inode is the file; a directory entry is just a link pointing at it, and the data survives until the link count and the open fd count both reach zero. That one fact is worth more than any amount of filesystem trivia, because it is the direct explanation of the most common disk incident in production: someone rm'd the log, df still reports full, and the answer is a daemon holding an fd to a file with no name left.

Directories carry permissions that mean something different from files, execute traverses, read lists, and write means create and delete, so write permission on a directory lets you remove a file you have no ability to write. Mounts assemble one tree rather than presenting separate volumes, which is why rename across a mount point fails with EXDEV even though it looks like the same filesystem from the path alone.

Handle: Reclaim space from a deleted but open file, create it, hold it open, rm it, prove df is unchanged, find it with, and truncate it through.
Intermediate Users, Groups, and the Real Security Model.

Cluster: uid/gid as integers; as userspace name lookup; real/effective/saved uid; setuid binaries; root as uid 0; the capability sets (permitted, effective, inheritable, bounding, ambient); file capabilities and setcap; CAP NET BIND SERVICE; CAP SYS ADMIN as the new root; no new privs; seccomp bpf; LSMs (SELinux, AppArmor) as an orthogonal check; user namespaces and uid mapping; rootless containers; sudo, PAM; the honest limits of container isolation.

The kernel does not know your username. It compares integers, and is a userspace convenience for turning those integers into names, which is precisely why a container running as uid 1000 with no passwd entry works fine while whoami fails, and why a bind mounted host directory shows ownership that looks wrong. The uid is the same number on both sides of the boundary; only the name lookup differs.

Root is not magic, it is uid 0 with a kernel special case, and capabilities are the decomposition of that special case into roughly forty separate privileges you can grant individually. The permission check is a chain of independent gates ANDed together, discretionary bits, then capabilities, then the LSM, then seccomp, and any one of them can deny you. That is why "the mode bits are right and it is still EACCES" is a solvable puzzle rather than a mystery: something further down the chain said no, and it wrote about it in the audit log.

Handle: Bind port 80 as a non root user, fail with EACCES, grant CAP NET BIND SERVICE with setcap, verify with getcap and getpcaps, and express the same thing as a container's.
Intermediate Memory: Virtual Memory, Page Cache, and the OOM Killer.

Cluster: Virtual address spaces, page tables, the MMU; minor vs major page faults; demand paging and overcommit; VIRT/RES/SHR and why RSS double counts; PSS and smaps rollup; the page cache; and the available column; the OOM killer, oom score adj, and the dmesg report; the cgroup OOM killer vs the global one; exit 137; swap and swappiness; memory.max vs memory.high; PSI; cgroup unaware runtimes reading host memory; allocator arenas and RSS growth that is not a leak.

Linux overcommits: malloc returns success without reserving anything, because most programs ask for far more than they touch. That decision buys enormous efficiency and creates one obligation, when the promises come due and the memory is not there, someone has to die. The OOM killer is not a bug or a failure of tuning; it is the necessary consequence of a deliberate lie, and understanding it that way makes its behaviour predictable rather than capricious.

The container case is where this bites hardest. Your cgroup's limit is reached long before the host's, so the cgroup OOM killer fires and kills a process inside the cgroup, usually PID 1, usually your application, with no application log because the process was executed rather than notified. What you see is exit 137 and silence. What you should reach for is, memory.events, and the knowledge that page cache counts against that limit too, so a file reading service can be killed for the crime of reading files.

Handle: Run an allocator inside a cgroup with memory.max set, trigger the OOM kill, and dissect the dmesg report line by line, then explain exit 137 and oom kill in memory.events from the evidence.
Advanced Networking: Sockets, Ports, and DNS.

Cluster: Sockets as fds; socket/bind/listen/accept/connect; the SYN queue and the accept queue; somaxconn and backlog; listen overflows; binding 127.0.0.1 vs 0.0.0.0; ephemeral port exhaustion; TIME WAIT and why tcp tw recycle is gone; SO REUSEADDR vs SO REUSEPORT; blocking vs non blocking; select/poll/epoll, edge vs level triggered; the resolution path (getaddrinfo becomes nsswitch.conf becomes hosts/dns becomes resolv.conf); systemd resolved; the trap; musl vs glibc resolvers; the absence of DNS caching; ss, ip, dig, getent, tcpdump.

A socket is an fd, so everything from rung 3 applies, but listen hides a detail that costs people entire afternoons: there are two queues, one for half open handshakes and one for connections ready to be accepted, and when the accept queue overflows the kernel silently drops the SYN ACK. The client sees a timeout. The server logs nothing, because from the application's perspective nothing happened. and the listen overflow counter are the only witnesses.

Name resolution is the other place where the obvious tool lies to you. dig talks to a DNS server directly; your application calls getaddrinfo, which consults nsswitch.conf, which may check first, apply search domains from resolv.conf, and behave differently depending on whether you linked glibc or musl. "dig works but the app does not" is not a paradox, it means you asked the wrong question. Ask instead.

Handle: Write a TCP server with an explicit small backlog, drive it until the accept queue overflows, and catch it in Recv Q and the kernel's listen overflow counter.
Advanced Observability: /proc, strace, and Tracing.

Cluster: as exported kernel state; and what load average actually counts; (PSI); process state codes and D state; top/htop reading discipline; vmstat, iostat, pidstat, sar; strace and its ptrace overhead; lsof; journald and its rate limiting; perf and flame graphs; eBPF, bpftrace, and the bcc tools; not being namespaced and what that does to containers.

is rung 1's promise cashed in: the kernel exports its own internal state as a filesystem you can read with cat. That design decision is why Linux observability is grep able rather than API gated, and it is why every tool in this rung is ultimately a formatter over files you could read yourself.

Two corrections matter more than any tool. First: load average counts uninterruptible tasks, not just runnable ones, so it measures runnable plus blocked and a load of 8 on 8 cores may mean the disk is dying rather than the CPU is busy. Second: is mostly not namespaced, so top, free, and nproc inside a container cheerfully report the host's resources, which is exactly why runtimes size thread pools from the wrong number and then throttle themselves. strace deserves its own warning: it is ptrace based, it can slow a process by one to two orders of magnitude, and attaching it to a hot production path is a way to cause the incident you were investigating. That is what eBPF is for.

Handle: Take a mysteriously slow process, diagnose it end to end, state from ps, then, then to find the syscall storm, and prove the fix with a measurement.
Expert Namespaces and cgroups: What a Container Actually Is.

Cluster: The namespace types (mnt, pid, net, ipc, uts, user, cgroup, time); clone flags, unshare, setns; PID namespaces and one way visibility; net namespaces, veth pairs, bridges, NAT, the pause container; mount namespaces, pivot root, overlayfs and copy on write; user namespaces and uid mapping; rootless containers; cgroups v2's unified hierarchy; cpu.max, cpu.weight, memory.max/memory.high, pids.max, io.max; cpu.stat and throttling; systemd as cgroup manager; what containers do not isolate; gVisor, Kata, Firecracker.

There is no such thing as a container. There is a process, an ordinary one, visible in on the host, that has been given a private view of the world through namespaces and a resource budget through cgroups. Namespaces control what it can see; cgroups control what it can use. Everything else the container ecosystem sells you is packaging around those two kernel features plus a pivot rooted filesystem, some dropped capabilities, and a seccomp filter. Build one by hand with unshare and the mystique evaporates permanently.

The highest value consequence is CPU throttling, and it is the most misdiagnosed condition in modern production. cpu.max is a quota per 100ms period, not a speed limit, so a service with a one CPU limit and a thread pool sized from the host's 64 cores burns its entire quota in the first 20ms of each period and then sits frozen for the remaining 80. The p99 is catastrophic. The average CPU utilisation reads 30%. Every dashboard says "not CPU bound," and every dashboard is wrong. cpu.stat's nr throttled is the witness.

The other consequence is honesty about the boundary: one kernel, shared. A kernel vulnerability is a container escape, which is why the "I want an actual VM" projects exist.

Handle: Build a container from scratch with no Docker, unshare the namespaces, supply a rootfs, pivot root, wire a veth pair, apply a cgroup scope with cpu.max and memory.max, then find your "contained" process in on the host and explain why it was never contained at all.
Master Production Debugging: The Systematic Method.

Cluster: Stabilise vs diagnose as an explicit choice; snapshot before restart; the USE method (utilisation, saturation, errors per resource); the RED method (rate, errors, duration per service); the 60 second checklist; the resource ladder; saturation as latency before utilisation looks bad; PSI; differential diagnosis and "what changed"; container first questions (OOMKilled, throttled, lying); symptom becomes cause playbooks; evidence hygiene; correlation vs causation; knowing when to escalate; the blameless postmortem and the systemic fix.

Everything below this rung was mechanism. This one is method, and method is what actually saves you, because at 3am with a pager going off your intuition is a liability and a checklist is not. The anti pattern has a name and it is the default human behaviour: change something and see if it helps. It destroys the evidence and frequently creates a second, more interesting incident on top of the first.

The first decision is always explicit: stabilise or diagnose. Mitigate first, that is almost always correct, but understand that a restart is an evidence destroying operation, so grab the snapshot before you pull the trigger. After that, sweep systematically rather than guessing: utilisation, saturation, and errors for each resource in turn, working the ladder from CPU through memory, disk, network, and into the application. Saturation is the signal that matters, because it shows up as latency long before any utilisation gauge looks alarming, which is the whole argument for reading pressure rather than percentages.

Then ask what changed before you ask what is broken, hold your hypotheses to the standard of tested rather than plausible, change one thing at a time, and close the incident with the systemic fix, the limit, the alert, the changed default, rather than the patch that makes this particular instance go away.

Handle: Work a real incident end to end under the method, p99 at 4s with CPU at 30%, and reach cgroup throttling from the evidence, including at least one hypothesis you killed on the way, then prove the fix with a measurement.


Part 4. The Unix Model And The Kernel Boundary.

The Unix Model and the Kernel Boundary.
There is exactly one door: every effect your program has on the outside world is a syscall through a hardware enforced boundary, and once you can see that door you can debug things that otherwise look like magic.

Tier: Beginner Lesson handle: Run strace on a misbehaving process and read the syscall trace to find where it actually failed, instead of guessing from a stack trace.

Intuition.

Think about a bank teller window from the 1970s, the kind with thick glass and a small drawer at the bottom. You are on the customer side. The money, the ledgers, the vault, and the authority to move any of it are on the other side. You cannot reach through the glass. You cannot lean over and grab a stack of bills. The only way anything moves is that you write your request on a slip, put it in the drawer, and push. The teller reads the slip, decides whether you are allowed, does the thing, and pushes a receipt back.

That is the kernel boundary, and the glass is enforced by the CPU, not by convention. Your process runs in user mode, where a whole category of instructions simply does not work, you cannot touch a disk controller, you cannot map arbitrary physical memory, you cannot read another process's pages. The kernel runs in a privileged mode where it can do all of that. The slip in the drawer is a syscall. Everything your program does that leaves its own address space, opening a file, sending a packet, allocating memory from the OS, forking, printing a line, is a slip through that drawer. There is no back door. There is no "just this once."

Now the part that makes Unix specific rather than generic. Most operating systems give the teller a hundred different windows: one for files, one for network, one for devices, one for pipes, one for the registry. Unix made a bet that almost everything could be a slip of the same shape. You get back a small integer, a file descriptor, and then read, write, and close work on it. A file on disk. A TCP connection. A terminal. A pipe to another process. A hardware device in. A kernel data structure exposed as text under. The uniformity is the point: cat, grep, and every shell redirection you have ever written work on all of those without knowing what any of them are, because they all speak the same three verbs.

That bet is genuinely powerful and genuinely leaky, and being honest about the leak is more useful than repeating the slogan. You cannot. To get a socket fd you must call socket, then bind or connect, verbs that exist only for sockets. Once you have the fd, read/write mostly work, but "mostly" is doing real work in that sentence: you cannot lseek a socket, and write on a socket can partially succeed in ways a regular file write will not. Plan 9 later went further and made the network actually be a filesystem; Linux did not. So "everything is a file" is best read as "everything is a file descriptor, and the descriptor is a uniform handle over a decidedly non uniform set of things."

Here is why you should care, coming from where you are coming from. You develop on Windows and deploy into containers. A container is not a VM, it is a normal process on the host, hitting the host's kernel through this exact same door. Your Alpine image ships a different C library than your Debian image, but both of them are just different sets of slips going through the same window to the same teller. Almost every strange container failure you will ever hit, "works on my machine, segfaults in prod", "GLIBC 2.34 not found", "DNS resolves differently in Alpine", lives in the thin layer between your code and that door. This lesson is about learning to see the door.

What's actually happening.

The two modes and the transition.

x86 64 CPUs have privilege rings. Linux uses exactly two of them: ring 3 for userspace, ring 0 for the kernel. Ring 3 code physically cannot execute privileged instructions or touch kernel memory, the MMU and the CPU's privilege checks enforce it, and violations raise a fault rather than politely failing.

There are exactly three ways to leave ring 3:
A syscall, you asked. Voluntary.
An interrupt, hardware wanted attention (timer, NIC, disk). Involuntary, unrelated to what you were doing.
A fault/exception, you did something that needs the kernel's help or judgment (page fault, divide by zero, illegal instruction). Involuntary, and caused by you.

A page fault is worth pausing on, because it is the reason "memory access" and "I/O" are not as different as they look. When you touch a page that is mapped but not resident, the CPU traps to ring 0, the kernel goes and gets it (maybe from disk, maybe zero fills it), and returns, and your instruction re executes as if nothing happened. Your code did not call anything. The kernel ran anyway. This is why mmap ing a file and reading it "without syscalls" is a half truth: you traded explicit read calls for implicit page faults.

What a syscall literally is.

On x86 64 Linux, per (https://www.man7.org/linux/man pages/man2/syscall.2.html), the convention is:

Then you execute one instruction: syscall.

Two details that trip people up. First, arg 4 is r10, not rcx, even though the normal C function ABI uses rcx, because the syscall instruction itself clobbers rcx (it stashes the return address there) and r11 (it stashes rflags). The syscall ABI and the C ABI are deliberately different, which is exactly why a wrapper has to exist. Second, there are only six argument registers, which is why syscalls with more inputs (mmap, historically clone) take a struct pointer instead.

The syscall number is not a name. It is an index into sys call table, and the numbers differ per architecture. write is 1 on x86 64 and 64 on arm64. Never hardcode them; use SYS write from. Verify the current table for your arch at or in.

The negative errno convention (the part people get wrong).

The kernel does not have an errno. It returns a single signed value in rax. On failure it returns a small negative number in the range to roughly, the negated errno. means EBADF. means ENOENT.

libc is what turns that into the C convention you know: if the return is in the error range, libc negates it, stores it in errno, and returns.

This matters concretely: if you make a raw syscall via inline asm or via Go's syscall package internals, errno is not set, you get the negative value directly and must interpret it yourself. It also explains an apparent absurdity: lseek can legitimately return a huge value that looks negative ish, and mmap returns a pointer that could theoretically collide with the error range. The kernel reserves the top window specifically so those cases stay unambiguous.

errno itself is thread local (it is a macro expanding to something like ). It is only meaningful immediately after a failed call. Anything in between, including a logging call, including a printf, can and will clobber it.

libc is a library, not the OS.

This is the single most important mental correction for someone coming from Windows.

On Linux, the kernel syscall interface is the stable ABI. libc is just a userspace library that wraps it. You can write a working Linux binary with zero libc, Go famously does exactly this for most syscalls on Linux, statically emitting syscall instructions itself. glibc, musl, bionic, and dietlibc are alternative implementations of the same wrapping job.

So when you swap for, you are not changing kernels. You are changing which library sits between your code and an unchanged kernel. Everything below the door is identical. Everything in that thin layer is up for grabs.

glibc vs musl, the real production trap.

Per the musl wiki's own list of functional differences, these are not cosmetic:
Default thread stack size. musl defaults to 128 KB (80 KB before 1.1.21). glibc derives it from RLIMIT STACK, typically 2, 8 MB. A deeply recursive parser that is fine on Debian segfaults on Alpine. musl chose the small default on purpose: it targets systems with resource limits and no overcommit, where 8 MB per thread wrecks accounting. Since musl 1.1.21 you can raise it at link time with, or per thread with pthread attr setstacksize.
DNS resolution. musl queries all nameservers in resolv.conf in parallel and takes the first response; glibc tries them sequentially. musl also handles search domains differently, it will not fall back through search the way glibc does. In Kubernetes, where resolv.conf is generated with and a search list, this is a real behavior change, not a theoretical one. See (././kubernetes/ index.md) for the cluster DNS side of that story.
dlclose is a no op. musl loads shared libraries permanently for the process lifetime. glibc refcounts and unloads. If you rely on destructors running or static storage resetting on unload, musl silently will not do it.
No LD PRELOAD shaped NSS. glibc's Name Service Switch plugin architecture does not exist in musl. If something in your stack expects nsswitch.conf to work, it will not.

For.NET specifically: Alpine needs the / RID, which are real, documented RIDs in the RID catalog. Note that as of.NET 8+ the SDK uses a smaller portable RID graph and no longer resolves distro specific RIDs by default, so a NuGet package shipping a native built against glibc will restore fine and then fail to load at runtime on Alpine. That failure surfaces as a DllNotFoundException at first use, not at build. Same class of problem for Node: any package with a prebuilt native addon (, sharp, ) may have no musl prebuild and will either compile from source in your image or fall over.

Symbol versioning: why "GLIBC 2.34 not found" happens.

glibc uses ELF symbol versioning. A single libc.so.6 exports several versions of the same symbol name, tagged like and. When you link, the linker records the highest version it saw. That binary then requires a glibc at least that new.

This is why glibc is backward compatible but not forward compatible: a binary built on glibc 2.31 runs on 2.36; a binary built on 2.36 does not run on 2.31. It fails at load time with. This is the classic multi stage Dockerfile bug, build stage on a newer base, runtime stage on an older slim base.

Two things to internalize. First, symlinking a newer libc over an older one does not fix it; the version tags are structural, and you will get crashes rather than a clean error. The fix is to build against the oldest glibc you intend to deploy to, i.e. make your build image's glibc ≤ your runtime image's. Second, and this is the honest asymmetry worth staring at:
Linus's rule, "we do not break userspace", makes the kernel ABI effectively permanent. The kernel documents a backward compatibility guarantee of at least two years for stable interfaces, and in practice syscalls are never removed. A statically linked binary from 2005 still runs on a 2026 kernel. But glibc is userspace, and that promise does not cover it. Nearly every "Linux binary compatibility" complaint you have ever heard is not about the kernel at all, it is about glibc symbol versioning.

vDSO: the syscall that isn't.

Ring transitions are cheap now (tens to low hundreds of nanoseconds) but not free, and Meltdown/Spectre mitigations (KPTI) made them meaningfully worse. For a handful of calls that get hammered, clocks especially, that overhead is the whole cost.

The kernel's answer is the vDSO (virtual dynamic shared object): a small shared library the kernel maps into every process's address space at exec time. Per (https://man7.org/linux/man pages/man7/vdso.7.html), x86 64 exports vdso clock gettime, vdso gettimeofday, vdso time, and vdso getcpu.

The kernel keeps a page of timekeeping data updated and maps it read only into your process. vdso clock gettime is ordinary userspace code that reads that page and does arithmetic. No syscall instruction. No ring transition. libc resolves the vDSO symbol at startup and routes clock gettime there transparently.

This is why DateTime.UtcNow in a hot loop is not a syscall storm, and it is why strace on a timestamp heavy program shows suspiciously few clock calls, strace cannot see the vDSO, because nothing crosses the boundary to trace. That is not strace lying; it is the boundary genuinely not being crossed.

Caveat worth knowing: the fast path depends on the clocksource. If your machine falls back to a clocksource the vDSO cannot handle (some virtualized environments end up on xen or acpi pm rather than tsc), clock gettime silently degrades to a real syscall and gets 10, 50x slower. Check with:

Static vs dynamic linking.

That last row is the trap. Statically linking glibc "works" until you call getaddrinfo or getpwnam, because NSS dlopens plugins at runtime, which a static binary cannot reliably do. glibc will warn at link time and then fail at runtime in prod. musl has no such problem: fully static musl binaries are genuinely self contained, which is exactly why Rust's target and Go's default static builds are the standard recipe for images. See (././docker/ index.md) for the image layering side.

Check any binary:

The workflow (copy this).
Establish what the binary needs before you ship it. for static/dynamic, for shared deps. If any appears, you have a runtime failure waiting.
Find the glibc floor your binary demands. That is the minimum glibc your runtime image must have. Compare against in the runtime image, not the build image.
Reproduce the failure under strace, not under a debugger. Use always, you almost certainly have threads or children, and without it you will trace the wrong task and conclude nothing happened.
Filter to the boundary you suspect. for "can't find the file / can't reach the service" bugs., and are the shorthand classes.
Read the trace backwards from the death. The last few syscalls before the failure are the actual story. Look for the first call returning / /. The errno is the answer; the stack trace was the guess.
Distinguish "no syscall" from "failed syscall". If the trace shows the call was never made, the bug is above the boundary, in your code, your config, your DI container. If the call was made and returned an errno, the bug is below, permissions, paths, network, kernel policy. This single fork saves hours.
When strace shows nothing at all, suspect the vDSO or a cache. Time calls and (on newer kernels) some getrandom paths do not cross the boundary. Absence of a syscall is evidence, not a dead end.
Confirm your fix at the boundary, not in the logs. Re run the same filtered strace and verify the specific call now returns success. Logs can lie about what was attempted; the syscall trace cannot.

Produce the artifact.

A single program that performs the same operation two ways, through libc, and via a raw syscall, so you can watch the boundary behave identically while errno does not.

Run it under strace, tracing only what we care about:

Representative output (your fd numbers and timings will differ):

Step by step trace.

1, The two calls are indistinguishable to strace. One went through glibc's wrapper; one was four lines of inline asm. strace sees identical entries because strace watches the boundary, and at the boundary they are the same event. This is the proof that libc is not privileged, it is just a library that happens to know the calling convention.

2, strace prints for both failures. Note that strace is editorializing. The kernel returned in rax in both cases. strace applies the libc convention when rendering. Your program saw two different things.

3, gave. The wrapper saw rax in the error range, negated it into errno, and returned the sentinel. This is the entire job of the wrapper layer, visible in one line.

4, gave. The kernel handed us directly. errno stayed 0 because nothing set it, we skipped the only code that would have. If you take one thing from this artifact, take this: errno is a userspace convention, not a kernel feature. Any code doing raw syscalls (Go's runtime, a hand rolled seccomp shim, an inline asm hot path) that then reads errno is reading garbage from an unrelated earlier call.

5, clock gettime never appears in the trace, despite explicitly asking for it. The line printed. The value is real and correct. But no syscall was made, libc resolved it to vdso clock gettime, which read a kernel maintained page already mapped into our address space and did arithmetic. Nothing crossed the boundary, so there was nothing to trace. On a VM whose clocksource is not tsc, re run this and the line will appear, that is you watching the vDSO fast path fail closed into a real syscall.

6, Everything before main is invisible here because we filtered. Drop and re run: you will see execve, then a long parade of openat/mmap/mprotect as ld.so locates and maps libc.so.6. That prologue is dynamic linking, happening at the boundary, before your first line runs. It is also exactly where dies, which is why that error appears before any of your logging.

Pitfalls.

1. Building on a newer glibc than you deploy to

Symptom. Never reaches main. No application logs.

What happens: Your multi stage Dockerfile builds on a base with glibc 2.36 and copies the artifact into a runtime base with 2.31. The linker recorded a requirement for the newest symbol version it saw. glibc is backward compatible, never forward compatible.

Fix: Make build image glibc ≤ runtime image glibc, usually by pinning both to the same distro release. Verify with in both stages, and gate it in CI. Symlinking a newer libc in is not a fix; it segfaults instead of erroring cleanly.

2. Treating Alpine as "just a smaller Debian"

Symptom: Image builds. Container starts. Then DllNotFoundException, or a native Node addon throws, or a Python wheel imports and immediately segfaults.

What happens: Alpine ships musl, not glibc. A native compiled against glibc will not load. For.NET, the RID must be /; since.NET 8 the SDK uses a portable RID graph and no longer resolves distro specific RIDs, so a glibc only native NuGet asset restores successfully and fails at first use, build green, runtime red.

Fix: Set the RID explicitly and use the.NET base tags. For Node, confirm your native deps publish musl prebuilds (many do not) or accept a compile from source step. If you cannot verify every native dep, use /Debian; Alpine's size win is not worth an unbounded audit.

3. Recursive or deep stack code segfaulting only on Alpine

Symptom: Works everywhere; segfaults in the Alpine image, usually under load, usually in a parser or serializer. No exception, no stack trace, just SIGSEGV.

What happens: musl's default thread stack is 128 KB (80 KB pre 1.1.21). glibc gives 2, 8 MB from RLIMIT STACK. Your recursion depth was always fine at 8 MB. It is not fine at 128 KB. Runtimes that spawn their own threads (the.NET thread pool, libuv) inherit the small default unless they set it explicitly.

Fix: Raise it at link time with (musl ≥ 1.1.21), or per thread via pthread attr setstacksize. Better: bound the recursion. If you cannot change either, this is a real reason not to use Alpine.

4. Reading errno after anything at all

Symptom: Error handling reports a plausible but completely wrong cause, ENOENT on a network timeout, Success on a hard failure.

What happens: errno is thread local, only valid immediately after a failed call, and never cleared on success. Any intervening call, a log line, a printf, a strerror, an allocation, can set it. And raw syscalls do not set it at all.

Fix: Capture it into a local on the line after the failing call, before anything else runs. If you make raw syscalls, interpret the negative return value yourself and never consult errno.

5. Running strace without and concluding the process "isn't doing anything"

Symptom: You attach to your server, it is visibly serving traffic, and the trace shows a bare epoll wait loop or nothing.

What happens: Without, strace follows only the initial thread. Your.NET or Node process does its real work on pool threads. You traced the supervisor and watched it wait.

Fix: Always. To attach to something running. If attach fails with in a container, you need (or the host's ptrace scope relaxed), and note the default Docker seccomp profile blocks ptrace on older versions.

6. Assuming the container has its own kernel

Symptom: A container that needs a specific kernel feature, a syscall, an io uring op, an fs feature, a sysctl, works on your CI host and fails in prod. Or an arm64 image mysteriously fails on amd64 under emulation.

What happens: A container is a process on the host, using the host's kernel. The image supplies userspace only. Your Ubuntu 24.04 image on a CentOS 7 host is running a 3.10 kernel, whatever the image's claims. inside the container reports the host's kernel, and that is not a bug.

Fix: Treat the host kernel version as a real deployment constraint. Check on the actual nodes. Node pool kernel skew in a Kubernetes cluster is a genuine source of "only fails on some pods", see (././kubernetes/ index.md).

7. Statically linking glibc and then resolving a hostname

Symptom: A image works for everything except DNS. getaddrinfo fails or returns nothing. You may have ignored a link time warning about getaddrinfo requiring shared libraries at runtime.

What happens: glibc's NSS dlopens plugins (libnss dns.so, libnss files.so) at runtime. A static binary has no working dynamic loader, so lookups fail, but only for the NSS backed calls, which is why everything else looks fine.

Fix: Do not statically link glibc if you need name resolution. Use musl instead ( for Rust; Go's pure Go resolver via ), musl has no NSS and static musl binaries genuinely are self contained.

8. Blaming the kernel for a libc problem

Symptom: "Linux binary compatibility is a mess", a binary from one distro will not run on another, and the conclusion is that the kernel ABI is unstable.

What happens: Backwards. The kernel's userspace ABI is one of the most aggressively stable interfaces in computing, the documented guarantee is at least two years for stable interfaces, and in practice syscalls are effectively never removed. Every one of these failures is glibc symbol versioning, an NSS plugin, or a missing, all strictly userspace.

Fix: Fix it where it lives. Pin the build glibc, statically link with musl, or ship the deps. Do not go hunting for a kernel version to blame; check and ldd first.

Coming from Windows.

The biggest inversion is where the stability promise lives. On Windows, ntdll.dll is the syscall wrapper and Microsoft treats it as private implementation detail, NT syscall numbers genuinely shuffle between Windows builds, which is why the documented boundary is Win32, a userspace DLL. Your Windows binary depends on kernel32.dll existing, and Microsoft guarantees kernel32.dll.

Linux inverts this completely. The syscall numbers are the contract, Linus enforces "we do not break userspace" on that contract with legendary aggression, and glibc is explicitly not part of the promise. This is why Go can skip libc on Linux and simply cannot on Windows, there is no stable Windows syscall boundary to target, so Go on Windows links kernel32.dll like everyone else. And it is why "Linux breaks binary compatibility" is really "userspace libraries break compatibility while the kernel does not."

Handles vs file descriptors is a smaller difference than it looks, but the small part bites. Both are opaque per process tokens for kernel objects. But an fd is a small integer index, and it is the lowest available one. That is not an implementation detail you can ignore, it is load bearing. The reason works, the reason works, is that the shell can and then and know it lands on 0. There is no Win32 equivalent because handles are opaque values you cannot predict. Fd numbering is a deliberate, exploited property.

No fork is the one that reshapes your mental model. CreateProcess builds a new process from scratch. fork duplicates the caller, same memory (copy on write), same fds, same everything, and returns 0 in the child, the child's pid in the parent. The child then usually calls exec to replace its image. The gap between them looks wasteful and is actually the design: it is where you close fds, redirect stdio, drop privileges, and set the process group, all with ordinary code, using the parent's own already set up state, before the new program exists. Every Unix shell feature you take for granted lives in that gap. Windows crams the equivalent into STARTUPINFO structs and a wall of flags.

DLL hell has a real analogue, and it is meaner. files carry a soname (libfoo.so.1) that encodes the ABI generation; incompatible versions coexist because they have different sonames. That much is cleaner than DLL hell. But glibc layers symbol versioning on top, one libc.so.6 exporting alongside. The good news: glibc essentially never breaks old binaries. The bad news: you cannot go the other way, and the error arrives at load time in prod with no stack trace and none of your logging.

One thing that will feel familiar: WSL2 runs a real Linux kernel in a VM, so everything in this lesson is directly observable from your Windows box, strace included. Everything you learn here applies unchanged to your Docker deploys, because the container is using the host's kernel through this exact boundary. See (././docker/ index.md).

Terms used.

System call (syscall)
The mechanism by which userspace requests a service from the kernel. On x86 64 Linux it is literally the syscall instruction, with the call number in rax and up to six arguments in rdi, rsi, rdx, r10, r8, r9.

User mode / kernel mode (ring 3 / ring 0)
The CPU privilege levels Linux uses. Ring 3 cannot execute privileged instructions or access kernel memory; the hardware enforces this. Ring 0 can do anything. Only a syscall, an interrupt, or a fault moves you between them.

File descriptor (fd)
A small non negative integer indexing a per process table of open kernel objects. The lowest free number is always assigned, a property shells depend on for redirection. The uniform handle that makes "everything is a file" work in practice.

errno
A thread local userspace variable set by libc wrappers when a syscall fails. The kernel does not have one; it returns a small negative value ( to ) that libc negates into errno before returning. Only valid immediately after a failed call.

libc
The C standard library, an ordinary userspace library that wraps syscalls in C callable functions. glibc, musl, and bionic are different implementations. Not part of the kernel and not covered by the kernel's stability promise.

glibc
The GNU C Library. The default on Debian, Ubuntu, RHEL, and most distros. Feature rich, backward compatible via symbol versioning, and never forward compatible.

musl
A small, MIT licensed libc used by Alpine Linux. Correct and standards compliant, but differs from glibc in defaults that matter in production: 128 KB thread stacks, parallel DNS, no op dlclose, no NSS. Statically links cleanly, which glibc does not.

Symbol versioning
An ELF mechanism letting one shared library export multiple versions of a symbol name. Binaries record the highest version they linked against, producing the failure when run against an older glibc.

soname
The ABI generation name embedded in a shared library (libfoo.so.1). Programs link against the soname, not the filename, so incompatible major versions can be installed simultaneously.

vDSO (virtual dynamic shared object)
A small shared library the kernel maps into every process's address space, exporting vdso clock gettime, vdso gettimeofday, vdso time, and vdso getcpu on x86 64. These read a kernel maintained page directly, so they cost no ring transition and are invisible to strace.

strace
A tool using to intercept and print every syscall a process makes, with decoded arguments and return values. The direct way to observe the kernel boundary. Slows the traced process substantially, a diagnostic tool, not a profiler.

ioctl
The escape hatch. is a catch all syscall for device specific operations that do not fit read/write, terminal size, network interface flags, and thousands of driver specific commands. Its existence is the honest admission that the file abstraction does not actually cover everything.

/proc and /sys
Virtual filesystems exposing kernel state as readable and writable text. covers process and system info; exposes the device model and tunables. They are the file abstraction applied to things that are not files at all, and how tools like top and ps actually work.

RID (Runtime Identifier).NET's platform target string. means glibc; means Alpine. Since.NET 8 the SDK uses a portable RID graph and no longer resolves distro specific RIDs, which is why a glibc only native asset can restore cleanly and fail at runtime.

Kernel ABI stability
Linux's guarantee that a working userspace program keeps working across kernel upgrades, "we do not break userspace." Documented as at least two years for stable interfaces; in practice syscalls are never removed. Notably does not extend to glibc.

Going deeper.

Immediately relevant.
Run on something you actually ship. The flag gives a syscall histogram, count, time, errors. The top row is usually the surprise.
Run on every native your project ships and record the maximum GLIBC version. Put that check in CI. It is three lines and it prevents pitfall number 1 permanently.
and find the and regions, the fast path, mapped into your own address space, visible as text. Then check the clocksource on your prod hosts; if it is not tsc, your timestamp calls are real syscalls.
and ldd your.NET host on both a Debian and an Alpine image side by side. The diff is the lesson.

Variations worth building.
Port the artifact's raw syscall path to arm64, number in x8, args in x0, x5. Watching the number for write change from 1 to 64 makes "syscall numbers are per arch" permanent knowledge.
Write the same program with no libc at all, provide your own start, exit via raw SYS exit group. It will be a few hundred bytes and it will run. That is the kernel ABI standing alone.
Build one small service two ways, glibc/Debian and musl/Alpine, and benchmark DNS heavy and thread heavy workloads. Measure the differences this lesson describes rather than trusting the prose.
Deliberately reproduce: build on, run on, then fix it by matching the bases. Ten minutes, and you will recognize the error instantly forever. Follow it with on a container with a Kubernetes DNS problem, reading the sendto/recvfrom pattern against, the highest value strace habit for cluster work.

Further reading., man7.org, the authoritative per architecture calling convention table. Bookmark this; it is the page you will actually re open, and it covers arm64/riscv as well as x86 64., man7.org, exactly which symbols the vDSO exports on each architecture, and why. Settles "is this a syscall or not" arguments definitively.
Anatomy of a System Call, Part 1, LWN, traces read from the syscall instruction through entry SYSCALL 64 into sys call table and the actual kernel function. The best available walkthrough of the other side of the door.
Functional differences from glibc, musl wiki, musl's own honest list. Thread stacks, DNS, dlclose, stdio, locales. Read this before your next Alpine migration, not after the incident.NET RID catalog, Microsoft Learn, documents / and, importantly, the.NET 8+ portable RID graph change that makes glibc only native assets fail at runtime rather than at build.
Linux kernel stable ABI documentation, the actual guarantee in the kernel's own words ("backward compatibility. guaranteed for at least 2 years"), rather than the folklore version of it.
glibc vs. musl, Chainguard Academy, a container vendor's practical framing of the same tradeoff, focused on what breaks in images specifically.

Bridge to L02.

You now know there is exactly one door and how to watch it. L02 walks through the door you will use most: process lifecycle. fork and the copy on write trick that makes duplicating an address space cheap; exec replacing your image in place while keeping your pid and your fds; why the gap between them is the whole design rather than an accident. Then the reaping contract, wait, exit codes, and why a child that exits stays in the process table as a zombie until someone collects its status. That leads directly to the pid 1 problem that bites everyone who runs an app as the container entrypoint without an init: nobody reaps orphans, and SIGTERM from does not do what you assume, because pid 1 has no default signal handlers. Every one of those is a syscall, and after this lesson you can watch all of them go through the window.


Part 5. Processes Fork Exec And Signals.

Processes, fork/exec, and Signals.
A process is a bundle, not a program: on Unix, running a program is two separate acts, duplicate the bundle, then throw the program into it, and almost every production surprise in this lesson follows from that split.

Tier: Beginner Lesson handle: Diagnose why a container ignores and takes 10 seconds to die, identify PID 1, prove the signal is being dropped, and fix it with exec form CMD, an explicit SIGTERM handler, or.

Intuition.

Think of a process as a shipping container on a dock, not as "your code running". The container has three things bolted to it: a space full of goods (the address space, code, heap, stack), a numbered rack of clipboards by the door (the file descriptor table, fd 0, 1, 2, and everything you opened after), and a shipping manifest stapled to the outside (credentials, uid, gid, and the process's identity to the kernel). Your program is just what happens to be inside. It is the least permanent part.

Windows gives you one operation: build a new container and load it with goods, in a single act. CreateProcess takes the program name and everything about the environment at once, and hands you back a running thing. It is one atomic step, and if you want the child to have some unusual setup, a specific stdin, a dropped privilege, a particular working directory, you have to describe that setup in advance, through a struct, and hope the API exposes a field for what you want.

Unix splits it in half, and the split is the whole trick. fork duplicates the container, same goods, same clipboards, same manifest, new number on the side. For a moment there are two identical containers, and the only way each one knows which it is, is that fork hands the original the child's number and hands the copy a zero. Then execve throws out all the goods and loads a completely different program in, while the clipboards on the rack stay exactly where they were, and the manifest stays stapled on.

That gap between the two calls is where all the power lives. You are inside a copy of yourself, you can run ordinary code, and any change you make is inherited by the program you are about to become. Want the child's stdout to go to a file? Open the file and dup it onto fd 1, in the gap. Want the child to run as nobody? Call setuid, in the gap. Want it in a different directory, a different process group, a different namespace? All of it, in the gap, with plain function calls instead of struct fields. Shell redirection, pipes, containers, and privilege dropping are all the same one weird trick applied in that window.

The cost of this elegance is that a Unix process is never quite finished when it stops running. When it exits, the kernel throws out the goods immediately, the address space, the clipboards, all released. But it keeps the manifest: a tiny card with a number and an exit status on it, because someone might come asking how the job went. That card is a zombie. It is not a leak of memory; the memory is already gone. It is a leak of numbers, of PIDs, and the process table has a hard limit on those.

The card only gets shredded when the parent asks for it. If the parent never asks, the card sits there forever. If the parent dies first, the card gets handed up to whoever is standing in as init. In a container, that stand in is whatever you put at PID 1, which, if you wrote in your Dockerfile, is a that is not paying attention to anything at all.

What's actually happening.

The three things a process actually is.

Strip away the abstraction and a Linux process is a kernel task struct pointing at:
An address space (mm struct), the mapped regions: text, data, heap, stacks, mmap'd files, shared libraries. Inspect it live.
A file descriptor table, an array indexed by small integers, each slot pointing at an open file description. Inspect it. This is L03's subject, but note now that it is a separate thing from the address space, because that separation is exactly what survives exec.
Credentials, real/effective/saved uid and gid, supplementary groups, and on modern kernels a capability set. See.

Plus identity and structure: pid, ppid, process group, session, controlling terminal, signal dispositions, resource limits, cwd, umask, namespaces.

The reason to hold this list in your head: fork copies all of it, and exec replaces exactly one item, the address space. Everything else persists. That single sentence predicts the behavior of redirection, of privilege dropping, of, and of half the pitfalls below.

fork, and what copy on write actually copies.

One call, two returns, in two different processes. The child gets a copy of the parent's memory, but "copy" is a lie the kernel maintains lazily. Both processes' page tables are pointed at the same physical pages, all marked read only. The first write to any page traps into the kernel, which allocates a fresh page, copies the contents, and marks it writable in that process only. This is copy on write (COW): forking a 4 GB process does not copy 4 GB, it copies page tables.

What does not get inherited across fork: pending signals are cleared in the child, timers are reset, file locks are not inherited, and (relevant later) the PR SET CHILD SUBREAPER attribute is not inherited.

What is worth knowing but easy to miss: fork in a multithreaded process only duplicates the calling thread. The other threads simply do not exist in the child, but any mutex they held is still locked, in the child, forever, with no thread to unlock it. This is why the only thing you may safely do between fork and exec in a threaded program is call async signal safe functions. malloc is not one of them. This is the classic "child deadlocks in printf after fork" bug.

Why fork then exec instead of CreateProcess.

That is the entire argument. Windows must expose every possible child setup knob as a field on STARTUPINFO/PROC THREAD ATTRIBUTE LIST, and if the knob you want is not there, you are stuck. Unix exposes zero knobs and instead lets you run arbitrary code as the child before it becomes the child's program. The API surface is smaller and strictly more powerful.

Note the fall through: execvp only returns if it failed. There is no success path, on success there is no code left to return to. Convention is to there, which is why 127 means "command not found".

posix spawn and vfork, when fork is too expensive.

fork has real costs: page table duplication for huge processes, and the multithreaded hazards above. Two alternatives:
vfork, the child borrows the parent's address space and the parent is suspended until the child execs or exits. No page tables copied at all. It is also a loaded gun: the child shares the parent's memory, so touching almost anything is undefined behavior. Do not reach for it directly.
posix spawn, the sane version. A library call that takes the program, argv, and a file actions object plus attributes describing the setup you want. Since glibc 2.24 it is implemented with, vfork's speed, without you handling the gun. (Older glibc used fork or vfork depending on the flags, so the performance characteristics are version dependent.) This is what most language runtimes use under the hood. Node's child process and.NET's Process.Start both end up in spawn family paths rather than raw fork for exactly this reason.

posix spawn is, ironically, close to CreateProcess in shape, a declarative struct describing the child. The difference is that on Unix it is a convenience layer over a more general primitive, not the only door.

The process tree, orphans, and zombies.

Every process has a parent (ppid). Look at the tree:

Two things happen when a parent exits before its child:
The child is orphaned and gets reparented. Classically to PID 1. Since Linux 3.4 it is reparented to the nearest still living ancestor that set, and only falls through to PID 1 if there is no such ancestor. On a modern desktop, sets itself as a subreaper, so an orphan's ppid is frequently not 1. Do not assert in a test.
The reparenting matters because the new parent is the one that will receive SIGCHLD and be able to wait for it, i.e. the one responsible for shredding the card.

Process states over a lifetime, D state blocks even SIGKILL; only a parent's wait clears a zombie.

A zombie (state Z, shown by ps as ) is a process that has exited whose exit status has not been collected. Its memory, fds, and locks are all released already. What remains is a process table slot and a PID. This is why the framing "zombies leak memory" is wrong and the framing "zombies leak PIDs" is right, and PIDs are a finite, and in a container namespace a small, resource. Check the ceiling:

You cannot kill a zombie. It is already dead; there is nothing to signal. You either get its parent to wait, or you kill the parent so the zombie is reparented to something that will.

Here is the shape of the thing, inside a container with a shell form CMD:

Two independent failures in one picture: SIGTERM goes nowhere, and nothing reaps. Both have the same root cause, is standing in for init and is not qualified for the job.

wait, waitpid, and SIGCHLD.

The parent collects the status:

status is not an exit code, it is a packed word. Always go through the macros; the raw integer is a different number than you expect ( typically yields ).

The event driven version: the kernel sends SIGCHLD when a child changes state. Handle it and reap in a loop:

The while loop is mandatory and is the single most common bug in this code. Standard signals are not queued, if three children exit while you are already inside the handler, you get one more SIGCHLD, not three. If you reap one child per handler invocation, you permanently leak the rest as zombies. Reap until waitpid returns 0 or 1.

Setting SIGCHLD's disposition to SIG IGN explicitly (not merely leaving it at its default, which is also "ignore") tells Linux to reap children automatically and never make zombies. The catch: you then cannot retrieve any exit status. Fine for fire and forget; useless for a supervisor.

Process groups, sessions, and why SIGHUP kills your job.

Three nested identities beyond the PID:
Process group, a set of processes that can be signaled as a unit. signals all of them. The shell puts each pipeline in its own process group; that is what makes Ctrl+C kill and not just c.
Session, a collection of process groups, with a session leader and at most one controlling terminal. Within a session, exactly one process group is the foreground group; it is the one that receives terminal generated signals.
Controlling terminal, the tty. It generates SIGINT on Ctrl+C, SIGQUIT on Ctrl+, SIGTSTP on Ctrl+Z, all delivered to the foreground process group. Background processes that try to read from it get SIGTTIN; writing (if tostop is set) gets SIGTTOU.

Now the actual mechanic: when the terminal goes away, you close the window, the SSH connection drops, the kernel sends SIGHUP to the session leader, and the leader's death typically cascades to the rest. SIGHUP's default action is terminate. Your was in that session, so it dies. This is not the shell being unhelpful; it is a 1970s hardware modem hangup semantic that never left.

What each workaround actually does, they are not interchangeable:

nohup and disown block the messenger. setsid and tmux leave the building. That is why disown sometimes appears to fail, a SIGHUP from a source other than your shell still lands.

Signals: the actual model.

A signal is a one bit interrupt with a number. lists them. The ones that matter:

Numbers vary by architecture. SIGCHLD is 17 on x86 64 Linux, 20 on some others. Never hardcode signal numbers; use the names. (SIGKILL=9 and SIGTERM=15 happen to be stable in practice, which is why arithmetic below is legible.)

SIGKILL and SIGSTOP are uncatchable by design, they are the kernel's guarantee that a process can always be stopped regardless of what its author wanted. Everything else is negotiable.

Async signal safety. A handler runs by hijacking a thread mid instruction. If that thread was inside malloc, holding malloc's lock, and your handler calls printf (which calls malloc), deadlock. The set of functions safe to call from a handler is fixed and short: see. write is on it. printf, malloc, and most of libc are not. The disciplined pattern is: handler sets a flag (or writes one byte to a self pipe / eventfd), and the main loop does the real work. Also: save and restore errno in the handler, or you will corrupt the errno of whatever you interrupted.

EINTR and SA RESTART. A signal arriving while you are blocked in a slow syscall (read on a socket, wait, accept) can cut it short: the call returns 1 with. If you did not handle that, you have a bug that only fires under load, only when a child happens to exit at the wrong microsecond. Two answers: set SA RESTART in sigaction so the kernel transparently restarts the call, or wrap every blocking call in a retry loop. SA RESTART is not total, pause, select, and poll are never restarted, and neither is anything with a timeout. Note that signal has historically differed across systems on whether it implies SA RESTART; this is precisely why sigaction exists and why you should use it instead.

Exit codes.

takes an int, but only the low 8 bits survive wait. is observed by the parent as 0. The usable range is 0, 255.

The conventions layered on top are shell conventions, not kernel rules, the kernel has no notion of "128+N". Bash synthesizes it:

showing means SIGKILL, which in turn usually means either the OOM killer, or timed out and escalated. means the process actually handled SIGTERM and exited. Those two numbers are the fastest read on whether shutdown worked.

PID 1 and the container angle.

This is the part that will actually cost you money, so read it slowly.

The kernel treats PID 1 differently. From: the init process is specially protected, the kernel does not deliver a signal to PID 1 unless PID 1 has explicitly installed a handler for it. The default action is not applied. This exists so a stray kill cannot take down init and panic the box.

That rule is namespace local. It applies to the PID 1 of every PID namespace, including your container's. So:

Docker expands this to. Now:
PID 1 is. Your app is PID 7.
sends SIGTERM to PID 1, i.e. to sh.
sh installed no SIGTERM handler. It is PID 1. The kernel drops the signal.
sh does not forward signals to children even when it does get them. Node never hears about it.
Docker waits out the grace period, 10 seconds by default.
Docker sends SIGKILL. Uncatchable. sh dies, the namespace is torn down, Node dies mid write.
Every in flight request resets. Every buffered write is lost. Exit code 137.

And this failure is silent and slow, which is the worst combination: it looks like "deploys are a bit sluggish" for months before someone connects it to the corrupted rows.

No shell. Docker execves the array directly. Node is PID 1. SIGTERM is delivered, if and only if Node has a handler, because the PID 1 rule still applies.

How the runtimes behave, as of 2026:
Node.js, has no default SIGTERM handler that exits. Normally you never notice, because when Node has no listener the kernel's default action (terminate) applies. But at PID 1 there is no default action to apply, so an unhandled SIGTERM at PID 1 is simply ignored and the process hangs until SIGKILL. You must call. Registering the listener is what makes the signal deliverable at all.NET, this changed recently and the old advice is now wrong. Through.NET 9, the runtime installed its own SIGTERM handler by default, which raised AppDomain.ProcessExit and exited gracefully. Starting in.NET 10, the runtime no longer overrides the OS's termination signal handling; ProcessExit and AssemblyLoadContext.Unloading are not raised. ASP.NET Core and anything using the Generic Host / UseConsoleLifetime are unaffected, those register their own handlers and still drain correctly. A bare console app that relied on ProcessExit firing on SIGTERM will silently stop draining on.NET 10. Fix with. Microsoft made the same change on Windows for CTRL SHUTDOWN EVENT/CTRL CLOSE EVENT.

And the reaping half. If your app is PID 1 and it shells out (child process.exec, Process.Start), it inherits init's duty to reap orphans, and it almost certainly does not do it. Zombies pile up against the namespace's PID ceiling. Eventually fork returns EAGAIN and everything breaks in a way that looks nothing like its cause.

The fix, in order of preference:
Exec form CMD/ENTRYPOINT + an explicit SIGTERM handler in your app. If your app shells out, also use (2).
(or in Compose). Docker injects tini as PID 1; tini forwards signals to your app and reaps zombies. Bundled with Docker since 1.13; no install needed.
If you need a wrapper script, end it with exec:

Without exec, the shell stays PID 1 and you are back to case one.

For image authoring detail, tini installation, STOPSIGNAL, stop grace period, healthchecks, restart policies, and the full graceful drain treatment, see the Docker guide, particularly its lifecycle/PID 1 lesson. This lesson's job is the kernel mechanic underneath; that one's job is the Dockerfile.

The workflow (copy this).

When a process will not die, is not dying cleanly, or is multiplying, run this in order.
Find PID 1 and the tree. In a container. If PID 1 is sh, bash, or dash, stop, you have a shell form CMD and everything below is downstream of that.
Read the exit code. or. 143 = handled SIGTERM (good). 137 = SIGKILL (either OOM or a stop timeout). 127/126 = your entrypoint was never found or never executable.
Time the death. Instant means the handler ran. A hair over 10 seconds means the signal went nowhere and the grace period expired, that number is a fingerprint.
Prove delivery. Bypass Docker and hit the process directly. If nothing happens, PID 1 has no handler. Confirm from the kernel, those are hex bitmasks of caught/ignored/blocked signals. Bit 15 (SIGTERM) set in SigCgt means a handler exists.
Count zombies. Any steady state zombie means somebody's parent is not reaping. Identify the parent by ppid, that is the process to fix, not the zombie.
Apply the fix. Exec form CMD + a SIGTERM handler; add / if the app spawns children; exec at the end of any wrapper script.
Verify with a real in flight request. Start a request that takes seconds, mid flight, and confirm the request completes and the logs show your drain path. Exit code should now be 0 (you exited cleanly) or 143.
Set the grace period to reality. Default 10s is shorter than most real drains. Set stop grace period above your worst case unit of work, and give your handler its own safety net timeout that fires just under it.

Produce the artifact.

A single C program that forks, execs, installs a SIGCHLD handler, reaps, deliberately manufactures a zombie so you can see state Z, and then orphans a child so you can watch reparenting. Build and run it on any Linux box (or ).

procdemo.c:

Observe it:

Step by step trace.
fork in phase 1 returns twice. The child takes the branch and s. The kernel immediately releases its address space, fds, and locks, but keeps a task slot holding, because the parent might ask. The parent takes the branch and blocks on getchar.
ps shows Z. The child is a zombie. is empty, this is the concrete proof that a zombie is not a memory leak. The PID and the task slot are the only things held.
on it does nothing. There is no execution context to signal. The only exit from state Z is the parent calling wait.
collects it. The kernel copies the packed status word out and frees the slot. unpacks 42. The PID is now reusable. Zombie gone.
sigaction installs the handler. SA RESTART means blocking syscalls interrupted by SIGCHLD get transparently restarted instead of failing with EINTR. SA NOCLDSTOP means we are not woken for children that merely stopped, only ones that terminated.
Phase 2's fork + execvp. In the gap, the child is a COW duplicate of the parent, same fds (which is why its echo reaches your terminal), same credentials. execvp then replaces the address space wholesale with. The fd table is untouched. The line is dead code unless exec fails.
The child exits; the kernel raises SIGCHLD. The parent, asleep in pause, is interrupted. The handler's loop reaps it and writes (safely, unlike printf) to fd 1. The loop then returns 0 and exits. reaped becomes 1; the main loop's condition fails and it proceeds.
Phase 3's child is orphaned. The parent returns from main while the child sleeps. On the child's next getppid, the parent is gone. The kernel has already reparented it, to the nearest ancestor with PR SET CHILD SUBREAPER set, or PID 1 if none. On a bare container this prints. Under a desktop session it usually prints systemd's PID instead, which is why you must not assert.

Pitfalls.

1. Shell form CMD, PID 1 is a shell that ignores SIGTERM.

Symptom: always takes almost exactly 10 seconds. Exit code 137. Occasional corrupt rows or truncated uploads after deploys. Nothing in the logs.

What happens: becomes. sh is PID 1, so the kernel does not apply SIGTERM's default action (no handler installed), and sh does not forward signals to children anyway. Your app never learns it should stop. Grace period expires; SIGKILL tears down the namespace mid write.

Fix: Use exec form. Add a real SIGTERM handler. If you need a wrapper script, end it with, exec replaces the shell process so your app inherits PID 1. Verify with, PID 1 must not be a shell.

2. Exec form, but still no handler, same 10 seconds.

Symptom: You fixed the Dockerfile, PID 1 is now node/dotnet, and still takes 10 seconds.

What happens: The PID 1 rule is about handlers, not about shells. The kernel refuses to apply a default action to PID 1 for any signal it has not explicitly caught. A Node process with no is exactly as deaf at PID 1 as was. It only looked like Node handled SIGTERM in dev because at PID 4712 the kernel's default action terminated it for you.

Fix: Register the handler explicitly. Node.NET: use the Generic Host / UseConsoleLifetime, or. Confirm the handler is installed from the kernel's own bookkeeping: and check that bit 15 is set.

3.NET 10 silently removed the default SIGTERM handler.

Symptom: A console worker or background service that drained cleanly on.NET 8/9 stops draining after upgrading to.NET 10. AppDomain.ProcessExit no longer fires. Nothing else changed.

What happens: Through.NET 9 the runtime installed its own termination handler that raised ProcessExit/AssemblyLoadContext.Unloading. As of.NET 10 the runtime deliberately no longer overrides the OS's signal handling, reverting to.NET Framework behavior, so those events are not raised at all. ASP.NET Core and Generic Host apps are unaffected (they register their own). Bare console apps relying on ProcessExit are.

Fix: Move to IHostApplicationLifetime / UseConsoleLifetime if you can, or register directly. Note this also removed the Windows CTRL SHUTDOWN EVENT/CTRL CLOSE EVENT defaults, so it is not a Linux only regression.

4. Reaping one child per SIGCHLD, zombies to PID exhaustion.

Symptom: A long lived supervisor accumulates entries over days. Eventually fork fails with EAGAIN, or "Resource temporarily unavailable", and the process cannot start any subprocess. Restarting fixes it for a week.

What happens: Standard signals are not queued. Your handler calls waitpid once; meanwhile four more children exit; you get one SIGCHLD for all of them and reap exactly one. The rest are permanent zombies. Memory looks fine, because zombies do not hold memory, so every memory shaped investigation comes up empty while the PID table fills.

Fix: Always in the handler. In containers, add / so tini reaps orphans regardless of your app's diligence. Monitor, steady state should be 0. If you never need exit statuses, makes the kernel auto reap.

5. EINTR, the bug that only fires under load.

Symptom: A read, accept, or sleep intermittently returns 1 with, or a library throws InterruptedException style errors, but only in production and only when subprocess churn is high.

What happens: A signal delivered while you are blocked in a slow syscall aborts the call. If you installed a SIGCHLD handler without SA RESTART, every child exit becomes a coin flip that some unrelated blocking call fails. The failure rate scales with child spawn rate, which is why it never reproduces locally.

Fix: Use sigaction with SA RESTART (never bare signal, whose restart semantics vary by platform, that inconsistency is the reason sigaction exists). Understand the limits: pause, select, poll, and anything with a timeout are never restarted, so also wrap those in explicit retry loops.

6. SIGPIPE kills your pipeline stage.

Symptom: makes producer die with exit code 141. Or a Go/C service writing to a closed socket vanishes with no log line, no stack trace, nothing.

What happens: Writing to a pipe or socket whose reader has closed raises SIGPIPE, and SIGPIPE's default action is terminate. 141 = 128+13. In a shell pipeline this is a feature, it is how head tells yes to stop. In a network server it is a silent, log free crash. Runtimes differ: Node, Python, Go, and the JVM all ignore or divert SIGPIPE for you (Go turns it into an EPIPE error on non stdout/stderr fds). Hand written C, and some C extensions, do not.

Fix: In servers, at startup and handle EPIPE from write as an ordinary error. Or pass MSG NOSIGNAL to send. Do not "fix" it in shell pipelines, that death is correct behavior.

7. as a reflex.

Symptom: "It didn't stop, so I 'd it." Then: a corrupted SQLite/LMDB file, a stale or lock file that blocks the next start, an unflushed write ahead log, temp files that never get cleaned up, or child processes left orphaned and running.

What happens: SIGKILL cannot be caught, which means by construction no cleanup code runs. Your atexit handlers, your flush, your lock release, your child teardown, none of it. And SIGKILL is delivered to the one process you named, not its children, so its subprocesses are orphaned and keep running (and keep holding the port you were trying to free).

Fix: first, wait, and escalate to only if it genuinely hangs. If reliably does nothing, that is a bug to fix, not a step to skip, the fix is pitfall 1 or 2. To take down a whole tree, signal the process group: (note the negative PID). If is your habit, the corruption is not bad luck, it is scheduled.

8. Assuming an orphan's ppid is 1.

Symptom: A test that asserts a daemonized process reparented to init passes in CI (in a container) and fails on a developer laptop. Or a supervisor's "am I the top?" logic misbehaves under systemd.

What happens: Since Linux 3.4, an orphan reparents to the nearest living ancestor marked with, and only reaches PID 1 if no ancestor claimed the role., tmux servers, some CI runners, and container init shims all set it. So ppid after orphaning is environment dependent. Also note the attribute is not inherited across fork, but is preserved across execve.

Fix: Do not assert. Assert, which is what you actually mean. If you are writing a supervisor and want to guarantee you collect your descendants' statuses even after double forks, set PR SET CHILD SUBREAPER on yourself explicitly rather than hoping.

Coming from Windows.

There is no fork. Not "it's discouraged", the NT kernel technically supports it (the POSIX/SFU subsystems used it, and NtCreateProcess can do it), but Win32 does not expose it, and too much per process user mode state (loader locks, CSRSS registration, TLS callbacks) assumes it will never happen. Cygwin emulates it by creating a suspended process and manually copying memory across, which is why Cygwin fork is roughly two orders of magnitude slower than Linux's and why scripts crawl on Windows. WSL2 has a real fork because it is a real Linux kernel in a VM.

CreateProcess takes a command line, not an argv. This is a genuine and lasting difference. Unix execve takes, an actual array, delivered to the child intact, with no parsing step and therefore no quoting. Windows takes a single lpCommandLine string, and the child is responsible for splitting it, conventionally via CommandLineToArgvW. Anything not using that convention (cmd.exe most notoriously) splits differently. This is the root of Windows argument quoting hell, the escaping rules for backslashes before quotes are genuinely baroque, and it is why.NET added ProcessStartInfo.ArgumentList to build the string correctly for you. On Unix there is nothing to escape because there is no string.

Windows has no signals. The signal in the MSVC CRT is a stub: it supports a handful of C standard signals (SIGABRT, SIGFPE, SIGSEGV, SIGINT, SIGTERM), most only via an explicit raise from your own process. You cannot another process on Windows. There is no equivalent. The near analogs are:
Console control events, CTRL C EVENT, CTRL BREAK EVENT, CTRL CLOSE EVENT, CTRL LOGOFF EVENT, CTRL SHUTDOWN EVENT, delivered via SetConsoleCtrlHandler. Two things differ sharply from signals: the handler runs on a brand new thread the OS injects (not a hijacked existing one, so the async signal safety rules do not apply the same way, but you now have real concurrency against your own state), and they only reach processes attached to a console. A Windows service or GUI app never gets them; services receive SERVICE CONTROL STOP through their own dispatcher instead. There is also a hard timeout: return from CTRL CLOSE EVENT too slowly and Windows kills you anyway.
TerminateProcess, the SIGKILL analog. Uncatchable, no cleanup. But note it is only a SIGKILL analog; there is no built in SIGTERM analog for a non console process, which is why "graceful shutdown" on Windows is usually a bespoke named pipe or event object protocol rather than a signal.

No zombies, because the exit code is stored somewhere explicit. This is a real design difference, not just terminology. On Windows, CreateProcess gives you a HANDLE to the process object, and the kernel object stays alive as long as any handle to it is open. The exit code lives in that object; you retrieve it with GetExitCodeProcess. When you CloseHandle, the object is freed. So the parent child relationship carries no cleanup obligation at all, Windows does not even reliably track a parent pointer for lifetime purposes, and a child whose parent dies is not "reparented" because there was nothing to reparent to.

The trade is that the zombie problem becomes a handle leak problem: hold a HANDLE to a long dead process and you pin a kernel object forever. Same failure, different accounting, and arguably worse, because a zombie is visible in ps while a leaked handle needs handle.exe or a WinDbg to find. Windows also recycles PIDs aggressively, which is precisely why handles exist: the handle is a stable reference and the PID is not. On Unix the zombie is the mechanism that makes a PID a stable reference until you release it. Two solutions to the same problem, from opposite directions.

Ctrl+C. On Unix the terminal driver generates SIGINT and sends it to the foreground process group, the kernel does the fan out, and every process in the pipeline gets it. On Windows, Ctrl+C sends CTRL C EVENT to every process attached to that console, and any of them may handle it independently. Similar effect, entirely different plumbing: a Unix process group is a kernel level signal delivery target that exists whether or not a terminal is involved; a Windows console attachment is a property of the console subsystem.

Job objects vs process groups. These get conflated and should not be. A Unix process group is a signal routing label, its purpose is and terminal foreground/background arbitration. It controls nothing else: no resource limits, no lifetime coupling. A Windows job object is a resource and lifetime container much closer to a Linux cgroup: memory caps, CPU rate limits, active process count, and JOB OBJECT LIMIT KILL ON JOB CLOSE, which terminates every process in the job when the last handle closes. There is no Unix "kill this tree when I die" primitive that clean, the closest is PR SET PDEATHSIG (per child, and it fires on thread exit, which is a known sharp edge) or a cgroup + cgroup.kill. So: process group ≈ signal target; job object ≈ cgroup. Do not map them onto each other.

The practical upshot for you: your Docker containers run the Unix model, not the Windows one, regardless of what your dev box does. Docker Desktop on Windows runs a Linux VM. Everything about PID 1, SIGTERM, and zombies applies in full to code you develop on Windows and ship to ECS or AKS, and none of it is exercised by or on your laptop, where your app is a normal mid table PID with default dispositions intact. That gap is the trap: the PID 1 rule only manifests in the environment you do not develop in.

Terms used.

Process, A kernel managed execution context: an address space, a file descriptor table, credentials, and identity (pid/ppid/pgid/sid). The program it runs is replaceable; everything else is what the process is.

Address space, The mapped memory regions of a process (text, data, heap, stacks, shared libs). The one thing execve throws away and replaces. Visible at.

Copy on write (COW), The kernel's lazy duplication of memory at fork. Both processes share physical pages marked read only; the first write to a page triggers a fault that allocates a private copy. Makes fork cheap regardless of process size., Duplicates the calling process. Returns twice: 0 in the child, the child's PID in the parent, 1 on failure. In a multithreaded process, only the calling thread survives into the child., Replaces the current process's address space with a new program. Does not create a process. Returns only on failure. The PID, fds, and credentials all survive it., A library level fork+exec combined, taking file actions and attribute objects. Implemented on glibc via, giving vfork's speed without vfork's hazards. What most language runtimes actually call., Creates a child sharing the parent's address space with the parent suspended until exec or exit. Fast, and dangerous enough that you should reach for posix spawn instead.

Zombie (, state Z), A process that has terminated but whose exit status has not been collected by its parent. Holds a PID and a task slot; holds no memory, no fds, no locks. Unkillable, it is already dead.

Reaping, A parent calling wait/waitpid to collect a dead child's exit status, which frees the task slot and the PID.

Orphan / reparenting, A process whose parent exited. The kernel reassigns it to the nearest living ancestor marked as a child subreaper, or to PID 1 if there is none.

Child subreaper, A process that set (Linux 3.4+), volunteering to act as init for its descendants. Not inherited across fork; preserved across execve.

SIGCHLD, The signal delivered when a child changes state. Default disposition is ignore. Not queued, which is why handlers must reap in a loop.

Process group, A set of processes signalable as a unit via. The shell puts each pipeline in one. A signal routing label only, no resource semantics.

Session / controlling terminal, A session groups process groups under one leader and at most one terminal. The terminal generates SIGINT/SIGQUIT/SIGTSTP for the session's foreground process group, and SIGHUP for the leader on hangup.

Async signal safety, The property of being safe to call from a signal handler, which can interrupt any thread mid instruction. write is safe; printf and malloc are not. The full list is in.

EINTR / SA RESTART, A slow syscall interrupted by a signal fails with EINTR. SA RESTART (via sigaction) makes the kernel transparently restart it, except for pause, select, poll, and anything with a timeout.

Exit status, The packed word wait returns. Not an exit code: decode with WIFEXITED/WEXITSTATUS/WIFSIGNALED/WTERMSIG. Only the low 8 bits of survive.

PID 1, The init process of a PID namespace. The kernel does not apply default signal actions to it, unhandled signals are dropped rather than acting. It also inherits all orphans and must reap them.

tini, A minimal container init that forwards signals to its child and reaps zombies. Bundled with Docker; enabled with or Compose's.

Going deeper.

Immediately relevant., Linux manual page, The authoritative list of what is and is not inherited across a fork; the "not inherited" section is the one worth memorizing., Linux manual page, Confirms exactly what survives an exec (fds without FD CLOEXEC, credentials, pid) versus what is reset (handlers, but not ignored dispositions)., Linux manual page, The full signal table with default dispositions, and the paragraph specifying PID 1's special treatment that this whole lesson's container section rests on., Linux manual page, The definitive list of async signal safe functions. Check it before writing any handler., Linux manual page, The status macros and the exact semantics of SIGCHLD set to SIG IGN.
Breaking change.NET runtime no longer provides default termination signal handler, The.NET 10 change from pitfall 3, straight from Microsoft, with the PosixSignalRegistration replacement code.

Variations worth building.
(https://man7.org/linux/man pages/man2/PR SET CHILD SUBREAPER.2const.html), Extend procdemo.c: set the subreaper flag on the parent, double fork a grandchild, and watch the orphan land on you instead of PID 1. This is how tini, systemd, and every process supervisor stay in control of their tree.
tini, a tiny but valid init for containers, Under 300 lines of C. Read it end to end; it is a complete, production implementation of exactly the signal forwarding and reaping loop this lesson describes., Linux manual page, Real/effective/saved uid semantics. Add a setuid to the gap in procdemo.c and prove the exec'd program cannot climb back., Linux manual page, The classic double fork/setsid daemonization ritual, step by step, plus systemd's argument for why you should not do any of it anymore. Good for understanding why setsid and disown differ., Linux manual page, Rewrite phase 2 of procdemo.c with posix spawn and file actions; compare the ergonomics against the fork/exec gap.

Further reading.
(https://man7.org/linux/man pages/man7/credentials.7.html) and (https://man7.org/linux/man pages/man7/pid namespaces.7.html), The latter explains PID 1 semantics inside a namespace, including what happens to every other process when the namespace's PID 1 dies, and why containers behave the way they do.
(https://man7.org/linux/man pages/man2/sigaction.2.html), Every flag (SA RESTART, SA NOCLDSTOP, SA NOCLDWAIT, SA SIGINFO) and the explicit account of why signal is unportable.
Dealing with process termination in Linux, A careful practical walkthrough of PID 1, subreapers, and orphan handling with worked examples.
Docker guide, image authoring, lifecycle, and PID 1 in practice, The Dockerfile side companion: exec form, STOPSIGNAL, stop grace period, healthchecks, restart policies, and full graceful drain implementations in Node, Python, and Go.

Bridge to L03.

The lesson deliberately left one thread hanging. exec replaces the address space and leaves the file descriptor table untouched, and that gap between fork and exec, where the child can rearrange its own fds before becoming a different program, is not just an implementation detail. It is the entire mechanism behind, and.

L03, File descriptors, pipes, redirection, and stdio picks it up there: what an fd actually points at (and why the three layer fd becomes open file description becomes inode structure explains ordering, shared file offsets after fork, and O APPEND), how pipe + fork + dup2 + exec compose into a shell pipeline, what FD CLOEXEC is protecting you from, and why stdio's buffering silently switches from line buffered to fully buffered the moment your output stops being a terminal, the reason your container logs are empty until it crashes. It also closes the loop on SIGPIPE from pitfall 6, which only makes sense once you can see both ends of the pipe.


Part 6. File Descriptors Pipes And Redirection.

File Descriptors, Pipes, and Redirection.
A file descriptor is not a file: it is a small integer index into a per process array of pointers, and almost every confusing thing about Unix I/O follows from that one indirection.

Tier: Novice Lesson handle: Write a C program that builds by hand with pipe, fork, dup2, and execlp, and explain why every close in it is load bearing.

Intuition.

Think of a coat check. You hand over a coat and get a numbered tag. The tag is not the coat. The tag is small, cheap to copy, and meaningless outside that particular coat check counter, tag 3 at this restaurant has nothing to do with tag 3 across the street. A file descriptor is that tag: a small non negative integer, valid only inside your process, that indexes a row in a table the kernel keeps on your behalf.

Now notice that the coat check has two layers, not one. The tag points to a hook, and the hook holds the coat. Two tags can point at the same hook, that is what dup2 does. That is also what happens when you fork: the child gets a photocopy of your entire tag rack, and every copied tag points at the same hooks you were using. So when your child walks forward and moves a coat, you see it move too. This is why a forked child writing to an inherited fd advances your file offset. The offset does not live in your process. It lives on the hook.

And there is a third layer: the coat itself. Several hooks can hold the same coat, that is what two independent open calls on the same path give you. Two hooks, one coat, two separate positions. Write through one and the other's position does not move, which is exactly why two processes that each open the same logfile and each write will happily stomp on each other, while two processes sharing a single inherited fd will not.

That three layer picture, tag rack becomes hooks becomes coats, or in kernel terms fd table becomes open file description becomes inode, is the whole lesson. Everything else is a corollary. versus is a flag on the hook. is "make tag 2 point at whatever hook tag 1 currently points at", which is why the order you say it in changes the answer. A pipe is a coat with no filesystem name that evaporates the moment the last hook pointing at it is gone. An fd leak is a tag you forgot to hand back, and the coat stays hanging forever.

You already have the muscle for this from JavaScript. A Buffer handed to two closures is one buffer; two calls are two buffers. Same distinction, same bugs. The difference is that in Unix the sharing crosses process boundaries, survives exec, and is invisible in your source code, the aliasing was set up by whoever spawned you, before your main ran.

The reason this matters to you specifically: you develop on Windows and ship into containers, so you meet this model exactly when it breaks. Your logs vanish when you pipe to. Your Node server dies at 1024 connections with EMFILE. Your blocks forever because something upstream never closed a write end. Those are not three bugs. They are one model, met three times.

What's actually happening.

The three tables.

Read the three invariants straight off the diagram:
fork copies the fd table, not the descriptions. Parent fd 1 and child fd 1 point at the same ofd number 17. They share the offset. Child writes 100 bytes, parent's next write lands at 4196. No coordination, no surprise, one offset, two tags.
makes fd b point at fd a's ofd. Same sharing, within one process. This is why dup2 is the entire implementation of shell redirection.
Two independent opens on one path make two ofds sharing one inode. ofd number 17 and ofd number 23 have separate offsets. Same file, two positions. This is the sharp edge under concurrent log writers.

The status flags live on the ofd, not on the fd and not on the inode. O APPEND, O NONBLOCK, and O SYNC are ofd properties, changeable later with. The FD CLOEXEC flag is the exception: it lives on the fd table row, because it is a property of that one tag, not of the coat. That asymmetry is why you set O APPEND with F SETFL but FD CLOEXEC with F SETFD, two different fcntl commands, and mixing them up is a classic.

fd 0, 1, 2 are a convention, not a law.

Nothing in the kernel blesses 0/1/2. They are ordinary fds that your parent arranged before exec, and open is specified to return the lowest unused fd, which is what makes the classic trick work (and why it is fragile, use dup2, which is explicit and atomic).

If you exec a program with fd 1 closed, its first open returns 1, and every printf silently writes into that file. That is not a hypothetical; it is a real CVE class in setuid binaries.

Shell redirection is dup2 with sugar on top.

The shell parses redirections left to right, and each one is a dup2 executed in that order. Desugar it and the famous gotcha stops being a riddle:

does not mean "merge stderr into stdout forever." It means "copy the current value of the pointer in slot 1 into slot 2." It is a snapshot, not a subscription. (bash/zsh) is the unambiguous "both to f" form; is the portable one.

versus is the same table, one layer down: is, is. The O APPEND flag sits on the ofd and makes each write do "seek to current end, then write" atomically inside the kernel. That atomicity is the only reason multiple processes can append to one logfile without shredding it. Do the "same" thing by hand, and you have inserted a preemption point between the seek and the write. Under load you will get interleaved, overwritten records. (Caveat: O APPEND atomicity is a local filesystem guarantee. On NFS it is simulated client side and the man page explicitly warns it can corrupt files with concurrent appenders.)

Pipes: a kernel ring buffer with reference counted ends.

gives you (read end) and (write end) pointing at two ofds over one anonymous, nameless inode holding a ring buffer.
Capacity: 64 KiB (16 no 4 KiB pages) since Linux 2.6.11. Tunable per pipe via, capped for unprivileged users by (default 1 MiB). Since Linux 4.9 that ceiling also caps a new pipe's default capacity; since 4.5 the default can be reduced below 16 pages when (default 16384 pages) is exceeded. Version dependent, check your kernel, don't trust the number in a blog post.
EOF is reference counted. read returns 0 ("EOF") only when the write end's refcount hits zero. Not when a writer closes, when the last one does. Every process that inherited a copy of that write end is a writer. This is the single most common hang in hand built pipelines.
SIGPIPE/EPIPE is the mirror image. Write to a pipe with no readers left and the kernel raises SIGPIPE, whose default action is to kill you. Ignore or block it and write returns instead. This is by design: must not run find to completion. head exits, drops the read end, find's next write gets SIGPIPE, find dies. That is the feature, not a crash. It also means a long running daemon that ignores SIGPIPE must actually check write's return value, or it will spin forever writing into the void.
PIPE BUF = 4096 on Linux (POSIX floor: 512). Writes of bytes are atomic, they will not interleave with another writer's. Above that, no guarantee. This is why multiple processes can append short lines to one pipe and stay coherent, and why an 8 KiB log line from two writers comes out shredded.

Named pipes (FIFOs), are the same ring buffer with a filesystem name, so unrelated processes can meet. The gotcha: open on a FIFO blocks until the other end opens, unless you pass O NONBLOCK. That rendezvous semantic deadlocks CI scripts constantly.

stdio buffering: the reason your logs disappear.

This is the bug you will actually hit in Docker, so read it twice. The kernel does not buffer here, glibc does, in userspace, in. And it picks the mode by sniffing the fd at first use:

So: in a terminal logs perfectly. or your container and output arrives in 4 KiB gulps, or never, if the process is killed by SIGKILL/OOM/, because the buffered bytes were in userspace heap and died with the process. Your "missing logs right before the crash" were never written. They never left the process.

Fixes, in order of preference:

In C, do it yourself and stop guessing: early in main. In.NET, or. In containers, log to stderr (unbuffered) for anything you need to see when things die, this is not superstition, it is the table above.

CLOEXEC, fd leaks, and EMFILE.

fork copies the tag rack; exec by default keeps it. Every fd you had is still open in the program you just exec'd. That is a real bug with two faces:
Security: you hold or a DB socket or a TLS private key fd, and you spawn a user supplied hook script. It inherits the fd. It does not need permissions, the tag is already in its rack. It just reads fd 7.
Hangs: you spawn a child while holding a pipe write end you meant to keep to yourself. The child inherits it, never writes to it, never exits. The refcount never hits zero. Your reader blocks on read forever. You will blame the pipe. The pipe is fine.

The fix is O CLOEXEC at open time, on every syscall that has it. Do not open first and second in a threaded program, the man page is explicit that another thread can fork+exec in the gap and leak the fd. There is no lock you can take. Atomic at creation is the only correct answer. (Bare dup2 deliberately does not copy CLOEXEC, the new fd is always inheritable. That is usually what you want for stdio setup and a trap everywhere else.)

Since Linux 5.9, is the fast, correct "shut everything above stderr" before exec; CLOSE RANGE CLOEXEC (5.11+) marks instead of closes. It replaces the old loop.

EMFILE, "too many open files" is the fd table hitting RLIMIT NOFILE. Every socket, every file, every pipe end, every epoll fd, every inotify watch is a tag.

The Node version: a soft limit of 1024 (still common in minimal containers) caps you near 1024 concurrent connections, and the failure is not graceful, accept returns EMFILE, your accept loop may spin hot. Raise the limit and find the leak. In a container the limit comes from the runtime, not your host shell, or in a systemd unit. Note that systemd's modern default already grants a large hard limit; the soft limit is what bites.

"Everything is a file" taken to its conclusion.

Linux pushed the fd abstraction past files: epoll create1 gives you an fd that represents a readiness set; eventfd an fd that is a counter you can wake a poller with; timerfd create an fd that becomes readable when a timer fires; signalfd an fd that turns async signals into readable bytes; pidfd open an fd that refers to a process without PID reuse races. The payoff: one epoll wait loop can wait on sockets, timers, signals, and child exits uniformly, no SIGCHLD handler, no self pipe trick, no pselect mask juggling. This is the machinery under libuv, and therefore under your Node event loop. Detail on epoll semantics, level vs edge triggering, thundering herds, is L07.

Inherited listening sockets and SO REUSEADDR.

The listening socket is just an fd, so it can be inherited or passed. That is the entire basis of zero downtime restarts: systemd socket activation (sd listen fds hands you fd 3), or a supervisor that forks a new binary which inherits the listener and both drain in parallel.

Two flags get conflated constantly:
SO REUSEADDR on Linux mostly means "let me bind even though there are old connections in TIME WAIT on this port." It is what saves you from "Address already in use" for 60 seconds after a restart. It does not let two live sockets share a port.
SO REUSEPORT (Linux 3.9+) does: N processes each bind the same port and the kernel load balances incoming connections across them. That is a different tool with a different failure mode (in flight connections queued to a dying worker's accept queue get dropped), which is exactly why fd passing/socket activation is preferred when you need a truly clean handoff.

The workflow (copy this).
Draw the three tables before you debug. "Who else points at this ofd?" answers hangs. "Are these one ofd or two?" answers interleaved log corruption. Guessing answers nothing.
Look at the actual rack: shows every fd and its target as a symlink. names them. For a leak, sample twice a minute apart and diff, a leak is monotonic growth in one category.
Desugar every redirection into dup2 calls, left to right, before you argue about it. If you cannot say what fd 2 points at at that moment, you do not know what the command does.
Assume stdio is fully buffered until proven otherwise. Anything piped is buffered. If output is missing near a crash, that is your first hypothesis, not your last: re run with / / and see if it reappears.
In any pipe+fork code, close every end you do not use, in every process, immediately after the fork. Write the closes at the same time as the dup2. Do not defer them. The parent is the one you will forget.
Open with O CLOEXEC by default; opt into inheritance. The default is backwards. Fight it at every creation site: pipe2, accept4, socket, dup3, open.
Check, not, when diagnosing EMFILE. Your shell's limit is not the daemon's limit; the container runtime and systemd both override it.
Decide your SIGPIPE policy on purpose. A CLI filter should die on SIGPIPE (default) so works. A server must ignore it and check write's return, but then never assume write succeeded.

Produce the artifact., with no shell. Build it, run it, then read the trace.

Step by step trace.

1. Before pipe. Parent's rack: becomes the tty. Lowest free fd is 3.

2. After. Kernel allocates one anonymous pipe inode (64 KiB ring buffer) and two ofds over it: one read only, one write only. Parent rack is now becomes tty, becomes ofd read, becomes ofd write. Refcounts: read end 1, write end 1.

3. After fork number 1. The rack is copied. Child left has becomes ofd read and becomes ofd write pointing at the same ofds. Refcounts double: read end 2, write end 2. Nothing was duplicated in the kernel except pointers.

4. Inside left. first closes whatever fd 1 held (the tty) then makes fd 1 point at ofd write. Write end refcount goes 2 becomes 3 (fds 1 and 4 both point there, plus the parent's 4). Then, left will never read, and if it held the read end while ls wrote more than 64 KiB, it could deadlock waiting on a reader that is itself. Then, the original tag. Not the coat: fd 1 still points at ofd write, and close decrements a refcount, it does not destroy a description. Write end refcount: 2 (left's fd 1, parent's fd 4).
The trap you dodged by luck: if fd 1 had been closed before pipe, pipe would have returned, and would have closed your just installed stdout. Robust code guards with. Here fds 0/1/2 are open, so pipe returns 3 and 4 and the guard is unnecessary, but only by accident of the environment.

5. Inside right. Symmetric: points stdin at ofd read, drops the spare tag. Then, this is the one everybody forgets. right inherited a write end it will never use. If it kept it, the write end would have a permanent refcount contribution from a process that is now wc, blocked in read. wc would be waiting for EOF on a pipe it is itself keeping open. Deadlock, no error message, forever. This exact bug is why and hand rolled pipelines hang.

6. In the parent. Both and. After this: read end refcount 1 (right's fd 0), write end refcount 1 (left's fd 1). That is the correct steady state, exactly one writer, exactly one reader.

7. Running. ls writes into the ring buffer. If it fills 64 KiB, write blocks until wc drains it, that is flow control, free, with no code. wc reads until read returns 0.

8. Teardown. ls exits becomes kernel closes its fd 1 becomes write end refcount 0 becomes the pipe signals EOF becomes wc's read returns 0 becomes wc prints the count and exits. The parent's wait loop reaps both and returns wc's status.

Now break it deliberately: comment out the parent's and re run. It hangs, write end refcount never reaches 0, so wc never sees EOF. Confirm rather than believe: (blocked in read), and still showing. That inode number is how you prove who is holding the door open.

Pitfalls.

1. The parent (or a sibling) keeps a write end open; the reader hangs forever.
Symptom: Pipeline produces all its output and then just. sits there. No CPU, no error. wc/cat/tail never returns.
What happens: EOF is refcount driven, not "the writer I care about exited." Any process holding a copy of the write end, the parent, a forgotten sibling, an unrelated child that inherited it, keeps the count above zero. read correctly blocks.
Fix: Close every end in every process that will not use it, immediately after fork. To find the culprit: gives you, then names every process holding it.

2. stdio buffering swallows the logs right before a crash.
Symptom: Works in the terminal. Under, or, or in CI, the final and most important log lines are gone. The crash is invisible.
What happens: glibc switches stdout from line buffered to fully buffered ( 4 KiB) when it is not a tty. On SIGKILL/OOM/ there is no flush, the bytes were in userspace heap and died with the process.
Fix, /.NET. Better: log to stderr, which is unbuffered by specification. Note stdbuf cannot help a statically linked binary, a Go program (Go does not use glibc stdio), or anything that calls setvbuf on itself.

3. on the wrong side of the redirection.
Symptom: and stderr still spams your terminal / is absent from the log. You "already redirected it."
What happens: copies the current pointer from slot 1 into slot 2. At that moment slot 1 is still the terminal. Redirecting slot 1 afterwards does not retroactively move slot 2.
Fix: (order matters), or in bash/zsh. Rule: the goes last.

4. fd leak becomes.
Symptom: Node/daemon runs fine for hours, then every new connection fails with EMFILE; the accept loop may spin at 100% CPU.
What happens: Every socket/file/pipe end/epoll fd/watch is a row in the fd table, bounded by RLIMIT NOFILE. An unclosed stream on an error path leaks one per request. It is monotonic, so it always ends the same way.
Fix: twice, a minute apart, if it climbs, you leak. tells you what leaks. Raise the ceiling (, systemd ) and fix the leak, the limit only changes the hour of death. Verify with, not, which reports your shell, not the daemon.

5. SIGPIPE kills a process you did not expect to die.
Symptom: A worker silently vanishes with exit status 141 (128 + 13). No log line, no stack trace.
What happens: It wrote to a pipe or socket whose peer is gone. Default SIGPIPE disposition is terminate. For this is correct and desirable. For your daemon writing to a disconnected client, it is a wrongful death.
Fix: In servers, ignore it (, Node, Go, and.NET already do) and then actually check write's return for EPIPE, because once ignored the write fails silently and a naive retry loop spins forever. In CLI filters, leave the default alone, killing on SIGPIPE is what makes fast.

6. instead of O APPEND on a shared log.
Symptom: Concurrent writers produce interleaved, truncated, or overwritten log records. Rare locally, constant under load.
What happens: Seek and write are two syscalls. Another process can append between them, so your write lands at a stale offset and clobbers their record. O APPEND makes the pair atomic inside the kernel.
Fix: Open with O APPEND ( in shell) and never seek. Keep individual writes ≤ PIPE BUF/small for pipes. Caveat: this is a local fs guarantee, on NFS, warns O APPEND "may lead to corrupted files. if more than one process appends data at once." Use a real log aggregator across a network fs.

7. Two opens where you thought you had one fd.
Symptom: Two processes both write to app.log; the file's final size is roughly one writer's worth and half the records are gone.
What happens: Two opens = two ofds = two independent offsets over one inode. Each writer thinks it is at byte 0 and marches forward over the other. Contrast a shared (inherited/dup'd) fd: one ofd, one offset, no overlap.
Fix: Share one fd via inheritance, or use O APPEND, or use pwrite with explicit offsets you own. Confirm which world you are in, the same /inode reached from different ofds is the tell.

8. Setting FD CLOEXEC with a second fcntl after open.
Symptom: In a threaded server, a spawned child occasionally holds an fd it should never see. Reproduces once a week, never under a debugger.
What happens: open then is two steps. Another thread's fork+exec in that window inherits the not yet marked fd. No lock closes the gap.
Fix: Set it at creation, atomically. Belt and braces before exec: (Linux 5.9+). And remember dup2 never copies CLOEXEC, the new fd is always inheritable.

Coming from Windows.

HANDLEs are not fds, and the difference is not cosmetic. A Win32 HANDLE is an opaque pointer sized value into a per process handle table, so far, the same shape. But handles are kernel objects with reference counts and security descriptors, they are not guaranteed to be small integers, and there is no "lowest free handle" rule. The trick has no analogue and the idea does not translate.

Inheritance is opt in on Windows and opt out on Unix, the defaults are inverted. Win32 requires in SECURITY ATTRIBUTES and in CreateProcess, and the child only gets the specific handles you named in STARTUPINFO/PROC THREAD ATTRIBUTE HANDLE LIST. Unix gives the child everything unless you marked O CLOEXEC. If you learned process spawning on Windows, your instinct is "the child gets nothing unless I pass it," and that instinct is exactly wrong in a container. It is why fd leak bugs blindside Windows native developers.

There is no dup2. DuplicateHandle duplicates into a target process's table but you do not choose the slot, no "make this land on handle number 1." Redirection is done declaratively instead: set before CreateProcess. So Windows has no ordering gotcha, because there is no positional slot aliasing to order. The MSVCRT layer fakes fds ( open osfhandle, dup2) on top of handles, which is why dup2 exists in C runtime code and behaves almost like the real thing, until you need it to survive CreateProcess, and it does not.

Text mode is a real and separate translation layer. MSVCRT opens in O TEXT by default: on write, becomes; on read, the reverse. Unix has no such layer, is one byte on the wire and in the file, always. This is the source of the in your container logs and of binary corruption when you forget O BINARY /. Git's core.autocrlf is papering over the same seam at a different layer. Inside a Linux container, the translation does not exist, so a CRLF in a file there is data, and is a shebang for an interpreter named, which is why "works on my machine, exec format error in Docker" is such a well worn bug.

Anonymous pipes on Windows are a weaker animal. CreatePipe gives you a byte stream with no non blocking mode and no overlapped/async I/O, you cannot select on it. Windows named pipes  are the real primitive: they support message mode (record preserving, unlike a Unix FIFO's pure byte stream), overlapped I/O, impersonation, and network reach. So "named pipe" means something substantially different on each platform, and a Unix FIFO is not the same thing as a Windows named pipe. Node's net module papers over this: net.Socket on an IPC path is a Unix domain socket on Linux and a Windows named pipe on Windows.

PowerShell pipes objects; sh pipes bytes, and this is load bearing, not stylistic. passes live.NET objects with typed properties in process. passes a byte stream through a kernel ring buffer between two separate processes. Consequences that bite: (a) sh pipeline stages run concurrently, with backpressure when the 64 KiB buffer fills, PowerShell's model is a streaming enumeration, not two scheduled processes; (b) text tools must re parse structure the producer already had (which is the entire reason awk/cut/jq exist, and why breaks on filenames with spaces or newlines); (c) SIGPIPE/EPIPE has no PowerShell analogue, because there is no fd whose refcount can drop. When you write a sh pipeline expecting object semantics, you get subtly wrong answers rather than errors, which is worse. Use jq and to reintroduce the structure the byte pipe threw away.

Terms used.
File descriptor (fd), a small non negative integer indexing a row in the per process fd table. Process local, meaningless elsewhere.
fd table, per process array mapping fd becomes (pointer to open file description, FD CLOEXEC flag). Copied by fork, preserved across exec.
Open file description (ofd), the system wide, refcounted middle layer created by one open/pipe/socket. Holds the file offset and the status flags (O APPEND, O NONBLOCK). Shared by dup2 and fork; not shared by two independent opens.
Inode, the on disk (or in memory) object itself: type, size, permissions, timestamps, block map. Many ofds can point at one inode., atomically close new if open, then make new point at old's ofd. The mechanism behind all shell redirection. Never copies FD CLOEXEC.
O APPEND, ofd flag making each write an atomic seek to end then write. Local filesystems only; unreliable on NFS.
O CLOEXEC / FD CLOEXEC, mark an fd to be closed automatically on exec. O CLOEXEC sets it atomically at creation; FD CLOEXEC via is racy in threaded programs. Lives on the fd row, not the ofd.
PIPE BUF, 4096 on Linux (POSIX minimum 512). Pipe writes at or below this size are guaranteed not to interleave with other writers'.
Pipe capacity, the ring buffer size, 64 KiB by default since Linux 2.6.11; per pipe via F SETPIPE SZ, ceilinged by (default 1 MiB).
FIFO (named pipe), a pipe with a filesystem name (mkfifo). open blocks until the other end opens unless O NONBLOCK.
SIGPIPE / EPIPE, signal (default: kill) / errno raised when writing to a pipe or socket with no reader. The mechanism that makes terminate the producer.
Line buffered vs fully buffered, glibc stdio flushes on when stdout is a tty, but only when a 4 KiB buffer fills when stdout is a pipe or file. The reason piped logs vanish on a hard kill.
RLIMIT NOFILE / EMFILE, the per process cap on fd table rows, and the errno you get on exceeding it. Inspect via.
SO REUSEADDR vs SO REUSEPORT, bind past lingering TIME WAIT connections vs. genuinely share one port across live sockets (Linux 3.9+)., Linux 5.9+ syscall to close or CLOEXEC mark a whole fd range at once, replacing the close everything above 2 loop before exec.

Going deeper.

Immediately relevant.
Run the artifact, then break it on purpose: remove the parent's and watch it hang; remove right's and watch it hang differently. Diagnose each only from, no source code. That is the debugging loop you will use in production.
Instrument the real thing. Read the dup2 calls the shell emits. Then do and and diff the traces. The gotcha becomes mechanical.
Reproduce the buffering bug in your own stack: a script that prints a line then s itself, run once bare and once. Then fix it three ways (stdbuf, setvbuf, stderr).

Variations worth building.
Extend handpipe.c to an N stage pipeline  driven by an array. The fd bookkeeping stops being memorizable and you are forced to hold the invariant instead, that is the point.
Implement and in your own C launcher and confirm both behaviors from first principles.
Add plus a third child that execs, and prove the pipeline no longer hangs because of the bystander.
Write a FIFO based one shot: mkfifo, one writer, one reader, and observe the open rendezvous block. Then add O NONBLOCK and observe ENXIO.

Further reading.
pipe(7), Linux manual page, authoritative on capacity, PIPE BUF atomicity, and the exact O NONBLOCK matrix; the numbers here are versioned, so read your kernel's copy.
open(2), Linux manual page, the O CLOEXEC rationale spells out the fork/exec race in a threaded program better than any blog, plus the NFS O APPEND corruption warning.
dup(2) / dup2 / dup3, Linux manual page, short, and the "does not copy FD CLOEXEC" clause is the one people miss.
fifo(7), Linux manual page, the blocking open rendezvous semantics that deadlock CI scripts.
The GNU C Library: Buffering Concepts, glibc's own statement of the tty vs pipe buffering rule, i.e. the actual cause of your missing Docker logs.
close range(2), Linux manual page, the modern replacement for the pre exec close loop; note the 5.9/5.11 version gates.
The Linux Programming Interface, Ch. 5 & 44 (Kerrisk), Chapter 5 has the canonical three table diagram; Chapter 44 is pipes end to end. If you read one book on this, it is this one.

Bridge to L04.

This lesson stopped at the third table and pointed at it: the inode. Every question we deferred lives there. What is that object, and why does the ofd point at it instead of at a filename? Why can you delete a file that a process still has open, and where do the bytes go until it closes (the trick every log rotation bug is made of)? Why is a "hard link" not a copy but a second name for one inode, while a symlink is a completely different animal? Why do permissions get checked at open and never again on read, so an fd is a capability you can hand to a child that could never have opened the file itself? And why does mv across filesystems cost a full copy while mv within one is nearly free?

L04: the filesystem, inodes, links, permissions, mounts. It is the layer your container image is actually made of: overlayfs, bind mounts, and the reason a COPY in a Dockerfile invalidates more than you think.


Part 7. The Filesystem Inodes Links And Mounts.

The Filesystem: Inodes, Links, and Mounts.
A filename is not a file: the file is an anonymous numbered object, the name is just a pointer to it, and once you internalize that, half of Linux's "impossible" production behavior becomes obvious.

Tier: Novice Lesson handle: Reproduce a deleted but open file on a real filesystem, prove with df and that the space is still gone, and reclaim it without restarting the process.

Intuition.

Picture a warehouse. Every item that exists is in a numbered bin, bin 8842, bin 9007, and the bin number is the item's only real identity. Nothing is written on the item itself; the bins are anonymous.

Out front there is an index: a paper card file. Each card says a human readable name and a bin number. "app.log becomes 8842." That is the entire relationship between the name you type and the thing that exists. A directory is that card file. It is not a container; nothing lives "inside" it. It is a lookup table from names to bin numbers, and it is itself stored in a bin.

Two cards can name the same bin. "app.log becomes 8842" and "app.log.bak becomes 8842" are not a file and a copy of a file; they are two names for one item. The warehouse keeps a tally on the bin itself: how many cards currently point here. That tally is the link count.

Now the part that matters. There is also a clerk's desk. When a process opens a file, a clerk takes out a claim ticket on that bin and holds it. The warehouse rule for destroying an item is strict and has two conditions, not one: zero cards pointing at the bin, AND zero clerks holding tickets. Only when both hit zero does the item get shredded and the space reclaimed.

So when you run, you did not delete a file. You tore up a card. That is literally the name of the syscall: unlink. If a daemon opened that file an hour ago and still holds the fd, the link count went to zero but the open count is still one, so the bins stay allocated, invisible, unnameable, unreachable by any path, and still consuming every byte of your disk. The daemon happily keeps appending to it. df reports the disk full. du walks the card file, finds nothing, and reports the disk nearly empty. They are both right.

That is the single most common "the disk is full and I can't find anything" incident in Linux production, and it is not a bug, it is the deletion rule working exactly as specified. Everything else here (hard links, symlinks, the atomic rename durability idiom, the df/du disagreement) falls out of the same structure.

What's actually happening.

The inode is the file.

An inode is a fixed size metadata record on disk. It holds: file type, mode bits, owner uid/gid, size, timestamps, the link count, and the pointers to the data blocks. It does not hold the name. Names live only in directories. A directory is a file whose contents are a table of pairs, directory entries, or dentries. That is why and are real entries and why the link count of a fresh directory is 2 (its name in the parent, plus its own ), rising by one for every subdirectory that adds a.

The map: two hard links, a symlink, and a ghost.

unlink is not delete.

The contract, verbatim from:
If that name was the last link to a file and no processes have the file open, the file is deleted and the space it was using is made available for reuse. If the name was the last link to a file but any processes still have the file open, the file will remain in existence until the last file descriptor referring to it is closed.

Two independent reference counts. The on disk nlink and the in kernel open fd count. Space is freed when both are zero. There is no syscall named delete.

This is not an edge case, it is load bearing. creates a file and immediately unlinks it, so it cannot leak on crash; O TMPFILE creates one with no name at all, and linkat can give it one later. Self cleaning temp files are built on this rule.

Hard links vs symbolic links.

A hard link is a second directory entry pointing at the same inode. It is not a reference to the first name; there is no "original." Both names are peers, and nlink counts them.

Two hard restrictions, both structural:
Hard links cannot cross filesystems. A directory entry stores an inode number, and inode numbers are only meaningful within one filesystem. Inode 8842 on and inode 8842 on are different files. There is nowhere in the entry to store "and by the way, a different device."
Hard links to directories are forbidden (except and, made by the kernel). Allowing them lets you build a cycle in the directory graph, and the tree has no cycle detection, no back pointer from inode to name, and no garbage collector. find, and every tree walker would loop forever, and a disconnected cycle could never be reclaimed.

A symlink is a different thing entirely: its own inode, whose data is a string, resolved at open time, every time. It can point across filesystems, at a directory, or at nothing at all, nothing validates it, and succeeds. A symlink is a dangling pointer with no type safety, which is why symlink attacks (below) exist. gives the symlink's own inode; follows it to the target's.

rename and the write temp then rename idiom.

within a single filesystem is atomic: it swaps a name onto a different inode with no observable intermediate state. From: if the destination exists it "will be atomically replaced, so that there is no point at which another process attempting to access newpath will find it missing."

That gives you the standard durable update idiom: write a temp file, then rename it over the target, a concurrent reader sees either the entire old file or the entire new file, never a truncated one. But atomic is not the same as durable. Atomicity says observers never see a half state; durability says it survives a power cut. rename gives you the first for free and the second not at all. You must:
fsync the file, otherwise the rename can hit disk before the data does, and you crash into a correctly named empty or garbage file. This exact class of bug is what the ext4 delayed allocation controversy was about.
fsync the directory, the rename is a change to the directory's data (the name table), and that is a different inode. Syncing the file does not sync the directory entry pointing at it.

Cross filesystem rename fails with EXDEV, same reason hard links can't cross: the entry can only hold an inode number, and moving means copy then unlink, which is neither atomic nor free. mv transparently does the copy+unlink fallback for you, and every language wrapper over it (fs.rename, File.Move, os.rename), returns the error.

One tree, not drive letters.

There are no drive letters. There is one tree rooted at, and a mount grafts a filesystem onto a directory in that tree., an NFS share, and a USB stick are all just subtrees. A path never tells you which device you are on.

Two things that surprise people coming from drive letters. Mounting over a non empty directory hides its contents, the files are still there, still consuming blocks, unreachable while the mount is on top, so du cannot see them but df counts them (to look underneath: ). And crossing a mount is invisible, which is why du needs to stay on one filesystem; without it, on a container host wanders into every bind mount and reports nonsense.

Bind mounts, tmpfs, overlayfs.
bind mount, makes one subtree appear at a second location. Not a copy, not a symlink: a second view of the same inodes. This is what a Docker volume is.
tmpfs, a filesystem that lives in RAM/swap., often. Fast, and gone on reboot. It counts against memory, not disk, which is why filling in a container gets you OOM killed rather than ENOSPC.
overlayfs, the container image mechanism, and the one worth knowing. It unions a read only stack (lowerdir, your image layers) with a writable layer (upperdir, the container) into a merged view. First write to an existing file triggers a copy up: the whole file is copied from lower to upper, because overlayfs works at file granularity, not block. Delete a file from the image and you get a whiteout entry in the upper layer, the file is still fully present in the lower layer, so images never shrink by deleting in a later RUN. See (././docker/ index.md).

The container consequence: that writable layer is a directory on the host filesystem (typically under ), so a container writing 40 GB of logs fills the host disk. There is no per container disk quota by default. The container is not a VM; it has no disk of its own.

df vs du disagree, and both are correct.

df asks the filesystem's superblock: how many blocks are allocated. du walks the directory tree and adds up what it finds. They measure different things, so they diverge whenever allocated blocks are not reachable by a name:

Inode exhaustion.

The inode table on ext4 is sized at mkfs time and cannot be grown. Run out of inodes and every create fails with ENOSPC, "No space left on device", while cheerfully shows 60% free and shows 100% IUSE.

Each file, however tiny, consumes one inode. Small file workloads eat them: mail spools, cache directories, CI workspaces, and, the one that will bite you, node modules. A single mid size monorepo node modules tree is routinely 200k+ files. Three stale CI checkouts on one build box and the filesystem is out of inodes with the disk half empty. XFS and btrfs allocate inodes dynamically and mostly dodge this; ext4 does not. On ext4 the only fix after the fact is delete files or reformat with at a smaller bytes per inode ratio.

Permission bits, and what rwx means on a directory.

Mode is 12 bits: setuid, setgid, sticky, then rwx for user/group/other. The kernel checks one class: are you the owner? use user bits, done. In the group? use group bits, done. Otherwise other bits. It does not union them, being in the group can give you less access than "other." On a directory, the bits mean something entirely different, and this is where instincts break:
x (execute) = traverse. Permission to resolve a name through this directory. Without x you cannot access anything beneath it, even if you know the exact path and the target is world readable. directories  are a real pattern: you may pass through, you may not list.
r (read) = list. You can read the name table. Note: r without x gets you names and nothing else, you cannot stat them.
w (write) = create and delete entries. And here is the trap: deleting a file is a write to the directory, not to the file. If you have w on a directory, you can rm a root owned file inside it. You never touched the file, you edited the name table. Conversely, w on a file plus no w on its directory means you can empty it but not remove it.

That last fact is why needs the sticky bit (, shown as drwxrwxrwt). Every user needs w on to create files, which would otherwise let anyone delete anyone's. Sticky restricts unlink/rename in that directory to the file's owner, the directory's owner, or root.

setuid  on an executable runs it as the file's owner, the mechanism behind passwd and sudo, and a permanent audit target. setgid on a directory is the useful variant: new files inside inherit the directory's group, which is how shared team directories work. Both are ignored on shell scripts, and ignored entirely under nosuid (as container filesystems usually are). umask is a subtractive mask on creation: the default turns a requested into. It masks; it never adds. This is why the file your code creates with mode is on disk, and your "wrong permissions" bug is in the umask, not the open call.

Ownership is uid/gid, plain integers. The number is what the kernel stores; names come from. This is why a bind mounted volume shows files owned by "1000" or by a random host username inside a container: the container resolves the same integer against its own. UID 0 inside a container is UID 0 on the host unless user namespaces remap it.

ACLs (getfacl/setfacl) extend this when three classes are not enough, per user entries plus default ACLs that new children inherit; a file with one shows a in. They are the closest thing to NTFS ACLs, are not always preserved by cp (need ) or tar, and are worth knowing exist and otherwise avoiding.

Path resolution, TOCTOU, and symlink attacks.

Resolving is a loop: start at a directory (root for absolute, cwd for relative), then for each component, check x on the current directory, look the name up in its table, get the inode; if it is a symlink, splice the target in and keep going (bounded at 40 links, then ELOOP). The security consequence: the path is resolved fresh at every syscall, and it can change between your syscalls. This is a TOCTOU race:

Between those two lines an attacker with w on replaces the name with a symlink. access then open is a documented anti pattern for exactly this reason. Never validate a path and then act on the path. The fixes: open first and check the fd with fstat (an fd is bound to an inode and cannot be swapped out from under you); O NOFOLLOW to fail with ELOOP if the final component is a symlink; to resolve relative to a held directory fd so the parent cannot be swapped; and with RESOLVE NO SYMLINKS or RESOLVE BENEATH.

That last one is the modern answer to "sanitize this untrusted path," and it is what you want for anything unzipping user supplied archives, the classic zip slip is a or symlink entry that a naive extractor happily follows out of the target directory.

Case sensitivity.

Linux filesystems are case sensitive: Button.tsx and button.tsx are two different files with two different inodes. Windows (NTFS) and macOS (APFS) default to case insensitive but case preserving, they store the case you typed and ignore it when matching. So when the file is Button.tsx works perfectly on your Windows box, works in review, and fails in CI with, or worse, works in CI and silently ships two copies of the module because the bundler resolved both spellings to distinct modules. Worse still, on Windows may record nothing (git sees no change), so the rename never reaches the repo and the Linux build stays broken in a way you cannot reproduce locally. Mitigations: (surfaces the change, does not fix the OS), a CI case lint, or building in a Linux container locally so the resolver is the real one.

The workflow (copy this).

The "disk is full" triage. In order. Do not skip step 2.
Find the actual filesystem. is a list of filesystems, not a number. A path tells you nothing about which one it's on.
Check inodes before anything else. Ten seconds, and it settles whether you are chasing bytes or files.
Check for deleted but open files. Do this before you go hunting with du, because du structurally cannot find them.

Read the SIZE column. If one process is holding 30 GB, you are done, go to step 6.
Walk the tree, one filesystem only. The is not optional; without it you will follow bind mounts into other filesystems and misread the result.
Reconcile df against the du total. If they agree, you found it, it's a real file, delete or rotate it. If df is much larger than du, the space is unreachable: deleted but open (step 3), reserved blocks, or files hidden under a mount:
Reclaim without downtime. For a deleted but open file, truncate it through. This frees the blocks immediately; the process keeps its fd and never notices.

If truncation is not safe (the process seeks by offset), restart it or send the signal it uses to reopen its logs.
Fix the cause, not the symptom. A deleted but open log means something rm'd a file a daemon holds. Fix the rotation config, create + (rename, then tell the daemon to reopen; no lost lines) or copytruncate (copy then truncate in place; loses whatever is written in the gap, but works for daemons that cannot be told to reopen). In containers, set the log driver cap instead.
Add the alarm. Alert on both df and. Almost nobody monitors inodes until it takes them down once.

Produce the artifact.

Part 1, Kill your own disk, then get it back.

Run this on a Linux box or in a container (; install lsof and procps). Every step is reversible.

Part 2, The durability idiom, correctly.

Every "atomic save" that skips the two fsyncs is a data loss bug waiting for a power cut.

Skip step 1 and a crash gives you a correctly named file full of zeros. Skip step 3 and a crash gives you a file that exists on disk with no name pointing at it, your write vanishes even though rename returned success.

Step by step trace.
fallocate allocates blocks and creates one directory entry, open fds. df drops 2 GB.
The background shell's opens the file, open fds. The kernel now holds a reference to the inode independent of any name.
calls. The kernel removes the entry from 's name table and decrements nlink to. It then checks the open count, it is, so it does not free the blocks.
The inode is now unreachable by path. du walks names; there is no name; du reports nothing. df reads the superblock's allocated block count; the blocks are still allocated; df reports 2 GB used. Neither tool is wrong.
filters open files by, which is exactly this state. is a magic link, it points at the inode itself, not at a path, so it still resolves after the name is gone. The kernel appends when it renders it.
opens the magic link fresh and truncates the inode to length zero. The kernel frees the data blocks. The holder's fd 3 is untouched and keeps appending at its own offset, the file becomes sparse, and df is immediately correct again.
closes fd 3. Open count hits. nlink is already. Both conditions met: the kernel destroys the inode and returns it to the free list. Only now is the file deleted.

Pitfalls.

1. rm the big log, df unchanged.
Symptom: You delete a 40 GB log to free space. df reports the same 100% full. du finds nothing.
What happens: nlink is 0, but the daemon's fd keeps the inode and its blocks alive. Unreachable and unfreed.
Fix: to find it, to reclaim now, then or restart so it reopens a real file. Then fix rotation so it stops recurring.

2. ENOSPC with the disk half empty.
Symptom: Writes fail with "No space left on device." shows 55% used.
What happens: Inode exhaustion. ext4's inode table is fixed at mkfs and cannot grow. Small file workloads, CI checkouts, caches, node modules, exhaust it long before the bytes run out.
Fix: to confirm; to find the hog; delete stale trees. Prevent by monitoring, pruning CI workspaces, and using XFS (dynamic inodes) for build boxes.

3. rename fails with EXDEV.
Symptom: throws. It worked on your Windows dev box; it fails in the container where is tmpfs and is a volume.
What happens: A directory entry stores only an inode number, which is meaningless on another filesystem. Rename cannot cross a mount, ever.
Fix: Stage the temp file in the destination directory, not in. That's a same filesystem rename and stays atomic. If you must cross, copy+fsync+rename+unlink and accept it is not atomic.

4. Assuming freed the space.
Symptom: Cleanup script runs nightly, disk usage never drops.
What happens: Same rule as number 1, at scale, every file held open by a running process survives its own deletion. Container writable layers are a special case: frees the layer, rm inside a running container may not free anything the process still holds.
Fix: Verify with df after cleanup, not by trusting the exit code. Alert on the delta, not the run.

5. copytruncate losing log lines.
Symptom: Rotated logs are missing entries at the boundary; occasional truncated/garbled lines.
What happens: copytruncate copies the file, then truncates it in place. names the flaw directly: there is a window between the copy and the truncate in which writes are lost. Worse, a daemon holding an O APPEND less fd keeps writing at its old offset, so the truncated file gets a multi gigabyte sparse hole.
Fix: Prefer create +, rename the file (the daemon's fd follows the inode, no lines lost), then signal it to reopen. Use copytruncate only for daemons that genuinely cannot reopen.

6. Case sensitivity breaks CI.
Symptom: Builds green on your Windows machine, in CI. Or the bundle mysteriously contains a module twice.
What happens: NTFS matches case insensitively; ext4 does not. button.tsx and Button.tsx are distinct inodes on Linux. Git on Windows may not even record the rename.
Fix: Build in a Linux container locally. Add a case sensitivity lint. so renames get recorded; fix existing ones with.

7. A container fills the host disk.
Symptom: One noisy service goes down, and every unrelated container on the box goes down with it.
What happens: The container's writable overlay layer is a directory on the host filesystem. There is no per container quota by default. Logs, temp files, and copy ups all land on the host's. The container is not a VM and has no disk of its own.
Fix: Cap the log driver, mount scratch as tmpfs with a size limit, put on its own filesystem so a runaway container can't take down the host's root, and alert on it.

8. "Atomic" writes that lose data on power loss.
Symptom: After an unclean shutdown, config or state files that were written with the write temp then rename idiom are zero length or full of nulls.
What happens: rename is atomic with respect to observers, not with respect to crashes. Without, delayed allocation can put the rename on disk before the data. Without, the directory entry itself may never land.
Fix: fsync the file, rename, fsync the directory, all three. Or use a library/database that already did this correctly, which is the honest recommendation for anything that matters.

Coming from Windows.

Drive letters vs one tree. and are separate namespaces with separate roots. Linux has exactly one root and grafts filesystems into it with mounts, so might be the same disk as, an NFS share, or a tmpfs, the path does not say, and is how you ask. The Windows analogue you may never have used is a mounted volume folder, which is the same idea.

Mandatory vs advisory locking, the deep one. Windows opens files with a share mode, and the default denies deletion. This is why you cannot delete a file open in Notepad, why an upgrade "requires a reboot," and why MoveFileEx has a DELAY UNTIL REBOOT flag at all. That behavior trained an instinct: the OS protects open files.

Linux has no such protection. unlink on an open file always succeeds. The name goes; the file lives on as long as an fd is held. This flips two conclusions. First, you can replace a running binary or a live shared library, the process keeps the old inode until it exits, which is why almost never needs a reboot and why needrestart exists to tell you which processes still hold deleted libraries. Second, nothing stops rm from silently leaking your disk: Windows would have thrown "file in use," Linux says "done," and the space stays gone. That is Pitfall number 1, and the reason your Windows instincts are actively misleading here. Linux locks (flock, fcntl) are advisory, they work only if every participant checks, and they do not stop rm.

NTFS ACLs vs POSIX mode bits. NTFS gives you per principal ACEs with inheritance, allow/deny ordering, and 14 distinct rights. Linux's default is 9 bits across 3 classes, and the kernel checks one class, owner, else group, else other, no union. POSIX ACLs get you closer, but they are optional, not always preserved by cp/tar, and rare in practice. Do not model an NTFS permission scheme on Linux; model users and groups instead (L05).

Case insensitive but case preserving vs case sensitive. NTFS stores your capitalization and ignores it when matching. ext4 does not, two spellings are two files. This is the trap that breaks CI while your local build is green.

Path separators and MAX PATH. vs, and is a legal filename character on Linux, so a Windows produced path used as a Linux filename creates one file named. Linux allows any byte in a filename except and NUL, including newlines and leading dashes. Limits: 255 bytes per component, 4096 per path, versus Windows' 260 char MAX PATH (opt out via long path support or the prefix), the thing that made deep node modules trees infamous on Windows. Always build paths with path.join/Path.Combine, never string concat.

Junctions and symlinks need privilege. Creating a symlink on Windows historically required admin or Developer Mode; junctions were the workaround. On Linux, is unprivileged for any user, which is exactly why symlink attacks in world writable directories (Pitfall adjacent, see TOCTOU above) are a Linux threat model and barely a Windows one.

Terms used.
inode, the on disk record that is the file: type, mode, uid/gid, size, timestamps, link count, and pointers to data blocks. Contains no name.
directory entry (dentry), one row in a directory's table. A "filename" is nothing but this.
link count (nlink), how many directory entries point at an inode.
hard link, an additional directory entry for an existing inode. Peer, not copy. Cannot cross filesystems or target a directory.
symbolic link (symlink), its own inode whose data is a path string, resolved at open time. May dangle, may cross filesystems, may point at a directory.
unlink, the syscall rm calls. Removes a name and decrements nlink. Frees blocks only if nlink and the open fd count are both zero.
deleted but open, inode with and open fds 0. Blocks allocated, no path reaches it. finds it.
mount / bind mount, grafting a filesystem onto a directory of the single tree (, findmnt); a bind mount is a second view of an existing subtree, the mechanism behind Docker volumes.
tmpfs, a RAM/swap backed filesystem. Costs memory, not disk. Empty on boot.
overlayfs, union of read only lowerdir image layers and a writable upperdir into a merged view. First write to an existing file triggers a whole file copy up.
sparse file, a file with unallocated holes. Apparent size exceeds allocated blocks; a reason du and disagree.
sticky bit, on a directory (, drwxrwxrwt), restricts unlink/rename to the file's owner. What keeps safe.
setuid / setgid, run an executable as its owner/group; setgid on a directory makes new files inherit the group. Ignored under nosuid.
umask, subtractive mask applied to the mode at creation ( becomes becomes ). Never adds bits.
TOCTOU, time of check to time of use. A path validated in one syscall can be a different inode by the next. Hold fds, not paths.

Going deeper.

Immediately relevant.
(https://man7.org/linux/man pages/man2/unlink.2.html), the two condition deletion rule in the kernel's own words; the whole lesson in one paragraph.
(https://man7.org/linux/man pages/man7/inode.7.html), every field in the inode, including the mode bits and st nlink, in one place.
(https://man7.org/linux/man pages/man2/rename.2.html), the atomicity guarantee you rely on, plus EXDEV and the NFS caveat that breaks it.
(https://linux.die.net/man/8/lsof), read the section; is the single flag that turns a four hour disk full incident into a four minute one.
(https://man7.org/linux/man pages/man7/path resolution.7.html), the exact algorithm behind every path you have ever typed, including why x on a directory means traverse.

Variations worth building.
(https://man7.org/linux/man pages/man2/openat2.2.html), build a path sanitizer with RESOLVE BENEATH and RESOLVE NO SYMLINKS instead of string checking for. The correct fix for zip slip.
Docker OverlayFS storage driver, read the copy up and whiteout sections, then find your container's writable layer under on a real host. See also (././docker/ index.md): image layers are this lesson's mount and link mechanics wearing a different name.
(https://linux.die.net/man/8/logrotate), write both configs for one service (create+HUP and copytruncate), rotate under load, and diff the line counts. You will see the lost window.
(https://man7.org/linux/man pages/man5/acl.5.html), set a default ACL on a shared directory and watch new files inherit it. The closest Linux gets to NTFS inheritance.
(https://man7.org/linux/man pages/man8/findmnt.8.html), run while starting a container and watch the overlay and bind mounts appear in real time.

Further reading.
Files are hard, Dan Luu, the survey of research showing that crash consistent file writing is hard enough that you should use a library or a database, not raw syscalls. Read this before you hand roll another atomic save.
ext4 and data loss, LWN, the delayed allocation controversy that established, publicly and painfully, why the rename idiom needs fsync and why "the filesystem will handle it" is not a durability model.
(https://man7.org/linux/man pages/man5/proc.5.html), the section: what magic links are, why they resolve after the name is gone, and why works at all.
(https://man7.org/linux/man pages/man7/symlink.7.html), the full symlink semantics: which syscalls follow, which do not, and where the ambiguity bites.

Bridge to L05.

Every check in this lesson ended the same way: the kernel compared your uid and gid against the inode's. That comparison is the whole of file security so far, and it has an enormous hole in it, uid 0 skips the check entirely. L05 (users, groups, capabilities, and the real security model) takes apart what a uid actually is (an integer, resolved to a name by a file anyone can edit), why real/effective/saved uids exist and how setuid moves between them, and how capabilities dismantle all or nothing root into 40 separate powers, so a process can bind port 80 with CAP NET BIND SERVICE and nothing else. That is the model behind container users, and why "just run it as root, it's only a container" is the assumption L05 will take away from you.


Part 8. Users Groups And Capabilities.

Users, Groups, and the Real Security Model.
The kernel has never heard of your username: identity on Linux is a pair of integers, and almost every confusing permission bug you will hit is a place where the integer and the name disagree.

Tier: Intermediate Lesson handle: Make a non root process bind port 80 by granting one capability instead of making it root, and be able to explain, when something returns EACCES, which of the four independent checks actually denied you.

Intuition.

Think about how a nightclub does identity. The bouncer does not know your name. The bouncer knows a number on a wristband. Somewhere in a back office there is a ledger mapping wristband number 1000 to "Ben", but the bouncer never reads it, checks happen against the number, and the number alone. If the ledger burns down, the door still works perfectly. Everyone still gets in or refused exactly as before. The only thing that breaks is the ability to print a nice guest list.

That is the entire relationship between the Linux kernel and. The kernel stores a uid (an integer) on every process and an owning uid on every file, and permission checks compare integers. is the back office ledger, and it lives in userspace, it is just a text file that libraries read when a program wants to render a number as a word. This is why a container started with and no matching passwd entry runs completely fine, reads and writes files, opens sockets, does its job, and yet whoami fails with "cannot find name for user ID 1000". Nothing is broken. You asked for a name lookup and there is no ledger row. The bouncer does not care.

Now extend the analogy across a wall. Your host machine has its own ledger. The container image ships its own ledger. Same wristband numbers, different back offices. When you bind mount a host directory into a container, the files cross the wall but the ledger does not. A file owned by uid 1000 on the host, "ben" in the host's ledger, appears inside the container as owned by uid 1000, which the container's ledger might call "node", or "app", or nothing at all. The number is preserved perfectly. The name is fiction on both sides. This single fact is the root cause of nearly every volume permission incident you will ever debug.

Then there is root. You have been taught root is magic, the superuser, the one who can do anything. Drop that. Root is uid 0, and uid 0 is an integer the kernel special cases in a pile of if statements. For a long time it was all or nothing: uid 0 skipped every check, uid 1000 skipped none. Capabilities were the fix. They shattered the monolithic power of uid 0 into roughly forty separate permissions, bind a low port, send raw packets, mount filesystems, change file ownership, each grantable independently. Root is now, mechanically, "a process holding all the capabilities." Take them away and uid 0 can do very little.

Here is the reframe that makes the rest of the lesson click: a permission check is not one check. It is a gauntlet of independent gates, ANDed together. Classic uid/gid/mode bits (DAC) is gate one. Capabilities is gate two. An LSM like SELinux or AppArmor is gate three. Seccomp is gate four. Every gate must say yes. Any gate can say no, and most of them say no with the same error code, EACCES or EPERM, while writing their reason somewhere you are not looking. This is why "the mode bits are obviously right and it still fails" is such a common and maddening experience. The mode bits were right. A different gate closed.

The practical skill this lesson builds is not memorizing capability names. It is the triage instinct: when you get EACCES, know that four things could have denied you, and know the one command that interrogates each.

What's actually happening.

Identity is integers.

Every process carries a set of credentials. Run id and you get something like.

The names in parentheses are id being polite, it resolved them through NSS ( becomes, LDAP, whatever). The kernel only ever stored, and the group list.

Prove it. on ls means "do not resolve names":

shows you what the kernel actually knows. shows you the ledger's interpretation. When debugging anything that crosses a container or NFS boundary, always use, names lie across boundaries, numbers do not.

That line is worth a pause. Membership in the docker group means you can talk to the Docker socket, which means you can start a container with and read or write any file on the machine. The docker group is root, spelled differently. It is not a security downgrade from sudo; it is a lateral move with worse auditing.

Real, effective, and saved uid.

A process does not have "a uid". It has three:
Real uid (ruid), who you are. Who launched this.
Effective uid (euid), who the kernel checks against. This is the one that matters for permission decisions.
Saved uid (suid), a parking spot, so a process that temporarily drops privilege can pick it back up.

Normally all three are equal. They diverge when you run a setuid binary: a file with the s mode bit whose euid becomes the file's owner on exec, while ruid stays you. shows, that s where x should be is the setuid bit.

You (ruid 1000) exec sudo, and it runs with euid 0. That is how an unprivileged user performs a privileged action. It is also a permanently load bearing security problem: the entire safety of the system now rests on that binary correctly policing its own arguments and environment. Historically, that has gone badly and repeatedly. The modern instinct is to delete setuid bits, not add them.

Capabilities: root, disassembled.

Since Linux 2.2, the powers of uid 0 are split into 40 discrete capabilities. Some you will actually meet:

ping is the canonical worked example, and the story is longer than most write ups admit. ping used to be setuid root purely because it needed a raw socket. That was absurd overkill, full root to send an ICMP echo. So it was changed to carry a file capability instead, granting exactly the one power and nothing else. That is the standard "capabilities replaced setuid" narrative, and it is a genuinely good illustration of the principle.

The current reality moved once more. The kernel gained unprivileged ICMP datagram sockets, so ping can work with no capability at all, provided your gid falls inside the net.ipv4.ping group range sysctl. Recent iputils releases dropped the setcap on that assumption, which promptly broke ping in containers and network namespaces where that sysctl still defaults to (root only). Check yours with (may print, or nothing at all) and.

The lesson generalizes: the trajectory is setuid becomes capability becomes no privilege needed, gated by a sysctl instead. Each step is narrower than the last.

The five capability sets.

A thread carries five sets, and this is where people get lost. Read them as answers to five different questions:
Permitted (P), the ceiling. What you may switch on.
Effective (E), what the kernel checks right now. The live set.
Inheritable (I), what may survive execve if the target file also asks for it. Weaker than the name suggests.
Bounding, a per thread ceiling on what any execve can ever add. Dropping from it is one way.
Ambient, added in Linux 4.3 to fix a real gap: capabilities that survive execve for unprivileged programs with no file caps. Invariant: nothing can be ambient unless it is both permitted and inheritable.

Inspect them:

The reason Ambient exists is the trap in Pitfall 4 below: setting a capability on a shell and then exec'ing your program loses it, because plain execve recomputes the sets from the file's attributes:

If the file has no capabilities (F all zero) and you have no ambient set, both sides collapse to zero. Your capability evaporated at exec. That formula is the whole mystery.

Where the checks actually live.

This is the mental model to keep. Four independent gates, all ANDed:

Internalize the last line. Your Node app logs and that string is compatible with all four gates. The triage workflow below exists to disambiguate them.

no new privs.

PR SET NO NEW PRIVS, set via, is a one bit promise: after this, execve can never grant privileges you did not already have. Setuid bits stop changing uid. File capabilities stop expanding your permitted set.

Three properties matter. It is inherited across fork/clone/execve. It cannot be unset, one way, by design, or it would be trivially bypassable. And it is a precondition for unprivileged seccomp: an unprivileged user may only install a seccomp filter if no new privs is set, because otherwise you could install a filter that lies to a setuid binary you then exec.

In Docker. In Kubernetes. Turn it on essentially always. The cost is that setuid binaries inside the container stop working, which is usually a feature, see Pitfall 6.

Seccomp.

Seccomp bpf filters syscalls by number and argument, before the syscall runs. Docker ships a default profile applied to every container, an allowlist that blocks roughly 44 of 300+ syscalls, tuned to keep essentially all normal applications working while removing exotic attack surface. You almost never need to touch it. The important thing is knowing it is there, so that when something exotic (an old glibc, a debugger, a container runtime inside a container) fails bizarrely, is a diagnostic, confirm the hypothesis, then write a narrow profile. Never ship unconfined.

LSMs: the orthogonal gate.

SELinux and AppArmor are Linux Security Modules, a second permission system, label based, that runs after DAC passes and can veto. This is the source of the most disorienting bug in the lesson: mode bits are, you are the owner, and you still get EACCES.

The Docker symptom is famous. Bind mount a host dir on a SELinux system (RHEL, Fedora, CentOS, Rocky) and reads fail with permission denied despite perfect ownership, because the host files carry a label the container's domain cannot read. The fix is or on the mount, which relabels. The diagnosis is:

proves the hypothesis in one second. It is never the fix.

uid mapping and rootless.

Defer the namespace mechanics to L09, but you need one fact now to solve volume permissions. A user namespace maps a uid range inside to a different uid range outside. In rootless Docker/Podman, container uid 0 maps to your host uid (say 1000), and container uid 1000 maps to somewhere up in the 100000+ range allocated to you in. So a file your rootless container creates as its "root" lands on the host owned by you, and a file it creates as uid 1000 lands owned by uid 100999, which the host ledger calls nothing at all, and renders as a bare number.

Standard (rootful) Docker uses no user namespace by default: container uid 1000 is host uid 1000, literally the same integer, no translation. That is the direct collision case in Pitfall 1, and also why "container root ≈ host root if it escapes" is not hyperbole. Container uid 0 with a mounted host path writes host files as host uid 0.

See and for the runtime specific configuration.

sudo, sudoers, PAM.

sudo is a setuid root binary that consults (edit only with visudo, which syntax checks, a broken sudoers file can lock you out) and authenticates through PAM, the pluggable stack in that decides how auth happens (password, SSH agent, Yubikey, LDAP). Two things worth knowing: sudo resets the environment by default (which is why may not see your PATH), and for a user is equivalent to giving them uid 0 with extra steps.

The narrow line grants one command with no password; the group line is the equivalent, full root, no prompt, for anyone in docker.

chmod 777 is a smell.

says "I do not know which identity needs this, so I am granting it to every identity." It is a diagnosis abandoned mid sentence. It also does not survive scrutiny: on a shared host it means any compromised process, any other container, any web app, can rewrite your files. And it very often does not even work, because the thing denying you was gate 3, not gate 1.

The correct tool is group ownership plus a setgid directory:

Setgid on a directory means every file created inside inherits the directory's group rather than the creator's primary group. That is what makes shared write actually stick instead of decaying back to chaos on the next deploy.

The workflow (copy this).

"I got EACCES. What is actually denying me." Do these in order, each step eliminates one gate.
Establish who you are. id, inside the container, not on the host. Note the numbers. If whoami errors but id works, that is the missing passwd entry case and is harmless on its own.
Look at the object in numbers, not names. Compare integers to step 1. Mismatch here across a bind mount is the answer 60% of the time.
Check the whole path, not the leaf. You need x on every directory in the chain. A directory three levels up denies you a world readable file, and on the file itself tells you nothing about it. This is the single most under used command in the list.
Check capabilities. If the operation is privileged (low port, raw socket, mount, chown) rather than file permission based, gates 1 and 2 are different questions, a perfect is irrelevant.
Check the LSM. getenforce (SELinux) or (AppArmor). If Enforcing, or. An AVC denial timestamped to your failure is a confession. To confirm only, retry. Then fix it properly with on the mount or a policy module.
Check seccomp. ( = filtered). If the failure is an exotic syscall rather than a file op, retry with as a diagnostic.
Ask the kernel directly. When the above disagree, stop guessing: (or to attach). This prints the exact path and the exact errno. EACCES skews toward gate 1/3; EPERM skews toward gate 2/4. Not a rule, but a useful prior.
Fix the identity, not the mode. Match uids across the boundary, or grant the one capability. If your fix is or, you have found a workaround, not a cause.

Produce the artifact.

A server that binds port 80 as a non root user. It fails, then works, with no setuid and no root.

Run it as yourself:

That is gate 2 refusing you. No file is involved; no chmod anywhere can help. Grant exactly one capability:

Still uid 1000. Not setuid. It holds one capability out of 40 and zero others, verify from another shell with, which prints and nothing else. Compare that to what setuid root would have given you: everything. Remove it with.

The modern alternative needs no capability at all, lower the privileged port boundary in this network namespace:

Note that Docker and Podman already set this to inside each container's network namespace, which is why binding:80 in a container as a non root user often "just works" and people wrongly conclude NET BIND SERVICE is unnecessary everywhere. On a plain VM, or under Kubernetes (which does not default it), it is very necessary.

The container equivalent.

Read that as a sentence: start with zero capabilities, add back exactly one, forbid ever gaining more, and make the filesystem immutable. That is the shape every production container should have.

Step by step trace.
as uid 1000 becomes EACCES. bind on port 80 hits the kernel check. Your effective set is empty. Denied at gate 2.
writes the security.capability extended attribute onto the inode. sets the effective bit, puts it in the file's permitted set. Confirm with., the kernel runs the transformation formula. now contains CAP NET BIND SERVICE, it is within your bounding set, so it lands in. is set, so.
bind re runs the same check. is now true. Allowed, while ruid, euid, and suid all remain 1000. No privilege was escalated; one specific power was delegated.
reads and confirms exactly one capability, not a root shell.
In the container, clears the bounding set. This is the subtle and important part: bounding is a ceiling on what execve may add, so with an empty bounding set the file capability in step 3 would be filtered out and the bind would fail again. puts that one capability back into the bounding set, letting the file cap through. Drop and add are operating on the ceiling, not on the live set.
means even a full RCE in your handler cannot write a payload to disk. is a tmpfs, wiped on exit.

Pitfalls.

1. Bind mount uid mismatch

Symptom: and the container gets EACCES writing, or creates files the host user cannot delete. inside shows a wrong or numeric owner.
What happens: Rootful Docker does not translate uids. Container uid 1000 is host uid 1000. If the image's app user is uid 1000 but your host directory is owned by host uid 501 (or by root from an earlier run), the integers do not match. The names shown on each side are separate fictions from separate files.
Fix: Compare on the host with id in the container and make the integers agree. Either, or on the host to match the image's user, or build the image with a uid matching your host user. On rootless Docker/Podman, add (Podman) so your host uid maps to itself.

2. Running as root in the container because "the container is the boundary"

Symptom: No USER line in the Dockerfile. Everything works. The argument is that the container isolates it anyway.
What happens: Container root is uid 0 on the host kernel, the same kernel, no user namespace by default. Every escape (a kernel LPE, a mounted docker socket, a hostPath volume, a sibling) escalates directly to host root rather than to an unprivileged user. You are relying on one boundary with a real history of CVEs, with no defense in depth behind it.
Fix: in the Dockerfile. in Kubernetes so the kubelet refuses to start a root image. and add back. Root in container is a bet that the boundary is perfect.

3. as the fix

Symptom: Permission error becomes becomes it works becomes it ships.
What happens: You granted write to every uid on the machine, including every other container and any compromised process. You also destroyed the evidence of what the correct identity was. Worse, it frequently does not fix the problem at all, because the denial came from SELinux or from a missing x on a parent directory, and now you have a permissive tree and the original bug.
Fix: Run the triage workflow to find the real gate. Then use group ownership plus a setgid directory  so shared write is scoped to a named group and persists for newly created files.

4. Capability vanishes across exec

Symptom: You grant a capability to a shell or a wrapper, it exec's your program, and the program has nothing. getpcaps on the child is empty.
What happens: execve recomputes the sets from the file's attributes. A binary with no file caps contributes zero on both terms, and if your ambient set is empty the whole expression is zero. Inheritable alone does nothing, it only works paired with the file's inheritable bits. This is exactly the gap the ambient set was created to close.
Fix: Put the capability on the file, or use the ambient set. Note that no new privs blocks the file cap route, so in a container, ambient (or a runtime that sets it for you) is the only path.

5. SELinux denials invisible in application logs

Symptom: Node logs. is perfect. id is correct. Owner matches. It still fails. Only on RHEL/Fedora; works on your Ubuntu laptop.
What happens: Gate 1 passed and gate 3 denied. SELinux compared the process's domain label against the file's type label and refused. Your application never learns why, it gets an errno and nothing else. The reason went to the audit log, which your app cannot see.
Fix: getenforce, then. For bind mounts, add (shared) or (private) to relabel. Confirm the hypothesis with if you must, but never leave it there, and never let "disable SELinux" become the team's install instruction.

6. setuid binaries and no new privs

Symptom: You add and something inside the container breaks, sudo fails, ping stops working, an entrypoint that drops privileges errors out.
What happens: That flag is exactly a promise that execve grants nothing new. Setuid bits are ignored; file capabilities do not expand your permitted set. Anything that relied on gaining privilege at exec now cannot.
Fix: This is the flag working. Remove the dependency rather than the flag: drop sudo and gosu from the image and use USER directly, or set the needed capability ambiently at container start via the runtime. If a legacy entrypoint genuinely must drop privileges itself, prefer on the runtime so nothing has to drop anything.

7. Treating the container as a VM

Symptom: "It is isolated, so root inside is fine / we can skip the capability work / a compromise is contained."
What happens: A VM has a hypervisor and a separate kernel. A container is processes on your kernel, fenced by namespaces, cgroups, capabilities, seccomp, and an LSM. Every one of those is a software check in the same kernel the attacker is already talking to. The attack surface is the entire syscall interface. It is a real and useful boundary, it is not a hypervisor.
Fix: Assume the container might be escaped and make the escape land somewhere useless: non root user, read only rootfs, default seccomp on. If you truly need VM grade isolation for hostile code, that is gVisor or Kata Containers, not a tighter Dockerfile.

8. as a debugging habit that ships

Symptom: Something fails mysteriously, fixes it, the flag stays in the compose file forever.
What happens: It grants all capabilities, disables seccomp, disables the LSM, and unmasks and, turning off three of the four gates at once. It is not "a bit more permission"; it is opting out of the container security model wholesale, and container escape write ups almost always start there.
Fix: Use it as a bisection tool, then find the one thing you needed, nearly always a single capability ( for debuggers, NET ADMIN for network tooling) or a single device. Add that. Delete the flag.

Coming from Windows.

You have every one of these concepts already. They are shaped differently, and one of the mappings is much closer than you would guess.

SIDs vs integer uids. Windows identifies principals with a SID, globally unique, carrying its issuing authority in the value itself. Two machines will never accidentally issue the same user SID. Linux uses a small integer, unique only within one, and uid 1000 on your laptop is a completely different person from uid 1000 in your container image, and the kernel cannot tell. That collision is not a bug being tolerated; it is the direct cause of the volume permission problem, and the reason matters. Windows made identity global. Linux made it local and cheap, then had to bolt on user namespaces to map between realms.

ACLs vs mode bits. NTFS gives every object a DACL, an ordered list of ACEs, each granting or denying one of 14 fine grained rights (FILE WRITE DATA and FILE APPEND DATA are separate rights) to any SID, with inheritance flags. Plus a SACL for auditing, which Linux has no per object equivalent to at all. Linux's classic mode bits give you three rights (rwx) for three principals (owner, group, other): nine bits. Windows is vastly more expressive per object; Linux is coarser but far more composable, nine bits are trivially readable at a glance, cheap to check, and easy to script over. POSIX ACLs (setfacl/getfacl) close some of the gap and are what you reach for when three principals genuinely is not enough. Note also that Windows evaluates deny ACEs before allow ACEs; Linux mode bits have no concept of an explicit deny, which is exactly why the "owner has fewer permissions than other" case is a Linux curiosity that surprises people.

UAC token elevation vs setuid. Both solve "an ordinary user needs to do a privileged thing." UAC splits your logon into two tokens, filtered and elevated, and elevating swaps which one your new process runs with, gated by a consent prompt on the secure desktop. Setuid instead attaches privilege to the binary: exec it and your euid becomes the file owner's, no prompt, no user interaction. UAC's trust anchor is the human clicking yes; setuid's trust anchor is the binary policing itself. That is why setuid has a long CVE history and why the modern direction is capabilities instead.

Administrator vs root. Closer than people say, in that both are conventionally all powerful. But the Windows Administrator token is explicitly a list of privileges you can enumerate, while root was historically a single magic integer the kernel special cased. Windows had the decomposed model first.

And here is the one that should land: Windows privileges are Linux capabilities. SeDebugPrivilege is CAP SYS PTRACE, attach to and read any process. SeBackupPrivilege / SeRestorePrivilege are CAP DAC OVERRIDE / CAP DAC READ SEARCH, bypass the ACL/mode check entirely for backup purposes. SeTakeOwnershipPrivilege is CAP CHOWN. SeLoadDriverPrivilege is CAP SYS MODULE. SeImpersonatePrivilege is roughly CAP SETUID. The design is the same design: shatter the superuser into named, individually grantable powers so a service can hold exactly the one it needs. Even the failure mode is shared, just as SeDebugPrivilege or SeImpersonatePrivilege is a well known Windows privilege escalation stepping stone, CAP SYS ADMIN and CAP SYS PTRACE are container escape primitives. and are the same command.

CAP SYS ADMIN deserves its own note, because it has no clean Windows analogue: it is a junk drawer. Mount, pivot root, namespace creation, quota control, and dozens of unrelated operations all landed behind it because nobody wanted to define a new capability each time. Granting it is close enough to granting root that the kernel's own documentation advises avoiding it wherever possible. If a tool asks for CAP SYS ADMIN, treat that as "this wants root" and price it accordingly.

One thing with no Windows analogue: SELinux/AppArmor. Windows has no widely deployed mandatory access control layer that runs orthogonally after the DACL check and can veto it. (Mandatory Integrity Control is the nearest cousin and is far narrower.) So the "the permissions are obviously correct and it is still denied" experience is genuinely new to you. It is gate 3. Reach for getenforce before you reach for confusion.

Terms used.
uid / gid, Integers identifying a user and group to the kernel. The kernel compares only these. Names are userspace decoration.
real / effective / saved uid, Who launched the process / who the kernel checks against / a parked value allowing privilege to be dropped and regained.
setuid bit, Mode bit making a binary run with its owner's euid rather than the caller's. The historical mechanism behind sudo, and a persistent source of vulnerabilities. Contrast setgid on a directory, which causes files created inside to inherit the directory's group rather than the creator's primary group. The correct answer to shared write, and the thing is failing to do.
capability, One of 40 discrete slices of former root power, individually grantable to a process or attached to a file. A file capability is one stored in the security.capability xattr on an inode and applied at execve; set with setcap, read with getcap.
permitted / effective / inheritable / bounding / ambient, The five capability sets: the ceiling / the live set / the exec survivors that need the file's cooperation / the one way ceiling on what exec may add / the exec survivors that do not need file caps.
DAC vs MAC / LSM, Discretionary Access Control is the classic uid/gid/mode bit check ("discretionary" because the owner decides). Mandatory Access Control, via a Linux Security Module (SELinux, AppArmor), is a second label based check ANDed with DAC and set by policy rather than by the file's owner.
AVC denial, SELinux's "Access Vector Cache" denial record. The audit log entry explaining a refusal your application only saw as EACCES. Find with.
no new privs, A one way, inherited process flag promising that execve will never grant privileges you lacked. Disables setuid and file caps. Required for unprivileged seccomp.
seccomp bpf, Per syscall filtering by number and argument. Docker applies a default profile blocking 44 of 300+ syscalls to every container.
user namespace /, A uid/gid translation layer (uid 0 inside can be uid 1000 outside) and the per user host uid ranges it may map into. The mechanism behind rootless containers, and why their files land on the host owned by uid 100999. Mechanics in L09.
PAM, Pluggable Authentication Modules. The stack deciding how authentication happens for sudo, login, and sshd.

Going deeper.

Immediately relevant.
capabilities(7), The authoritative list of all 40 capabilities and the exact execve transformation formula. Read the "Transformation of capabilities during execve" section when a capability mysteriously disappears.
credentials(7), How real/effective/saved uids and supplementary groups actually work; the precise rules for when each may change. Pairs with namei(1), which resolves a whole path and shows mode bits at every level, where the denial usually is.
no new privs kernel doc, Two pages, and it explains exactly why unprivileged seccomp requires the flag.
Docker seccomp profile, What the default profile blocks and how to write a narrower one instead of reaching for unconfined.
setcap(8) and capsh(1), The two tools from the artifact. and are your capability debuggers.

Variations worth building.
Repeat the artifact with instead of the capability, and diff the getpcaps output. Same outcome, zero privilege. See ip unprivileged port start for the semantics, and note it is per network namespace.
Reproduce the volume permission bug deliberately. Then fix it three ways, host chown, and rootless, and inspect after each. Nothing teaches the uid mapping model faster.
Take a real service you run, start it with, and add capabilities back one at a time until it works. The list you end up with is almost always shorter than you expected, and that exercise is the whole practice. Then write a 20 line libseccomp filter that blocks execve and try to spawn a shell from the process, that is gate 4 closing.

Further reading.
Rootless Docker, The setup and, more usefully, the honest list of its limitations before you adopt it.
Kubernetes securityContext, Where runAsNonRoot, allowPrivilegeEscalation, capabilities.drop, and readOnlyRootFilesystem actually live. See also.
user namespaces(7), The full uid mapping mechanics. Skim now for the model; L09 covers it properly.
Containers and low ports, Rory McCune on why binding:80 in a container works without the capability, which is the sysctl detail nearly every tutorial gets wrong.
Binding to low ports as non root, The practical Docker/Kubernetes comparison of the capability route versus the sysctl route.

Bridge to L06.

You now know how the kernel decides whether your process may touch a resource. L06 asks what happens once it does: memory. Virtual memory and why every process believes it owns the whole address space; the page cache and why your "RAM is full" panic is usually wrong; swap and why disabling it does not do what you think; and the OOM killer, the kernel's own permission decision, made against your process, at the worst possible moment. The container connection is direct: a memory cgroup limit is the reason your Node process dies at exactly 512MB with no stack trace, and the reason says OOMKilled while your APM shows plenty of headroom.


Part 9. Memory Page Cache And The Oom Killer.

Memory: Virtual Memory, Page Cache, and the OOM Killer.
Linux promises memory it does not have: every allocation succeeds on credit, and when the bill comes due the kernel picks a process and kills it.

Tier: Intermediate Lesson handle: Take a container that exits 137 with no application logs and prove, from dmesg and the cgroup's memory.events, exactly what was killed and why.

Intuition.

Think of a bank that hands out account balances on request. You ask for a $10 billion balance, the teller says yes, writes the number in your passbook, and waves you out. She has not moved a cent. The passbook is a promise, not money. Only when you try to withdraw, a hundred dollars at a time, does the bank go find real cash. This works because almost nobody withdraws their whole balance, so the bank can promise far more than it holds.

That is malloc. When your process asks for a gigabyte, the kernel updates a map, "you may use these addresses", and returns a pointer. No physical memory changed hands. The first time you write to one of those addresses, the CPU faults, the kernel finds a free physical page, wires it into your address space, and lets the write proceed. Allocation is a promise; touching is a withdrawal. A C program can malloc more RAM than the machine has and look fine right up until it doesn't.

Now the problem. The bank promised more than it holds, and one day enough customers show up at once. A real bank would fail your withdrawal and hand you an error. The kernel cannot. Your withdrawal is a memory write, a mov instruction, and there is no way to return an error code from mov. The instruction must complete or the process must die. So the kernel does the only thing left: it looks around the room, picks somebody, and shoots them. The OOM killer exists as the direct, unavoidable consequence of having said "yes" earlier.

Meanwhile the bank lends out the idle cash. Every file you read gets kept in RAM in case you read it again, the page cache. This is why on a healthy box looks alarming: almost nothing is "free," because free memory is memory doing nothing, and the kernel considers that waste. Nearly all of it is cache, and cache is instantly reclaimable. The number that matters is available, not free. Most Linux memory panics are somebody reading the wrong column.

Here is where the model breaks in a container. A container is not a VM, it is a set of accounting rules applied to ordinary host processes, and your cgroup counts your page cache against your limit. So a process that reads a large file, touching nothing but the kernel's own cache, walks memory.current up to memory.max and gets killed. Not for allocating. For reading. And because the cgroup OOM killer usually finds PID 1, your app, the container dies with exit 137 and writes nothing to its own logs: no exception, no stack, no chance. Just a SIGKILL from outside. That symptom is the most common production memory incident you will meet, and the rest of this lesson is about reading the evidence it leaves.

What's actually happening.

Every process gets its own fictional universe.

A process does not see physical RAM. It sees a virtual address space, on x86 64, 128 TiB of user addresses that are its own private fiction. Two processes can both hold a valid pointer to pointing at entirely different physical bytes. The mapping is per process.

Each line of is one VMA (virtual memory area), a contiguous run of addresses with one set of permissions and one backing. gives you the same thing summed: Rss, Pss.

Note what the layout tells you: is and file backed by your binary, so it lives in the page cache, and every copy of your process shares those exact physical pages. Heap and anonymous mmap regions are backed by nothing until touched.

Virtual becomes physical, and where the page cache lives.

The MMU translates every access using page tables the kernel builds, a 4 or 5 level radix tree on x86 64, rooted in CR3, reloaded on context switch. Translations cache in the TLB; a miss costs a page table walk, in hardware, invisible to you. What is visible is what happens when there is no valid translation: a page fault, a hardware trap into the kernel.

That asymmetry is the whole game. Anonymous pages (heap, stack, MAP ANONYMOUS) have nowhere to go except swap. File backed pages can always be dropped, because disk holds the authoritative copy. With swap off, anonymous memory is unreclaimable, and pressure has exactly one release valve: killing something.

Minor faults, major faults, and thrashing.

A minor fault means the page is in RAM but not in your page table, first touch of a fresh anonymous page, or mapping a file already cached. Microseconds; thousands per second is normal. A major fault means the page is not in RAM at all: the kernel does disk I/O and your thread blocks. Milliseconds, four orders of magnitude worse. That is a read from swap, or a first read of an uncached file.

A steady stream of major faults after warmup means thrashing: the working set no longer fits, so pages get evicted and immediately faulted back. Throughput collapses while CPU looks idle, because everyone is blocked on I/O. High minor faults are a non event; major faults per second is what tells you.

Demand paging and overcommit, why the OOM killer must exist.

Large malloc calls, which creates a VMA and returns. No physical pages. This is demand paging. Small allocations come from the heap via brk/sbrk; glibc's M MMAP THRESHOLD is 128 KiB, above which it goes straight to mmap.

Mode 0, the default nearly everywhere, means malloc essentially never returns NULL. Your careful is dead code. That is the trade: lazy allocation, cheap fork, and sparse arrays for free; the price is that failure cannot be delivered at allocation time, so it arrives later, by SIGKILL, to a process the kernel chooses. Only mode 2 gives honest allocation failures, and almost nobody runs it, because it makes fork heavy and sparse workloads fail constantly.

VIRT vs RES vs SHR, and why you must not sum RSS.

VIRT is total virtual address space mapped, untouched allocations, every shared library, file mappings never read. Essentially meaningless; the Go runtime reserves huge VIRT by design. RES/RSS is the resident set: physical pages in this process's page tables, closer to real but counting every shared page at full weight. SHR is the shareable portion of RSS. Three Node processes at 300 MB RSS each are not using 900 MB. They each map the same 40 MB of libc, V8, and binary pages, and each RSS counts all of it. Sum RSS across a tree and you overcount, sometimes wildly. Use PSS, proportional set size, which divides each shared page by its sharer count, and is therefore summable:

Private Dirty is the other honest number: pages only this process has, which cannot be dropped. That is what a real leak grows.

Free memory is wasted memory.

free is 412 MiB and people file a ticket. Do not. That 25 GiB of is page cache the kernel holds because holding it is free and dropping it takes microseconds. available is the only column that matters, the kernel's estimate of what a new workload could get without swapping, roughly free plus reclaimable cache. 24 GiB available is a healthy box. In, AnonPages is the part that cannot be reclaimed without swap. The container twist: a cgroup's memory.current includes its page cache. Reading a 2 GiB file in a 512 MiB container drives it toward the limit. The kernel will normally reclaim that clean cache instead of killing you, but if you also hold anonymous memory near the limit, reclaim runs out of easy targets and the OOM killer fires. Your container dies while "just reading files."

The OOM killer: global vs cgroup.

Two different killers; confusing them costs hours. The global OOM killer fires when the whole machine is out of memory and reclaim failed. The kernel scores every process, roughly proportional to RSS+swap as a fraction of total, adjusted by oom score adj ( is the resulting 0, 1000 rank; oom score adj is your ±1000 thumb on the scale). It is rare on a healthy node, and it usually kills something other than the process at fault, because it targets the biggest, not the guiltiest.

The cgroup OOM killer fires when your cgroup hit memory.max, in cgroup reclaim failed, and the kernel kills a process inside that cgroup only. The host is fine; nothing else notices. In a container the cgroup limit is hit long before the host runs out, so this is the one you will meet, and since a container often has exactly one real process, the victim is PID 1. PID 1 dies to SIGKILL becomes container exits 137 (128 + 9) becomes the orchestrator restarts it becomes your logs contain nothing, because SIGKILL is not catchable and nothing unwound.

Cgroup mechanics, hierarchy, controllers, delegation, enforcement, are L09's subject; here you use them as instruments. For where to set limits, see (././docker/ index.md) and (././kubernetes/ index.md).

memory.max vs memory.high, and PSI.

memory.max is the hard limit, what and a Kubernetes memory limit set. Breach it and the kernel reclaims; if reclaim cannot keep up, it kills. memory.high is the underused good idea: breach it and processes are throttled and put under heavy reclaim pressure, the OOM killer is never invoked. The workload goes slow instead of dying, giving monitoring, an autoscaler, or on call a window to react. Set memory.high below memory.max and you convert a hard kill into an observable slowdown with a hard backstop. In memory.events, oom kill counts processes killed by any OOM killer in this cgroup, the cleanest post mortem signal there is. PSI (pressure stall information) is the modern "am I in trouble" signal, at globally and memory.pressure per cgroup:

some is the share of time at least one task was stalled on memory; full is the share where every non idle task was stalled, that is thrashing, with wasted CPU cycles. Load average tells you nothing about memory. climbing above zero tells you precisely that you are about to have a bad time, minutes before the kill. Alert on it.

Swap and swappiness.

Swap lets anonymous pages be evicted to disk. Without it, anon memory is pinned and pressure has one outlet: the killer.

Swap is not evil; thrashing is evil, and swap makes thrashing possible where it wasn't. zswap is the good middle: a compressed RAM cache in front of the swap device, so cold pages get compressed rather than written to disk, and only the genuinely cold spill. Kubernetes historically required swap off, the kubelet refuses to start on a swap enabled node, because swap makes limits and QoS unpredictable. This changed. NodeSwap went GA in Kubernetes v1.34, but read the defaults: swap is still disabled for workloads by default, the kubelet still won't start on a swap node unless you set, LimitedSwap requires cgroup v2, and even then only Burstable QoS, non high priority pods may swap, with their allowance derived from their memory request. The capability is stable; your cluster almost certainly still has swap off.

Runtimes reading the wrong number.

inside a container shows the host's memory, it is not namespaced. So free, in Node, and anything else naively reading it sees 128 GiB while your limit is 512 MiB. A runtime sizing its heap from that will grow past the cgroup limit and be killed. Modern runtimes are cgroup aware, and you should know exactly how:
Node.js has been container aware since v12; it reads the cgroup limit (memory.max on v2) and sizes V8's old space at roughly 50% of the container limit, plateauing near 2 GB (1 Gi becomes 520 Mi heap; 4 Gi becomes 2080 Mi; 8 Gi becomes still 2080 Mi). Node 24 adds. Caveats that bite: older Node bundled a libuv without cgroup v2 support and read host memory instead (nodejsnumber 47259), a real trap on pinned old images; reports the host in every version; and V8 heap is not RSS, Buffers, worker threads, and native addons live outside old space.NET Core 3.0+ sets GCHeapHardLimit to max(20 MB, 75% of the container limit) and throws a clean OutOfMemoryException rather than being killed, provided nothing else eats the other 25%. Tunable via GCHeapHardLimitPercent.

The classic incident is now usually self inflicted. Limit 512 Mi, someone sets "to use the whole container," V8 now believes it may fill the entire limit, and RSS = heap + Buffers + native + stacks blows past it. The kernel kills PID 1 before V8 hits its own ceiling, so you get exit 137 instead of the clean you expected. Leave headroom: heap ≈ 70, 75% of the limit, less with heavy Buffer use.

RSS growth that is not a leak.

glibc malloc creates a per thread arena when it detects mutex contention, up to 8 no CPU cores by default. Each arena is its own region that grows and is not returned to the OS when a thread exits, it is marked free and retained. A 64 core box plus a thread pool plus a fragmenting workload gives sawtooth then plateau RSS that looks exactly like a leak. trades allocator contention for RSS predictability; can return freed but retained memory, but only when fragmentation permits. musl (Alpine) has a simpler allocator, far less arena bloat, nothing like malloc trim to lean on, and materially worse multithreaded allocation throughput, Alpine "using less memory" and "being mysteriously slower under thread pressure" are the same fact. The test for a real leak is Private Dirty growing monotonically across load cycles, not RSS.

The workflow (copy this).

The box or container is OOMing. Run these in order; stop when the evidence is conclusive.
Read the right column., ignore free, look at available. If available is healthy, the host is not your problem and you are chasing a cgroup limit. Go to step 3.
Ask the kernel whether it killed anyone., ground truth, and gives wall clock timestamps to correlate with the incident. Nothing here means nothing was OOM killed; look for a segfault or a clean exit instead.
Check the cgroup's own counters. Inside the container:

From the host, or becomes.
Find who actually holds the memory, with PSS, not RSS:

Then on the winner, the unreclaimable part.
Check pressure, not load. (or the cgroup's memory.pressure). above 5 means you are thrashing right now; trending up means you are heading there. Load average will not tell you this.
Confirm thrashing with major faults. twice, ten seconds apart. Rising maj flt after warmup = the working set does not fit. Rising min flt alone = normal.
Separate cache from anon. If file dominates, your "memory problem" is page cache and the limit is too tight for your I/O pattern, raise it, or use. If anon dominates, it is your heap and you have a real allocation problem.
Install the early warning valve. Set memory.high to 80% of memory.max so the next occurrence throttles and shows up in memory.events high before it kills anything.

Produce the artifact.

A program that allocates and touches memory, run under a hard cgroup limit, so you can watch every signal fire. eat.c allocates 10 MiB at a time and writes to every page, touching is the point; without the write, nothing is charged:

Run it under a 100 MiB hard limit:

Note what did not happen: malloc never returned NULL. The program was never told anything. It was executing memset and ceased to exist. Collect the evidence:

Then prove memory.high changes the outcome:

It crawls past 60 MiB, throttled, heavily reclaimed, memory.events high climbing, instead of dying at the wall. It still eventually dies at 100 MiB (this program is unreclaimable by construction), but a real workload with reclaimable pages would slow down and survive, and your alert would fire on high long before oom kill.

Step by step trace.

Dissecting that dmesg line field by field, because this is the artifact you paste into an incident channel, the decisive words. Cgroup killer, not global. The host had memory to spare; your limit was the binding constraint. Had it read with no prefix, the whole machine was exhausted and you would be investigating the node, not the app., the victim's PID and comm. In a container this is very often PID 1 as seen inside the namespace (dmesg prints the host PID). If the name surprises you, you expected the memory hog and got something else, that is the global killer's signature, choosing the biggest rather than the guiltiest., virtual size. Cosmetic. Do not reason from it., the page tables themselves cost memory, and are charged to you., the number that mattered. 97.8 MiB of anonymous, unreclaimable, un swappable (we set ) pages against a 100 MiB limit. With swap, these would have been paged out and the process would have limped on., file backed resident: the binary's, libc. Tiny, and reclaimable, which is why the kernel dropped it and still could not get enough., shared memory / tmpfs. Worth checking in real incidents: a write is charged to your cgroup and is not reclaimable like ordinary page cache. Silent killer for anyone using tmpfs for scratch., the victim's thumb on scale value. Default. If you see here, something the orchestrator marked near exempt died anyway, which is a much more serious finding.

Above these lines the kernel also dumps a task table with every candidate's rss, pgtables bytes, and oom score adj. When the victim looks wrong, that table shows the kernel's actual scoring and usually reveals the real hog one row up.

The kill sequence end to end: memset writes an untouched page becomes MMU finds no translation becomes page fault becomes kernel tries to charge one page to the cgroup becomes memory.current would exceed memory.max becomes in cgroup reclaim runs (memory.events max increments) becomes nothing reclaimable left, since anon with no swap has nowhere to go becomes cgroup OOM killer scores the cgroup's tasks becomes SIGKILL becomes oom kill increments becomes PID 1 dies becomes container exits 137 = 128 + 9. No handler ran. No log line was written. Nothing in your application could have caught this.

Pitfalls.

1. Exit 137 and empty application logs

Symptom: Container dies and restarts on a loop. Logs end mid normal operation with no error, no stack, no shutdown message. Exit code 137.

What happens: SIGKILL from the cgroup OOM killer. SIGKILL cannot be caught, blocked, or handled, no, no finally, no flush. 137 = 128 + 9 is the shell's encoding of "died to signal 9."

Fix: Treat 137 as a kernel event, not an app event., becomes, cgroup memory.events oom kill. Confirm before reading a line of application code.

2. Page cache counted against the container limit

Symptom: A container that mostly reads files, log shipper, backup job, static file server, gets OOM killed. Its heap profile is flat and tiny.

What happens: memory.current includes page cache. Reading a 5 GiB file in a 512 MiB container drives usage to the ceiling. The kernel usually reclaims that clean cache rather than killing, but combine it with anonymous memory near the limit and reclaim runs out of easy targets.

Fix, if file dominates, this is cache, not a leak. Raise the limit to fit the I/O pattern, or use / O DIRECT for streaming reads you will never re read.

3. The runtime reads host memory, not your limit

Symptom: Node in a 512 Mi pod reports = 128 GiB. Or a pinned old image OOM kills at defaults that work fine on newer tags.

What happens: is not namespaced, inside a container it shows the host. Modern Node reads the cgroup limit for heap sizing, but older builds shipped a libuv without cgroup v2 support and fell back to host memory (nodejsnumber 47259). reports the host in every version.

Fix: Never size anything from or free inside a container; read. Keep runtimes current. Set heap explicitly rather than trusting inference on old images.

4. Summing RSS and panicking

Symptom: "Our 8 workers use 300 MB each, 2.4 GB, we are about to blow the limit." The container's actual memory.current is 700 MB.

What happens: RSS counts every shared page at full weight in every process. Eight forked workers share one copy of libc, the runtime, and copy on write parent pages. You counted them eight times.

Fix: Sum PSS from, which divides shared pages by sharer count and is additive. Cross check against the cgroup's memory.current, the number the kernel actually enforces.

5. Assuming a failed allocation will be reported

Symptom: Your / path has never executed in production, yet you keep getting killed.

What happens: means the kernel says yes to nearly everything. Failure is not delivered at malloc, it arrives later, by SIGKILL, to a process the kernel picks, possibly not yours.

Fix: Stop designing for graceful allocation failure on Linux; it does not arrive. Design for being killed: idempotent work, checkpoints, fast restarts. Use a cgroup limit plus memory.high as the real backpressure. Runtimes with their own hard heap limit (.NET's GCHeapHardLimit, V8's old space cap) can give a catchable error, but only if the runtime limit sits below the cgroup limit with headroom.

6. Swap off means no grace period

Symptom: Memory looks fine, then the process is gone with zero warning. No slow degradation, no chance to alert.

What happens: With swap off, anonymous pages are unreclaimable. The kernel's only options are "reclaim page cache" and "kill." Once cache is drained it goes from healthy to dead with no intermediate state. Kubernetes nodes are still this way by default, NodeSwap is GA as of v1.34, but the default is NoSwap and the kubelet still refuses to start on a swap node without.

Fix: Do not fix this by casually enabling swap on a k8s node. Get your grace period from memory.high (throttle before kill) and PSI alerting on memory.pressure, both give the warning window swap used to provide, without the thrashing.

7. Allocator arena growth mistaken for a leak

Symptom: RSS climbs over hours and plateaus. Heap profiler shows flat live object counts. Restarting "fixes" it. Worse on high core hosts.

What happens: glibc malloc spawns up to 8 no CPU cores arenas under thread contention, each an independent region. Freed memory returns to its arena, not to the OS; arenas of exited threads are retained, not unmapped.

Fix: Confirm with Private Dirty in smaps rollup, a true leak grows it monotonically across load cycles; arena bloat plateaus. Then (or 4), or at idle, or switch to jemalloc/tcmalloc. musl/Alpine has far less arena bloat but materially worse multithreaded allocation throughput, that is the trade, not a free win.

8. Setting memory.max without memory.high

Symptom: Every memory incident is a hard kill. You learn about it from the restart count, never in advance.

What happens: and a Kubernetes memory limit set only memory.max. That is a cliff: fine, fine, fine, dead. Nothing observes the approach.

Fix: Set memory.high to 80% of memory.max (, systemd, or write the file directly). Breaching high throttles and reclaims and never invokes the OOM killer, converting a cliff into a slope. Alert on memory.events high incrementing and on PSI, both fire minutes before oom kill would.

Coming from Windows.

The headline: Windows reserves, then refuses. Linux promises, then executes.

Windows tracks commit charge, a global budget equal to physical RAM plus the pagefile. Every private allocation is charged against it at allocation time. When the commit limit is reached, VirtualAlloc returns NULL, new throws bad alloc, C throws OutOfMemoryException. The allocation fails, in your code, on your thread, at the point of the call, and you can catch it and do something reasonable. This is why Windows has no OOM killer and does not need one: it never made a promise it could not keep. The cost is that Windows must reserve pagefile space it will probably never use, which is why "Windows needs a pagefile even with 64 GB of RAM" is true. The pagefile is backing for commit, not just for paging.

Linux inverted the trade. It says yes to everything, gets lazy allocation and cheap fork in exchange, and pays by having to kill somebody later. is essentially Windows' model, strict commit accounting, honest malloc failures, and almost nobody runs it, because it breaks the fork heavy and sparse workloads that depend on the lie. Near equivalents worth naming, because the mapping is mostly sound:
Working set ≈ RSS. Both mean "physical pages this process currently has resident." Windows' working set trimmer actively shrinks it under pressure; Linux reclaim does the analogous job less visibly.
Standby list ≈ page cache. Both are cached file pages held speculatively and reclaimable on demand. Task Manager's "Cached" and Linux's are the same idea, and both alarm people for the same wrong reason. Task Manager shows "Available" prominently, exactly the number 's available column gives you, and exactly the one people ignore on Linux.
Task Manager's "Memory" column is working set, closest to top's RES, with the same shared page double counting problem. "Commit size" has no clean Linux equivalent; VIRT is nearest and far less meaningful, because Linux VIRT includes address space never committed to anything.
Private Bytes ≈ Private Dirty in smaps rollup, the honest leak metric on both platforms. And Job Objects with JOB OBJECT LIMIT JOB MEMORY are the closest thing to a cgroup memory limit, true to form, they make the allocation fail inside the job rather than killing the process.

The concrete consequence: your.NET service on Windows logged OutOfMemoryException with a full stack trace. The same service in a Linux container logs nothing and exits 137. Same code, same bug, and the entire diagnostic surface you relied on is gone. That surface now lives in dmesg and memory.events, outside the container, on the host. Not a regression in your app, a different memory contract.

Terms used.

Virtual address space, the private, per process fiction of memory addresses; 128 TiB of user space on x86 64, mapped to physical frames by page tables the MMU walks.

Page fault, a trap when a virtual address has no valid translation. Minor = in RAM, just not mapped to you (microseconds, normal). Major = requires disk I/O and blocks the thread (milliseconds; the rate is the thrashing signal).

Demand paging / overcommit, physical pages supplied on first touch, not at allocation; the kernel promises more than it can back. vm.overcommit memory: 0 = heuristic (default, malloc never fails), 1 = always, 2 = strict accounting with honest failures.

RSS vs PSS, resident set size counts every shared page at full weight and is not summable across processes; proportional set size divides shared pages by their sharer count and therefore is. Both in.

Anonymous memory, heap, stack, MAP ANONYMOUS. Backed by nothing but swap. Unreclaimable when swap is off, which is what makes the OOM killer necessary.

Page cache, file backed pages held in RAM. Always droppable (clean) or writable back then droppable (dirty). Counted against a cgroup's memory.current. MemAvailable (≈ free + reclaimable cache) is the kernel's estimate of what a new workload could get without swapping, the only column in worth reading.

oom score / oom score adj, the global OOM killer's victim ranking (0, 1000) and your ±1000 adjustment. Irrelevant to which cgroup gets hit; relevant to who dies inside it.

Cgroup OOM killer, kills a process inside a cgroup that breached memory.max while the host is perfectly healthy. The one you meet in production; usually kills PID 1 becomes exit 137.

memory.max / memory.high, hard ceiling (breach becomes reclaim becomes OOM kill) vs soft ceiling (breach becomes throttle + heavy reclaim, never OOM). Setting only max gives you a cliff.

PSI, pressure stall information at. some = at least one task stalled; full = all non idle tasks stalled, i.e. thrashing. The signal load average cannot give you.

malloc arena, a per thread allocation region glibc creates under contention, up to 8 no cores, retained after thread exit. Plateauing RSS growth that is not a leak. Cap with MALLOC ARENA MAX.

Going deeper.

Immediately relevant.
cgroup v2 memory controller (kernel docs), authoritative on memory.max, memory.high, memory.events, memory.stat; read the Memory Interface Files section and you own this topic.
PSI, Pressure Stall Information, how some and full are computed, and how to set poll based triggers that fire before a kill rather than after.
Overcommit accounting, the three vm.overcommit memory modes in the kernel's own words, plus CommitLimit / Committed AS.
proc(5) man page, field by field reference for, smaps rollup, status, stat. The lookup you reach for mid incident.

Variations worth building.
Rerun eat.c with and watch maj flt climb and PSI full spike while the process survives, swap converts a kill into thrashing. Decide which you prefer.
Change memset to malloc alone with no touch and let it run past your limit. It never dies, overcommit proved in one edit. Then write a 2 GiB file, read it inside a 256 MiB container, and watch memory.stat's file counter track memory.current to the ceiling; add and watch it flatten.
Fork 8 copies of a 200 MB process. Sum RSS (≈1.6 GB), sum PSS (far less), compare both to memory.current. Learn which one lied. Then run a threaded allocator benchmark on vs, and again with, charting RSS against throughput.

Further reading.
Node.js 20+ memory management in containers (Red Hat), the actual default heap vs container size table, and why heap is not RSS.NET garbage collector config settings (Microsoft Learn), GCHeapHardLimit, GCHeapHardLimitPercent, and the 75% of limit default that makes.NET fail more honestly than most runtimes in a container.
Kubernetes swap memory management, current GA era behavior: NoSwap default, failSwapOn, LimitedSwap and its QoS restrictions.
Tuning Linux swap for Kubernetes: a deep dive, swappiness, zswap, and the pressure vs predictability trade at node scale.
Wrong memory ceiling in cgroup v2 (nodejsnumber 47259), the libuv gap that made older Node read host memory inside a v2 container. Read it if you run pinned base images.
mallopt(3), M ARENA MAX, M MMAP THRESHOLD, M TRIM THRESHOLD, and their env var equivalents; pair it with kernel memory management concepts for the conceptual tour of reclaim and the OOM killer.

Bridge to L07.

You can now explain why a process dies without a word, and read the kernel's account of it. L07 turns to the other resource your container shares with the host and mostly does not control: the network. Sockets as file descriptors, the "everything is a file" idea paying off again, ports and who may bind them, ss as the tool that replaced netstat, connection states and what a pile of TIME WAIT or CLOSE WAIT actually tells you, and the full DNS resolution path: becomes becomes becomes the resolver, plus why DNS inside a container resolves through a path you did not configure and why that is where so many "it works on my machine" incidents actually live.


Part 10. Networking Sockets Ports And Dns.

Networking: Sockets, Ports, and DNS.
The network is a file descriptor and a name lookup, and both lie to you differently: most production network bugs are not TCP bugs, they are queue bugs and resolver bugs wearing a TCP costume.

Tier: Advanced Lesson handle: Force a TCP accept queue overflow on purpose, watch Recv Q climb and TcpExtListenOverflows increment, and explain why the client saw a timeout instead of a refusal.

Intuition.

Think of a listening service as a nightclub with one bouncer and a rope line. There are two distinct waiting areas, and almost everyone thinks there is one. The first is the sidewalk: people who walked up and said "I'd like to come in" but haven't been checked. The kernel calls this the SYN queue, half finished handshakes. The second is the space just inside the rope: people fully verified, wristbanded, waiting for a host to walk them to a table. That is the accept queue. The kernel completed their handshake entirely on its own, without your application being involved at all.

Here is the part that matters. Your application is the host who walks people to tables. Every time your code calls accept, you take one person out of the second area. The kernel filled that area while your code was busy parsing JSON, waiting on Postgres, or running a GC pause. The handshake and your accept loop are decoupled, the kernel will happily complete handshakes for connections your app has not looked at and may not look at for seconds.

So what happens when the inside the rope area fills up because your host is slow? The intuitive answer is "the bouncer turns people away." That is wrong, and the wrongness is the whole lesson. By default the kernel does something quieter: it drops the customer's final "yes, I'm coming in" acknowledgment on the floor and pretends it never arrived. The customer stands there believing they are inside, from their point of view the handshake completed. They start talking. Nobody answers. Eventually they leave and report "the club never responded," not "the club turned me away."

That asymmetry is the most useful diagnostic instinct here. Refused is loud. Overloaded is silent. Connection refused means nothing was listening and the kernel sent an RST immediately, fast, honest, unambiguous. A timeout means somebody accepted the packet and then nothing happened: a firewall swallowed it, a route black holed it, or a queue silently ate it. When dashboards show "random client timeouts under load" with no server side errors and a service that looks healthy, you are almost certainly looking at a full accept queue. Your application cannot log an error for a connection it was never handed.

The second half is names. Before any of that runs, something turned api.internal into an address, and that path, getaddrinfo becomes nsswitch becomes hosts becomes DNS becomes resolv.conf becomes some resolver, is where the maddening bugs live. It has more branches than the TCP path, it differs by libc and by runtime, and the tool you reach for (dig) deliberately skips most of it. "It works with dig but not from my app" is not a paradox. It is dig telling you about a road your application never drives on.

What's actually happening.

A socket is an fd, and that is the entire point.

Everything from L03 applies unamended. socket returns the lowest free file descriptor, indexing the same per process fd table as an open file. read, write, close, dup2, fcntl, and O NONBLOCK all work on it. It survives fork and execve unless FD CLOEXEC is set.

That uniformity is why bash can, why nc is a plumbing tool, and why systemd can bind a port and hand your process the ready made fd. Windows does not do this, see below.

The server path is socket becomes bind (claim addr:port) becomes listen (fd becomes passive, two queues appear) becomes accept (a new fd per connection); the client path is socket becomes connect. The listening fd never carries data, which is why (listeners) and (connections) show different objects.

The two queues behind listen.

creates two separate kernel structures:

Read that failure path twice. The client's TCP considers the connection open the moment it sends its ACK, there is nothing to confirm. So it sends its HTTP request into a connection the server never completed. The server retransmits SYN ACKs, the client re ACKs, nothing progresses. The symptom is a hung request with zero server side evidence.

A common retelling says the server "drops the SYN ACK." It does not, it drops the client's final ACK. The distinction matters in a packet capture: you will see repeated SYN ACKs from the server, which looks like the server is the one being ignored.

Refused is loud, overloaded is silent, the client never learns the accept queue was full.

somaxconn versus the backlog argument.

The effective accept queue is. The smaller wins, silently.

Both halves fail independently. Ask for with and you get 128, no warning. Raise somaxconn to 65535 while your framework hardcodes and you get 128, no warning. Fix whichever is smaller, and you cannot know which without measuring. Node's defaults to 511; Kestrel to 512; Go's net.Listen does not expose a backlog and passes somaxconn. Sysctls are namespaced, so a container has its own somaxconn and does not inherit host tuning: raising it on the node does nothing for the pod.

Observing both queues.

/ mean different things per socket state, the most under known detail in ss:

Nonzero on a LISTEN socket means your app is not calling accept fast enough; at or above means you are overflowing right now.

ss is the tool. netstat (net tools) has been deprecated for over a decade, is absent from most modern base images, and line parses in O(n); ss uses the sock diag netlink interface. Likewise / replace ifconfig / route.

Addresses versus interfaces, and the 127.0.0.1 container trap.

bind does not pick a "port to listen on." It picks an address plus port, and the address selects which interfaces can match. is loopback only, packets from outside the machine (or outside the netns) can never match. is every IPv4 address on every interface. is every IPv6 address, and with (default) also accepts IPv4 mapped traffic.

A container has its own network namespace and its own loopback. Its is not the host's, different interfaces in different namespaces sharing a number. So a service on inside a container is reachable from that container and nowhere else. faithfully forwards to the container's eth0, where nothing is listening: connection refused.

This is the most common "my container doesn't work" cause. Many frameworks default to localhost for dev safety: Rails, Flask's dev server, and (bind ). Bind and let the namespace boundary be your isolation, that is what a netns is. The mechanics of how the namespace, veth pair, and bridge move that packet belong to L09; see also Docker and Kubernetes for their networking models.

Ephemeral ports and exhaustion.

Outbound connect without an explicit bind draws a source port from the ephemeral range (, commonly, 28k). A connection is identified by the 4 tuple, so the limit is per destination, not global, 28k connections to each distinct destination. Exhaustion surfaces as connect returning EADDRNOTAVAIL ("cannot assign requested address"), which reads like a config error and is a capacity error. Widening the range buys 2x and moves the cliff. If you are exhausting ports against one destination, you are opening connections you should be reusing: that is a pooling bug.

TIME WAIT: whose problem it actually is.

The side that calls close first, sends the first FIN, enters TIME WAIT for 2 no MSL (60s on Linux, not tunable without a recompile). It exists to absorb delayed duplicates from the dead connection so they cannot be delivered into a new one reusing the same 4 tuple, and to retransmit the final ACK if the peer's FIN is retransmitted.

The critical fact: in normal HTTP the server closes first, so TIME WAIT accumulates on the server, where it is nearly free (those sockets share the listener's port and cost a little memory). But a service making many outbound calls is the client, closes first, and accumulates TIME WAIT on itself, each entry pinning an ephemeral port. That is the one that hurts. Seeing 20,000 TIME WAIT sockets in is usually normal and not the bug. Read it in this order:
Inbound (to your listening port) or outbound (to an upstream)? Inbound becomes ignore, it is free.
Outbound becomes you are churning connections. Enable keep alive and pooling. Fix the cause.
Only then consider, which lets the kernel reuse a TIME WAIT socket for a new outbound connection when TCP timestamps prove the new one is newer. Client side only; no effect on inbound.

net.ipv4.tcp tw recycle does not exist. It was removed in Linux 4.12 (2017) after per connection timestamp randomization in 4.10 broke it, and it was always dangerous: it tracked timestamps per source IP, so it dropped connections from multiple clients behind one NAT. Any guide recommending it was written for a kernel you are not running, treat that as a signal the rest of its advice is stale too.

The real fix is nearly always in your HTTP client. Node, the global agent has since v19, but every undici/fetch/library agent is its own decision.NET: reuse one HttpClient or use IHttpClientFactory; a per request is the canonical way to manufacture socket exhaustion, because the pool lives in the handler, not the client. Go: reuse http.Client, raise http.Transport.MaxIdleConnsPerHost above its default of 2, and always drain and close response bodies or the connection never returns to the pool.

SO REUSEADDR versus SO REUSEPORT.

SO REUSEADDR lets you bind a port with lingering TIME WAIT sockets, it fixes "Address already in use" on restart, and Go and Node set it for you. SO REUSEPORT (Linux 3.9+) lets multiple sockets bind the same addr:port, kernel load balancing connections across them by 4 tuple hash: N processes, each with its own listener fd and its own accept queue, no shared lock, no thundering herd, and zero downtime restarts by binding the new process before killing the old. This is how you scale accept across cores. The catch: removing a SO REUSEPORT listener rehashes, so connections sitting in the departing socket's accept queue are dropped. Drain before you close.

Keepalive versus application heartbeats.

TCP keepalive is off by default and its defaults are useless: tcp keepalive time 7200 (first probe after 2 hours), tcp keepalive intvl 75, tcp keepalive probes 9, so a dead peer is detected in 2h11m. Meanwhile NATs and cloud load balancers drop idle flows after 60, 350s without an RST, so both endpoints still believe the connection is fine and the next write goes into a void.

Keepalive proves the kernel on the other side is alive. It says nothing about your application, which may be deadlocked or GC thrashing while its kernel cheerfully answers probes. That is why WebSocket has ping/pong, gRPC has HTTP/2 PINGs, and Redis has PING. Use both: keepalive ( 30s) to stop middleboxes reaping the flow, and an app heartbeat to prove the app is processing.

Blocking, non blocking, and epoll, where your runtimes live.

A blocking read parks the thread; one thread per connection is simple and collapses at scale ( 8MB of virtual address space each, plus context switches). O NONBLOCK makes read return EAGAIN instead of sleeping, which alone is useless, you would spin. You need a readiness notifier:
select, 1024 fd limit (FD SETSIZE), rescans the whole set per call. Historical.
poll, no fd limit, still O(n): you pass the entire array every call.
epoll, O(1). Register fds once via epoll ctl into a kernel side structure; epoll wait returns only the ready ones. This is what makes 100k connections on one thread viable.

Level triggered (epoll default): "ready now", unread data is reported again next call, which is forgiving. Edge triggered (EPOLLET): "something changed", notified once per arrival, so you must loop reading until EAGAIN or the remainder produces no further notification and that connection hangs forever. Faster, and an excellent way to write a bug that only appears under load when reads become partial.

Connect this to what you ship. Node: libuv runs a level triggered epoll loop on Linux (kqueue on macOS, IOCP on Windows); your is a callback libuv invokes after epoll wait reported that fd readable, and the "event loop" is epoll wait in a. Blocking it with sync CPU work means you are not calling epoll wait, so you are not calling accept either, and that is how a CPU bound Node handler produces accept queue overflow and client timeouts while logging nothing.NET: on Linux, System.Net.Sockets runs a dedicated epoll engine (SocketAsyncEngine) whose events complete the ValueTasks from, your async/await is a completion style API on a readiness style primitive, bridged by the runtime; on Windows the same API sits on IOCP natively. Go: the netpoller is epoll, and your "blocking" parks a goroutine the scheduler resumes on the epoll event. You almost never call epoll ctl yourself, but every "why is my server slow under load" answer bottoms out in whether the loop gets back to epoll wait.

The DNS resolution path.

More failure modes than everything above combined, because there are three or four independent caches and configs and no single tool sees all of them.

nsswitch.conf is the branch point, and dig skips it entirely. dig is a DNS protocol tool: it reads resolv.conf for a nameserver and sends a packet. It ignores, nsswitch, mDNS, and systemd resolved's cache. Your app calls getaddrinfo, which uses all of them. When dig and your app disagree, dig is the one that is wrong about your application's reality. Use to ask the question your app actually asks, it goes through NSS.

in Kubernetes. The default pod resolv.conf has 4 search domains and. Any name with fewer than 5 dots, every name you will ever type, including api.stripe.com at 2, is tried against every search domain first: api.stripe.com.ns.svc.cluster.local (NXDOMAIN), (NXDOMAIN), (NXDOMAIN), (NXDOMAIN), then finally api.stripe.com. Five round trips, four guaranteed failures, doubled to ten by A+AAAA, real latency on every connection and real load on CoreDNS. Fixes: a trailing dot (api.stripe.com.) forces FQDN and skips search; dnsConfig.options on the pod; NodeLocal DNSCache.

glibc versus musl. Alpine uses musl, and the differences are real. musl queries A and AAAA in parallel on one socket where glibc historically sent them sequentially, faster, but some broken middleboxes mishandle two outstanding queries. musl gained TCP fallback only in 1.2.4 (2023, Alpine 3.18+); before that a truncated UDP response, large record sets, many endpoint services, simply failed. At the boundary, for names with at least ndots dots, musl tries the global namespace only and will not fall back to search domains where glibc would: same resolv.conf, different results. musl also ignores search lines over 256 chars, and has no NSS at all ( then DNS, hardcoded), so an NSS module silently does nothing on Alpine.

Go's two resolvers. Go ships a pure Go resolver and a cgo one calling getaddrinfo, and picks at runtime. Pure Go is preferred on Unix because a blocked lookup costs a goroutine instead of an OS thread, but Go falls back to cgo when resolv.conf/nsswitch.conf use features it does not implement, or when LOCALDOMAIN/RES OPTIONS/HOSTALIASES are set. The same binary can resolve differently across environments. Force it and find out with (pure Go, verbose decision logging) or (libc getaddrinfo).

Caching that isn't there. glibc's getaddrinfo does not cache, and there is no OS level DNS cache on a stock Linux box unless something provides one (systemd resolved, nscd, dnsmasq). Node's does not cache either, so every new socket re resolves, use. The JVM caches and historically cached forever, the classic failure being a JVM that never notices an RDS or ELB failover; set. Go and.NET have no meaningful cache, but.NET's SocketsHttpHandler pins a resolved IP for the life of a pooled connection, so set PooledConnectionLifetime (2, 5 min) or connections never follow a DNS change. Nothing here honors TTL correctly by default, either not caching at all, or caching past expiry.

MTU/MSS black holes and conntrack, briefly.

PMTU black hole. Ethernet MTU is 1500; a VPN/overlay (WireGuard, VXLAN, some CNIs) drops it to 1400. An oversized packet with DF set should draw an ICMP Fragmentation Needed reply, which a firewall blocking "all ICMP" eats. Result: handshake works, small requests work, any response over 1400 bytes hangs forever. Signature: "curl works, but only for small responses." Confirm with, fix by clamping MSS.

conntrack exhaustion. netfilter tracks every flow to do NAT and the table is finite ( versus ). When it fills, new connections are dropped and dmesg says. On busy NAT gateways and Kubernetes nodes this looks like broad, random, cross service packet loss with no application cause, check dmesg before believing anything else.

The workflow (copy this).

The symptom names the layer. Do not skip steps.
Classify the failure first., (immediate) means the port is closed and something sent an RST, go to 2; (hangs to the limit) means nothing answered at all, go to 4; is DNS, go to 6; connects then hangs is accept queue overflow, app deadlock, or PMTU, go to 5.
Refused: is anything listening, and on which address?. No row means the process is dead or listening elsewhere. A row showing when you connected from off box is your answer: bind. Refusal is good news, fast, honest, local.
Refused remotely but fine locally? Confirm inside first. Local works and remote refused becomes loopback bound, or something is RSTing in between. Local also fails becomes it is the app.
Timeout: find where packets die. (do you have the address you think), (which interface and gateway), (where the path stops), (bare TCP, no HTTP). Then check security groups / NACLs / nftables. A firewall set to DROP produces exactly this; REJECT would have given you step 2.
Connects but hangs, or random timeouts under load: check the accept queue.

Rising ListenOverflows is proof. The queue is full because your app is not calling accept fast enough, the fix is upstream (unblock the event loop, add workers, raise backlog and somaxconn), not in TCP. If the queue is clean, suspect PMTU.
DNS: ask the question your app asks, not the one dig asks. (the NSS path, identical to your app's) versus (DNS only). Disagreement is the diagnosis: getent works and dig fails becomes it is in; dig works and getent fails becomes nsswitch, or a resolver never being asked; both work but the app fails becomes the app has its own resolver or cache (JVM, Go netdns, a sidecar).
DNS slow but eventually works becomes search domains. High ndots plus multiple search entries means every lookup is N failed queries first. Confirm with (trailing dot) versus the bare name, fast with the dot and slow without means you found it.
When nothing above explains it, watch the wire. tcpdump does not lie.

Repeated SYNs with no reply = dropped inbound. SYN then RST = refused. Repeated SYN ACKs from the server = the accept queue ate the final ACK (step 5).

Produce the artifact.

A TCP server with a deliberately tiny, explicit backlog, so you can overflow it on purpose. Go's net.Listen does not expose the backlog, so drop to the syscalls, which also makes socket/bind/listen/accept concrete.

Run it, then observe and overflow it:

Step by step trace., kernel allocates a socket object and installs it at the lowest free fd (likely 3). Nothing on the network yet; shows.
SO REUSEADDR, sets a flag bind consults. Without it, restarting within 60s of a busy shutdown gives EADDRINUSE from TIME WAIT sockets on that port., reserves the addr:port. is a wildcard: match on any interface. Change it to and the identical program becomes unreachable from outside its netns, the container trap, reproduced., the pivot. The fd becomes passive: it can never carry data, only spawn new fds. The kernel allocates the SYN queue (tcp max syn backlog) and the accept queue. now shows.
A client SYNs, kernel replies SYN ACK; the entry lands in the SYN queue. Your app is asleep and knows nothing.
Client's ACK arrives, kernel moves it to the accept queue. The handshake is complete and the connection is ESTABLISHED on both sides. Your app still knows nothing. becomes 1.
Five more clients, reaches 5. The queue is full and your app has not run a line.
Client number 7's ACK arrives with the queue full, the kernel drops that ACK. The entry stays in the SYN queue; the server retransmits its SYN ACK. Client number 7 already believes it is connected, it sent its ACK and TCP gives it no reason to doubt. It writes its request into a connection the server never finished, gets nothing back, times out. Your server logs zero errors, because from the application's perspective client number 7 never existed.
finally runs, pops the oldest entry, returns a new connected fd, drops by one. Under sustained load you never catch up and the counter climbs forever.
Now fix it wrong, then right. Raise backlog to 4096 and re run: the counter climbs more slowly but still climbs, because a queue only buys time. Remove the time.Sleep and it stops entirely. The backlog is a shock absorber for bursts; it cannot fix an accept rate structurally below the arrival rate. That is the lesson in one experiment.

Pitfalls.

1. Binding 127.0.0.1 inside a container

Symptom, then from the host is refused, but works perfectly.
What happens: The container's netns has its own loopback. Its and the host's are different interfaces sharing a number. The port forward delivers to the container's eth0, where nothing is bound. Loopback bound means "this namespace only."
Fix: Bind. Verify with, a Local Address is the bug. For.NET. The netns boundary is your isolation; you do not need loopback for that.

2. Accept queue overflow presenting as random client timeouts

Symptom: A small percentage of requests time out under load. Server CPU is fine, logs clean, no errors, not reproducible at low traffic.
What happens: The accept queue filled because your app was not calling accept fast enough, so the kernel dropped clients' final ACKs. Those clients think they connected, send requests, and wait. Your app never learns they existed, so it cannot log them. The silence is structural, not a logging gap.
Fix: (Recv Q approaching or exceeding Send Q) plus. Then find why accept is slow, blocked Node event loop, thread pool starvation, GC pause. Raise backlog and somaxconn (min wins; somaxconn is per netns so the container needs its own) to absorb bursts, but treat a persistently full queue as an application problem.

3. ndots:5 tax on every external call in Kubernetes

Symptom: External API calls from pods are 20, 100ms slower than from a VM, CoreDNS CPU is high, NXDOMAIN counts are enormous.
What happens: means any name with 5 dots tries all 4 search domains first. api.stripe.com (2 dots) costs 4 guaranteed NXDOMAINs before the real query, 8, 10 packets with A+AAAA.
Fix: Trailing dot (api.stripe.com.), or on the pod, or NodeLocal DNSCache. Prove it: versus

4. "dig works but my app doesn't"

Symptom: returns the right address; the app reports "no such host." Or the reverse, has an override dig cannot see, and you conclude DNS is broken.
What happens: dig is a DNS protocol tool: reads resolv.conf for a server, sends a packet. It ignores nsswitch.conf, systemd resolved's cache, and mDNS. Your app calls getaddrinfo, which uses all of them. They answer different questions.
Fix: Debug with, which goes through NSS exactly as your app does. Reach for dig only once you have confirmed the DNS leg specifically is at fault. If they disagree, read and.

5. Ephemeral port exhaustion from unpooled clients

Symptom: Under load, outbound calls fail with EADDRNOTAVAIL / "cannot assign requested address," while inbound traffic is fine.
What happens: You burned the 28k ports in ip local port range against one destination, most sitting in TIME WAIT for 60s. Nearly always a client opening a fresh connection per request, per call in.NET, an agent with, or a Go http.Transport whose response bodies are never drained.
Fix: Pool and reuse. IHttpClientFactory in.NET, in Node, one http.Client with a raised MaxIdleConnsPerHost in Go. Widening ip local port range roughly doubles headroom and postpones the incident; it is not the fix.

6. Misdiagnosing TIME WAIT

Symptom: shows 25,000 TIME WAIT sockets. Someone proposes or an "urgent" sysctl change.
What happens: TIME WAIT is correct behavior on the side that closed first, and on a server's listening port it is nearly free. tcp tw recycle does not exist, removed in Linux 4.12, and when it did it broke every client behind a NAT.
Fix: Determine direction first. Inbound to your listener becomes ignore, not your problem. Outbound becomes pooling bug (pitfall 5). Only then consider, which is client side only and safe.

7. musl versus glibc resolver differences on Alpine

Symptom: Identical code and identical resolv.conf resolve fine on Debian and fail on Alpine, especially for large record sets, or names at the ndots boundary.
What happens: musl is a different resolver, not a smaller glibc. TCP fallback arrived only in 1.2.4 (Alpine 3.18+), so before that any truncated UDP response failed. It queries A and AAAA in parallel on one socket. For names with at least ndots dots it will not fall back to search domains where glibc would. It has no NSS, so nsswitch.conf is effectively ignored.
Fix: Check with. Use Alpine 3.18+ minimum. If DNS is load bearing and subtle, use or a distroless glibc base, the image size saving is not worth a resolver you cannot reason about. For Go, sidesteps libc entirely.

8. Missing DNS caching and ignored TTL

Symptom: Either CoreDNS is melting under query volume from a handful of pods, or a service keeps hitting a database IP decommissioned an hour ago.
What happens: Two opposite bugs, one root. glibc does not cache, no OS DNS cache on stock Linux unless systemd resolved/nscd/dnsmasq provides one, and Node's dns.lookup does not cache either, so every connection re resolves. Meanwhile the JVM caches and historically cached forever, and.NET's SocketsHttpHandler pins a resolved IP for the life of a pooled connection. Nothing honors TTL by default.
Fix: Over querying becomes NodeLocal DNSCache, or in Node. Stale IPs becomes on the JVM, and on.NET's SocketsHttpHandler so pooled connections re resolve and follow failovers.

Coming from Windows.

A Windows SOCKET is not a file descriptor, and that is a genuine architectural split. Winsock was bolted on beside the Win32 handle world rather than built into it. A SOCKET is technically a kernel handle, but you cannot pass it to ReadFile/WriteFile in the general case, you use recv/send/WSARecv, a parallel API with its own error space (WSAGetLastError, not GetLastError), its own init (WSAStartup), and its own close (closesocket, not CloseHandle). Two kinds of thing, two vocabularies.

On Linux there is one kind of thing. A socket is an fd, so read, write, close, poll, dup2, fcntl, and select work on it unmodified. That is why you can pipe a socket into tee, why works in bash, why systemd can bind the port and hand your process fd 3 ready to go, and why "everything is a file" is an engineering property rather than a slogan. Every tool that manipulates fds works on sockets for free.

IOCP versus epoll, proactor versus reactor. The deepest difference, and it explains why the same C behaves differently per OS. epoll (Linux) = readiness / reactor: the kernel says "fd 7 is readable now," and you then call read into your buffer, two steps, notification then your syscall. IOCP (Windows) = completion / proactor: you call WSARecv up front, handing the kernel your buffer; it returns immediately, the kernel does the transfer itself, and it posts a completion packet when the bytes are already there, one step, you are told it is done, not that it is possible. IOCP is arguably the cleaner model (no second syscall, kernel managed thread pool, no EAGAIN loop), and it is why Windows never needed an epoll.

This is why async/await in.NET maps unevenly. On Windows, is a near perfect fit: IOCP completion becomes task completion. On Linux.NET runs its own epoll loop (SocketAsyncEngine) that takes a readiness event, performs the read on your behalf, and then completes the ValueTask, synthesizing completion semantics on top of readiness semantics. Same source, two kernel models, an emulation layer on one. libuv does the identical trick in reverse for Node, presenting one callback API over epoll, kqueue, and IOCP.

ss replaces netstat /. Your muscle memory maps cleanly:

There is no Linux netstat row on purpose: it is deprecated and frequently absent from containers. Learn ss directly.

The DNS cache difference will actually bite you. Windows runs a DNS Client service (dnscache) that caches every lookup machine wide, honoring TTL, always on. You have spent years with an OS level DNS cache underneath everything. Stock Linux has no DNS cache at all, glibc's getaddrinfo does not cache, and unless systemd resolved, nscd, or dnsmasq is present, every lookup is a network round trip. Concretely: a Node service doing 1000 req/s to one upstream with a non caching agent issues 1000 DNS queries per second, and on Kubernetes with, 5000/s, 4000 of them NXDOMAIN. On Windows the OS cache would have silently rescued that code; on Linux nothing rescues you. This is also why has no real counterpart: there is usually nothing to flush.

Hosts file: becomes, same format and purpose. But on Linux it is consulted only because says, the order is configuration, not a hardcoded rule, and on musl there is no nsswitch at all.

Ports: Windows' ephemeral range  is 49152, 65535, 16k; Linux's net.ipv4.ip local port range defaults to 32768, 60999, 28k. Ports below 1024 are privileged and need root or CAP NET BIND SERVICE, which is why containers so often serve on 8080 rather than 80.

Terms used.

Socket, a kernel communication endpoint exposed as a file descriptor. Every fd operation from L03 applies.

SYN queue, half open connections awaiting the client's final ACK. Sized by net.ipv4.tcp max syn backlog.

Accept queue, fully handshaked connections the kernel completed and your app has not yet accepted. Sized by.

Backlog, the argument to listen. Silently capped by somaxconn; the smaller wins.

ListenOverflows, kernel counter  incremented when a final ACK is dropped because the accept queue was full. Proof of overflow.

Ephemeral port, a source port auto assigned to outbound connect from net.ipv4.ip local port range; exhaustion returns EADDRNOTAVAIL. Bounded per 4 tuple, so the limit is per destination, not global.

TIME WAIT, the 60s (2 no MSL) state entered by whichever side closes first; absorbs stray duplicates and enables final ACK retransmission.

SO REUSEADDR / SO REUSEPORT, rebind a port despite TIME WAIT sockets, versus letting multiple sockets share one addr:port with kernel load balancing and a separate accept queue each.

epoll, Linux's O(1) readiness notifier; the primitive under libuv, Go's netpoller, and.NET's SocketAsyncEngine. Level triggered re reports until drained; edge triggered reports once, so you must read to EAGAIN or hang.

IOCP, Windows I/O Completion Ports: a completion/proactor model where the kernel fills your buffer and reports done, versus epoll's readiness/reactor model.

getaddrinfo, the POSIX name resolution call. Goes through NSS: hosts file, DNS, whatever nsswitch.conf lists. What your app calls; not what dig does.

nsswitch.conf, configures which sources answer lookups and in what order. Ignored by dig; absent on musl.

ndots, the resolv.conf threshold; names with fewer dots try every search domain before being tried literally. Kubernetes defaults to 5.

PMTU black hole, path MTU discovery broken by a firewall dropping ICMP Fragmentation Needed. Handshakes and small responses work; anything larger hangs.

conntrack, netfilter's connection tracking table for NAT. When full, packets drop and dmesg reports.

Going deeper.

Immediately relevant.
listen(2) man page, the authoritative statement that backlog is silently capped by somaxconn, and that the default became 4096 in Linux 5.4.
tcp(7) man page, every TCP sysctl in one place, including tcp tw reuse and the keepalive triad, with the kernel's own caveats.
ss(8) man page, the filter language  that turns ss from a dump into a query tool.
SYN packet handling in the wild (Cloudflare), the definitive walkthrough of both queues and exactly what overflow drops; the source for the mechanism above.
Kernel IP sysctl reference, the primary source to check before applying any sysctl advice from a blog post.

Variations worth building.
Rerun the artifact with SO REUSEPORT and four processes sharing, each with its own accept queue. Kill one mid load and watch the queued but unaccepted connections die, the drain problem, made visible.
Set and rerun the overflow. Clients now get an RST, a fast, loud "connection reset" instead of a mysterious hang. Consider why the kernel does not default to the honest failure.
Point the server at, containerize it, and reproduce the trap end to end. Then fix it and diff before and after.
Add search domains and to a container's, then run while curling an external name. Count the NXDOMAINs, add a trailing dot, count again.
Build the same image on alpine and and resolve a name with a large record set. The musl/glibc split stops being abstract.

Further reading.
Coping with the TCP TIME WAIT state on busy Linux servers (Vincent Bernat), still the best treatment of why TIME WAIT is usually not your bug, and why tcp tw recycle was always a trap.
musl: functional differences from glibc, from the musl authors: resolver, search domain, and NSS differences stated plainly rather than as folklore.
musl TCP fallback commit, the actual 1.2.4 change that ended the truncated response failure; useful for dating an Alpine base image against the bug.
Kubernetes ndots and application performance (Pracucci), the article that made the ndots:5 tax widely understood, with measurements.
Go net package docs, resolver selection, the exact runtime conditions under which Go abandons the pure Go resolver for cgo, plus the flags.
getaddrinfo(3) and nsswitch.conf(5), the two pages that explain why dig and your application disagree.
epoll(7), read the "Level triggered and edge triggered" section; it contains the canonical starvation example.

Bridge to L08.

You now know the mechanisms and the counters. L08 is about seeing, the toolkit that answers "what is this process actually doing right now." as the kernel's live API (, status, the file ss replaced), strace to watch the accept/epoll wait loop from this lesson in real time on a live process, lsof to map fds back to sockets and files, top/htop for pressure, dmesg for the kernel's own complaints (the line lives there), and journald for the rest. When you can a hung server and watch it not call accept, the accept queue overflow stops being a theory and becomes something you can point at.


Part 11. Observability Proc Strace And Tracing.

Observability: /proc, strace, and Tracing.
The kernel already told you: Linux exports nearly every fact about a running process as a file you can read, and most production mysteries are solved by knowing which file to open before you reach for a tracer.

Tier: Advanced Lesson handle: Take a process that is "slow but not using CPU", and prove the cause in under five minutes using ps state, and, in that order, cheapest first.

Intuition.

Think about how you debug a Node service on Windows today. Something is slow. You open Task Manager, see 3% CPU, shrug, and go back to adding console.log statements. The log statements are your only instrument, so every question you have has to be anticipated before the code runs. If you didn't log it, you can't see it.

Linux inverts that. The kernel is already keeping the answers, how many bytes this process has read, which file descriptors it holds, what it's blocked on right now, the exact kernel call stack it's parked in, and it publishes all of that continuously, for free, as a filesystem. isn't a log. It isn't a metrics agent you installed. It's a window onto kernel memory, rendered as text at the instant you read it. Nobody had to anticipate your question.

The mental model: every process has a glass office with a live status board bolted to the wall. is the board. Walk up, read it. You don't ask the process anything, you don't interrupt it, you don't need its cooperation, and it never knows you looked. That last part is the line separating the safe half of this lesson from the dangerous half.

Because the other family of tools works completely differently. strace doesn't read a status board. It grabs the process by the collar and stops it dead at every single system call, asks "what were you about to do?", writes it down, and lets it go. Then again. And again. Thousands of times a second. That is ptrace, the same mechanism a debugger uses for breakpoints. On a process doing 50,000 syscalls a second you have just added 50,000 stop the world round trips per second. This is how engineers turn an investigation into an outage.

So the shape of the discipline is: read first, trace second, and trace with the cheapest thing that answers the question. is free. is expensive but bounded. Attaching strace to your hottest production process at peak is how you write the incident report about yourself. And the modern third option, eBPF, pushes a tiny verified program into the kernel, aggregates there, and hands back a histogram. No stopping the process, no per event context switch tax. That is why bpftrace and the bcc tools are production safe in a way strace never was.

What's actually happening.

/proc is not a directory on a disk.

is a virtual filesystem (procfs). Nothing there exists on storage. When you, the kernel synthesizes that text at read time from live task structures. This is the payoff of the L01 "everything is a file" idea: no new API, no syscall to learn, no library to link. open, read, close. Your shell, your Python script, your C File.ReadAllText, all already fluent in kernel introspection. ( is a magic symlink to whoever is reading.)

The per process files worth memorising.

Two of those repay attention immediately. distinguishes wchar (bytes your process passed to write) from write bytes (bytes that actually hit the block layer), a huge wchar with a small write bytes means the page cache is absorbing you, and a huge gap the other way means readahead. And tells you the kernel function a blocked thread is parked in, which is often the whole answer.

Process states: R, S, D, Z, T., the STAT column, which is the first thing you should read about any process.

D is the one that generates support tickets. A D state task is inside a kernel path that has declared itself non interruptible, typically it has handed a request to a block device or NFS server and cannot safely unwind. Signals are not delivered. This is the real, unglamorous answer to "why doesn't work": SIGKILL is queued and will be honoured the microsecond the task returns to a signal checkable point. If the NFS server is gone, that microsecond may never arrive. The fix is never a bigger signal; it's fixing the I/O.

Load average is the most misread number in Linux.

On every other Unix, load average counts runnable tasks, it is a CPU demand metric. Linux is different, deliberately. Since a 1993 patch by Matthias Urlichs, Linux load average counts TASK RUNNING plus TASK UNINTERRUPTIBLE. It is runnable + blocked in D state. It is not CPU utilisation and never was.

So a load of 8.00 on an 8 core box does not mean your CPUs are saturated. It might mean zero CPU demand and eight threads stuck waiting on a degraded EBS volume. The rationale was coherent, swap a fast disk for a slow one and pure CPU load average would go down while the system got obviously worse, and Urlichs wanted a number reflecting "how busy the system is from a human point of view." What we got is genuinely useful and almost universally described wrong. Load average alone can never tell you what to fix. It tells you something is queuing; confirm with (r = runnable, b = blocked) or, better, with PSI.

PSI, the saturation signal that is actually correct.

PSI (Pressure Stall Information, on by default in modern distros) reports the percentage of wall time tasks were stalled waiting for a resource. some = at least one task stalled; full = every non idle task stalled simultaneously, i.e. the machine is doing nothing but waiting.

This is what load average should have been: per resource, a percentage (comparable across machines and core counts), and critically available per cgroup, cpu.pressure, io.pressure, memory.pressure inside any cgroup v2 directory. That makes it the one saturation metric that works honestly inside a container. means "40% of the last 10 seconds, something was stuck on I/O", no interpretation required.

System wide files.

MemAvailable is the honest estimate of what you can allocate without swapping; MemFree is almost always alarmingly small and almost always fine, because Linux uses spare RAM as page cache on purpose. And steal in is CPU time your hypervisor gave to someone else, non zero steal on a cloud VM means your noisy neighbour is the problem, not your code.

The layer diagram.

Every tool reads one layer. Knowing which layer your question lives on picks the tool for you.

strace: what it costs and when it's worth it.

strace uses. The tracee stops on syscall entry and again on exit; each stop is a context switch into strace and back. A process doing 100k syscalls/sec now does 200k extra context switches/sec, serialized through one tracer.

is the one to reach for first: it aggregates rather than streaming every line, so it's the least bad variant, and a syscall count histogram answers "what is it doing" 80% of the time. Filter with always, an unfiltered on a busy multithreaded server is a self inflicted incident.

ltrace is the same idea one layer up: it traces library calls (malloc, SSL read) rather than syscalls. It's even slower, fragile against modern hardening and static linking, and rarely the right tool now. Know it exists; reach for perf/uprobes instead.

lsof and friends.

lsof walks all of, doing what you could do by hand, faster. It can be slow on huge boxes and may not be installed. For sockets, ss is faster, universally present, and has entirely replaced netstat: (listening TCP + owning process), (summary).

dmesg and journald.

dmesg is the kernel ring buffer, where the kernel tells you truths your app will never report, because the app was killed before it could. OOM kills, segfaults, (the D state hang detector), and EXT4/NVMe errors all land here. If a container "just exits with 137", on the host is where the body is.

Two things about journald that bite people. First, persistence. (the default) behaves as persistent if exists and volatile otherwise. Volatile means RAM only, means gone on reboot, so returns nothing and you cannot investigate the crash that caused the reboot. fixes it permanently.

Second, rate limiting. journald drops messages past RateLimitBurst within RateLimitIntervalSec, the default is 10000 messages in 30s, per service. When your service is melting down, it logs harder, hits the limit, and journald silently discards exactly the lines you need. It does leave a note, which is easy to scroll past. If you're chasing a gap in the logs, before you blame your logger, and set in to disable the limiting.

perf and flame graphs.

perf samples, it interrupts at a fixed frequency and records the stack, so its cost is bounded by the frequency you chose, not by how busy the app is. That's the structural reason it's safe where strace isn't. 99Hz (not 100) avoids locking to periodic app timers.

A flame graph is those sampled stacks aggregated: x axis is population, not time. Width = share of samples = share of CPU. Find the widest plateau, that's your cost. For Node you'll want so JIT frames resolve; for.NET, fills the same role.

eBPF: where it actually wins.

eBPF runs a verified sandboxed program in the kernel attached to a tracepoint/kprobe/uprobe. It aggregates in kernel space and hands you a finished map. No per event trip to userspace, no stopping the target.

runqlat deserves a callout: it measures the thing load average gestures at but cannot express, actual queuing delay for CPU. High runqlat = genuinely CPU starved. Low runqlat with high load average = your load is D state, go look at I/O.

bpftrace for ad hoc questions:

The division of labour, honestly stated: bcc for polished canned tools and long running agents; bpftrace for one liners and ad hoc investigation; strace for when you need the exact argument bytes of one syscall on a process you're allowed to slow down, usually your laptop, usually a repro. That last case is real, and strace is still the fastest way to serve it. Just never at peak, never on the hot path, never "just to have a look".

The container angle: /proc lies.

This is the one that will actually cost you money. Most of is not namespaced. is filtered by the PID namespace, so you only see your container's processes. But the system wide files, are read straight through from the host.

Your cgroup limit is 0.5 CPU and 512 MB. reports the host's 96 cores and 384 GB, because predates containers and a container is not a VM, it's a normal process on the host with restricted views. Nothing rewrote for you.

The blast radius is enormous, and this is why: Node's libuv threadpool and.NET's ThreadPool and GC heap count heuristics, JVM heap sizing, Go's GOMAXPROCS, nginx, Python's, all historically sized themselves off and all got it catastrophically wrong: 96 worker threads fighting over half a core, throttled into the ground by CFS quota. Modern.NET and the JVM are cgroup aware now, and Go 1.25 finally made GOMAXPROCS respect the cgroup CPU limit by default. But every remaining nproc in your Dockerfiles is still lying to you. The cgroup is the source of truth:

lxcfs papers over this by FUSE mounting a cgroup aware and into the container. LXC/LXD use it. Docker and Kubernetes generally do not. Assume lies unless you know otherwise.

Observing a container you can't shell into.

Your production image is distroless: your binary and nothing else. No ps, no strace, no shell, correct security posture, and why returns. Stop thinking "get tools into the container"; think "the container is just a process on the host, go look at it from there."

on is load bearing: it joins the target container's process namespace, so you see and trace its PIDs rather than an empty namespace of your own. And bpftrace on the host sees everything on the host, containers included, namespaces don't hide you from eBPF. That's the cleanest answer of the lot: the debugger doesn't go into the container; the container comes to the debugger.

The workflow (copy this).

The ladder. Each rung costs more than the last. Do not skip rungs, and stop as soon as you have your answer.
State, from ps, free, 1 second. Read the STAT column first, before any number. R = it wants CPU, go to perf. D = it's stuck in I/O, go to iostat/biolatency and do not bother with strace. S = it's waiting on something, find out what. Z = the parent is broken., io, stack, free, 5 seconds. for threads / RSS / voluntary vs nonvoluntary context switches (high nonvoluntary = preempted, CPU contention; high voluntary = it's blocking constantly). for the wchar vs write bytes gap. if it's in D, that kernel stack usually names the culprit outright.
System context, free, 10 seconds. (r vs b, swap, wa), (, await). In a container add, if nr throttled is climbing, you are not slow, you are throttled, and nothing else you measure matters until you fix the limit., free, 5 seconds. Do this before anything clever. OOM kill, segfault, or ends the investigation right here more often than you'd think.
/, cheap. What's it holding? Deleted files? Approaching its fd limit (compare against )? Sockets in CLOSE WAIT piling up?
for 10 seconds, EXPENSIVE, bounded. Only now, and only after steps 1 5 failed. Attach, count to ten, Ctrl C. You get a syscall histogram. On a hot production process, use instead, same answer, no slowdown.
Confirm the specific call, narrowly filtered. for a few seconds. Never unfiltered. You are looking for confirmation of a hypothesis you already formed in step 6, not browsing.
CPU bound? perf and a flame graph., fold to a flame graph, read the widest plateau. Sampling, bounded cost, safe in production.

Produce the artifact.

A Python service writes an audit log. In staging it's fine. In production it takes 47 seconds to write 100k records and pins nothing. Diagnose it end to end.

The suspect:

Someone wanted durability and reached for the only two calls they knew. Both are in the loop. Run it, grab $PID, and start the ladder.

Step 1, state and CPU:

4% CPU. State S, not R. It is not computing; it is waiting. Everyone's instinct here is "the disk is slow", hold that thought, we're going to disprove it.

Step 2, /proc:

and climbing fast, voluntary means it blocked on its own, 200k times (one write, one fsync, per record). And against is 13 bytes per write syscall. That ratio is the entire bug, visible in, in ten seconds, for free. But let's confirm it properly.

Step 3, system context, to rule out the disk:

I/O pressure 1%. Disk 2% utilised, await 0.31ms. The disk is bored. Whatever is slow, it is not storage. People skip this step, and it's the one that stops you filing a ticket for faster disks to fix a problem that isn't a disk problem.

Steps 4 5, dmesg and lsof: is clean; no OOM, no kernel errors. shows one fd, opened w, appending, nothing pathological. The free rungs are exhausted. Now, and only now, do we pay for a tracer.

Step 6, ten seconds:

There it is: fsync, write, lseek in exact 1:1:1 lockstep, one durability barrier per 13 byte record, with fsync eating 64% of syscall time at 21µs a call. (Note the rate: 841 records/sec under strace versus 2,100/sec unattached. ptrace is taxing the process 2.5x even for this modest syscall rate. That is the cost you just chose to pay, and why we did it last and for only ten seconds.)

Each fsync is a round trip to the storage layer that cannot be batched or merged. The disk isn't busy because we never give it enough work to be busy with; we just pay the full latency of a barrier, 100,000 times, serially. 100k no (fsync + write + lseek) ≈ the 47 seconds we're seeing.

Step 7, confirm the shape of the writes:

12 bytes per syscall. Confirmed: a storm of tiny unbuffered writes, each followed by a durability barrier. The same answer, without touching the process: becomes 98,812 writes in the bucket.

The fix, batch, and buy durability once instead of 100,000 times:

Measure:

100,003 write syscalls and 100,000 barriers became 3 and 1. Durability is preserved, the data is still fsync'd before emit returns, but we pay one barrier instead of 100,000. The disk was never the problem; the number of trips to it was.

Step by step trace.
ps STAT = S, 4% CPU. Not compute bound. Not D, so not stuck in storage either. It blocks voluntarily, over and over.: voluntary ctxt switches 200k. It chose to block 200k times, a syscall frequency problem, not a syscall latency problem.: against, 13 bytes per write syscall. The ratio is the diagnosis.
PSI + iostat: io pressure 1%, disk 2% util, await 0.31ms. Disk exonerated, this is what stops you optimising the wrong layer.: clean. No kernel level cause., 10s bounded: fsync = 64% of syscall time, 1:1:1 with write/lseek. Cause identified, cost paid deliberately (2.5x slowdown while attached), only after free tools narrowed it to one hypothesis., 3s: 12 byte writes confirm the shape. Confirming a hypothesis, not browsing.
Fix + re measure the same counter: syscw 100003 becomes 3, wall clock 47s becomes 0.34s. Verify with the metric that diagnosed it, or you haven't verified anything.

Note what actually solved this: rungs 1 3, all free, all. strace only confirmed what already said. That's the normal case.

Pitfalls.

1. Reading load average as CPU utilisation

Symptom: Load is 8.0 on an 8 core box. You conclude "CPU saturated", scale out, and nothing improves.
What happens: Linux load average counts runnable plus uninterruptible (D state) tasks. That 8.0 could be zero CPU demand and eight threads blocked on a degraded volume. Load average is a queue depth mood ring, not a utilisation metric, it cannot distinguish CPU from disk from NFS.
Fix: Never act on load average alone. and compare r (runnable) against b (blocked). Then and, PSI is per resource and expressed as stall percentage, which is the question you actually asked. for true CPU queuing delay.

2. strace on a hot production process becomes the outage

Symptom: You attach to a busy service to "have a look". Latency goes vertical, health checks fail, the LB drains the node.
What happens: ptrace stops the tracee twice per syscall. At 100k syscalls/sec that's 200k extra context switches/sec, serialized through one tracer. 10 100x slowdown is routine. You are now the incident.
Fix: Free tools first (rungs 1 5). If you must trace: (aggregate, not stream), always filtered, always time bounded, never at peak. On anything hot, use, same histogram, negligible cost, no stopping.

3. /proc lies inside a container

Symptom, but shows 384 GB and nproc shows 96. Your runtime spawns 96 worker threads and gets CFS throttled into uselessness.
What happens, are not namespaced. They read the host. A container is a constrained process, not a VM, and nothing rewrote to match your cgroup.
Fix: Read the cgroup, never, memory.max, memory.current. Check cpu.stat for nr throttled, climbing means throttled, and every other measurement is downstream of that. Use per cgroup PSI (io.pressure in the cgroup dir). Set GOMAXPROCS/UV THREADPOOL SIZE/worker counts explicitly rather than trusting auto detection. Audit every nproc in your Dockerfiles.

4. on a D state process does nothing

Symptom: returns success. The process is still there. So is the next. And the next.
What happens: STAT is D, uninterruptible sleep. The task is inside a kernel path that will not accept signals, almost always waiting on storage or a hung NFS mount. SIGKILL is queued and delivered when the task next reaches a signal checkable point. If the NFS server is gone, that point may never come. No signal is stronger than SIGKILL; there is nothing to escalate to.
Fix: Diagnose, don't escalate. names the kernel function it's parked in. confirms a long hang. Fix the underlying I/O, restore the NFS server, the dead mount, replace the failing disk. Only a reboot clears a truly wedged one.

5. journald silently dropped the logs you're looking for

Symptom: The service was clearly failing between 03:14 and 03:19, but has a hole exactly there.
What happens: journald rate limits at RateLimitBurst messages per RateLimitIntervalSec per service, default 10000 in 30s. A failing service logs harder, trips the limit, and journald discards the rest. Related: only persists if exists, so on many minimal images the journal is RAM only and is empty after the reboot you're investigating.
Fix: to confirm the drop. Set in to disable limiting on hosts you debug. Ensure persistence. Cap with so it can't eat the disk.

6. Your tools don't exist in the distroless image

Symptom: becomes. You start writing a Dockerfile that installs strace, and now you have a debug image that isn't the thing that broke.
What happens: Distroless/scratch images ship your binary and nothing else. Correct for security, inconvenient at 3am. Installing tools also changes the artifact you're trying to diagnose.
Fix: Debug from the host, where the tools are. then, all from the host, no container cooperation needed. Or a sidecar. Kubernetes: (the matters, without it you land in your own PID namespace and see nothing). Best of all: bpftrace on the host sees into every container, because namespaces don't hide from eBPF.

7. %CPU over 100% in top

Symptom: top shows your process at 780%. You assume corruption, or that the box is on fire.
What happens: By default top shows per process CPU as a sum across all threads/cores, 780% is 7.8 cores busy, entirely normal on a 96 core box. Meanwhile the summary line at the top is per core averaged, so the two numbers are on different scales in the same screen. And (iowait) is widely misread: it is idle time during which I/O was outstanding, high with idle CPU is often fine, and low does not mean no I/O problem.
Fix: Press in top to toggle Irix mode off and get CPU normalised per core (780% becomes 8.1%). Or use htop, which is clearer by default. Judge saturation from and runqlat, not from a percentage whose denominator you have to guess.

8. Ephemeral /proc data races your read

Symptom: Your monitoring script throws intermittently. Or your numbers are wild garbage. Or explodes with ESRCH.
What happens: is generated at read time from live kernel structures. The process can exit between your readdir and your open. Worse, counters are cumulative jiffies, not rates, reading once gives you a lifetime total, meaningless as an instantaneous value. And is the environment at exec time, so it won't reflect anything set since.
Fix: Always handle ENOENT/ESRCH as normal, not exceptional, it means "it exited", which is a valid answer. For rates, take two samples and divide by the interval (this is exactly what top/pidstat do, and why top's first refresh is always wrong). For consistency across a set of files, prefer purpose built samplers (, sar, node exporter) over hand rolled scraping. Pin the process by holding an fd on if you need a stable handle.

Coming from Windows.

Start with the thing nobody tells you: you already have one of the best tracing stories of any OS, and you probably haven't used it. ETW, Event Tracing for Windows, is not a lesser cousin of eBPF. It's a kernel integrated, provider based, low overhead, always available tracing framework that predates eBPF by well over a decade, and in some dimensions is still ahead. If you've ever run PerfView or WPR and gotten a full CPU + GC + JIT + disk + network timeline of a.NET process in a couple of clicks, you've used something Linux spent fifteen years catching up to. eBPF is the closest analogue, and the honest framing is convergent evolution, not Linux teaching Windows a lesson.

The difference is real, though. ETW providers are declared ahead of time, the app or kernel emits events, you subscribe. eBPF is attached after the fact, at 3am you write a program against a kprobe on a kernel function nobody planned to expose, load it into a running production kernel, and get an answer with no restart and no prior instrumentation. ETW gives you a superb map of territory someone already surveyed. eBPF lets you survey territory nobody mapped.

Two corrections for Windows habits:

Files are not locked. On Windows, deleting a file another process has open fails. On Linux it succeeds instantly, the directory entry vanishes, the inode survives until the last fd closes. This is why df says the disk is full while du says it's empty: something is holding a deleted 40 GB log. finds it. There's no Windows equivalent to this bug because Windows won't let it happen. Restart the holder; the space returns.

There is no API to call. Windows exposes state through structured APIs, WMI, perf counters, ETW sessions. You call something, you get typed objects back, PowerShell makes it pleasant. Linux exposes state as text in a filesystem; grep, awk, and cat are your query language. Both choices cost something. Windows' API model gives you types, schemas, versioning, discoverability, you can enumerate available counters and a counter's meaning is documented and stable. Linux's file model gives you universality: any language that can open a file is an observability client, no bindings, no library, no permission model beyond file permissions. The cost is that is a space separated text format extended by accretion for thirty years, that parsing it is a cottage industry, that field 14 of means something only because a man page says so, and that every parser breaks differently. Windows makes easy things typed and hard things need a provider. Linux makes everything possible and nothing typed. Neither team was wrong; they optimised for different failure modes.

Terms used.
ptrace(2), The syscall behind strace and gdb. Lets one process stop, inspect, and resume another. Two stops per traced syscall; the reason strace is expensive.
D state (TASK UNINTERRUPTIBLE), A task blocked in a kernel path that refuses signal delivery, typically storage or NFS. Counts toward load average. Immune to SIGKILL until it unblocks.
Load average, Exponentially damped count of tasks that are runnable or in D state, over 1/5/15 minutes. On Linux specifically, not a CPU utilisation metric.
PSI (Pressure Stall Information), and per cgroup. Percentage of wall time tasks were stalled on a resource. some = ≥1 task stalled; full = all non idle tasks stalled.
eBPF, Sandboxed, verified bytecode run inside the kernel at attach points. Aggregates in kernel space, so it observes production without stopping it.
Tracepoint / kprobe / uprobe, Instrumentation points. Tracepoints are kernel declared with a stable ABI (prefer them); kprobes/uprobes attach dynamically to any kernel or userspace function address, total coverage, no stability guarantee.
bcc / bpftrace, The two eBPF front ends. bcc = ready made tools (execsnoop, biolatency, runqlat), suffixed on Debian/Ubuntu. bpftrace = DTrace like language for one liners.
Flame graph, Aggregated sampled stacks. X axis is sample population, not time; width = share of CPU.
Voluntary vs nonvoluntary context switch, Voluntary: the task blocked itself (I/O, lock). Nonvoluntary: the scheduler preempted it (CPU contention). The ratio in is diagnostic.
wchar vs write bytes, In: bytes passed to write vs bytes that reached the block layer. The gap is the page cache.
journald rate limiting, RateLimitBurst messages per RateLimitIntervalSec per service, default 10000/30s. Silently drops the excess.
lxcfs, FUSE filesystem overlaying cgroup aware and into containers. Used by LXC/LXD; generally absent from Docker and Kubernetes.
nsenter, Enters selected namespaces of a target PID, letting host binaries operate in a container's network/mount/pid view.

Going deeper.

Immediately relevant.
Linux Load Averages: Solving the Mystery, Gregg traces the 1993 patch that made Linux count D state tasks, with the original author's retrospective. Read before you cite a load average again.
The /proc Filesystem, kernel.org, Authoritative field by field reference for status, io, smaps rollup, maps. You will not remember what field 14 of stat means.
PSI, Pressure Stall Information, The kernel's own docs on some vs full and pressure triggers. Short, and it replaces load average in your head.
proc(5), Same content, in the format you'll reach for from a terminal at 3am.
strace(1), Specifically the syntax  and. Filtering is the whole skill.

Variations worth building.
Linux eBPF Tracing Tools, The canonical map: which tool observes which layer, as one diagram. Work down the list installing and running each on your own box.
A thorough introduction to bpftrace, From one liners to real scripts. Build the write size histogram from this lesson's artifact yourself, then extend it to latency.
bcc tutorial, Walks the canned tools in the order you'd use them during an incident. biolatency and runqlat are the two to internalise.
Flame Graphs, Generation, reading, and the variants. Off CPU flame graphs are the direct answer to "slow but not using CPU", this lesson's artifact, generalised.
The USE Method, Utilisation, Saturation, Errors for every resource. A checklist that stops you tracing before you've measured.

Further reading.
Understand PSI Metrics, Kubernetes, Why per cgroup PSI is the only saturation signal that doesn't lie inside a pod, and how to consume it.
Debug Running Pods, Kubernetes, ephemeral containers, and for process namespace sharing. The distroless answer.
journald.conf(5), RateLimitBurst, RateLimitIntervalSec. Four settings that decide whether your logs exist when you need them.
Control Group v2, kernel.org, cpu.max, memory.max, cpu.stat, and the files. The real source of truth won't give you. Also the direct on ramp to L09.

Bridge to L09.

Every uncomfortable moment in this lesson pointed the same direction. shows only your container's processes, but shows the host's RAM. nproc says 96 while cpu.max says 0.5. Your D state process is visible from the host but not from a sibling container. gets you a container's network view using the host's binary, and bpftrace on the host sees straight through every container as though the boundary weren't there.

That's not a set of quirks, it's the mechanism showing through. A container is not a box and not a VM. It's an ordinary Linux process with two things done to it: namespaces (what it can see, PID, mount, network, UTS, IPC, user) and cgroups (what it can use, CPU, memory, I/O, PIDs). lies inside a container for exactly one reason: it is namespaced for per PID files and not for system wide ones, and nobody retrofitted it. L09 takes that apart, you'll build a container by hand with unshare and cgcreate, no Docker, and watch each isolation property switch on one namespace at a time. After that, every oddity here stops being a gotcha to memorise and becomes an obvious consequence of a mechanism you assembled yourself.


Part 12. Namespaces And Cgroups.

Namespaces and cgroups: What a Container Actually Is.
There is no such thing as a container: what you call a container is an ordinary Linux process wearing a set of kernel maintained illusions, and once you can see the process on the host you can debug it like any other process.

Tier: Expert Lesson handle: Build a working "container" by hand with unshare, a rootfs, a veth pair, and a systemd scope with cpu.max, then find that same process in on the host.

Intuition.

You have been picturing a container as a small box. Something with walls. A tiny computer that Docker spins up, boots, and hands to your process. That picture is wrong in a way that will cost you a production incident, so let us kill it now. A container is not a box the process lives in. It is a set of lies the kernel tells the process about the world. The process is a completely normal Linux process, same task struct in the kernel, same scheduler, same page tables, same syscall table as sshd and your shell. Nothing was created for it. The only difference is that when this particular process asks certain questions, the kernel answers differently than it would for your shell. "What processes exist?", the kernel shows it four instead of three hundred. "What is mounted at?", the kernel shows it a different filesystem tree. "What network interfaces are there?", the kernel shows it an eth0 that does not exist on the host. Same kernel, different answers. That is all a namespace is: a scoped answer to a question about global state.

Now the second half. Namespaces control what a process can see. They do nothing about what it can use. A process in its own PID namespace with a lovely private view of the world can still eat 64 GB of RAM and peg every core on the box. That is what cgroups are for: cgroups are the meter and the breaker. They do not lie to the process at all, the process still thinks it has the whole machine, they simply enforce a ceiling on how much of it the process actually gets. Namespaces = perception. cgroups = consumption. Almost every container mystery you will ever debug lands cleanly in one bucket or the other, and knowing which bucket cuts your search space in half.

Hold that split, because it explains the single most confusing thing about containers: a process's perception and its allocation disagree, and nobody tells the process. Your Node app calls, gets 64, and sizes a worker pool to 64. Its cgroup allows it one CPU. Nothing lied, reads the host's CPU list because there is no CPU count namespace, and the cgroup limit is a rate, not a count. That mismatch is where a huge share of production container pain comes from.

Here is the test that settles the argument. SSH to a Docker host running a container and run. Your container's process is right there in the list. Not a VM, not a hypervisor guest, not something you have to into to see. An ordinary row in ps, with an ordinary host PID, that you can strace, gdb, or renice from the host without asking Docker anything. You can read its memory through. You can inspect its open files in. The kernel does not think a "container" exists, there is no container object anywhere in the kernel source. Docker invented the word; the kernel only knows processes, namespaces, and cgroups.

Which leads to the consequence that matters most: the kernel is shared. One kernel, one syscall table, one page cache, one set of kernel bugs. Your container does not have its own kernel the way a VM does, it is using yours. That is why containers start in 50 ms instead of 30 s (nothing boots, you fork a process), and it is why a kernel privilege escalation CVE is a container escape. The isolation is real but it is not a wall; it is a shared kernel enforcing rules on itself, and every rule is only as good as the kernel code implementing it.

What's actually happening.

One kernel, several processes, different lies.

Read that twice. Three ordinary processes, one kernel underneath all of them. sshd and node differ only in which namespace IDs they point at and which cgroup directory they sit in. Note on the containers, by default Docker does not use a user namespace, so container root is host root wearing a capability mask. That single line is why "container" and "security boundary" are not synonyms.

The eight namespace types.

Note what is not on that list: CPU count, kernel version, page cache, most sysctls. Those gaps are half the pitfalls below. Take the eight one at a time, on a real box:

That demo is the whole lesson in two lines. You did not create a machine. You forked a process and told the kernel to renumber it.

Namespaces are objects with handles.

Namespaces live in the kernel as refcounted objects; are magic symlinks acting as handles to them.

Two processes are in the same namespace exactly when those inode numbers match. That is the whole test.

A namespace dies when its last reference drops, its last process exits and nothing holds an open fd or a bind mount to it. That last clause is the trick behind: is a reference, so the namespace outlives every process in it. That is literally how works, and why you can create a network namespace, put nothing in it, and find it there tomorrow.

is the join operation: open the handle, hand the fd to the kernel, you are in. That is nsenter, and it is:

You did not enter anything. You applied the same lies to yourself.

PID namespace: one way glass.

Nesting is hierarchical and visibility is asymmetric: the host sees every process in every child namespace; a child sees nothing outside itself and cannot even name its parent's processes. A process has a PID in every namespace it is nested under, PID 1 inside is PID 8842 on the host, simultaneously, both real. So gives you 8842, and destroys the container with no Docker involved.

This wires straight back to L02's PID 1 problem, and now you know why it bites. PID 1 in a namespace gets the real init treatment: the kernel does not apply default signal dispositions to it, so an unhandled SIGTERM is silently dropped instead of killing it. Your Node app was never written to be init, sends SIGTERM, nothing happens, ten seconds later you eat SIGKILL and lose in flight requests. It also inherits orphan reaping; if it does not wait, zombies pile up. That is what (a tiny tini at PID 1) and exec form ENTRYPOINT (so your app is PID 1 with no shell swallowing signals) are actually for.

Net namespace: why localhost is not the host's localhost.

A network namespace gets its own interfaces, routing table, port space, conntrack, and firewall rules. A fresh one is empty, not even a working loopback. Connectivity is built by hand: makes a virtual cable, pushes one end through, plugs the other into the bridge. docker0 is a software switch, so each container gets a veth pair, one end inside, one in the bridge. Outbound traffic is NAT'd by an nftables/iptables MASQUERADE rule; is a DNAT rule, not a proxy. on any Docker host shows the whole thing.

So: your container's is a different loopback device from the host's. Both are real, both are called lo, they are unrelated. A DB on the host's is unreachable from your container's, not firewalled, just a different network. That is the number 1 support ticket in containerland.

Kubernetes exploits the inverse. Every container in a pod is put in one shared net namespace, held open by the pause container, whose entire job is to sleep so the namespace's refcount never drops. That is why your app and its sidecar talk over localhost, and why two containers in a pod cannot both bind:8080. Same namespace, same port space, one lie shared by both.

Mount namespace, pivot root, and overlayfs.

A mount namespace gives a process a private copy of the mount table. then swaps what means and detaches the old root, so the host filesystem becomes genuinely unreachable, unlike chroot, which merely moves a pointer and is escapable from a process with CAP SYS CHROOT. The root filesystem itself is overlayfs, a union mount:

Reads fall through the stack top down. Writes are copy on write: modify one byte of a 2 GB file in a lower layer and overlayfs copies the entire file up first. That is why the first write to a large file in a container is inexplicably slow and the second is instant, and why database in a container without a volume is a performance trap. It is also why the writable layer silently fills the host disk: lives under on the host's filesystem, so a container logging to a file inside itself is filling your host's disk and will never mention it. Volumes and bind mounts bypass overlayfs entirely, separate mounts in the container's mount namespace, no CoW, host speed. Image layering is the authoring side view of the same mechanism becomes see.

User namespace: the only one that changes who you are.

A user namespace maps uid/gid ranges between inside and outside; uid map says "uid 0 inside = uid 100000 outside".

You are root in that namespace; on the host you are still uid 1000. Your capabilities are real but only over objects owned by mapped uids. This is what makes rootless containers work (Podman by default; Docker via userns remap): the whole stack runs as your normal user, container root maps to a subordinate uid from, and a container escape lands the attacker as an unprivileged host user rather than root. As of 2026 rootless Podman is production normal on RHEL/Fedora/Ubuntu, and kernel native rootless overlayfs plus idmapped mounts have removed the old performance penalty.

The honest security take: user namespaces are the single biggest real hardening win available here, and they are also historically one of the largest sources of local privilege escalation CVEs, because they hand unprivileged users a large, complicated slice of kernel attack surface. Both facts are true. Use them; do not mistake them for a hypervisor.

cgroups v2: the meter and the breaker.

As of 2026 this argument is over. systemd v258 removed cgroup v1; RHEL 10, Ubuntu 26.04, and Kubernetes 1.36 will not boot or start on a v1 node. v2 is the only hierarchy you should learn. One unified tree at; a process belongs to exactly one cgroup (in v1 it could be in a different one per controller, that mess is why v2 exists). Controllers are enabled top down via cgroup.subtree control, and the "no internal processes" rule means only leaves hold processes.

The files that matter:

Docker's writes cpu.max. writes memory.max. writes cpu.weight. There is no magic under the CLI.

CPU throttling: the most misdiagnosed problem in this entire space.

cpu.max is not a CPU count. It is a quota refilled every period. means: every 100 ms, this cgroup may consume 100 ms of CPU time summed across all its threads. Not "one core's worth, smoothly", 100 ms of budget, and when it is gone, every thread in the cgroup is frozen at the runqueue until the next period boundary.

Now put a threaded runtime in there. Node with a worker pool. A.NET or JVM GC with parallel collector threads. Any request handler that fans out. A request arrives, eight threads run in parallel on eight physical cores for 12 ms of wall time. That is 96 ms of CPU time. Your budget was 100 ms. Twelve milliseconds into the period, you are done. Your process is now completely frozen for the remaining 88 ms. Not slow. Not descheduled and rescheduled. Stopped, doing nothing, holding your request open.

Now look at your dashboard. It samples CPU over 60 s. You used 100 ms out of every 100 ms period only when a request landed; averaged over a minute at moderate traffic you are at 30%. The graph says "CPU: 30%, plenty of headroom." Every instinct you have says this is not a CPU problem. Meanwhile p99 latency is 400 ms because a handful of requests each ate four or five 88 ms freezes back to back. This is why teams spend weeks chasing GC pauses, network timeouts, and "slow database" red herrings. The average is a lie because the enforcement window is 100 ms and your dashboard's window is 60,000 ms.

The evidence is one file:

is your throttle rate. Anything above a few percent on a latency sensitive service is a live incident, no matter what the CPU graph says. throttled usec is cumulative frozen time, divide its delta by the elapsed wall time to get "fraction of life spent frozen." In Kubernetes this is; alert on it.

The fixes, in order of how often they are right:
Shrink the thread pool to match the quota. Usually the actual bug (see the next pitfall). Fewer threads means the same work drains the budget across more of the period instead of all at once.
Raise the limit, knowing you are buying period headroom for burst, not "more CPU on average."
Set cpu.max.burst so unused quota from quiet periods banks for spiky ones, mainline, and designed for exactly this workload shape.
Drop the CPU limit and use cpu.weight instead. Contentious, and genuinely correct for many latency sensitive services: weight only bites under real contention, so you get fair sharing without artificial freezing. Requires trusting your neighbours and your capacity planning.

There is no CPU count namespace.

nproc, Environment.ProcessorCount, all of these report the host's CPUs, because CPU count is not namespaced. Your cgroup quota is invisible to them. On a 64 core host with: Node sizes libuv's pool and your cluster workers from 64; the.NET thread pool and GC heaps size from 64; Go sets GOMAXPROCS from the host count unless you use automaxprocs or Go 1.25+'s cgroup aware default. The JVM is the exception, modern JVMs read cgroup limits and set ActiveProcessorCount accordingly (UseContainerSupport, on by default).

Result: 64 threads fighting over 1 CPU of quota. They do not fail, they burn the whole 100 ms budget in the first few milliseconds and then all freeze together. Oversized pools do not just waste memory; they manufacture throttling. Set UV THREADPOOL SIZE, DOTNET ProcessorCount, GOMAXPROCS explicitly from your limit, or read at startup and size from it.

systemd owns the tree, do not fight it.

On any systemd box, systemd is the single writer of the cgroup hierarchy. It creates the slices, sets the values, and will silently overwrite anything you poke in by hand at the next daemon reload. The rule is delegation: you get a subtree, systemd manages the rest. Read cgroupfs directly all day long, that is how you debug. Write it only inside a delegated subtree.

What containers do NOT isolate.
The kernel. One kernel, one version, one syscall table, one set of CVEs. inside == outside, always.
Most of. Only a subset is namespaced; many sysctls are global, which is why they are read only in containers. Same for state that predates namespacing: dmesg, most of, the keyring, parts of netfilter.
The page cache. Shared, a noisy neighbour's reads evict your hot pages. memory.current includes page cache, which is why it looks alarmingly high and mostly is not.
The CPU scheduler and its caches. Shared cores, shared L3.

That list is the answer to "why isn't a container a VM." A VM guest has its own kernel; an escape must break the hypervisor's tiny hardware enforced interface. A container's escape surface is the entire Linux syscall interface, hundreds of calls, millions of lines. Seccomp shrinks it (Docker's default profile blocks 44 syscalls), capabilities shrink it (14 of 40 kept by default), AppArmor/SELinux shrink it, user namespaces shrink the blast radius. But that is defence in depth on a shared kernel, not a wall. A kernel LPE is a container escape, full stop.

When you actually need a VM boundary, untrusted code, hard multi tenancy, use the tools that admit it: gVisor (a userspace kernel intercepting syscalls, 150 syscalls of real surface, some perf cost), Kata Containers (a real lightweight VM per pod behind the OCI runtime interface), Firecracker (AWS's minimal VMM, 125 ms boot, what Lambda and Fargate run on). Note the shape of that answer: every one of them is "put a kernel boundary back."

The workflow (copy this).

Given a misbehaving container, stop reaching for and work from the host.
Get the host PID. (or, or just read it out of ).
Prove it is a process. It is right there. It always was.
List its namespaces., diff the inodes against to see which lies apply; for the readable version.
Find its cgroup. becomes. Prefix to get the directory.
Read the meters, in this order. cpu.stat (nr throttled, throttled usec becomes throttling), memory.events (oom kill becomes it was OOM killed, not "crashed"), memory.current vs memory.max, pids.current vs pids.max.
Enter only the lies you need. gives you the container's network view with your host's tooling, no curl in a distroless image required. for its filesystem, for its process view.
Or skip entering entirely., all work from the host. The container cannot hide from the kernel.
Only then look at Docker. Docker is a bookkeeper; the kernel has the facts.

Produce the artifact.

Build a container with no container runtime. Run this on a real Linux box, a VM or an EC2 instance. WSL2 works, but it is itself a VM, which is a point we come back to.

In a second host shell, plug the cable in, then look at the "container" from outside:

Step by step trace.

Those last two rows are the honest gap between your handmade container and a Docker one, and it is entirely security policy, not isolation mechanics. The isolation you built is the isolation Docker builds. Docker is a convenience layer over exactly these primitives plus a hardening profile and an image format. There is nothing else in the box, because there is no box.

Pitfalls.

1. CPU throttling with a comfortable looking average

Symptom: p99 latency is 10 no p50 and spiky. Your CPU dashboard reads 25, 35%. Everyone concludes it is not CPU and starts blaming the database, the network, or GC. Weeks evaporate.

What happens: cpu.max enforces quota per 100 ms period, not smoothly. A multi threaded burst (8 threads no 12 ms = 96 ms of CPU) exhausts a 1 CPU budget 12 ms into the period, and every thread in the cgroup is frozen for the remaining 88 ms. Averaged over your dashboard's 60 s window, that is 30% utilisation. Both numbers are true. The average is measuring the wrong window, the freeze happens at a resolution your metrics pipeline cannot see. This is the single most misdiagnosed container problem there is.

Fix: Read cpu.stat. above 1, 5% on a latency sensitive service means you are throttled, regardless of what the utilisation graph says; throttled usec deltas tell you how much wall clock time you spent frozen. Then: right size thread pools to the quota (usually the real fix), set cpu.max.burst to bank unused quota for spikes, raise the limit for period headroom, or drop the limit and use cpu.weight. Alert on the throttle ratio permanently, in Kubernetes.

2. nproc reports the host's CPUs and your runtime believes it

Symptom: Your container on a 64 core host spawns 64 workers, uses more memory than expected, and throttles constantly.

What happens: CPU count is not namespaced, there is no lie told here., Environment.ProcessorCount, nproc, and all read the host. The cgroup quota is a rate, not a count, and these APIs cannot see it. Node.NET, and (pre 1.25) Go size pools from the host number. Oversized pools do not merely waste memory, they drain the quota faster and cause the throttling in pitfall 1.

Fix: Set it explicitly from the limit: UV THREADPOOL SIZE, DOTNET ProcessorCount, GOMAXPROCS (or ). Modern JVMs handle it via UseContainerSupport. Or read at startup and compute your own. Never trust a CPU count inside a container.

3. Treating the container as a security boundary

Symptom: "It runs in a container, so untrusted code is fine." Later: an escape.

What happens: Same kernel, same syscall table. Default Docker leaves container uid 0 as host uid 0 with a capability mask; a kernel LPE or a runtime bug turns that into host root. Seccomp/caps/LSM narrow the surface, but the surface is the entire Linux syscall API.

Fix: Run as non root (USER in the Dockerfile), enable user namespaces (rootless Podman or Docker userns remap), and add back only what you need, keep the seccomp profile, patch kernels. For genuinely untrusted code use a real boundary: gVisor, Kata, or Firecracker.

4. localhost inside the container is not the host's localhost

Symptom: "Connection refused" to a service that is demonstrably running and listening on the host.

What happens: The net namespace has its own loopback device. Both are called lo; they are unrelated. inside resolves to a lo where nothing is listening. The inverse bites too: a service binding inside a container is unreachable from the host even with, because the DNAT rule delivers to the container's eth0 where nothing is listening.

Fix: Reach the host via host.docker.internal, the bridge gateway IP, or a service name on a user defined network. Bind inside containers, never. In Kubernetes remember that pod containers share one net namespace (the pause container holds it), so sidecars genuinely do talk over localhost and cannot double bind a port.

5. The overlayfs writable layer fills the host disk

Symptom: Host disk at 100%. inside the container shows a few hundred MB. Nothing in explains it.

What happens: Every container write lands in its dir under, on the host's filesystem, bounded by nothing. A container writing logs to a file inside itself is filling your host's disk invisibly. CoW makes it worse: touching one byte of a large file copies the whole file up.

Fix: Volumes or bind mounts for anything that changes, they bypass overlayfs entirely. Log to stdout and let the runtime rotate. Watch and; reclaims dead layers.

6. cgroup v1 vs v2 tooling mismatch

Symptom: Your script cats and gets "No such file." A monitoring agent reports zeros. Something refuses to boot.

What happens: As of 2026 this is settled and you are on the wrong side of it. systemd v258 removed v1; RHEL 10, Ubuntu 26.04, and Kubernetes 1.36 will not run on a v1 node. The names changed: cpu.cfs quota us/cpu.cfs period us becomes one cpu.max; memory.limit in bytes becomes memory.max; per controller trees becomes one unified tree.

Fix: must say cgroup2fs. Write v2 only tooling; do not carry v1 fallbacks forward. If you inherit a v1 box, migrating it is a prerequisite for every 2026 era upgrade, not optional cleanup.

7. Writing cgroupfs directly on a systemd box

Symptom: You echo a value into a cgroup file, it works, then it silently reverts, often at the next or unit restart. Or you create a cgroup and systemd deletes it.

What happens: systemd is the single writer of the hierarchy and reconciles it against unit state. Anything you poke in outside a delegated subtree is unowned and gets clobbered without a log line.

Fix: Go through systemd, or unit file directives. To manage a subtree yourself, ask for it with and stay inside it. Reading cgroupfs is always fine and is how you debug.

8. as a debugging habit that ships to prod

Symptom: Something failed with a permissions error, fixed it, and the flag is now in your compose file or Helm chart forever.

What happens: disables essentially all of it at once, every capability granted, seccomp off, AppArmor off, all host devices exposed. Container root becomes host root with the safeties removed and escape is a documented one liner. It usually got added to fix exactly one thing: a mount, a sysctl, ptrace, raw sockets.

Fix: Find the single capability, a targeted, a specific. Use strace or audit logs to see which permission was actually denied. To debug a running container, use an ephemeral debug container sharing its namespaces  rather than privileging the workload. Ban in CI policy, it is one grep.

Coming from Windows.

Your dev machine is not doing what you think it is doing, and it is worth being precise about it.

Docker Desktop on Windows runs a real Linux VM. When you on your box, WSL2 boots a genuine Linux kernel (Microsoft built, shows something like or newer) inside a lightweight Hyper V VM, and that kernel creates the namespaces and cgroups. So your "Linux container on Windows" is: a Linux process, in namespaces, in a cgroup, in a Linux kernel, in a VM, on Windows. Every word of this lesson applies, one layer down from where you were looking. drops you into that VM and you can run lsns, and every command above against your actual containers.

That VM boundary is why your bind mounts are slow. Mounting into a container crosses the VM boundary via a 9p/virtio fs network filesystem translating Windows filesystem semantics to Linux ones. Every stat is an RPC. node modules has 40,000 files, so and webpack crawl. Worse, inotify does not propagate cleanly across it, so your file watcher misses changes and falls back to polling, which is why HMR "randomly stops working." The fix is to stop crossing the boundary: keep the repo inside the WSL2 filesystem (, not ), open it with VS Code's WSL remote, and run the container against a path that is native Linux on both sides. This is not a tuning problem; it is a "you are doing filesystem calls over a network" problem.

Windows containers are a different design, not a port. Windows has no fork and namespace lineage, process creation is CreateProcess, not fork, and there is no flag family to inherit from. Isolation is built on Server Silos: a kernel level extension of Job Objects that virtualises the object manager namespace, the registry, and the filesystem view for a process group. Conceptually parallel to namespaces, architecturally unrelated. Job Objects themselves are the partial cgroup analogue, they cap CPU rate, working set memory, process count, and I/O for a process tree, genuinely similar to cpu.max/memory.max/pids.max. Silos are built on top of them, so the "meter" and the "lie" are more entangled than Linux's clean namespace/cgroup split.

The kernel version rule is the real difference. Linux keeps a stable syscall ABI, so a 2016 era CentOS container runs fine on a 2026 kernel, that is why one Linux kernel serves every container on the box. Windows does not promise that between builds: a Server 2019 container image expects Server 2019 kernel internals. Process isolation therefore requires host/container build matching, and when they do not match you get Hyper V isolation, each container gets its own utility VM with its own kernel. That is the default for Windows containers on Windows client SKUs. So "Windows containers on Windows 11" are also, usually, containers in VMs.

Net: on Windows, whether you run Linux or Windows containers, there is a VM in the picture. Know that it is there, know it is why your I/O is slow, and know that your Linux CI runner and your production node do not have it.

Terms used.
Namespace, a kernel mechanism scoping a global resource so processes inside see a private instance. Eight types: mnt, pid, net, ipc, uts, user, cgroup, time.
cgroup, a kernel mechanism accounting for and limiting a process group's resource consumption. Namespaces limit sight; cgroups limit use.
cgroups v2 / unified hierarchy, the single tree design where a process belongs to exactly one cgroup with all controllers. The only supported version as of 2026.
/ /, create a process in new namespaces / move yourself into new ones / join existing ones via an fd. is roughly clone; is setns., magic symlinks that are handles to a process's namespaces. Matching inode = same namespace. Bind mounting one keeps it alive with no processes in it., replaces the mount namespace's root and detaches the old one, making the host filesystem unreachable. Unlike chroot, not escapable.
overlayfs, the union filesystem behind images: read only lower layers + one writable upper per container, presented as merged, copy on write on first write.
veth pair / pause container, a virtual cable into a host bridge; and the do nothing process that holds a Kubernetes pod's shared net namespace open so its containers share localhost.
user namespace / uid map, maps uids between inside and outside. means container root is host uid 100000. The basis of rootless containers.
cpu.max, in µs. A refillable budget per period, not a CPU count. Exhausting it freezes every thread in the cgroup until the next period.
CFS throttling, that freeze. Counted in cpu.stat as nr throttled (periods) and throttled usec (wall clock time frozen). cpu.weight, by contrast, only binds under contention and cannot throttle.
Delegation, systemd handing ownership of a cgroup subtree to another process. Outside one, systemd is the only legitimate writer.
Server Silo, the Windows kernel construct providing container isolation, built on Job Objects. A rough analogue to namespaces with no shared lineage.

Going deeper.

Immediately relevant.
namespaces(7), the authoritative index of all eight types; read it before any blog post.
Control Group v2, kernel docs, the normative spec for every file in this lesson; cpu.max/memory.high semantics come from here.
CFS Bandwidth Control, kernel docs, quota/period/burst mechanics from the source; the throttling section is short and worth memorising.
pid namespaces(7), the exact PID 1 signal semantics behind L02's problem.
Docker guide index.md, the image authoring side of overlayfs: layer ordering, cache, and why the writable layer matters.

Variations worth building.
Extend with and a uid map write; confirm container root is uid 100000 on the host via.
Add a seccomp filter and a capability drop, then strace a blocked syscall to see what Docker's default profile actually buys you.
Reproduce the throttling incident on purpose: a 16 thread busy loop under, watch nr throttled climb while top reports 1 core, then set cpu.max.burst and watch it change.
Build a two container "pod" by hand: one process in a net namespace, a second into it; confirm they share localhost and cannot both bind:8080.
Run the same image under runsc (gVisor) and diff, dmesg, and syscall latency against runc.

Further reading.
Namespaces in operation, Michael Kerrisk, LWN (7 part series), the canonical explanation, by the man pages maintainer, with C examples. Old; the mechanics have not changed.
user namespaces(7), uid map rules and capability semantics; dense, but ground truth for rootless.
Rootless Containers, the umbrella site for the userns/subuid/idmapped mounts stack, kept current.
gVisor docs, the userspace kernel argument, made by people who had to make it at scale.
About cgroup v2, Kubernetes, the migration state of the world and what k8s 1.36 requires.

Bridge to L10.

You can now find any container's process, namespaces, and resource meters from the host, which means you have removed containers as a category of mystery. What is left is the harder skill: a box is misbehaving and you do not yet know whether it is CPU, memory, disk, network, or a lie somebody told you in a dashboard. L10 is the systematic method, USE, the tool order, the discipline of measuring before theorising, so that "the service is slow" becomes a bounded search instead of a week.


Part 13. Production Debugging The Systematic Method.

Production Debugging: The Systematic Method.
A method beats a genius: at 3am your intuition is a random number generator with good PR, and the only thing that reliably converges on the cause is a procedure you wrote down while you were calm.

Tier: Master Lesson handle: Take one real incident of your own and reconstruct it as a written timeline, what you observed, what you ruled out and with which command, what you changed, what measurement proved it, then name the systemic fix you skipped.

Intuition.

A patient comes through the doors of an emergency room. Nobody diagnoses them. The first person to touch them runs a fixed sweep: airway, breathing, circulation. Every time, in that order, for every patient, whether they came in with a headache or a chainsaw injury. The sweep does not care what the patient says is wrong. It is not curious. It is a checklist. And the order is not by likelihood, it is by time to kill. A blocked airway kills in four minutes, a bleed in forty, a fracture never. So you check in the order the failure modes will kill you, not in the order your curiosity finds interesting. This is the idea worth stealing. When your box misbehaves, your instinct is to check the thing you were most recently working on, because that is where your attention already is. That is ordering by recency, and recency is not a hazard model.

Now the part that separates a good ER from a bad one. A patient is bleeding out. Do you stop the bleed or order the scan? You stop the bleed, obviously. But the good doctor draws blood before pushing fluids, because thirty seconds after the drip goes in, every lab value that could have explained what happened is diluted into meaninglessness. The treatment destroys the evidence. Nobody argues about whether to treat. They argue about the five seconds it costs to preserve the evidence first, and the good ones always spend the five seconds.

Triage nurses are not smarter than the attending physician. They are more systematic, and under time pressure that beats being smarter. The attending's intuition is trained on the last twenty cases they personally saw, a small, biased, recency weighted sample. At 3am, with a pager ringing and adrenaline degrading your working memory, you have the pattern matching of a tired person and the confidence of a rested one. That gap is where incidents get made worse.

Which brings us to the anti pattern to name and kill: "change something and see if it helps." Restart it. Bump the replicas. Roll it back. Clear the cache. This feels like action, and it is the equivalent of pushing a drug to see what the patient does. It destroys the evidence that would have told you the cause, so the incident recurs next Tuesday and you start from zero. It confounds your own experiment: change two things, watch it recover, and you have learned nothing about which mattered. And about one time in five the change is the second incident, the rollback that hits a migration that only rolls forward, the restart that stampedes a cold cache into a downstream that was fine until you asked it for everything at once.

The method here is not clever. It is the checklist, boring on purpose. L01 through L09 were equipment; this is the procedure that says which piece to pick up and when. And because your boxes are containers, the sweep has a container shaped preamble the classic material predates, the box you are standing on may be lying to you about how many CPUs it has, and that lie causes one of the most common production mysteries there is.

What's actually happening.

The first decision is always stabilise vs diagnose.

Before any command, make one conscious, spoken choice. Stabilise, roll back, restart, shift traffic, shed load, fail over: the user's pain stops and your evidence dies with it. Diagnose, leave it broken and learn: you keep the evidence and the pain continues while you work. The default is mitigate first. Users first, curiosity second. Nobody has been thanked for a beautiful root cause found during a two hour outage they could have ended in ten minutes. But mitigation is an evidence destroying operation, so the honest version is snapshot, then mitigate. A restart frees the memory you would have dumped, clears the socket state you would have read, closes the fds you would have listed, resets the counters you would have diffed, and rotates away the process that held the answer. Thirty seconds of capture buys the difference between "we fixed it" and "we understand it", and only the second one stops it recurring. The snapshot is a script that should already be on the box:

For a managed runtime add the artifact that cannot be reconstructed later, a Node heap snapshot. Copy it off the box, the box may be what the mitigation replaces. If the orchestrator will reap the pod anyway, it out or a copy so the original can die while a clone keeps the state.

USE, the resource sweep.

Brendan Gregg's USE method: for every resource, check Utilisation (average time the resource was busy servicing work, as a percentage over an interval), Saturation (the degree to which it has extra work it cannot service, usually queued), and Errors (the count of error events).

The process is errors first, scalar, cheap, unambiguous, then saturation, then utilisation. Gregg's own claim for it is deliberately modest: it finds roughly 80% of server issues, and it is a sweep for resource bottlenecks, not a universal debugger. It will not find your O(n²) loop or your bad cache key. It will find, fast and without guessing, whether the box is the problem, the question you need answered before you go read code. Its most important caveat is its whole point, and Gregg states it on the page: low averaged utilisation can hide saturation caused by brief spikes. A CPU 100% busy for 100ms of every second is "10% utilised" on your dashboard and is destroying your p99.

RED, the service sweep.

USE looks at the box from underneath. RED looks at your service from above: Rate (requests/sec), Errors (failures/sec), Duration (the latency distribution). It is Tom Wilkie's formulation, popularised via Weaveworks and Grafana, and it is a deliberate simplification of Google's four golden signals from the SRE book, latency, traffic, errors, saturation, with saturation dropped on the theory that USE covers it from the resource side.

Be honest about what each buys. RED tells you that users hurt and which endpoint. USE tells you which resource is the constraint. Neither tells you why. You need both because they fail in opposite directions: RED alone gives "the API is slow" with no mechanism; USE alone gives "disk is busy" with no idea whether any user cares. Start at RED to establish and scope the problem, drop to USE to find the resource, then drop to the ladder to find the mechanism.

The resource ladder.

Sweep resources in this order, by time to diagnose and frequency, not glamour. It is also the order of cheapness: everything in 1 4 is a file read; only 5 costs you a tracer on a hot path.
CPU, utilisation per core, run queue, steal time. L02, L09.
Memory, available, page cache, swap, reclaim, OOM kills. L06.
Disk, IOPS, throughput, await, queue depth, capacity, inodes. L04.
Network, throughput, drops, retransmits, accept queue overflows, DNS. L07.
Locks and application, mutex contention, thread pools, connection pools, GC. L08.

Saturation shows up as latency long before utilisation looks bad.

This is the killer point, so it gets its own heading. Utilisation is an average over a window. Latency is what a queue does. Not the same physics. Queueing theory says wait time climbs non linearly as you approach full utilisation, at 70% of a single server you already wait more than twice as long as at 0%, and past 80% the curve goes vertical. By the time the dashboard's CPU average looks "concerning" at 85%, your p99 has been on fire for an hour. And if demand is bursty, every real workload is bursty, the average never gets there at all. You get 4 second p99s at 30% mean CPU and a dashboard that swears everything is fine.

Utilisation averages are therefore a lagging, lossy, actively misleading signal for the thing you care about. What you want is a direct measurement of "was work waiting?" That is PSI, Pressure Stall Information, in the kernel since 4.20, and per cgroup under cgroup v2 as cpu.pressure, memory.pressure, io.pressure.

some is the share of time at least one task was stalled on that resource, your latency signal. full is the share of time every non idle task was stalled at once: wasted machine, and on memory the fingerprint of thrashing. (full is not reported for system wide CPU: if everything stalled on CPU, nothing would be running to report it.) are percentages over 10, 60, and 300 second windows; total is cumulative stall time in microseconds, which you diff when you need the spikes the averages smoothed away.

So on CPU means: for 28% of the last ten seconds, something ready to run sat in a queue instead. That is true whether utilisation reads 30% or 90%, and it is the number that correlates with your p99. Read PSI before you read top.

Differential diagnosis: what changed.

A healthy system that became unhealthy did so because something changed, and the search space is smaller than it feels. Run the list out loud: a deploy (yours, a dependency's, a base image rebuild)? a config or flag flip (a deploy that skips your deploy dashboard, which is why they are over represented in incidents)? traffic (volume, shape, a new client, a retry storm amplifying a blip)? a neighbour (same host, NAT gateway, database, AZ)? a certificate or token (expires at a fixed instant, no warning, no correlation to traffic)? a cron or batch job (backups, rotation, index rebuilds)? something filling linearly (disk, inodes, fds, a pool, a queue, these have a predictable time of death, so you can compute when it started)?

Two questions cut the space fastest. Is it this box or all boxes? One box means hardware, a noisy neighbour, a bad disk, a stuck process, an unlucky shard. All boxes means a deploy, a config, a dependency, or traffic. Answer this before anything else; it eliminates half the ladder. Did it start at a round numbered time?, midnight UTC, exactly on the hour, exactly 90 days after a deploy, that is a cron, a cert, a token, or a rotation. Human caused problems start at ragged times; clock caused problems start at clean ones. This one heuristic has saved more hours than any tool here.

Then bisect the request path: client becomes DNS becomes LB becomes your process becomes thread pool becomes downstream becomes DB. Do not walk it end to end; halve it. Time the same request at the LB and at your app. If the LB says 4s and your app says 40ms, the missing 3.96s is in front of you, queue, TLS, accept backlog. One measurement, half the system gone.

The container specific first questions.

Containers break the assumptions every classic performance text was written under. Ask these before the ladder: they are cheap, and they are the answer surprisingly often.

Was it OOMKilled? Exit code 137 is = SIGKILL, and in a container that almost always means the cgroup memory limit. Confirm rather than assume: (the oom kill counter), or the orchestrator's view. The cruelty of a cgroup OOM kill is that SIGKILL cannot be caught, so your app writes no shutdown log, no stack, nothing. Absence of logs is not absence of cause, it is the signature. See L06.

Is it being throttled? Read cpu.stat and diff it, is your throttled period share, and anything above a few percent is shaping your tail. Throttling is invisible to utilisation: a throttled process is not running, so it does not look busy. It looks idle and slow.

Is lying to me? Yes, and this outranks the others., nproc, top, and free are namespaced by mount, not by cgroup, the container sees the host's CPU count and memory, because those files come from the host's procfs while the cgroup limit is a separate mechanism entirely. Your 2 CPU container on a 64 core host reports 64 to nproc, and every runtime that sizes a thread pool from nproc is wrong by 32 no. Truth lives in the cgroup files, not in: gives (quota/period, 2.0 CPUs; means unlimited) and gives bytes or max. Read those, not nproc and free.

(lxcfs fixes this with a FUSE cgroup aware, and modern.NET, the JVM, and Go with automaxprocs read the cgroup directly. Do not assume any of that is true on the box in front of you. Check.)

Is the host or the container the constrained thing? Opposite fixes. Your cgroup at its own limit: raise the limit or use less. A saturated host with your cgroup nowhere near its limit: you are a victim, move, or evict the neighbour. Steal time in vmstat's st column is a third thing: the hypervisor taking CPU from the whole VM. See L09.

The decision tree.

Evidence hygiene.

Everything you do not write down, you will misremember in a direction that flatters you. Timestamps in UTC, always, your box, your laptop, your aggregator, and your colleague in another timezone must agree, and the incident spanning a DST boundary teaches this expensively. Save raw output, not summaries: "CPU looked fine" is worthless in the retro, while is re readable by someone with a hypothesis you have not had yet. Write down what you ruled OUT and how, the highest value and most skipped artifact; "not disk, shows await 0.4ms, %util 3" lets the next person skip a branch and stops you re checking disk at hour three because you forgot. One change at a time, and measure between, because two changes give an uninterpretable result even when it works and you will ship both forever. And keep the log as you go, not after, /. Reconstructing later produces a tidy story rather than a true one.

Correlation vs causation, and the plausible story.

The most dangerous moment in an incident is not confusion. It is the moment a story arrives that explains everything. It is coherent, mechanistically plausible, your colleague nods, everyone relaxes. This is the failure mode, because a story that fits the evidence you happen to have collected is much weaker than it feels. You collected that evidence while already half believing it. There are usually three stories that fit; you generated one, and it was the one nearest your recent memory. The discipline is one sentence: a hypothesis you have not tried to kill is not a diagnosis, it is a guess with a narrative. Make it pay rent by stating it as a prediction of an observation you have not yet made: "if it is cgroup throttling, nr throttled is climbing right now, p99 correlates with throttled periods, and a box without the limit shows no spike at the same traffic." Then go look. If the prediction fails, the story dies and you back up a fork, a good day. If it holds, you have a diagnosis. And beware the correlate that arrived with the cause rather than causing it: your deploy at 14:00 and the spike at 14:00 might both be downstream of the traffic ramp at 14:00 that triggered the deploy's autoscale. The tell is that reverting does not fix it, and you will not know that unless you predicted it in advance.

Knowing when to stop.

Escalate on a trigger you set in advance, not on a feeling, feelings degrade exactly when you need them. Good triggers: the sweep is clean and you have no hypothesis; two hypotheses died and you are out of ideas; 30 minutes in with impact ongoing; the answer is in a system you do not own; you have been awake too long to be trusted with a keyboard. That last one is real, and it is the one people ignore. And a good handoff is not "it's broken, help." It is: impact, quantified (what, since when in UTC, how many users, worsening or not); what you know (the RED and USE numbers, raw output attached); what you ruled out and with which command, the part that saves the next person an hour; live hypotheses, ranked, each with the observation that would confirm or kill it; what you changed, every single thing with timestamps, including what you reverted, especially those; and current state, mitigated or not, is the snapshot preserved, where.

The workflow (copy this).
Decide stabilise vs diagnose, out loud, and snapshot first. If users are hurting: run snapshot.sh, copy it off the box, then mitigate. Log the UTC time of the mitigation, it is a boundary in every graph you read for the next hour.
Run the 60 second checklist. Gregg and the Netflix performance team's opener: a USE sweep compressed into ten commands. Its value is not what it finds, it is what it rules out in one minute.

Add the eleventh line the 2015 checklist predates, and read it first. On a container, add the preamble.
Scope it. One box or all boxes? Started at a round numbered UTC time? What deployed, flipped, expired, or ramped in the hour before? Write the answers down. Sixty seconds, and it routinely eliminates half the tree.
Errors first, then saturation, then utilisation, per resource, down the ladder: CPU becomes memory becomes disk becomes network becomes locks/application. Do not skip a rung because you have a hunch about rung five. The hunch is recency bias in a nice suit.
Form exactly one hypothesis and write down the observation that would kill it. Not "I think it's the DB" but "I think it's the DB; if so, downstream p99 is up and our time in call tracks it; if downstream p99 is flat, this is dead." Then go make that observation.
Change one thing. Measure. Wait a full interval. If the number did not move, revert it, an ineffective change left in place is a confound in every subsequent experiment, and there will be subsequent experiments.
Confirm with the mechanism, not the vibe. "It recovered" is not a diagnosis; things recover on their own, traffic ebbs, caches warm. You are done when you can state the causal chain and point at the counter proving each link.
Write the postmortem while it is fresh, and find the systemic fix. The one line patch is not the fix. The fix is the limit, the alert, the default, or the guardrail that makes the class of failure impossible or at least loud.

Produce the artifact.

Incident. 14:02 UTC. Pager. Dashboards show CPU 31%, memory 40%, no errors, no deploy in six hours. Everything looks fine and everything is slow, the exact shape of incident the averages are worst at.

Step 0, stabilise vs diagnose. Errors are zero, requests complete, it is slow rather than down. Impact real but bounded. Logged decision: diagnose, do not restart. A restart here would have cleared the evidence and fixed it for about eleven minutes.

Step 1, RED.

Rate normal, errors flat, duration up, and p50 fine at 31ms. That detail is the loudest thing on the page: most requests are fast, some are catastrophically slow. That is a queue, not a slow code path. Slow code moves p50 too.

Step 2, scope. All eight pods, not one. Started 13:47 UTC, a ragged time, so not a cron or a cert. No deploy for six hours. So: not one bad box, not the clock, not a code change. Traffic ramped 600/s becomes 900/s at 13:45, two minutes before onset.

Step 3, container preamble. cpu.max reads (quota 200ms per 100ms period = 2.0 CPUs); nproc reads, the host's core count. Discrepancy flagged in the log, not yet used. Step 4, errors first. shows one line: a veth rename from five days ago. The kernel is not complaining, so OOM, disk, and NIC are ruled out, worth exactly the four seconds it cost.

Step 5, saturation, before utilisation.

There it is. For 41% of the last ten seconds something ready to run was waiting for CPU, on a box the dashboard calls 31% utilised. IO pressure is noise. The constraint is CPU, and utilisation was never going to tell me. avg300=22 against avg10=42 also dates the onset: worsening for about five minutes.

Step 6, the wrong hypothesis. The traffic ramp pushed us into a slow downstream, the orders DB. It fits: timing lines up, 900/s is a lot, and "the database" is the answer to most incidents I have personally seen, which is exactly the recency bias I should distrust. Prediction, written before looking: if the DB is the cause, our time in call is up and the DB's own p99 is up.

Prediction failed. Downstream p99 is 14ms and flat, the pool is not exhausted, and 14ms cannot produce a 4s p99 however many times you call it. Hypothesis dead at 14:09Z, logged with the command. This was the most useful 90 seconds of the incident: it removed the answer everybody in the channel was already confident about.

Step 7, back up a fork. CPU pressure high, utilisation low. What makes a process wait for CPU without appearing busy? A process that is not allowed to run. Read the throttle counters twice, ten seconds apart, because the absolute number means nothing.

84 of 100 periods throttled. A 100ms period frozen for its last 60ms adds 60ms to every request in flight, and with the pool oversubscribed some requests eat several periods in a row. That is the 4s tail, and it is invisible to utilisation because a throttled process is not running, so it does not look busy. It looks idle and slow.

Step 8, why burn the quota at 31% average CPU? Because of the nproc discrepancy from step 3.

The chain, end to end: the pool was sized from nproc, which reports the host's 64 cores because is not cgroup aware (L09); 64 runnable workers contend for 2.0 CPUs of quota; they burn the 200ms quota in the first 40ms of each 100ms period; the cgroup freezes for the remaining 60ms; every in flight request eats the stall; averaged over the period, utilisation reads 31% and the box looks idle. The traffic ramp did not cause this, it revealed it. The misconfiguration shipped six hours ago and waited for enough concurrency to matter.

The fix, two changes, deliberately sequenced. First the real one, size the pool from the cgroup, not from, and (.NET honours cpu.max, but the env var was overriding it). Only then the mitigation: cpu.max becomes, giving the burst the headroom it actually needs.

The measurement that proves it, 15 minutes after change 1 alone, at the same 900/s:

Throttled periods 84% becomes 2%. CPU pressure avg10 41.8 becomes 3.1. p99 4.088s becomes 84ms. Note that CPU utilisation barely moved: 31% becomes 34%. The signal that diagnosed this incident and the signal that proved the fix are the same one, and it is not the one on the dashboard.

Step by step trace.

The fork that mattered was hypothesis 1 dying. It was the plausible one, it was the popular one, and it was wrong, and the only reason it died in 90 seconds instead of surviving to the retro is that it was stated as a prediction before the evidence was collected. That is the whole method in one move.

The systemic fix is none of the above. The one line patch is. The fixes that matter: an admission check rejecting any pod whose thread pool sizing exceeds its CPU limit; an alert on fleet wide, which would have paged us at 13:00 when the misconfiguration shipped rather than at 14:02 when users found it; and a base image that reads the cgroup instead of. We shipped all three. The env line prevents this incident. The alert prevents the next thirty.

Pitfalls.

1. Restarting before snapshotting.
Symptom: It recovered. Nobody knows why. It happens again Thursday and you start from zero.
What happens: The restart freed the heap, reset the counters, closed the fds, dropped the sockets, and killed the process holding the answer. You did not fix anything; you moved the incident into the future and paid for it twice.
Fix: snapshot.sh before every mitigation, copied off the box. Ten seconds. Make it a file in the image, not something you improvise at 3am. If the orchestrator will reap the pod, a copy first.

2. Changing two things at once.
Symptom: It works now. In the retro nobody can say which change did it, so both ship permanently.
What happens: You ran an experiment with two independent variables and one observation, which yields zero bits. You now carry a cargo culted config line forever, and it will confound the next incident too.
Fix: One change, one full measurement interval, then the next. If the pressure to do both is real, do both, but write down that you did, and bisect afterwards when it is cheap.

3. Trusting the dashboard's averages.
Symptom: "CPU is at 31%, it can't be CPU." Four hours later, it was CPU.
What happens: Utilisation is a mean over a window and your workload is bursty. A cgroup frozen for 60ms of every 100ms averages to something comfortable. Gregg says this on the USE page itself: low averaged utilisation hides saturation from short spikes.
Fix: Read before top. Read cpu.stat before believing any container's CPU number. Percentiles for latency, never means, a mean latency is a number about no user who has ever existed.

4. The plausible but untested story.
Symptom: A story explaining everything arrives in the first ten minutes, everyone relaxes, and it is wrong.
What happens: You generated one hypothesis, not three, and it was the one nearest your recent memory. Then you collected evidence while believing it, which is how confirmation bias actually operates: not by ignoring contrary evidence, but by never going to look for it.
Fix: Every hypothesis must predict an observation you have not yet made, written down before you look. "If it is the DB, downstream p99 is up." Then go look, and mean it.

5. Reaching for strace on the hot path.
Symptom: You attach strace to the struggling production process. It gets dramatically worse. Now you have two incidents.
What happens: strace uses ptrace, stopping the tracee twice per syscall and round tripping through your tracer, a 10 100 no slowdown on a syscall heavy process. On something already at its limit, that is an outage you caused. Same for an unfiltered tcpdump onto a full disk. See L08.
Fix: Exhaust the free signals first, they are files., wchan, status, ss, PSI, and cgroup counters cost nothing. When you truly need dynamic tracing use eBPF (bpftrace, bcc), which runs in the kernel at a fraction of the cost. If it must be strace: filter hard, bound it, one process.

6. Fixing the symptom and leaving the systemic cause.
Symptom: The same incident, different service name, in six weeks.
What happens: You raised the memory limit. You did not ask why the limit was wrong, why nothing alerted before users did, or why the default lets anyone ship this. You fixed one instance of a class.
Fix: Every postmortem answers three questions beyond the patch: what class of failure is this; what alert would have caught it before a user did; what default or guardrail makes it impossible. The alert is usually worth more than the patch.

7. Ignoring dmesg.
Symptom: An hour profiling an app that the kernel OOM killed, and said so, in a ring buffer, the whole time.
What happens: OOM kills, disk resets, accept queue overflows, and link flaps are announced by the kernel to a buffer nobody reads because it is not in Grafana. Container side it is worse: the kill has no application log at all, because SIGKILL cannot be caught, so the absence of a shutdown log is itself the signature.
Fix: is line two of the checklist for a reason, errors before saturation before utilisation. Use or the timestamps are seconds since boot and useless for correlation. In a container you may need the host's dmesg, or memory.events.

8. Assuming it is your code when the host or a neighbour is the problem.
Symptom: Two hours deep in a profiler. It was steal time. Or a co tenant saturating the same NAT gateway.
What happens: Your mental model has a boundary at your process, so every explanation you generate lives inside it. But your container shares a kernel, a NIC, a disk, and a hypervisor with strangers (L09), and none of that appears in your flame graph.
Fix: "One box or all boxes" as step two, always. Check st in vmstat for hypervisor steal. Compare your cgroup's usage to its limit and to the host's totals, cgroup limited and host saturated are different diseases with opposite cures.

Symptom becomes cause playbook.

Coming from Windows.

Start with what is not different, because the honest answer is: almost nothing. The method is identical. Errors before saturation before utilisation. Stabilise vs diagnose. One change at a time. Predict before you look. You have been doing this in Visual Studio and PerfView already, and nothing about the kernel underneath changes the epistemology of debugging. The tools map cleanly, and knowing the map is most of the transfer:

Four differences worth naming, because they change behaviour rather than vocabulary.

You often get one shot. On Windows the deep habit is: it crashed, grab the dump, restart the service, debug at leisure with a real debugger and full symbols. The dump makes restarting cheap, so restarting first is correct there. On a Linux box, especially a container, you frequently have no dump, no debugger, no symbols, and an orchestrator that will delete the pod in thirty seconds. The evidence is a set of text files that exist only while the process does. That is why "snapshot before you restart" matters far more here. The Windows instinct is not wrong; it just carries an assumption (the dump will be there) that does not hold.

There is no Event Viewer to fall back on. On Windows, when you have no idea, you open Event Viewer and something usually confesses. The nearest equivalents here are dmesg and journalctl, and they are much narrower, dmesg is the kernel's ring buffer only, and your app's logs are wherever you sent them. Nothing correlates them for you. This cuts both ways: less is handed to you, but exposes far more of the kernel's actual state than Windows ever will, in files you can cat. The information is there; you must know its name.

In a container you may not even have a shell. A distroless or scratch image has no bash, no ps, no ss, no cat. fails and you feel blind. The state still exists, it is in the kernel, and the kernel is shared. Reach it from the host, or with / to attach a debug container into the same namespaces, or by reading from the host where the pid differs but the process is the same one (L09). The absence of a shell is an inconvenience, not a wall, but only if you know the state was never in the shell to begin with.

Root is not Administrator, and may be lying. Two habits to unlearn together. Root is a set of capabilities you can hold subsets of (L05), so "run it as root" is neither the fix nor the same question. And the box's self report is untrustworthy in a way Windows never trained you for: nproc and free in a container answer about the host. On Windows, Task Manager tells you about the machine you are on. Here, the machine you are on is a story the mount table is telling you.

Terms used.
USE method, Gregg's resource sweep: for every resource check Utilisation, Saturation, Errors, errors first. Finds 80% of server issues; finds resource bottlenecks, not logic bugs.
RED method, the service sweep: Rate, Errors, Duration, per endpoint. Wilkie's simplification of the four golden signals (latency, traffic, errors, saturation, Google SRE), minus saturation, on the theory USE covers it.
Utilisation, average fraction of an interval a resource was busy. A mean, therefore blind to bursts. The most over trusted number in production. Saturation, work that exists but cannot be serviced, and queues. The thing that becomes latency, and it leads utilisation as an indicator, sometimes by hours.
PSI (Pressure Stall Information), kernel 4.20+, plus per cgroup cpu.pressure etc. under cgroup v2. some = at least one task stalled; full = all non idle tasks stalled. percentages, total in microseconds. Direct saturation measurement.
60 second checklist, Gregg and the Netflix perf team's opening sweep: uptime, top. Its value is what it rules out.
Load average, on Linux, runnable plus uninterruptible (D state) tasks, 1/5/15 minute EWMAs. The D state inclusion is why high load with idle CPU means IO, not CPU.
D state (uninterruptible sleep), blocked in the kernel on IO, cannot be signalled, does nothing. Counts toward load. says where. Steal time (st), a different beast: CPU the hypervisor gave to someone else, a neighbour problem rather than a you problem, invisible from inside your cgroup.
cgroup throttling, CFS bandwidth control: burn your cpu.max quota within a period and you are frozen until the next one. Counted in cpu.stat as nr periods, nr throttled, throttled usec. Invisible to utilisation.
Exit 137, = SIGKILL. In a container, almost always the cgroup OOM killer. Uncatchable, so no shutdown log, the silence is the signature. Evidence destroying operation, any mitigation (restart, rollback, failover, scale out) that removes the state explaining the fault. Snapshot first.
Differential diagnosis, enumerating what changed (deploy, config, traffic, neighbour, cert, cron, something filling linearly) rather than reasoning forward from symptoms.
Blameless postmortem, a write up treating the failure as systemic rather than personal, on the grounds that fear suppresses the reporting you need to improve. Google SRE, Ch. 15.

Going deeper.

Immediately relevant.
Write snapshot.sh, put it in your base image, and rehearse it, run it against a healthy container today and read every file it produces. What you cannot interpret while calm you will not interpret at 3am.
Reproduce the worked incident on purpose: a service whose thread pool reads nproc on a many core host, load it, and watch nr throttled climb while top reports a comfortable number. Seeing the dashboard lie to you once beats reading this section.
Take your last real incident and write the ruled out list you did not write at the time. Notice how many rungs you skipped, and on the strength of what.
Diff 's total across a 10 second window during your worst traffic hour, and compare it to your CPU utilisation graph for the same window. Decide which one you will alert on.

Variations worth building.
An alert on fleet wide. The single highest value alert most container shops do not have: it pages you at misconfiguration time instead of user pain time.
A PSI based saturation alert per cgroup, replacing a CPU utilisation alert. Run both for a month and count how often utilisation was right and pressure was wrong.
A bpftrace one liner answering the question your last incident could not, off CPU time by stack, or syscall latency by process. Build it while calm; it is useless as something you learn mid outage.
A "what changed" endpoint joining deploys, flag flips, cert expiries, and cron schedules on one timeline. Step 3 of the workflow is manual for most teams and should not be.

Further reading.
The USE Method, Brendan Gregg, the source. Read the Linux checklist specifically; the caveat about averaged utilisation hiding spikes is the sentence this lesson is built on.
Linux Performance Analysis in 60,000 Milliseconds, Netflix Tech Blog, the ten commands with the reasoning for each. Written in 2015, still correct; add PSI and the cgroup files yourself.
PSI, Pressure Stall Information (kernel docs), authoritative on some vs full and the field semantics. Short, and it will change what you alert on.
Google SRE Book, Ch. 12: Effective Troubleshooting, the hypothesis and test loop and the explicit naming of the mitigate first tradeoff. The closest thing to a canonical text on the method.
Google SRE Book, Ch. 6: Monitoring Distributed Systems, the four golden signals, from which RED descends; Ch. 15, Postmortem Culture, is why blameless is an engineering decision about information flow rather than a kindness.
Unthrottled: Fixing CPU Limits in the Cloud, Indeed Engineering, the throttling incident from the worked example at fleet scale, including the kernel bug they found and fixed.
Control Group v2 (kernel docs), the authority on cpu.max, cpu.stat, memory.max, memory.events. Read it once and stop guessing at field units.
Linux Performance, Brendan Gregg, the index of tools diagrams and checklists; the eBPF tools map and bpftrace are where you go when the free signals run out (kernel 5.4+ with BTF, which any current distro gives you).

Where this ladder leaves you.

Ten lessons in, you have a real mental model. You know the kernel boundary and that a syscall is the only door through it. You know a process, a file descriptor, an inode, a page, a socket, a namespace, and a cgroup are each a specific object with specific rules, and you know which of them your container is lying to you about. And you now have a method that turns all of it into an ordered sweep instead of a memory test. That is more than most people carry, and it is enough to make you useful in an incident channel rather than a spectator in one.

Be clear eyed about what it is not. This guide gives you the model and the procedure. It does not give you the reps. What separates someone who has read this from someone who has carried a pager for three years is not knowledge, it is having been wrong, at 3am, in front of people, and having watched a confident hypothesis die against a counter that did not care how sure you were. That builds a calibration prose cannot, which is why the worked example includes a failed hypothesis: that part is the job, you cannot skip to the end of it, and you should not claim to have. If someone asks how much production Linux you have run, the honest answer is the honest answer, understanding the model and having operated systems for years are different things, and the gap is exactly what the question is probing. The good news is that this model makes your reps count for much more when you get them: you will read the evidence instead of pattern matching against three anecdotes, and you will learn from an incident rather than merely survive it. That compounds faster than the alternative.

For the next layer up, go where your boxes actually live: (././docker/ index.md) for what an image, a layer, and a build cache really are on top of L04 and L09; (././kubernetes/ index.md) for the scheduler, limits, probes, and the eviction machinery that turns L06 and L09 into pager duty. The rest of the guides are indexed at (./lessons/./ index.md), and (./ index.md) has the full lesson list if you want to pull on a thread, L06 and L09 repay a second reading most, because they sit under nearly every row of that playbook table.


Part 14. Cheatsheet.

Shell / Bash Cheatsheet.

The one screen.

Three answers that separate senior from junior: unquoted $var undergoes word splitting and glob expansion, so can silently delete the wrong thing or explode into multiple args, quote by default, unquote only when you deliberately want splitting; a pipeline runs each stage in a subshell, so leaves the outer count untouched, use to catch failures mid pipe, and process substitution or when you need the loop's side effects to survive; and is not a magic safety net, doesn't fire inside if// conditions or command substitutions, so real scripts still need explicit exit code checks at the points that matter.

Full reference below.

Quoting rules.

Expansions.

Test / conditionals.

Prefer (bash builtin, no word splitting surprises, supports //regex) over POSIX. Use for numeric comparisons, is a string compare and gives the wrong answer.

Loops.

Functions.

positional args, all args (quote as to preserve boundaries), arg count, $0 script name.

Arrays.

Exit codes & set euo pipefail.

does NOT fire for commands that are part of a condition (, ), or inside used as an assignment target in some contexts. Don't rely on it blindly, check exit codes explicitly where it matters.

Redirection & file descriptors.

Pipes & process substitution.

Subshells vs current shell.

grep.

sed.

awk.

find + xargs.

sort / cut / uniq.

jq.

Gotchas.
Unquoted variables word split and glob expand. where tries to remove two files named a and b.txt. Quote everything.
Never parse ls output. Filenames can contain spaces, newlines, and glob characters. Use globs  or.
Pipelines run each stage in a subshell. Variables set inside a loop vanish when the pipe ends. Redirect input instead  or use.
pipefail changes what "failure" means. Without it, exits 0 (only the last command's status counts). With, it exits nonzero if any stage failed.
strips trailing newlines, but not embedded ones, a multi line command output stored in a variable still needs quoting to print correctly.
is bash only; scripts starting may run under dash/POSIX sh where only and no arrays exist. Match the shebang to the features you use.
local return values don't propagate through the return code. reports success, is local's exit status, not the command's. Split the assignment: if you need to check.


Part 15. Debug.

Linux/Unix, Debugging at Staff Level.
The box already knows what is wrong. Debugging at this layer is not detective inspiration, it is a disciplined refusal to guess, a method that survives 3am when your intuition has become a liability.

Everything in the concepts ladder was mechanism. This is method, and method is what actually saves you, because the default human move under pager pressure, change something and see if it helps, destroys evidence and routinely stacks a second incident on top of the first. What follows is how a staff engineer works a Linux incident: the failure modes to expect, the order to look in, how to halve the search space, the nightmare bugs and how to corner them, the false trails that waste afternoons, and the judgment about when to stop root causing and stabilize.

How this layer fails.

The Linux layer has a signature: it fails silently and blames the wrong thing. The characteristic modes, each specific to this substrate:
Death by kernel, no application log. The kernel does violence to your process, OOM kill, SIGKILL, a segfault, and does not tell the process first, because there is nothing to tell after the fact. You get exit 137 and silence. The account exists, but it is in dmesg and memory.events, not your logs. See L06.
The container that ignores SIGTERM. PID 1 inherits no default signal dispositions (L02), so an app that never installs a handler simply ignores the graceful shutdown signal, runs until the 10 second grace expires, and gets SIGKILL'd mid write. Presents as "slow shutdown" and "occasional data corruption on deploy."
Silent queue drops. The accept queue overflows and the kernel drops the SYN ACK (L07). The client sees a timeout; the server logs nothing, because from the application's perspective the connection never arrived. The only witnesses are ss Recv Q and a kernel counter.
The resource that lies. is mostly not namespaced (L08, L09), so inside a container top, free, and nproc report the host's resources. Runtimes size thread pools from the wrong number and then throttle themselves, and every host level dashboard agrees the box is fine.
CPU throttling that reads as "not CPU bound." The cgroup quota is per 100ms period, not a speed limit (L09). Burn the budget in 20ms, freeze for 80. p99 is catastrophic, average utilisation is 30%, and every dashboard says the CPU is idle.
Disk full with nothing on it. A deleted but open file (L04): the link count hit zero but an fd still holds the inode, so the space is not reclaimed. df says full, du says empty, and the gap between them is the bug.
The resolver disagreement. dig works, the app fails, because they walk different resolution paths (L07). Not a paradox, a wrong question error.

The unifying lesson: at this layer, the symptom almost never names the cause, and the cause has almost always written itself down somewhere you have to know to look.

The triage sequence, the first fifteen minutes.

Order is not arbitrary here; each step is chosen to either stabilize the search or eliminate the largest class of causes cheaply. Work it top to bottom.

First: decide stabilize vs diagnose, and snapshot before you touch anything. This is the explicit first decision from L10. If the incident is actively burning users, mitigation comes first, but a restart is an evidence destroying operation, so grab the snapshot before you pull the trigger (see "When to stop," below). You cannot re run a production state you have already rebooted away.

Second: ask what changed, before you ask what is broken. A deploy, a config push, a traffic shift, a certificate rotation, a dependency's incident. Most production failures are correlated with a change, and finding the change is faster than deriving the fault from first principles. Your deploy log and journalctl's timeline are the instruments; the goal is a suspect window.

Third: orient with one glance at saturation, not utilisation. Ten seconds in top, load against core count, the us/sy/wa/st split, the memory line. You are reading for saturation signals: high wa (blocked on disk), nonzero st (hypervisor stealing cycles), load far above cores with low CPU (D state pile up). Saturation shows up as latency long before any utilisation gauge looks alarming, that is the whole reason this step reads pressure, not percentages.

Fourth: if it is container shaped, check the cgroup verdict immediately. In the modern default, the answer is often "throttled" or "OOM killed," and the host tools will actively mislead you. cpu.stat nr throttled and memory.events oom kill settle it in one read. Skipping this step is the single most common way to waste an hour on a host level red herring.

Fifth: localize to one resource with the discriminators. vmstat/iostat/pidstat (discarding the first, since boot sample) to say with a number whether the pressure is CPU, memory, or disk. Only now, with the resource identified, do you commit to the expensive deep dive, strace, perf, spelunking, pointed at the right thing.

The discipline is that you never skip to step five. Every incident where someone spent forty minutes profiling CPU on a disk latency problem is an incident where they jumped past steps three and five.

Localizing the fault, cutting the search space in half.

Bisection at this layer has a few reliable blades:
Bisect the resource ladder. CPU, memory, disk, network, application, the USE method sweep (L10). Each rung you clear with a measurement (not a guess) halves what remains. The order matters because lower resources cause higher level symptoms: swapping (L06) makes everything above it look slow, so clear memory before you suspect the application.
Bisect the boundary: kernel side or userspace side? One strace answers this. If the process is wedged in a syscall, the fault is below the boundary (blocked I/O, a lock, a timeout). If it is burning userspace with few syscalls, strace goes quiet and you graduate to perf, the silence itself is the bisection result.
Bisect the stack, not the app. For a resolution failure, dig versus getent splits the world: agree, and DNS itself is fine and the fault is upstream; disagree, and the fault is precisely in the nsswitch/hosts/search domain logic between them (L07). One comparison eliminates half the possibility space.
Bisect the namespace boundary. For container networking, run ip and your probe inside the target namespace versus on the host (L09). Works on the host and fails inside means the fault is in the namespace wiring, the veth, the route, the bridge, not the network at large.
Bisect time with the change log. If you have a suspect window from "what changed," the fault is almost certainly inside it. Binary search deploys or config versions across that window rather than reading code forward from nothing.

The through line: every good bisection here replaces a belief with a measurement that eliminates half the candidates. If a step does not halve the space, it is not a bisection, it is a guess wearing a lab coat.

The hard bugs.

The intermittent OOM under page cache pressure. A service that reads large files gets OOM killed occasionally, with plenty of "free" memory by naive reading. The trap: page cache counts against the cgroup limit (L06), so a file reading service can be killed for the crime of reading files, and free's available column tells a story that memory.max does not honor. Corner it by reading memory.events and the dmesg OOM report together, and by understanding that reclaimable cache and RSS are both charged to the cgroup, the "free" memory was never free to you.

CPU throttling masquerading as a slow dependency. p99 quadruples, and because the freeze is periodic and brief, it looks like sporadic slowness in whatever the service calls. Engineers chase the downstream dependency for days. Corner it by reading nr throttled before and after a load interval (L09); climbing throttle counts against 30% average utilisation is the confession. The root cause is almost always a thread pool sized from the host's core count inside a small quota.

The deadlock that strace cannot see. Two threads contend on a userspace lock that resolves without a futex syscall, or spin in a busy loop. strace shows nothing, no syscalls, no errors, just a process eating a core in silence. Corner it with perf sampling to get the stack where the time actually goes, or read and wchan to see where each thread is parked. The absence of syscalls is itself the clue that the problem lives entirely above the kernel boundary.

The reparenting / zombie heisenbug. A process leaks zombies (L02) because PID 1 in the container is the app, not an init, and it never reaps orphans reparented to it. The fd or PID table slowly fills; the failure is EMFILE or pids.max hours later, far from the cause. Corner it with ps filtered to Z state and a look at whether PID 1 is a real init, the fix is often a proper init as PID 1, not a code change.

The TIME WAIT / ephemeral port exhaustion cliff. Under high connection churn, new outbound connections start failing all at once as the ephemeral port range fills with TIME WAIT sockets (L07). It is a cliff, not a slope, fine until it is catastrophic. Corner it by counting socket states in ss; a wall of TIME WAIT against a narrow port range is the picture. The honest fix is connection reuse, not resurrecting the long deprecated recycle knobs.

False trails.

Symptoms at this layer that reliably point people at the wrong cause:
"Load average is high, so the CPU is overloaded." Load counts uninterruptible D state tasks, not just runnable ones (L08). Load of 8 on 8 cores can mean the disk is dying, not that compute is saturated. Check wa and iostat before you blame the CPU.
"free shows almost no memory available, we're about to OOM." Most of it is page cache, which is reclaimable. The available column, not free, is the honest number (L06). Chasing a memory leak here leads nowhere because there is no leak.
"dig resolves fine, so DNS is healthy." dig is not the resolver your app uses (L07). is. "dig works" eliminates nothing about the application's actual resolution path.
"Average CPU is 30%, so it is not CPU bound." The average hides the periodic throttle freeze (L09). Averages are the enemy of throttling diagnosis; nr throttled is not.
"The mode bits are right, so it can't be permissions." The permission check is a chain of independent gates ANDed together, discretionary bits, then capabilities, then the LSM, then seccomp (L05). Correct mode bits with an EACCES means something further down the chain denied you, and it wrote about it in the audit log.
"RSS is climbing, so we have a memory leak." Allocator arenas grow RSS by design and plateau (L06). A leak grows without bound; arena churn levels off. One snapshot cannot tell them apart, you need the trend, and you need PSS from smaps rollup, not RSS, when pages are shared.
"The first line of vmstat/iostat shows the problem." That line is a since boot average, not the current interval. The truth starts on the second sample; reading line one as "now" invents phantom problems.

When to stop debugging.

The hardest staff judgment is knowing that root cause is not the priority, restored service is. You stop diagnosing and stabilize when: the incident is actively harming users and you have a mitigation with acceptable risk; you have gathered enough evidence to reproduce or investigate offline; or continued live diagnosis itself threatens stability (attaching strace to a hot path, as L08 warns, can cause the incident). Mitigate first is almost always correct.

But mitigation destroys evidence, so the staff move is to preserve the witness before you stabilize. Before the restart that will erase the state:
Snapshot the volatile evidence. Save the dmesg output, the relevant files (status, maps, stack), the cgroup counters (cpu.stat, memory.events), the ss socket state, and a ps census. These vanish on reboot and cannot be reconstructed.
Capture one trace if it is cheap and safe. A brief or a short perf sample on the suspect process, if it will not deepen the incident, a few seconds of evidence can save a day of guessing after the state is gone.
Record the timeline. What changed, when the symptom started, what you observed, what you did. The postmortem depends on this and memory does not survive an all nighter.

Then mitigate, restart, roll back, shed load, fail over, and move the diagnosis off the critical path. Close the incident with the systemic fix (L10): the limit, the alert, the corrected default, the proper init as PID 1, not the one off patch that makes this instance go away while leaving the next one armed. And hold every hypothesis to the standard of tested, not plausible: the fix you cannot prove with a measurement is a story, not a solution.

See also.
tools.md, the instruments each move above reaches for, and their blind spots
concepts.md, the mechanism ladder underneath every failure mode here
L10: production debugging, the systematic method, the method this playbook operationalizes
L08: observability, /proc, strace, and tracing, how to read the evidence the box has already written down
Docker, Containers, the abstraction whose PID 1 and overlayfs behaviours these failures explain
Kubernetes, Container Orchestration, what a resources.limits block actually does to a process down here


Part 16. Tools.

Linux/Unix, Tools.
The box is always telling you what is wrong. These are the instruments that make it audible, and the discipline of reaching for the right one before you have burned an hour on the wrong one.

Every tool here is, at bottom, a formatter over the kernel state you learned to read directly in L08. That is the mental frame to carry: you are never guessing what the box feels, you are reading what it has already written down in, in the cgroup files, in the ring buffers. A junior operator runs tools. A staff engineer runs the right tool at the right altitude and knows, before the output scrolls, what a healthy answer looks like.

The toolbox at a glance.

Core tools, deeply.

top / htop, the orientation glance, not the diagnosis.

What it is. A live formatter over that ranks processes by a resource and shows you the system aggregates at the top.

How a staff engineer actually uses it. Not to "see what's slow", to read the header line and leave. The load average triplet against the core count, the CPU breakdown (us/sy/wa/st), and the memory line are the entire value. High wa means you are blocked on disk, not compute. Nonzero st (steal) means the hypervisor is taking your cycles and nothing you do inside the box will help. A load of 16 on 8 cores with CPU at 30% is the classic tell that your "load" is uninterruptible D state tasks waiting on I/O, not runnable work, exactly the correction from L08. You are in and out in ten seconds with a direction, not an answer.

One power move. Sort by memory and watch the trend across a few refreshes rather than reading one frame, a leak announces itself as monotonic RES growth, whereas allocator arena churn plateaus. A single snapshot cannot tell those apart; three can.

Blind spot. It reads the host's, which is mostly not namespaced. Inside a container it will cheerfully show you the host's cores and the host's memory, so its percentages are computed against the wrong denominator. It cannot see your cgroup limit at all, for that you must read the cgroup files directly., ground truth for one process.

What it is. The kernel's own live record of a single process, exported as readable files: status, cmdline, maps, smaps rollup, limits, io, stack, wchan.

How a staff engineer actually uses it. This is where you go when a tool's summary is not enough and you need the primary source. status gives you the true state, the real/effective uids, and the voluntary/involuntary context switch counts (a process being preempted constantly looks very different from one yielding constantly). limits settles "is it hitting RLIMIT NOFILE" without argument. wchan and stack tell you what the process is blocked in when it is stuck in D state. smaps rollup gives you PSS, the only honest per process memory number when pages are shared. You read files here precisely because every higher tool is a lossy formatter over them.

One power move. turns a leak into a photograph: you see every open descriptor, where it points, and you can count them against limits. A deleted but open file shows up as, which is the disk full smoking gun from L04.

Blind spot. It is a point in time snapshot with no history and no rates, it tells you state, never trend. And because is not namespaced, a process's view of inside a container includes host wide files that lie about resources.

ps, the census.

What it is. A one shot snapshot of the process table: states, parentage, credentials, start times.

How a staff engineer actually uses it. For the relationships and the states, not the resource numbers. You use it to find the zombie (Z) and prove nobody is reaping it, to find the D state process wedged on I/O, to trace the parent chain and discover that your app is PID 1 and therefore inherits none of the default signal dispositions from L02. It answers "who is whose parent" and "what state is everyone in," which top blurs.

One power move. Filter to state and sort by start time to spot the process that has been wedged the longest, the oldest D state task is usually closest to the root cause, not the newest.

Blind spot. It is a still photograph. Rates, throughput, and any sense of change are invisible; a process pegging a core and one asleep can look identical in a single frame if you are not reading the state column.

vmstat / iostat / pidstat, the resource discriminators.

What they are. Sampling tools that print one line per interval, turning state into rate.

How a staff engineer actually uses them. This trio answers the question top only gestures at: which resource. shows you run queue depth, blocked count, swap in/swap out, and the same wa/st split over time, sustained si/so means you are swapping and everything else you measure is downstream of that. gives you per device utilisation and, more importantly, await (latency) and queue depth, so you can say "the disk is saturated" with a number instead of a feeling. pidstat attributes it all back to a PID. You run these to localize to a resource before you commit to a deep dive, so you do not spend forty minutes profiling CPU on a problem that was disk latency the whole time.

One power move. Always discard the first sample. The first line of these tools is a since boot average, not the current interval, reading it as "now" is a rookie misread that points people at phantom problems. The truth starts on line two.

Blind spot. They are per resource and system or process scoped, but they do not know why, they will tell you the disk is at 100% util, not which query or which file is driving it. And in a container they read host devices, so per device numbers may include noisy neighbors you cannot see.

dmesg, the kernel's own confession.

What it is. The kernel ring buffer: OOM kills, segfaults, filesystem errors, hardware resets, seccomp denials.

How a staff engineer actually uses it. This is the first place you look when something died silently, because the kernel writes here when it does violence to your process and does not bother telling the process first. The OOM report is the crown jewel, it names the killed PID, the cgroup, the RSS at death, and the oom score adj that selected the victim. Reading it line by line, as in the L06 handle, converts "exit 137 and silence" into a full account of who died and why.

One power move. Use the timestamped, human readable form  so you can line kernel events up against your incident timeline, a filesystem remount read only event three minutes before the outage is the whole story, but only if you can see its wall clock time.

Blind spot. It is a ring buffer, it overflows, and on a busy or long lived box the event you need may already have scrolled off. It also has no notion of your application's logic; it reports kernel visible violence, not a bad SQL query.

strace, the syscall X ray, used with a scalpel.

What it is. A ptrace based tracer that prints every syscall a process makes, its arguments, and its return value including the exact errno.

How a staff engineer actually uses it. Surgically and briefly, never casually. When a process is stuck, strace shows you the syscall it is blocked in right now, a read on an fd that never returns, a connect timing out, a futex deadlock. When it fails mysteriously, strace shows you the failing call and the real errno, which is often "ENOENT on a config file you did not know it wanted." The count mode  is the high value production use: it summarizes which syscalls dominate without printing every one, turning "it's slow" into "it is making four million stat calls," the exact move in the L08 handle.

One power move. Attach to an already running stuck process, capture a few seconds, and detach, you get the wedged syscall without restarting and destroying the state. But do it on one process, briefly.

Blind spot, and it is a dangerous one. strace traps into the kernel on every syscall, slowing the target by one to two orders of magnitude. Attaching it to a hot production path is how you cause the incident you were investigating. It also cannot see anything that is not a syscall, a busy loop in userspace, a bad algorithm, lock contention resolved without a futex call are all invisible. When strace is too expensive or too blind, you graduate to perf and bpftrace.

lsof, the fd and file accountant.

What it is. A lister of open files, sockets, and descriptors across the system, or for one process.

How a staff engineer actually uses it. To answer ownership questions that nothing else answers cleanly: who holds port 8080, who is keeping that deleted 40GB log file alive and eating the disk, which process leaked itself up to EMFILE. It bridges L03 and L04, fds and inodes made visible in one view.

One power move. lists exactly the files whose link count has dropped to zero but are still held open, the deleted but open disk leak, found directly instead of inferred, so you can reclaim the space by truncating through.

Blind spot. It is a snapshot and it can be slow on a busy box because it stats a great deal. It tells you that an fd is held, not the application level reason it was never closed.

ss, the socket truth.

What it is. The modern socket statistics tool; the successor to netstat that reads the kernel's socket state directly.

How a staff engineer actually uses it. For the queues, which is where the non obvious network incidents live. on a listening socket shows Recv Q and Send Q, and on a listener those columns mean the current accept queue depth and the configured backlog. A Recv Q pinned at the backlog is accept queue overflow, the silent SYN ACK drops from L07 that make clients time out while the server logs nothing. You also reach for it to count TIME WAIT sockets when you suspect ephemeral port exhaustion, and to prove whether a service bound or.

One power move. Watch the listener's Recv Q under load; if it climbs to the backlog and the kernel's listen overflow counter increments in lockstep, you have proven overflow rather than guessed it, the exact witness pair the L07 handle asks you to catch.

Blind spot. It shows socket state, not packet level reality on the wire, for retransmits, RSTs, and handshake failures you drop to tcpdump. And it cannot tell you why the app is not accepting fast enough, only that it is not.

ip, the network config source of truth.

What it is. The canonical tool for interfaces, addresses, routes, and namespace wiring.

How a staff engineer actually uses it. To settle what the stack actually believes, especially inside the namespace maze from L09. Which interface owns which address, whether a route to the destination even exists, whether the veth pair is up and wired to the bridge. "The container can't reach the internet" is nearly always a missing route or a down interface that ip shows you in one line.

One power move. Run it inside the target network namespace rather than the host's, the host's view is healthy and irrelevant; the namespace's view is where the missing route lives.

Blind spot. It shows configuration and link state, not whether packets are actually flowing or being dropped by a firewall rule elsewhere. Config can be perfect while a filter silently drops traffic.

dig / getent, and why you need both.

What they are. dig queries a DNS server directly; runs the resolution path your application actually uses.

How a staff engineer actually uses them. Together, as a differential. The trap from L07 is that dig talks straight to DNS while your app calls getaddrinfo, which consults nsswitch.conf, may check first, applies search domains from resolv.conf, and behaves differently under glibc versus musl. So "dig works, app fails" is not a paradox, it means you asked the wrong resolver. asks the right one, the same path the app walks, and its answer is the one that actually matters.

One power move. When they disagree, the gap is the diagnosis, the difference between them is the nsswitch/hosts/search domain logic, and now you know exactly which of those to inspect.

Blind spot. Neither shows you resolver caching behavior or the amplification that turns one lookup into five, for that you watch the actual queries with tcpdump on port 53 or trace getaddrinfo.

cgroup files, the container verdict.

What they are. The cgroup v2 control and accounting files: cpu.stat, cpu.max, memory.max, memory.high, memory.events, pids.max, io.max.

How a staff engineer actually uses them. As the only honest source for container resource questions, because top and free lie inside a container. cpu.stat's nr throttled and throttled usec are the witness for the single most misdiagnosed modern production condition, CPU throttling, from L09, where a service with a one CPU quota and a host sized thread pool burns its budget in 20ms and freezes for 80. memory.events' oom kill counter and memory.max corroborate the dmesg OOM story from the inside. When every dashboard says "not CPU bound" and the p99 is still catastrophic, these files are where the truth lives.

One power move. Read nr throttled before and after a load interval; if it climbs while average CPU utilisation sits at 30%, you have caught throttling red handed, the evidence the whole industry's dashboards routinely miss.

Blind spot. They tell you the limit was hit, not whether the limit is wrong, that judgment (is the quota too low, or is the thread pool sized from the wrong core count) is yours to make. And they are cgroup v2 paths; a v1 host arranges the same information differently.

perf / bpftrace, deep profiling that survives production.

What they are. perf samples stacks and hardware counters at low overhead; bpftrace and the bcc tools run small eBPF programs in the kernel to answer targeted questions.

How a staff engineer actually uses them. When strace is too slow or too blind. perf sampled at a modest rate gives you a flame graph of where CPU time actually goes, including the userspace busy loops strace cannot see, at an overhead you can run on a live box. eBPF lets you ask a precise question ("histogram of read latency on this device," "who is calling this function and how often") and pay almost nothing, because the aggregation happens in the kernel and only the summary crosses to userspace.

One power move. Reach for an existing bcc tool before writing a bpftrace one liner, the common questions (block I/O latency, run queue latency, TCP retransmits) already have purpose built, battle tested tools, and the incident is not the time to debug your own tracer.

Blind spot. eBPF's safety and availability depend on kernel version and configuration; an older or locked down kernel may not offer the probe you want. And sampling profilers show you where time goes statistically, not a deterministic trace of one specific slow request.

Choosing under pressure.

"A container died with exit 137 and no logs." first, the OOM report names the victim, the cgroup, and the RSS at death. Then the cgroup memory.events oom kill counter to confirm it was the cgroup killer, not the global one. Do not start with strace; the process is already dead. See L06.

"p99 latency tripled but CPU sits at 30%." Suspect throttling before anything else. cpu.stat nr throttled is the direct witness; if you are not in a container, vmstat and iostat to find the saturated resource, because saturation shows up as latency long before any utilisation gauge looks alarming. This is the L10 reflex: read pressure, not percentages.

"Clients time out connecting, the server logs nothing." on the listener, Recv Q pinned at the backlog is accept queue overflow, the silent SYN ACK drops from L07. The server is genuinely blind to this, so the socket queue is your only witness.

"The disk is full but nothing is on it." du disagrees with df because a daemon holds an fd to a deleted file. finds it directly; reclaim by truncating through. See L04.

Setup that pays rent.

The staff move is that the incident is not the time to add instrumentation, you configure the box to preserve evidence before you need it, so the 3am version of you inherits a witness instead of a mystery.
Persist the kernel log across reboots. A ring buffer that scrolls away, or an OOM report lost to a restart, is evidence you will wish you had. Configure journald to keep kernel messages on durable storage so dmesg's story survives the very reboot the incident triggers.
Fix stdio buffering before it eats your logs. The L03 trap, stdout silently switches to block buffered the moment it is a pipe rather than a terminal, so logs vanish under until the process flushes or dies. Force line buffering (or unbuffered output) in your runtime before an incident, or you will be debugging blind precisely when you cannot afford to.
Set oom score adj deliberately. Decide now which process should die first under memory pressure. The OOM killer will make the choice for you if you do not, and its default heuristic may pick your most important process. Adjusting the score is how you make the sacrifice predictable.
Right size thread pools from the cgroup, not the host. The L09 throttling disaster is a configuration bug you can prevent: a cgroup unaware runtime reads the host's core count from and sizes its pool for 64 cores inside a one CPU quota. Configure the runtime to honor the cgroup CPU limit before you deploy, and the throttling incident never happens.
Instrument saturation, not just utilisation. Pressure Stall Information (PSI) shows resource contention as it begins, long before a utilisation percentage looks alarming. Wire PSI and the cgroup accounting counters into your dashboards ahead of time, because the entire argument of L10 is that saturation is the early signal and percentages are the lagging one.
Keep the deep tools installed and permitted. perf, bpftrace, and the bcc suite need kernel features and privileges that a locked down image may not grant. Confirm they work on a healthy box during business hours, the incident is not the moment to discover your production kernel was built without the probe you need.

For the vocabulary behind every term here, see concepts.md and the dictionary. For the method that decides which instrument to pick up and in what order, see debug.md.


Part 17. Dictionary.

Linux/Unix, Systems Programming and Production Operations: Exhaustive Dictionary.
Alphabetically sorted glossary of every significant term of art in this guide. Each entry is defined plainly in 1, 3 sentences with a brief example where it clarifies. Specifics such as default buffer sizes, sysctl names, and cgroup file layouts drift between kernel versions and distros, they are stated qualitatively where they are likely to change. Verify current figures against the kernel documentation, man7.org, and the box in front of you.

A.

ABI (Application Binary Interface)
The binary level contract between two pieces of compiled code, register usage, calling convention, struct layout, syscall numbers. Linux's kernel ABI is stable by policy ("we do not break userspace"); userspace library ABIs like glibc's are not, which is why a binary built on a new distro often fails on an old one.

Accept queue
The kernel queue of fully established TCP connections waiting for the application to call accept. If it overflows, the kernel silently drops the connection and the client sees a timeout while the server logs nothing. Visible as on a listening socket in.

ACL (Access Control List)
An extension to the classic owner/group/other permission bits allowing per user and per group entries on a file (getfacl, setfacl). More expressive than mode bits, less commonly used, and easy to miss when debugging a permission denial.

Address space
The range of virtual addresses a process can use, private to that process and mapped to physical memory by the kernel via page tables. Two processes can hold the same virtual address pointing at entirely different physical memory.

Ambient capability set
A capability set that survives execve of a non setuid, non file capability binary, filling a long standing gap where capabilities were otherwise lost across exec. Requires no new privs.

Anonymous memory
Memory not backed by a file, heap, stack, MAP ANONYMOUS mappings. When under pressure, the kernel can only reclaim it by swapping it out; with swap disabled, it cannot be reclaimed at all, which is why anonymous growth leads to OOM kills.

AppArmor
A Linux Security Module that confines programs by path based profiles. Like SELinux, it is an independent gate ANDed with the normal permission check, so it can deny access that the mode bits allow.

available (in )
The kernel's estimate of memory obtainable without swapping, accounting for reclaimable page cache. It is the only column in free worth reading; free proper is misleading because page cache is not a loss.

B.

Backlog
The argument to listen requesting an accept queue depth. The effective value is capped by net.core.somaxconn, so the smaller of the two wins, a common reason a large backlog in application code has no effect.

Bind mount
A mount that grafts an existing directory tree onto another point in the filesystem, making the same files visible at two paths. The mechanism behind container volumes.

Block buffering
stdio's default buffering mode when stdout is not a terminal: output accumulates in a userspace buffer (typically a few kilobytes) before being written. This is why logs vanish when piped and reappear under a TTY, and why a crash loses the buffer entirely.

Bounding capability set
A per process ceiling on which capabilities can ever be acquired, including across exec. Dropping a capability from the bounding set is irreversible for that process and its descendants.

bpftrace
A high level tracing language built on eBPF, suitable for one liners against live production traffic. The safe modern alternative to attaching strace to a hot process.

C.

Capability
One of roughly forty discrete privileges the kernel carved out of "root can do anything", CAP NET BIND SERVICE, CAP SYS ADMIN, CAP NET RAW, and so on. Granting a capability instead of root is the correct way to let a non root process do one privileged thing.

CAP SYS ADMIN
The capability that accumulated so many unrelated privileges it is effectively equivalent to root. Treat any request for it as a request for root.

cgroup (control group)
A kernel mechanism that limits, accounts for, and isolates the resource usage of a group of processes, CPU, memory, I/O, PIDs. Cgroups control what a process can use; namespaces control what it can see.

cgroups v2
The unified hierarchy rewrite of cgroups, default on current distributions, with v1 deprecated. Key files include cpu.max, cpu.stat, memory.max, memory.high, memory.current, memory.events, and pids.max.

chroot
An older mechanism that changes a process's apparent root directory. Weaker than a mount namespace with pivot root and not a security boundary on its own.

Controlling terminal
The terminal a session is attached to. When it goes away, the kernel sends SIGHUP to the foreground process group, which is why background jobs die when you close the SSH session, and why nohup, setsid, disown, and tmux exist.

Copy on write (COW)
Sharing memory pages between processes read only and copying a page only when one of them writes. Makes fork cheap; also the mechanism behind overlayfs's writable layer.

Core dump
A snapshot of a crashed process's memory written to disk (subject to RLIMIT CORE and kernel.core pattern). Frequently disabled by default, which you discover at the worst moment.

cpu.max
The cgroups v2 file expressing a CPU quota as an amount of runtime per period (commonly 100ms). It is a quota, not a speed limit, burn it early in the period and the group is frozen for the remainder.

CPU throttling
The forced stall that occurs when a cgroup exhausts its cpu.max quota before the period ends. Produces catastrophic p99 latency with unremarkable average CPU utilisation; diagnose via nr throttled and throttled time in cpu.stat.

D.

D state (uninterruptible sleep)
A process state indicating a blocking kernel operation, usually storage or network filesystem I/O, during which the process cannot be killed, not even by SIGKILL. Counts toward load average, which is why load can be high with idle CPUs.

DAC (Discretionary Access Control)
The classic uid/gid/mode bits permission model, "discretionary" because the owner controls it. The first gate in the permission chain; capabilities, LSMs, and seccomp are additional gates ANDed after it.

dmesg
The kernel ring buffer, the kernel's own account of what it did, including OOM kills, segfaults, and hardware errors. Use for human timestamps. It is ground truth when application logs are silent.

dup2
The syscall that makes one file descriptor number refer to the same open file description as another, closing the target first if needed. The mechanism underneath every shell redirection.

E.

eBPF
A kernel side virtual machine that runs verified, sandboxed programs attached to kernel events, enabling low overhead production tracing with in kernel aggregation. The reason strace's overhead is no longer an acceptable excuse.

EACCES
The errno for permission denied. Because permission is a chain of gates, EACCES with correct looking mode bits means something further down, capabilities, an LSM, seccomp, denied it.

EINTR
The errno returned when a blocking syscall is interrupted by a signal. Either restart the call, or install the handler with SA RESTART and let the kernel restart it for you.

EMFILE
The errno for "too many open files", the process hit RLIMIT NOFILE. Usually an fd leak; find it with and.

Ephemeral port
A short lived local port the kernel assigns to outbound connections, drawn from net.ipv4.ip local port range. Exhausting the range under high connection churn produces connection failures that look like a remote problem.

errno
The thread local variable libc sets when a wrapped syscall fails. The kernel itself returns a negative error code in a register; the libc wrapper converts that into a return plus errno.

EXDEV
The errno from rename across a filesystem boundary. rename is only atomic within one filesystem, which is why the write temp then rename idiom requires the temp file to live on the same mount as the target.

Exit code
The 8 bit status a process returns. 0 is success; 128+N conventionally indicates death by signal N (so 137 is SIGKILL, commonly an OOM kill); 127 is command not found; 126 is found but not executable.

F.

File descriptor (fd)
A small non negative integer indexing a per process table of open files. fd 0, 1, and 2 are stdin, stdout, and stderr by convention. On Linux a socket is also an fd, which is why the same read/write/close vocabulary works on it.

fd table
The per process array mapping fd numbers to open file descriptions. Duplicated on fork, but the entries point at the same open file descriptions, which is why parent and child share offsets.

fork
The syscall that creates a new process as a copy on write clone of the caller, returning 0 in the child and the child's PID in the parent. Paired with exec to launch programs; the gap between them is where the child rearranges its fds.

fsync
The syscall that forces a file's buffered writes to durable storage. Durability also requires fsync on the directory after a rename, or the new name may not survive a power loss.

G.

getaddrinfo
The libc function applications actually call to resolve names. It consults nsswitch.conf, resolv.conf, and search domains, which is why its result can differ from dig's. exercises the same path.

glibc
The GNU C Library, the default libc on mainstream distributions. Uses symbol versioning, which is the direct cause of "GLIBC 2.xx not found" when running a binary on an older system than it was built on.

H.

Hard link
An additional directory entry pointing at an existing inode, indistinguishable from the original name. Cannot cross filesystems and cannot target directories. Increments the inode's link count.

I.

Inode
The on disk structure that is the file: metadata, permissions, link count, and pointers to data blocks. The filename is merely a link to it. Inodes are a finite resource, can read 100% while df shows free space.

ioctl
The catch all syscall for device specific operations that do not fit read/write. The honest admission that "everything is a file" does not cover everything.

J.

journald
systemd's structured logging daemon, queried with journalctl. Storage may be volatile (lost on reboot) unless exists, and it will silently rate limit a chatty service, dropping the logs you need.

K.

Kernel space / user space
The privilege split: kernel space owns hardware and runs in a privileged CPU mode; user space asks for everything via syscalls. Crossing the boundary is the fundamental cost model of systems programming.

L.

Line buffering
stdio's buffering mode when stdout is a terminal: flush on every newline. Switches to block buffering on a pipe, which is the mechanism behind the "my logs disappeared" class of bug.

Load average
The 1/5/15 minute averages of runnable plus uninterruptible tasks. It is not CPU utilisation, a load of 8 on 8 cores may mean the disk is saturated. This is the single most widely misread number on a Linux box.

LSM (Linux Security Module)
The framework hosting SELinux, AppArmor, and others: an additional access check applied after the normal permission check. Its denials appear in the audit log or dmesg, not your application log.

lsof
Lists open files by process. finds deleted but open files, the fix for "disk full but du shows nothing." finds who holds a port.

M.

Major page fault
A page fault requiring disk I/O to satisfy. Distinguished from a minor fault (satisfiable from memory). A rising major fault rate is the honest signal that you are thrashing.

memory.high
The cgroups v2 soft limit: exceeding it triggers reclaim and throttling rather than an OOM kill. Underused, it converts a hard crash into a slowdown you can observe.

memory.max
The cgroups v2 hard memory limit. Exceeding it invokes the cgroup OOM killer. Includes page cache, which is why a file reading service can be killed for reading files.

mount namespace
The namespace type that gives a process a private view of the filesystem tree. Combined with pivot root and overlayfs, it is what makes a container appear to have its own root filesystem.

musl
A lightweight libc implementation, notably used by Alpine Linux. Differs from glibc in resolver behaviour, thread stack sizes, and allocator characteristics, which is why "works on Debian, fails on Alpine" is a real and recurring category of bug.

N.

Namespace
A kernel mechanism giving a process a private view of some global resource. Types include mount, PID, network, IPC, UTS, user, cgroup, and time. Namespaces control what a process can see; cgroups control what it can use.

ndots
A resolv.conf option setting how many dots a name must contain to be tried as is before search domains are appended. Kubernetes commonly sets, causing several failed lookups before every external resolution, real latency and real DNS load.

no new privs
A process flag guaranteeing that no execve can grant additional privilege, disabling setuid escalation for the process and its descendants. Required for ambient capabilities and for unprivileged seccomp.

nsswitch.conf
The configuration deciding which sources, files, dns, and others, libc consults for name lookups, and in what order. The reason and dig can legitimately disagree.

O.

O APPEND
An open flag making each write atomically seek to end of file and write. The correct way for multiple processes to share a log file; a manual seek then write races.

O CLOEXEC
An open flag closing the fd automatically on exec. Without it, fds leak into every child, which causes both security exposure and hangs (a leaked pipe write end means the reader never sees EOF).

OOM killer
The kernel's mechanism for freeing memory when allocation promises come due and cannot be met, it selects a victim by oom score and kills it. It exists because of overcommit; it is a consequence of a design decision, not a malfunction.

oom score adj
The per process knob biasing OOM victim selection, from 1000 (effectively exempt) to 1000 (kill first).

Open file description
The kernel object shared between fds created by dup/dup2/fork, holding the file offset and status flags. The middle level of the three level fd model, and the reason shared offsets behave the way they do.

Overcommit
The kernel's practice of granting more memory than it can back, on the correct assumption that most of it will never be touched. Makes malloc failure essentially theoretical and an OOM killer essential.

overlayfs
A union filesystem stacking a writable upper layer over read only lower layers, with copy on write on first write. The mechanism behind container image layers and the writable container layer that fills host disks.

P.

Page cache
The kernel's cache of file contents in otherwise free memory. Free memory is wasted memory, so the kernel fills it, and it counts against a cgroup's memory limit, which surprises people.

Page fault
The trap taken when a process touches a virtual page not currently mapped to physical memory. Minor faults are satisfied from memory; major faults require I/O.

PID 1
The first process, ancestor of everything, and the reaper of orphans. Uniquely, it has no default signal dispositions, so a PID 1 with no SIGTERM handler ignores it, which is the root cause of containers that take ten seconds to die.

PID namespace
The namespace giving a process tree its own PID numbering, so the container's PID 1 is some other PID on the host. Visibility is one way: the host sees in, the container cannot see out.

Pipe
A unidirectional kernel ring buffer with an EOF protocol. Writing to one whose read end is closed raises SIGPIPE; this is how head stops its producer, and how your service dies unexpectedly.

pivot root
The syscall that replaces a mount namespace's root filesystem. The real mechanism behind a container's apparent root, and stronger than chroot.

PSI (Pressure Stall Information)
The interface reporting how much time tasks were stalled waiting on CPU, memory, or I/O. The saturation signal that reads correctly, unlike utilisation gauges.

PSS (Proportional Set Size)
A memory metric dividing each shared page's cost among the processes sharing it, so PSS values sum honestly across processes. Available in. Use it instead of summing RSS.

ptrace
The syscall underlying strace and debuggers, allowing one process to observe and control another. Stops the target on every traced event, which is why strace can slow a process by orders of magnitude.

R.

RED method
A service level sweep: Rate, Errors, Duration. Complements USE, which is resource level.

rename
The syscall that atomically replaces a name within one filesystem, the basis of safe file updates. Returns EXDEV across filesystems, and needs a directory fsync afterward for durability.

RLIMIT NOFILE
The per process limit on open file descriptors. Hitting it yields EMFILE, a common failure mode for servers with fd leaks or high connection counts.

RSS (Resident Set Size)
The physical memory currently occupied by a process, including shared pages, counted in full for every process sharing them. Summing RSS across processes therefore overcounts; use PSS.

S.

Saturation
The degree to which a resource has queued work it cannot service immediately. It manifests as latency long before utilisation looks alarming, which is why it, not utilisation, is the signal that catches problems early.

seccomp bpf
A filter restricting which syscalls a process may make. Container runtimes apply a default profile blocking a substantial set of rarely needed calls, and a seccomp denial can look like an inexplicable error deep in a library.

SELinux
A mandatory access control LSM using labels and policy. Its denials are invisible to your application logs, check getenforce, dmesg, and the audit log before concluding the mode bits are wrong.

Session / process group
Process groupings used for job control and signal delivery. The unit SIGHUP is delivered to when a controlling terminal disappears.

setuid
A file bit causing a program to run with the file owner's uid rather than the caller's. The classic privilege escalation mechanism, largely superseded by file capabilities for narrow grants.

Signal
An asynchronous notification delivered to a process, carrying essentially no payload. Each has a default disposition; SIGKILL and SIGSTOP cannot be caught, blocked, or ignored.

SIGPIPE
The signal raised when writing to a pipe or socket whose peer has closed. Its default disposition is termination, which is why a producer dies silently when its consumer exits.

SIGTERM
The polite termination request. Catchable, which is the entire point, and exactly why a PID 1 that does not handle it turns a graceful shutdown into a ten second wait followed by SIGKILL.

Sticky bit
A directory bit restricting deletion to a file's owner, regardless of directory write permission. Why is world writable without being a free for all.

strace
The syscall tracer. It shows the kernel boundary directly, which makes it the best teaching tool in this guide and a genuine production hazard on a hot path. Use for a summary; use eBPF on live traffic.

Symbolic link (symlink)
A file whose contents are a path to another file, resolved at lookup time. Unlike a hard link it can cross filesystems and point at directories, and it can dangle.

SYN queue
The kernel queue of half open TCP connections awaiting handshake completion, distinct from the accept queue. The first of the two queues behind listen.

Syscall
The mechanism by which user space requests a service from the kernel: a trap instruction carrying a call number and arguments, returning a value where negative indicates an error code. The boundary everything crosses.

T.

TIME WAIT
The state a TCP connection's initiating side holds after closing, ensuring stray segments cannot corrupt a later connection reusing the tuple. Large counts almost always indicate a connection pooling problem rather than a sysctl to tune; tcp tw recycle was removed and is not the answer.

tmpfs
A filesystem living in memory (and swap, if present). Fast, volatile, and counted against the memory limit of whatever cgroup it belongs to, which occasionally causes an OOM kill nobody expected.

TOCTOU (Time Of Check to Time Of Use)
The race between validating a path and acting on it, exploitable via symlink swaps. Mitigated by operating on fds, openat, O NOFOLLOW, rather than re resolving paths.

U.

uid / gid
Integer user and group identifiers. The kernel compares these numbers and knows nothing about names; is a userspace lookup, which is why uid 1000 works in a container with no passwd entry and why bind mount ownership looks wrong.

unlink
The syscall that removes a directory entry. It is not delete: the data survives until the link count and the open fd count both reach zero, which is why rm on an open log file frees no space.

unshare
Both a syscall and a command line tool for creating new namespaces. The fastest way to prove to yourself that a container is just a process with a private view.

USE method
Brendan Gregg's systematic sweep: for every resource, check Utilisation, Saturation, and Errors. The primary structured alternative to guessing.

User namespace
The namespace mapping uids and gids between the container and the host, so uid 0 inside can be an unprivileged uid outside. The foundation of rootless containers.

V.

vDSO (virtual dynamic shared object)
A small library the kernel maps into every process so a few frequent calls, notably clock reads, can be serviced without a full kernel transition. The reason clock gettime often does not appear in strace output.

veth pair
A virtual Ethernet cable: two linked interfaces, one placed in a container's network namespace and one attached to a host bridge. The physical layer analogue that makes container networking work.

Virtual memory
The per process illusion of a private, contiguous address space, maintained by the kernel and MMU via page tables. Enables overcommit, copy on write, shared libraries, and the page cache.

Z.

Zombie
A process that has exited but whose exit status has not been reaped by its parent, so its PID table entry persists. It consumes a PID, not memory, the leak is of process IDs, and a PID namespace wide accumulation is a real outage. Reaped via wait/waitpid, usually from a SIGCHLD handler.
