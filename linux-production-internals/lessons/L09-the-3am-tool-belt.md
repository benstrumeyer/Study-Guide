# The 3am Tool Belt

> Tools don't find problems — questions do; every command you type should be an experiment with a predicted answer.

**Tier:** Rung 9 — The Incident Responder
**Lesson handle:** *Tools don't find problems — questions do; every command you type should be an experiment with a predicted answer.*

---

## Intuition

Picture two doctors walking into the same emergency room, same patient, same monitors beeping. The first doctor grabs every instrument off the cart in whatever order they're sitting there — blood pressure cuff, then an MRI, then a biopsy needle, then back to the blood pressure cuff because they forgot what it said the first time. Forty minutes in, they've generated a stack of printouts and no diagnosis, and they've also drawn more blood than the patient can spare. The second doctor stands at the foot of the bed for ten seconds first. Breathing labored or calm? Skin flushed or pale? Alert or unresponsive? Three free observations, no instrument touched yet, and already two-thirds of the possible diagnoses are off the table. *Then* the blood pressure cuff — because now it's answering a specific question ("is this the circulatory story or the respiratory one") instead of just being the first shiny thing on the cart. The biopsy needle — the sharpest, most invasive tool — comes last, on a single named nerve, only after everything cheaper has narrowed the search to that exact spot.

That's the whole difference between a page that eats ten minutes and a page that eats six hours, and it has nothing to do with which tools either doctor knows. Both doctors can operate every instrument on the cart. The one who wins is the one who orders them — cheap and broad first, expensive and narrow last — and who never runs an instrument without first saying out loud what it's going to show. This rung is not a new set of commands to memorize. `top`, `ps`, `strace`, `lsof`, `ss`, `iostat` — you've had all of these available since Rung 1. What's new is the discipline: form the hypothesis, pick the cheapest tool that can confirm or kill it, read the result, and let *that* result choose the next tool. A staff engineer at 3am doesn't know more commands than a junior. They ask better questions, in the right order, and they stop reaching for a tool the instant it can't teach them anything new.

The name for the sweep that orders those first free observations is **USE** — Utilization, Saturation, Errors. For any resource (CPU, memory, disk, network), ask: how *busy* is it (utilization), is work *queuing* because it can't keep up (saturation), and is it *failing* outright (errors). Three questions, asked resource by resource, and most incidents reveal their shape before you've run a single "advanced" command. The rest of this lesson is USE made concrete, then the tool belt that answers each question, then the discipline that keeps you from burning the expensive tools on a fishing expedition.

## What's actually happening

### USE as the sweep, not a checklist to recite

USE isn't three boxes to tick off in a postmortem template — it's a *filter* you run over each resource before you touch a tool. For CPU: utilization is `%us`/`%sy` in `top`'s header, saturation is the run queue backing up (visible as load average exceeding core count while CPU is genuinely busy, not D-state), errors are throttling or scheduling anomalies. For memory: utilization is how full `memory.current` or RSS is, saturation is reclaim pressure and swapping, errors are the OOM kill itself. For disk: utilization is `iostat`'s `%util`, saturation is `await` climbing, errors are I/O failures in `dmesg`. For network: utilization is throughput, saturation is `ss` showing queues backing up (accept queue, retransmits), errors are connection resets and drops.

The reason USE works as a *sweep* — something you run across all four resources quickly, not a deep-dive on one — is that it's built to answer the single most valuable question in the first sixty seconds of an incident: **which resource is actually the story, and which three are red herrings?** A service reporting "slow" could have any of a dozen causes underneath that one word. USE doesn't diagnose the cause; it narrows which resource owns it, in the same sixty seconds a doctor spends reading the monitors before touching the patient.

### The method: question first, tool second

Every tool in this rung's belt answers a specific, narrow question. The discipline is picking the tool *because* it answers the question you already formed, never picking the question to justify a tool you wanted to run. Concretely, before you type a command, you should be able to finish this sentence: "I expect this to show ___, and if it shows ___ instead, that rules out ___." If you can't fill in that sentence, you're not debugging — you're tool-hopping, and tool-hopping is how the first hour of an incident disappears with nothing to show for it but a terminal full of scrollback.

This is also why the tool belt below is ordered the way it is. `top` and `ps` are nearly free — a fraction of a percent of CPU, answers in under a second, safe to run on a system that's already struggling. `strace` and heavy tracing are expensive — they can slow the very process you're investigating by an order of magnitude, because they stop it on every single syscall. You earn the right to reach for the expensive tool by first using the cheap ones to point at exactly which process, which layer, which resource deserves that scrutiny. Running `strace` on a hunch, before `top` and `ps` have narrowed anything, is the single most common way an incident responder makes things *worse* — tipping an already-struggling process over the edge purely by observing it.

### `top` / `htop` — where is the pressure?

This is always the first command, because it's free and it eliminates the most ground per second of any tool on the belt. But the mistake almost everyone makes is diving straight into the process list. The header row comes first — load average and the CPU-state breakdown (`%us`/`%sy`/`%wa`/`%id`) — because that single line forks the entire investigation before you've looked at a single process:

```
$ top -bn1 | head -5
top - 03:14:22 up 41 days,  6:02,  1 user,  load average: 8.41, 6.90, 3.15
Tasks: 214 total,   2 running, 210 sleeping,   0 stopped,   2 zombie
%Cpu(s):  4.2 us,  1.8 sy,  0.0 ni, 12.4 id, 81.1 wa,  0.5 hi,  0.0 si,  0.0 st
MiB Mem :  15872.4 total,    611.2 free,   9204.7 used,   6056.5 buff/cache
MiB Swap:     0.0 total,      0.0 used,      0.0 free
```

Read that line by line before touching the process table below it. Load average 8.41 on, say, a 4-core box is well above the core count — the machine is under real pressure of *some* kind. `%wa` at 81.1 tells you immediately what kind: the CPU is 81% idle-but-waiting, meaning it has almost nothing to actually compute — it's parked waiting on I/O. That's not a CPU-bound incident at all; it's an I/O-bound one, and it just saved you from profiling application code that was never the bottleneck. Two zombie tasks in the header is a second, independent finding worth a note (Rung 7's parenting story), not the main event here. This is the USE sweep compressed into one glance: utilization (`%us`+`%sy`), saturation (load vs. core count, `%wa`), and the process table underneath ready to name *who*.

Only now do you drop into the process list, and only to confirm the hypothesis the header already gave you — sorted by the column that hypothesis predicts. If `%wa` was high, you're not sorting by CPU%, you're looking for which process has the most I/O wait time attributed to it, or moving straight to `iostat` to look at the disk itself.

### `ps` — who, and in what state?

Where `top` gives you a live, refreshing sweep of everyone, `ps` gives you a precise, scriptable snapshot of the one process (or handful) `top` pointed you at — and the column that matters most in an incident is the state letter, because it's a hard fork in the diagnosis tree:

```
$ ps -eo pid,ppid,stat,pcpu,pmem,etime,comm | grep 4821
 4821     1 D    0.3  1.2   01:14:02 node
```

`STAT` here is `D` — uninterruptible sleep, stuck inside the kernel waiting on I/O to complete. That one letter changes everything about what you do next. A process in **R** state and pegging a core sends you toward CPU investigation — `top`'s per-core view, then eventually `perf` (Rung 10). A process in **D** state sends you toward the disk or the mount it's blocked on, via `iostat`, and it comes with a warning worth remembering from Rung 7: even `SIGKILL` will not move a D-state process, because it isn't ignoring the signal by choice — the kernel won't deliver *any* signal to a task parked mid-syscall in uninterruptible sleep. A process in **Z** (zombie) state isn't a resource problem at all; it's a parent that never called `wait()` — a reaping bug, not a leak or a stall.

`etime` — elapsed time since the process started — is worth reading alongside the state. A process that's been in `D` for one second is probably a normal disk wait about to resolve; a process that's been in `D` for twenty minutes is the wedge itself, and no amount of waiting will fix it.

### `strace` — what syscall is it stuck in?

This is the sharpest tool on the belt, and it earns its place only after `ps` has already told you the process is in a state worth investigating at this depth — typically `R` and doing nothing visibly useful, or you need to see *which specific syscall* a process is blocked in beyond what the state letter alone tells you. Attaching to a live PID:

```
$ strace -p 4821 -T
strace: Process 4821 attached
read(47, 
```

That's it — the trace stops there, mid-call, because the process itself is stopped there. `read()` on fd 47, waiting, with nothing returning. Cross-reference fd 47 against `/proc/4821/fd/47` (Rung 4's territory) and you'll typically find a socket — the process isn't broken, it's honestly blocked waiting on a peer that isn't answering. That single stalled line is frequently the entire diagnosis: not "the app is buggy," but "the app is correctly waiting on something downstream that owes it a response."

The other classic `strace` finds are just as blunt once you see them. A tight loop of a syscall returning `EMFILE` is the fd ceiling from Rung 4, live. A single `open()` returning `ENOENT` on a config path explains a "mysterious" startup failure in one line — the file just isn't where the code expects it. And used as a *summary* rather than a live attach, `-c` aggregates syscall counts instead of streaming every one — which is how you catch a caching bug that raw tracing would drown you in:

```
$ strace -c -p 4821
^C
% time     seconds  usecs/call     calls    syscall
------ ----------- ----------- --------- ------------
 61.2    0.842113          12     70108           open
 30.4    0.418220           6     70108           close
  8.4    0.115902          --     70108           read
------ ----------- ----------- --------- ------------
100.0    1.376235                210324           total

```

Seventy thousand `open`/`close` pairs in a short capture window is not normal traffic for most services — that's a config file or a template being reopened on every request instead of cached once, and no amount of staring at CPU graphs would have shown you that; only the syscall census does.

But respect the cost every time you reach for it. `strace` intercepts and pauses the traced process on *every single syscall* it makes — for a syscall-heavy process that can mean an order-of-magnitude slowdown. Two dangers follow directly from that: you can tip an already-struggling production process over the edge purely by attaching to observe it, and the slowdown itself can make a timing-dependent bug vanish the instant you go looking for it — a heisenbug, covered properly in the debugging guide. Attach for a bounded window, on a single process, with a specific question, and detach the moment you have your answer. Never leave it running on a hot path.

### `lsof` — what is it holding?

`ps` and `top` tell you a process exists and is under pressure; `lsof` tells you what that process actually has its hands on — every fd, and since everything on Linux is a file descriptor (Rung 4), that's regular files, sockets, pipes, and devices alike:

```
$ lsof -p 4821 | head -8
COMMAND  PID USER   FD   TYPE DEVICE SIZE/OFF   NODE NAME
node    4821 svc  cwd    DIR  253,1     4096 131074 /srv/app
node    4821 svc  txt    REG  253,1 84213760 132881 /usr/bin/node
node    4821 svc    5u   REG  253,1        0 140221 /var/log/app.log (deleted)
node    4821 svc   47u  IPv4 891234      0t0    TCP 10.0.0.5:8080->10.0.0.9:51422 (ESTABLISHED)
node    4821 svc   48u  IPv4 891240      0t0    TCP 10.0.0.5:8080->10.0.0.11:51890 (ESTABLISHED)
```

Two entries here are worth stopping on. FD 47 is that same socket `strace` found the process blocked on `read()`-ing — `lsof` confirms it's an `ESTABLISHED` connection to `10.0.0.9`, so the process isn't broken, it's waiting on that peer specifically. FD 5 is the other classic `lsof` catch: a log file marked `(deleted)` but still open — someone rotated `app.log` out from under the process, the directory entry is gone, but the process still holds the fd, so the blocks stay allocated and `du` won't show them anywhere. That's the "disk is full but nothing shows why" mystery solved in one line; restarting or signaling that process to reopen its log file reclaims the space instantly.

The other signature job is a raw fd-leak hunt: run `lsof -p <pid> | wc -l` (or count `/proc/<pid>/fd` entries, which is faster and doesn't require the same permissions) at intervals and watch the number climb. Climbing count, same handful of targets repeated over and over, is a leaked connection pool or a file reopened in a loop, not a genuinely busy process.

### `ss` — what is the network stack's state?

When the symptom is "connections are hanging, refused, or piling up," `ss` is the tool that tells apart three failure modes that look identical from the outside but live at completely different layers and belong to completely different owners:

```
$ ss -tan
State       Recv-Q Send-Q  Local Address:Port    Peer Address:Port
LISTEN      487    511     0.0.0.0:8080          0.0.0.0:*
CLOSE-WAIT  0      0       10.0.0.5:8080         10.0.0.9:51422
CLOSE-WAIT  0      0       10.0.0.5:8080         10.0.0.14:52201
TIME-WAIT   0      0       10.0.0.5:8080         10.0.0.7:59310
TIME-WAIT   0      0       10.0.0.5:8080         10.0.0.7:59318
```

Three different diagnoses, three different owners, in five lines. `Recv-Q` of 487 against `Send-Q` of 511 on the `LISTEN` line is the accept queue almost full against its backlog — the kernel has 487 completed connections sitting there waiting, and your application isn't calling `accept()` fast enough to drain them; that's a blocked event loop or a starved worker pool (Rung 5's territory), and the fix is in your code, not the network. `CLOSE-WAIT` entries mean your application received the peer's close but never closed its own end of the socket — a straightforward application-side leak, and if that count keeps climbing, that's your fd leak in progress (cross-reference with `lsof`). `TIME-WAIT` is neither of the above; it's the normal aftermath of a connection your side actively closed, sitting in the kernel's mandatory teardown wait — a *wall* of these means short-lived-connection churn, usually a client that isn't reusing connections, and at scale that can exhaust the ephemeral port range.

Read the state column first, always, before reasoning about anything else `ss` shows you — it's the fastest bisection this whole tool belt offers, because each state name *is* the diagnosis, not a clue toward one.

### `iostat` — is the disk busy, or actually saturated?

`top`'s `%wa` told you the CPU is idle-waiting on I/O; `iostat` is where you go to find out whether the disk underneath is actually the bottleneck or just modestly busy:

```
$ iostat -x 1 3
Device            r/s     w/s   rkB/s   wkB/s  await  %util
nvme0n1          12.00  340.00  480.00 42100.00  38.42  97.80
```

Two numbers here, and they can mean opposite things depending which one you trust. `%util` at 97.80 looks alarming — "the disk is basically at capacity!" — but utilization only measures how much of the sample window the device had *some* request in flight; a fast device can sit at 100% util and still be bored, easily draining everything queued at it with time to spare. `await` — 38.42 milliseconds here — is the number that actually tells you whether requests are *waiting*, and it's the real saturation signal: a rising `await` means the device can't drain requests as fast as they're arriving, so they're queuing, and that queuing time *is* the latency your application is feeling. High `%util` with low `await` is a busy-but-healthy disk; low `%util` with high `await` means something upstream is serializing requests it shouldn't be. The move that ends more "is it the database or the disk" arguments than anything else: correlate `await` against your application's p99 latency over the same window. If they rise and fall together, the disk is your bottleneck and no code change fixes it. If app latency rises while `await` stays flat, the disk is exonerated — look elsewhere.

### Correlating layers instead of tool-hopping

Every example above wasn't solved by one tool in isolation — it was solved by one tool *narrowing* the question and a second tool *confirming* it at a different layer. `top`'s header pointed at I/O-wait; `iostat` confirmed the disk itself was the saturation. `ps` found a process in `D`; `strace` would be wasted there (D-state processes usually aren't mid-syscall in a way `strace` illuminates further — they're already visibly parked) but `iostat` and the mount are where the real story lives. `strace` found a stuck `read()` on fd 47; `lsof` named exactly which peer that fd was talking to. `ss` found `CLOSE-WAIT` piling up; `lsof` would confirm which fds those sockets correspond to inside the leaking process; `/proc/<pid>/fd` diffed over a minute would show the count still climbing right now.

That's the actual craft this rung is teaching: not "know these six commands" — you already did, by Rung 4 or 5 you'd touched most of them — but "let each result choose the next tool, and stop the instant a tool can't teach you anything new." The sequence below is that craft made procedural.

```mermaid
flowchart TD
    A["Page fires: 'the service is slow'"] --> B["top header row:<br/>load average + %us/%sy/%wa/%id"]
    B -->|"high %us"| C["CPU world:<br/>ps to find the hot process,<br/>then profiling (Rung 10)"]
    B -->|"high %wa"| D["I/O world:<br/>iostat — busy or saturated?"]
    B -->|"high load, high %id"| E["ps: check state letter"]
    E -->|"D state"| F["stuck in kernel on I/O —<br/>go to iostat and the mount,<br/>SIGKILL will not help"]
    E -->|"R state, doing nothing useful"| G["strace earns its overhead now"]
    E -->|"Z state"| H["reaping bug, not a resource one"]
    D -->|"await rising"| I["disk is the bottleneck"]
    D -->|"util high, await flat"| J["disk is fine, look upstream"]
    A --> K["'connections hanging/refused'?<br/>ss first"]
    K -->|"accept queue full"| L["app not accepting —<br/>blocked event loop"]
    K -->|"CLOSE-WAIT piling up"| M["app leaking sockets —<br/>confirm with lsof / /proc/pid/fd"]
    K -->|"TIME-WAIT wall"| N["connection churn,<br/>not a server bug"]
```

*Each arrow is a question a free or cheap tool already answered — the expensive tools (`strace`, deep profiling) only appear at the leaves, after the tree has already been halved twice.*

```mermaid
sequenceDiagram
    participant Eng as "Engineer"
    participant Top as "top"
    participant Ps as "ps"
    participant Strace as "strace"
    participant Lsof as "lsof"

    Eng->>Top: "read header: load 8.41, %wa 81"
    Top-->>Eng: "I/O-wait world, not CPU"
    Eng->>Ps: "check state of the suspect PID"
    Ps-->>Eng: "STAT is R, 20 min runtime, doing nothing visible"
    Eng->>Strace: "attach with a bounded window"
    Strace-->>Eng: "stuck in read() on fd 47"
    Eng->>Lsof: "what is fd 47"
    Lsof-->>Eng: "ESTABLISHED socket to 10.0.0.9, peer not responding"
    Eng->>Eng: "diagnosis: waiting on a downstream peer, not a local bug"
```

*Four tools, four questions, each one earned by the answer before it — never four tools run in parallel hoping one of them says something useful.*

## The workflow (copy this)

This is the sequence to actually run, top to bottom, the moment a vague "the service is slow" page fires. Each step is cheap, and each step's result picks the next step — don't skip ahead to a tool your current evidence hasn't earned yet.

**1. `top` — read the header, not the process list, first.**

```
$ top -bn1 | head -5
```

Note load average against core count, and the `%us/%sy/%wa/%id` split. Say out loud which of the three worlds you're in (CPU-bound, I/O-bound, or high-load-with-idle-CPU) before doing anything else.

**2. `ps` — get the state of whatever process the symptom points at.**

```
$ ps -eo pid,ppid,stat,pcpu,pmem,etime,comm | grep <name-or-pid>
```

`R` sends you toward CPU/profiling. `D` sends you toward `iostat` and the mount, with the SIGKILL-won't-help warning noted. `Z` sends you toward the parent process, not a resource investigation at all.

**3. `dmesg` / journal — before you theorize about any death or restart, read the kernel's own log.**

```
$ dmesg -T | tail -30
```

If the kernel already killed something (OOM, cgroup OOM) or logged a hardware/mount error, that fact outranks every theory you'd otherwise build blind.

**4. The layer-specific tool your evidence has pointed at — only now.**

- Symptom is connections hanging/refused/piling up → `ss -tan`, read the state column.
- Symptom is `%wa` high or a `D`-state process → `iostat -x 1 3`, compare `await` to app p99.
- Symptom is climbing memory or fd count → `lsof -p <pid>` or diff `/proc/<pid>/fd` counts over a minute.
- Symptom is a process visibly stuck (`R`, doing nothing useful, or you need the exact syscall) → `strace -p <pid> -T`, bounded window, detach immediately after.

**5. State the finding as a sentence naming the layer and the owner**, not just a command output: "the accept queue is full because the event loop is blocked in application code" is a finding; a pasted `ss` table with no sentence attached is not.

**6. Decide: mitigate now, or keep narrowing?** If impact is severe and a mitigation is already obvious from what you've found (restart the leaking process, roll back the correlating deploy, drain the wedged box), snapshot the evidence — `dmesg`, the relevant `/proc/<pid>` files, the `ss`/`iostat` output — before you touch anything that would erase it, then mitigate. The debugging guide covers this handoff in full; this rung's job ends at "you know which layer owns it and you have the evidence saved."

## Produce the artifact

The artifact is a triage log filled out live, in the order you actually ran the steps — not a tidy summary written after the fact. The discipline being proven is that each entry follows from the one above it, with a predicted answer stated *before* the command ran.

```
INCIDENT TRIAGE LOG — <service/box> — <timestamp>

Symptom as reported:        _______________________________________________

STEP 1 — top header
  Predicted before running: _____________________________________________
  load average / core count: ___ / ___
  %us ___  %sy ___  %wa ___  %id ___
  World: CPU-bound / I/O-bound / high-load-idle-CPU (D-state)

STEP 2 — ps on the suspect process
  Predicted before running: _____________________________________________
  PID ___  STAT ___  etime ___
  Branch taken: CPU/profiling → / iostat+mount → / reaping bug →

STEP 3 — dmesg / journal
  Predicted before running: _____________________________________________
  Kernel already acted? yes / no — if yes, what: ______________________

STEP 4 — layer-specific tool (name it): ______________________
  Predicted before running: _____________________________________________
  Result: _______________________________________________________________

STEP 5 — finding, as a sentence naming layer + owner:
  _______________________________________________________________________

STEP 6 — action taken
  Mitigate now (what): __________________________________________________
  Evidence snapshotted before mitigating: dmesg [ ]  /proc state [ ]  ss/iostat [ ]
  Or: kept narrowing (why the above wasn't enough yet): _________________
```

Fill it from a real incident, or from a deliberate practice run against a box you've induced pressure on (a `stress-ng` CPU burn, a deliberately slow-draining accept queue, a file held open after deletion) — either way, the artifact only counts if every "Predicted before running" line was actually written *before* you looked at the output. That's the entire rung in one form field.

## Pitfalls

**Running `strace` or another expensive tool first, out of habit or panic.** The overhead is real — an order-of-magnitude slowdown on a syscall-heavy process — and attaching to a process that's already struggling can be the thing that pushes it over. Earn the right to use it with `top` and `ps` first.

**Reading the `top` process list before the header row.** The header is where the world-forking information lives (CPU-bound vs I/O-bound vs D-state-and-idle); jumping straight to "what process is using the most CPU" skips the one line of context that tells you whether CPU is even the right column to be sorting by.

**Trusting `%util` in `iostat` as the saturation signal.** It measures "busy," not "backed up." A device at 100% util can be fast and fine; `await` is the number that actually says requests are queuing.

**Treating `strace`'s slowdown as harmless observation.** It isn't passive. It stops the process on every syscall. On a hot production path this can turn a slow process into a dead one, or make a race condition (a heisenbug) disappear the moment you go looking for it — the debugging guide covers this failure shape directly.

**Chasing "the network dropped our connection" without checking `ss` first.** A full accept queue is frequently *your application* not calling `accept()` fast enough, not a network fault — and `ss`'s state column tells the two apart in one command, before you waste time on packet captures or blaming a load balancer.

**Running a tool you can't predict the answer to.** If you can't finish "I expect this to show ___," you're not testing a hypothesis, you're generating scrollback. Stop and re-form the question before typing the command — this is Rung 9's single governing rule, straight from the concepts guide.

**Forgetting to correlate across layers.** Any one tool's output in isolation is a fact, not a diagnosis. A stuck `read()` from `strace` means nothing actionable until `lsof` names the peer on the other end of that fd; a full accept queue from `ss` means nothing actionable until you've confirmed in the app whether the event loop or the worker pool is the one not calling `accept()`. The diagnosis lives in the correlation, not any single command's output.

## Terms used

- **USE (Utilization, Saturation, Errors)** — the triage sweep run per resource (CPU, memory, disk, network): how busy, is work queuing, is it failing outright.
- **`top` / `htop`** — the live process and system census; read the header row (load average, `%us/%sy/%wa/%id`) before the process list.
- **`%us` / `%sy` / `%wa` / `%id`** — CPU time breakdown: user code, kernel/syscall overhead, waiting on I/O with nothing to run, and genuinely idle.
- **`ps` state letters (R/S/D/Z)** — runnable, sleeping, uninterruptible sleep (stuck in the kernel on I/O, ignores SIGKILL), and zombie (exited but unreaped).
- **`strace`** — a syscall-level tracer; shows the exact syscall a process is stuck in or failing on, at heavy per-syscall overhead — a last-resort, bounded-window tool.
- **`lsof`** — lists every fd (file, socket, pipe, device) a process holds open; the tool for fd-leak forensics and deleted-but-open files.
- **`ss`** — reads live socket state from the kernel: listen backlog/accept queue depth, `CLOSE-WAIT`, `TIME-WAIT`, retransmits — each state name points at a different owner and layer.
- **`iostat`** — per-device disk statistics; `%util` measures busy-ness, `await` measures actual queuing/saturation — the two can disagree.
- **`await`** — average time an I/O request spends waiting to be serviced; the real disk-saturation signal, as distinct from raw utilization.
- **Accept queue / listen backlog** — the kernel-held queue of completed connections waiting for the application to call `accept()`; a full queue means the app, not the network, is the bottleneck.
- **Heisenbug** — a timing-dependent bug that disappears under observation because the observing tool (notably `strace`) itself perturbs the timing that produced it.
- **Correlating layers** — confirming a finding from one tool against a second tool at a different layer (app, kernel, network, disk) before treating it as the diagnosis.

## Going deeper

- [../concepts.md](../concepts.md) — the full ten-rung ladder; this rung is where the tools from Rungs 1-8 stop being individually memorized facts and become an ordered method under pressure.
- [../rubric.md](../rubric.md) — self-place before and after this lesson; Level 9 is the honest bar this lesson is written to clear.
- [../tools.md](../tools.md) — the deep instrument-panel treatment of every tool in this rung's belt, including the blind spot each one has.
- [../debug.md](../debug.md) — the full debugging playbook: how this layer fails, the hard bugs, the false trails, and when to stop root-causing and stabilize — the natural next read after this lesson.
