# Transferables, MessageChannel, and Zero-Copy Handoff
> **Move the bytes, don't copy them**: defeat the serialization toll for binary data by transferring ownership, and wire direct worker-to-worker pipes with MessageChannel.

**Tier:** Intermediate  ·  **Lesson handle:** Re-run the L04 large-payload benchmark using a transferred `ArrayBuffer` instead of a cloned one; observe near-constant transfer time and a now-detached (zero `byteLength`) sender buffer; then wire two workers together with a `MessageChannel`.

---

## Intuition

In L04 you measured the serialization toll: a 64 MB `ArrayBuffer` might cost hundreds of milliseconds to clone across the worker boundary, because structured clone has to read every byte from one heap and write it to another. That's identical in cost to a `memcpy`— and it happens twice (main → worker on the way in, worker → main on the way out).

The transferable mechanism replaces that copy with something closer to handing someone a car key.

When you hand someone a car key, you don't fabricate a second identical car — you pass ownership of the one that already exists. The person who gave you the key can no longer drive the car; they have relinquished it. That is precisely what `postMessage(data, [transferList])` does when `data` contains an `ArrayBuffer` listed in the transfer list: the browser re-points the internal memory reference from the sender's heap to the receiver's heap without touching a single data byte. The time cost is proportional to the number of *objects* being transferred, not their size. Transferring a 256 MB buffer takes roughly the same wall-clock time as transferring a 1 KB buffer.

The price is real: after the transfer, the sender's `ArrayBuffer` is **detached** — its `byteLength` is `0`, its `detached` getter returns `true`, and any attempt to read or write through it throws a `TypeError`. You have given away the car. If you want your data back, the receiver must transfer it back.

`MessageChannel` is a complementary concept. The main thread is normally the hub through which all worker communication passes: main → worker A → main → worker B is the default topology. A `MessageChannel` lets you short-circuit that: you hand one port to worker A and the other to worker B, and thereafter A and B talk directly — the main thread is not in the loop and pays no dispatch cost. `MessagePort` is itself a transferable object, so it can be moved to any context.

---

## What's actually happening

### The transfer list

`postMessage` has always accepted two arguments. Almost everyone uses only the first:

```js
worker.postMessage(payload);
```

The second argument is the **transfer list** — an array of transferable objects that appear somewhere inside `payload`:

```js
worker.postMessage(payload, [transferable1, transferable2]);
```

When the structured clone algorithm runs, it checks each object in the message against the transfer list. Objects in the list are *transferred* rather than cloned. Objects not in the list are cloned as normal.

You can mix: a message envelope can carry metadata (cloned) and a binary buffer (transferred) in the same call.

### Ownership semantics

Transfer is an ownership handoff. The specification says the source buffer is **detached** (the older informal term was "neutered") immediately after the `postMessage` call returns — before the event loop has had a chance to deliver the message to the receiver. This means:

```js
const buf = new ArrayBuffer(1024 * 1024 * 64); // 64 MB
worker.postMessage({ buffer: buf }, [buf]);

console.log(buf.byteLength);   // 0 — already detached
console.log(buf.detached);     // true (ES2024 property, universally supported as of 2024)
```

The memory itself was not freed. The receiving worker now holds it. If the worker transfers it back, the main thread gets a live buffer again — but it is a logically different `ArrayBuffer` object pointing at the same memory.

### What is transferable?

As of mid-2026 the transferable types include (check MDN for the current authoritative list and per-browser support notes):

| Object | Notes |
|---|---|
| `ArrayBuffer` | The foundational case; reliably supported everywhere |
| `MessagePort` | Transfers a channel endpoint to any context |
| `ImageBitmap` | Decoded image data without a DOM reference |
| `OffscreenCanvas` | Canvas rendering context detached from the DOM |
| `ReadableStream`, `WritableStream`, `TransformStream` | Streams API; Safari support is partial — verify before shipping |
| `AudioData`, `VideoFrame` | WebCodecs types; limited to Chrome/Edge as of writing |
| `RTCDataChannel`, `WebTransport*` | Network streams |
| `MIDIAccess` | Web MIDI |

**`ArrayBuffer` is the only type guaranteed to transfer reliably across all major runtimes including Node.js, Deno, and Bun.** For production cross-runtime code, lean on `ArrayBuffer` and `MessagePort`.

`SharedArrayBuffer` is *not* a transferable — it cannot be transferred because transfer implies exclusive ownership, and `SharedArrayBuffer` is designed for shared access. It has its own mechanism (L09).

`DataView` and typed arrays (`Uint8Array`, `Float32Array`, etc.) are *not themselves* transferable. They are views over an `ArrayBuffer`. To transfer a typed array's data, you transfer its underlying `buffer`:

```js
const floats = new Float32Array(1_000_000);
// fill floats...
worker.postMessage({ data: floats }, [floats.buffer]);
// floats.buffer is now detached; floats.length is 0
```

### ES2024: `ArrayBuffer.prototype.transfer()`

ES2024 added `ArrayBuffer.prototype.transfer()` and `.transferToFixedLength()` as in-process ownership transfer (no worker involved). This lets you detach a buffer from one `ArrayBuffer` instance and get a fresh live instance pointing at the same memory — useful for sealing buffers before handing them to untrusted code, or converting a resizable buffer to a fixed-length one. Check current browser support before relying on this.

### MessageChannel

```js
const channel = new MessageChannel();
// channel.port1 — keep this
// channel.port2 — transfer this
```

`MessageChannel()` creates a pair of entangled `MessagePort`s. Anything posted to `port1` arrives at `port2` and vice versa. Ports are dormant until you call `port.start()` or attach an `onmessage` handler (attaching `onmessage` implicitly starts the port).

Because `MessagePort` is transferable, you can move a port into any worker:

```js
worker.postMessage({ port: channel.port2 }, [channel.port2]);
```

Once transferred, `channel.port2` on the main thread is detached (it is a `MessagePort`; the same ownership rules apply). The worker now owns it.

**Direct worker-to-worker communication:**

```js
// main.js
const channel = new MessageChannel();
workerA.postMessage({ workerBPort: channel.port1 }, [channel.port1]);
workerB.postMessage({ workerAPort: channel.port2 }, [channel.port2]);

// workerA.js
self.onmessage = (e) => {
  const port = e.data.workerBPort;
  port.onmessage = (e) => { /* messages from B */ };
  port.postMessage('hello from A');
};

// workerB.js
self.onmessage = (e) => {
  const port = e.data.workerAPort;
  port.onmessage = (e) => { /* messages from A */ };
  port.postMessage('hello from B');
};
```

After the ports are delivered, worker A and worker B exchange messages directly. The main thread is not involved and pays zero dispatch cost per message.

```mermaid
sequenceDiagram
    participant Main as Main thread
    participant A as Worker A
    participant B as Worker B

    Main->>Main: const channel = new MessageChannel()
    Main->>A: postMessage(port1, [port1])
    Main->>B: postMessage(port2, [port2])
    Note over Main: Main thread is out of the loop from here on
    A->>B: port.postMessage(data) — direct
    B->>A: port.postMessage(reply) — direct
```

*Once both ports are transferred, A and B talk directly; the main thread never sees the traffic.*

---

## The workflow (copy this)

**Goal:** Run the L04 benchmark twice — once with clone, once with transfer — and observe the timing difference and the detachment side-effect. Then wire two workers with a `MessageChannel`.

### Step 1 — Build the benchmark page

```html
<!-- index.html -->
<!DOCTYPE html>
<html>
<head><title>L05 Transferables</title></head>
<body>
  <button id="clone-btn">Benchmark: Clone 64 MB</button>
  <button id="transfer-btn">Benchmark: Transfer 64 MB</button>
  <button id="channel-btn">Wire two workers via MessageChannel</button>
  <pre id="log"></pre>
  <script src="main.js" type="module"></script>
</body>
</html>
```

### Step 2 — Write the echo worker

This worker receives a buffer, does trivial work, and sends it back. It handles both clone-style (where it gets a copy) and transfer-style (where it gets ownership).

```js
// echo-worker.js
self.onmessage = (e) => {
  const { buffer, transfer } = e.data;
  // Simulate a small amount of work
  const view = new Uint8Array(buffer);
  view[0] = 0xFF; // touch a byte to prove we have access

  if (transfer) {
    // Send back via transfer — worker relinquishes the buffer
    self.postMessage({ buffer, roundtrip: true }, [buffer]);
  } else {
    // Send back via clone — buffer is copied
    self.postMessage({ buffer, roundtrip: true });
  }
};
```

### Step 3 — Write two pipeline workers for the MessageChannel demo

```js
// worker-a.js  — receives a port connected to worker B
self.onmessage = (e) => {
  const port = e.data.portToB;
  port.onmessage = (ev) => {
    self.postMessage({ fromB: ev.data }); // relay result to main
  };
  // Kick off: send a buffer directly to B
  const buf = new ArrayBuffer(4);
  new Uint32Array(buf)[0] = 42;
  port.postMessage({ buf }, [buf]);
};

// worker-b.js  — receives a port connected to worker A
self.onmessage = (e) => {
  const port = e.data.portToA;
  port.onmessage = (ev) => {
    const incoming = new Uint32Array(ev.data.buf)[0];
    port.postMessage(`B received value: ${incoming}`);
  };
  port.start();
};
```

### Step 4 — Write main.js

```js
// main.js
const log = document.getElementById('log');
const print = (msg) => { log.textContent += msg + '\n'; };

// ── Clone benchmark ──────────────────────────────────────────────
document.getElementById('clone-btn').addEventListener('click', () => {
  const worker = new Worker('echo-worker.js');
  const SIZE = 64 * 1024 * 1024; // 64 MB
  const buf = new ArrayBuffer(SIZE);
  new Uint8Array(buf).fill(1);   // fill so the clone actually touches memory

  worker.onmessage = (e) => {
    const elapsed = performance.now() - t0;
    print(`[Clone]    round-trip ${SIZE / 1e6} MB → ${elapsed.toFixed(1)} ms`);
    print(`[Clone]    sender byteLength after send: ${buf.byteLength} (still ${buf.byteLength} — copy was made)`);
    worker.terminate();
  };

  const t0 = performance.now();
  worker.postMessage({ buffer: buf, transfer: false });
  // buf still usable here — a clone was posted
  print(`[Clone]    byteLength immediately after postMessage: ${buf.byteLength}`);
});

// ── Transfer benchmark ───────────────────────────────────────────
document.getElementById('transfer-btn').addEventListener('click', () => {
  const worker = new Worker('echo-worker.js');
  const SIZE = 64 * 1024 * 1024; // 64 MB
  const buf = new ArrayBuffer(SIZE);
  new Uint8Array(buf).fill(1);

  worker.onmessage = (e) => {
    const elapsed = performance.now() - t0;
    const returned = e.data.buffer;
    print(`[Transfer] round-trip ${SIZE / 1e6} MB → ${elapsed.toFixed(1)} ms`);
    print(`[Transfer] returned buffer byteLength: ${returned.byteLength}`);
    worker.terminate();
  };

  const t0 = performance.now();
  worker.postMessage({ buffer: buf, transfer: true }, [buf]);

  // Detachment is synchronous — happens before we reach this line
  print(`[Transfer] sender byteLength immediately after postMessage: ${buf.byteLength}`);
  print(`[Transfer] buf.detached: ${buf.detached}`);
});

// ── MessageChannel demo ──────────────────────────────────────────
document.getElementById('channel-btn').addEventListener('click', () => {
  const workerA = new Worker('worker-a.js');
  const workerB = new Worker('worker-b.js');
  const channel = new MessageChannel();

  workerA.onmessage = (e) => {
    print(`[Channel] main received relay from A: "${e.data.fromB}"`);
    workerA.terminate();
    workerB.terminate();
  };

  // Transfer each port into its respective worker
  workerA.postMessage({ portToB: channel.port1 }, [channel.port1]);
  workerB.postMessage({ portToA: channel.port2 }, [channel.port2]);

  print(`[Channel] ports transferred; A and B are now talking directly`);
});
```

### Step 5 — Serve and observe

Serve from a local HTTP server (e.g., `npx serve .` or `python -m http.server 8080`) and open the console. Click each button and read the log:

- **Clone button**: you should see a multi-hundred-millisecond round-trip and the sender buffer still has its original `byteLength`.
- **Transfer button**: you should see a dramatically lower round-trip time (typically single-digit or low double-digit milliseconds even for 64 MB, varying by machine), `byteLength` of 0 on the sender immediately after `postMessage`, and `buf.detached === true`.
- **Channel button**: worker A and worker B exchange a message directly; main thread receives only the relay.

The exact millisecond figures depend heavily on your machine, browser, and what else is running — the point is the *shape* of the curve, not the absolute number.

---

## Produce the artifact

Fill in this decision template and keep it as your notes for this rung. Copy it verbatim and fill the blanks with your actual observed values.

```
L05 Proof Artifact
==================

Environment: [browser + version, OS]

── Clone benchmark (64 MB round-trip) ──
  Observed round-trip time:   ___ ms
  Sender byteLength after send: ___  (expected: 67108864)
  Data survived round-trip:   yes / no

── Transfer benchmark (64 MB round-trip) ──
  Observed round-trip time:   ___ ms
  Sender byteLength after send: ___  (expected: 0)
  buf.detached value:         ___ (expected: true)
  Returned buffer byteLength: ___  (expected: 67108864)

── Transfer vs Clone speedup ──
  Clone time / Transfer time = ___× faster

── MessageChannel ──
  Did main thread receive the relay from A? yes / no
  Value B reported receiving:   ___  (expected: 42)

── Key insight I can state in one sentence ──
  [Write it here]
```

---

## Pitfalls

**Forgetting to include the buffer in the transfer list**

```js
// WRONG — buffer is cloned, not transferred
worker.postMessage({ buffer: buf });

// RIGHT — buffer is transferred
worker.postMessage({ buffer: buf }, [buf]);
```

If you omit the transfer list, structured clone copies the buffer. No error is thrown. The bug is invisible unless you check `buf.byteLength` afterward. The performance test will show clone-like times.

---

**Listing an object in the transfer list that isn't in the message**

This throws a `DataCloneError` in some browsers and silently no-ops in others. Always make sure every item in the transfer list actually appears somewhere in the message payload.

---

**Using the buffer after transferring it**

```js
worker.postMessage({ buffer: buf }, [buf]);
const view = new Uint8Array(buf); // buf.byteLength is 0
view[0]; // 0 — or TypeError depending on browser
```

The view is over a zero-length buffer. No exception is thrown on construction, but reads return 0 and writes are silently dropped. The spec says accessing a detached `ArrayBuffer` is not an error for typed array views, but the data is gone. Always null-check or test `buf.detached` before using a buffer you may have transferred.

---

**Transferring a typed array instead of its `.buffer`**

`Float32Array`, `Uint8Array`, etc. are views, not transferable objects. Listing them in the transfer list throws a `TypeError`:

```js
const floats = new Float32Array(1000);
// WRONG
worker.postMessage(floats, [floats]);  // TypeError

// RIGHT
worker.postMessage(floats, [floats.buffer]);
// After this, floats.buffer.byteLength === 0, floats.length === 0
```

---

**Forgetting `port.start()` on a transferred MessagePort**

A `MessagePort` only delivers messages after it is "started". Assigning an `onmessage` handler starts it implicitly. But if you use `addEventListener('message', ...)` instead, you must call `port.start()` manually, or messages queue silently forever:

```js
// onmessage style — starts automatically
port.onmessage = (e) => { ... };

// addEventListener style — must start manually
port.addEventListener('message', (e) => { ... });
port.start(); // without this, messages sit in the queue
```

---

**Expecting transfer to be faster for small buffers**

Transfer overhead is roughly constant — it involves bookkeeping work in the browser's internal threading machinery. For very small payloads (a few kilobytes or less), clone can be faster than transfer because the clone path is highly optimized and avoids the ownership-transfer bookkeeping. Transfer wins decisively as buffer size grows. This is L06's territory — the judgment rung — but plant the seed here.

---

**Trying to transfer a SharedArrayBuffer**

`SharedArrayBuffer` cannot be transferred. Transfer implies exclusive ownership; `SharedArrayBuffer` is designed for shared access. Attempting to transfer one throws a `DataCloneError`. To pass a `SharedArrayBuffer` to a worker you simply include it in the message without a transfer list — the *reference* is cloned, not the data. This requires cross-origin isolation headers (COOP + COEP), which is the subject of L09.

---

**Transferring a port and then using the original**

```js
const ch = new MessageChannel();
worker.postMessage({ p: ch.port2 }, [ch.port2]);
ch.port2.postMessage('hello'); // TypeError or silent — port2 is detached
```

Once you transfer a `MessagePort`, the original handle in the sender's context is detached. Use `ch.port1` on the main thread after you have transferred `ch.port2`.

---

**Safari's partial transferable support**

As of the time of writing, Safari does not support transferring `ReadableStream`, `WritableStream`, or `TransformStream`. `OffscreenCanvas` is also not supported on Safari. If your target audience includes Safari users, either feature-detect these types or keep streaming work on the main thread. `ArrayBuffer` and `MessagePort` are safe universally.

---

## Terms used

- **Transfer list** — The second argument to `postMessage(data, transferList)`: an array of transferable objects that should be moved (not copied) to the receiver.

- **Transferable object** — An object that supports transfer-of-ownership semantics via the structured clone algorithm. The sender's handle is detached after transfer. Current examples include `ArrayBuffer`, `MessagePort`, `ImageBitmap`, `OffscreenCanvas`, and several stream types.

- **Detached (neutered)** — The state of a transferable object after it has been transferred away. A detached `ArrayBuffer` has `byteLength === 0` and `detached === true`; operations on it that require live memory throw `TypeError`.

- **`ArrayBuffer.prototype.detached`** — ES2024 getter; returns `true` if the buffer has been transferred or explicitly detached. Universally supported as of 2024.

- **`ArrayBuffer.prototype.transfer()`** — ES2024 method that transfers an `ArrayBuffer` to a new `ArrayBuffer` in-process (no worker needed), detaching the original. Useful for ownership-sealing patterns.

- **Zero-copy** — A transfer where no bytes are physically copied between memory regions; instead, only the pointer/ownership metadata is updated. Transfer time is O(1) in buffer size rather than O(n).

- **`MessageChannel`** — A factory for a pair of entangled `MessagePort` objects (`port1` and `port2`). Anything posted to one port arrives at the other.

- **`MessagePort`** — One endpoint of a `MessageChannel`. Transferable. Can be moved into any worker context to establish a direct communication pipe independent of the main thread hub.

- **`port.start()`** — Method that must be called (or that `onmessage` calls implicitly) before a `MessagePort` delivers queued messages. Forgetting this when using `addEventListener` is a common silent bug.

- **Structured clone** — The browser's serialization algorithm for `postMessage`. Used for objects not in the transfer list. O(n) in data size; the "toll" measured in L04.

- **Ownership handoff** — The conceptual model for transfer: only one context can own a transferred resource at a time. This is the invariant that makes zero-copy safe across threads.

---

## Going deeper

**What to read and practice next:**

- MDN: [Transferable objects](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API/Transferable_objects) — the canonical list with per-browser compat tables; re-check whenever targeting Safari or non-Chrome browsers.
- MDN: [MessagePort](https://developer.mozilla.org/en-US/docs/Web/API/MessagePort) — pay attention to the `start()` / `close()` lifecycle, and the `messageerror` event for deserialization failures.
- MDN: [ArrayBuffer.prototype.transfer()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/ArrayBuffer/transfer) — in-process transfer and the resizable/fixed-length distinction.
- Experiment: build a pipeline where main → worker A (transfer) → worker B (transfer) → main, so a single buffer traverses three contexts without ever being copied. Observe total round-trip time vs. the clone baseline.
- Experiment: try transferring a `MessagePort` into a `SharedWorker` and confirm messages arrive from multiple tabs. This sets up the topology work in L10.

**Bridge to L06 — "When Offloading Helps vs. Hurts":**

You now have the full toolbox for moving data efficiently across the worker boundary. The next question is whether the move is worth it at all. L06 builds a quantitative rubric: given a task's compute time and the serialization/transfer overhead, when does a worker win, and when does it lose to simple main-thread chunking? The answer will surprise you for small tasks — and explain why most real offloading bugs are not in the transfer code but in the decision to offload in the first place.
