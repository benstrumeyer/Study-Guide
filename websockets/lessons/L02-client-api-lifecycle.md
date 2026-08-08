# Driving the Client API and Connection Lifecycle
> **The connection as a state machine**: own every transition from CONNECTING to CLOSED so you react correctly to every event — including the ones that mean something went wrong.

**Tier:** Beginner  ·  **Lesson handle:** Build a tiny chat page that visibly tracks `readyState`, renders incoming messages, sends typed messages, and prints the close code and reason when the connection drops.

---

## Intuition

In the previous rung we established that a WebSocket is a phone line left off the hook: once the call connects, either party can speak at any time without the other having to pick up first.

But a phone call has phases. You dial. You wait for the ring to end and someone to answer. You talk. Eventually one side says goodbye and hangs up — or the line just goes dead without warning. Each of those phases is different, and you behave differently in each one. You do not start talking before the other side picks up. You notice the difference between a polite goodbye and a line that silently goes dead.

The browser's `WebSocket` object works exactly the same way, and the four lifecycle events (`open`, `message`, `error`, `close`) map directly to those phases. The `readyState` property tells you which phase you are in at any moment. A program that ignores phase — that tries to `send()` before `open` fires, or that treats a dropped connection the same as a clean goodbye — will fail in confusing ways under real network conditions.

This lesson is about owning that state machine completely. By the end you will know what triggers every transition, what each event carries, and how to tell a deliberate close from a crash.

---

## What's actually happening

### The WebSocket object and the state machine

When you call `new WebSocket(url)`, the browser immediately returns a `WebSocket` object and begins the upgrade process in the background. The object exposes a `readyState` property whose value is one of four numeric constants:

| Constant | Value | Meaning |
|---|---|---|
| `WebSocket.CONNECTING` | `0` | The object was created; the upgrade handshake has not yet completed. |
| `WebSocket.OPEN` | `1` | The handshake succeeded; the connection is live. `send()` is now valid. |
| `WebSocket.CLOSING` | `2` | A close handshake is in progress (one side sent a close frame; the other has not yet echoed it). |
| `WebSocket.CLOSED` | `3` | The connection is fully closed, or it was never successfully opened. |

These constants are defined on the constructor itself (`WebSocket.CONNECTING`, etc.) as well as on every instance. Using the named constants instead of raw numbers makes your intent clear and is immune to typos.

The state machine is one-way: it can only move forward. A socket that has reached `CLOSED` cannot be reopened. If you need a new connection, you construct a new `WebSocket`.

```mermaid
stateDiagram-v2
    [*] --> CONNECTING: new WebSocket(url)
    CONNECTING --> OPEN: open event
    CONNECTING --> CLOSED: handshake fails
    OPEN --> CLOSING: close() called<br/>or close frame received
    CLOSING --> CLOSED: TCP connection torn down
    CLOSED --> [*]
```
*readyState only ever moves forward — there is no path back to an earlier state.*

### The four lifecycle events

**`open`** — fires when `readyState` transitions from `CONNECTING` to `OPEN`. This is the gate: you must not call `send()` until after this fires. The event object passed to your handler is a plain `Event` with no interesting payload; the interesting thing is simply that it fired.

**`message`** — fires each time a complete message arrives. The event object is a `MessageEvent` with a `data` property containing the payload. If the payload was sent as a string, `data` will be a `string`. If it was sent as binary, `data` will be either an `ArrayBuffer` or a `Blob`, depending on the socket's `binaryType` setting (see below).

**`error`** — fires when the connection encounters an error. The spec is deliberately vague about what information this event carries; in practice, browsers fire a generic `Event` without a human-readable message, primarily for security reasons (error details could leak information about private servers). Treat `error` as a signal that something went wrong, not as a diagnostic message. A close event almost always follows immediately.

**`close`** — fires when `readyState` transitions to `CLOSED`. The event object is a `CloseEvent` with three properties you should always inspect:
- `wasClean` — a boolean. `true` means both sides exchanged proper close frames; `false` means the connection died without a clean handshake (network drop, proxy timeout, server crash).
- `code` — a numeric close code (an unsigned 16-bit integer). The value tells you *why* the connection closed.
- `reason` — a UTF-8 string, up to 123 bytes, that the closing side may optionally supply. In practice servers often leave this empty.

### Close codes in depth

Close codes are defined by [RFC 6455](https://datatracker.ietf.org/doc/html/rfc6455) and the IANA registry. The ones you will encounter most often:

| Code | Name | What it means |
|---|---|---|
| `1000` | Normal Closure | The connection completed its intended purpose and was closed deliberately by either side. |
| `1001` | Going Away | The endpoint is going away: the server is shutting down, or the user navigated away from the page before the close completed. |
| `1002` | Protocol Error | The endpoint terminated the connection due to a protocol violation. |
| `1003` | Unsupported Data | The endpoint received data of a type it cannot handle (e.g., text when it expected binary). |
| `1006` | Abnormal Closure | **No close frame was received.** The connection dropped without any goodbye. This code is synthesized by the browser — it is never sent in an actual close frame; it appears only in the `CloseEvent.code` your handler reads. It means the TCP connection was cut without the WebSocket close handshake completing. |
| `1007` | Invalid Frame Payload | The payload violated the encoding declared in the frame (e.g., non-UTF-8 in a text frame). |
| `1008` | Policy Violation | A generic application-level policy was violated. |
| `1009` | Message Too Big | The message was too large for the endpoint to process. |
| `1011` | Internal Error | The server encountered an unexpected condition that prevented it from fulfilling the request. |
| `1015` | TLS Handshake | The TLS handshake failed. Like 1006, this is synthesized by the browser and never appears in an actual close frame. |
| `4000–4999` | Application-defined | This range is reserved for applications to use however they like. If your server closes with code `4401`, that means whatever *you* decided it means. |

The most important diagnostic distinction is `wasClean: true` (code 1000 or 1001, deliberate shutdown) versus `wasClean: false` (code 1006, silent drop). Your reconnection logic must treat these differently.

### Sending data

`ws.send(data)` accepts four types:
- `string` — transmitted as a UTF-8 text frame.
- `ArrayBuffer` — transmitted as a binary frame.
- `ArrayBufferView` (e.g., `Uint8Array`, `Float32Array`) — the underlying buffer is transmitted as a binary frame.
- `Blob` — transmitted as a binary frame.

**You can only call `send()` when `readyState === WebSocket.OPEN`.** Calling it in any other state throws an `InvalidStateError`. In the `CONNECTING` state the socket exists but is not yet ready; queue messages and flush them from your `open` handler.

The `bufferedAmount` property (a number, in bytes) reports how many bytes have been queued for transmission but not yet sent. Polling this before sending large messages lets you detect that the send buffer is growing — a sign of backpressure. We will return to this topic in Rung 7; for now, be aware the property exists.

### Receiving binary: `binaryType`

By default, the `WebSocket` delivers incoming binary frames as `Blob` objects. If you need to process raw bytes immediately (e.g., parse a custom binary protocol), set `ws.binaryType = "arraybuffer"` before messages start arriving. The two choices:
- `"blob"` (default) — asynchronous, memory-efficient for large data you intend to forward or save without inspecting byte-by-byte.
- `"arraybuffer"` — synchronous access to the raw bytes; better for parsing structured binary data.

There is no runtime cost to setting `binaryType`; it is just a routing decision that tells the browser how to wrap the bytes before handing them to your `message` handler.

### Subprotocols

The `WebSocket` constructor accepts an optional second argument: a string or array of strings naming application-level subprotocols you are willing to speak:

```js
const ws = new WebSocket("wss://example.com/ws", ["v2.chat.example.com", "v1.chat.example.com"]);
```

The browser sends these in the `Sec-WebSocket-Protocol` request header. The server picks one and echoes it back; the chosen value is then available on `ws.protocol`. If the server does not agree on any subprotocol, `ws.protocol` is an empty string. This mechanism is negotiation, not enforcement: the WebSocket protocol layer does not police what you actually send. Subprotocols are a handshake-time contract between client and server, nothing more.

### Initiating a close

`ws.close(code, reason)` — both arguments are optional.

- If you call `ws.close()` with no arguments, the browser sends a close frame with code 1000.
- You can pass any code in the range `1000` or `3000–4999` (codes `1001–2999` are reserved by the protocol).
- `reason` is a UTF-8 string, strictly limited to 123 bytes. Longer strings will throw a `SyntaxError`.

After calling `close()`, `readyState` moves to `CLOSING`. The close handshake completes when the server echoes the close frame back; then `readyState` moves to `CLOSED` and the `close` event fires.

---

## The workflow (copy this)

This is the sequence to follow whenever you build anything with the browser WebSocket API.

1. **Construct the socket.** `const ws = new WebSocket(url)`. Set `ws.binaryType` immediately if you expect binary messages.

2. **Attach all four handlers before yielding to the event loop.** Do this synchronously right after construction — events can fire before your next `await` or `setTimeout`:
   ```js
   ws.addEventListener("open",    onOpen);
   ws.addEventListener("message", onMessage);
   ws.addEventListener("error",   onError);
   ws.addEventListener("close",   onClose);
   ```

3. **Gate all sends on `readyState === WebSocket.OPEN`.** Never call `send()` unconditionally. A defensive helper:
   ```js
   function safeSend(ws, data) {
     if (ws.readyState === WebSocket.OPEN) ws.send(data);
   }
   ```

4. **In `onOpen`**: update your UI to show the connection is live, flush any queued messages.

5. **In `onMessage`**: read `event.data`. Branch on `typeof event.data === "string"` vs. ArrayBuffer/Blob for binary.

6. **In `onError`**: log that an error occurred. Do not try to extract a useful message from the event — there usually is none. Let the `close` handler do the real diagnostic work.

7. **In `onClose`**: read `event.wasClean`, `event.code`, and `event.reason`. Decide whether to reconnect based on whether the close was clean. Log the code and reason for debugging.

8. **To close deliberately**: call `ws.close(1000, "done")` from user action or page unload (`beforeunload`).

---

## Produce the artifact

The artifact for this rung is a self-contained HTML page that:
- Opens a WebSocket to a public echo server
- Displays the current `readyState` as a colored badge that updates on every transition
- Lets the user type and send messages; renders them locally as "sent"
- Renders messages received from the server as "received"
- Shows the close code, reason, and `wasClean` flag when the connection closes
- Has a "Disconnect" button that closes with code 1000

The echo server used below is `wss://echo.websocket.org` — a long-running public test endpoint. Check that it is still operational before relying on it; if it is down, any local `ws` server you control (e.g., running `wscat -l 8080`) will work just as well.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>WebSocket Lifecycle Demo</title>
  <style>
    body { font-family: monospace; max-width: 640px; margin: 2rem auto; padding: 0 1rem; }
    #status { display: inline-block; padding: .25rem .75rem; border-radius: 4px;
              font-weight: bold; margin-bottom: 1rem; }
    .connecting { background: #ffd; color: #880; }
    .open       { background: #dfd; color: #060; }
    .closing    { background: #fde; color: #840; }
    .closed     { background: #eee; color: #555; }
    #log { border: 1px solid #ccc; padding: .5rem; height: 300px;
           overflow-y: auto; margin-bottom: .5rem; background: #fafafa; }
    .sent     { color: #06c; }
    .received { color: #060; }
    .system   { color: #999; font-style: italic; }
    .error-line { color: #c00; }
    #controls { display: flex; gap: .5rem; }
    #input { flex: 1; padding: .35rem; font-family: inherit; }
    button { padding: .35rem .75rem; cursor: pointer; }
  </style>
</head>
<body>

<h2>WebSocket Lifecycle Demo</h2>
<div>State: <span id="status" class="connecting">CONNECTING (0)</span></div>

<div id="log"></div>

<div id="controls">
  <input id="input" type="text" placeholder="Type a message…" disabled />
  <button id="sendBtn" disabled>Send</button>
  <button id="closeBtn" disabled>Disconnect</button>
</div>

<script>
  // ── DOM refs ──────────────────────────────────────────────────────────────
  const statusEl = document.getElementById("status");
  const logEl    = document.getElementById("log");
  const input    = document.getElementById("input");
  const sendBtn  = document.getElementById("sendBtn");
  const closeBtn = document.getElementById("closeBtn");

  // ── Helpers ───────────────────────────────────────────────────────────────
  const STATE_LABELS = {
    0: ["CONNECTING (0)", "connecting"],
    1: ["OPEN (1)",       "open"],
    2: ["CLOSING (2)",    "closing"],
    3: ["CLOSED (3)",     "closed"],
  };

  function updateStatus(readyState) {
    const [label, cls] = STATE_LABELS[readyState];
    statusEl.textContent = label;
    statusEl.className = cls;
  }

  function log(text, cssClass) {
    const line = document.createElement("div");
    line.className = cssClass;
    line.textContent = `[${new Date().toISOString()}] ${text}`;
    logEl.appendChild(line);
    logEl.scrollTop = logEl.scrollHeight;
  }

  function setControlsEnabled(open) {
    input.disabled  = !open;
    sendBtn.disabled = !open;
    closeBtn.disabled = !open;
  }

  // ── WebSocket setup ───────────────────────────────────────────────────────
  // Swap this URL for any echo server you control if the public one is down.
  const ws = new WebSocket("wss://echo.websocket.org");

  // Set binaryType immediately — here we only send text,
  // but this is where you'd switch to "arraybuffer" for binary protocols.
  ws.binaryType = "arraybuffer";

  updateStatus(ws.readyState); // CONNECTING immediately after construction

  ws.addEventListener("open", (event) => {
    updateStatus(ws.readyState);  // now OPEN
    setControlsEnabled(true);
    log("Connection opened.", "system");
  });

  ws.addEventListener("message", (event) => {
    updateStatus(ws.readyState);
    if (typeof event.data === "string") {
      log(`← received: ${event.data}`, "received");
    } else {
      // ArrayBuffer (because we set binaryType = "arraybuffer")
      log(`← received binary: ${event.data.byteLength} bytes`, "received");
    }
  });

  ws.addEventListener("error", (event) => {
    // The spec does not guarantee any useful payload on ErrorEvent here.
    // The close event will follow and carry the diagnostic codes.
    log("An error occurred (see close event for details).", "error-line");
  });

  ws.addEventListener("close", (event) => {
    updateStatus(ws.readyState);  // now CLOSED
    setControlsEnabled(false);

    const cleanStr = event.wasClean ? "clean" : "ABNORMAL";
    log(
      `Connection closed — wasClean: ${event.wasClean} (${cleanStr}), ` +
      `code: ${event.code}, reason: "${event.reason || "(none)"}"`,
      event.wasClean ? "system" : "error-line"
    );
  });

  // ── User actions ──────────────────────────────────────────────────────────
  sendBtn.addEventListener("click", () => {
    const text = input.value.trim();
    if (!text) return;

    // Guard: only send when OPEN — belt-and-suspenders check
    if (ws.readyState !== WebSocket.OPEN) {
      log("Cannot send: connection is not open.", "error-line");
      return;
    }

    ws.send(text);
    log(`→ sent: ${text}`, "sent");
    input.value = "";
  });

  input.addEventListener("keydown", (e) => {
    if (e.key === "Enter") sendBtn.click();
  });

  closeBtn.addEventListener("click", () => {
    // Deliberate, clean close with code 1000
    ws.close(1000, "User clicked Disconnect");
    log("Closing connection…", "system");
  });

  // Attempt a clean close when the page unloads,
  // so the server sees a proper goodbye rather than a dead TCP connection.
  window.addEventListener("beforeunload", () => {
    if (ws.readyState === WebSocket.OPEN || ws.readyState === WebSocket.CONNECTING) {
      ws.close(1001, "Page navigating away");
    }
  });
</script>
</body>
</html>
```

### What to observe

Save this as `index.html` and open it in a browser (a plain `file://` URL works fine for a same-origin echo server over WSS). Work through this sequence:

1. **On load**: the status badge shows `CONNECTING (0)` immediately. Within a fraction of a second it flips to `OPEN (1)` and the controls enable. This is the `open` event.

2. **Send a message**: type something and click Send (or press Enter). The log shows a blue "sent" line, and within milliseconds a green "received" line appears — the server echoed it back. Notice both lines have timestamps: the round-trip time is visible.

3. **Click Disconnect**: the badge transitions through `CLOSING (2)` (briefly) and settles on `CLOSED (3)`. The close log line shows `wasClean: true` and `code: 1000`. This is a clean close.

4. **Reload the page and immediately navigate away**: watch the `beforeunload` handler fire and close with code 1001. The server receives a proper close frame instead of a dead connection.

5. **Simulate an abnormal close**: use your browser DevTools Network tab to throttle network to "Offline" while the connection is open. After some time (the exact timeout depends on the server and any intermediaries) the `close` event fires with `wasClean: false` and `code: 1006`. This is the signature of a connection that died without a close handshake.

---

## Pitfalls

**Sending before `open` fires.**
Calling `ws.send()` when `readyState` is still `CONNECTING` (0) throws an `InvalidStateError`. The fix: buffer messages in an array and flush them in your `open` handler, or gate every `send()` call on a `readyState === WebSocket.OPEN` check.

```js
// Wrong
const ws = new WebSocket(url);
ws.send("hello");  // throws if readyState is still 0

// Right
const queue = [];
ws.addEventListener("open", () => { queue.forEach(m => ws.send(m)); queue.length = 0; });
function safeSend(msg) {
  if (ws.readyState === WebSocket.OPEN) ws.send(msg);
  else queue.push(msg);
}
```

**Treating `error` as a diagnostic source.**
The `error` event carries almost no useful information due to spec-level security restrictions. Developers often log it and then wonder why the message is empty. Log a generic "error occurred" note in the `error` handler; put your real diagnostic logic in the `close` handler where `code`, `reason`, and `wasClean` live.

**Ignoring `wasClean`.**
Many tutorials only check whether `close` fired, not *how* it closed. A `close` event with `wasClean: false` and `code: 1006` means the connection dropped silently — it was not a deliberate goodbye. Your reconnection logic should treat these differently: a 1006 often warrants an exponential-backoff retry; a 1000 usually does not.

**Attaching handlers after yielding to the event loop.**
```js
const ws = new WebSocket(url);
await someOtherAsyncWork();  // if this takes non-zero time, "open" may fire before you attach the handler
ws.addEventListener("open", handler);  // potentially too late
```
Attach all handlers synchronously immediately after construction. The browser will not fire events before you yield, but async functions yield at every `await`.

**Reconstructing instead of checking `readyState`.**
When a connection closes, some code constructs a new `WebSocket` unconditionally. This creates a reconnection loop if the server is legitimately down. Always check whether the close was clean and whether the application actually wants to reconnect before constructing a new socket.

**Passing a `reason` string longer than 123 bytes.**
`ws.close(1000, reason)` throws a `SyntaxError` if `reason` exceeds 123 UTF-8 bytes (the protocol limit). This is easy to hit if your reason string contains multi-byte characters. Truncate before calling close, or keep reason strings short.

**Forgetting `beforeunload`.**
If the user navigates away and you do not close the socket, the server sees a dead TCP connection. Depending on the server and intermediaries, it may take seconds or minutes to detect. Closing with code 1001 in `beforeunload` is a courtesy to the server and keeps your server-side connection metrics honest.

**Polling `readyState` instead of reacting to events.**
```js
// Antipattern
setInterval(() => {
  if (ws.readyState === WebSocket.OPEN) ws.send(heartbeat);
}, 1000);
```
`readyState` is a snapshot, not a subscription. Use the event model; let `open` and `close` drive your state, and only read `readyState` as a defensive guard before sending.

---

## Terms used

- **`WebSocket` object** — The browser's built-in class for managing a WebSocket connection. Instantiated with `new WebSocket(url)` or `new WebSocket(url, protocols)`.

- **`readyState`** — A read-only numeric property on a `WebSocket` instance representing its current lifecycle state: `CONNECTING` (0), `OPEN` (1), `CLOSING` (2), or `CLOSED` (3).

- **`CONNECTING` (0)** — The initial state; the upgrade handshake has not yet completed.

- **`OPEN` (1)** — The connection is live; `send()` may be called.

- **`CLOSING` (2)** — A close frame has been sent by one side; waiting for the echo.

- **`CLOSED` (3)** — The connection is fully closed. Terminal state; a new `WebSocket` must be constructed to reconnect.

- **`open` event** — Fires when the connection transitions from `CONNECTING` to `OPEN`. The gate for all sends.

- **`message` event** — Fires when a complete message is received. Carries `event.data` (string, ArrayBuffer, or Blob).

- **`MessageEvent`** — The event type passed to the `message` handler. Its `data` property holds the payload.

- **`error` event** — Fires when an error causes the connection to fail. Carries minimal diagnostic information by design.

- **`close` event** — Fires when the connection closes. Carries `wasClean`, `code`, and `reason`.

- **`CloseEvent`** — The event type passed to the `close` handler. Properties: `wasClean` (boolean), `code` (number), `reason` (string).

- **`wasClean`** — Boolean on `CloseEvent`. `true` = both sides exchanged close frames (deliberate shutdown). `false` = connection died without a proper close handshake.

- **Close code** — An unsigned 16-bit integer in the `CloseEvent` that categorizes the reason for closure. Key values: `1000` (normal), `1001` (going away), `1006` (abnormal, synthesized by browser — never appears in an actual wire frame), `4000–4999` (application-defined).

- **`reason`** — An optional UTF-8 string (max 123 bytes) on the `CloseEvent` supplied by the party that initiated the close.

- **`send(data)`** — Instance method that queues a message for delivery. Accepts `string`, `ArrayBuffer`, `ArrayBufferView`, or `Blob`. Throws `InvalidStateError` if `readyState !== OPEN`.

- **`bufferedAmount`** — Read-only property on a `WebSocket` instance; the number of bytes queued for transmission but not yet sent. A growing value signals backpressure.

- **`binaryType`** — Property on a `WebSocket` instance controlling how incoming binary frames are delivered. Set to `"blob"` (default) or `"arraybuffer"` before messages arrive.

- **`close(code, reason)`** — Instance method that initiates the close handshake. Transitions `readyState` to `CLOSING`. Both arguments are optional.

- **Subprotocol** — An application-level protocol name negotiated at handshake time via the second constructor argument and the `Sec-WebSocket-Protocol` header. After the connection opens, the agreed subprotocol is available on `ws.protocol`.

- **`ws.protocol`** — Read-only string; the subprotocol the server selected, or an empty string if none was negotiated.

- **Abnormal close** — A connection that ended without a WebSocket close-frame exchange. Always produces `wasClean: false` and code `1006` in the resulting `CloseEvent`.

- **Clean close** — A connection that ended with both sides exchanging close frames. Produces `wasClean: true` and a code in the `1000–1015` range or the application range.

---

## Going deeper

**Practice exercises:**

1. Modify the demo to queue messages typed during `CONNECTING` and flush them when `open` fires. Verify by adding an artificial delay (intercept with a local proxy or use a server that delays the upgrade response).

2. Add a reconnection strategy: when `close` fires with `wasClean: false`, wait an increasing interval (e.g., 1 s, 2 s, 4 s, 8 s — capped at 30 s) before constructing a new `WebSocket`. Add a counter showing how many reconnect attempts have occurred.

3. Switch `binaryType` to `"arraybuffer"`, then have the server send a binary frame containing a four-byte big-endian integer. Parse it in the `message` handler using `new DataView(event.data).getInt32(0)`.

4. Add a subprotocol negotiation experiment: pass `["echo.v2", "echo.v1"]` to the constructor and log `ws.protocol` in the `open` handler. Observe what the echo server returns.

**What to read next:**

- MDN WebSocket API reference — authoritative and kept up to date: [https://developer.mozilla.org/en-US/docs/Web/API/WebSocket](https://developer.mozilla.org/en-US/docs/Web/API/WebSocket)
- WHATWG WebSockets Living Standard — the normative spec: [https://websockets.spec.whatwg.org/](https://websockets.spec.whatwg.org/)
- RFC 6455 Section 7 (Closing the Connection) and Section 11.7 (Status Codes) — for the complete close-code registry: [https://datatracker.ietf.org/doc/html/rfc6455](https://datatracker.ietf.org/doc/html/rfc6455)

**Bridge to Rung 3:**

You now know the API from the inside: how to own every lifecycle event and read every close signal. What you have not seen yet is *what actually happens on the wire* in the first few hundred milliseconds — the HTTP-to-WebSocket upgrade handshake. Rung 3 tears open that exchange: you will learn to read it with a packet capture, understand why it reuses the HTTP port, and recognize the headers a proxy or load balancer must pass through for the upgrade to succeed. That knowledge is the foundation for the proxy and security material that follows.
