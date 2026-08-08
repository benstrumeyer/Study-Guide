# The Event Model and Acknowledgements
> **Named events over a persistent channel**: Socket.IO's day-to-day API is emit/on — and acknowledgements let you layer request/response semantics on top of it without giving up the connection.

**Tier:** Novice  ·  **Lesson handle:** Implement a timed ack round-trip where the client emits an event, the server replies via an acknowledgement callback with a timeout, and the client distinguishes success, server-error, and timed-out responses.

---

## Intuition

Think of a walkie-talkie conversation between two people on a hiking trail.

When you say something and just keep walking — "Heading down the north fork!" — that is fire-and-forget. The other person may have heard it. They may have been out of range. You will never know unless they say something back. Most of your traffic on a walkie-talkie is exactly this: low-stakes, directional, you move on.

But sometimes you need confirmation: "Base camp, do you copy? Over." You hold the transmit button, you wait, and you listen for a specific reply: "Copy, over." That exchange has structure. One side initiates; the other side acknowledges with a concrete response. If no reply comes within thirty seconds you call again or declare a problem.

Socket.IO's event model is the walkie-talkie. `emit` is "say something over the channel." `socket.on` is "listen for something on the channel." An acknowledgement is the "do you copy / copy" pattern — a callback or promise that only resolves when the other side explicitly calls back.

The critical thing to understand before writing a single line: **an acknowledgement tells you the handler ran. It does not tell you the message was persisted, processed durably, or will survive a crash on the other end.** That distinction — ack-received versus delivered-and-committed — is the fault line this rung plants. It will crack open fully at rung 9 (Delivery Semantics). For now, absorb it as a fact: acks are a network-layer confirmation, not a business-layer guarantee.

---

## What's actually happening

### Named events and the event bus model

The lowest-level primitive in Socket.IO is not a raw byte stream. It is a named event with a payload. Under the hood, Socket.IO serializes your event name and arguments into a packet using its own framing protocol (built on Engine.IO), then deserializes them on the other side and dispatches them to registered listeners. You never see the wire format directly — you see `socket.emit("orderPlaced", { orderId: 42 })` and `socket.on("orderPlaced", handler)`.

Event names are arbitrary strings. You pick them. They act like channels on the same socket — a single connection can carry hundreds of different named event types simultaneously, each routed to its own listener(s) independently. This is fundamentally different from a raw WebSocket, where you get a single `onmessage` callback and must manually multiplex.

**Payload serialization** happens automatically. JavaScript objects, arrays, strings, numbers, and Buffers all serialize without configuration. Objects go through JSON by default; binary data (ArrayBuffers, Buffers) is detected and sent as binary frames. You do not need `JSON.stringify` on the send side or `JSON.parse` on the receive side.

**Reserved event names** are off-limits for your own use: `connect`, `connect_error`, `disconnect`, `disconnecting`, `newListener`, `removeListener`. Trying to emit one of these will either silently collide with internal Socket.IO behavior or throw. Everything else is yours.

### Emit is fire-and-forget by default

```js
// server-side
socket.emit("greeting", { message: "hello" });

// client-side
socket.on("greeting", (data) => {
  console.log(data.message); // "hello"
});
```

The server calls `emit`, the packet goes out, and the server moves on. There is no return value. There is no confirmation. If the packet is lost (the connection dropped between the emit and the receive), the server has no way to know unless it explicitly builds a detection mechanism. This is the baseline you must always keep in mind when reasoning about correctness.

### Emitting versus broadcasting

`socket.emit` sends to the one client that this socket instance represents.

`io.emit` sends to all connected clients.

`socket.broadcast.emit` sends to all connected clients *except* the one that sent this socket.

`io.to("roomName").emit` sends to all sockets in a named room (covered in depth at rung 3).

These distinctions matter as soon as you have more than one client. A common mistake is to call `socket.emit` inside an event handler when you meant `socket.broadcast.emit` — the sender gets a copy of their own message, nobody else does.

### Acknowledgements: layering request/response over the channel

An acknowledgement is a callback that the *sender* passes as the last argument to `emit`. Socket.IO detects that the last argument is a function and does two things automatically:

1. On the receiving end, it appends that callback (wrapped to travel back over the wire) to the arguments passed to the event listener.
2. When the listener calls that callback, Socket.IO serializes the arguments and sends them back to the original sender, where the callback is invoked with those return values.

This is a request/response pattern with the following properties:
- It is scoped to a single emit/on pair (not a separate socket or HTTP request).
- It runs over the existing persistent connection — no extra round-trip setup.
- It is fire-and-forget from the listener's perspective: the listener decides when and whether to call the callback, and can call it zero or more times. Calling it more than once has no effect on the caller side — only the first call is acknowledged.
- If the connection drops before the callback is called, the callback is simply never invoked on the sender side — unless you set a timeout.

### Timeouts

Without a timeout, an unanswered acknowledgement waits forever. The sender has no idea if the server received the event and is taking a long time, or if the connection silently died. In production this is almost always the wrong behavior.

Socket.IO v4.4.0 introduced a `.timeout(ms)` modifier that you chain before `.emit()`:

```js
socket.timeout(5000).emit("doWork", payload, (err, result) => {
  if (err) {
    // Socket.IO set err to an Error when the timeout elapsed
    // This is NOT a server-thrown error; it is a transport timeout
  } else {
    // result is whatever the server passed to the callback
  }
});
```

Socket.IO v4.6.0 added `emitWithAck`, a promise-based wrapper that makes async/await natural:

```js
try {
  const result = await socket.timeout(5000).emitWithAck("doWork", payload);
  // success path
} catch (err) {
  // timed out — err is an Error with a message like "operation has timed out"
}
```

Both forms are equivalent. `emitWithAck` is syntactic sugar; use whichever fits your codebase style.

### Server-signaled errors versus transport timeouts

There are two distinct failure modes in an acknowledged emit, and your code must handle them differently:

**Transport timeout** — the timeout elapsed and no ack arrived. Socket.IO injects an `Error` as the first argument to your callback (or rejects the `emitWithAck` promise). The server may or may not have received and run the handler; you cannot tell. You should treat this as "unknown — may need to retry with idempotency key."

**Server-signaled error** — the server received the event and explicitly signals a problem by calling the callback with an error payload. This is application-level, not Socket.IO-level. The conventional pattern (matching Node.js callback style) is:

```js
// server
socket.on("doWork", (payload, callback) => {
  try {
    const result = processWork(payload);
    callback(null, result); // success
  } catch (e) {
    callback({ code: "PROCESSING_ERROR", message: e.message }); // app error
  }
});

// client — callback style
socket.timeout(5000).emit("doWork", payload, (timeoutErr, appError, result) => {
  if (timeoutErr) { /* transport timeout */ }
  else if (appError) { /* server said something went wrong */ }
  else { /* result is valid */ }
});
```

When using `emitWithAck`, the server-error pattern becomes a matter of convention since the promise only rejects on timeout. You typically encode errors in the resolved value:

```js
// server
socket.on("doWork", async (payload, callback) => {
  try {
    const result = await processWork(payload);
    callback({ ok: true, result });
  } catch (e) {
    callback({ ok: false, error: e.message });
  }
});

// client
try {
  const response = await socket.timeout(5000).emitWithAck("doWork", payload);
  if (!response.ok) {
    // handle application-level error
  } else {
    // use response.result
  }
} catch (err) {
  // transport timeout
}
```

Pick one convention and enforce it across your codebase. Mixing the two is the primary source of acknowledgement-related bugs.

```mermaid
sequenceDiagram
    participant Client
    participant Server
    Client->>Server: emit "doWork", payload, ack callback
    Client->>Client: start timeout timer, 5000ms
    alt server acks before timeout
        Server->>Server: run handler, call callback with result
        Server-->>Client: ack packet carrying result
        Client->>Client: resolve, clear timer
    else timeout elapses first
        Client->>Client: timer fires, reject with Error
        Note right of Client: server may still be processing —<br/>outcome is unknown, not failure
    end
```
*An ack callback confirms the handler ran and replied — a timeout means the outcome is unknown, not that it failed.*

---

## The workflow (copy this)

This procedure builds the timed ack round-trip from scratch. You need Node.js (v18+) installed. The whole thing runs in a single terminal.

**1. Scaffold the project**

```bash
mkdir sio-acks && cd sio-acks
npm init -y
npm install socket.io socket.io-client
```

**2. Write the server (`server.js`)**

```js
const { createServer } = require("http");
const { Server } = require("socket.io");

const httpServer = createServer();
const io = new Server(httpServer, { cors: { origin: "*" } });

io.on("connection", (socket) => {
  console.log(`[server] client connected: ${socket.id}`);

  socket.on("processOrder", async (order, callback) => {
    console.log(`[server] received order:`, order);

    // Simulate async work
    await new Promise((r) => setTimeout(r, 200));

    // Simulate an occasional processing error
    if (!order.itemId) {
      return callback({ ok: false, error: "itemId is required" });
    }

    callback({ ok: true, orderId: `ORD-${Date.now()}` });
  });

  socket.on("disconnect", (reason) => {
    console.log(`[server] client disconnected: ${reason}`);
  });
});

httpServer.listen(3000, () => console.log("[server] listening on :3000"));
```

**3. Write the client (`client.js`)**

```js
const { io } = require("socket.io-client");

const socket = io("http://localhost:3000");

socket.on("connect", async () => {
  console.log(`[client] connected as ${socket.id}`);

  // --- Case 1: success ---
  try {
    const res = await socket.timeout(3000).emitWithAck("processOrder", {
      itemId: "SKU-42",
      qty: 2,
    });
    if (res.ok) {
      console.log(`[client] SUCCESS — orderId: ${res.orderId}`);
    } else {
      console.log(`[client] APP ERROR — ${res.error}`);
    }
  } catch (err) {
    console.log(`[client] TIMEOUT — server did not ack: ${err.message}`);
  }

  // --- Case 2: server-signaled error ---
  try {
    const res = await socket.timeout(3000).emitWithAck("processOrder", {
      // missing itemId
      qty: 1,
    });
    if (res.ok) {
      console.log(`[client] SUCCESS — orderId: ${res.orderId}`);
    } else {
      console.log(`[client] APP ERROR — ${res.error}`);
    }
  } catch (err) {
    console.log(`[client] TIMEOUT — server did not ack: ${err.message}`);
  }

  // --- Case 3: timeout (emit to an event with no handler) ---
  try {
    await socket.timeout(1000).emitWithAck("noHandler");
    console.log(`[client] SUCCESS (unexpected)`);
  } catch (err) {
    console.log(`[client] TIMEOUT (expected) — ${err.message}`);
  }

  socket.disconnect();
});
```

**4. Run it**

Open two terminals:

```bash
# Terminal 1
node server.js

# Terminal 2
node client.js
```

Expected output in the client terminal:
```
[client] connected as <id>
[client] SUCCESS — orderId: ORD-<timestamp>
[client] APP ERROR — itemId is required
[client] TIMEOUT (expected) — operation has timed out
```

**5. Verify you can distinguish all three branches.** If you see all three lines, you have proved the artifact. If Case 3 resolves instead of times out, you accidentally left a handler registered for `noHandler`.

---

## Produce the artifact

The deliverable is the three-branch ack handler above, running cleanly. Extend it with the following to deepen the proof:

**Measure actual round-trip time:**

```js
// In the client, wrap each emitWithAck call:
const t0 = Date.now();
try {
  const res = await socket.timeout(3000).emitWithAck("processOrder", { itemId: "SKU-99" });
  console.log(`[client] ack received in ${Date.now() - t0}ms`, res);
} catch (err) {
  console.log(`[client] timed out after ${Date.now() - t0}ms`);
}
```

You should observe the server's artificial 200ms delay reflected in the round-trip time. This makes the semantics tangible: the timer starts when you call `emitWithAck` and stops when the server calls `callback(...)`.

**Stress-test the timeout boundary:**

Change the server's simulated delay:

```js
// server: make it slow enough to hit the 3s timeout
await new Promise((r) => setTimeout(r, 3500));
```

Re-run. The client should now fall into the `TIMEOUT` branch for Case 1 even though the server eventually ran and called the callback. This demonstrates the asymmetry: the server's callback still executes (you will see the log line), but the client's ack window has already closed. The server "succeeded" while the client experienced a failure. This is the gap that delivery semantics rungs will address.

---

## Pitfalls

**Forgetting to call the callback on the server**

If your server-side handler receives a `callback` argument but never calls it (say, because an early-return path exits without calling it), the sender waits until the timeout — or forever if there is no timeout. The symptom is a client that hangs on an emit and eventually either times out or becomes wedged.

Fix: any code path that handles an acked event must call the callback exactly once. Structure server handlers as: validate first, then process, then call callback in every branch — including error branches and early returns.

```js
// BAD — missing callback call on the validation failure path
socket.on("doWork", (payload, callback) => {
  if (!payload.id) return; // callback is never called
  callback({ ok: true });
});

// GOOD
socket.on("doWork", (payload, callback) => {
  if (!payload.id) return callback({ ok: false, error: "id required" });
  callback({ ok: true });
});
```

**Using `emitWithAck` without a timeout**

```js
// Hangs forever if the server never calls back
const res = await socket.emitWithAck("doWork", payload);
```

This is almost always wrong in production code. A server restart, a handler that forgets to call back, or a temporary connection blip will leave this promise pending forever. Always pair `emitWithAck` with `.timeout(ms)`.

**Conflating transport timeout with server error**

A `catch` on a timed-out `emitWithAck` means "the ack did not arrive in time." It does not mean the server threw an error, and it does not mean the server did not process the request. The server may have processed it successfully and the ack simply got lost. Treating a timeout as a definitive failure leads to silent data loss; treating it as a definitive success leads to silent duplication. The correct posture is "unknown — consult durable state or retry with an idempotency key."

**Passing the callback in the wrong position**

Socket.IO recognizes the ack callback as the last argument. If you accidentally pass it before the payload, it will be serialized as part of the data (functions serialize to `undefined` in JSON) and no ack will be set up.

```js
// BAD — callback is not last
socket.emit("doWork", callback, payload);

// GOOD
socket.emit("doWork", payload, callback);
// OR
socket.timeout(5000).emitWithAck("doWork", payload);
```

**Emitting to yourself with `socket.emit` when you meant to broadcast**

Inside a server-side event handler, `socket.emit` sends only to the socket that triggered the handler. To send to everyone else use `socket.broadcast.emit`. To send to everyone including the sender use `io.emit`. This distinction is obvious once named, but causes confusion when the developer expects a message to propagate and it only loops back to the sender.

**Using reserved event names**

`connect`, `disconnect`, `connect_error`, `disconnecting`, `newListener`, `removeListener` are reserved. Emitting them produces undefined behavior — sometimes silent collision, sometimes unexpected listener triggering. Pick descriptive application-domain names instead: `"orderPlaced"`, `"userJoined"`, `"chatMessage"`.

**Not handling the `connect_error` event**

If your client has no `connect_error` listener, connection failures are silent from the application's perspective. Always add one during development:

```js
socket.on("connect_error", (err) => {
  console.error("[client] connection error:", err.message);
});
```

---

## Terms used

- **Named event** — A string-keyed signal carried over a Socket.IO connection. The sender uses `socket.emit("eventName", ...args)` and receivers register handlers with `socket.on("eventName", handler)`. Multiple distinct events can flow over a single connection simultaneously.

- **Payload** — The arguments passed after the event name in `emit`. Can be any JSON-serializable value, plus Buffers/ArrayBuffers for binary data. Automatically serialized on send and deserialized on receive.

- **Fire-and-forget** — Emitting an event without an acknowledgement callback. The sender has no confirmation the event was received or handled.

- **Acknowledgement (ack)** — A callback passed as the final argument to `emit`. Socket.IO detects it, wires it across the connection, and invokes it on the sender's side when the receiver calls it. Represents "the handler ran and replied" — not "the work was durably committed."

- **`socket.timeout(ms)`** — A chainable modifier (available since Socket.IO v4.4.0) that arms a timer for the next emit. If the ack callback is not called within `ms` milliseconds, Socket.IO injects a timeout Error as the first callback argument.

- **`emitWithAck(eventName, ...args)`** — A promise-based wrapper around ack-enabled emit (available since Socket.IO v4.6.0). Returns a Promise that resolves with the ack payload or rejects (with an Error) on timeout. Syntactic sugar over callback-style acks.

- **Transport timeout** — The failure mode where the ack timer elapses before the server calls back. Distinct from a server-signaled error. Means the outcome is unknown from the client's perspective.

- **Server-signaled error** — An application-level error the server communicates by calling the ack callback with an error payload. Structuring this is a convention, not a Socket.IO feature.

- **`socket.emit` vs `io.emit` vs `socket.broadcast.emit`** — Targeting a single connected client versus all clients versus all clients except the sender, respectively.

- **Reserved event names** — Built-in Socket.IO events (`connect`, `disconnect`, `connect_error`, etc.) that you cannot use as application event names without colliding with the library's own behavior.

---

## Going deeper

**Read next in the official docs:**
- [Emitting events](https://socket.io/docs/v4/emitting-events/) — covers the full `emit` API including binary payloads and volatile events.
- [Emit cheatsheet](https://socket.io/docs/v4/emit-cheatsheet/) — a single-page reference for every targeting modifier.

**Experiment:**
- Replace the callback-style ack with `emitWithAck` and back again. Confirm they behave identically. Understand that `emitWithAck` is sugar, not a different transport mechanism.
- Add a second simultaneous `emitWithAck` call without `await`-ing the first. Observe that both proceed concurrently over the same connection — named events do not block each other.
- Try emitting a large payload (several kilobytes). Observe that serialization is transparent.

**The seed planted here that rung 9 will pay off:**  
You have now seen that an ack confirms the handler ran and replied. You have also seen — in the timeout-boundary exercise — that the server can "succeed" at the same moment the client "times out." These two facts together define the core problem of delivery semantics: at-most-once, at-least-once, and exactly-once are meaningfully different guarantees, and Socket.IO out of the box gives you only the weakest one. Rung 9 builds the missing pieces on top.

**Next rung — Rooms, Namespaces, and Broadcasting:**  
The event model you just learned works for one socket talking to one endpoint. As soon as you need to route events to groups of clients — a chat room, a game lobby, a live dashboard shared by a team — you need rooms and namespaces. Rung 3 covers how Socket.IO routes events to subsets of clients without requiring you to maintain socket lists by hand, and introduces the detail that will matter most when you reach the scaling rungs: rooms are in-memory state, scoped to a single server process.
