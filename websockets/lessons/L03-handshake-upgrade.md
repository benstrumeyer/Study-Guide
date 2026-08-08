# The HTTP Upgrade Handshake
> **Born from HTTP**: a WebSocket connection opens as an ordinary HTTP request and then negotiates its way out of HTTP entirely — in a single round trip.

**Tier:** Novice  ·  **Lesson handle:** Capture a real handshake on the wire, point to each required header, and verify the `Sec-WebSocket-Accept` value by hand from the client key plus the RFC 6455 GUID.

---

## Intuition

Picture a hotel concierge desk. You walk up and ask for a room — that is the HTTP GET. The concierge checks your ID, hands you a keycard, and says "take the elevator to the seventh floor; the phone up there works differently." You ride up, and from that point on you are talking to the room directly, not through the lobby. The lobby (HTTP) was only needed to get you there.

That is the WebSocket upgrade in a sentence: the connection starts as a perfectly ordinary HTTP/1.1 GET, travels through every firewall and load balancer that already understands HTTP, and then — in the span of one request and one 101 response — the two ends agree to speak a different language for the rest of the conversation.

Why does this matter? Because the alternative would be a new protocol on a new port. That means new firewall rules, new proxy configurations, new SSL termination, and a lot of corporate IT tickets that never get resolved. By riding HTTP for the first lap, WebSocket inherits all the trust and infrastructure that HTTP already has.

After the 101, the TCP connection that carried the HTTP exchange is not closed. It stays open, and from that moment both ends speak the WebSocket framing protocol defined in RFC 6455 — not HTTP. The HTTP layer is gone. The socket is not.

---

## What's actually happening

### The five required client headers

A WebSocket upgrade request is a plain HTTP/1.1 GET with five headers that must all be present and correct. Miss one, and the server must reject the request.

**1. `Upgrade: websocket`**
Tells the server the client wants to switch to the WebSocket protocol. The value is case-insensitive but must be exactly `websocket`.

**2. `Connection: Upgrade`**
Instructs every intermediary (proxies, load balancers) that this is a hop-by-hop upgrade request, not an end-to-end header. Without this, a proxy may forward the `Upgrade` header but not act on it — or strip it entirely. Some proxies require `Connection: keep-alive, Upgrade` to work correctly; `Upgrade` alone is the minimum the spec demands.

**3. `Host: <hostname>`**
Standard HTTP/1.1 requirement. The server uses this for virtual hosting — determining which application handles the connection.

**4. `Sec-WebSocket-Key: <base64-encoded 16 random bytes>`**
A nonce. The browser generates 16 random bytes and base64-encodes them (yielding a 24-character string). The value has no security purpose — it is not a password, and it is not encrypted. Its only job is to prevent a non-WebSocket HTTP server from accidentally accepting the upgrade. The server must prove it knows what to do with this key.

**5. `Sec-WebSocket-Version: 13`**
Version 13 is the only standardized version (RFC 6455). If a server receives a different version number, it must reject the request with a 426 Upgrade Required and include a `Sec-WebSocket-Version: 13` header in the response to tell the client what to use.

### The four required server headers

A valid 101 response must have exactly these:

**1. `HTTP/1.1 101 Switching Protocols`**
The status line. 101 is the only valid success status for an upgrade. A 200 OK, even with the right body, is not a valid WebSocket handshake response.

**2. `Upgrade: websocket`**
Echoes the client's request to confirm the protocol being switched to.

**3. `Connection: Upgrade`**
Same semantics as the request side.

**4. `Sec-WebSocket-Accept: <derived hash>`**
The proof that the server is a real WebSocket server, not a generic HTTP server that stumbled into returning 101.

### How `Sec-WebSocket-Accept` is computed

This is the most concrete piece of the handshake, and it is simple enough to do by hand. The algorithm is:

1. Take the client's `Sec-WebSocket-Key` value exactly as received (no decoding).
2. Concatenate it with the magic GUID defined in RFC 6455: `258EAFA5-E914-47DA-95CA-C5AB0DC85B11`.
3. Compute the SHA-1 hash of the resulting string.
4. Base64-encode the 20-byte SHA-1 digest.
5. That is the value in `Sec-WebSocket-Accept`.

The RFC 6455 example uses the key `dGhlIHNhbXBsZSBub25jZQ==`. Concatenated with the GUID:

```
dGhlIHNhbXBsZSBub25jZQ==258EAFA5-E914-47DA-95CA-C5AB0DC85B11
```

SHA-1 of that string produces the digest, and base64-encoding that digest yields:

```
s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
```

That is exactly what the RFC lists. You can reproduce this in any shell with `openssl`, as shown in the workflow below.

```mermaid
sequenceDiagram
    participant Client
    participant Server
    Client->>Server: GET /ws HTTP/1.1<br/>Upgrade: websocket<br/>Sec-WebSocket-Key: dGhl...
    Server->>Server: SHA-1(key + magic GUID), base64 encode
    Server-->>Client: 101 Switching Protocols<br/>Sec-WebSocket-Accept: s3pP...
    Note over Client,Server: HTTP ends here — WebSocket framing begins
```
*One request, one response — the entire handshake is a single HTTP round trip.*

The magic GUID was chosen to be globally unique (it is a UUID in its canonical textual form) so that a server cannot accidentally satisfy this check without understanding the WebSocket specification. A plain HTTP echo server would have to explicitly know this GUID to return the right value — at which point it has essentially implemented WebSocket.

### Optional negotiation headers

Two additional headers may appear in the client request and, if the server supports them, in the 101 response.

**`Sec-WebSocket-Protocol`**
Lists the application-level subprotocols the client understands, in order of preference. For example: `Sec-WebSocket-Protocol: chat, superchat`. The server picks at most one and returns it. If the server understands none of them, it omits the header entirely — it does not send an error. The client must then decide whether to proceed without a subprotocol or close the connection. Returning multiple values in the response is a protocol violation.

Common subprotocol names in the wild: `graphql-ws`, `graphql-transport-ws`, `stomp`, `mqtt`, `json`, `binary`.

**`Sec-WebSocket-Extensions`**
Requests protocol-level extensions. The only widely deployed extension today is `permessage-deflate`, which compresses message payloads with DEFLATE. Parameters like `client_max_window_bits` and `server_no_context_takeover` tune the compression behavior. The server selects one extension (or none) and returns it with the parameters it will use. Extension negotiation is covered in depth in Rung 5.

### What happens after the 101

The moment the server sends the 101 response, both ends stop speaking HTTP. The TCP connection — the actual socket file descriptor — is handed off to the WebSocket layer. Everything that follows is WebSocket frames: binary envelopes with a small header, a payload length, a masking key (on the client side), and the payload itself. There is no more HTTP. No more request/response. No more headers on each message. Rung 4 opens those frames in detail.

### Why the handshake lives on port 80 and 443

Because it is HTTP. Port 80 serves `ws://` connections; port 443 serves `wss://` connections (WebSocket over TLS). The firewall sees an HTTP GET on port 443 — it allows it. The proxy terminates TLS — it sees an HTTP GET, upgrades, and then proxies raw bytes. This is the entire reason the handshake was designed this way. New ports would require new rules at every layer.

### HTTP/2 and HTTP/3 (a note)

RFC 6455's upgrade mechanism only works over HTTP/1.1. HTTP/2 does not support the `Upgrade` header. RFC 8441 defines a different path: the client sends an HTTP/2 `CONNECT` request with a `:protocol: websocket` pseudo-header. The `Sec-WebSocket-Key` ceremony is absent — HTTP/2's stream framing already provides the equivalent guarantees. RFC 9220 extends this to HTTP/3 over QUIC. Support varies by server and client; this lesson focuses on the HTTP/1.1 path, which remains the dominant form in production.

---

## The workflow (copy this)

Run these steps to capture and verify a real handshake. You need `curl`, `openssl`, and `wscat` (or any WebSocket client).

**Step 1 — Capture the raw handshake with curl**

`curl` can initiate a WebSocket upgrade on HTTP/1.1. The `--include` flag prints the response headers before the body, `--no-buffer` prevents output buffering, and `--http1.1` forces HTTP/1.1 (required for the RFC 6455 handshake).

```bash
curl \
  --include \
  --no-buffer \
  --http1.1 \
  -H "Connection: Upgrade" \
  -H "Upgrade: websocket" \
  -H "Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==" \
  -H "Sec-WebSocket-Version: 13" \
  https://echo.websocket.org/
```

You should see a response beginning with `HTTP/1.1 101 Switching Protocols` and the four required server headers. If you see a 400 or 403, note the response body — it usually names which header was missing or rejected.

> **Note:** `echo.websocket.org` is a public echo server maintained by websocket.org. Substitute any WebSocket endpoint you control if you prefer.

**Step 2 — Identify each required header in the response**

From the captured output, locate and label:

```
HTTP/1.1 101 Switching Protocols       ← status line; must be 101
Upgrade: websocket                      ← confirms protocol switch
Connection: Upgrade                     ← hop-by-hop signal
Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=   ← derived hash
```

Write these down. Any missing header means the handshake was malformed.

**Step 3 — Verify the `Sec-WebSocket-Accept` value by hand**

Using the key from Step 1 (`dGhlIHNhbXBsZSBub25jZQ==`) and the RFC GUID:

```bash
echo -n "dGhlIHNhbXBsZSBub25jZQ==258EAFA5-E914-47DA-95CA-C5AB0DC85B11" \
  | openssl sha1 -binary \
  | base64
```

Expected output:

```
s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
```

This must match the `Sec-WebSocket-Accept` value in the server's response. If it does not, the server is either broken or not a real WebSocket server.

**Step 4 — Repeat with a key you generate yourself**

```bash
# Generate a random 16-byte key
MY_KEY=$(openssl rand -base64 16)
echo "Key: $MY_KEY"

# Compute expected Accept
echo -n "${MY_KEY}258EAFA5-E914-47DA-95CA-C5AB0DC85B11" \
  | openssl sha1 -binary \
  | base64
```

Now make the curl request with `MY_KEY` in the header, capture the `Sec-WebSocket-Accept` from the response, and verify they match.

**Step 5 — Inspect subprotocol negotiation**

Add a `Sec-WebSocket-Protocol` header and observe what the server returns:

```bash
curl \
  --include \
  --no-buffer \
  --http1.1 \
  -H "Connection: Upgrade" \
  -H "Upgrade: websocket" \
  -H "Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==" \
  -H "Sec-WebSocket-Version: 13" \
  -H "Sec-WebSocket-Protocol: chat, superchat" \
  https://echo.websocket.org/
```

The echo server will either return one of the listed protocols or omit the header. Both are valid server behaviors. A server that returns `Sec-WebSocket-Protocol: chat, superchat` (multiple values) is broken.

**Step 6 — Watch a full connection lifecycle with wscat**

```bash
# Install once
npm install -g wscat

# Connect and send a message
wscat --connect wss://echo.websocket.org
> hello
< hello
```

In a second terminal, capture the same connection with a packet sniffer or use `wscat --verbose` if your version supports it. You will see the HTTP handshake headers, followed by WebSocket frames carrying your messages.

---

## Produce the artifact

Fill in this template for any WebSocket endpoint you want to audit. Run the curl command from Step 1 and annotate the output:

```
ENDPOINT UNDER TEST
───────────────────
URL:          ___________________________
Date/time:    ___________________________

CLIENT REQUEST HEADERS
──────────────────────
Host:                    ___________________________
Upgrade:                 websocket   ✓ / ✗ / missing
Connection:              Upgrade     ✓ / ✗ / missing
Sec-WebSocket-Key:       ___________________________  (24 chars ending in ==?)
Sec-WebSocket-Version:   13          ✓ / ✗ / other: ___

OPTIONAL REQUEST HEADERS
─────────────────────────
Sec-WebSocket-Protocol:  ___________________________ (if sent)
Sec-WebSocket-Extensions: _________________________ (if sent)

SERVER RESPONSE
───────────────
Status line:             HTTP/1.1 101 ✓  /  error: ___
Upgrade:                 websocket   ✓ / ✗ / missing
Connection:              Upgrade     ✓ / ✗ / missing
Sec-WebSocket-Accept:    ___________________________

ACCEPT VERIFICATION
────────────────────
Key + GUID concatenated: ___________________________
SHA-1 | base64 computed: ___________________________
Matches response?        YES / NO

OPTIONAL RESPONSE HEADERS
──────────────────────────
Sec-WebSocket-Protocol:  ___________________________ (server's choice, or absent)
Sec-WebSocket-Extensions: _________________________ (negotiated extension, or absent)

VERDICT
───────
□ Handshake valid — all required headers present, Accept verified
□ Handshake invalid — see notes: _________________________
```

Completing this template for a production endpoint you own is the proof artifact for this rung. Keep it; Rungs 8 and 10 return to intermediary behavior and security posture, and this record gives you a baseline.

---

## Pitfalls

**1. Sending `Connection: keep-alive` instead of `Connection: Upgrade`**

Some HTTP clients default to `Connection: keep-alive` for persistent connections. If you forget to override, many servers accept the connection as a normal HTTP request and return 400. The fix: always set `Connection: Upgrade` explicitly. Some intermediaries also require `Connection: keep-alive, Upgrade` — add both values if you see a proxy stripping the upgrade.

**2. Decoding the `Sec-WebSocket-Key` before concatenation**

The key is base64-encoded, but you concatenate it with the GUID in its encoded form. Do not decode it to raw bytes first. The input to SHA-1 is the literal ASCII string `<base64-string>258EAFA5-E914-47DA-95CA-C5AB0DC85B11`. Decoding the key before hashing produces the wrong digest and the handshake fails.

**3. Using `echo` instead of `echo -n` in the shell**

`echo` appends a newline. SHA-1 of `key+GUID\n` produces a different digest than SHA-1 of `key+GUID`. Always use `echo -n`, `printf`, or `python3 -c "import sys; sys.stdout.write(...)"`. This is one of the most common sources of "my hand-computed Accept doesn't match" confusion.

**4. Sending the wrong `Sec-WebSocket-Version`**

Version 13 is the only valid value for RFC 6455. Clients sometimes send version 8 or 76 (from pre-standard drafts). Servers that check this strictly return 426 with `Sec-WebSocket-Version: 13`. If you see 426, override the version header.

**5. Missing the `Host` header**

HTTP/1.1 requires `Host` on every request, including upgrade requests. If you are constructing a raw request manually or using a low-level socket library, forgetting `Host` produces a 400 on most servers.

**6. Expecting the server to negotiate a subprotocol when it supports none**

If the client sends `Sec-WebSocket-Protocol: graphql-ws, graphql-transport-ws` and the server supports neither, it should omit the response header and let the client decide. Some servers incorrectly return 400 in this case, which is a server bug. From the client side: if you require a specific subprotocol, check for its presence in the 101 response and close with code 1002 if it is absent. Do not assume the server honored your preference.

**7. Treating `Sec-WebSocket-Key` as a security credential**

It is not. It is a nonce whose only purpose is to distinguish a WebSocket handshake from an accidental HTTP 101 response. The base64-encoded key is transmitted in plain text. Authentication belongs in HTTP headers, query parameters, or a cookie on the initial request — not in this field. Rung 8 covers authentication patterns in detail.

**8. Confusing the upgrade with TLS**

`wss://` runs the WebSocket handshake over a TLS connection. TLS is negotiated first (the standard TLS handshake on port 443), and only then does the HTTP upgrade happen inside the encrypted tunnel. The `Sec-WebSocket-Key` / `Sec-WebSocket-Accept` exchange happens inside TLS; it does not provide encryption itself.

**9. Attempting the RFC 6455 upgrade over HTTP/2**

HTTP/2 does not support the `Upgrade` header. If your server is HTTP/2-only and you try the RFC 6455 path, you will get an error. Use a client that supports RFC 8441 (Extended CONNECT), or ensure the server negotiates HTTP/1.1 via ALPN for WebSocket connections. In practice, most servers fall back to HTTP/1.1 for WebSocket upgrades automatically when both sides support it.

---

## Terms used

- **HTTP/1.1 Upgrade mechanism** — A standard HTTP feature (defined in RFC 7230) that lets a client request a protocol switch on an existing TCP connection. WebSocket is the most common consumer of it.

- **101 Switching Protocols** — The HTTP status code that signals a successful upgrade. It is the server's green light; both ends stop speaking HTTP immediately after sending/receiving this response.

- **`Upgrade: websocket`** — The HTTP header that names the target protocol. Must appear in both the client request and the server 101 response.

- **`Connection: Upgrade`** — A hop-by-hop HTTP header that tells each intermediary this upgrade applies to the current TCP connection, not the end-to-end message.

- **`Sec-WebSocket-Key`** — A 16-byte random nonce, base64-encoded to 24 characters, generated fresh by the client for each handshake. Not a security credential; prevents accidental 101 responses from non-WebSocket servers.

- **`Sec-WebSocket-Accept`** — The server's response to the key: SHA-1(key + RFC6455 magic GUID), base64-encoded. Proves the server intentionally processed the WebSocket upgrade.

- **Magic GUID** — The UUID `258EAFA5-E914-47DA-95CA-C5AB0DC85B11`, hardcoded in RFC 6455. Concatenated with the client key before hashing to ensure only WebSocket-aware servers can produce the correct Accept value.

- **`Sec-WebSocket-Version: 13`** — The protocol version field. Version 13 is the RFC 6455 standard and the only currently valid value for new connections.

- **`Sec-WebSocket-Protocol`** — An optional header listing application-level subprotocols (e.g., `graphql-ws`, `stomp`). Client sends preferences; server picks one or none.

- **`Sec-WebSocket-Extensions`** — An optional header for negotiating protocol extensions (e.g., `permessage-deflate` for payload compression).

- **Subprotocol** — An application-level convention layered on top of WebSocket framing. Defines what message formats, ordering rules, and semantics mean within a WebSocket connection. WebSocket itself does not define these; they are application agreements.

- **permessage-deflate** — A WebSocket extension (RFC 7692) that compresses message payloads with DEFLATE. The most widely deployed WebSocket extension. Negotiated in the handshake; active for the connection's lifetime.

- **RFC 6455** — The Internet Standard that defines the WebSocket protocol, published in December 2011. The handshake, framing, control frames, and close behavior all trace back to this document.

- **RFC 8441** — An extension to RFC 6455 that defines how to bootstrap WebSocket over HTTP/2, using Extended CONNECT instead of the Upgrade header mechanism.

- **ALPN (Application-Layer Protocol Negotiation)** — A TLS extension that lets the client and server agree on which application protocol to use during the TLS handshake. Used to negotiate HTTP/1.1 vs HTTP/2; relevant when a server needs to fall back to HTTP/1.1 for WebSocket upgrades.

---

## Going deeper

**The RFC itself** — RFC 6455 Section 4 covers the handshake in full, including the exact ABNF grammar for each header and the precise algorithm for computing `Sec-WebSocket-Accept`. It is readable; spend 30 minutes with it. MDN's [Sec-WebSocket-Accept](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Sec-WebSocket-Accept) and [101 Switching Protocols](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/101) pages are good quick references.

**Practice: implement the handshake from scratch** — Use Python's `socket` module (or Node's `net`) to open a raw TCP connection, send a hand-crafted HTTP upgrade request with a key you generated, read back the 101, and verify the Accept. This forces you to see that there is nothing magic about the process — it is string concatenation, one SHA-1 call, and base64.

**Intermediary behavior** — Not all proxies pass the `Upgrade` and `Connection` headers correctly. Nginx requires explicit configuration (`proxy_set_header Upgrade $http_upgrade; proxy_set_header Connection "Upgrade";`). HAProxy, Caddy, and AWS ALB each have their own requirements. Rung 8 confronts this in detail; your handshake audit template from this rung becomes the diagnostic tool.

**Next rung — Framing, Fragmentation, and Control Frames (Rung 4):** now that you know how a WebSocket connection is born, the next question is what actually travels across it. Rung 4 opens the wire format: how a message is split into frames, what the masking key is for, and why Ping/Pong/Close frames are allowed to interrupt a fragmented message in flight.
