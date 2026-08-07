# Congestion Control

> TCP discovers how fast it can send by accelerating until the network pushes back — and the three big algorithms (Reno-style AIMD, CUBIC, BBR) differ mainly in what they treat as "pushback."

**Tier:** 4/10 - Sharing the Pipe | **Lesson handle:** `congestion-control`

## Intuition

Rung 3 gave you flow control: the receiver advertises a window (rwnd) that says "I have this much buffer left, don't overrun *me*." But the receiver is not the only thing between you and disaster. Between sender and receiver sits the network itself — routers, switches, cellular base stations, home Wi-Fi access points — and every one of them has queues that can fill up. Flow control protects the receiver. Nothing in rung 3 protects the *network*.

Here is the core problem: **the sender has no idea how much capacity the path has.** There is no API call that returns "this path can carry 87 Mbps right now." Capacity depends on every link along the route, on how many *other* flows are sharing those links this millisecond, and it changes constantly. The pipe's width is invisible, shared, and moving.

So TCP does the only thing it can: it probes. It starts sending slowly, speeds up while things go well, and backs off when it sees evidence of trouble. Congestion control is a distributed feedback loop — millions of independent senders, none of whom can see the network, collectively converging on a fair-ish division of capacity using nothing but the signals leaking back to them: lost packets, and how long packets take to come back.

The handle for this rung: *TCP feels out the pipe's width by pouring faster until something spills — CUBIC watches the spill, BBR measures the pipe.*

A useful mental picture: you're pouring water into a funnel you cannot see, in a dark room, alongside strangers pouring into the same funnel. Classic TCP pours faster and faster until water splashes on its shoes (packet loss), then cuts back and ramps up again. BBR instead times how quickly the water level responds and infers the funnel's throat width, aiming to pour at exactly that rate without ever splashing.

Why this matters to you as an engineer, not just as trivia: congestion control explains why downloads start slow and speed up, why a single lost packet can halve your throughput, why "adding bandwidth" often doesn't make pages load faster, why your video call stutters when someone starts a big upload (bufferbloat), and why Google built a whole new algorithm (BBR) and shipped it for YouTube and Google Cloud traffic. When a service is "slow" and CPU/memory/disk all look fine, this layer is very often where the answer lives.

## What's actually happening

### Two windows, one sender

From rung 3 you know the receive window, **rwnd**: the receiver's advertisement of its remaining buffer. Congestion control adds a second, sender-side variable: the **congestion window, cwnd** — the sender's own estimate of how much unacknowledged data the *network* can safely hold in flight.

The sender's effective limit is the minimum of the two:

```
data in flight ≤ min(cwnd, rwnd)
```

rwnd is told to you by the receiver; cwnd you must *learn* by probing. Almost everything in this lesson is the story of how cwnd moves.

One more anchor from rung 3's world: the **bandwidth-delay product (BDP)** — path bandwidth multiplied by round-trip time. The BDP is the amount of data that "fits in the pipe" at any instant: bytes that have left the sender but not yet arrived (or whose ACKs are still in flight back). If cwnd is smaller than the BDP, the pipe has empty space in it and you're leaving throughput on the table. If cwnd is larger than the BDP, the excess has nowhere to go but into router queues. Hold onto that: **cwnd ≈ BDP is the sweet spot**, and the algorithms differ in how they hunt for it.

### Slow start: exponential probing from a cold start

A new connection knows nothing about the path. Starting at full blast would be reckless; starting at a trickle forever would be slow. TCP's opening move is **slow start**, which despite the name is exponential growth:

- cwnd begins at a small **initial window** (a few segments — commonly around ten segments in modern stacks, up from the historical one to four).
- For every segment ACKed, cwnd grows by roughly one segment. Net effect: **cwnd doubles every round-trip time.**
- Growth continues until one of three things happens: loss is detected, cwnd crosses a threshold called **ssthresh** (slow start threshold), or cwnd reaches rwnd.

Doubling per RTT means a connection goes 10 → 20 → 40 → 80 segments across four round trips. This is why short transfers (most web objects) often live and die *entirely inside slow start* — they finish before TCP ever discovers the path's real capacity. That observation is a load-bearing beam for rung 5 (the latency wall) and for why HTTP connection reuse matters so much: a warm connection has already paid for its capacity discovery.

### Congestion avoidance and AIMD: the sawtooth

Once cwnd passes ssthresh, TCP shifts from exponential to cautious linear growth — **congestion avoidance**: cwnd grows by about one segment per RTT (not per ACK). The reasoning: near capacity, doubling would overshoot violently; creep instead.

Now the famous control rule, **AIMD — Additive Increase, Multiplicative Decrease**:

- **Additive increase:** while things are fine, add a little (≈1 segment per RTT).
- **Multiplicative decrease:** on evidence of congestion, cut cwnd by a multiplicative factor. Classic Reno cuts to half.

Why multiplicative decrease and not additive? Because it's what makes the system *converge to fairness*. If two flows share a link and both use AIMD, the flow hogging more capacity loses more in absolute terms at each cut (half of a big number is a bigger cut than half of a small number), while both gain equally during increase. Over repeated cycles their shares drift together. Additive-decrease schemes don't have this property — they preserve whatever unfairness existed. This is one of the most elegant results in networking: fairness emerges globally from a rule each sender applies selfishly and locally.

The resulting throughput graph is the classic **TCP sawtooth**: climb linearly, hit loss, halve, climb again. Averaged over time, a Reno-style flow oscillates around (and somewhat below) the path capacity.

How loss is detected matters too, and it reuses rung 3's machinery:

- **Triple duplicate ACKs → fast retransmit / fast recovery:** mild signal. The ACK clock is still ticking, so the network still works; halve cwnd and keep going in congestion avoidance.
- **Retransmission timeout (RTO):** severe signal. Silence means possibly *everything* in flight died. Classic response: cwnd back to one segment, ssthresh set to half the old cwnd, re-enter slow start from scratch. This is catastrophic for throughput, which is precisely why SACK and fast retransmit exist — to keep loss events in the "mild" category whenever possible.

```mermaid
stateDiagram-v2
    [*] --> SlowStart : connection opens (cwnd = initial window)
    SlowStart --> SlowStart : ACK received / cwnd += 1 segment (doubles per RTT)
    SlowStart --> CongestionAvoidance : cwnd reaches ssthresh
    CongestionAvoidance --> CongestionAvoidance : one RTT of ACKs / cwnd += ~1 segment
    SlowStart --> FastRecovery : 3 dup ACKs / ssthresh = cwnd/2, cwnd = ssthresh
    CongestionAvoidance --> FastRecovery : 3 dup ACKs / ssthresh = cwnd/2, cwnd = ssthresh
    FastRecovery --> CongestionAvoidance : lost segment ACKed
    SlowStart --> SlowStart2 : RTO fires / ssthresh = cwnd/2, cwnd = 1
    CongestionAvoidance --> SlowStart2 : RTO fires / ssthresh = cwnd/2, cwnd = 1
    FastRecovery --> SlowStart2 : RTO fires
    state "SlowStart (restart)" as SlowStart2
    SlowStart2 --> CongestionAvoidance : cwnd reaches ssthresh
```

**The whole classic machine: exponential probe up, linear creep near capacity, halve on mild loss, collapse to one segment on timeout.**

### The signal problem: what does loss actually mean?

Everything above treats **packet loss as the congestion signal**. That was a sound assumption on the wired 1980s–90s internet: routers drop packets when queues overflow, so loss ≈ "queue full" ≈ "you're sending too fast."

Two things broke that assumption.

**1. Loss isn't always congestion.** On Wi-Fi and cellular links, packets die from radio interference, handoffs, and noise — with the path nowhere near capacity. A loss-based algorithm sees the drop, dutifully halves cwnd, and throttles a connection that had plenty of headroom. This is a big reason long-distance transfers over even slightly lossy links historically performed far below the link rate.

**2. Congestion doesn't always show up as loss — at least not promptly.** Memory got cheap, and vendors stuffed routers, modems, and access points with enormous buffers. Now when a sender overruns capacity, packets don't drop — they *queue*. The queue grows, and every packet behind it waits. Latency balloons from tens of milliseconds to hundreds or worse, while loss-based TCP — seeing no loss — keeps pushing harder and keeps the buffer full. This is **bufferbloat**: the working-but-awful state where your bulk download is technically fast while your video call, game, or SSH session drowns in queueing delay behind it. The buffer that was supposed to absorb bursts becomes a standing traffic jam. (Counter-measures exist at the router — smarter queue management like CoDel/fq_codel — and at the sender, which is part of BBR's motivation below.)

Keep those two failure modes in mind; they explain why the modern algorithms exist.

### CUBIC: the pragmatic refinement

Classic Reno has a scaling problem: on **long fat networks** — high bandwidth × high RTT, i.e., big BDP — additive increase of one segment per RTT takes ages to refill a giant window after a halving. A transcontinental high-bandwidth flow could spend enormous stretches of time just climbing back to where it was.

**CUBIC** (the default in Linux for many years, and widely used across modern operating systems) keeps the loss-based philosophy but reshapes the growth curve. After a loss event, CUBIC remembers **W_max** — the window size where the spill happened — and grows cwnd along a cubic (S-shaped) curve of *time since the loss*:

- **Fast at first:** steep initial recovery back toward W_max.
- **Cautious near W_max:** the curve flattens into a plateau right around the old spill point — TCP tiptoes where it last got burned.
- **Aggressive beyond:** if no loss occurs at the plateau, conditions must have improved; the curve steepens again to probe for new capacity.

Two properties make CUBIC the sensible default. First, growth is a function of *wall-clock time since last loss*, not of RTT — so a long-RTT flow and short-RTT flow sharing a link grow at similar rates, fixing Reno's bias toward short-RTT flows. Second, it's a drop-in: still loss-based, still AIMD-shaped (its multiplicative cut is gentler than half), still fair-ish with other loss-based flows. It's a better spill-watcher — but it is still a spill-watcher, which means it still fills buffers before it reacts, and it still misreads radio loss as congestion.

### BBR: measure the pipe instead of waiting for the spill

**BBR** (Bottleneck Bandwidth and Round-trip propagation time, from Google) makes a philosophical break: stop treating loss as the signal entirely. Instead, **build an explicit model of the path** from two continuously-measured quantities:

- **Bottleneck bandwidth (BtlBw):** the fastest delivery rate recently observed — how quickly ACKs report data actually getting through.
- **Round-trip propagation time (RTprop):** the minimum RTT recently seen — the path's "empty-queue" latency floor.

Multiply them and you get the BDP — the exact amount of in-flight data that fills the pipe without queueing. BBR then *paces* transmission at approximately BtlBw (it meters packets onto the wire at the estimated rate, rather than blasting window-sized bursts) and keeps in-flight data near the BDP.

The two measurements fight each other, which is the elegant tension at BBR's core: to measure bandwidth you must fill the pipe; to measure the latency floor the queues must be *empty*. BBR resolves this by cycling — spending most of its time cruising at the estimated rate, periodically probing a bit faster to see if more bandwidth appeared, and occasionally easing off to let queues drain and re-verify the true RTprop.

What this buys, qualitatively:

- **Bufferbloat resistance:** by targeting the BDP, BBR tries to keep the bottleneck queue near-empty. Loss-based flows *have to* fill the buffer to find capacity; BBR aims not to.
- **Loss tolerance:** random radio loss doesn't crater throughput, because loss isn't the primary control signal. On paths with modest random loss, BBR can sustain rates loss-based algorithms cannot approach.
- **Fast convergence:** measure-and-pace finds the operating point directly instead of sawtoothing around it.

And the honest costs: the first version of BBR drew criticism for **fairness** — sharing a bottleneck with CUBIC flows, it could take more than its share, because a flow that ignores loss doesn't back off when loss-based neighbors do. It also isn't magic on very shallow buffers or highly variable cellular links, where the model's inputs get noisy. Google has iterated on the algorithm (later revisions incorporate loss and explicit congestion signals into the model to behave better alongside loss-based traffic) — the practical takeaway is that BBR is a *model-based family* still evolving, not a finished monument.

| | Reno (classic AIMD) | CUBIC | BBR |
|---|---|---|---|
| **Congestion signal** | Packet loss | Packet loss | Measured bandwidth + RTT model (loss secondary) |
| **Growth shape** | Linear (+1 seg/RTT) | Cubic curve in time since loss | Paced at estimated bottleneck rate |
| **On mild loss** | Halve cwnd | Gentler multiplicative cut, cubic regrowth | Not the primary trigger; model updates |
| **Buffer behavior** | Fills buffers to find capacity | Fills buffers to find capacity | Aims to keep queues near-empty |
| **Random (radio) loss** | Misreads as congestion, throttles | Misreads as congestion, throttles | Largely shrugs it off |
| **Long fat networks** | Recovers painfully slowly | Designed fix — good | Good — finds BDP directly |
| **Fairness story** | The baseline | Fair with other loss-based flows | Historically could bully loss-based flows; later revisions improve this |
| **Where you meet it** | Textbooks, ancestral stacks | Default in Linux and most mainstream OSes | Google properties, Linux optional, increasingly common for server-side tuning |

**The table is the takeaway: same problem, three answers, distinguished by what each treats as the signal.**

### Why "qualitatively" is the right depth here

You are not going to implement CUBIC's window equation. What you need at this rung is the *shape of the argument*: loss-based algorithms infer congestion from spills and therefore must cause queueing to function; model-based algorithms measure the pipe and pace to fit it. Every congestion-control debate you'll ever read — including QUIC's (rung 9), which reuses these same algorithms over UDP — is a variation on that one axis.

> **Common misconception:** "Flow control and congestion control are the same thing — the window stuff." They are different mechanisms protecting different victims. **Flow control (rwnd)** protects the *receiver*: an explicit number, advertised in every TCP header, saying how much buffer the receiver has left. **Congestion control (cwnd)** protects the *network*: a sender-side inference, never transmitted anywhere, discovered by probing. A fast receiver on a congested path is cwnd-limited; a slow receiver on a fat path is rwnd-limited. When you diagnose a slow transfer, "which window is the binding constraint?" is the first fork in the road — and they have different fixes (bigger receive buffers vs. different algorithm/path).

> **Common misconception:** "Packet loss means the network is broken." In loss-based TCP, steady low-level loss is not a failure symptom — it *is the control signal working as designed*. A healthy saturated CUBIC flow generates periodic loss on purpose, forever; that's the probe finding the ceiling. What loss *rate* is alarming depends entirely on context: bulk transfer on loss-based TCP, a fraction of a percent is business as usual; the same loss on a real-time UDP video stream is genuinely bad. "We're seeing packet loss!" without context is not yet a finding.

## The workflow (copy this)

When throughput is mysteriously bad — the "fast network, slow transfer" ticket — walk this ladder in order. Each step rules out one limiter.

1. **Compute the BDP first.** Estimate path bandwidth and RTT (`ping` or the RTT column in `ss -ti`). BDP = bandwidth × RTT. Example: 100 Mbps × 80 ms = 8 Mb = 1 MB. That's how much data must be in flight to fill the pipe. If the achieved throughput is far below bandwidth, something is capping the in-flight data below BDP — now find which thing.
2. **Check the receive window.** On Linux, `ss -ti` on the connection shows rwnd, cwnd, RTT, retransmit counts, and the algorithm in use. If rwnd < BDP, the receiver is the cap — congestion control is innocent. Fix: receiver buffer sizes / autotuning (`net.ipv4.tcp_rmem` and friends).
3. **Check for loss and retransmissions.** `ss -ti` (retrans counters), `netstat -s`, or a packet capture. Meaningful retransmit counts on a loss-based algorithm mean cwnd keeps getting cut. Then ask: is the loss *congestion* (a genuinely full bottleneck — you may just be at capacity or competing with other traffic) or *random* (radio links, flaky hardware — consider BBR, or fix the link)?
4. **Check for bufferbloat.** Run a ping alongside a saturating transfer. If idle RTT is, say, tens of ms and RTT under load climbs to hundreds, a fat queue is standing at the bottleneck. Fixes live at the bottleneck (smart queue management like fq_codel/CAKE on the router) or at the sender (BBR keeps its own contribution to the queue small).
5. **Check the connection's phase.** For short transfers, latency dominates and the transfer may never leave slow start — cwnd never gets big enough to matter. That's not a congestion-control bug; that's rung 5's problem (round trips), and the fixes are connection reuse, fewer round trips, and moving content closer.
6. **Only then consider changing the algorithm.** `sysctl net.ipv4.tcp_congestion_control` shows the current one; `net.ipv4.tcp_available_congestion_control` lists options. Switching CUBIC → BBR is a legitimate server-side lever for long-RTT or lossy-path traffic — but taken *first*, it's a superstition; taken after steps 1–5, it's a diagnosis.

```mermaid
flowchart TD
    A[Throughput far below link bandwidth] --> B{rwnd < BDP?}
    B -- yes --> C[Receiver-limited: raise receive buffers / autotuning]
    B -- no --> D{Retransmits / loss present?}
    D -- yes --> E{Loss pattern?}
    E -- "bottleneck genuinely full" --> F[You're at capacity or sharing it - AIMD is doing its job]
    E -- "random / radio loss" --> G[Loss-based algo misreading it: consider BBR or fix the link]
    D -- no --> H{RTT inflates under load?}
    H -- yes --> I[Bufferbloat: smart queue mgmt at bottleneck, BBR at sender]
    H -- no --> J{Transfer short-lived?}
    J -- yes --> K[Never left slow start: rung-5 problem - reuse connections, cut round trips]
    J -- no --> L[Now profile deeper: pacing, middleboxes, app-layer stalls]
```

**Diagnose in order — receiver cap, loss, queue delay, connection phase — before ever touching the algorithm knob.**

## Produce the artifact

Watch a congestion window live. You need any Linux machine (a cloud VM, WSL2, or the `app-01` droplet) and one sizeable download.

1. **Identify the algorithm in play:**
   ```bash
   sysctl net.ipv4.tcp_congestion_control
   sysctl net.ipv4.tcp_available_congestion_control
   ```
   Note what your system runs by default (CUBIC on most Linux distributions).
2. **Start a long transfer** — anything that keeps a TCP connection busy for 30+ seconds. A large file download with `curl -o /dev/null <url>` works, or `iperf3` against a public/iperf server or a second machine you own.
3. **Sample the connection state once per second while it runs:**
   ```bash
   while true; do ss -ti dst <server-ip> | grep -E 'cwnd|retrans'; sleep 1; done
   ```
   `ss -ti` shows `cwnd` (in segments), `rtt`, `bytes_acked`, `retrans`, and the algorithm name per connection.
4. **Record and annotate.** In your notes, jot cwnd once per second for the first ~30 seconds. You should be able to point at: (a) the slow-start ramp in the first few RTTs, (b) the flattening as it hits ssthresh or path capacity, and (c) if any retransmits occur, the cut-and-regrow pattern. If cwnd pins early and never moves, check whether rwnd or the transfer's own application rate is the binding constraint — that observation is the artifact too.
5. **Bonus, if you control both ends:** switch the sender to BBR (`sysctl -w net.ipv4.tcp_congestion_control=bbr`, if available in `tcp_available_congestion_control`), rerun, and compare the cwnd trace and the RTT column. On a clean local path you may see little difference — note *that*, and reason about why (no loss, shallow queues, tiny RTT: the algorithms barely disagree when nothing is scarce).

The artifact is your annotated cwnd-over-time trace with a sentence per phase naming what the algorithm was doing. If you can produce and read that trace, this rung is yours.

## Pitfalls

- **Conflating cwnd and rwnd.** The most common conceptual bug at this rung. rwnd is explicit, in the header, about the receiver. cwnd is inferred, sender-private, about the network. The sender obeys the *minimum* of the two — so either one can silently be your bottleneck.
- **Assuming loss = broken network.** On loss-based algorithms, periodic loss at a saturated bottleneck is the mechanism functioning. Judge loss by pattern and context, not by its existence.
- **Assuming more bandwidth = more speed.** If the transfer is short (never leaves slow start) or the flow is rwnd-limited or the RTT is the real cost, upgrading the link changes nothing. Compute the BDP and figure out what's actually binding.
- **Ignoring bufferbloat because "there's no loss."** Huge buffers convert congestion from loss into latency. If interactive traffic degrades whenever a bulk transfer runs, suspect standing queues — measure RTT under load, not just idle ping.
- **Flipping to BBR as a first resort.** It's a real tool with real wins (lossy links, long fat paths, bufferbloated bottlenecks) — but if your problem is rwnd, slow start on short transfers, or an app-layer stall, the algorithm swap is a placebo. Diagnose first.
- **Benchmarking with a cold connection and generalizing.** The first seconds of any TCP connection are slow start; throughput measured over a 2-second transfer tells you about slow start, not about the path. Warm up, then measure steady state.
- **Forgetting the path changes.** cwnd converges on *current* conditions. Cross-traffic appears and leaves; Wi-Fi signal strength moves; routes flap. A trace that looks chaotic isn't necessarily a bug — the algorithm is tracking a moving target.

## Terms used

- **cwnd (congestion window):** sender-side limit on unacknowledged in-flight data, inferred by probing the network.
- **rwnd (receive window):** receiver-advertised buffer space; flow control's limit (rung 3).
- **ssthresh (slow start threshold):** the cwnd value where growth switches from exponential (slow start) to linear (congestion avoidance).
- **Slow start:** cwnd-doubling-per-RTT startup phase; exponential probing from a small initial window.
- **Congestion avoidance:** the linear-growth regime after ssthresh, ~+1 segment per RTT.
- **AIMD:** Additive Increase, Multiplicative Decrease — the control rule whose repeated apply-and-cut cycle drives competing flows toward fair shares.
- **Sawtooth:** the characteristic climb-halve-climb throughput pattern of loss-based TCP.
- **Fast retransmit / fast recovery:** resend on triple duplicate ACKs and halve (rather than collapse) cwnd — the "mild loss" path (rung 3 machinery).
- **RTO (retransmission timeout):** the "severe loss" path — silence long enough that TCP collapses cwnd and re-enters slow start.
- **BDP (bandwidth-delay product):** bandwidth × RTT; the volume of data that exactly fills the pipe with no queueing. The target cwnd.
- **Long fat network:** a high-BDP path (high bandwidth and/or high RTT) where classic AIMD recovers painfully slowly.
- **CUBIC:** loss-based algorithm that regrows the window along a time-based cubic curve — fast recovery, cautious plateau at the last loss point, aggressive probing beyond it. The mainstream default.
- **BBR:** model-based algorithm that continuously estimates bottleneck bandwidth and minimum RTT, then paces sending to fit the pipe instead of waiting for loss.
- **Pacing:** metering packets onto the wire at a target rate rather than transmitting window-sized bursts.
- **Bufferbloat:** oversized queues at a bottleneck absorbing congestion as latency instead of loss — loss-based senders keep them full, and interactive traffic suffers.

## Going deeper

- **Stevens, *TCP/IP Illustrated, Vol. 1*** — the congestion control chapter: slow start, congestion avoidance, fast retransmit/recovery traced packet by packet. The canonical treatment of the classic machine.
- **Grigorik, *High Performance Browser Networking*, ch. 2 ("Building Blocks of TCP")** — congestion control specifically through the lens of web latency: why slow start dominates short transfers, and what that means for page loads. Free to read online.
- **Van Jacobson & Karels, "Congestion Avoidance and Control" (1988)** — the paper that put congestion control into TCP after the 1986 congestion-collapse events on the early internet. Short, readable, historic.
- **Cardwell et al., "BBR: Congestion-Based Congestion Control" (ACM Queue, 2016)** — Google's own qualitative explanation of the model, the BtlBw/RTprop tension, and the cycling behavior. The best single read on BBR.
- **RFC 5681 (TCP Congestion Control)** and **RFC 9438 (CUBIC)** — the standards-track specifications when you want the exact rules.
- **bufferbloat.net** — the home of the bufferbloat effort and the smart-queue-management (CoDel/fq_codel/CAKE) work.
- Forward pointer: rung 9's QUIC carries this whole toolbox with it — QUIC implementations run these same congestion controllers (Reno-style, CUBIC, BBR) above UDP, per-connection, in user space, which is part of why QUIC can evolve faster.

## Check yourself

1. Flow control and congestion control both limit the sender. Who does each protect, where does each limit come from, and which one actually governs at any moment?
2. Why does TCP use *multiplicative* decrease rather than just subtracting a fixed amount on loss? What system-level property depends on it?
3. Your app transfers 50 KB objects over fresh TCP connections and someone proposes upgrading the servers from 1 Gbps to 10 Gbps NICs to "speed up the API." Using slow start, explain why this likely changes nothing — and what would.
4. A file transfer across the office Wi-Fi to a nearby server gets a fraction of the link rate, with steady low-level packet loss and low RTT. Explain the mechanism of the slowdown under CUBIC, and why BBR would likely do better here.
5. During a big upload, your ping to the same destination goes from 20 ms idle to 600 ms. No packet loss anywhere. Name the phenomenon, explain why a loss-based sender sustains it indefinitely, and give one fix at the router and one at the sender.

<details><summary>Answers</summary>

1. **Flow control (rwnd)** protects the *receiver*; it's an explicit number the receiver advertises in every TCP header describing its remaining buffer. **Congestion control (cwnd)** protects the *network*; it's a sender-private estimate learned by probing (slow start, AIMD, or a model like BBR's). The sender may keep at most **min(cwnd, rwnd)** in flight, so whichever is smaller is the governing constraint at that moment.

2. Multiplicative decrease is what makes competing AIMD flows **converge toward fair shares**. On each congestion event, the flow using more capacity gives up more in absolute terms (a fraction of a bigger number), while additive increase hands both flows the same gain per RTT. Repeated cycles shrink the gap between them. A fixed subtractive cut would preserve whatever unfairness existed indefinitely.

3. A 50 KB transfer on a fresh connection lives almost entirely inside **slow start**: cwnd starts at a few segments and doubles per RTT, so the transfer completes in a handful of round trips long before cwnd approaches what even a 1 Gbps path could carry. The cost is dominated by RTTs, not link rate — a 10 Gbps NIC changes none of those round trips. What helps: reusing warm connections (keep-alive), so cwnd is already grown; reducing round trips; moving the server closer (lower RTT); or batching objects onto fewer connections.

4. Wi-Fi produces **random radio loss** unrelated to congestion. CUBIC treats every loss as a congestion signal and takes a multiplicative cut each time, so steady random loss keeps knocking the window down and the flow never holds a cwnd near the path's real capacity. BBR's control signal is its **measured bandwidth and minimum RTT model**, not loss — random drops barely perturb the model, so it keeps pacing near the true bottleneck rate.

5. **Bufferbloat.** The bottleneck has a large buffer, so overload becomes queueing delay instead of drops. A loss-based sender only backs off on loss; since the buffer absorbs everything, no loss arrives, so the sender keeps cwnd high and the queue stays full — a standing latency tax on everything sharing the link. Router-side fix: smart queue management (CoDel/fq_codel/CAKE) that keeps queues short. Sender-side fix: a model-based controller like BBR that targets the BDP and tries to keep the queue near-empty.

</details>

## TL;DR

- The sender can't see the network's capacity, so it probes: congestion control is a feedback loop run from the edge.
- Two limits govern sending: **min(cwnd, rwnd)** — cwnd protects the network (inferred), rwnd protects the receiver (advertised).
- **Slow start:** cwnd doubles every RTT from a small initial window until loss or ssthresh; short transfers often never leave this phase.
- **Congestion avoidance + AIMD:** creep up ~1 segment/RTT, cut multiplicatively on loss — the sawtooth; multiplicative decrease is what makes competing flows converge to fairness.
- Dup-ACK loss → halve and keep going (fast recovery); RTO → collapse to one segment and restart slow start.
- The loss signal has two failure modes: radio loss isn't congestion (needless throttling), and big buffers hide congestion as latency (**bufferbloat**).
- **CUBIC:** still loss-based, but regrows along a time-based cubic curve — quick recovery, cautious plateau at the last loss point, aggressive beyond. The mainstream default.
- **BBR:** measures bottleneck bandwidth and min RTT, paces at the estimated rate, targets cwnd ≈ **BDP** — resists bufferbloat and shrugs off random loss; early versions could out-muscle loss-based flows.
- Diagnose slow transfers in order: BDP math → rwnd → loss/retransmits → RTT-under-load (bufferbloat) → slow-start-bound short transfers → only then the algorithm knob.
- Handle: *TCP feels out the pipe's width by pouring faster until something spills — CUBIC watches the spill, BBR measures the pipe.*

