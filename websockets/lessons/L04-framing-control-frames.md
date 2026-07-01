# Framing, Fragmentation, and Control Frames
> **Inside the envelope**: every WebSocket message is carved into frames — learn to read each bit and you can decode anything on the wire.

**Tier:** Novice  ·  **Lesson handle:** Decode a captured binary frame byte by byte — name the opcode, FIN, mask bit, and payload length — and explain why a browser-originated frame is always masked but a server frame is not.

---

## Intuition

Think of the WebSocket connection as a postal pipe between two offices. When you send a document, you don't stuff the whole thing into the pipe as-is. You fold it into a standard envelope that has a label in the top-left corner telling the postal worker what kind of content is inside ("text", "binary", "please ping me back"), a flag on the bottom corner saying whether this envelope is the last one in a series, and a strip of masking tape over the address if the letter came from outside the building.

That envelope is a **frame**. The RFC 6455 framing format defines a compact binary header — as short as two bytes for small payloads — that wraps every chunk of data traveling between client and server. The frame header answers four questions:

1. **What kind of thing is this?** (opcode)
2. **Is this the last piece of a larger message, or is more coming?** (FIN bit)
3. **Has the payload been scrambled, and if so, with what key?** (MASK bit + masking key)
4. **How many bytes of payload follow?** (payload length field)

You never interact with frames directly when writing application code — the browser's WebSocket API and every server-side library assemble and disassemble them for you. But the moment something goes wrong — a proxy drops a frame, a message arrives corrupted, a server rejects a connection — being able to read the wire format transforms a mystery into a five-minute debug session.

---

## What's actually happening

### The frame layout, byte by byte

RFC 6455 Section 5.2 defines the frame structure. Every frame begins with a two-byte minimum header, with optional extensions for large payloads and a 4-byte masking key when the MASK bit is set.

```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-------+-+-------------+-------------------------------+
|F|R|R|R| opcode|M| Payload len |    Extended payload length    |
|I|S|S|S|  (4)  |A|     (7)     |             (16/64)           |
|N|V|V|V|       |S|             |   (if payload len==126/127)   |
| |1|2|3|       |K|             |                               |
+-+-+-+-+-------+-+-------------+-------------------------------+
|     Extended payload length continued, if payload len == 127  |
+---------------------------------------------------------------+
|                Masking-key, if MASK set to 1                  |
+---------------------------------------------------------------+
|   Payload Data (XOR'd with masking key if MASK set to 1)      |
+---------------------------------------------------------------+
```

**Byte 0** breaks down as:
- **Bit 7 — FIN**: 1 if this frame is the final (or only) frame of a message. 0 if more continuation frames follow.
- **Bits 6–4 — RSV1, RSV2, RSV3**: Reserved. Must be 0 unless a negotiated extension (like `permessage-deflate`) claims one. A server that receives a non-zero RSV bit for an unclaimed extension must close the connection.
- **Bits 3–0 — Opcode**: 4 bits identifying what this frame carries.

**Byte 1** breaks down as:
- **Bit 7 — MASK**: 1 if the payload is masked (client-to-server always; server-to-client never).
- **Bits 6–0 — Payload length**: The 7-bit field is a length hint, not always the actual length. Three ranges apply:
  - **0–125**: This is the payload length directly. Header is 2 bytes (+ 4 if masked).
  - **126**: The actual length follows as a 16-bit unsigned integer (next 2 bytes). Covers payloads up to 65,535 bytes.
  - **127**: The actual length follows as a 64-bit unsigned integer (next 8 bytes). Covers payloads up to roughly 9.2 exabytes — a theoretical ceiling; sane implementations enforce much smaller limits.

### The opcodes

The 4-bit opcode field is the frame's type tag. RFC 6455 defines two categories.

**Data frame opcodes** (carry application payload):

| Opcode | Hex | Name | Meaning |
|--------|-----|------|---------|
| 0 | 0x0 | Continuation | This frame continues the payload of the previous fragmented message. |
| 1 | 0x1 | Text | The payload is UTF-8 text. The receiver must validate it. |
| 2 | 0x2 | Binary | The payload is arbitrary bytes. No encoding validation. |
| 3–7 | — | Reserved | Not defined; receiving one requires closing the connection. |

**Control frame opcodes** (carry protocol instructions, not application data):

| Opcode | Hex | Name | Meaning |
|--------|-----|------|---------|
| 8 | 0x8 | Close | Initiates or acknowledges the closing handshake. Payload is optional status code + UTF-8 reason. |
| 9 | 0x9 | Ping | Liveness probe. The receiver must reply with a Pong containing the same payload. |
| 10 | 0xA | Pong | Response to a Ping, or an unsolicited keepalive. |
| 11–15 | — | Reserved | Not defined; reserved for future control frames. |

The distinction between data and control frames matters in a non-obvious way: **control frames may not be fragmented**, and they **may be interleaved into a fragmented message stream**. More on that shortly.

### Masking: the proxy-poisoning story

The MASK bit and the 4-byte masking key are the most frequently misunderstood feature of WebSocket framing. People assume masking is a security feature — a form of encryption. It is not. The payload, once unmasked, is fully readable to any observer on the network. TLS is what provides confidentiality.

Masking exists to defeat **cache-poisoning attacks on transparent proxies**. Here is the threat RFC 6455 was defending against:

In the era before WebSockets were standardized, an attacker could trick a non-WebSocket-aware proxy into caching a maliciously crafted response. The attack worked roughly like this: an attacker opens a connection to a server they control, sends what looks to the proxy like a legitimate HTTP GET request buried inside some data stream, and arranges for the server to respond with a convincing HTTP response. The proxy, fooled into thinking it witnessed a real request-response cycle, caches the attacker's fake response and serves it to innocent users later.

Masking defeats this because the payload bytes are XOR'd with a random 32-bit key chosen freshly per frame. Since the mask key is unpredictable, the attacker cannot pre-craft a payload that looks like a valid HTTP response after masking. The proxy — even if it inspects traffic — sees pseudo-random bytes, not a forgeable HTTP message shape.

**The masking algorithm is trivial XOR:**

```
masked_byte[i] = original_byte[i] XOR masking_key[i % 4]
```

The masking key is 4 bytes long. For a 100-byte payload, byte 0 is XOR'd with key byte 0, byte 1 with key byte 1, ..., byte 4 with key byte 0 again, cycling through. Unmasking is the same operation: XOR with the same key restores the original bytes.

**The rule is absolute and enforced at the protocol level:**
- A client (browser or any WebSocket client) **must** mask every frame it sends to the server.
- A server **must not** mask any frame it sends to the client.
- If a server receives an unmasked frame, it **must** close the connection with status code 1002 (Protocol Error).
- If a client receives a masked frame from a server, it **must** close the connection.

This asymmetry — client always masks, server never masks — is intentional. The threat is from clients injecting traffic that could be mistaken for HTTP responses by proxies sitting between client and server. The other direction (server to client) does not carry the same cache-poisoning risk because the proxy already "knows" the server's response is going to the client, not to the proxy's cache.

### The close frame's payload

When opcode is 0x8 (Close), the payload carries optional structured information:
- If present, the **first 2 bytes** are a 16-bit unsigned integer: the **status code**.
- Any remaining bytes are a **UTF-8 encoded reason string** (human-readable, not machine-parsed).

Common status codes defined in RFC 6455:

| Code | Name | Meaning |
|------|------|---------|
| 1000 | Normal Closure | Clean, intentional close. |
| 1001 | Going Away | Endpoint is shutting down (server restart, page navigation). |
| 1002 | Protocol Error | A protocol violation was detected. |
| 1003 | Unsupported Data | Received data type the endpoint cannot handle (e.g., binary when only text expected). |
| 1006 | Abnormal Closure | Reserved — never sent in a frame; used by the API layer to signal TCP drop without a close frame. |
| 1007 | Invalid Frame Payload | Text frame payload was not valid UTF-8. |
| 1008 | Policy Violation | Generic catch-all for application policy violations. |
| 1009 | Message Too Big | Message exceeds the receiver's configured limit. |
| 1011 | Internal Error | Server encountered an unexpected error. |

Codes 3000–3999 are available for libraries and frameworks to define. Codes 4000–4999 are for applications to define privately.

### Fragmentation

A fragmented message is simply one whose payload was split across multiple frames. The rules are:

1. The **first frame** carries the real opcode (0x1 for text, 0x2 for binary) and has **FIN = 0**.
2. Each **middle frame** carries opcode **0x0** (Continuation) and has **FIN = 0**.
3. The **last frame** carries opcode **0x0** (Continuation) and has **FIN = 1**.

Concatenating the payloads of all frames in sequence reconstructs the full message.

A three-fragment text message looks like this on the wire:

```
Frame 1: FIN=0, opcode=0x1 (Text),         payload="Hello, "
Frame 2: FIN=0, opcode=0x0 (Continuation), payload="WebSocket "
Frame 3: FIN=1, opcode=0x0 (Continuation), payload="world!"
```

After reassembly: `"Hello, WebSocket world!"`

**Why fragment at all?** Most application-level messages are small (under a few kilobytes) and sent as a single frame (FIN=1, opcode=Text or Binary). Fragmentation matters in two scenarios:

- **Streaming unknown-size data**: If a server is piping a large file or a database result set, it can start sending before it knows the total size. Without fragmentation it would have to buffer everything first.
- **Multiplexed control frames**: The more important reason — control frames (Ping, Pong, Close) **may be injected between the frames of a fragmented data message**. This lets heartbeats and close signals get through even while a large upload is in flight.

The interleaving rules are strict:
- Control frames CAN appear between continuation frames of a fragmented message.
- Data frames (Text/Binary with a new opcode) CANNOT appear between continuation frames. You can only have one active fragmented message at a time per direction.

### Control frame constraints

Because control frames are protocol machinery (not application payloads), they have hard size limits:

- **Maximum payload: 125 bytes.** A Ping or Close payload beyond this is a protocol error.
- **Must not be fragmented.** Control frames must always have FIN=1.
- **May be interleaved** into a fragmented data message.

These constraints exist so implementations can process control frames immediately without buffering. A Ping needs to be answered promptly regardless of what else is happening on the connection; letting it get stuck behind a multi-megabyte binary message would defeat the purpose of a heartbeat.

---

## The workflow (copy this)

This procedure lets you capture and decode a real WebSocket frame manually.

**Prerequisites:** `wscat` (npm install -g wscat) and `tshark` or Wireshark, or alternatively a Python script shown below.

### Step 1 — Capture a frame using Python's raw socket layer

```python
import socket
import struct
import base64
import hashlib
import os

# Minimal WebSocket client that shows raw frame bytes
def ws_connect_and_capture(host, port, path="/"):
    s = socket.create_connection((host, port))

    # Send upgrade request
    key = base64.b64encode(os.urandom(16)).decode()
    handshake = (
        f"GET {path} HTTP/1.1\r\n"
        f"Host: {host}\r\n"
        f"Upgrade: websocket\r\n"
        f"Connection: Upgrade\r\n"
        f"Sec-WebSocket-Key: {key}\r\n"
        f"Sec-WebSocket-Version: 13\r\n\r\n"
    )
    s.sendall(handshake.encode())

    # Read past the HTTP response headers
    response = b""
    while b"\r\n\r\n" not in response:
        response += s.recv(1024)
    print("Handshake complete.\n")

    # Now read exactly two header bytes, then figure out the rest
    header = s.recv(2)
    byte0, byte1 = header[0], header[1]

    fin    = (byte0 >> 7) & 1
    rsv1   = (byte0 >> 6) & 1
    rsv2   = (byte0 >> 5) & 1
    rsv3   = (byte0 >> 4) & 1
    opcode = byte0 & 0x0F

    mask_bit   = (byte1 >> 7) & 1
    pay_len_7  = byte1 & 0x7F

    print(f"Byte 0: 0x{byte0:02X}  ({byte0:08b})")
    print(f"  FIN={fin}, RSV1={rsv1}, RSV2={rsv2}, RSV3={rsv3}, opcode=0x{opcode:X}")
    print(f"Byte 1: 0x{byte1:02X}  ({byte1:08b})")
    print(f"  MASK={mask_bit}, payload_len_hint={pay_len_7}")

    if pay_len_7 == 126:
        ext = s.recv(2)
        payload_len = struct.unpack(">H", ext)[0]
        print(f"  Extended 16-bit length: {payload_len}")
    elif pay_len_7 == 127:
        ext = s.recv(8)
        payload_len = struct.unpack(">Q", ext)[0]
        print(f"  Extended 64-bit length: {payload_len}")
    else:
        payload_len = pay_len_7

    print(f"  Actual payload length: {payload_len} bytes")

    masking_key = None
    if mask_bit:
        masking_key = s.recv(4)
        print(f"  Masking key: {masking_key.hex()}")

    payload = s.recv(payload_len)
    if masking_key:
        payload = bytes(b ^ masking_key[i % 4] for i, b in enumerate(payload))

    opcodes = {0x0:"Continuation", 0x1:"Text", 0x2:"Binary",
               0x8:"Close", 0x9:"Ping", 0xA:"Pong"}
    print(f"\nDecoded frame:")
    print(f"  Type:    {opcodes.get(opcode, f'Reserved (0x{opcode:X})')}")
    print(f"  FIN:     {'final (or only) frame' if fin else 'more fragments follow'}")
    print(f"  Masked:  {'yes (client→server)' if mask_bit else 'no (server→client)'}")
    print(f"  Payload: {payload!r}")

    s.close()

ws_connect_and_capture("echo.websocket.org", 80)
```

### Step 2 — Run it against a public echo server

```bash
python3 ws_frame_decode.py
```

The script connects, completes the HTTP Upgrade handshake, then reads the first frame the server sends (typically a welcome message or your first echo).

### Step 3 — Send a frame manually and capture the outbound bytes

Modify the script to send a masked frame after the handshake:

```python
def send_masked_text_frame(sock, message: str):
    payload = message.encode("utf-8")
    mask_key = os.urandom(4)
    masked = bytes(b ^ mask_key[i % 4] for i, b in enumerate(payload))

    length = len(payload)
    byte0 = 0x81  # FIN=1, opcode=0x1 (Text)
    if length <= 125:
        byte1 = 0x80 | length   # MASK=1, 7-bit length
        header = bytes([byte0, byte1]) + mask_key
    elif length <= 65535:
        byte1 = 0x80 | 126
        header = bytes([byte0, byte1]) + struct.pack(">H", length) + mask_key
    else:
        byte1 = 0x80 | 127
        header = bytes([byte0, byte1]) + struct.pack(">Q", length) + mask_key

    frame = header + masked
    print(f"\nSending frame ({len(frame)} bytes total):")
    print(f"  Raw hex: {frame.hex()}")
    sock.sendall(frame)
```

### Step 4 — Annotate the hex output by hand

Given this raw hex for a small masked text frame: `81 85 37 fa 21 3d 7f 9f 4d 51 58`

Work through it:

```
Byte 0: 0x81 = 1000 0001
  FIN=1 (final frame), RSV1=0, RSV2=0, RSV3=0, opcode=0x1 (Text)

Byte 1: 0x85 = 1000 0101
  MASK=1 (client-originated), payload_len=5

Bytes 2–5: 37 fa 21 3d  → masking key

Bytes 6–10: 7f 9f 4d 51 58  → masked payload

Unmasking:
  7f XOR 37 = 48 → 'H'
  9f XOR fa = 65 → 'e'
  4d XOR 21 = 6c → 'l'
  51 XOR 3d = 6c → 'l'
  58 XOR 37 = 6f → 'o'

Decoded payload: "Hello"
```

---

## Produce the artifact

Below is the frame decoder template you should be able to fill in cold, from memory or from a raw hex dump.

```
FRAME DECODE WORKSHEET
======================

Raw bytes (hex): __ __ __ ...

BYTE 0:  0x__
  Bit 7 (FIN):     __ → [ final frame | more fragments follow ]
  Bits 6-4 (RSV):  ___ → should all be 0 unless extension negotiated
  Bits 3-0 (opcode): 0x_ → [ Text | Binary | Continuation | Ping | Pong | Close | Reserved ]

BYTE 1:  0x__
  Bit 7 (MASK):       __ → [ client→server (masked) | server→client (unmasked) ]
  Bits 6-0 (len hint): __ →
      if 0–125: actual payload length = __
      if 126:   read next 2 bytes as uint16 → __
      if 127:   read next 8 bytes as uint64 → __

MASKING KEY (if MASK=1): bytes __ __ __ __

PAYLOAD BYTES (masked): __ __ __ ...
PAYLOAD BYTES (unmasked, XOR with key cycling): __ __ __ ...

DECODED PAYLOAD: "____"

SUMMARY:
  This is a [final/fragment] [Text/Binary/Control] frame,
  [masked/unmasked], carrying __ bytes.
  [ It is the only / first / continuation / last ] frame of the message.
  [ If Close: status code __, reason "____" ]
```

Work through this template on at least three different frames: a small text echo, a server-sent binary frame, and a close frame.

---

## Pitfalls

### Pitfall 1: Treating masking as encryption

**Mistake:** Concluding that client-to-server WebSocket traffic is "protected" because the payload is masked, and skipping TLS on internal networks.

**Fix:** Masking is XOR with a 4-byte key that is transmitted in the clear inside the same frame. Any observer with the frame has the masking key. Masking provides zero confidentiality. Use TLS (wss://) for any connection where the payload matters.

---

### Pitfall 2: Confusing frames and messages in application code

**Mistake:** Building a message processor that acts on each chunk of data as it arrives from the TCP stream, producing garbled output when a large message is fragmented across multiple frames.

**Fix:** The application-level unit is the **message**, not the frame. Every server-side WebSocket library accumulates frames until FIN=1 and delivers the fully reassembled payload to your `onmessage` handler. You should never need to handle continuation frames unless you are writing a WebSocket library yourself. If you are, buffer frames by opcode until you see FIN=1, then emit.

---

### Pitfall 3: Generating an unmasked frame from a client

**Mistake:** When implementing a custom WebSocket client (in Python, Go, etc.), forgetting to mask outbound frames.

**Fix:** The server will immediately close the connection with 1002 Protocol Error. Every client-to-server frame must have MASK=1 and include 4 random masking-key bytes. The random key must come from a cryptographically unpredictable source — using a sequential or constant key defeats the proxy-poisoning defense masking was designed to provide.

---

### Pitfall 4: Sending a fragmented control frame

**Mistake:** Attempting to fragment a Ping or Close frame for a large payload (e.g., a very long close reason).

**Fix:** Control frames cannot be fragmented (FIN must be 1) and their payload is capped at 125 bytes. If you need to send a detailed close reason, keep it short. Most implementations truncate or error on oversized control payloads.

---

### Pitfall 5: Not handling the 126 and 127 length sentinel values

**Mistake:** A hand-rolled parser reads the 7-bit length field and uses that value directly, silently corrupting all frames larger than 125 bytes.

**Fix:** Always check the 7-bit value first. If it is 126, read the next 2 bytes as a big-endian uint16. If it is 127, read the next 8 bytes as a big-endian uint64. Only then do you know where the masking key (if any) starts and where the payload ends.

---

### Pitfall 6: Misinterpreting RSV bits as noise

**Mistake:** Ignoring non-zero RSV bits because "the data looks fine."

**Fix:** RSV bits are reserved for extensions. If you receive a frame with a non-zero RSV bit for an extension you did not negotiate (e.g., RSV1=1 without negotiating `permessage-deflate`), you are required to close the connection with a protocol error. Ignoring it means you may be silently misinterpreting compressed frames as uncompressed, producing garbage payload data.

---

### Pitfall 7: Treating close codes 1005 and 1006 as wire values

**Mistake:** Trying to send status code 1005 ("No Status Received") or 1006 ("Abnormal Closure") in an actual Close frame.

**Fix:** 1005 and 1006 are pseudo-codes used by the API layer to represent situations that have no close frame at all (clean close with no code) or a TCP drop without a close frame. They must never appear in a Close frame on the wire. RFC 6455 explicitly reserves them for internal API signaling only.

---

## Terms used

- **Frame**: The smallest unit of data on a WebSocket connection. A frame has a header containing metadata bits (FIN, opcode, MASK, length) and a payload.
- **Message**: The application-level unit. A message is one or more frames reassembled in sequence. Application code receives messages, not frames.
- **Opcode**: A 4-bit field in the frame header identifying the frame's type: Text (0x1), Binary (0x2), Continuation (0x0), Close (0x8), Ping (0x9), Pong (0xA).
- **FIN bit**: Bit 7 of the first frame byte. Set to 1 on the final (or only) frame of a message. Set to 0 on all intermediate fragments.
- **MASK bit**: Bit 7 of the second frame byte. Set to 1 if the payload is XOR-masked with the masking key. Must be 1 on all client-to-server frames; must be 0 on all server-to-client frames.
- **Masking key**: 4 random bytes immediately following the length field when MASK=1. Used to XOR-decode the payload. Chosen fresh per frame from an unpredictable source.
- **Payload length field**: The 7-bit field (bits 6–0 of byte 1) indicating the payload length, with 126 and 127 acting as sentinels to signal a following 16-bit or 64-bit actual length.
- **Continuation frame (opcode 0x0)**: A data frame carrying more of a fragmented message. Its opcode is always 0x0; the original opcode (Text or Binary) is carried only in the first frame of the message.
- **Control frame**: A frame with opcode 0x8 (Close), 0x9 (Ping), or 0xA (Pong). Must never be fragmented, must have payload ≤ 125 bytes, and may be interleaved into a fragmented data message.
- **Data frame**: A frame with opcode Text (0x1) or Binary (0x2). The starting frame of an application message. May be followed by Continuation frames.
- **Fragmentation**: Splitting a single message across multiple frames. Allows streaming without buffering and permits control frames to interleave.
- **Close frame**: A control frame (opcode 0x8) that initiates or acknowledges the closing handshake. Optional 2-byte status code plus optional UTF-8 reason in the payload.
- **Status code**: A 16-bit unsigned integer in the Close frame payload signaling why the connection is being closed (e.g., 1000 = Normal, 1002 = Protocol Error).
- **RSV1/RSV2/RSV3**: Three reserved bits in the frame header. Must be 0 unless an extension negotiated during the handshake assigns them meaning (e.g., RSV1 is used by `permessage-deflate` to signal compressed payloads).
- **Proxy cache poisoning**: The attack that motivated masking. By scrambling payloads with a random key, WebSocket prevents an attacker from pre-crafting content that a transparent HTTP proxy would misinterpret as a cacheable HTTP response.

---

## Going deeper

**Read:** RFC 6455 Sections 5.1–5.8 are the primary source — dense but authoritative. The websockets Python library source (websockets.framing module) is an excellent concrete implementation to read alongside the spec.

**Practice:** Modify the capture script above to decode a Ping frame and construct your own Pong response by hand. Verify your Pong bytes are accepted by the server without an error close. Then try sending a Close frame with status code 1000 and confirm the echo server responds with its own Close.

**Bridge to L05:** Now that you can read every frame on the wire, the question becomes: what happens when frames stop arriving at all? A persistent TCP connection can silently go dead — the OS sees no error, no FIN frame arrives — and you only discover the connection is gone when you try to use it. The next rung, **Heartbeats, Close Handshakes, and permessage-deflate**, covers the Ping/Pong machinery for detecting dead connections, the correct two-step close handshake sequence, and when payload compression with `permessage-deflate` pays for itself versus when it adds overhead without benefit.
