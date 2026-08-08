# Signals and Graceful Shutdown

> SIGTERM is "last call, finish your drink"; SIGKILL is the lights coming on — write servers that leave politely at last call.

**Tier:** Rung 7 — The Graceful Operator
**Lesson handle:** *SIGTERM is "last call, finish your drink"; SIGKILL is the lights coming on — write servers that leave politely at last call.*

---

## Intuition

A bar at closing time runs on a two-stage protocol, and every regular knows it without being told. First comes last call: the bartender rings a bell, the lights stay warm, and the message is "stop ordering, finish what's in your glass, settle your tab, and head out on your own terms." Nobody gets physically removed at last call. You get time — not infinite time, but a real window — to wrap up whatever you were in the middle of. Then, at the far edge of that window, comes the second stage: the lights snap to full brightness, the music cuts, and anyone still in the room gets walked out by the bouncer whether their drink is finished or not. There is no third stage. Once the lights come on, the conversation about "just five more minutes" is over.

That's the entire shape of process shutdown on Linux, and once you see the bar in it you'll never unsee it. **SIGTERM** is last call — a request, not a demand, sent by whoever is closing the place down (a deploy script, `systemd`, an orchestrator scaling down a pod). It's a tap on the shoulder that says "wrap it up," and a well-written process *listens* for it, stops accepting new orders, lets the ones already in flight finish, and closes the tab on its own terms — this is what "graceful shutdown" means, precisely and only. **SIGKILL** is the lights coming on: unconditional, immediate, and — critically — impossible to negotiate with. A process cannot install a handler for SIGKILL any more than a bar patron can convince the bouncer the lights aren't really on. The kernel doesn't deliver SIGKILL to the process at all in the usual sense; it just terminates it, full stop, no cleanup code runs, no "finally" block fires, no in-flight request gets to finish its response.

The reason this rung exists is that most engineers have only ever seen the second stage. `kill -9` becomes muscle memory precisely because it always works, and a process that never learned to respond to last call teaches its operators, through repeated painful experience, that the bouncer is the only tool that reliably ends a shift. But every SIGKILL against a process that never got a chance to drain is a customer physically ejected mid-sentence — an in-flight HTTP request that gets a connection reset instead of a response, a database write that lands half-committed, a file handle that never got flushed. The staff-level habit this rung teaches is treating SIGTERM as the *default* closing mechanism and SIGKILL as the deliberately rare escape hatch for the process that's stuck, wedged, or ignoring last call entirely — and there's one specific, well-known failure mode, the D-state process, where even the bouncer's SIGKILL has no effect at all, because the process isn't in the room to hear it.

## What's actually happening

### Signals: the kernel's tap on the shoulder

A **signal** is a small, asynchronous notification the kernel delivers to a process — not a message with a payload, just a number that means "something happened, and here's what." A process can be running its own code at any instruction, and the kernel interrupts it to deliver the signal, running a handler (if one is registered) before returning to whatever the process was doing. The signals that matter for this rung, and their default behavior if the process does nothing at all to handle them:

| Signal | Number | Default disposition | Catchable? |
|---|---|---|---|
| `SIGHUP` | 1 | Terminate | Yes |
| `SIGINT` | 2 | Terminate | Yes |
| `SIGTERM` | 15 | Terminate | Yes |
| `SIGKILL` | 9 | Terminate | **No** |
| `SIGSTOP` | 19 | Stop (pause) | **No** |

`SIGHUP` originally meant "the controlling terminal hung up" — the modem-line era's version of "the connection dropped" — but its default of "terminate" got repurposed by convention: countless long-running daemons (`nginx`, `sshd`, plenty of others) instead treat an incoming SIGHUP as "reload your configuration without restarting," because it was a signal nothing else was routinely sending them and it was already catchable. `SIGINT` is what your terminal sends when you press Ctrl+C — a polite interrupt request, catchable and typically used to cancel foreground work cleanly. `SIGTERM` is the general-purpose "please terminate" signal and, unlike `SIGHUP`, has no competing folk convention — it means what it says, which is exactly why it's the signal every orchestrator, service manager, and deploy tool sends first.

`SIGKILL` and `SIGSTOP` are different in kind, not just in severity. They are **uncatchable** — the kernel does not offer a process any hook to intercept, ignore, or handle them, by design. This isn't a missing feature; it's the whole point. If a process could catch SIGKILL, there would be no signal left that a stuck or hostile process couldn't ignore forever, and the kernel would have no ultimate way to reclaim resources from something that refuses to die. SIGKILL exists specifically as a backstop *underneath* every layer of application logic, and that's exactly why it should be the last resort rather than the everyday tool — using it routinely throws away the one chance a process had to clean up after itself, every single time.

### Catchable vs uncatchable, and what "catching" actually means

For a catchable signal like SIGTERM, a process can install a **signal handler** — a function the kernel runs instead of the default action when that signal arrives. This is the entire mechanism that makes graceful shutdown possible: the default behavior of SIGTERM is "terminate immediately," identical in effect to SIGKILL, until a process explicitly overrides that default by registering a handler. Node's version of this is a listener on the `process` object:

```javascript
server.on('request', handleRequest);

process.on('SIGTERM', () => {
  server.close(() => process.exit(0)); // stop accepting, drain in-flight, then exit
});
```

Without that `process.on('SIGTERM', ...)` block, a SIGTERM arriving at a Node process does exactly what the default disposition table above says: the process terminates immediately, mid-request, no different in practical effect from a SIGKILL except that it *could* have been different. The handler is what turns "last call" from a formality into an actual negotiation — it's the bartender's bell only doing something because someone in the room is listening for it.

SIGKILL and SIGSTOP skip this entire mechanism. There is no `process.on('SIGKILL', ...)` that does anything in any language on any process, because the kernel never gives the process's own code a chance to run in response — it tears down the process directly. This is worth internalizing precisely because it's the single most common mistaken assumption junior engineers carry into this topic: "surely I can clean up on SIGKILL if I really need to." You cannot, on any platform, in any language, ever. If cleanup-on-kill matters, the design has to move the cleanup to *before* SIGKILL is ever sent — which is exactly the graceful shutdown sequence's entire reason to exist.

### The graceful shutdown sequence

Four steps, always in this order, and the order is not arbitrary:

1. **Stop accepting new work.** The moment SIGTERM arrives, the process closes its listening socket (or tells its load balancer / service registry it's going away) so no *new* request, connection, or job is routed to it. This has to happen first, or steps 2 and 3 chase a moving target — you can't drain a queue that's still being fed.
2. **Drain in-flight work.** Requests, connections, or jobs that were already accepted before step 1 are allowed to finish normally — run to completion, write their response, commit their transaction. This is the step that actually earns the name "graceful": it's the difference between a client getting a clean 200 and a client getting a connection reset.
3. **Release resources.** Close database connections, flush buffered writes, release locks, close file handles — whatever state the process is holding that shouldn't just vanish. This is standard cleanup, but it only has a chance to run at all because steps 1 and 2 bought it the time to get here.
4. **Exit.** The process calls `exit(0)` on its own terms, a clean, expected exit rather than a kill. Anything downstream watching this process (a supervisor, an orchestrator, a health check) sees an orderly shutdown instead of an anomaly.

The Node snippet above compresses steps 1, 2, and 4 into three lines: `server.close()` immediately does step 1 (stops accepting new connections) and, crucially, its callback only fires once step 2 completes (every connection already accepted has finished) — then `process.exit(0)` is step 4. Step 3 (closing a database pool, flushing a log buffer) would live inside that same callback, before the `process.exit(0)` call, so it runs after drain and before exit — exactly where it belongs.

```mermaid
stateDiagram-v2
    [*] --> Running
    Running --> Draining: SIGTERM received<br/>(stop accepting new work)
    Draining --> Exited: in-flight work finishes<br/>(release, exit 0)
    Draining --> Killed: grace period expires<br/>(SIGKILL, cannot be caught)
    Exited --> [*]
    Killed --> [*]
```

*A process has exactly one shutdown state at a time — the grace period is the only window where it controls its own exit.*

### The SIGKILL deadline

Every orchestrator or service manager that sends SIGTERM also starts a clock. `systemd` calls this `TimeoutStopSec`; Kubernetes calls it `terminationGracePeriodSeconds`. Whatever the name, the shape is identical: send SIGTERM, wait N seconds, and if the process hasn't exited on its own by then, send SIGKILL unconditionally. This is not optional and not configurable away except by making N larger — it's the safety net underneath graceful shutdown, guaranteeing that a process which is hung, buggy, or simply ignoring SIGTERM entirely still eventually goes away, so a deploy or a scale-down event can never stall forever waiting on one uncooperative process.

The number that matters here is whether your **drain time is smaller than the grace period**, consistently, under real load — not in the best case. A process handling long-lived requests (a slow report generation, a streaming connection, a WebSocket) needs a grace period long enough to actually let those finish; a grace period shorter than realistic drain time doesn't make shutdown faster, it just converts "graceful" shutdowns into SIGKILLs on a schedule, silently, on every single deploy. A representative `systemd` unit stanza for a service that needs real drain time:

```ini
[Service]
ExecStart=/usr/bin/node /srv/app/server.js
KillSignal=SIGTERM
TimeoutStopSec=30
```

`systemd` sends `SIGTERM` (the `KillSignal` here is actually the default and shown for clarity — `systemd` sends SIGTERM unless told otherwise), waits up to 30 seconds for the process to exit on its own, and sends `SIGKILL` if it hasn't. If this service's real p99 drain time under load is 45 seconds, every deploy is quietly hard-killing a fraction of in-flight requests, and nothing in the logs will announce that plainly — it'll just look like a normal exit-137 restart, indistinguishable from an OOM kill unless someone correlates the timing with a deploy event.

### D-state and why even SIGKILL can fail to move a process

This is the sharpest edge in the whole rung, and the one that breaks the "SIGKILL always works" assumption engineers build from experience alone. A process in **D state** — uninterruptible sleep, the same D you learned to read in `ps` back at Rung 1 — is blocked inside a kernel-level operation, almost always I/O, that the kernel has decided cannot be safely interrupted partway through (a low-level disk read, certain NFS operations, some driver paths). The kernel will not deliver *any* signal, including SIGKILL, to a process while it's parked in that state — not because the kernel is refusing on principle, but because signal delivery itself requires briefly running code in the context of that process, and a process wedged inside an uninterruptible kernel operation doesn't get scheduled to run any code, including its own signal-delivery path, until the kernel operation it's stuck in resolves one way or another.

```
$ ps -o pid,stat,comm -p 5190
  PID STAT COMMAND
 5190 D    rsyncd
$ kill -9 5190
$ ps -o pid,stat,comm -p 5190
  PID STAT COMMAND
 5190 D    rsyncd
```

The `kill -9` returns immediately and reports success — the signal was queued — but the process is still sitting there in D state afterward, because queuing a signal and delivering it are different things, and delivery is exactly the step that requires the process to be scheduled. This is not a hung terminal or a stale `ps` reading; the process is genuinely, currently unkillable by any signal until whatever kernel-level I/O it's blocked on either completes or times out on its own. The practical operator move here is not a sharper kill command — there isn't one — it's identifying and fixing whatever's actually stuck underneath (a hung mount, a failing disk, an unresponsive NFS server), because the D-state process is a symptom, not the disease.

### The PID 1 problem in containers

This is where signals meet a container-specific trap that has nothing to do with the application code being wrong and everything to do with a kernel convention nobody thinks about until it bites them. On a normal Linux box, **PID 1** — `init`, or `systemd` on most modern distributions — carries two responsibilities baked into the kernel's behavior toward that specific PID: it **reaps zombies** (any orphaned child process gets re-parented to PID 1, and PID 1 is expected to call `wait()` on them so they don't accumulate as zombies forever), and it receives signals with the kernel's *default disposition rules relaxed* — specifically, if PID 1 has not explicitly registered a handler for a signal, the kernel does **not** apply that signal's normal default action to it. A plain `kill -TERM 1` on a normal box does nothing, by kernel design, unless `init` chose to handle it.

Now put your application directly as PID 1 inside a container — which is exactly what happens by default when a `Dockerfile`'s `CMD` runs your app directly, with no wrapper. Your Node process, or whatever it is, is now PID 1 inside that container's PID namespace, and it inherited both of PID 1's kernel-level responsibilities whether it was written with them in mind or not:

- **Signals silently vanish.** Unless the application explicitly registers a SIGTERM handler — the exact `process.on('SIGTERM', ...)` snippet from earlier — the SIGTERM that Docker or Kubernetes sends on shutdown does nothing at all, because PID 1's relaxed default-disposition rule means "no handler registered" is treated as "ignore it," not "terminate." The container then sits there until the orchestrator's grace period expires and SIGKILL lands — every shutdown becomes a hard kill, and the graceful shutdown sequence never even starts, not because the code forgot to drain, but because the signal never reached any code at all.
- **Zombies accumulate.** If your application spawns any child processes (a shell-out, a subprocess for image processing, anything using `exec` under the hood), and doesn't itself implement zombie-reaping, those children's exit status is never collected. On a normal box PID 1 (`systemd`) does this reaping for free; inside the container, your app *is* PID 1 and inherited a job it almost certainly never intended to do.

The fix is one of two shapes, and both are common in production:

- **Handle it explicitly in the app** — register the SIGTERM handler (solves the signal problem) and, if the app spawns children, reap them properly. This works but puts container-lifecycle plumbing inside application code that shouldn't need to know about PID 1 semantics.
- **Use a minimal init shim as PID 1 instead** — a tiny process (the class of tool commonly used here is something like `tini`) that becomes PID 1 in your app's place, forwards signals correctly to your actual application process, and reaps zombies on its behalf, restoring normal `init` semantics without the weight of a full init system. Your app then runs as PID 2 or later, back to receiving the *normal* default signal dispositions from the table earlier in this lesson — SIGTERM terminates it by default unless it registers a handler, exactly as if it were running outside a container.

```mermaid
flowchart TD
    A["docker run myapp<br/>(no init shim)"] --> B["App process becomes PID 1<br/>inside container namespace"]
    B --> C{"App registered<br/>a SIGTERM handler?"}
    C -->|"no"| D["PID 1 default rule:<br/>unhandled signal is ignored"]
    D --> E["Container ignores SIGTERM entirely<br/>waits out grace period"]
    E --> F["Orchestrator sends SIGKILL<br/>hard kill, no drain"]
    C -->|"yes, explicitly"| G["Handler runs graceful shutdown<br/>(stop, drain, release, exit)"]
    H["docker run --init myapp<br/>(init shim as PID 1)"] --> I["Shim is PID 1,<br/>app runs as PID 2+"]
    I --> J["Shim forwards SIGTERM to app<br/>+ reaps app's zombie children"]
    J --> K["App receives SIGTERM<br/>under normal default disposition"]
```

*The PID 1 trap is not a bug in your application — it's a kernel convention silently applying to whatever process happens to occupy slot 1, whether or not that process was written with the job in mind.*

Either fix restores the same guarantee: SIGTERM reaches application code where it can actually be handled, instead of being absorbed by a kernel rule about PID 1 that has nothing to do with what your code does or doesn't do.

## The workflow (copy this)

The sequence a staff-level operator runs when verifying — or debugging — graceful shutdown, in order, each step answering a question before the next one starts.

**1. Does the process even register a SIGTERM handler?** Check the code, not the assumption. In Node, grep for the listener; in other runtimes, check for the equivalent signal-registration call. If there's no handler, skip straight to step 6 — there's nothing to verify, only something to add.

**2. Send SIGTERM manually and watch behavior, not just the exit.**

```
$ kill -TERM 4821
$ ps -o pid,stat,etimes -p 4821
  PID STAT ELAPSED
 4821 S       3
```

A process still alive a few seconds after SIGTERM, in `S` state and still handling requests, is draining as designed — this is the expected middle of the sequence, not a failure to notice.

**3. Confirm new work is actually being refused during the drain window.**

```
$ curl -sS -o /dev/null -w "%{http_code}\n" http://localhost:8080/health
000
```

A connection refused or reset here, immediately after SIGTERM, confirms step 1 of the sequence (stop accepting) took effect — the listening socket is closed even while in-flight work continues underneath.

**4. Confirm in-flight work actually finishes rather than getting cut.** Hold a slow request open across the SIGTERM and watch whether it completes normally or the connection drops.

```
$ time curl -sS http://localhost:8080/slow-report
{"status":"complete","rows":48213}

real    0m4.812s
```

A clean response after SIGTERM was already sent is the proof that drain is real, not aspirational — this is the single most important check in the whole workflow, because a handler that closes the listen socket but doesn't actually wait for in-flight work is a common half-implementation that looks correct until it's tested under load.

**5. Measure real drain time against the configured grace period.** Time step 2 through full exit under realistic load, not an idle process, and compare it against `TimeoutStopSec` / `terminationGracePeriodSeconds`.

```
$ systemctl show myapp -p TimeoutStopSec
TimeoutStopSec=30
```

If measured drain time under load approaches or exceeds this number, every deploy is a coin flip between graceful exit and silent SIGKILL — fix the grace period, the drain logic, or both, before this surfaces as a mystery in production.

**6. Check for D-state before assuming a kill will work.**

```
$ ps -o pid,stat,comm -p 4821
  PID STAT COMMAND
 4821 D    myapp
```

If the state is `D`, stop reaching for `kill -9` — it will queue but not deliver. Go find what kernel-level I/O the process is blocked on instead; the signal problem is downstream of an I/O problem.

**7. If running in a container, verify what's actually PID 1.**

```
$ docker top mycontainer
UID   PID   PPID  C  STIME  TTY  TIME     CMD
root  8842  8821  0  09:12  ?    00:00:01 node server.js
```

If the application binary itself shows as PID 1 inside the container (not a shim like `tini`), re-run steps 2–4 specifically against the containerized process — this is exactly the configuration where SIGTERM handling silently no-ops even though the identical code works correctly when run outside a container.

## Produce the artifact

The artifact for this rung is a shutdown verification log — proof the graceful path was actually exercised, not just coded and assumed to work. Fill in real observations from your own service (or the transcripts above if practicing) in this shape:

```
GRACEFUL SHUTDOWN VERIFICATION — <service name> — <timestamp>

1. SIGTERM handler present in code:        yes / no  (file/line: ___)
2. Behavior on SIGTERM:                    drains / dies immediately
3. New connections refused during drain:   yes / no  (curl result: ___)
4. In-flight request completes normally:   yes / no  (response: ___, timing: ___s)
5. Measured p99 drain time under load:     ___s
6. Configured grace period:                ___s  (systemd TimeoutStopSec /
                                                    k8s terminationGracePeriodSeconds)
7. Drain time vs grace period:             safe margin / TOO CLOSE / EXCEEDS
8. PID 1 inside container:                 app directly / init shim (tini/other)
9. If app is PID 1: SIGTERM reaches it?    yes / no (verified via step 2, in-container)
10. D-state encountered during test:       no / yes (root cause: ___)
```

Filling this out honestly — especially steps 4 and 9, the two most commonly assumed-but-never-tested lines — is the artifact: documented proof that "we handle SIGTERM" means something verified, not just something written in a comment above a handler nobody has actually exercised under load.

## Pitfalls

**Assuming a SIGTERM handler that exists is a SIGTERM handler that works.** Registering `process.on('SIGTERM', ...)` and calling `process.exit(0)` immediately inside it — without waiting for `server.close()`'s callback — looks graceful in the code and behaves identically to no handler at all in practice, because it exits before draining anything. The bug is invisible in a diff and only shows up as dropped requests under real deploy traffic.

**Setting the grace period once and never re-measuring it.** Drain time grows as request handling logic grows, as traffic patterns shift, as new slow endpoints get added. A `TimeoutStopSec=30` that was generous a year ago can silently become too short today, and the failure mode — some fraction of requests hard-killed on every deploy — produces no alert, just a slow bleed of 5xx errors that correlates with deploy timing if anyone bothers to check.

**Reaching for `kill -9` as a first move instead of a last one.** The muscle-memory habit of `kill -9` because "it always works" throws away the drain sequence every single time it's used against a process that could have shut down gracefully instead. It should be reserved for the case this rung actually justifies it: a process confirmed stuck, not merely a process taking longer to respond than expected.

**Trying to `kill -9` a D-state process repeatedly, expecting the Nth attempt to work.** It will not. The signal queues but cannot be delivered until the kernel-level I/O resolves. Repeated kill attempts waste operator time that should go toward diagnosing the underlying I/O stall — a hung disk, an unresponsive NFS mount, a driver issue — because that's the actual problem, and the process being unkillable is just the visible symptom of it.

**Running an application directly as PID 1 in a container with no signal handling and no init shim.** This is the single most common real-world graceful-shutdown failure this rung diagnoses in practice, and it's silent: local testing (running the app directly, not in a container) shows correct SIGTERM handling, because outside a container the app isn't PID 1 and gets normal signal defaults — the bug only appears in the containerized deployment, which is exactly where nobody's watching for it during development.

**Forgetting that child processes need reaping when the app itself is PID 1.** Even with SIGTERM correctly handled for the main app, any subprocess spawned from inside a PID-1 application accumulates as a zombie unless something explicitly reaps it — a slow resource leak that looks unrelated to shutdown handling until `ps` shows a growing pile of `Z` state entries inside the container.

**Confusing a slow shutdown with a hung one.** A process still running 20 seconds after SIGTERM, inside a 30-second grace period, actively finishing real in-flight work is not stuck — it's the drain step working as designed. Killing it early "to speed up the deploy" defeats the entire point of having sent SIGTERM in the first place.

## Terms used

- **Signal** — an asynchronous kernel-delivered notification to a process; a number, not a payload, that can interrupt running code to run a handler.
- **SIGTERM** — the general-purpose "please terminate" signal; catchable, and the standard first move of any orchestrator or service manager closing a process down.
- **SIGKILL** — the unconditional termination signal; uncatchable by design, delivered directly by the kernel with no chance for the process to run any cleanup code.
- **SIGSTOP** — the unconditional pause signal; uncatchable, distinct from termination, and outside this lesson's main thread but sharing SIGKILL's uncatchable design.
- **SIGHUP / SIGINT** — catchable signals with strong conventional meanings ("reload config" and "interrupt from terminal," respectively) beyond their literal historical origin.
- **Default disposition** — what happens to a signal if the process registers no handler for it; varies by signal (terminate, ignore, stop) and, for PID 1 specifically, is relaxed by the kernel.
- **Signal handler** — application code registered to run instead of the default disposition when a catchable signal arrives.
- **Graceful shutdown sequence** — stop accepting new work, drain in-flight work, release resources, exit — the four ordered steps a well-behaved process runs in response to SIGTERM.
- **Grace period** — the window (`TimeoutStopSec` in `systemd`, `terminationGracePeriodSeconds` in Kubernetes) between sending SIGTERM and unconditionally sending SIGKILL if the process hasn't exited.
- **D state (uninterruptible sleep)** — a process state where the process is blocked in a kernel operation the kernel will not interrupt to deliver any signal, including SIGKILL.
- **PID 1** — the first process in a PID namespace (or the whole system), which inherits kernel-level responsibilities for zombie reaping and relaxed signal defaults, intentionally or not.
- **Zombie process** — a process that has exited but whose exit status hasn't been collected via `wait()` by its parent; accumulates when the parent (including a PID-1 application) doesn't reap children.
- **Init shim** — a minimal PID 1 substitute (the class of tool `tini` represents) that forwards signals correctly to the real application and reaps zombies on its behalf, restoring normal signal semantics inside a container.

## Going deeper

- [../concepts.md](../concepts.md) — the full ten-rung ladder this lesson belongs to; Rung 1's process states (R/S/D/Z) are the prerequisite for this lesson's D-state and zombie material, and Rung 8 (cgroups and containers) is the next rung's continuation of the container-specific story.
- [../rubric.md](../rubric.md) — self-place before and after this lesson; Level 7 is the honest bar this lesson is written to clear.
- [../tools.md](../tools.md) — the instrument-panel treatment of `ps` (reading the STAT column) and `dmesg` (reading a kill's aftermath), framed as "what question does this answer."
- [../debug.md](../debug.md) — the debugging playbook that sequences a D-state or PID-1 signal investigation into a live incident response.
