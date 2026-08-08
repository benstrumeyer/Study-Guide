# Shared Memory: SharedArrayBuffer, Atomics, and Cross-Origin Isolation
> **True parallelism, real consequences**: threads that share the same bytes instead of copying them — but only if you earn it with the right security headers, and only if you defend every shared access with atomic operations.

**Tier:** Expert  ·  **Lesson handle:** Stand up a cross-origin-isolated page (correct COOP/COEP headers, verified via `self.crossOriginIsolated === true`), share a `SharedArrayBuffer` with a worker, coordinate access using `Atomics` including a `wait`/`notify` handshake, and write up the concurrency hazard you had to defend against.

---

## Intuition

Every lesson up to this point has used message passing: one context copies data into a message, sends it across a channel, and the other context gets its own private copy. That model is safe almost by construction — there is no shared state, so there is no shared state to corrupt.

Now picture two people editing the same Google Doc at the same time. There is one document, not two copies. Both cursors move in the same buffer. That is enormously efficient for high-frequency coordination — every keystroke the first person types is instantly visible to the second — but it also means both people can try to edit the same word simultaneously, and without some coordination mechanism (the operational transform layer Google Doc runs) the result is garbage.

`SharedArrayBuffer` is that shared Google Doc for JavaScript threads. You allocate one region of raw bytes and hand a reference to that same region to a worker. Both the main thread and the worker literally read and write the same memory addresses. No copy on send. No copy on receive. The bytes you write in one thread are the bytes the other thread reads — with no intermediary.

That power comes at two prices.

The first is security. Shared memory combined with a high-resolution timer is a Spectre-class side-channel attack vector: a malicious cross-origin iframe can use a worker to race-condition its way into reading memory across an origin boundary. Browsers responded by disabling `SharedArrayBuffer` entirely in 2018. They re-enabled it, but only for pages that prove they have opted into a strict cross-origin isolation regime via specific HTTP headers. If you don't send those headers, `SharedArrayBuffer` construction throws, full stop.

The second price is correctness. The moment two threads can write to the same address, you have data races. A race condition at the byte level does not give you a wrong JavaScript value — it can give you a *torn* read, a value that was never written by any thread, composed of bytes from two different in-progress writes. The `Atomics` API is your entire defense: every shared access that matters must go through it.

Think of `Atomics` as the lock/unlock discipline your colleagues drilled into you for any shared mutable state in a multithreaded system. You cannot skip it and hope for the best.

---

## What's actually happening

### Why SharedArrayBuffer was disabled and what brought it back

In January 2018, Google Project Zero published the Spectre and Meltdown vulnerabilities. Spectre's key ingredient is a *timer* plus *speculative execution*: an attacker measures how long a cache line takes to load, which leaks information about what data the CPU fetched speculatively. `SharedArrayBuffer` made a near-perfect high-resolution timer: a worker increments a counter in a tight loop; the main thread reads that counter to measure elapsed time with sub-millisecond precision, bypassing `performance.now()`'s deliberate jitter.

Browsers pulled `SharedArrayBuffer` from all origins immediately.

The solution was *cross-origin isolation*: a browser-enforced sandbox in which your page's browsing context group is guaranteed to contain only same-origin documents you trust. If everything in the group is yours, a malicious iframe cannot be in the same group, so there is no cross-origin memory to exfiltrate. Two HTTP response headers create this sandbox:

**`Cross-Origin-Opener-Policy: same-origin`** (COOP)  
Tells the browser to put this document in its own top-level browsing context group, severing `window.opener` links to any cross-origin opener or popup. Any cross-origin window that tries to open yours — or that yours tries to open — lands in a separate group where it cannot reach your `window` object.

**`Cross-Origin-Embedder-Policy: require-corp`** (COEP)  
Tells the browser to block any subresource that has not explicitly opted in to being embedded by a cross-origin document. A subresource opts in via `Cross-Origin-Resource-Policy: cross-origin` (CORP) or CORS. Without that opt-in, the browser refuses to load the resource — your page cannot become a side-channel aggregator for cross-origin resources it wasn't supposed to see.

An alternative COEP value, **`credentialless`**, relaxes the subresource requirement differently: cross-origin no-cors requests are allowed but are sent without cookies and ignore the response's cookies. This makes it easier to embed third-party images and media that will never add CORP headers, at the cost of losing credentialed access to those resources.

Once both headers are set correctly, `self.crossOriginIsolated` returns `true` in both the window and worker global scopes. `SharedArrayBuffer` construction is re-enabled. `performance.now()` precision is also restored.

### The SharedArrayBuffer object model

`SharedArrayBuffer` is a fixed-size raw binary buffer, identical in shape to `ArrayBuffer` except:

- It cannot be transferred (you cannot move ownership via `transfer:` in `postMessage` — it has no owner to transfer).
- It *can* be sent via `postMessage` without being consumed. Both sender and receiver end up with a reference to the *same* underlying memory region.
- Multiple typed array views (`Int32Array`, `Uint8Array`, etc.) can be layered over it simultaneously, from different threads.

```js
// main.js
const sab = new SharedArrayBuffer(4096); // 4 KB of shared bytes
const view = new Int32Array(sab);

worker.postMessage({ sab }); // worker receives a reference to the same memory
```

The worker receives the same `SharedArrayBuffer` — not a copy:

```js
// worker.js
self.onmessage = ({ data: { sab } }) => {
  const view = new Int32Array(sab);
  view[0] = 42; // main thread will see 42 at index 0
};
```

### The Atomics API

Plain typed-array reads and writes are *not* atomic. On a modern CPU, a 64-bit write may be decomposed into two 32-bit bus transactions. If another thread reads between them, it sees a half-written value — a *torn read*. Even 32-bit writes, while atomic on x86 for aligned addresses, carry no formal guarantee in the JavaScript memory model unless you use `Atomics`.

`Atomics` provides:

| Method | What it does |
|---|---|
| `Atomics.load(view, index)` | Read the value at `index` with acquire semantics — all prior writes in any thread that released before this load are visible. |
| `Atomics.store(view, index, value)` | Write `value` at `index` with release semantics. |
| `Atomics.add(view, index, value)` | Atomically read–modify–write: add `value`, return old value. |
| `Atomics.sub`, `.and`, `.or`, `.xor` | Same pattern for other arithmetic/bitwise operations. |
| `Atomics.compareExchange(view, index, expected, replacement)` | CAS: if current value equals `expected`, write `replacement`; return old value. The foundation of lock-free algorithms. |
| `Atomics.exchange(view, index, value)` | Unconditionally write `value`, return old value. |
| `Atomics.wait(view, index, value[, timeout])` | *Block the calling thread* until `view[index]` is no longer `value`, or until `timeout` ms elapse. Returns `"ok"`, `"not-equal"`, or `"timed-out"`. **Cannot be called on the main thread** — blocking the main thread is forbidden by the browser. |
| `Atomics.waitAsync(view, index, value[, timeout])` | Non-blocking version of `wait`. Returns a `Promise`. Can be called on the main thread. Became broadly available across all major browsers in late 2025. |
| `Atomics.notify(view, index, count)` | Wake up to `count` threads blocked in `Atomics.wait` or `Atomics.waitAsync` on `view[index]`. Returns the number of threads woken. |

`Atomics.wait`/`notify` are modeled directly on Linux futexes ("fast user-space mutexes"). The idiom: producer writes data, then calls `notify`; consumer calls `wait`, wakes up, reads data. This is the coordination primitive that makes shared-memory producer/consumer pipelines tractable without spinning.

```mermaid
sequenceDiagram
    participant Main as Main thread
    participant Worker as Worker

    Note over Worker: Atomics.wait(flags, 1, 0) — blocks while flags[1] === 0
    Main->>Main: Atomics.store(flags, 2, payload)
    Main->>Main: Atomics.store(flags, 1, 1)
    Main->>Worker: Atomics.notify(flags, 1, 1)
    Note over Worker: wakes, Atomics.load(flags, 2) reads payload
    Worker->>Worker: Atomics.store(flags, 3, answer)
    Worker->>Worker: Atomics.store(flags, 1, 2)
    Worker->>Main: Atomics.notify(flags, 1, 1)
```

*The data write always precedes the flag write on each side — the flag acts as a publish barrier, so notify never wakes a reader onto a stale payload.*

### The JavaScript memory model and ordering

JavaScript's memory model, specified in ECMAScript, is a *sequentially consistent for data-race-free (SC-DRF)* model. The guarantee: if your program has no data races (every shared access is guarded by `Atomics` operations), the execution appears sequentially consistent — you can reason about it as if all threads execute in some global interleaving order. The moment you introduce even one unsynchronized access, all bets are off and the spec gives no guarantees about what any thread observes.

The practical upshot: **you cannot mix Atomics and plain array access on the same index from multiple threads and expect coherent behavior.** Pick one discipline and stick to it. For any index that is genuinely shared between threads and written by at least one, always use `Atomics`.

### The CORP/CORS/embedding fallout

Cross-origin isolation is not free. Setting `COEP: require-corp` means every subresource your page loads — fonts, images, scripts, iframes, fetch calls — must include `Cross-Origin-Resource-Policy: cross-origin` (for no-cors resources) or CORS headers (for cors-mode resources). Third-party CDN resources that predate these headers will silently fail to load.

`COEP: credentialless` solves this for no-cors image/media loads at the cost of dropping cookies on those requests. It does not help for cross-origin iframes that need cookies, or for resources that legitimately require credentials.

The deployment checklist is real work: audit all subresources, negotiate CORP header additions with third parties, or migrate to credentialless + cookie-free CDN URLs.

---

## The workflow (copy this)

This procedure stands up a local cross-origin-isolated server, verifies the isolation flag, creates a `SharedArrayBuffer`, shares it with a worker, and demonstrates both atomic access and a wait/notify handshake.

### Prerequisites

Node.js (any recent LTS version). No other dependencies.

### Step 1 — Scaffold the project

```
shared-memory-demo/
  server.js
  public/
    index.html
    main.js
    worker.js
```

### Step 2 — Write the server with COOP/COEP headers

```js
// server.js
const http = require("http");
const fs   = require("fs");
const path = require("path");

const MIME = {
  ".html": "text/html",
  ".js":   "application/javascript",
};

http.createServer((req, res) => {
  // Cross-origin isolation headers — required for SharedArrayBuffer
  res.setHeader("Cross-Origin-Opener-Policy",   "same-origin");
  res.setHeader("Cross-Origin-Embedder-Policy",  "require-corp");

  const filePath = path.join(
    __dirname, "public",
    req.url === "/" ? "index.html" : req.url
  );

  fs.readFile(filePath, (err, data) => {
    if (err) { res.writeHead(404); res.end("Not found"); return; }
    const ext = path.extname(filePath);
    res.writeHead(200, { "Content-Type": MIME[ext] || "text/plain" });
    res.end(data);
  });
}).listen(3000, () => console.log("http://localhost:3000"));
```

### Step 3 — Write the HTML page

```html
<!-- public/index.html -->
<!DOCTYPE html>
<html lang="en">
<head><meta charset="utf-8"><title>SharedArrayBuffer Demo</title></head>
<body>
  <h1>SharedArrayBuffer + Atomics</h1>
  <p id="status">Checking isolation…</p>
  <button id="btn" disabled>Run handshake</button>
  <pre id="log"></pre>
  <script type="module" src="main.js"></script>
</body>
</html>
```

### Step 4 — Write the main thread script

```js
// public/main.js
const statusEl = document.getElementById("status");
const logEl    = document.getElementById("log");
const btn      = document.getElementById("btn");

function log(msg) { logEl.textContent += msg + "\n"; }

// 1. Verify cross-origin isolation
if (!self.crossOriginIsolated) {
  statusEl.textContent =
    "NOT cross-origin isolated — SharedArrayBuffer unavailable. " +
    "Check that the server sends COOP: same-origin and COEP: require-corp.";
  throw new Error("Not cross-origin isolated");
}

statusEl.textContent = "Cross-origin isolated ✓ (self.crossOriginIsolated === true)";
btn.disabled = false;

// Layout of the shared buffer:
//   index 0  — "ready" flag:  0 = worker not ready, 1 = worker ready
//   index 1  — "state" flag:  0 = idle, 1 = work requested, 2 = work done
//   index 2  — payload slot:  a number the worker will transform
//   index 3  — result  slot:  the worker's answer

const sab   = new SharedArrayBuffer(4 * Int32Array.BYTES_PER_ELEMENT);
const flags = new Int32Array(sab);

const worker = new Worker("worker.js");
worker.postMessage({ sab });

// Wait (async — main thread cannot block) for worker to signal it is ready
log("[main] SharedArrayBuffer created, worker started.");
log("[main] Waiting for worker ready signal…");

const readyWait = Atomics.waitAsync(flags, 0, 0); // wait while flags[0] === 0
readyWait.value.then((result) => {
  log(`[main] Worker ready signal received (Atomics.waitAsync resolved: "${result}")`);
  btn.disabled = false;
});

btn.addEventListener("click", () => {
  btn.disabled = true;
  log("\n[main] Requesting work: payload = 21");

  // Write payload then atomically set state = 1 (work requested)
  Atomics.store(flags, 2, 21);
  Atomics.store(flags, 1, 1);
  Atomics.notify(flags, 1, 1); // wake the worker

  // Wait asynchronously for state to become 2 (work done)
  Atomics.waitAsync(flags, 1, 1).value.then((result) => {
    const answer = Atomics.load(flags, 3);
    log(`[main] Work done (waitAsync: "${result}"). Result = ${answer}`);
    btn.disabled = false;
  });
});
```

### Step 5 — Write the worker script

```js
// public/worker.js
let flags; // Int32Array view over the SharedArrayBuffer

self.onmessage = ({ data: { sab } }) => {
  flags = new Int32Array(sab);

  // Signal the main thread that the worker is ready
  Atomics.store(flags, 0, 1);    // ready flag = 1
  Atomics.notify(flags, 0, 1);   // wake anyone waiting on index 0

  log("[worker] Ready. Waiting for work requests…");
  waitForWork();
};

function waitForWork() {
  // Block this worker thread until flags[1] changes from 0
  // (Atomics.wait is allowed here because we are in a worker, not the main thread)
  const result = Atomics.wait(flags, 1, 0); // block while flags[1] === 0
  if (result === "timed-out") { waitForWork(); return; }

  const state = Atomics.load(flags, 1);
  if (state === 1) {
    const payload = Atomics.load(flags, 2);
    log(`[worker] Received work: payload = ${payload}. Computing…`);

    // Simulate a non-trivial computation
    const answer = payload * 2;

    // Write result, then flip state to 2 (done)
    Atomics.store(flags, 3, answer);
    Atomics.store(flags, 1, 2);     // state = work done
    Atomics.notify(flags, 1, 1);    // wake the main thread

    log(`[worker] Done. Result = ${answer}. Waiting for next task…`);

    // Reset state flag and wait for the next request
    Atomics.store(flags, 1, 0);
    waitForWork();
  }
}

function log(msg) { self.postMessage({ type: "log", msg }); }
```

Add the log relay in `main.js`:

```js
worker.addEventListener("message", ({ data }) => {
  if (data.type === "log") log(data.msg);
});
```

### Step 6 — Run and verify

```
node server.js
# open http://localhost:3000 in a browser
```

Open DevTools → Console. You should see:

1. `self.crossOriginIsolated === true` (the status paragraph will confirm).
2. Worker logs its ready signal.
3. Click "Run handshake" — main thread writes the payload, notifies the worker; worker wakes, computes, notifies back; main thread reads the result.

Check the **Network** tab → select `index.html` → **Headers**. Confirm:

```
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Embedder-Policy: require-corp
```

If either header is absent, `self.crossOriginIsolated` is `false` and the script throws before reaching the worker.

---

## Produce the artifact

After running the handshake successfully, produce a written analysis covering these four questions. Paste it as a comment at the top of `main.js`.

```
/*
 * ARTIFACT: SharedArrayBuffer + Atomics handshake analysis
 *
 * 1. ISOLATION VERIFICATION
 *    Confirmed: self.crossOriginIsolated === [true/false]
 *    Headers observed: COOP=[...] COEP=[...]
 *    If false: what was the failure mode?
 *
 * 2. CONCURRENCY HAZARD IDENTIFIED
 *    Describe the race you had to defend against.
 *    Example: "Between Atomics.store(flags, 2, payload) and
 *    Atomics.store(flags, 1, 1), the worker could read flags[1] === 1
 *    before flags[2] is written, and load a stale payload. Defense:
 *    always write the data first, then write the coordination flag
 *    last, so the flag acts as a publish barrier."
 *
 * 3. WHY Atomics.wait IS BANNED ON THE MAIN THREAD
 *    Explain in one paragraph what would happen to the event loop
 *    if the browser allowed Atomics.wait on the main thread.
 *    How does Atomics.waitAsync solve this?
 *
 * 4. WHEN IS THIS WORTH IT?
 *    Name one workload where shared memory justifies this complexity.
 *    Name one workload where postMessage + structured clone is plainly better.
 */
```

Fill in every section with your actual observations from the running demo.

---

## Pitfalls

### Pitfall 1: headers set on HTML but not on scripts or workers

**Symptom:** `self.crossOriginIsolated === false` even though your HTML response has the right headers.

**Cause:** COOP/COEP must be present on the *document* response, not on subresources. But if you are serving from a CDN or a framework that handles static files differently, the HTML response might not carry the headers you set on the API layer. Conversely, some configurations set headers only on `.html` files and not on the page itself when accessed via `/`.

**Fix:** Verify with DevTools Network tab that the actual response for the document (`index.html` or the URL you navigate to) carries both headers. A middleware that sets headers only for `Content-Type: text/html` responses is often the right scope.

---

### Pitfall 2: SharedArrayBuffer transferred instead of shared

**Symptom:** After `postMessage({ sab }, [sab])`, writes in the worker are not visible on the main thread — and `sab.byteLength === 0` on the main thread.

**Cause:** You accidentally put `sab` in the transfer list. `ArrayBuffer` supports transfer (ownership moves); `SharedArrayBuffer` does *not* — it has no single owner to transfer. Most browsers will throw a `DataCloneError` if you try, but old code samples mix up the two.

**Fix:** Never include a `SharedArrayBuffer` in the transfer list. Pass it in the message body only: `postMessage({ sab })`, no second argument.

---

### Pitfall 3: plain array writes mixed with Atomics reads

**Symptom:** A flag value occasionally appears as 0 when you expected it to be 1, even though you can prove the write happened first in wall-clock time.

**Cause:** `flags[1] = 1` is a plain store with no memory ordering guarantee. The CPU or the JavaScript engine is permitted to reorder or delay it relative to other operations. The reading thread may observe an old cached value.

**Fix:** Exclusively use `Atomics.store` for any index that is read across threads, and `Atomics.load` for any index that is written across threads. Do not mix `Atomics` and plain indexed access on the same slot from different threads.

---

### Pitfall 4: notify before wait (lost wakeup)

**Symptom:** The worker calls `Atomics.notify` but the main thread is still stuck in `waitAsync`, never resolving.

**Cause:** The producer notified before the consumer reached `wait`. The notification is not queued — if no thread is currently blocked on that index, `notify` is a no-op. The consumer then parks and waits forever.

**Fix:** Design the protocol so the consumer reaches `wait` *before* the producer sends `notify`. The canonical approach: consumer enters `wait` with a specific expected value (e.g., `wait(flags, 1, 0)` — wait while the flag is 0); producer writes `1` then calls `notify`. Even if the producer writes `1` first, `wait` sees `flags[1] !== 0`, returns `"not-equal"` immediately, and proceeds — no lost wakeup.

---

### Pitfall 5: Atomics.wait on the main thread

**Symptom:** `TypeError: Atomics.wait cannot be called in this context` thrown in the browser console.

**Cause:** `Atomics.wait` is a *blocking* call. The browser prohibits blocking the main thread entirely, because doing so would freeze rendering, input handling, and every other event-loop callback.

**Fix:** On the main thread, always use `Atomics.waitAsync`, which returns a `Promise` that resolves when the condition is met. Inside a worker, either `wait` or `waitAsync` is fine; `wait` is simpler for sequential worker logic.

---

### Pitfall 6: COEP breaks third-party embeds

**Symptom:** After setting `COEP: require-corp`, images from a CDN, a Google Fonts stylesheet, or a third-party analytics script fail to load with a console error like `ERR_BLOCKED_BY_RESPONSE.NotSameOriginAfterDefaultedToSameOriginByCoep`.

**Cause:** Those resources do not send `Cross-Origin-Resource-Policy` headers. Under `require-corp`, they are blocked.

**Fix options:**
1. Ask the CDN to add `Cross-Origin-Resource-Policy: cross-origin` (works if they do it).
2. Switch to `COEP: credentialless` — no-cors loads are allowed without CORP, at the cost of stripped cookies.
3. Self-host the resource so it is same-origin and CORP is not required.
4. Proxy the resource through your own origin with CORP headers appended.

---

### Pitfall 7: Torn reads on 64-bit values

**Symptom:** A `BigInt64Array` or `Float64Array` slot occasionally returns a nonsensical value that was never written.

**Cause:** Some platforms do not guarantee 64-bit bus atomicity for plain reads/writes. Two separate 32-bit operations can be interrupted by a write from another thread.

**Fix:** For 64-bit slots shared across threads, always use `Atomics.load` / `Atomics.store`. These methods are defined to operate atomically for `Int32Array` and `BigInt64Array`. For `Float64Array`, convert through `BigInt64Array` using a shared-memory view, or store 32-bit floats instead.

---

## Terms used

- **`SharedArrayBuffer`** — A fixed-size raw byte buffer whose backing memory region can be referenced simultaneously by multiple JavaScript contexts (main thread, workers). Unlike `ArrayBuffer`, it cannot be transferred; it is shared by reference.

- **Cross-origin isolation** — A browser-enforced security state in which a document's browsing context group contains only same-origin documents. Gated by `COOP: same-origin` + `COEP: require-corp` (or `credentialless`). Required for `SharedArrayBuffer` and high-resolution `performance.now()`.

- **`Cross-Origin-Opener-Policy` (COOP)** — HTTP response header that controls whether a document shares a browsing context group with cross-origin openers or popups. `same-origin` enforces strict isolation.

- **`Cross-Origin-Embedder-Policy` (COEP)** — HTTP response header controlling which cross-origin subresources may be embedded. `require-corp` blocks any subresource without explicit CORP or CORS opt-in. `credentialless` allows no-cors loads but strips cookies.

- **`Cross-Origin-Resource-Policy` (CORP)** — HTTP response header on a *resource* that permits cross-origin embedding. `cross-origin` allows any origin to embed it; required for subresources under `COEP: require-corp`.

- **`self.crossOriginIsolated`** — Boolean property available in both `Window` and `WorkerGlobalScope`. Returns `true` when the current context is cross-origin isolated. The canonical runtime check before constructing a `SharedArrayBuffer`.

- **Atomics** — A built-in JavaScript namespace providing atomic read-modify-write operations over `SharedArrayBuffer`-backed typed arrays. Guarantees memory ordering and prevents torn reads/writes on shared indices.

- **`Atomics.load` / `Atomics.store`** — Atomic read and write with acquire/release semantics, respectively. Ensures the CPU's memory ordering matches the program order you intend.

- **`Atomics.compareExchange` (CAS)** — Compare-and-swap: atomically reads a slot, compares to an expected value, and writes a replacement only if the comparison succeeds. The primitive for building lock-free data structures.

- **`Atomics.wait`** — Blocking park: suspends the calling thread until the watched slot changes or a timeout elapses. Modeled on Linux futex. **Forbidden on the browser main thread.**

- **`Atomics.notify`** — Wakes one or more threads blocked in `Atomics.wait` / `Atomics.waitAsync` on a given slot. Returns the count of threads woken. A no-op if no thread is currently parked.

- **`Atomics.waitAsync`** — Non-blocking, Promise-returning variant of `Atomics.wait`. Safe to call on the main thread. Became broadly available across all major browsers in late 2025.

- **Data race** — A situation where two threads access the same memory address, at least one is a write, and the accesses are not synchronized by `Atomics` operations. Behavior is undefined in the JavaScript memory model.

- **Torn read** — A value assembled from bytes written by two different in-progress writes from separate threads, representing a state that was never actually stored as a unit by any thread.

- **Futex (fast user-space mutex)** — The Linux kernel primitive that `Atomics.wait`/`notify` are modeled on. Enables efficient blocking without entering the kernel unless contention is actually present.

- **SC-DRF (sequentially consistent for data-race-free)** — The formal guarantee of the ECMAScript memory model: programs with no data races execute as if sequentially consistent. Programs *with* data races lose all ordering guarantees.

- **Spectre** — A class of CPU speculation side-channel vulnerabilities that can be exploited using a high-resolution timer and shared memory. The original motivation for disabling `SharedArrayBuffer` in 2018 and requiring cross-origin isolation for its re-enablement.

---

## Going deeper

**What to practice next:**

1. **Implement a mutex using `Atomics.compareExchange`.** A minimal spinlock: a single `Int32Array` slot initialized to 0. `lock()` loops on `Atomics.compareExchange(view, 0, 0, 1)` until it returns 0 (meaning it just flipped from 0 to 1); `unlock()` stores 0. Observe the CPU behavior under high contention. Then replace the spinlock with a `wait`/`notify`-based blocking mutex and compare performance.

2. **Build a ring-buffer channel between main thread and worker.** A fixed-size `SharedArrayBuffer` with a head pointer and a tail pointer. Main thread appends, worker consumes. Use `Atomics` for every pointer update. This is the architecture used by audio worklets and WASM-based codec pipelines.

3. **Measure the break-even point vs. postMessage.** Write a microbenchmark that sends 1,000 32-bit integers per frame both ways — via `postMessage` (structured clone) and via `SharedArrayBuffer` + Atomics. At small counts, structured clone is often faster due to its simplicity. Shared memory wins only when the coordination overhead is dwarfed by the data volume or update frequency.

4. **Enable WASM threads.** The WebAssembly threads proposal (`shared` memories, `atomic.*` instructions) depends entirely on the same cross-origin isolation infrastructure. If you have a C++ or Rust WASM module that was compiled with `-pthread` / `atomics + bulk-memory`, it requires `SharedArrayBuffer` — and therefore cross-origin isolation — to function. This is the dominant real-world use case justifying the complexity.

5. **Audit your COEP impact.** Take an existing page and add the two headers. Watch how many subresources break. Document which fix strategy you applied for each.

**One-line bridge to Lesson 10:**

You have now mastered every threading primitive in isolation — dedicated workers, transferables, RPC, pools, and shared memory. The final rung asks you to compose them: choosing between dedicated workers, shared workers, service workers, and worklets for each role in an application, pushing rendering itself off-thread with `OffscreenCanvas`, and designing the whole system so each boundary is justified on cost grounds and degrades gracefully when a feature is unavailable.
