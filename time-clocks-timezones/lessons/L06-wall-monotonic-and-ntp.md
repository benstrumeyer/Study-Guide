# Wall Clocks, Monotonic Clocks and NTP

> Every machine carries two clocks — one that tells humans the time and can jump, and one that only measures elapsed time and never lies backwards — and most timing bugs come from asking the wrong one.

**Tier:** 6/10 - Machine Clocks: Wall vs Monotonic, NTP | **Lesson handle:** `L06-wall-monotonic-and-ntp`

## Intuition

Imagine you're timing a friend's lap around a track. You have two tools in your pockets: a wristwatch and a stopwatch.

The wristwatch tells you *what time it is* — "3:42 PM." It's useful precisely because everyone else's wristwatch is trying to say the same thing. But to stay in agreement with the rest of the world, it sometimes gets *adjusted*. You notice it's running two minutes fast, so you set it back. If you were using the wristwatch to time the lap and you happened to adjust it mid-lap, you might conclude your friend ran a lap in negative thirty seconds.

The stopwatch tells you *how much time has passed* — "84.3 seconds." It has no idea what time it is, and it doesn't care. Nobody ever "corrects" a stopwatch mid-measurement, so its readings only ever increase. But your stopwatch reading is meaningless to anyone else: if your friend across town says "my stopwatch reads 5,000 seconds," that tells you nothing about what your stopwatch should read.

Every computer contains both of these. The **wall clock** (also called the time-of-day or real-time clock) is the wristwatch: it answers "what time is it?", it's settable, and the operating system quietly adjusts it — sometimes smoothly, sometimes with a visible jump, occasionally *backwards*. The **monotonic clock** is the stopwatch: it answers "how long did that take?", it only moves forward, and its absolute value means nothing outside the machine (often it's just "nanoseconds since boot," or since some other arbitrary point).

Rungs 1–5 of this guide were all about the wristwatch and its costumes: instants, renderings, timezones, storage, calendar math. This rung is about the physical device underneath — and its stopwatch sibling — because the moment you write a timeout, measure a latency, or compare timestamps produced by two different machines, you've left the world of calendars and entered the world of imperfect oscillators being herded by a network protocol.

The one-sentence version of this whole lesson: **the wall clock is for telling humans the time; the monotonic clock is for measuring it — mixing them up is how timeouts fire at -3 seconds.**

## What's actually happening

### The hardware underneath: quartz and drift

At the bottom of both clocks sits an oscillator — typically a quartz crystal that vibrates at a nominally fixed frequency. The kernel counts those vibrations to advance its idea of time.

Quartz is cheap and good, but not perfect. Manufacturing variation, temperature, and age all change the actual frequency slightly. Clock error is usually expressed in **parts per million (ppm)**: a clock that's off by 1 ppm gains or loses about one microsecond per second. Commodity machines commonly drift on the order of tens of ppm — which sounds tiny until you multiply it out: tens of ppm is on the order of *a few seconds per day*. Left completely alone, two servers racked side by side will disagree by seconds within days and minutes within weeks. Temperature swings make it worse; a server working hard runs hotter and its crystal drifts differently than an idle one.

So the raw hardware guarantees you exactly nothing about agreement between machines. Everything else in this lesson is machinery for coping with that.

### The wall clock: settable, steerable, jumpy

The wall clock is the kernel's answer to "what is the current instant?" — on Unix-like systems, `CLOCK_REALTIME`, surfaced as `time.time()` in Python, `Date.now()` in JavaScript, `System.currentTimeMillis()` in Java, `time.Now()`'s wall reading in Go. It reports (roughly) seconds since the Unix epoch, which you already know from Rung 2 is a number wearing a costume.

The defining property of the wall clock is that it is **settable**. Things that move it:

- The administrator (or a startup script, or a cloud hypervisor) sets it outright.
- NTP (below) continuously nudges or occasionally yanks it to match reference time.
- A virtual machine gets paused, migrated, or restored from a snapshot, and its clock is corrected afterwards — sometimes by a lot.

Because it's settable, the wall clock can **jump forward** (missing a span of time entirely) and — the part that breaks programs — **jump backward**. Successive reads of the wall clock are *not* guaranteed to be non-decreasing. Any code that computes `end_wall - start_wall` and assumes the result is a valid elapsed duration is wrong; the result can be negative, or wildly inflated, whenever an adjustment lands between the two reads.

### The monotonic clock: forward-only, private

The monotonic clock — `CLOCK_MONOTONIC` on Linux, surfaced as `time.monotonic()` in Python, `System.nanoTime()` in Java, `performance.now()` in browsers, and folded invisibly into Go's `time.Time` (Go stores both readings and uses the monotonic one for `Sub` and comparisons when it can) — makes one promise: **successive reads never decrease**. It is not settable. NTP may gently adjust its *rate* (so that "one second" of monotonic time tracks a true second more closely) but never steps it.

The price of that promise is that the monotonic clock's absolute value is arbitrary. It typically counts from boot or some other unspecified origin. Consequences:

- A single monotonic reading, by itself, is meaningless. Only *differences* between two readings on the *same machine* (indeed, the same boot) mean anything.
- Monotonic readings must never be persisted, serialized, or sent to another machine as if they were timestamps. Machine A's monotonic value has no relationship whatsoever to machine B's.
- Across a reboot, all bets are off — the counter starts over.

One subtlety worth knowing exists without memorizing platform trivia: platforms differ on whether the monotonic clock keeps counting while the system is *suspended* (laptop lid closed). Some systems expose separate clocks for "monotonic excluding suspend" and "monotonic including suspend" (Linux distinguishes `CLOCK_MONOTONIC` from `CLOCK_BOOTTIME`). If you're timing something on devices that sleep — mobile apps, laptops — this distinction can bite: a "30-second timeout" measured on a clock that pauses during suspend might take a weekend to fire.

### Which clock for which job

This is the load-bearing decision rule of the lesson:

```mermaid
flowchart TD
    Q[I need to read a clock] --> A{Will a human, a log,\nor another machine\ninterpret the value\nas a point in time?}
    A -- yes --> W[Wall clock\nCLOCK_REALTIME]
    A -- no --> B{Am I measuring a duration:\ntimeout, latency, elapsed time,\nTTL countdown, rate limit window?}
    B -- yes --> M[Monotonic clock\nCLOCK_MONOTONIC]
    B -- no --> C{Am I ordering events\nacross machines?}
    C -- yes --> X[Neither clock is safe alone —\nyou need logical clocks or\nbounded uncertainty\nsee Rungs 8 and 9]
    C -- no --> W
    W --> W2[Accept: value may jump,\nnever subtract two readings\nand call it a duration]
    M --> M2[Accept: value is meaningless\noff this machine —\nnever persist or transmit it]
```

**The decision is one question deep: values that leave the machine or face a human come from the wall clock; durations measured on one machine come from the monotonic clock; cross-machine ordering trusts neither.**

Concretely:

| Task | Clock | Why |
|---|---|---|
| Log timestamp | Wall | Humans and log aggregators need a real instant |
| `created_at` column | Wall (as UTC, per Rung 4) | It's a fact about the world |
| Request timeout | Monotonic | A backward wall jump would fire it instantly or never |
| Latency / duration metric | Monotonic | `end - start` must be a real elapsed span |
| Cache TTL ("expire 60s after insert") | Monotonic | You want 60 *elapsed* seconds, immune to clock steps |
| Cache expiry at an absolute instant ("expire at 14:00 UTC") | Wall | The contract is an instant, not a span |
| Rate limiter window | Monotonic | Same as TTL — elapsed time |
| Benchmark | Monotonic | Obviously |
| Distributed lock lease across machines | Neither alone | See Rungs 8–10; local countdowns still use monotonic |

The TTL row deserves one caveat: if the *contract* of your cache is expressed as an absolute wall-clock deadline shared with other machines (e.g., an HTTP `Expires` header, a signed token's `exp` claim), you're stuck with wall time — the deadline is part of a cross-machine protocol. The monotonic clock covers the "N seconds from now, locally" case, which is most timeouts and most in-process caches.

### NTP: herding the wall clocks

If every wall clock drifts, why do machines mostly agree on the time? Because nearly every machine runs a time-synchronization daemon — classically **ntpd**, commonly **chrony** on modern Linux, or **systemd-timesyncd** — speaking the **Network Time Protocol** to servers that ultimately trace back to reference clocks.

The pieces worth holding onto:

**Strata.** NTP organizes time sources into layers. **Stratum 0** is the reference hardware itself — atomic clocks, GPS receivers. A **stratum 1** server is a computer directly attached to stratum-0 hardware. A **stratum 2** server syncs from stratum 1, and so on. The stratum number is a rough pedigree, not a quality score — a nearby, lightly loaded stratum 2 can beat a distant, overloaded stratum 1.

**How the offset is estimated.** The client can't just ask "what time is it?" — the answer is stale by the time it arrives. So NTP timestamps both directions of a request/response exchange and estimates the offset under the assumption that network delay is roughly symmetric (same time outbound as return). That assumption is the protocol's soft spot: asymmetric paths (congestion in one direction, asymmetric routing) translate directly into offset error the client cannot detect. Accuracy is therefore bounded by network conditions — typically on the order of milliseconds to tens of milliseconds over the public internet, and much tighter (sub-millisecond) on a well-run LAN. These are orders of magnitude, not guarantees; a saturated link or a misconfigured server can produce far worse, and NTP clients query multiple servers and discard outliers ("falsetickers") to defend against it.

**Slewing vs stepping — the crucial behavioral split.** Once the daemon knows the clock is off, it has two ways to fix it:

- **Slewing:** adjust the clock's *rate* — run it imperceptibly fast or slow until the error is worked off. Time stays continuous and monotonically increasing; no application ever sees a jump. Daemons prefer this for small offsets.
- **Stepping:** when the offset is too large to slew away in reasonable time (conventionally somewhere around a hundred milliseconds or more, depending on configuration), the daemon *sets* the clock — an instantaneous jump, forward or **backward**.

Stepping is why the wall clock's "can jump backwards" property isn't a theoretical footnote. Real, common triggers: a machine boots with a wrong clock and gets stepped once NTP converges; a VM resumes from pause with a stale clock; a laptop wakes from sleep; a machine that lost network access for a while drifts and gets yanked back on reconnect. Any long-running process on such a machine that computed durations from wall-clock reads just experienced time travel.

Here is the canonical failure, as a sequence:

```mermaid
sequenceDiagram
    participant App as Application
    participant WC as Wall clock
    participant NTP as NTP daemon

    App->>WC: read start time
    WC-->>App: 10:00:05
    Note over App: begins operation,<br/>deadline = start + 30s = 10:00:35
    NTP->>WC: offset too large to slew —<br/>STEP clock back 40s
    Note over WC: wall clock now reads 09:59:27
    App->>WC: read current time
    WC-->>App: 09:59:29
    Note over App: elapsed = 09:59:29 - 10:00:05<br/>= -36 seconds.<br/>Timeout logic: "28s until deadline...<br/>66s until deadline?!"
    Note over App: operation that should have<br/>timed out at 30s now waits ~70s —<br/>or, with a forward step,<br/>fires instantly at "0s"
```

**A wall-clock step in the middle of a wall-clock-measured timeout produces negative elapsed time — the timeout fires immediately, or far too late, depending on the step's direction.**

Had the application read the monotonic clock instead, the NTP step would have been invisible: monotonic time doesn't step, and the 30-second deadline would have meant 30 actual seconds.

**Smearing exists** — some operators eliminate certain steps by deliberately slewing through known discontinuities — but its main use case is leap seconds, which are Rung 7's story. For this rung it's enough to know: even on well-run infrastructure, you should treat "the wall clock never steps on this machine" as an operational aspiration, not an invariant your code can lean on.

### Clock skew: the gap between machines

Everything so far was one machine. Now put two in a room.

**Clock skew** is the instantaneous difference between two machines' wall clocks. Even with NTP working perfectly on both, skew is never zero — each machine is only synced to within its own error bound, and the two errors are independent. On healthy infrastructure skew is small (milliseconds-ish); on unhealthy infrastructure — a daemon crashed, a config points at a bad server, a VM was paused — skew can silently grow to seconds or minutes, *and nothing visibly breaks until it does*. Kleppmann's DDIA chapter 8 is blunt about this: a wrong clock doesn't crash; it just quietly produces wrong answers, which makes it one of the nastiest failure modes in distributed systems.

Why "compare timestamps across nodes" is a loaded gun:

- **Ordering:** Node A writes at (its) 10:00:00.100; node B writes at (its) 10:00:00.050. Did A's write happen after B's? Unknowable from these numbers — if B's clock runs 200 ms ahead, the real order is reversed. Any logic of the form "the row with the later timestamp wins" (last-write-wins) silently drops writes under skew. This is the wound that logical clocks (Rung 8) exist to heal.
- **Cross-node latency measurement:** "request left the gateway at T1 (gateway's clock), arrived at the service at T2 (service's clock), so network latency = T2 - T1." Under skew this can come out negative, or absurdly large. One-machine measurements use monotonic; two-machine measurements are estimates with error bars whether you like it or not.
- **Expiry and validity windows:** token `exp` claims, cert validity, "ignore events older than X" — all are cross-machine wall-clock comparisons, and all misbehave when either party's clock is off.

You cannot eliminate skew; you can only (a) monitor it, (b) keep it small with healthy NTP, and (c) — the architectural answer — design so that correctness never depends on it being small. Options (a) and (b) are operations; option (c) is Rungs 8 through 10.

> **Common misconception:** "Our servers run NTP, so their clocks agree — timestamps are comparable across machines." NTP bounds the *typical* error; it does not guarantee a bound, and it fails silently. The daemon can die, the config can rot, a VM pause can outrun the sync loop, and your clocks are suddenly seconds apart with zero errors in any log. Treat cross-machine timestamp comparisons as approximations for humans (log correlation, dashboards) — never as a correctness mechanism (ordering, uniqueness, locking).

> **Common misconception:** "The monotonic clock is the *better* clock, so I'll use it everywhere." It's not better — it's *different*. A monotonic reading persisted to disk or sent to another service is garbage: it's "nanoseconds since some machine booted, you don't know which machine or when." The clocks answer different questions; the skill is matching question to clock, not picking a favorite.

## The workflow (copy this)

Use this whenever you write or review code that touches time — call it the **clock audit**:

1. **Find every clock read.** Grep the codebase for the wall-clock reads: `Date.now(`, `new Date(`, `time.time()`, `System.currentTimeMillis()`, `datetime.now(`, `NOW()` in SQL, `time.Now()` in Go. Also grep the monotonic reads: `time.monotonic()`, `performance.now()`, `System.nanoTime()`, `process.hrtime`.
2. **Classify each read's purpose.** For every hit, answer one question: *is this value a point in time (leaves the machine, faces a human, gets stored) or a duration ingredient (subtracted from another read on the same machine)?*
3. **Apply the rule.** Point in time → wall clock, rendered per Rungs 2–4 (UTC, RFC 3339 at boundaries). Duration ingredient → monotonic clock. Anything subtracting two wall-clock reads to get an elapsed time is a bug waiting for an NTP step; anything persisting or transmitting a monotonic value is a bug already.
4. **Check the library layer.** Many timeout APIs do the right thing internally (Go's `time.Timer`, most modern async runtimes use monotonic time under the hood) — but hand-rolled deadline logic (`if now > deadline`) built on wall time is common and wrong. When a framework accepts an *absolute* deadline, check which clock it expects.
5. **Hunt cross-machine comparisons.** Any place a timestamp produced on machine A is compared (ordered, subtracted, deduplicated) against one produced on machine B: flag it. Decide explicitly whether approximate is acceptable (log correlation: yes) or correctness-bearing (write ordering, lock expiry: no — escalate to Rung 8+ mechanisms).
6. **Verify the ops floor.** Confirm the fleet runs a time-sync daemon, that it's monitored (alert on offset beyond a threshold and on daemon death), and that VMs/containers get their clocks corrected on resume. Code-level correctness assumes this floor exists.

Steps 1–3 catch the intra-machine bugs (the -3-second timeout). Step 5 catches the inter-machine ones (LWW data loss). Step 6 is the difference between "skew is milliseconds" and "skew is whatever."

## Produce the artifact

Build a small **two-clock demo** that makes the difference visible, then run the clock audit on real code.

**Part 1 — the demo.** Write a script (any language; Python shown) that reads both clocks in a loop and prints them side by side:

```python
import time

t0_wall = time.time()
t0_mono = time.monotonic()

while True:
    wall_elapsed = time.time() - t0_wall
    mono_elapsed = time.monotonic() - t0_mono
    diff = wall_elapsed - mono_elapsed
    print(f"wall: {wall_elapsed:10.3f}s   mono: {mono_elapsed:10.3f}s   divergence: {diff:+.3f}s")
    time.sleep(1)
```

Run it, then — on a scratch machine or VM, not your workstation — manually set the system clock back a minute while it runs (or suspend/resume a laptop and observe what each clock did). Watch `wall_elapsed` go negative while `mono_elapsed` keeps counting honestly. You now have a visceral demonstration of why `deadline = time.time() + 30` is a bug: you watched "elapsed time" run backwards.

**Part 2 — the audit.** Pick a real service you work on and produce a table with one row per clock read you found in step 1 of the workflow:

| Location | Call | Purpose | Correct clock? | Fix |
|---|---|---|---|---|
| `session.py:88` | `time.time()` | session idle timeout | No — duration from wall clock | `time.monotonic()` |
| `handlers.go:41` | `time.Now()` | response `created_at` | Yes — real instant | — |
| `sync.js:130` | `Date.now() - msg.sentAt` | cross-node "message age" | No — cross-machine subtraction | treat as estimate; never gate logic on it |

The artifact is done when every clock read in the service has a row, and every "No" has either a fix or an explicit, written acceptance ("approximate is fine here because it only feeds a dashboard").

## Pitfalls

- **Subtracting two wall-clock reads to get a duration.** The headline bug. Works in every test, fails when NTP steps the clock — negative elapsed times, instant timeouts, timeouts that never fire, rate limiters that open the floodgates.
- **Persisting or transmitting monotonic values.** A monotonic reading is only meaningful relative to another reading from the same boot of the same machine. In a database or a network message, it's noise dressed as a number.
- **Assuming the wall clock is monotonic because you've never seen it jump.** Steps are rare on healthy machines and routine on unhealthy ones (VM resume, post-boot correction, reconnect after drift). "Rare" times "fleet size" times "uptime" equals "every week somewhere."
- **Trusting cross-machine timestamp order.** Last-write-wins on wall clocks silently discards concurrent writes when skew exceeds write spacing. If ordering matters, you need Rung 8's machinery, not tighter NTP.
- **Forgetting VMs and containers are worse.** A paused/migrated VM experiences a gap that its clock may or may not have corrected smoothly; snapshots restore with arbitrarily stale clocks. The cloud makes clock steps *more* common, not less.
- **Suspend-blind duration timing on devices that sleep.** Depending on the platform and which monotonic clock you got, a laptop lid-close may or may not count toward your "elapsed" time. Know which behavior your timeout wants, and which clock delivers it.
- **Believing NTP gives you a guarantee.** It gives you a typical accuracy and a silent failure mode. Monitor offset; alert on daemon death; don't build correctness on the assumption of small skew.
- **Auto-generated "timestamp ordering" in databases across nodes.** Two app servers calling `NOW()` on their own clocks (or one DB node vs an app server) interleave incorrectly under skew. If a single database instance assigns all the timestamps, ordering among *those* is fine — the gun loads when multiple clocks contribute.

## Terms used

- **Wall clock (real-time clock, time-of-day clock):** the settable clock reporting the current instant (e.g., `CLOCK_REALTIME`); can jump forward or backward when adjusted.
- **Monotonic clock:** a forward-only counter from an arbitrary origin (e.g., `CLOCK_MONOTONIC`); meaningful only as differences on one machine, one boot.
- **Drift:** a clock running fast or slow relative to true time, from oscillator imperfection; measured in parts per million.
- **ppm (parts per million):** drift unit; 1 ppm ≈ one microsecond of error per second (order of 0.1 s/day).
- **Skew:** the instantaneous difference between two clocks' readings.
- **NTP (Network Time Protocol):** the protocol by which machines estimate reference time over a network and discipline their wall clocks.
- **Stratum:** an NTP source's distance from reference hardware — stratum 0 is the atomic/GPS hardware, stratum 1 a machine attached to it, and so on.
- **Slewing:** correcting clock error by temporarily changing the clock's rate — continuous, no jumps.
- **Stepping:** correcting clock error by setting the clock — an instantaneous jump, possibly backwards.
- **Falseticker:** an NTP source whose reported time is inconsistent with the majority; clients detect and discard them.
- **Last-write-wins (LWW):** conflict resolution that keeps the write with the latest timestamp — unsafe under skew (formal treatment in Rung 8).

## Going deeper

- **Kleppmann, *Designing Data-Intensive Applications*, ch. 8**, the "Unreliable Clocks" section — the canonical treatment of drift, skew, and why processes can't even trust their *own* clock across a pause; this lesson is the machine-clock half of that chapter, and Rung 10 returns for the rest.
- **`man clock_gettime`** on any Linux box — the actual menu of clocks (`CLOCK_REALTIME`, `CLOCK_MONOTONIC`, `CLOCK_BOOTTIME`, and friends) with their exact semantics.
- **The chrony documentation** (chrony.tuxfamily.org) — a readable modern take on how a sync daemon estimates offset, decides slew vs step, and what its tracking metrics mean; `chronyc tracking` on a live machine shows you your own offset right now.
- **Go's `time` package documentation**, the "Monotonic Clocks" section — the cleanest writeup of how a language can carry both readings in one value and pick the right one per operation.
- **RFC 5905** (NTPv4) — the protocol spec itself, if you want the offset-estimation math; skim §8 for the on-wire exchange.
- Next rungs: leap seconds are the one adjustment even perfect NTP must relay (Rung 7); when skew makes wall-clock ordering untrustworthy, logical clocks replace it (Rung 8), and bounded-uncertainty clocks tame it with hardware (Rung 9).

## Check yourself

1. Your service computes request timeouts as `deadline = wall_now() + 30s; while wall_now() < deadline: ...`. Describe two distinct misbehaviors an NTP step can cause, and the one-line fix.
2. Why is it always a bug to store a monotonic clock reading in a database, even though the monotonic clock is "more reliable"?
3. A teammate says: "Both nodes run NTP with single-digit-millisecond offsets, so we can order their writes by timestamp." Give two reasons this is unsafe as a correctness mechanism.
4. NTP daemons prefer slewing but sometimes step. What determines the choice, and why does the distinction matter to application code?
5. Which clock should each of these use, and why: (a) a log line's timestamp, (b) a latency histogram, (c) a JWT `exp` check, (d) an in-process cache entry that expires 60 seconds after insertion?

<details><summary>Answers</summary>

1. A backward step makes `wall_now()` drop below `deadline - 30s`, so the loop waits far longer than 30 s (elapsed time went negative); a forward step makes `wall_now()` leap past `deadline`, firing the timeout instantly or far too early. Fix: measure the deadline with the monotonic clock (`deadline = mono_now() + 30s`).
2. A monotonic reading is a count from an arbitrary origin — typically boot time of one specific machine. Outside that machine and that boot, the number has no interpretation: after a reboot, or read by any other machine, it can't be converted back to an instant. Its guarantee (never decreases) only holds within one process's sequence of reads.
3. (a) NTP offset is a typical value, not a bound — the daemon can die, configs can rot, VM pauses can outrun sync, and skew grows silently with no errors anywhere; (b) even at small skew, writes spaced more closely than the skew get ordered wrongly, and last-write-wins then silently discards a write. Ordering that must be correct needs causality tracking (Lamport/vector clocks) or bounded-uncertainty clocks, not "usually small" skew.
4. Size of the offset: small errors are slewed away by running the clock slightly fast or slow (continuous, invisible to apps); errors too large to slew in reasonable time are stepped (the clock is set, jumping instantaneously, possibly backwards). Applications care because slewing preserves "wall time never jumps" while stepping breaks any duration or deadline computed from wall-clock reads.
5. (a) Wall — humans and aggregators need a real instant. (b) Monotonic — it's a duration on one machine; wall steps would corrupt the histogram. (c) Wall — `exp` is an absolute instant in a cross-machine contract, so wall time is forced (and skew is an accepted risk, usually padded with leeway). (d) Monotonic — "60 seconds after insertion" is an elapsed span on one machine.

</details>

## TL;DR

- Every machine has two clocks: **wall** (what time is it — settable, jumps, comparable across machines *approximately*) and **monotonic** (how long — forward-only, meaningless off-machine).
- **Durations, timeouts, TTL countdowns, latency, rate limits → monotonic. Instants for humans, logs, storage, other machines → wall.**
- Never subtract two wall readings for elapsed time; never persist or transmit a monotonic reading.
- Quartz drifts on the order of tens of ppm — seconds per day — so unsynced machines diverge fast.
- NTP disciplines wall clocks via a stratum hierarchy; accuracy is typically milliseconds-ish over the internet, bounded by network symmetry, and it **fails silently**.
- Small errors get **slewed** (rate-adjusted, continuous); large ones get **stepped** (set, jumping — possibly backwards). Steps are routine after boots, VM pauses, and reconnects.
- **Skew** between machines is never zero and is unbounded when sync breaks — cross-machine timestamp comparisons are estimates, never a correctness mechanism.
- Wall-clock last-write-wins silently loses concurrent writes under skew; correct ordering needs logical clocks (Rung 8) or bounded uncertainty (Rung 9).
- Ops floor: run a sync daemon everywhere, monitor offset, alert on daemon death.
- Audit habit: classify every clock read as *instant* or *duration ingredient*, and match it to its clock.
