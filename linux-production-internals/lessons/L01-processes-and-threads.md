# The Process Spotter

> A process is a running program wearing a numbered jersey; threads are teammates sharing the same jersey's locker.

**Tier:** Rung 1 — The Process Spotter
**Lesson handle:** *A process is a running program wearing a numbered jersey; threads are teammates sharing the same jersey's locker.*

## Intuition

Picture a busy kitchen at a restaurant. Every ticket that comes in gets handed to a cook, and that cook gets a numbered order slip clipped to their station — order #4821, say. The slip identifies exactly one job in progress: this cook, this stack of ingredients, this pan on this burner. If the cook needs a hand, the head chef doesn't print a new order slip and start a whole new job from scratch — they send over a teammate who shares the *same* slip, works out of the *same* pan and the *same* pile of ingredients, just with an extra set of hands stirring. That's the difference this lesson exists to nail down: the order slip is the process, and the extra hands sharing it are threads.

The number clipped to the slip is the PID — the Process ID. Every time the kitchen starts a brand-new job (a new dish from a fresh ticket), it gets its own slip, its own number, its own pan, its own ingredients, and nothing it does touches any other cook's pan unless someone explicitly hands something across. That isolation is the whole point of a process: it's a **program** (the recipe — inert instructions sitting on disk until someone cooks them) turned into **execution** (the recipe now actively being followed, with real ingredients committed to a real pan) plus everything that execution needs to exist independently: its own slice of memory, its own PID, its own open resources.

Every process on the box is one of these numbered, independent jobs. `nginx` running on your server isn't "the nginx program" in the abstract — it's a specific PID, with a specific chunk of memory holding its config and connection state, a specific set of open files and sockets, and a specific place in line for CPU time. Kill that PID and you've stopped *that* job, not the recipe — you can start a fresh one from the same program a second later and it gets a new number and a clean pan.

Threads break that isolation on purpose, and that's the feature, not a bug. If two cooks are working the exact same dish — one stirring the sauce while the other plates the garnish — they need to see the same pan in real time. If one changes the seasoning, the other has to know immediately, not find out from a separate, disconnected copy of the dish. That's a thread: a separate flow of execution that shares the process's memory, its open files, and its PID's identity, but keeps its own place in the recipe (its own instruction pointer) and its own personal workspace for scratch work (its own stack). Multiple cooks, one pan, one slip — versus multiple slips, multiple pans, that happen to be cooking similar things.

This distinction is the floor everything else in this guide stands on. When Rung 5 explains how one Node process holds ten thousand connections, that's a *process* fact — one memory space, one event loop. When Rung 6 explains RSS and virtual memory, that's measured *per process*. When Rung 8 explains cgroup limits, those limits attach to a process (or a whole tree of them). If you're fuzzy on what a process actually is, every rung above this one is standing on sand.

## What's actually happening

**A process, concretely.** When you run a program, the kernel doesn't just "start the code." It builds a whole record for that execution and hands it a PID — a small non-negative integer, unique among currently-running processes at any given moment (PIDs get recycled once a process exits and enough time or PID-space pressure has passed). That record — the kernel calls it (informally) the process's "task" — bundles together everything that makes the execution independent:

- **A PID**, its identity for the rest of the system.
- **A memory space** — its own view of memory, mapped by the kernel's virtual memory system, so process A writing to "address 0x1000" never touches whatever process B has at its own address 0x1000. They're different pages of real RAM underneath, even though the numbers look the same.
- **A file descriptor table** — small integers (0, 1, 2, 3...) that the process uses to refer to open files, sockets, and pipes. fd 0/1/2 are conventionally stdin/stdout/stderr; anything past that is whatever the process opened. (Rung 4 goes deep on this table — for now, just know every process has one and it's how the process reaches the outside world.)
- **A parent** — the PID of whatever process created it.
- **A state** — what it's doing right now (more on this below).
- **Credentials** — which user and group it's running as, which governs what it's allowed to touch.

**Where processes come from: fork and exec.** On Linux, you never get a new process out of thin air. The only way a new process comes into existence is an existing process calling `fork()`, and the only way a process starts running a *different* program than the one that forked it is calling `exec()` (in one of its several forms, `execve` underneath).

`fork()` is deceptively simple and deceptively weird the first time you see it: it duplicates the calling process — same code, same memory contents, same open file descriptors — into a second, independent process with a new PID. The catch that trips everyone up the first time: `fork()` returns *twice*. Once in the original process (the parent), where it returns the new child's PID. Once in the brand-new copy (the child), where it returns `0`. Same call, same line of code, two processes now racing forward from that exact point, each seeing a different return value, which is how each side knows which one it is.

By itself, a forked child is just a clone of its parent, still running the parent's program. That's rarely what you want — usually you forked because you want to run something *else*. That's what `exec()` does: it replaces the calling process's program in place — same PID, same open file descriptors (unless marked close-on-exec), but the code, the memory contents, everything about *what program is running* gets thrown out and replaced by a new one loaded from disk.

```mermaid
sequenceDiagram
    participant Shell as bash "PID 2001"
    participant Kernel
    participant Child as new process "PID 2002"

    Shell->>Kernel: fork call
    Kernel->>Shell: returns child pid 2002
    Kernel->>Child: returns 0
    Note over Child: still running bash's code<br/>a clone, nothing new yet
    Child->>Kernel: exec "ls -la"
    Kernel->>Child: replaces code and memory<br/>same pid 2002, now running ls
    Child-->>Shell: exits with status 0
    Shell->>Kernel: wait collects exit status
```

The combination is how your shell starts every command you type. You type `ls -la`, hit enter, and the shell:

1. `fork()`s itself — now there are two shells, briefly, one parent and one identical child.
2. In the child, calls `exec()` with `ls` and the arguments — the child stops being a shell and becomes `ls`, still under the same PID that fork handed back.
3. The parent shell calls `wait()` (blocking until the child exits) so it knows when to print the next prompt.

That's it. That's the mechanism behind every single command your shell ever runs, every server your init system starts, every subprocess any language's standard library spawns. fork gives you a copy; exec turns the copy into something new.

**Parent, child, and the process tree.** Because every process (except one) came from `fork()`, every process (except one) has a parent — and following that chain all the way up lands you at PID 1, the first process the kernel starts at boot (traditionally `init`; on most modern distros, `systemd`). That makes every process on the box a node in one single tree rooted at PID 1. `pstree` will draw it for you literally; `ps` with the right flags shows the same relationships as a flat table with a PPid column.

This tree matters for a reason that bites people in production: when a parent exits, its still-running children don't get evicted or destroyed — they get **reparented**, adopted by an ancestor (traditionally PID 1, though modern systems may reparent to a nearer "subreaper" instead). This is exactly how daemonization and container init shims work, and it's the mechanism behind orphans, discussed below.

**Process states.** At any instant, a process is in exactly one state, and `ps` will show it to you as a single letter:

- **R — Running (or runnable).** Either actually executing on a CPU right now, or sitting in the run queue waiting its turn — `ps` doesn't distinguish the two, both show as R.
- **S — Interruptible sleep.** Waiting for something — input on a socket, a timer, a lock — and can be woken early by a signal. This is the state almost every well-behaved idle server process sits in almost all the time. A web server with no requests in flight, blocked in `epoll_wait` (Rung 5), is state S.
- **D — Uninterruptible sleep.** Also waiting, but specifically waiting on the kernel (usually I/O) in a way that *cannot* be interrupted by a signal — not even SIGKILL. This one matters enormously later: Rung 3 shows that D-state processes count toward load average even though they're using zero CPU, and Rung 7 shows that a process stuck in D is a process even `kill -9` cannot touch until the underlying I/O completes or times out.
- **Z — Zombie.** The process has already exited — it's not running, it's not sleeping, it's not doing anything — but its entry is still in the process table because its parent hasn't yet collected its exit status via `wait()`. A zombie holds almost no resources; it's basically just a PID and an exit code waiting to be read. It's a corpse waiting to be signed for, not a process still doing work.

**Zombies and orphans, precisely.** These two terms get confused constantly, and they're opposites of each other:

- A **zombie** is a *dead* process whose parent is still alive but hasn't reaped it yet. The fix is on the parent: call `wait()` (or `waitpid()`), and the zombie disappears instantly. A handful of transient zombies is completely normal — every child briefly zombies between exiting and its parent noticing. A *growing pile* of permanent zombies means the parent has a bug: it's spawning children and never reaping them. This is the single most common way containers accumulate zombies, and it's why Rung 7 flags "the PID 1 problem" — a container's PID 1 that doesn't reap orphaned children the way a real init system would.
- An **orphan** is a *live, still-running* process whose original parent died first. The kernel doesn't let a live process float free with no parent — it gets reparented (see above) and keeps right on running under its new parent. An orphan is completely healthy; it's just an adoption, not a symptom.

Put together: a process that dies and gets reparented to an adopter that *does* call `wait()` properly is fine — brief zombie, instantly reaped, no trace left. A process whose parent never calls `wait()` leaves a zombie that lingers forever, one entry in the process table per unreaped child, until the parent itself dies (at which point the zombie gets reparented too, and the *new* parent may or may not clean it up).

```mermaid
stateDiagram-v2
    [*] --> Running: fork exec complete
    Running --> Runnable: preempted<br/>waiting for CPU
    Runnable --> Running: scheduler picks it
    Running --> Sleeping: blocks on I/O<br/>signal or lock
    Sleeping --> Runnable: event arrives<br/>can be woken early
    Running --> Uninterruptible: blocks on kernel I/O<br/>disk or NFS
    Uninterruptible --> Runnable: I/O completes<br/>SIGKILL has no effect here
    Running --> Zombie: exits<br/>parent has not called wait yet
    Zombie --> [*]: parent calls wait<br/>entry removed
```

*R covers both Running and Runnable above — `ps` shows both as the same letter. D is Uninterruptible: the one state where even SIGKILL cannot move the process until the kernel I/O it's parked on finishes.*

**`ps aux` — reading the table.** `ps aux` is the classic snapshot of every process on the box:

```
$ ps aux
USER       PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root         1  0.0  0.1 168292 11244 ?        Ss   Aug06   0:03 /sbin/init
www-data  4821  0.4  1.2 622144 84200 ?        S    09:14   0:12 nginx: worker process
www-data  4790  0.0  0.0  10644  3120 ?        S    09:14   0:00 nginx: master process
deploy    5510  0.0  0.0      0     0 ?        Z    10:02   0:00 [node] <defunct>
db        3312 12.1  8.4 2048412 1310720 ?     Sl   Aug06  94:21 postgres: writer
```

Reading this line by line: `USER` is the credential the process runs as. `PID` is its identity. `%CPU`/`%MEM` are instantaneous-ish usage estimates. `VSZ`/`RSS` are virtual size and resident memory (Rung 6 goes deep — for now, RSS is roughly "actual RAM this process is using"). `STAT` is the state letter from above, sometimes with modifiers appended (`s` = session leader, `l` = multithreaded, `+` = foreground process group — the base letter, R/S/D/Z, is what you care about first). `START`/`TIME` are wall-clock start time and accumulated CPU time. `COMMAND` is what it's actually running.

Notice PID 5510: `STAT` is `Z` and the command is literally annotated `<defunct>` — that's `ps` telling you flat out this is a zombie. Notice PID 1: it's `init`, PPid-less (or PPid 0), the root of the tree everything else hangs from.

**`kill` — not what the name implies.** The name `kill` is a historical accident that confuses beginners forever: `kill` does not inherently destroy a process. `kill` sends a **signal** — any signal — and *which* signal determines what happens. `kill 4821` with no flag sends the default signal, SIGTERM (signal 15), which is a *request* to terminate that a well-behaved process can catch and respond to gracefully (this becomes the entire subject of Rung 7). `kill -9 4821` sends SIGKILL specifically, which the kernel enforces unconditionally and the target process cannot catch, block, or ignore — that's the one people actually mean when they say "kill it, kill it now." `kill -l` lists every signal by name; `kill -HUP` (SIGHUP) is the classic "reload your config" signal a lot of daemons interpret specially rather than as a termination request at all.

The mental model to walk away with: `kill` is a mailbox. It delivers an envelope (a signal number) to a PID. What's written inside that envelope, and what the recipient chooses to do upon reading it, are two completely different questions — and the second one is a property of the *target process's* code, not of `kill` itself.

## The workflow (copy this)

This is the sequence to actually run when you land on a box and need to answer "what is running, what family does it belong to, and is anything obviously dead":

```bash
# 1. See the whole tree at a glance — who spawned whom
$ pstree -p 4790
nginx(4790)─┬─nginx(4821)
            ├─nginx(4822)
            └─nginx(4823)

# 2. Full snapshot of every process, state column included
$ ps aux

# 3. Narrow to a name you care about, without memorizing ps flags
$ ps aux | grep nginx
www-data  4790  0.0  0.0  10644  3120 ?  S  09:14  0:00 nginx: master process
www-data  4821  0.4  1.2 622144 84200 ? S  09:14  0:12 nginx: worker process
you       6002  0.0  0.0  13456   980 pts/0 S+ 10:41 0:00 grep --color=auto nginx

# 4. Look for the two states that mean trouble: Z (zombie pile-up) and D (stuck in kernel I/O)
$ ps aux | awk '$8 ~ /^Z/ {print}'
deploy    5510  0.0  0.0      0     0 ?  Z  10:02  0:00 [node] <defunct>

$ ps aux | awk '$8 ~ /^D/ {print}'
# (empty here — nothing wedged in uninterruptible sleep right now)

# 5. Confirm the parent/child relationship on a suspicious PID directly from /proc
$ cat /proc/5510/status | grep -E "^(Name|State|PPid):"
Name:   node
State:  Z (zombie)
PPid:   1

# 6. That PPid of 1 tells the story: node's real parent died, this zombie got
#    reparented to init, and init hasn't (or won't) reap it. Confirm the
#    original supervisor is really gone before you act.
```

Step 6 is the payoff of understanding parent/child and zombies together, not separately: a zombie's `PPid` tells you *who's supposed to be cleaning up after it* right now, and if that's PID 1 instead of the process manager you expected, you've just found evidence of exactly the "PID 1 problem" Rung 7 formalizes — a supervisor that isn't reaping its dead children.

The escalation logic behind this workflow: `pstree` for shape (who owns whom), `ps aux` for a full census, `grep` to narrow when you already have a name in mind, the state-letter scan to hunt for the two states that represent trouble (Z = something isn't being cleaned up, D = something is stuck in the kernel and won't even respond to SIGKILL), and `/proc/<pid>/status` as the tiebreaker ground truth whenever `ps` output alone doesn't tell you enough — a preview of Rung 2, where reading `/proc` directly stops being a fallback and becomes the primary tool.

## Produce the artifact

Do this for real, on any Linux box you have (a laptop VM, a cloud instance, a container — doesn't matter):

1. Run `ps aux | head -20` and paste the header plus five real lines into a notes file. For each of the five, write one sentence identifying what that process is and why it's in the state it's in.
2. Find (or manufacture) one `S`-state process and explain concretely what it's waiting on — a network socket, a terminal, a timer.
3. Run `pstree -p` on your own shell's PID (`echo $$` in bash gives you your shell's PID) and read the chain up to PID 1. Write down every hop.
4. Deliberately create a zombie you can observe: in one terminal, run a tiny script that forks a child which exits immediately, while the parent sleeps for 30 seconds without calling `wait()` — or more simply, run `sleep 5 &` disown it isn't quite the same shape, so instead pick any short-lived background job and, while it's between "exited" and "reaped," catch it with `ps aux | grep defunct` in a tight loop. If you can't catch a real one, describe precisely — in your own words, using PPid and STAT — what you'd expect `ps aux` to show for one, and why it disappears the instant its parent calls `wait()`.
5. Run `kill -l` once and note where SIGTERM (15) and SIGKILL (9) sit in the list, confirming their numbers for yourself instead of trusting memory.

The artifact is your notes file with all five answers — it proves you've actually looked at a live process table and a live signal list, not just read about them.

## Pitfalls

**Treating `kill` as inherently destructive.** The single most common beginner misconception, and it causes real damage: reaching for `kill -9` by reflex on anything that's slow to respond, instead of sending the default SIGTERM first and giving the process a chance to shut down cleanly. SIGKILL bypasses any cleanup the process would have done — closing files safely, flushing buffers, finishing an in-flight write — and on a database or anything stateful, that can mean corruption, not just an abrupt exit. Default `kill` (SIGTERM) first, always, unless you have a specific reason to believe the process is already unresponsive to it.

**Confusing zombie with orphan.** They sound similar and get used interchangeably in casual conversation, but they describe opposite situations: a zombie is dead-but-unreaped, an orphan is alive-but-reparented. A zombie is (usually) a bug signal — something isn't calling `wait()`. An orphan is (usually) completely fine — it's just how daemonization and process trees normally work. If you see a growing count of Z-state processes, that's the one to actually worry about; a process with an unexpected but low PPid that's happily in state R or S is not automatically a problem.

**Believing a process "IS" its program.** It's tempting to think of `nginx` as a single thing running on the box. In reality it's usually a whole small tree — a master process plus several worker processes, each its own PID, each with its own memory and fd table, coordinating over shared resources the master set up before forking them. "Restart nginx" doesn't mean "restart one process," it means orchestrating an entire subtree correctly. This distinction — one program can and usually does correspond to *several* processes — is exactly what you're checking for with `pstree` in the workflow above.

**Mixing up process and thread when reasoning about isolation.** If you're debugging a memory leak, "which process is leaking" and "which thread inside that process is leaking" are very different questions requiring very different tools — memory belongs to the process, not the thread, so no individual thread "leaks" memory in isolation from its process; it's the process's shared heap that grows. Conversely, if two pieces of logic need to communicate near-instantly by touching the same in-memory data structure, that's a job for threads (shared memory, cheap) — not two separate processes talking over a socket or a pipe (isolated memory, comparatively expensive to shuttle data across). Reaching for the wrong one costs either correctness (accidentally shared state you didn't want) or unnecessary overhead (serializing data across a process boundary you didn't need).

**Assuming PID numbers mean anything about identity over time.** PIDs get reused. A PID you saw an hour ago belonging to a crashed worker might belong to an entirely unrelated process now — the kernel just recycles the integer once it's free. Never assume "same PID means same process" across any gap in your observation; always corroborate with the start time (`START`/`TIME` in `ps`, or `/proc/<pid>/stat`'s start-time field) if you're trying to track one specific execution across multiple checks.

**Forgetting that `fork()` returns twice.** If you ever read or write code that calls `fork()` directly, the single most common bug is treating the return value as if it only matters in the parent, or forgetting to branch on it at all. Both the parent and the child continue executing from the exact same point in the code, with everything (memory contents, open files, program counter position, minus the actual return value) identical — the return value is the *only* thing distinguishing which one you're in. Get that branch wrong and you get double the work happening, or a child that never calls `exec()` and just keeps running as an unintended second copy of the parent.

## Terms used

- **process** — an independent, running instance of a program: a PID, a memory space, a file descriptor table, and a state, as tracked by the kernel.
- **PID (Process ID)** — the small integer identifying a process, unique among currently-running processes, reused after a process exits.
- **PPid (Parent PID)** — the PID of the process that created a given process via `fork()`.
- **thread** — a separate flow of execution within a process, sharing that process's memory and file descriptors but with its own instruction pointer and stack.
- **fork()** — the syscall that duplicates the calling process into a new, independent child process with a new PID; returns twice (child's PID in the parent, 0 in the child).
- **exec()** — the syscall family that replaces the calling process's program in place (same PID, new code/memory), used after `fork()` to run something other than a copy of the parent.
- **process tree** — the hierarchy formed by every process's parent/child relationship, rooted at PID 1.
- **PID 1** — the first process started by the kernel at boot (traditionally `init`, commonly `systemd` today); the ultimate ancestor of every other process and the default adopter of reparented orphans.
- **reparenting** — when a process's parent exits before it does, the kernel assigns it a new parent (an ancestor, often PID 1 or a nearer subreaper) rather than letting it exist parentless.
- **process state** — what a process is doing at a given instant, shown by `ps` as a single letter: R, S, D, or Z.
- **R (Running/runnable)** — executing on a CPU right now, or waiting in the run queue for its turn.
- **S (interruptible sleep)** — blocked waiting on something (I/O, a timer, a lock) in a way that can be woken by a signal.
- **D (uninterruptible sleep)** — blocked waiting on the kernel (typically I/O) in a way that cannot be interrupted even by SIGKILL.
- **Z (zombie)** — a process that has exited but whose exit status hasn't yet been collected (`wait()`ed on) by its parent.
- **orphan** — a live process whose original parent has exited and which has been reparented; not inherently a problem.
- **wait() / waitpid()** — the syscall a parent calls to collect a child's exit status, which removes the child's zombie entry from the process table.
- **signal** — an asynchronous notification delivered to a process by the kernel (or by another process via `kill`), identified by a number/name (e.g., SIGTERM, SIGKILL, SIGHUP).
- **SIGTERM** — the default signal sent by plain `kill`; a catchable, ignorable request to terminate.
- **SIGKILL** — an uncatchable, unblockable, unignorable signal that forces immediate termination; sent via `kill -9`.
- **`ps aux`** — the classic command for a full, one-time snapshot of every process on the system, including user, PID, resource usage, state, and command.
- **`kill`** — the command/syscall that sends a signal to a PID; despite the name, does not inherently destroy anything — the signal chosen and the target's handling of it determine the outcome.

## Going deeper

This lesson deliberately stayed qualitative — a process as a bundle of PID, memory, fds, and state, and the fork/exec mechanism that creates one. The very next rung stops treating that bundle as a black box: [L02 — /proc as an API](./L02-proc-as-an-api.md) shows you that everything `ps aux` just printed is itself sourced from files under `/proc/<pid>/`, and that reading them directly is strictly more powerful than trusting any tool's summary of them — a skill that pays off the moment a tool is missing, stripped out of a container image, or simply lying.

If you want the full mental model of process states properly earning their meaning rather than just being memorized as four letters, hold off until [L03 — The Scheduler and Load Average](./L03-scheduler-and-load.md), where R and D specifically come back as the two states that actually count toward Linux's load average — the first place this rung's vocabulary gets load-bearing consequences.

The zombie/orphan distinction resurfaces with real production teeth in [L07 — Signals and Graceful Shutdown](./L07-signals-and-graceful-shutdown.md), where "PID 1 problem in containers" is this lesson's zombie-and-signal material collided head-on with the fact that a container's PID 1 usually isn't a real init system and doesn't reap the way one would.

For the theory beneath all of this — how the kernel actually implements virtual memory isolation between processes, the full syscall-level mechanics of `fork`/`exec`/`wait`, and formal definitions this lesson kept intuitive on purpose — see the companion [Operating Systems guide](../../operating-systems/_index.md). This guide (the concepts ladder in [../concepts.md](../concepts.md)) stays applied: what you'd actually run, on an actual box, to answer an actual question about actual processes.
