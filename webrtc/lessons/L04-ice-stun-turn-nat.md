# ICE, STUN, TURN, and Why NAT Is the Enemy

> **The connectivity problem**: Browsers behind NAT/firewalls cannot simply dial each other's IP — ICE is the protocol that figures out *if* and *how* a direct path exists, and falls back to a relay when it doesn't.

**Tier:** Intermediate  ·  **Lesson handle:** Configure `iceServers` with a public STUN server, observe candidate gathering and the selected candidate pair via `getStats()` or `chrome://webrtc-internals`, and produce a decision tree mapping NAT scenarios to host vs. reflexive vs. relay outcomes.

---

## Intuition

Imagine you're trying to mail a letter to someone, but you only know their *internal* company address — "desk 42, third floor." That address is meaningless to the postal system. The envelope needs a street address visible from the outside world.

That's exactly the problem browsers have. Every device behind a home router or corporate firewall has a *private* IP address (`192.168.x.x`, `10.x.x.x`, `172.16–31.x.x`) that is invisible and unreachable from the open internet. When Peer A wants to send media packets to Peer B, it needs B's *public-facing* address — but B itself doesn't always know what that address is. And even when both peers know their own public addresses, the firewall may silently drop incoming packets it didn't expect.

**ICE (Interactive Connectivity Establishment)** is the protocol that solves this. It exhaustively gathers every possible address by which a peer might be reachable, ships that list to the other side, and then methodically tests every combination until it finds one that actually works. STUN and TURN are the two helper services ICE uses during that process.

The key mental model: **ICE does not route packets; it discovers addresses and chooses the best working path.** The actual media flows over DTLS/SRTP once a path is chosen.

---

## What's Actually Happening

### 1. NAT and Why It's the Enemy

**Network Address Translation (NAT)** was invented to solve IPv4 address exhaustion. A router assigns private IPs to every device on the LAN, and presents a single public IP to the internet. Outbound packets are rewritten with the public IP; replies are rewritten back and routed to the right internal device based on a *mapping table* the router maintains.

The trouble: that table is built from *outbound* traffic. If an unexpected packet arrives from the outside — say, a browser on the other side of the world trying to punch through and send media — the router has no mapping for it. It drops the packet silently.

NAT routers implement this table in several ways, and the behavior matters enormously for WebRTC:

| NAT Type | Mapping Rule | Accept Inbound From? | P2P Possible? |
|---|---|---|---|
| **Full Cone** | One external port per internal endpoint | Any external host | Yes (rarely seen now) |
| **Address-Restricted Cone** | One external port per internal endpoint | Only hosts the client spoke to first | Yes, with hole-punching |
| **Port-Restricted Cone** | One external port per internal endpoint | Only host+port the client spoke to first | Yes, with hole-punching |
| **Symmetric** | *Unique* external port per destination | Only the exact host+port the packet was sent to | No — TURN required |

The critical row is **Symmetric NAT**. When your device sends a STUN request to `stun.example.com:3478`, the router creates a mapping like `10.0.0.5:51234 → 203.0.113.1:62001` specifically for that destination. When a different peer then tries to use `203.0.113.1:62001` to reach you, the router *does not recognize* the destination and drops it — because the mapping was created for `stun.example.com`, not for this peer. Hole-punching fails. You need a relay.

Carrier-grade NATs (CGNs) used by mobile networks and many ISPs are almost always symmetric. This is why roughly 15–20% of real-world WebRTC connections end up going through TURN, even in 2026.

### 2. Candidates: The Three Addresses ICE Gathers

An **ICE candidate** is a potential transport address for a peer. Each candidate has a type:

**Host candidate (`typ host`)**  
The device's actual local network address, gathered directly from the OS. Example:
```
candidate:1234567890 1 udp 2122260223 192.168.1.42 54321 typ host
```
Works when both peers are on the same LAN (rare in production) or when firewalls are wide open. Always gathered first, always present.

**Server-Reflexive candidate (`typ srflx`)**  
The device's public-facing IP and port, as seen by a STUN server on the open internet. The ICE agent sends a STUN Binding Request to the STUN server; the server echoes back the source address it received the packet from. That reflected address is the srflx candidate. Example:
```
candidate:1234567891 1 udp 1686052607 203.0.113.50 49152 typ srflx raddr 192.168.1.42 rport 54321
```
Works when at least one peer's NAT is cone-type (full/address-restricted/port-restricted) and when the firewall allows outbound UDP.

**Relay candidate (`typ relay`)**  
An address on a TURN server that will forward all media on the peer's behalf. The ICE agent authenticates with a TURN server, which allocates a port and hands back that address as the relay candidate. Example:
```
candidate:1234567892 1 udp 33554431 198.51.100.10 3478 typ relay raddr 203.0.113.50 rport 49152
```
Works always (as long as the TURN server is reachable). The penalty: all media passes through the TURN server's CPU and bandwidth, which is why TURN servers cost money.

There is a fourth type, **peer-reflexive (`typ prflx`)**, which is discovered dynamically during connectivity checks rather than during gathering. If peer A's first connectivity check reaches peer B through a NAT mapping that neither ICE agent anticipated (because trickle ICE sent candidates before all local candidates were collected), B observes A's source address and creates a prflx candidate for it. You'll see prflx candidates in `chrome://webrtc-internals` but you don't configure them; they arise automatically.

### 3. STUN: Discovering Your Public Address

**STUN (Session Traversal Utilities for NAT)** — specified in RFC 5389 / RFC 8489 — is a simple request-response protocol. The client sends a STUN Binding Request over UDP to the STUN server. The server responds with a Binding Response containing the source IP and port it received the request from. That's it.

STUN servers are cheap to run — they do nothing but echo back source addresses. This is why Google, Cloudflare, and others offer free public STUN endpoints. However, STUN alone cannot help when you're behind a symmetric NAT, because the public port the STUN server sees is different from the port your peer will try to reach you on.

A common misconception: **STUN establishes a connection.** It does not. STUN only tells you your public address. ICE uses that address when constructing the srflx candidate; whether that candidate actually reaches the other peer is determined by the connectivity checks.

### 4. TURN: The Relay of Last Resort

**TURN (Traversal Using Relays around NAT)** — RFC 5766 / RFC 8656 — extends STUN with allocation semantics. Instead of just reflecting an address, the TURN server:

1. Allocates a public UDP (or TCP/TLS) socket on your behalf
2. Returns that socket's address as the relay candidate
3. Forwards every packet between you and the other peer

TURN servers require authentication (a `username` + `credential` pair), because an open TURN relay is a significant bandwidth resource that would be immediately abused. Credentials are typically generated with short TTLs (check current docs for common HMAC-SHA1 credential schemes). Most production teams use a managed TURN service (Twilio, Metered, Cloudflare Calls, etc.) rather than self-hosting, because TURN bandwidth is the primary operating cost in a WebRTC deployment.

**TURN over TCP and TLS**: When firewalls block UDP entirely (common in corporate environments), TURN can operate over TCP and even over TLS on port 443, making it indistinguishable from HTTPS traffic. This is the nuclear fallback — expensive in latency but it gets through almost everything. Specify this with `turns:` prefix in your server URL.

### 5. ICE: The Conductor

ICE (RFC 8445) runs on top of STUN and TURN. Here is the exact sequence:

**Phase 1 — Gathering**  
When `RTCPeerConnection` is created (or when `setLocalDescription()` is called), the ICE agent begins gathering candidates:
1. It immediately emits all host candidates from the OS's network interfaces
2. It sends STUN Binding Requests to each configured STUN server and emits the resulting srflx candidates
3. It authenticates with each configured TURN server and emits relay candidates

The `iceGatheringState` property on the `RTCPeerConnection` transitions: `new` → `gathering` → `complete`. The `icegatheringstatechange` event fires on each transition.

**Phase 2 — Exchange (via Signaling)**  
As each candidate is gathered, the `icecandidate` event fires on `RTCPeerConnection`. With trickle ICE (discussed below), you relay each candidate to the remote peer immediately via your signaling channel. The remote side adds them with `pc.addIceCandidate(candidate)`.

**Phase 3 — Connectivity Checks**  
Once both sides have candidates, ICE builds a **checklist**: the Cartesian product of local and remote candidates, ordered by priority. Each entry is a **candidate pair**. The ICE agent sends a STUN Binding Request from the local candidate to the remote candidate. If the remote ICE agent receives it, it responds with a success response — and the pair becomes **valid**.

ICE prioritizes candidate pairs roughly as: host > srflx > relay. Within each type, IPv6 is preferred over IPv4 (when present). The first valid pair that succeeds is nominated as the **selected candidate pair**, and media starts flowing.

**Phase 4 — Consent Freshening**  
Once connected, ICE does not stop checking. It periodically sends consent checks (STUN Binding Requests) to confirm the path is still alive. If these go unanswered, the ICE agent declares the connection failed and triggers renegotiation or reconnection. This is why WebRTC connections recover when a laptop moves from Wi-Fi to Ethernet — ICE detects the path failure and re-gathers.

### 6. Trickle ICE

The naive approach — wait for gathering to complete, then include all candidates in the SDP offer/answer — adds seconds of latency, because STUN and TURN queries take round-trip time, and you're blocking the whole handshake on the slowest server response.

**Trickle ICE** (RFC 8838) decouples candidate gathering from the offer/answer exchange. The SDP is exchanged first (with no candidates embedded), and candidates are relayed to the remote peer *as they arrive*. This means connectivity checks for host candidates can begin before srflx candidates have even been gathered.

In code:
```js
pc.addEventListener('icecandidate', event => {
  if (event.candidate) {
    // Send this candidate to the remote peer via your signaling channel
    signalingChannel.send({ type: 'ice-candidate', candidate: event.candidate });
  }
  // event.candidate === null means gathering is complete
});
```

The remote peer adds each candidate as it arrives:
```js
// When your signaling channel receives an ICE candidate:
await pc.addIceCandidate(new RTCIceCandidate(incomingCandidate));
```

The `event.candidate` object you send over signaling is not the raw SDP line — it is a structured `RTCIceCandidate` with the SDP line as one field among several that tell the remote side which media section this candidate belongs to:

```json
{
  "candidate": "candidate:2999745851 1 udp 1686052607 203.0.113.50 49217 typ srflx raddr 192.168.1.42 rport 55812 generation 0",
  "sdpMid": "0",
  "sdpMLineIndex": 0,
  "usernameFragment": "8hj3ks9d"
}
```

`sdpMid` and `sdpMLineIndex` tell `addIceCandidate` which `m=` section (audio, video, or data) the candidate applies to — this matters once a connection has more than one media section, since candidates for the audio transport must not be added against the video transport.

One practical detail: if the remote `RTCPeerConnection` has not yet called `setRemoteDescription()`, `addIceCandidate()` will fail. The standard pattern is to queue received candidates and flush the queue after `setRemoteDescription()` resolves. Many ICE-failure bugs trace back to a missing or incorrect candidate queue.

---

## The Workflow (Copy This)

This procedure lets you observe ICE gathering and the selected candidate pair in a real browser session.

**Prerequisites**: A browser (Chrome preferred for `chrome://webrtc-internals`), a text editor, a local HTTP server (e.g., `npx serve` or VS Code Live Server), and access to a public STUN server (Google's `stun:stun.l.google.com:19302` works for experimentation — do not use it in production without their terms review).

### Step 1 — Create a minimal RTCPeerConnection with STUN

```html
<!-- ice-test.html -->
<!DOCTYPE html>
<html>
<body>
<button id="start">Gather Candidates</button>
<pre id="log"></pre>
<script>
const log = (msg) => {
  document.getElementById('log').textContent += msg + '\n';
};

document.getElementById('start').addEventListener('click', async () => {
  const pc = new RTCPeerConnection({
    iceServers: [
      { urls: 'stun:stun.l.google.com:19302' }
    ]
  });

  // A data channel is needed to trigger ICE gathering
  pc.createDataChannel('probe');

  pc.addEventListener('icegatheringstatechange', () => {
    log(`Gathering state: ${pc.iceGatheringState}`);
  });

  pc.addEventListener('icecandidate', event => {
    if (event.candidate) {
      const c = event.candidate;
      log(`[${c.type}] ${c.candidate}`);
    } else {
      log('--- Gathering complete ---');
      inspectStats(pc);
    }
  });

  pc.addEventListener('iceconnectionstatechange', () => {
    log(`ICE connection state: ${pc.iceConnectionState}`);
  });

  const offer = await pc.createOffer();
  await pc.setLocalDescription(offer);
});

async function inspectStats(pc) {
  const stats = await pc.getStats();
  for (const [, report] of stats) {
    if (report.type === 'local-candidate') {
      log(`Local candidate: type=${report.candidateType} protocol=${report.protocol} ip=${report.address} port=${report.port}`);
    }
  }
}
</script>
</body>
</html>
```

### Step 2 — Serve and open the page

```bash
npx serve .
# then open http://localhost:3000/ice-test.html
```

### Step 3 — Click "Gather Candidates" and read the output

You will see output like:

```
Gathering state: gathering
[host] candidate:3613586177 1 udp 2122260223 192.168.1.42 55812 typ host generation 0
[srflx] candidate:2999745851 1 udp 1686052607 203.0.113.50 49217 typ srflx raddr 192.168.1.42 rport 55812 generation 0
--- Gathering complete ---
Local candidate: type=host protocol=udp ip=192.168.1.42 port=55812
Local candidate: type=srflx protocol=udp ip=203.0.113.50 port=49217
```

If you see both `host` and `srflx` candidates: your STUN server is reachable and you have a cone-type NAT. If you only see `host` candidates: either the STUN server is unreachable or something on your network is blocking UDP to port 3478. If you see no `srflx` but have `relay` candidates: your TURN server is running and STUN is blocked.

### Step 4 — Add TURN credentials to see relay candidates

If you have a TURN server (e.g., from Metered, Twilio, or a self-hosted coturn instance):

```js
const pc = new RTCPeerConnection({
  iceServers: [
    { urls: 'stun:stun.l.google.com:19302' },
    {
      urls: 'turn:your-turn-server.example.com:3478',
      username: 'your-username',
      credential: 'your-credential'
    },
    // TURN over TLS as final fallback:
    {
      urls: 'turns:your-turn-server.example.com:443',
      username: 'your-username',
      credential: 'your-credential'
    }
  ]
});
```

You will now also see `relay` candidates in the output.

### Step 5 — Inspect the selected candidate pair via `getStats()`

In a full two-peer connection (not just gathering), you can identify the selected pair:

```js
async function getSelectedPair(pc) {
  const stats = await pc.getStats();

  // Find the transport to get selectedCandidatePairId
  let selectedPairId;
  for (const [, report] of stats) {
    if (report.type === 'transport') {
      selectedPairId = report.selectedCandidatePairId;
      break;
    }
  }

  if (!selectedPairId) return null;

  const pair = stats.get(selectedPairId);
  const local = stats.get(pair.localCandidateId);
  const remote = stats.get(pair.remoteCandidateId);

  return {
    localType: local?.candidateType,
    localAddress: local?.address,
    remoteType: remote?.candidateType,
    remoteAddress: remote?.address,
    state: pair.state,
    bytesSent: pair.bytesSent,
    bytesReceived: pair.bytesReceived
  };
}
```

### Step 6 — Use chrome://webrtc-internals for a richer view

1. Open `chrome://webrtc-internals` in a separate tab *before* starting your call
2. Run your WebRTC page and establish a connection
3. In webrtc-internals, expand the `RTCPeerConnection` entry
4. Under "ICE candidate grid", look at the **Stats Graphs** section — specifically the `selectedCandidatePair` row
5. Under the "Event Log" tab, you can replay the exact sequence of ICE state transitions

The candidate grid shows each candidate pair as a row, with checkmarks on the pair that was nominated (selected).

---

## Produce the Artifact

Fill in this decision tree for your specific network scenario. Use the workflow above to determine your candidate types, then trace the path.

```
ICE Candidate Decision Tree
═══════════════════════════

After gathering, do you have srflx candidates?
│
├─ NO (only host candidates)
│   └─ Is this a LAN-only scenario (same subnet)?
│       ├─ YES → host-to-host connection will work.
│       │         No STUN/TURN needed.
│       └─ NO → STUN server is unreachable (port 3478 UDP blocked?).
│                Check firewall. Add TURN with turns:// (port 443) as fallback.
│
└─ YES (srflx candidates present)
    │
    └─ What is the remote peer's NAT type?
        │
        ├─ Full Cone or Address-Restricted Cone
        │   └─ Result: srflx-to-host or srflx-to-srflx will likely succeed.
        │             Selected pair: typ srflx ↔ typ host (or srflx ↔ srflx).
        │             No TURN needed in most cases.
        │
        ├─ Port-Restricted Cone
        │   └─ Result: hole-punch still works IF both sides send first.
        │             ICE handles this via its simultaneous-open procedure.
        │             Selected pair: typ srflx ↔ typ srflx.
        │             No TURN needed in most cases.
        │
        └─ Symmetric NAT (includes most CGN/mobile networks)
            └─ Is at least one side NOT behind symmetric NAT?
                ├─ YES → The non-symmetric side may succeed with srflx.
                │         But the symmetric side's mapping will differ.
                │         Connection will fail without relay.
                │         → TURN required.
                └─ NO → Both sides behind symmetric NAT.
                          Hole-punching guaranteed to fail.
                          → TURN required.

Do relay candidates appear in your getStats() output?
│
├─ YES (selectedCandidatePair shows typ relay on one or both sides)
│   └─ All media is flowing through TURN. Monitor TURN bandwidth costs.
│       Verify TURN server geography for latency.
│
└─ NO (selectedCandidatePair shows typ host or typ srflx)
    └─ Direct P2P path established. Optimal.

Fallback checklist if ICE fails entirely (iceConnectionState → "failed"):
  □ Are relay candidates being gathered? (TURN credentials valid?)
  □ Is UDP 3478 blocked? → Try turns: on port 443
  □ Did you flush the candidate queue after setRemoteDescription()?
  □ Did both sides exchange ALL candidates (end-of-candidates null event)?
  □ Are TURN credentials expired? (Short-TTL HMAC credentials are common)
```

**Example filled-in entry:**

| Scenario | Your NAT | Peer NAT | Expected selected pair type | TURN required? |
|---|---|---|---|---|
| Home Wi-Fi ↔ Home Wi-Fi | Port-restricted | Port-restricted | srflx ↔ srflx | No (usually) |
| Mobile (CGN) ↔ Home Wi-Fi | Symmetric | Port-restricted | relay ↔ srflx | Yes |
| Corporate VPN ↔ Corporate VPN | Symmetric | Symmetric | relay ↔ relay | Yes |
| Same LAN (e.g., localhost test) | None | None | host ↔ host | No |

---

## Pitfalls

**Pitfall 1: Using a public STUN server in production**  
Google's `stun.l.google.com:19302` is widely used in demos, but it is not offered with any SLA or usage terms for production applications. Under load, public STUN servers may throttle or block your requests. For production, run your own STUN server (coturn is the standard open-source implementation) or use a managed service.

*Fix*: Point `iceServers` at your own infrastructure in production. STUN is cheap to self-host.

**Pitfall 2: No TURN server, then wondering why calls fail on mobile**  
The single most common ICE failure pattern in production: the app works fine in development (both peers on the developer's home/office LAN) but fails for a meaningful fraction of real users on mobile networks. Those networks are behind carrier-grade NAT, which is almost always symmetric.

*Fix*: Always configure at least one TURN server in production. Treat it as mandatory infrastructure, not optional fallback.

**Pitfall 3: Forgetting to queue ICE candidates**  
`addIceCandidate()` throws if called before `setRemoteDescription()`. With trickle ICE, the remote side may send candidates before you've processed the offer. Silently swallowing this error (or worse, calling `setRemoteDescription` and `addIceCandidate` in non-awaited parallel) is a common source of "works sometimes" bugs.

*Fix*:
```js
let pendingCandidates = [];
let remoteDescriptionSet = false;

signalingChannel.on('ice-candidate', async (candidate) => {
  if (remoteDescriptionSet) {
    await pc.addIceCandidate(new RTCIceCandidate(candidate));
  } else {
    pendingCandidates.push(candidate);
  }
});

// In your setRemoteDescription flow:
await pc.setRemoteDescription(new RTCSessionDescription(offer));
remoteDescriptionSet = true;
for (const c of pendingCandidates) {
  await pc.addIceCandidate(new RTCIceCandidate(c));
}
pendingCandidates = [];
```

**Pitfall 4: Treating `iceConnectionState: "connected"` as final**  
ICE can and does transition from `connected` back to `disconnected` or `failed` — when a Wi-Fi network changes, when a VPN is toggled, or when consent refreshes time out. Many applications handle the connected event and then do nothing on disconnection, leaving users with a frozen call.

*Fix*: Listen to `iceconnectionstatechange`. On `disconnected`, give it a few seconds (ICE may recover automatically). On `failed`, trigger `pc.restartIce()` (available in modern browsers) or tear down and renegotiate.

**Pitfall 5: Confusing STUN gathering success with connection success**  
Seeing srflx candidates in your gather log does not mean the call will succeed. It means your STUN query worked. The connectivity check — whether the other peer can actually reach that address — is a separate step. You can have srflx candidates and still end up on a relay path because the peer's NAT is symmetric.

*Fix*: Always read the *selected candidate pair* from `getStats()`, not just the gathered candidates, to determine the actual path in use.

**Pitfall 6: Hardcoding TURN credentials**  
TURN credentials embedded in client code are extractable by anyone who opens DevTools. They can use your relay server as an open proxy.

*Fix*: Generate short-lived TURN credentials server-side on demand (the HMAC-SHA1 "time-limited" credential scheme described in RFC 8656 Appendix B is the standard approach — check your TURN server's docs for exact implementation). Issue credentials at call setup time with a TTL of minutes to hours, not days.

**Pitfall 7: IPv6 host candidates causing unexpected behavior**  
If both peers have IPv6 addresses (common on modern OSes even at home), ICE will prefer IPv6 host-to-host paths, which may bypass NAT entirely — or may fail silently if IPv6 routing is misconfigured. This can produce confusing results in testing.

*Fix*: Be aware of IPv6 in your test environment. In production, ICE handles this automatically. If you see unexpected connectivity failures in test, check whether an IPv6 host candidate is being selected but is on a broken IPv6 path.

---

## Terms Used

- **NAT (Network Address Translation)**: A router technique that maps private IP addresses to a shared public IP, maintaining a port-mapping table to route replies back to the right internal device.

- **Symmetric NAT**: A NAT that creates a unique external port mapping for each distinct destination. Makes hole-punching impossible; requires TURN relay.

- **Cone NAT (Full / Address-Restricted / Port-Restricted)**: NAT variants that reuse the same external port for all outbound traffic from a given internal source. Hole-punching succeeds with varying degrees of constraint.

- **Carrier-Grade NAT (CGN)**: NAT operated by an ISP or mobile carrier, sitting between customers and the internet. Almost always symmetric; a common reason calls require TURN.

- **ICE (Interactive Connectivity Establishment)**: The protocol (RFC 8445) that gathers candidates, exchanges them between peers, runs connectivity checks, and selects the best working path.

- **ICE candidate**: A potential transport address for a peer. Has a type (host, srflx, prflx, relay), IP address, port, and protocol (UDP or TCP).

- **Host candidate (`typ host`)**: A candidate derived directly from the device's network interface. Usable on the same LAN; unreachable from the internet when behind NAT.

- **Server-Reflexive candidate (`typ srflx`)**: The device's public-facing IP/port as observed by a STUN server. Usable across the internet when the NAT is cone-type.

- **Relay candidate (`typ relay`)**: An address on a TURN server that forwards all traffic on the peer's behalf. Always usable; carries bandwidth and latency costs.

- **Peer-Reflexive candidate (`typ prflx`)**: A candidate discovered dynamically during connectivity checks, when a peer observes an unexpected source address in an incoming STUN packet.

- **STUN (Session Traversal Utilities for NAT)**: A lightweight request-response protocol (RFC 5389 / RFC 8489) whose Binding Request/Response tells a client its own public IP and port.

- **TURN (Traversal Using Relays around NAT)**: An extension of STUN (RFC 8656) that allocates a relay port on a server, enabling media forwarding when direct paths fail.

- **ICE checklist**: The ordered set of candidate pairs (local × remote) that ICE will test for connectivity, sorted by priority.

- **Candidate pair**: One local candidate combined with one remote candidate — the unit of ICE connectivity testing.

- **Selected candidate pair**: The candidate pair nominated by ICE as the active media path.

- **Connectivity check**: A STUN Binding Request sent from a local candidate to a remote candidate to test reachability.

- **Trickle ICE (RFC 8838)**: An optimization where candidates are sent to the remote peer as they are gathered, rather than waiting for gathering to complete, reducing connection setup latency.

- **ICE gathering state**: The phase of candidate collection — `new`, `gathering`, or `complete`. Observable via `RTCPeerConnection.iceGatheringState` and the `icegatheringstatechange` event.

- **ICE connection state**: The state of the chosen path — `new`, `checking`, `connected`, `completed`, `failed`, `disconnected`, `closed`. Observable via `RTCPeerConnection.iceConnectionState`.

- **coturn**: The most widely deployed open-source STUN/TURN server implementation.

- **`iceTransportPolicy`**: An `RTCPeerConnection` configuration option. Set to `"relay"` to force all traffic through TURN (useful for privacy or testing); defaults to `"all"` (try all candidate types).

---

## Going Deeper

**To verify your understanding**: Take the decision tree you filled in and test it against a real scenario — open two browser tabs and connect them using a signaling channel (from L02), then read the selected candidate pair. Are the types what you predicted?

**RFC reading**: RFC 8445 (ICE) and RFC 8656 (TURN) are dense but the introduction sections of each are worth reading — they describe the exact problem the protocol solves in a way that makes the protocol's complexity feel justified rather than arbitrary.

**Self-hosting TURN**: The `coturn` project has good documentation on the HMAC-SHA1 time-limited credential scheme. Understanding how credential generation works is prerequisite to understanding the cost model — you pay per relay-minute, so limiting credential TTL directly limits abuse exposure.

**What comes next — L05: PeerConnection Lifecycle, Tracks, and Data Channels**  
Now that you understand how two browsers *find each other*, the next rung focuses on what they do once connected: how tracks (audio/video) and data channels are added to a `RTCPeerConnection`, how to add or remove them on a live session via `RTCRtpSender` / `RTCRtpReceiver`, and the reliability and ordering knobs that make data channels behave like TCP or like UDP depending on your use case.
