# WebRTC P2P Data Channel

> WebRTC is the only browser API that creates a direct, encrypted, peer-to-peer channel between two devices — no server relaying the data once the connection is established.

## Intuition

Imagine two people who want to pass notes directly, but they're in separate rooms and don't know each other's home address. So they use a mutual friend (the **signaling server**) to swap addresses just once — "I'm at table 4, you're at table 12" — and from that point on they walk notes directly to each other.

But offices have reception desks that won't let strangers through (**NAT and firewalls**). A **STUN server** is like checking a mirror outside to read your own visitor badge (your public IP). If the building has a full lockdown (symmetric NAT), a **TURN server** acts as a post-room that physically carries every note between the two people — a fallback, not the plan.

The WebRTC handshake is the "address swap" ceremony. The data channel is the direct note-passing that follows.

## What's actually happening

**RTCPeerConnection** is the core object. It manages everything: ICE negotiation, DTLS (encryption), SRTP (media transport), and the data channel multiplexed on top.

**The offer/answer dance (SDP):**
1. Peer A calls `createOffer()` — this produces an **SDP** (Session Description Protocol) blob listing A's capabilities: codecs, ICE credentials, DTLS fingerprint.
2. A calls `setLocalDescription(offer)`, which starts ICE candidate gathering.
3. A sends the offer over the **signaling channel** (WebSocket, HTTP, carrier pigeon — anything; WebRTC doesn't specify).
4. B receives it, calls `setRemoteDescription(offer)`, then `createAnswer()` + `setLocalDescription(answer)`.
5. B sends the answer back; A calls `setRemoteDescription(answer)`.

Now both peers have a shared SDP. They know what they're connecting *as*, but not yet *where* each other is.

**ICE (Interactive Connectivity Establishment):**
ICE gathers **candidates** — each a possible network path:
- **host** candidates: local network interfaces (192.168.x.x).
- **srflx** (server-reflexive): public IP discovered via a STUN server.
- **relay**: a TURN-server relay address, used when all direct paths fail.

Each candidate is sent to the peer via the signaling channel (`onicecandidate` event). Both sides run **STUN connectivity checks** in parallel across all candidate pairs. The best working pair wins.

**DTLS handshake:** Once a working ICE pair is found, DTLS negotiates encryption keys (it's like TLS but for UDP). Data channels ride on top of SCTP-over-DTLS.

**RTCDataChannel:** Created by the caller via `pc.createDataChannel('name', { ordered: true })`. The callee receives it through `pc.ondatachannel`. After the channel fires `onopen`, `channel.send(msg)` works like a bidirectional socket — text or binary, ordered or unordered (you pick), with optional reliability config. Unlike WebSockets, the message never touches your server.

**TURN fallback:** Corporate firewalls and symmetric NATs block peer-to-peer UDP. A TURN server (`turn:hostname:3478`) relays every packet. This costs bandwidth but guarantees connectivity. You configure TURN in `iceServers` alongside STUN; WebRTC's ICE engine tries direct paths first and only uses the relay if nothing else works.

## Walkthrough

The PoC simulates two `RTCPeerConnection` objects in a single browser tab. A tiny in-page **signaling bus** replaces the WebSocket server — it just calls the right handler with the right message, no network involved, so you can see the full handshake without any server setup.

**ICE server config panel.** The top panel shows the `iceServers` array you'd pass to `RTCPeerConnection` in production — one STUN server and one TURN server with credentials. In the loopback demo the peers find each other via host candidates instantly, but the API shape is real.

**Click "Connect peers".** The code executes the full offer/answer cycle:
1. Peer A calls `createDataChannel('chat')`, then `createOffer()` + `setLocalDescription`.
2. The offer SDP is handed to the bus, which calls B's handler synchronously.
3. B calls `setRemoteDescription`, `createAnswer`, `setLocalDescription`, and sends the answer back.
4. A calls `setRemoteDescription(answer)`.
5. Both peers' `onicecandidate` fires as host candidates are gathered; each candidate is forwarded through the bus and added via `addIceCandidate`.
6. ICE checks complete, DTLS handshakes, data channel opens — both `stateBadge` elements turn green.

**Signaling log.** Every SDP and ICE candidate exchange is logged with a timestamp so you can read the handshake sequence in real time.

**ICE candidate log.** Below each peer's status badge you see each gathered candidate line — type, IP, port — as they arrive.

**Sending messages.** Once connected, type in either panel and hit Send or Enter. The message goes over `RTCDataChannel.send()` — zero server involvement. It appears as an incoming message in the other panel via `onmessage`.

**Reset.** Closes both channels and both peer connections cleanly (`channel.close()`, `pc.close()`), resets all state, and re-enables the Connect button.

**Teardown.** `mount` returns a cleanup that closes everything and clears the DOM — so navigating away doesn't leave dangling connections or listeners.

## Tools

- **`RTCPeerConnection`** — the master object; manages ICE, DTLS, media, and data channels. Pass an `iceServers` config here. Use `chrome://webrtc-internals` to inspect its internal state machine.
- **`createOffer()` / `createAnswer()` / `setLocalDescription()` / `setRemoteDescription()`** — the four calls that execute the SDP negotiation; always called in that exact sequence.
- **`onicecandidate`** — fires once per gathered candidate; forward each one to the remote peer via your signaling channel; `null` candidate signals gathering complete.
- **`addIceCandidate(candidate)`** — feeds a remote candidate into the local ICE engine so it can run connectivity checks against it.
- **`createDataChannel(label, options)`** — called by the initiator before `createOffer`; the remote gets it via `ondatachannel`. Options include `ordered`, `maxRetransmits`, `maxPacketLifeTime`.
- **`RTCDataChannel.send(data)`** — send text or `ArrayBuffer`/`Blob` directly to the peer; works after `onopen` fires.
- **STUN server** (`stun:hostname:port`) — tells a peer its public IP/port behind NAT. Google's `stun.l.google.com:19302` is commonly used in dev; use your own in production.
- **TURN server** (`turn:hostname:port`) — relays traffic when all direct paths fail; requires credentials (`username`/`credential` in `iceServers`). Budget bandwidth: every byte goes through it.
- **`chrome://webrtc-internals`** — Chrome's built-in WebRTC debugger; shows ICE candidate pairs, DTLS state, data channel stats, and packet graphs. The single most useful tool for diagnosing connection failures.
- **`getStats()`** on `RTCPeerConnection` — programmatic access to the same stats: round-trip time, bytes sent/received, ICE candidate pair used. Use for RUM and health dashboards.
- **DevTools → Network tab** — watch WebSocket frames if your signaling channel uses WebSockets; inspect every offer/answer/candidate message.
- **Wireshark** (with DTLS keys exported) — decrypt and inspect the actual SRTP/SCTP payload on the wire; the gold standard for debugging encryption handshake failures.
- **`adapter.js`** (webrtc-adapter) — thin shim normalising vendor prefixes and API differences across browsers; a production must-have.
