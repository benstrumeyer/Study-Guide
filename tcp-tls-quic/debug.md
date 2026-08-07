# TCP, TLS & QUIC: Debugging at Staff Level
> How the transport stack actually fails, the order you look in the first fifteen minutes, and when a staff engineer stops root-causing and stabilizes instead.

Transport bugs are hard for one structural reason: the failure is almost never where the symptom is. Your application reports a timeout, a reset, or an SSL error — a clean, specific event three or four layers above the real cause, which is sitting in a kernel buffer, on a lossy link, or inside an encrypted handshake you can't read. The amateur debugs the symptom's layer. The staff engineer treats the symptom as a *pointer* and drops immediately to the layer where the truth lives (rungs 1-9 tell you which layers exist; this playbook tells you how to hunt through them).

## How this layer fails

The characteristic failure modes of this domain, roughly bottom-up:

- **Silent stalls from retransmission.** A packet is lost; TCP will not deliver anything behind it until the retransmit arrives (rung 3, rung 5's HOL blocking). The connection isn't broken — it's *waiting*, often for a fixed retransmission timeout. The signature is a transfer that freezes for a suspiciously round duration and then resumes.

- **Window starvation.** The transfer is slow but lossless. Either the receiver's window is pinned shut (a slow consumer, rung 3) or congestion control has collapsed cwnd and is crawling it back under AIMD (rung 4). Bandwidth is available; the window won't let you use it.

- **Connection resets (RST).** Something tore the connection down abruptly — a peer that crashed, a load balancer that timed out an idle connection, a firewall that decided the flow was stale, or an application that closed hard. The RST is loud but anonymous: it tells you *that* someone killed it, never *who* or *why*.

- **Handshake failures.** The TLS negotiation never completes (rung 6): no shared protocol version, no mutually supported cipher, a rejected certificate, a mismatched SNI. The connection dies before any application data flows, usually with a TLS alert that names the category but not the root cause.

- **Certificate and trust failures.** Expiry, an incomplete chain (server omits the intermediate), a hostname that doesn't match the certificate, a root missing from *this* client's trust store, or a revoked cert (rung 7). These are maddening because they're client-dependent: the same server is fine from one machine and broken from another.

- **The 0-RTT / resumption trap.** Early data replayed by an attacker or a retrying network, causing a non-idempotent request to execute twice (rung 8). A correctness bug that masquerades as a mysterious duplicate.

- **Protocol-version and middlebox pathologies.** HTTP/2's TCP-level HOL blocking on a lossy link (rung 10's classic trap), a corporate firewall that blocks UDP and silently kills QUIC (forcing a fallback you didn't notice), or an old middlebox that mangles a handshake it doesn't understand (the ossification of rung 9).

- **Resource exhaustion.** Ephemeral port exhaustion or a pile-up of connections in TIME_WAIT (rung 2), or a full listen queue dropping new connections. The symptom is intermittent connection failures under load with a perfectly healthy network.

## The triage sequence

The first fifteen minutes are about *partitioning*, not solving. You want to eliminate whole layers cheaply before you commit to an expensive capture. The order is chosen so each step is fast and each result rules out a large region.

1. **Establish the physical floor first: `ping` / `mtr`.** Before you blame any software, know the RTT and whether the path itself is losing packets. If `mtr` shows loss at a hop, no amount of protocol tuning will help — the network is broken and that's a different team's problem. This takes ten seconds and saves you from debugging TCP when the cable is the issue.

2. **Partition the layers with one `curl -w` timing probe.** This is the highest-leverage single command in the domain: it splits total latency across DNS, TCP connect, TLS handshake, and first byte. The phase that owns the time is the layer you investigate. You've now narrowed a vague "it's slow/broken" to *one* of resolution, transport, TLS, or application — before touching a heavier tool. If curl fails outright, *where* it stops (the connect? the handshake? the response?) is itself the partition.

3. **Ask the layer curl fingered.** If DNS owns it, `dig`. If TLS owns it or errors, `openssl s_client -servername` to see the real chain and negotiated version. If the transport connected but stalls, `ss -tin` on the live socket to read cwnd, RTT, and retransmits from the kernel's own bookkeeping. Each of these is a targeted question to exactly the layer you already localized — not a fishing expedition.

4. **Only now, capture.** If the kernel's view (`ss`) and the client's view (`curl`) still disagree, or you need to see the actual packet timing, `tcpdump` to a file with a tight filter. Capture is powerful but slow to read and easy to drown in; you earn the right to it by having already narrowed the problem to a layer and a connection.

The logic of the order: each step is cheaper and broader than the next. `ping` rules out the physical path in seconds. `curl -w` rules out three of four layers in one command. `ss`/`s_client`/`dig` interrogate the one surviving layer. The capture — the expensive, high-detail tool — comes last, aimed at a target the earlier steps already found. Reversing this order (capture first) is the single most common way engineers waste the first hour.

## Localizing the fault

The core question in this domain is almost always *whose fault is it — client, network, or server?* Transport is a two-ended, path-mediated system, and the bisection strategies all cut along those seams.

- **Two-point capture to find the drop.** Capture simultaneously on both endpoints and compare. A packet that left the sender's capture but never appears in the receiver's capture was dropped *in the path* — network problem. A packet that arrived fine but got no response was dropped *by the receiver's stack or application* — host problem. One comparison cuts the search space cleanly in half between "the network lost it" and "the host mishandled it," a distinction you cannot make from a single vantage point.

- **Bypass layers to bisect the stack.** Curl's phase timings already bisect vertically (which layer). Push it further: `openssl s_client` removes HTTP from the equation entirely — if the raw TLS handshake is clean, the bug is above TLS. `curl --resolve` removes DNS and the load balancer — if pinning to a specific backend IP fixes it, the problem is resolution or one bad node, not transport. Each substitution eliminates a layer as a suspect.

- **Vary one network condition at a time with netem.** To localize *why* it's slow, hold everything constant and change only latency, then only loss. If added delay alone reproduces the bug, you have a round-trip/handshake problem (too many RTTs — fix with resumption, fewer connections, or QUIC). If added loss alone reproduces it, you have a congestion or HOL-blocking problem (a completely different fix). This bisects the *cause* the way two-point capture bisects the *location*.

- **Swap the protocol to isolate protocol-specific bugs.** If a problem exists on HTTP/2 but vanishes on HTTP/3 (or on HTTP/1.1), you've localized it to TCP-level HOL blocking or connection multiplexing behavior — rung 10 made testable. Running the same workload across protocol versions is a bisection along the protocol axis.

- **Client swap for trust bugs.** A certificate error that appears in one client and not another localizes to the *trust store or protocol support*, not the server. Testing the same endpoint from `s_client`, a fresh curl, and the failing client partitions "server sends a bad chain" from "this client lacks the root or the algorithm."

## The hard bugs

Five classics, and how a staff engineer corners each.

**1. The intermittent RST — heisenbug by nature.** A connection dies with a reset once in a thousand times, never on demand. The trap is that by the time you look, it's gone, and RSTs are anonymous. Corner it by running a *continuous ring-buffer capture* on the affected host so the packets from the failure are already on disk when it happens — you cannot reproduce it, so you must record ambiently and read backward from the RST. The packets just before the reset almost always name the culprit: an idle timeout (long silence, then RST from a load balancer), an application crash (RST immediately after a specific request), or a middlebox reaping a flow.

**2. HTTP/2 head-of-line blocking on a lossy link — the prod-only performance bug.** Everything is fast in the office and stalls in the field. HTTP/2 multiplexes many streams over *one* TCP connection, so a single lost packet stalls *every* stream behind it, not just one (rung 5 meets rung 10). It's invisible locally because your network doesn't lose packets. Corner it with netem: inject loss, watch multiplexed requests stall together. Confirm by comparing against HTTP/3, where independent streams make the same loss cost only one stream. The fix is often "move this workload to QUIC," but you must *prove* the mechanism first, because it looks identical to generic slowness.

**3. The incomplete certificate chain — the works-on-my-machine cert bug.** The server sends its leaf but omits the intermediate. Browsers that have cached the intermediate from a prior site work fine; everything with a cold cache fails (rung 7). It passes every test on the developer's machine and fails in production and on fresh devices. Corner it with `openssl s_client`, which prints the *exact* list of certificates the server transmitted — if the intermediate isn't in that list, the server's chain is misconfigured, regardless of what any single browser shows. The client-dependence is the whole tell: the same server, different trust, means the difference is in what each client already carried.

**4. The 0-RTT replay — the correctness bug hiding in a performance feature.** Early data can be replayed, so a request sent in 0-RTT can execute twice (rung 8). The signature is a duplicated side effect — a double charge, a double-created record — with no corresponding duplicate in the application logs, because to the application both executions look legitimate. Corner it by auditing *what* is allowed over early data: the invariant is that 0-RTT must carry only idempotent requests. A non-idempotent request reaching the server via early data is the bug, full stop. This is one you prevent by policy far more than you catch by debugging — which is why rung 8 frames idempotency as the safety condition.

**5. The clock-driven certificate expiry cliff.** A cert expires and every client fails *simultaneously* at a precise wall-clock moment — a self-inflicted global outage with no code change and no deploy. The tell is the sharp edge: healthy one second, total handshake failure the next, correlated across all clients. Corner it in seconds by checking the leaf's validity dates (`openssl` reads them straight from the cert). The staff lesson lives upstream of the debugging: expiry is a *scheduled* outage, so you monitor days-to-expiry as a standing alert and never debug it live. A related clock bug bites the other way — a client whose system clock is wildly wrong rejects a perfectly valid certificate as "not yet valid" or "expired," which localizes to the *client's* clock, not the server.

## False trails

Symptoms in this domain that reliably send people at the wrong cause:

- **"It's slow, so we need more bandwidth."** The reflex fix that usually does nothing. Most web slowness is round trips, not throughput (rung 5) — handshake tax, slow start, and HOL blocking. A wider pipe doesn't shorten a round trip. Prove it with curl phase-timings before anyone buys capacity: if the time is in handshakes and first-byte, bandwidth is irrelevant.

- **A TLS `handshake_failure` alert blamed on "a bad certificate."** The alert often has nothing to do with the cert — it's frequently a *version or cipher* mismatch (rung 6): client and server share no mutually acceptable TLS version or cipher suite, so they never even get to exchanging certificates. `s_client` forcing specific versions separates "we can't agree on how to talk" from "the certificate is wrong."

- **A `connection refused` / `connection reset` blamed on the network.** These are frequently the *application* — nothing listening on the port, a full listen queue under load, or the server closing hard — not packet loss. `mtr` shows a clean path while connections still fail; that clean path *is* the evidence that it's the host, not the wire.

- **QUIC "isn't working" so QUIC is broken.** Often the real story is a middlebox or corporate firewall silently blocking UDP, and the client quietly fell back to TCP (rung 9's ossification, from the other side). The protocol is fine; the path won't carry it. You confirm by checking whether UDP on the QUIC port reaches the server at all before touching the QUIC stack.

- **Intermittent failures under load blamed on capacity.** Sometimes it's ephemeral port exhaustion or TIME_WAIT pile-up (rung 2) from churning short connections, not a lack of CPU or memory. The tell is that the failures track *connection rate*, not request work — and the host's port and TIME_WAIT counters, not its load average, are what's pinned.

- **A slow client blamed on the server.** Window starvation from a *slow receiver* (rung 3) looks like the server is dawdling, but the server is blocked because the client's receive window is closed. `ss` on the server shows the send side stalled against a zero window — the client is the bottleneck, not the server.

## When to stop debugging

The staff judgment that separates senior from staff: knowing that *root cause is not the goal during an incident — restored service is.* You debug to fix, and if you can restore service without finishing the diagnosis, you restore first and diagnose after. Root-causing a live outage while users suffer is ego, not engineering.

**Mitigate-first triggers.** Stop root-causing and stabilize when: the blast radius is growing, the obvious mitigation is reversible, or you've spent your triage budget without a confirmed cause. For this domain the mitigations are usually known even when the cause isn't — roll back the deploy that correlates with onset, fail traffic away from the unhealthy edge node, disable the feature that changed (turn off 0-RTT if duplicates started; force HTTP/2 or /1.1 if an HTTP/3 rollout correlates with the stalls), or renew and redeploy the certificate if expiry is even plausible. A reversible mitigation you can apply in two minutes beats a root cause you might find in two hours.

**Rollback-first triggers.** If the symptom onset correlates tightly with a deploy or config change, roll it back *before* you understand why. The correlation is enough; the understanding can come from the artifact afterward. This is especially true for the clock-cliff and protocol-rollout bugs, where the change that caused it is usually obvious in the timeline even when the mechanism isn't.

**Preserve evidence while you stabilize.** The discipline that makes mitigate-first safe rather than reckless: before you roll back or fail away, *capture the evidence you're about to destroy*. Save a packet capture from an affected host, snapshot the `ss` and kernel-counter state, grab the qlog if it's QUIC, and record the exact timestamps of onset and mitigation. Transport evidence is ephemeral — the moment you fail traffic away from the bad node, the captures you didn't take are gone forever, and you'll be root-causing from memory. The staff move is to spend sixty seconds preserving evidence, then mitigate hard, then root-cause from the artifacts on your own schedule instead of on the incident's.

The principle underneath all of it: an unroot-caused incident that's mitigated is a *resolved* incident with *homework*. A root-caused incident that's still burning is a failure of prioritization. Stabilize, preserve, then hunt.

## See also

- [Tools](./tools.md) — the instrument panel these moves reach for.
- [Concepts](./concepts.md) — the ten-rung model the failure modes map to.
- [Debugging](../debugging/_index.md) — the general systematic-debugging discipline this specializes.
- [Incident Response](../incident-response/_index.md) — the mitigate-first / preserve-evidence practice at the org level.
- [SRE & Reliability Engineering](../sre-reliability-engineering/_index.md) — standing telemetry and the alerting that catches these before they page.
