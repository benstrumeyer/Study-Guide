# What WebRTC Actually Is (and Isn't)

> **The easy 5%**: The browser gives you media capture and encrypted transport for free — everything that connects two strangers is your job.

**Tier:** Beginner  ·  **Lesson handle:** Capture the local camera and mic with `getUserMedia`, render the stream in a `<video>` element on an HTTPS page, then write one paragraph correctly stating which parts of a real call WebRTC does and does not give you for free.

---

## Intuition

Imagine you want to have a phone call with a stranger. Before the call can happen, two things must occur that are completely separate problems:

1. **You need a working telephone** — a device that can pick up your voice, transmit audio, and play sound in your ear.
2. **You need a way to find each other and agree to connect** — a phone number, a directory, a mutual contact who says "hey, call this number."

WebRTC is the telephone. It is a collection of browser-native APIs that handle audio capture, video capture, encoding, encryption, and transmission over a peer-to-peer network path. It is genuinely impressive — a codec pipeline, an encrypted transport layer, jitter buffers, congestion control, and hardware-accelerated media processing, all shipped inside the browser with no plugins required.

But WebRTC is **not** the phone book. It has no idea how to find another person. It cannot tell peer A where peer B is. It cannot route an initial connection request. All of that — which the WebRTC specification calls *signaling* — is application code you write yourself. The spec doesn't even specify a protocol for it. You can use WebSockets, HTTP polling, a message queue, carrier pigeon encoded in QR codes — the browser doesn't care, because the browser never touches it.

This distinction is the single most important mental model in WebRTC. Every piece of confusion beginners experience, every "but why can't I just connect two tabs?" question, every surprised look when someone first discovers they need a server — it all traces back to not having this boundary clearly drawn.

So draw it clearly: **WebRTC gives you the call. You give WebRTC the rendezvous.**

---

## What's actually happening

### The three browser APIs

WebRTC as exposed in the browser is not one API. It is three distinct APIs that compose into a real-time communication system.

**`MediaDevices.getUserMedia()`**

This is the entry point for capturing local media. It prompts the user for permission to access the camera and/or microphone, and — if permission is granted — returns a `Promise<MediaStream>`. A `MediaStream` is a container holding one or more `MediaStreamTrack` objects. A typical call for video chat produces two tracks: one `kind: "video"` and one `kind: "audio"`.

The constraints argument lets you express requirements: which resolution you want, whether you want front or rear camera, whether audio noise suppression should be enabled, and more. Constraints are advisory by default (the browser satisfies them as best it can) but can be made mandatory using the `exact` keyword, in which case the promise rejects if the hardware cannot satisfy them.

`getUserMedia` is defined in the *Media Capture and Streams* specification, which is separate from the core WebRTC spec. You can — and in this lesson, will — use it entirely standalone, without any peer connection.

**`RTCPeerConnection`**

This is the heart of WebRTC. An `RTCPeerConnection` instance represents one end of a peer-to-peer connection. It manages:

- The **SDP offer/answer handshake** — a capability negotiation that tells both peers which codecs, formats, and network parameters they will use.
- **ICE (Interactive Connectivity Establishment)** — the process of discovering candidate network paths between peers and selecting the best one, including traversal of NAT and firewalls.
- **DTLS-SRTP** — the encryption layer, mandatory for all WebRTC media. Every byte of audio and video is encrypted before it leaves the browser.
- **Codec pipelines** — encoding your raw camera frames into VP8, VP9, H.264, AV1, or other negotiated codecs, and decoding the remote peer's stream back into renderable video.

You add local media tracks to the connection with `addTrack()`. When a remote peer's tracks arrive, they fire on the `track` event. The connection's lifecycle is observable through a set of state properties and events (`connectionState`, `iceConnectionState`, `iceGatheringState`, etc.).

`RTCPeerConnection` is powerful but demanding. It requires you to coordinate the handshake and ferry SDP blobs and ICE candidates through your own signaling layer before the connection can be established. We will examine this in detail starting in L02.

**`RTCDataChannel`**

An `RTCDataChannel` lets you send arbitrary binary or text data over the same peer-to-peer path, without involving media tracks at all. You can have up to a theoretical maximum of 65,534 data channels per peer connection (practical limits depend on the browser and underlying SCTP configuration — check current browser docs for real-world limits). Channels support both reliable (TCP-like, in-order) and unreliable (UDP-like, unordered) delivery modes, configurable at creation time.

Data channels are used for everything from chat messages to file transfer to game state synchronization. They are created before the peer connection is established (so the negotiation can include them) or added afterward (requiring a renegotiation).

### Why a secure context is mandatory

`navigator.mediaDevices` is only defined in a *secure context*. A secure context is:

- A page served over **HTTPS**
- A page served from **localhost** (any port), which is exempted for local development
- A page served via `file://` in some browsers (behavior varies — don't rely on it)

In an insecure context (plain HTTP on a non-localhost origin), `navigator.mediaDevices` is `undefined`. There is no graceful degradation. The camera API simply does not exist. This is not a browser bug or an overzealous security restriction — it is a deliberate design decision to prevent silent, undetectable eavesdropping by malicious third-party iframes or man-in-the-middle HTTP injection.

For local development, `http://localhost` and `http://127.0.0.1` are treated as secure. You do not need to set up TLS just to test on your own machine.

### The permission model

When `getUserMedia` is called for the first time on an origin, the browser shows a permission prompt. If the user grants it, the browser may (depending on configuration) remember the grant for that origin. If denied, the promise rejects with a `NotAllowedError`. If the requested hardware is unavailable or already in use by another application, the promise rejects with `NotFoundError` or `NotReadableError` respectively.

After you receive a `MediaStream`, individual tracks can be:
- **Muted/unmuted** by toggling `track.enabled` (this stops sending frames but keeps the track open)
- **Stopped** permanently with `track.stop()` (releases the hardware; the camera light goes off)
- **Replaced** on a live peer connection using `RTCRtpSender.replaceTrack()` — useful for switching cameras or sharing a screen mid-call

### What WebRTC does NOT include

To be precise about the boundary:

| What WebRTC provides | What WebRTC does NOT provide |
|---|---|
| Media capture (camera, mic, screen) | A way for peer A to find peer B |
| Codec negotiation (SDP) | A signaling protocol or server |
| NAT traversal (ICE) | A STUN server (you supply the URL) |
| Encryption (DTLS-SRTP) | A TURN server (you run or pay for one) |
| Peer-to-peer data transfer | User identity or authentication |
| Jitter buffers and packet repair | Session management or rooms |
| Congestion control | Recording infrastructure |

Every item in the right column is application code or infrastructure you own. None of it is magic. None of it is optional. The rest of this curriculum is largely about building, understanding, and operating the items in that right column.

---

## The workflow (copy this)

This workflow gets your own camera feed on screen. It is deliberately minimal — no peer connection, no server, no signaling. The goal is to verify that `getUserMedia` works in your environment and to internalize the stream-to-video-element pipeline.

**Prerequisites:**
- A browser (Chrome, Firefox, Edge, or Safari — all support this)
- A local development server. The simplest options:
  - `npx serve .` (Node.js)
  - `python3 -m http.server 8080`
  - VS Code Live Server extension
  - Any static file server bound to localhost
- A camera and microphone attached to your machine

**Step 1 — Create the HTML file**

Create a file called `index.html` in an empty directory. The content is in the next section.

**Step 2 — Start your local server**

From the directory containing `index.html`, run your server. Navigate to `http://localhost:8080` (or whatever port your server uses) in your browser. Confirm the address bar shows `localhost`, not a file:// URL.

**Step 3 — Open the page and click "Start camera"**

The browser will show a permission prompt. Grant it. Your face should appear in the video element within a second or two.

**Step 4 — Open DevTools and inspect the stream**

In the browser console, the page logs the `MediaStream` object. Expand it. Find the `getTracks()` array. Observe the two `MediaStreamTrack` objects: one with `kind: "video"` and one with `kind: "audio"`. Note the `label` field — it contains the hardware name of your camera or microphone as reported by the OS.

**Step 5 — Test muting and stopping**

The page includes a mute button and a stop button. Click mute: the audio track's `enabled` property flips to `false` — the video continues, audio is silenced. Click stop: `track.stop()` is called on both tracks. The video freezes (or goes black), the camera light turns off, and the hardware is released.

**Step 6 — Test the secure context requirement**

If you're curious, try opening the file directly with `file://` instead of through localhost. Behavior varies: some browsers permit it, others don't. Then try serving the page over plain HTTP on a non-localhost hostname (e.g., a VM or remote server over HTTP). `navigator.mediaDevices` will be `undefined` and the "Start camera" button will report the API is unavailable.

**Step 7 — Write the reflection paragraph**

Before moving to L02, write one paragraph (in a comment in the HTML, or in a separate text file) answering: "What does this page demonstrate about what WebRTC gives you? What is missing before two people could have a call?" This is the lesson artifact. Be specific — name the APIs that are absent.

---

## Produce the artifact

Below is the complete HTML for steps 1–6. Copy it verbatim, save it as `index.html`, and serve it from localhost.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>L01 — getUserMedia demo</title>
  <style>
    body {
      font-family: system-ui, sans-serif;
      max-width: 640px;
      margin: 2rem auto;
      padding: 0 1rem;
    }
    video {
      width: 100%;
      border-radius: 8px;
      background: #111;
      aspect-ratio: 16/9;
      display: block;
    }
    .controls {
      display: flex;
      gap: 0.5rem;
      margin-top: 1rem;
    }
    button {
      padding: 0.5rem 1rem;
      font-size: 1rem;
      cursor: pointer;
      border-radius: 4px;
      border: 1px solid #ccc;
    }
    #status {
      margin-top: 1rem;
      font-size: 0.9rem;
      color: #555;
    }
  </style>
</head>
<body>
  <h1>L01 — WebRTC media capture</h1>
  <p>
    This page demonstrates <code>getUserMedia</code> — the part of WebRTC that
    captures local camera and microphone. No peer connection. No signaling.
    Just you and your camera.
  </p>

  <video id="localVideo" autoplay muted playsinline></video>

  <div class="controls">
    <button id="startBtn">Start camera</button>
    <button id="muteBtn" disabled>Mute audio</button>
    <button id="stopBtn" disabled>Stop</button>
  </div>

  <p id="status">Camera not started.</p>

  <script>
    // --- DOM refs ---
    const video    = document.getElementById('localVideo');
    const startBtn = document.getElementById('startBtn');
    const muteBtn  = document.getElementById('muteBtn');
    const stopBtn  = document.getElementById('stopBtn');
    const status   = document.getElementById('status');

    let stream = null;   // will hold the MediaStream
    let audioMuted = false;

    // --- Guard: check for secure context and API availability ---
    if (!navigator.mediaDevices || !navigator.mediaDevices.getUserMedia) {
      status.textContent =
        'navigator.mediaDevices is unavailable. ' +
        'This page must be served over HTTPS or localhost.';
      startBtn.disabled = true;
    }

    // --- Start camera ---
    startBtn.addEventListener('click', async () => {
      try {
        // Request both audio and video.
        // The constraints object is where you express requirements:
        // e.g. { video: { width: { ideal: 1280 }, facingMode: 'user' }, audio: true }
        stream = await navigator.mediaDevices.getUserMedia({
          video: true,
          audio: true,
        });

        // Attach the stream to the video element.
        // Setting srcObject is the modern way; do NOT use createObjectURL(stream).
        video.srcObject = stream;

        // Log the stream and its tracks for inspection in DevTools.
        console.log('MediaStream:', stream);
        console.log('Tracks:', stream.getTracks());
        stream.getTracks().forEach(track => {
          console.log(`  ${track.kind} — label: "${track.label}", readyState: ${track.readyState}`);
        });

        status.textContent = `Streaming: ${stream.getTracks().length} track(s) active.`;
        startBtn.disabled = true;
        muteBtn.disabled  = false;
        stopBtn.disabled  = false;

      } catch (err) {
        // Common errors:
        // NotAllowedError  — user denied permission, or page is not in focus
        // NotFoundError    — no camera/mic found
        // NotReadableError — hardware in use by another application
        status.textContent = `Error: ${err.name} — ${err.message}`;
        console.error(err);
      }
    });

    // --- Toggle audio mute ---
    // track.enabled = false silences audio locally but does NOT stop the track.
    // The microphone hardware stays active; only the data is suppressed.
    muteBtn.addEventListener('click', () => {
      const audioTrack = stream.getAudioTracks()[0];
      if (!audioTrack) return;

      audioMuted = !audioMuted;
      audioTrack.enabled = !audioMuted;

      muteBtn.textContent = audioMuted ? 'Unmute audio' : 'Mute audio';
      status.textContent  = audioMuted ? 'Audio muted.' : 'Audio unmuted.';
    });

    // --- Stop all tracks ---
    // track.stop() releases the hardware. Camera light goes off.
    // Once stopped, a track cannot be restarted; you must call getUserMedia again.
    stopBtn.addEventListener('click', () => {
      stream.getTracks().forEach(track => {
        track.stop();
        console.log(`Stopped: ${track.kind} (${track.label})`);
      });

      video.srcObject = null;
      stream = null;

      startBtn.disabled = false;
      muteBtn.disabled  = true;
      stopBtn.disabled  = true;
      muteBtn.textContent = 'Mute audio';
      audioMuted = false;

      status.textContent = 'Camera stopped. Hardware released.';
    });
  </script>

  <!--
    ARTIFACT — fill this in after running the demo:

    WebRTC / getUserMedia reflection:

    This page demonstrates [YOUR ANSWER: what it shows] ...

    What is missing before two people could have a call:
    [YOUR ANSWER: name the absent APIs and infrastructure] ...
  -->
</body>
</html>
```

**Expected outcome:** Your camera feed appears in the video element. The `<video>` is `muted` (the `muted` attribute suppresses local audio playback to prevent feedback — this is normal and correct for local preview). The microphone is still captured and would be transmitted in a real peer connection. DevTools shows the `MediaStream` with two tracks.

**The reflection paragraph (model answer — write your own before reading)**

> This page demonstrates `MediaDevices.getUserMedia` — the browser API that captures local camera and microphone output and packages them as a `MediaStream` of `MediaStreamTrack` objects. What it does not include is everything needed for a real call: there is no `RTCPeerConnection` to encode and transmit media to another browser; no signaling channel through which the two peers would exchange SDP offers and answers; no ICE mechanism to discover and negotiate a network path through NAT; no STUN or TURN servers to assist with NAT traversal; and no mechanism to identify, locate, or authenticate a remote peer. Getting your own video on screen is roughly 5% of the problem. The remaining 95% is coordination, not media.

---

## Pitfalls

**Pitfall 1 — Serving over file:// and expecting consistent behavior**

`file://` is not a reliable secure context for `getUserMedia`. Some browsers allow it, others don't, and behavior has changed across versions. Always use a local HTTP server bound to localhost during development. One command: `npx serve .`

**Pitfall 2 — Using `createObjectURL(stream)` to attach to a video element**

Older tutorials show `video.src = URL.createObjectURL(stream)`. This API was removed from modern browsers. Use `video.srcObject = stream` instead. If you copy-paste old code and the video element shows nothing, this is the first thing to check.

**Pitfall 3 — Forgetting `autoplay` and `playsinline` on the video element**

Without `autoplay`, the video element waits for the user to press play. Without `playsinline` on mobile (especially iOS Safari), the video may play in fullscreen instead of inline. Both attributes are needed for a working local preview.

**Pitfall 4 — Not setting `muted` on the local preview video**

If you render your own microphone capture into a video element without `muted`, the browser plays your own voice back to you through the speakers, creating instant feedback. The `muted` attribute suppresses local playback — the audio is still captured and would still be sent over a peer connection. This trips up virtually everyone on their first attempt.

**Pitfall 5 — Assuming `track.enabled = false` releases the hardware**

Setting `track.enabled = false` mutes the track in software — no data is sent — but the microphone and camera hardware remain open. The camera light stays on. To actually release the hardware, call `track.stop()`. You cannot restart a stopped track; to get media again, call `getUserMedia` again. This matters for user-facing privacy: if you want the camera light to actually turn off, you must call `stop()`.

**Pitfall 6 — Assuming getUserMedia succeeds on the second call without re-prompting**

Once a user has granted permission, most browsers remember the grant for the origin and will not show the prompt again on subsequent calls. However, this behavior is not guaranteed — the user can revoke permission in browser settings, and some browsers show the prompt every session. Your error handler must always be in place. Never assume `getUserMedia` will succeed.

**Pitfall 7 — Confusing `MediaStream.active` with track readiness**

A `MediaStream` is `active` as long as at least one of its tracks has a `readyState` of `"live"`. Once you stop all tracks, the stream becomes inactive. Some code tries to reuse an inactive stream by re-attaching it; this doesn't work. Check `stream.active` before attempting to reuse a stream reference.

**Pitfall 8 — Requesting video and audio simultaneously on hardware that can't do both**

On some mobile devices and embedded platforms, requesting `{ video: true, audio: true }` can fail even if each works individually, due to hardware or OS-level resource contention. If your `getUserMedia` promise rejects with `NotReadableError` on mobile, try requesting them separately and combining the tracks manually.

**Pitfall 9 — Not handling the case where `navigator.mediaDevices` is undefined**

In an insecure context, `navigator.mediaDevices` is `undefined`. Any code that chains directly off it — `navigator.mediaDevices.getUserMedia(...)` — will throw a `TypeError: Cannot read properties of undefined`. Always guard with a null check before calling, especially if your page might be loaded in unexpected contexts.

---

## Terms used

- **WebRTC** — Web Real-Time Communication. A W3C/IETF standard implemented natively in all major browsers, defining APIs and protocols for peer-to-peer audio, video, and data transfer.

- **`MediaDevices.getUserMedia()`** — The browser API that requests permission to access the camera, microphone, or screen, and returns a `Promise<MediaStream>` containing the captured media.

- **`MediaStream`** — A container object holding one or more `MediaStreamTrack` objects. Represents a single stream of synchronized media (e.g., a camera plus its microphone).

- **`MediaStreamTrack`** — A single media track within a stream, representing one source: one camera feed, one microphone channel, or one screen capture. Has a `kind` ("audio" or "video"), a `label` (hardware name), and a `readyState` ("live" or "ended").

- **Constraints** — The argument to `getUserMedia` specifying what media you want and under what conditions (resolution, frame rate, facing mode, noise suppression, etc.). Can be advisory (the browser does its best) or mandatory (using `exact`; the promise rejects if unmet).

- **Secure context** — A browser execution environment where the page was delivered in a way that guarantees it hasn't been tampered with in transit. In practice: HTTPS or localhost. Required for `getUserMedia` and `RTCPeerConnection`.

- **`RTCPeerConnection`** — The core WebRTC API representing one end of a peer-to-peer connection. Manages SDP negotiation, ICE candidate gathering, DTLS-SRTP encryption, and codec pipelines for sending and receiving media.

- **`RTCDataChannel`** — An API for sending arbitrary binary or text data over a peer-to-peer connection, without media tracks. Supports reliable (ordered) and unreliable (unordered/unsequenced) delivery modes.

- **Signaling** — The out-of-band process of exchanging SDP offers/answers and ICE candidates between peers so that a `RTCPeerConnection` can be established. WebRTC intentionally does not define a signaling protocol — you build it yourself.

- **SDP (Session Description Protocol)** — A text format that describes a media session: supported codecs, network addresses, encryption fingerprints, and more. Two peers exchange SDPs during the WebRTC handshake to negotiate compatible parameters. (Covered in depth in L03.)

- **ICE (Interactive Connectivity Establishment)** — The protocol that discovers candidate network paths between peers and negotiates a working connection, including traversal of NAT and firewalls. (Covered in depth in L04.)

- **STUN (Session Traversal Utilities for NAT)** — A server that helps a peer discover its public IP address and port as seen from outside its NAT.

- **TURN (Traversal Using Relays around NAT)** — A relay server that proxies media when a direct peer-to-peer path cannot be established through NAT or firewall.

- **DTLS-SRTP** — The mandatory encryption layer for WebRTC media. DTLS negotiates keys; SRTP encrypts the actual audio/video packets. No unencrypted media can flow over an RTCPeerConnection.

- **`track.enabled`** — A boolean on `MediaStreamTrack` that suppresses the track's output in software without releasing hardware. Setting it to `false` is the correct way to implement a mute button.

- **`track.stop()`** — Permanently ends a `MediaStreamTrack` and releases the underlying hardware. Cannot be undone; the track transitions to `readyState: "ended"`.

---

## Going deeper

**Practice extensions for this rung:**

1. Modify the constraints to request a specific resolution (e.g., `{ video: { width: { ideal: 1920 }, height: { ideal: 1080 } } }`) and observe in DevTools whether the browser honored it. Check the actual resolution by logging `track.getSettings()`.

2. Add `getDisplayMedia()` — the screen-sharing API — as an alternative source. It uses the same `MediaStream` model but has its own method: `navigator.mediaDevices.getDisplayMedia({ video: true })`. Notice the different permission UX.

3. Use `track.applyConstraints()` to change the camera resolution dynamically *after* the stream has started, without stopping and restarting.

**What to read:**

- [MDN: MediaDevices.getUserMedia()](https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices/getUserMedia) — authoritative reference including all constraint options and error types.
- [MDN: RTCPeerConnection](https://developer.mozilla.org/en-US/docs/Web/API/RTCPeerConnection) — skim the property and event list to build a map of the lifecycle you will implement in L03–L05.
- [webrtc.org getting started](https://webrtc.org/getting-started/peer-connections) — the canonical hello-world for peer connections, which you will dissect in L02–L03.

**Bridge to L02:**

You now know how to get media out of the hardware and into a `MediaStream`. The next question is: how does that stream reach another browser? The answer requires a signaling channel — a side-channel you build that ferries two blobs of SDP text between the peers before the browser can open a media path. L02 builds that channel from scratch and makes the architecture explicit: WebRTC is the call, signaling is the rendezvous, and the two are entirely separate concerns.
