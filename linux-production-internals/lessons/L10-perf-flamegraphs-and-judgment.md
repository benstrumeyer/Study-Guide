# The Systems Profiler

> A flame graph is a census of where the CPU actually lives — profile before you optimize, or you're renovating rooms nobody enters.

**Tier:** Rung 10 — The Systems Profiler
**Lesson handle:** *A flame graph is a census of where the CPU actually lives — profile before you optimize, or you're renovating rooms nobody enters.*

---

## Intuition

Every rung below this one taught you to read a single instrument — `/proc`, the load average, the fd table, `epoll`, `free`, signals, cgroup files, the tool belt. Each of those instruments answers one question well and stays silent about everything else. This rung is not a new instrument. It's the discipline of an architect walking a building that nine different inspectors have already each certified their own floor of, and being asked the one question none of them was hired to answer: *where, precisely, does the money actually go, and is spending more of it even the right move?*

Picture a city planner trying to decide where to widen a road. She could walk the city and eyeball which buildings *look* tall and important — the skyscraper downtown, obviously, must be where everyone's headed. Or she could commission an actual census: stop a representative sample of people at regular intervals, all day, every day for a week, and simply write down where each one currently stands. At the end of the week she doesn't have opinions, she has *counts* — and when she plots those counts as a skyline, width for population, the picture that emerges is often nothing like her eyeball guess. The tall building downtown might have a hundred people in it. The unremarkable strip mall on the edge of town, visited constantly by thousands, is where the real traffic is. Height told her nothing about population; only width did.

That census is exactly what `perf record` does to a running program, and the skyline it draws is a **flame graph**. It doesn't reason about your code, doesn't understand your algorithm, doesn't care which function *looks* important. It interrupts the CPU thousands of times a second, writes down the call stack it finds — who's executing, and who called who, all the way down — and after enough samples, tallies which stacks showed up most. Width in the final picture is sample count, which is a direct, honest proxy for *time actually spent on-CPU*. A function occupying 40% of the horizontal picture was genuinely running 40% of the sampled time. A function buried eleven frames deep isn't automatically the hot one — depth is just how many calls it took to get there, and a deep, narrow spire that never widens is a function nobody spends any real time in, no matter how impressive the call chain looks.

This is the capstone rung because profiling is where every earlier lesson gets tested at once. You don't reach for `perf` on a hunch — Rung 9 already taught you that tools answer questions, not curiosity, and profiling is the most expensive question in the whole belt, so it only gets asked after cheaper tools have already narrowed the world to "this is on-CPU" (Rung 3's `%us`, Rung 9's `top` header). Once you're profiling, you're reading a picture whose blind spots you can only understand by already knowing what "on-CPU" excludes — which means understanding process state (Rung 1's R vs D vs S), why a thread can be busy without executing a single instruction (Rung 5's `epoll_wait`), why a cgroup can silently steal CPU-seconds from a process that never shows up as slow in its own code (Rung 8's throttling). And the final judgment this rung demands — *is the fix a faster function, or is the fix more capacity, a different design, or nothing at all* — is the same judgment every rung below has been quietly building toward: tools describe reality, they don't tell you what to do about it. That's still your job, and it's the one no dashboard automates away.

## What's actually happening

### Sampling versus tracing — the distinction the whole rung sits on

Rung 9 introduced `strace`, and its defining property was overhead: it stops the target process at *every single syscall*, inspects it, and lets it continue — complete, exhaustive, and brutally expensive, because the kernel is doing extra work on every one of potentially millions of events. That's **tracing** — instrumenting every occurrence of the thing you're watching.

`perf record` in its default CPU-profiling mode does something fundamentally different: **sampling**. Instead of instrumenting every instruction or every function call, it arranges for a timer interrupt to fire at a fixed frequency — say, 99 times a second — and on each interrupt, it does one cheap thing: it walks the current call stack, right there in that instant, and records it. It doesn't slow down the 99% of time between interrupts at all, because it isn't watching continuously; it's taking snapshots. The overhead is proportional to sample rate, not to how much work the program is doing, which is why a profiler running at a sane frequency costs a percent or two of CPU instead of `strace`'s order-of-magnitude tax.

The tradeoff is statistical, not exhaustive: a function that runs for one microsecond between two samples can be invisible to the profiler entirely — it simply never happened to be on the stack at a sample point. Run for long enough at a reasonable rate, though, and the law of large numbers makes the sample proportions converge on the true proportions of time spent. That convergence is the whole reason a flame graph's width is trustworthy: it isn't a guess, it's a statistically sound estimate built from enough independent snapshots that the noise averages out.

### `perf record` and `perf report` — the raw capture

```
$ sudo perf record -F 99 -a -g -- sleep 30
[ perf record: Woken up 12 times to write data ]
[ perf record: Captured and wrote 3.421 MB perf.data (8213 samples) ]
```

Reading that invocation literally: `-F 99` sets the sample frequency to 99Hz (a deliberately non-round number, chosen so the sampling clock doesn't accidentally lock into step with some periodic thing in the system — a common convention, not a magic requirement). `-a` samples system-wide, across every CPU and every process, not just one target. `-g` captures the call graph (the full stack), not just the single instruction pointer that was executing — without `-g` you'd get *what* function was running with no idea *who called it*, which is nearly useless for a flame graph. `sleep 30` here is the classic trick for "record everything on the box for 30 seconds and then stop" — `perf` samples for exactly as long as the given command runs, and `sleep` is a convenient, harmless stand-in when you want a fixed duration rather than tracing one specific process.

`perf.data` is the raw output — a binary file of every stack sample taken. The fastest way to look at it without leaving the terminal is `perf report`:

```
$ sudo perf report --stdio | head -15
# Overhead  Command       Shared Object       Symbol
# ........  ............  ..................  .............................
#
    38.42%  node          node                [.] JSON.parse
    17.91%  node          node                [.] v8::internal::Runtime_...
     9.03%  node          libc.so.6           [.] __memmove_avx_unaligned
     6.55%  node          [kernel.kallsyms]   [k] copy_page
     4.20%  node          node                [.] Buffer::concat
     3.88%  postgres      postgres            [.] heap_hot_search_buffer
     2.14%  node          node                [.] Array.prototype.map
```

`Overhead` is the percentage of *all* samples, across every process on the box, that had this symbol on top of the stack — the single flattest, most immediate view of "where is the CPU right now." `[.]` marks userspace symbols, `[k]` marks kernel symbols — a `perf report` running system-wide will happily show you both, because the CPU doesn't care whether it's executing your code or the kernel's; a genuinely hot syscall path or a `copy_page` from memory pressure shows up right next to your own functions, which is exactly the cross-layer visibility Rung 8 and Rung 9 kept promising and this is the tool that finally delivers it directly.

`perf report`'s flat percentage view is useful for a fast "what's hot" glance, but it collapses the call tree — you lose *who called* `JSON.parse` 38% of the time, which matters enormously for deciding whether that 38% is one unavoidable hot path or three separate callers each contributing a slice. That's exactly the information a flame graph exists to preserve.

### Building the flame graph: collapse, then render

`perf.data` is binary and stack-shaped; a flame graph needs it as a specific text format first — one line per unique call stack, with a count of how many samples had exactly that stack, semicolon-joined from root to leaf. Brendan Gregg's original `FlameGraph` toolset (the reference implementation, and still the one most other flame-graph tooling either wraps or imitates) does this in two small Perl scripts:

```
$ perf script > out.perf
$ ./stackcollapse-perf.pl out.perf > out.folded
$ ./flamegraph.pl out.folded > flamegraph.svg
```

`perf script` dumps `perf.data` into a readable, per-sample text stream — one full stack trace per line, exactly as captured. `stackcollapse-perf.pl` is the aggregation step: it walks that stream and merges every sample that shares the identical stack into one line with a count, something like:

```
node;v8::internal::JSInterpreter;JSON.parse 3157
node;Buffer::concat;__memmove_avx_unaligned 741
node;Array.prototype.map;v8::internal::JSInterpreter 176
```

That first line says: the stack `node → v8::internal::JSInterpreter → JSON.parse` was captured, verbatim, in 3157 of the 8213 total samples — roughly 38%, matching `perf report`'s flat number, but now with the *ancestry* attached instead of just the leaf. `flamegraph.pl` reads that folded file and renders the SVG: each unique stack becomes a stack of rectangles, one per frame, the root at the bottom, each frame's rectangle width proportional to its sample count.

```mermaid
flowchart TD
    A["perf record -F 99 -a -g<br/>periodic interrupt samples the call stack"] --> B["perf.data<br/>raw binary samples"]
    B --> C["perf script<br/>one full stack per sample line"]
    C --> D["stackcollapse-perf.pl<br/>merge identical stacks, sum counts"]
    D --> E["out.folded<br/>stack;stack;stack count"]
    E --> F["flamegraph.pl<br/>render SVG, width = count"]
    F --> G["flamegraph.svg<br/>skyline: width = time on-CPU"]
```

*Every step is lossless aggregation, not analysis — the tool never decides what's "hot," it only counts. The width you read at the end is a direct, unopinionated tally of samples, which is exactly why it's trustworthy.*

### Reading the picture correctly — width, not height, and never chronological

The single most important habit this rung asks you to build, and the single most common way flame graphs get misread by someone seeing one for the first time:

- **Width is time on-CPU.** The wider a frame, the more total samples landed on it, which is the more total time the CPU was observed executing it (directly, or somewhere beneath it in the stack). This is the *only* axis that measures magnitude.
- **Height is call depth, not importance.** A frame stacked ten levels up from the root just means ten function calls deep — a deep, narrow spire is an expensive-*looking* call chain that actually costs almost nothing, because it's narrow. A shallow, wide plateau two frames up is where the real cost lives, however unglamorous the function name.
- **Left-to-right order is alphabetical, not chronological.** Most flame-graph renderers sort sibling frames alphabetically by function name so that identical calls from different samples visually merge into the same rectangle instead of scattering — which means the x-axis position of a frame tells you *nothing* about when it ran relative to its neighbors. Two adjacent-looking frames may have executed hours apart. If you need "what happened before what," a flame graph is the wrong picture; you want a trace timeline instead.
- **A plateau is the actual finding.** The wide, flat rectangles — usually near the top of a stack, where execution finally stopped doing anything but the actual work — are where the CPU genuinely lives. Everything below a plateau is just the call chain that got you there; the plateau itself is the destination.

The instinct every newcomer has to fight is being pulled toward the tallest, most dramatic-looking tower in the picture. Depth is visually compelling and means nothing. Width is boring-looking and means everything.

### On-CPU versus off-CPU — the blind spot that decides whether the picture even applies

Everything above describes **on-CPU profiling**: sampling only captures a stack when a thread is actively executing on a core at the moment the timer interrupt fires. A thread parked in `epoll_wait` (Rung 5), blocked in D-state on a stalled disk read (Rung 3, Rung 7), or simply sleeping on a lock is *not on a CPU* at that instant — the sampling interrupt has nothing to catch, because there's nothing running. The default flame graph is, by construction, blind to every microsecond your program spends waiting.

This is not a minor footnote; it's the single most consequential fact in this rung, because it inverts the naive reading of an "empty" or oddly-thin profile. If Rung 9's triage already told you the box is I/O-bound — high `%wa`, a process sitting in D — and you go straight to `perf record` anyway, you'll get back a flame graph that looks almost boringly uninteresting: some kernel bookkeeping, maybe an idle loop, nothing resembling the smoking gun you were hoping for. The wrong read is "well, `perf` found nothing, I guess the problem isn't CPU." The right read is: *that emptiness is the finding.* An on-CPU profile with no meaningful plateau, on a service you already know is slow, tells you directly that the slowness lives off-CPU — the program is spending its time waiting, not computing, and a fundamentally different observation approach (tracing scheduler events, or the off-CPU-focused eBPF-based tooling that instruments when threads block and for how long, distinct from `perf record`'s default sampling mode) is what you'd need to see *that* skyline instead.

```mermaid
flowchart LR
    S["Symptom: service is slow"] --> Q{"Rung 9 triage already showed:<br/>high %us, or high %wa/D-state?"}
    Q -->|"high %us — CPU is busy"| P["perf record on-CPU sampling<br/>applies directly"]
    Q -->|"high %wa, D-state, or idle CPU<br/>with high load"| O["on-CPU sampling will look empty<br/>the wait itself is invisible to it"]
    P --> R1["Flame graph plateau =<br/>real finding, profile it"]
    O --> R2["Empty-looking flame graph IS the finding<br/>go to off-CPU: scheduler events, iostat, D-state ownership"]
```

*Choosing the wrong instrument here doesn't just waste time — it produces a plausible-looking but misleading "nothing found," which is worse than no answer at all, because it feels conclusive.*

### Choosing the observation layer — matching overhead to the actual question

The tools guide already laid the toolbox out top to bottom, cheap-and-broad to expensive-and-narrow. This rung is where that ladder gets its final rung and its actual governing logic made explicit: every layer trades overhead for resolution, and the staff move is picking the *cheapest* layer that can still answer the specific question in front of you — not reflexively reaching for the most powerful tool available.

- **Counters** (`vmstat`, the header line of `top`, cgroup `.stat`/`.current` files) — near-zero overhead, coarse resolution. They tell you *that* something is elevated, never *why* or *which specific call*.
- **`/proc` reads** (Rung 2) — still cheap, point-in-time, and become a rate the moment you sample twice and diff. Resolution improves to "this specific process, this specific fact" but still no causal chain.
- **`strace`** (Rung 9) — exhaustive, not statistical, and expensive enough to warp the very timing it's measuring. Answers "which syscall, in what order, with what arguments" with total fidelity, at a cost that makes it unsuitable for anything but a short, deliberate, bounded window.
- **`perf` sampling** — moderate, tunable overhead (governed by sample frequency), statistical rather than exhaustive, and the only one of the four that shows you the *call stack* — not just "a syscall happened" but "this specific chain of function calls was on-CPU when we looked, over and over, at this proportion of the time."

The question decides the layer, every time. "Is memory pressure elevated right now" is a counters question — don't spin up `perf` for it. "Which function is burning the CPU that `top` already told me is pegged" is exactly a `perf` question, and *only* a `perf` question, because nothing cheaper can name a specific function inside a specific call chain. Reaching for `perf` to answer a question a counter could have answered in one read is the profiler equivalent of `strace`-ing a process that's obviously just fine — expensive theater, not diagnosis.

### Cross-layer diagnosis — the whole ladder in one incident

The reason this is the capstone rung and not just "one more tool" is that a real profiling session almost never stays inside one layer. A representative walk through what that actually looks like, tying every earlier rung together:

A service's p99 latency has crept up over the past week. Rung 9's triage sweep: `top`'s header shows moderate `%us`, nothing alarming, load average roughly matches core count — this doesn't look like a classic CPU-bound or D-state-wedge story on the surface. But the symptom is real, so you go one layer deeper and check the cgroup this service runs in (Rung 8): `cpu.stat` shows `nr_throttled` climbing steadily, a meaningful fraction of periods. That's the actual root — the *host* has spare CPU, `top` on the host looks calm, but this cgroup's own quota is exhausted routinely, and every throttled period is latency the application never generated and no amount of code-level optimization will remove. You confirm with `cpu.pressure`: `some avg10` rising, not a historical blip.

Now the judgment call. You *could* still run `perf record` inside this cgroup and get a flame graph — and it would show you real, honest plateaus, because the code genuinely is on-CPU during the periods it's allowed to run. But optimizing whatever function is widest in that picture would be solving the wrong problem: the code isn't inefficient, its *ration* is too small for the work it's correctly doing. The fix here is a `cpu.max` change or a workload-shape change (batch fewer, larger operations per period instead of many small ones), not a faster function — and running `perf` first, without checking `cpu.stat` first, would have handed you a technically-accurate flame graph that pointed you at exactly the wrong kind of fix.

Contrast that with a second, superficially similar incident: same symptom, p99 creeping up, but this time `cpu.stat` shows `nr_throttled` flat at zero — plenty of quota headroom. *Now* `perf record` earns its keep, and the flame graph shows a genuinely wide plateau in a JSON-parsing routine that's clearly doing more work than it should, called from a code path that re-parses the same payload three times per request instead of once. That's a real, fixable, code-level hot spot — and the fix genuinely is a faster (or fewer-calls) function, because the ration wasn't the constraint this time; the code was.

Same starting symptom, same tool available, two entirely different diagnoses — and the only thing that told them apart was checking the cheaper, cgroup-level signal *before* trusting the more expensive, code-level one. That ordering discipline — counters and `/proc` and cgroup files before `perf`, `%us` before flame graphs, "did the kernel already record a verdict" before theorizing — is Rung 9's whole thesis, now applied at the top of the ladder instead of the bottom.

```mermaid
flowchart TD
    A["p99 latency rising"] --> B["top header:<br/>%us moderate, load ~ core count"]
    B --> C["Check cgroup cpu.stat<br/>before profiling the code"]
    C --> D{"nr_throttled climbing?"}
    D -->|yes| E["Throttling is the cause<br/>fix: raise cpu.max or batch work<br/>DO NOT chase a flame graph plateau here"]
    D -->|no, quota healthy| F["perf record is now the right tool<br/>flame graph plateau is a real code finding"]
    F --> G["Widest plateau names the actual<br/>fixable hot function"]
```

*Two incidents with the identical starting symptom diverge entirely on one cheap check — that check, not the profiler, is what decided whether the eventual fix was infrastructure or code.*

### The architect's judgment call — what a flame graph does not decide for you

A flame graph is scrupulously honest about *where time goes*. It has no opinion whatsoever about *what you should do about it*, and conflating "I found the hot spot" with "I know the fix" is the single most expensive mistake at this rung. Three genuinely different verdicts can sit behind the exact same wide plateau:

- **It's a real inefficiency — fix the code.** The function is doing unnecessary work: redundant computation, an accidentally quadratic loop, a serialization step nobody needed. This is the case profiling gets famous for, and it's real, but it's also the *minority* case in a mature, previously-profiled system — the easy wins tend to get found early.
- **It's correctly-sized load — the fix is capacity, not code.** The widest frame is a hash function, a memcpy, a JSON parse — genuinely necessary work, genuinely already close to as fast as that operation gets, just happening more often than one instance of the service can keep up with. The flame graph is telling the truth: this *is* where the CPU goes, and it's supposed to. The fix is horizontal scaling, caching to avoid repeating the work, or a cgroup/instance-size increase — not a rewrite chasing marginal microseconds out of an already-tight function.
- **It's a kernel-side plateau — the fix is architectural, not a faster function at all.** When the widest frame sits inside `[kernel.kallsyms]` — lock contention, memory reclaim, syscall dispatch overhead — no amount of tightening your own code touches it, because your code isn't where the time is going; the *pattern* of how your code talks to the kernel is. The fix is fewer, larger syscalls instead of many small ones, a different data structure that needs fewer allocations, or removing a lock that's serializing work that could run in parallel. Recognizing a kernel-side plateau is the signal to stop looking at your own function bodies entirely and start looking at your *call pattern*.

The staff-level habit is asking, out loud, before touching a single line of code: *is this plateau wide because the code is wasteful, wide because the load genuinely demands this much work, or wide because of how the code talks to the layer below it?* Those three answers point at three completely different teams, timelines, and fixes, and a flame graph — for all its honesty about *where* — will never tell you which of the three you're looking at. That distinction is the actual judgment this entire guide has been building toward, one rung at a time: every earlier lesson taught you to read an instrument faithfully; this one teaches you that reading the instrument faithfully is necessary and not sufficient. The last mile is always a human decision.

## The workflow (copy this)

This is the sequence a staff-level profiler runs, end to end — and it deliberately front-loads everything cheaper than `perf`, because that ordering is the entire discipline of this rung.

**1. Confirm, cheaply, that you're actually looking at an on-CPU problem before profiling at all.**

```
$ top -bn1 | head -5
top - 14:22:07 up 41 days,  3:12,  1 user,  load average: 3.94, 3.81, 3.60
%Cpu(s): 71.2 us,  8.1 sy,  0.3 wa,  20.4 id
```

High `%us`, low `%wa`, load roughly tracking core count — this is genuinely a CPU-bound picture, and profiling is the right next move. Had `%wa` been the elevated number instead, you'd go to `iostat` and D-state investigation (Rung 9), not `perf`.

**2. If containerized, check the cgroup's own CPU accounting before trusting host-level numbers.**

```
$ cat /sys/fs/cgroup/mygroup/cpu.stat
usage_usec 84213902
nr_periods 40122
nr_throttled 118
throttled_usec 2140000
```

`nr_throttled` at a small fraction of `nr_periods` here rules out the throttling story from Rung 8 — the cgroup is spending real, unthrottled CPU-seconds doing something, which is the precondition for a code-level profile actually meaning anything.

**3. Capture a sample window at a reasonable frequency.**

```
$ sudo perf record -F 99 -a -g -- sleep 30
[ perf record: Captured and wrote 3.421 MB perf.data (8213 samples) ]
```

30 seconds is long enough to average out noise, short enough not to accumulate an unwieldy file. `-F 99` keeps overhead low; raise it only if the workload is short-lived and you need more samples in a smaller window.

**4. Get the fast flat view first.**

```
$ sudo perf report --stdio | head -10
    38.42%  node   node   [.] JSON.parse
    17.91%  node   node   [.] v8::internal::Runtime_...
     9.03%  node   libc.so.6  [.] __memmove_avx_unaligned
```

This alone often confirms or kills a hypothesis in seconds — if the top symbol isn't remotely where you expected, you've just saved yourself from rendering an SVG to learn what a text table already told you.

**5. Build the flame graph for the shape a flat table can't show — the call chain.**

```
$ perf script > out.perf
$ ./stackcollapse-perf.pl out.perf > out.folded
$ ./flamegraph.pl out.folded > flamegraph.svg
```

**6. Read it by width, note the widest plateau and its full ancestry, and ask which of the three verdicts it is.** Wasteful code? Correctly-sized load? Kernel-side pattern? Name it explicitly before proposing a fix.

**7. If the profile looks unexpectedly empty or thin, treat that as data, not a dead end.** Cross-check `%wa`, process state, and whether the symptom you're chasing is actually off-CPU (blocked on I/O, a lock, or a peer) — an on-CPU profiler cannot see that, and the emptiness is telling you exactly that.

**8. State the verdict and the layer, out loud, before touching code.** "The widest plateau is application-level, it's genuinely wasteful, the fix is code" is a different sentence — and a different next ticket — than "the widest plateau is real work, the fix is capacity" or "the throttling in step 2 was the actual cause and this whole profile was a detour."

## Produce the artifact

The artifact for this capstone rung is a full profiling verdict — proof you walked the ladder in order, not proof you can render a pretty SVG.

```
SYSTEMS PROFILE — <service/cgroup> — <timestamp>

Triage (before profiling):
  top %us / %sy / %wa / %id:        ___ / ___ / ___ / ___
  Load average vs core count:       ___
  Conclusion — on-CPU world confirmed?    yes / no (if no, stop, go off-CPU)

Cgroup check (if containerized):
  cpu.stat nr_throttled / nr_periods:     ___ / ___  (___%)
  Conclusion — throttling ruled out?      yes / no (if no, that IS the finding)

Capture:
  perf record frequency / duration:       ___ Hz / ___ s
  Total samples captured:                 ___

Flat view (perf report):
  Top symbol + overhead %:                ___
  Matches pre-capture hypothesis?         yes / no

Flame graph:
  Widest plateau (function + full ancestry):   ___
  Plateau share of total width (approx):       ___%
  Kernel-side or userspace?                    ___

Verdict — which of the three:
  [ ] Real inefficiency — fix is code (name the change)
  [ ] Correctly-sized load — fix is capacity/caching, not the function
  [ ] Kernel-side pattern — fix is call-pattern/architecture, not a faster function
  [ ] Profile came back empty/thin — problem is off-CPU, different instrument needed

Cross-layer notes: which earlier rungs' signals corroborated this verdict
  (cpu.stat, memory.events, ss state, iostat await, dmesg, etc.)
```

Fill that from a real capture, or from the transcripts above while practicing, and you've produced the actual deliverable of this rung: evidence that you didn't jump straight to `perf` on a hunch, that you can read width honestly instead of chasing tall towers, that you checked for the off-CPU blind spot rather than trusting an empty-looking profile at face value, and that you named which of the three verdicts you landed on — instead of handing someone a flame graph screenshot and calling that an answer.

## Pitfalls

**Reading height as importance.** The single most common flame-graph misread there is. A deep, narrow spire is an expensive-looking call chain that costs almost nothing; a shallow, wide plateau is where the CPU actually lives. Train your eye to scan for width first, ignore depth as a signal of magnitude entirely.

**Reading left-to-right position as chronological order.** Sibling frames are typically sorted alphabetically to merge identical calls visually — adjacent rectangles are not "this happened right before that." If you need a timeline, a flame graph is the wrong artifact; you want a trace view instead.

**Profiling before triage.** Reaching for `perf record` as the first move on a vague "it's slow" ticket, skipping the free `top`/`ps`/cgroup checks that would have told you in five seconds whether this is even an on-CPU problem. This is the profiler-specific version of Rung 9's core lesson, and it wastes the most expensive tool in the belt on a question a counter could have answered.

**Trusting an on-CPU profile as complete.** The default flame graph is blind to everything off-CPU — I/O waits, lock contention, sleeping, D-state. A thin or empty-looking capture on a service you *know* is slow doesn't mean "no problem here"; it means the problem is off-CPU and you need a different instrument, not a longer capture window.

**Optimizing a plateau without naming which of the three verdicts it is.** Shaving microseconds off a function that's already doing the minimum necessary work for genuinely elevated load doesn't fix anything — it burns engineering time chasing a number that was never the actual constraint. Say out loud whether the fix is code, capacity, or architecture before writing a single line.

**Missing symbols and blaming the tool.** A flame graph full of `[unknown]` frames or raw hex addresses usually means missing debug symbols, a stripped binary, or a JIT'd language runtime that needs a symbol-map generator — not that the profiler is broken. Fix the symbol resolution (debug packages, frame pointers enabled, a runtime-specific symbolizer) before concluding the technique doesn't work on your stack.

**Profiling with too aggressive a sample rate on a latency-sensitive production path.** Sampling overhead is real, just much smaller than tracing's — cranking the frequency far past what you need (chasing a rare event) can start to matter on a hot path. Use the lowest frequency that still gives you a statistically solid picture for the duration you can afford to capture.

**Confusing a system-wide capture with a single-process one.** `-a` captures every process on the box, which is exactly right for "what's using this host's CPU" but will bury your target process's stacks under noise if something else is also busy. Narrow to a specific PID when you already know who you're chasing; go system-wide only when you're still discovering who the culprit even is.

## Terms used

- **Sampling** — periodically interrupting execution to record a snapshot (here, a call stack) rather than instrumenting every occurrence; statistical, low-overhead, the basis of `perf record`'s default CPU profiling.
- **Tracing** — instrumenting and recording *every* occurrence of an event (every syscall, for `strace`); exhaustive and complete, at much higher overhead.
- **`perf record`** — the Linux kernel's sampling profiler frontend; captures periodic stack samples to `perf.data`.
- **`perf report`** — the flat, aggregated view of `perf.data`, one line per symbol with its overhead percentage; the fast first read before rendering a full flame graph.
- **Flame graph** — a visualization of aggregated call stacks where rectangle width is proportional to sample count (time on-CPU) and height is call depth; width is the only axis that measures magnitude.
- **Folded stack format** — the intermediate text format (`stack;stack;stack count`) that collapses identical call stacks into one line with a count, produced by tools like `stackcollapse-perf.pl` before rendering.
- **Plateau** — a wide, flat region of a flame graph; the actual finding, where the CPU genuinely spends its time.
- **On-CPU profiling** — sampling that only captures a thread when it's actively executing on a core; blind to any time spent blocked or waiting.
- **Off-CPU analysis** — a separate discipline (tracing scheduler events / block and wake times) needed to see time spent waiting — I/O, locks, sleep — which on-CPU sampling cannot show.
- **Observation layer** — the tiered set of instruments (counters → `/proc` → `strace` → `perf`) trading overhead for resolution; choosing the cheapest layer that still answers the question is the core discipline of Rungs 9 and 10 together.
- **Symbol resolution** — mapping raw instruction addresses back to human-readable function names; requires debug info, and fails visibly (`[unknown]`, raw hex) on stripped binaries or unsymbolized JIT'd code.

## Going deeper

- [../concepts.md](../concepts.md) — the full ten-rung ladder this lesson closes out. Every earlier rung supplied one instrument or one failure mode this rung's cross-layer diagnosis draws on directly — Rung 3's process states, Rung 5's `epoll` waiting, Rung 8's throttling, Rung 9's USE sweep and tool-belt ordering discipline.
- [../rubric.md](../rubric.md) — self-place before and after this lesson; Level 10 is written specifically to require the judgment call this lesson centers, not just the mechanics of running `perf`.
- [../tools.md](../tools.md) — the instrument-panel entry on `perf` and flame graphs sits inside the same escalation ladder this lesson formalizes as "choosing the observation layer."
- [../debug.md](../debug.md) — the debugging playbook's triage sequence is this rung's cheap-checks-before-profiling discipline applied to a live incident from the very first minute.
- [../../operating-systems/_index.md](../../operating-systems/_index.md) — the theory beneath the CFS scheduler and interrupt mechanics that make sampling possible at all.
- [../../profiling-benchmarking/_index.md](../../profiling-benchmarking/_index.md) — where this rung's `perf`/flame-graph treatment goes deeper still, into sampling frequency selection, alternative profilers, and off-CPU tooling in full.

You've now climbed the whole ladder — from "what's a PID" to standing in front of a flame graph, correctly reading its width, correctly distrusting its silence, and correctly refusing to let it make the final call for you. That refusal is the actual credential. Anyone can run `perf record`. What the pager needs at 3am is the person who reads the plateau, asks *is this code, capacity, or architecture*, and answers it — calmly, out loud, before touching anything.
