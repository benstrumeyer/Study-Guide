# Comlink-Style RPC Ergonomics
> **From switchboards to method calls**: replace raw postMessage plumbing with a proxy-based RPC layer so worker methods feel like ordinary async functions — and learn exactly where that feeling lies.

**Tier:** Advanced  ·  **Lesson handle:** Replace a hand-rolled message-switchboard worker with a Comlink-wrapped API so the main thread calls `await api.method(args)` directly, including one case that passes a callback via `Comlink.proxy` and one that forces a transferable — then articulate where the abstraction leaks.

---

## Intuition

Imagine you are managing a team of specialists in a back room. Under the raw postMessage model, every interaction goes through a wall-mounted intercom. You shout a message type, tag it with a request ID, wait for a reply with a matching ID, and hope you remembered to handle every error case in your dispatch loop. If you need the specialist to call *you* back — say, to report incremental progress — you have to set up a second intercom channel going the other direction, correlate *those* IDs, and clean up when the conversation ends.

Comlink tears down the wall and replaces the intercom with a telephone that looks exactly like a local object. You pick it up, call a method, and get a `Promise` back. Under the hood the library is still shouting through the wall — it uses ES Proxies to intercept every property access and method call on your side, turns each one into a tagged postMessage, waits for the reply, and resolves the Promise. But that machinery is invisible unless you go looking for it.

The critical thing to internalize — the reason the later sections of this lesson exist at all — is that Comlink is a very good illusion, not a teleporter. The wall is still there. Every method call still crosses the thread boundary. The costs from Lessons 4 and 5 (serialization toll, transferable handoffs) are still being paid; Comlink just handles the bookkeeping automatically. When the illusion surprises you, it will surprise you at exactly the boundary where the underlying plumbing shows through.

---

## What's actually happening

### The raw-postMessage problem Comlink solves

A bare worker exchange looks like this:

```js
// main thread
const worker = new Worker('./worker.js');
let nextId = 0;
const pending = new Map();

worker.onmessage = ({ data }) => {
  const { id, result, error } = data;
  const { resolve, reject } = pending.get(id);
  pending.delete(id);
  error ? reject(new Error(error)) : resolve(result);
};

function callWorker(method, args) {
  return new Promise((resolve, reject) => {
    const id = nextId++;
    pending.set(id, { resolve, reject });
    worker.postMessage({ id, method, args });
  });
}

// usage
const result = await callWorker('compress', [buffer]);
```

This works, but it is boilerplate you will write again every project. The `callWorker` function is essentially an RPC stub, `pending` is a manual correlation table, and you still have to write the dispatch switch on the worker side. Once you add progress callbacks, worker-to-main calls, or class instances that hold state, the ceremony multiplies fast.

### ES Proxies: the engine under Comlink's hood

JavaScript's `Proxy` object lets you intercept any operation on a target object — property reads, function calls, `new` constructions, `in` checks, and more. Comlink exploits this by returning a `Proxy` from `wrap()` whose handler intercepts every access and converts it into a postMessage round-trip, returning a `Promise` for the result.

When you write `await proxy.compress(buffer)`:

1. The Proxy's `get` trap fires for `"compress"`, returns another callable Proxy.
2. You call that callable Proxy with `(buffer)`.
3. The `apply` trap fires; Comlink serializes the call (`{ id, path: ["compress"], args: [buffer] }`) and posts it through the worker's port.
4. The worker's Comlink runtime receives it, walks the exposed object's `"compress"` property, calls it, and posts back `{ id, result }`.
5. The main-thread Promise resolves with `result`.

Every single step — method call, property read, class instantiation — is a full round-trip. There is no caching, no batching. `proxy.a.b.c` is three separate round-trips.

```mermaid
sequenceDiagram
    participant Caller as Main thread
    participant Proxy as ES Proxy (wrap)
    participant Worker as Worker (expose)

    Caller->>Proxy: await proxy.compress(buffer)
    Note over Proxy: get trap fires for "compress"
    Proxy->>Worker: postMessage id, path, args
    Note over Worker: walks exposed object, calls compress()
    Worker->>Proxy: postMessage id, result
    Proxy->>Caller: Promise resolves with result
```

*The Proxy makes the call read like a local function; every step it hides is still a full postMessage round-trip.*

### The expose / wrap contract

`Comlink.expose(value, endpoint?)` installs a message listener on `endpoint` (defaulting to `self` in a worker) that handles incoming RPC calls against `value`. `value` can be a plain object, a class, a function, or an instance.

`Comlink.wrap(endpoint)` returns the Proxy described above, typed generically so TypeScript knows the shape of the far end.

The two calls must operate on matched endpoints — either the same `Worker`/`self` pair (for dedicated workers) or two `MessagePort`s from the same `MessageChannel`.

### proxy() — passing functions across the boundary

Functions are not structured-cloneable (see Lesson 4's table). You cannot hand a callback to a worker method directly; Comlink will throw. Instead you wrap it with `Comlink.proxy(fn)`. This signals Comlink to create a `MessageChannel`, expose the function on one port, and send the other port to the worker. The worker receives a *proxy back to your function*, not the function itself. When it calls that proxy, another round-trip happens — this time in the worker-to-main direction.

Consequence: every `proxy()`-wrapped callback carries its own `MessageChannel` that stays alive until explicitly released. Forgetting this is the most common Comlink memory leak.

### transfer() — forcing transferable ownership

`Comlink.transfer(value, transferables)` wraps a value so that Comlink will include the listed transferables in the `postMessage` call's transfer list, giving zero-copy handoff (Lesson 5). Without this, even an `ArrayBuffer` you pass as an argument goes through structured clone — Comlink does not automatically detect transferables inside arguments.

```js
const buf = new ArrayBuffer(16 * 1024 * 1024);
await api.process(Comlink.transfer(buf, [buf]));
// buf is now detached (byteLength === 0) on the main thread
```

### transferHandlers — extending the type system

Comlink's serialization pipeline is a pluggable registry: `Comlink.transferHandlers` is a `Map` keyed by string. Each handler is an object with three methods:

- `canHandle(value)` — returns `true` if this handler owns the value.
- `serialize(value)` — returns `[payload, transferables[]]`.
- `deserialize(payload)` — reconstructs the value on the other side.

Both sides must register the same handler before any message that uses it is sent. Comlink's built-in `proxy` handler is itself a `transferHandler` entry — it is not special-cased in the core; you can study it to model your own.

### The releaseProxy symbol

`proxy[Comlink.releaseProxy]()` sends a cleanup message to the worker side and closes the underlying MessagePort (or removes the listener). Until you call this, both threads hold live references. When `WeakRef` is available and Comlink detects it, the library *may* call `releaseProxy` automatically when the proxy is garbage-collected, but this is not a guarantee you can rely on in production — do it explicitly when you are done.

---

## The workflow (copy this)

This procedure takes you from a raw-switchboard worker to a fully Comlink-wrapped API with a callback and a transferable.

**Step 0 — install Comlink**

```bash
npm install comlink
```

Comlink ships as an ES module (`comlink/dist/esm/comlink.mjs`) and a UMD build. In a modern bundler (Vite, esbuild, webpack 5) you can import it like any other package. In a plain `<script type="module">` environment you can use an unpkg URL. Comlink has no runtime dependencies.

**Step 1 — write the hand-rolled version you are replacing**

Create `worker-raw.js`:

```js
// worker-raw.js  (the before — raw message switchboard)
self.onmessage = async ({ data }) => {
  const { id, method, args } = data;
  try {
    let result;
    switch (method) {
      case 'sum':
        result = args.reduce((a, b) => a + b, 0);
        break;
      case 'heavySort':
        result = [...args[0]].sort((a, b) => a - b);
        break;
      case 'processBuffer':
        // pretend we do work on a typed array
        result = args[0].byteLength;
        break;
      default:
        throw new Error(`Unknown method: ${method}`);
    }
    self.postMessage({ id, result });
  } catch (err) {
    self.postMessage({ id, error: err.message });
  }
};
```

And `main-raw.js`:

```js
// main-raw.js  (the before — manual correlation table)
const worker = new Worker(new URL('./worker-raw.js', import.meta.url));
let nextId = 0;
const pending = new Map();

worker.onmessage = ({ data }) => {
  const { id, result, error } = data;
  const handler = pending.get(id);
  if (!handler) return;
  pending.delete(id);
  error ? handler.reject(new Error(error)) : handler.resolve(result);
};

function call(method, ...args) {
  return new Promise((resolve, reject) => {
    const id = nextId++;
    pending.set(id, { resolve, reject });
    worker.postMessage({ id, method, args });
  });
}

// usage — tedious, no callbacks, no transfer
const total = await call('sum', 1, 2, 3, 4, 5);
```

This is the switchboard. Note what it is missing: there is no ergonomic way to pass a callback, no way to enforce transferables on arguments, and you have to grow the `switch` every time you add a method.

**Step 2 — write the Comlink worker**

Create `worker-comlink.js`:

```js
// worker-comlink.js
import * as Comlink from 'comlink';

const api = {
  // Plain computation — arguments and return value are structured-cloned
  sum(numbers) {
    return numbers.reduce((a, b) => a + b, 0);
  },

  // Async method — returns a Promise; Comlink awaits it automatically
  async heavySort(numbers) {
    // Simulate CPU work (in a real app this would justify being off-thread)
    return [...numbers].sort((a, b) => a - b);
  },

  // Method that accepts a progress callback passed via Comlink.proxy()
  async heavySortWithProgress(numbers, onProgress) {
    const sorted = [...numbers];
    const total = sorted.length;

    // Simple insertion sort so we can report progress naturally
    for (let i = 1; i < total; i++) {
      const key = sorted[i];
      let j = i - 1;
      while (j >= 0 && sorted[j] > key) {
        sorted[j + 1] = sorted[j];
        j--;
      }
      sorted[j + 1] = key;

      // Call back every 100 elements — note: this is still async!
      if (i % 100 === 0) {
        await onProgress(i / total);
      }
    }
    return sorted;
  },

  // Method that accepts ownership of an ArrayBuffer via Comlink.transfer()
  processBuffer(buffer) {
    // buffer is now owned by this worker thread
    const view = new Uint8Array(buffer);
    let checksum = 0;
    for (let i = 0; i < view.length; i++) checksum ^= view[i];
    return checksum;
  },
};

Comlink.expose(api);
```

**Step 3 — write the Comlink main thread**

Create `main-comlink.js`:

```js
// main-comlink.js
import * as Comlink from 'comlink';

const worker = new Worker(new URL('./worker-comlink.js', import.meta.url), {
  type: 'module',
});
const api = Comlink.wrap(worker);

// ── Case 1: plain method call ──────────────────────────────────────────
const total = await api.sum([1, 2, 3, 4, 5]);
console.log('sum:', total); // 15

// ── Case 2: callback via Comlink.proxy() ───────────────────────────────
const bigArray = Array.from({ length: 5000 }, () => Math.random());

const result = await api.heavySortWithProgress(
  bigArray,
  Comlink.proxy((fraction) => {
    console.log(`Progress: ${(fraction * 100).toFixed(1)}%`);
    // This function runs on the MAIN thread each time the worker calls it.
    // Every invocation is itself a postMessage round-trip.
  })
);
console.log('sorted length:', result.length);

// ── Case 3: transferable via Comlink.transfer() ────────────────────────
const buffer = new ArrayBuffer(4 * 1024 * 1024); // 4 MB
new Uint8Array(buffer).fill(0xab);

const checksum = await api.processBuffer(
  Comlink.transfer(buffer, [buffer])
  // After this line, buffer.byteLength === 0 — ownership transferred
);
console.log('checksum:', checksum);
console.log('buffer detached:', buffer.byteLength === 0); // true

// ── Cleanup ────────────────────────────────────────────────────────────
api[Comlink.releaseProxy]();
worker.terminate();
```

**Step 4 — verify the equivalence**

Run both versions side by side. The outputs from `main-raw.js` and `main-comlink.js` should be identical. Open DevTools Performance and compare the main-thread timeline: the Comlink version has the same number of inter-thread messages for plain calls, but the `proxy()` callback adds one extra round-trip per invocation.

**Step 5 — add a custom transferHandler (optional extension)**

Both worker and main must register the handler *before* any message that needs it:

```js
// shared-handlers.js (import in both worker and main)
import * as Comlink from 'comlink';

Comlink.transferHandlers.set('FLOAT32', {
  canHandle: (val) => val instanceof Float32Array,
  serialize: (arr) => [arr.buffer, [arr.buffer]],
  deserialize: (buf) => new Float32Array(buf),
});
```

Now `Float32Array` arguments are automatically zero-copy on every call, without requiring `Comlink.transfer` at the call site.

---

## Produce the artifact

Below is the skeleton to fill in. The blanks (`/* TODO */`) mark exactly the decisions that prove you have internalized this lesson. Fill them in, verify the output matches the raw version, and you have completed Rung 7.

```js
// ── worker-comlink.js ──────────────────────────────────────────────────
import * as Comlink from 'comlink';

const api = {
  // TODO: expose a plain sync method
  sum(numbers) { /* TODO */ },

  // TODO: expose an async method that accepts a Comlink.proxy callback
  // and calls it with a progress fraction as it works
  async sortWithProgress(numbers, onProgress) { /* TODO */ },

  // TODO: expose a method that will receive an ArrayBuffer by transfer
  processBuffer(buffer) { /* TODO */ },
};

Comlink.expose(/* TODO: what do you expose? */);


// ── main-comlink.js ────────────────────────────────────────────────────
import * as Comlink from 'comlink';

const worker = new Worker(/* TODO: path, module type */);
const api = /* TODO: wrap */;

// TODO: call api.sum
// TODO: call api.sortWithProgress with a Comlink.proxy callback
// TODO: call api.processBuffer with Comlink.transfer
// TODO: release and terminate
```

When complete, answer these questions in comments at the top of your main file:

1. How many postMessage round-trips does a single `api.sum([...])` call produce?
2. How many additional round-trips does each `onProgress` invocation add?
3. After `Comlink.transfer(buffer, [buffer])`, what is `buffer.byteLength` on the main thread?
4. Name one situation where `Comlink.proxy()` is strictly necessary and one where you could avoid it.
5. What happens if you forget `api[Comlink.releaseProxy]()`?

---

## Pitfalls

### Every property access is a round-trip

```js
// BAD — three separate round-trips
const a = await proxy.config.timeout;
const b = await proxy.config.retries;
const c = await proxy.config.host;

// BETTER — one round-trip
const { timeout, retries, host } = await proxy.getConfig();
```

Comlink's proxy model is depth-first: `proxy.config` returns another Promise-wrapped Proxy, and you must `await` each level. Design your worker API to return aggregated values rather than exposing deeply nested property trees.

### The proxy() callback leaks a MessageChannel

Every call to `Comlink.proxy(fn)` creates a `MessageChannel` and registers `fn` as a Comlink-exposed endpoint on one of its ports. That port — and your function — will stay alive until either side calls `releaseProxy`. If you pass a new `Comlink.proxy(fn)` on every invocation inside a loop, you will leak one port per iteration.

```js
// BAD — leaks a port on every tick
setInterval(() => {
  api.update(Comlink.proxy(handleResult));
}, 100);

// BETTER — create the proxy once and reuse it
const proxyHandle = Comlink.proxy(handleResult);
setInterval(() => {
  api.update(proxyHandle);
}, 100);
// ... and release when done
proxyHandle[Comlink.releaseProxy]();
```

### Forgetting releaseProxy on wrap()

The proxy returned by `Comlink.wrap(worker)` holds a reference to the underlying port. After you terminate the worker, call `api[Comlink.releaseProxy]()` to release the port reference too. Skipping it does not crash anything, but it prevents the port from being garbage-collected in environments where the GC would otherwise claim it.

### Assuming transfer is automatic

Comlink does not inspect arguments for transferables. Passing a bare `ArrayBuffer` without `Comlink.transfer` will structured-clone it — paying the full copy cost. If your argument is large binary data, always wrap it:

```js
// BAD — copies 16 MB across the boundary
await api.process(bigBuffer);

// GOOD — transfers ownership in near-constant time
await api.process(Comlink.transfer(bigBuffer, [bigBuffer]));
```

### Trying to await a proxy property before awaiting

Because every proxy access is async, you cannot destructure a proxy synchronously:

```js
// BAD — { sum } is a Proxy, not a function
const { sum } = api;
await sum([1, 2, 3]); // throws: sum is not a function
```

You must either call through the proxy (`await api.sum(...)`) or explicitly await the resolved value and then call it. The former is almost always what you want.

### Classes and constructors

Comlink supports exposing a class and calling `new` on the proxy:

```js
// worker
Comlink.expose(MyClass);

// main
const MyClassProxy = Comlink.wrap(worker);
const instance = await new MyClassProxy(args);
```

Each `await new MyClassProxy()` round-trip creates a new instance on the worker. That instance is itself a proxy — meaning every method call on `instance` is another round-trip. Track instances explicitly and release each one.

### Non-transferable types throw at the boundary

Passing an `Event`, a DOM element, or any `Request`/`Response` without a custom `transferHandler` will throw a `DataCloneError`. Comlink surfaces this as a rejected Promise — the error message will mention structured clone. Register a `transferHandler` for such types before the first message that uses them, on both sides.

### Callbacks are slow for high-frequency invocation

Every `onProgress` call through a `Comlink.proxy`-wrapped callback is a postMessage round-trip. For a progress bar that updates at 60 fps this is fine. For a tight inner loop reporting each iteration, it will destroy throughput. Use callbacks for human-perceptible events; use return values or `SharedArrayBuffer` (Lesson 9) for high-frequency signaling.

---

## Terms used

- **RPC (Remote Procedure Call)** — a pattern where a caller invokes a named procedure on a remote context (here: a different thread) as if it were local, with the transport details hidden by a layer of indirection.
- **ES Proxy** — a built-in JavaScript object that wraps a target and intercepts fundamental operations (get, set, apply, construct, etc.) via a handler. Comlink uses Proxies to intercept every operation on the remote API object.
- **`Comlink.expose(value, endpoint?)`** — installs a message listener on the endpoint that handles incoming RPC calls against `value`. Called inside the worker.
- **`Comlink.wrap(endpoint)`** — returns an ES Proxy that turns property accesses and method calls into postMessage round-trips. Called on the main thread (or any caller context).
- **`Comlink.proxy(value)`** — wraps a function (or object) so it is transferred as a MessagePort-backed proxy rather than cloned. Necessary for passing callbacks across the boundary. Creates a live channel that must be released.
- **`Comlink.transfer(value, transferables[])`** — annotates a value so Comlink includes the listed transferables in the postMessage transfer list, enabling zero-copy handoff of `ArrayBuffer` and other transferable types.
- **`Comlink.releaseProxy`** — a Symbol; calling `proxy[Comlink.releaseProxy]()` sends a cleanup message and closes the underlying port, enabling both ends to be garbage-collected.
- **`transferHandler`** — a Comlink-registered object (`{ canHandle, serialize, deserialize }`) that teaches Comlink how to marshal a type that is neither structured-cloneable nor natively transferable. Both sides must register the same handler.
- **`Comlink.transferHandlers`** — the global `Map<string, TransferHandler>` where handlers are registered. Comlink's own `proxy` handler is an entry in this map.
- **Round-trip** — one postMessage call plus one reply. In the Comlink model, every property access and method invocation is at minimum one round-trip.
- **Structured clone** — the serialization algorithm used by postMessage (and Comlink, by default) to copy values across the thread boundary. Functions, DOM nodes, and some other types are not cloneable; see Lesson 4.
- **Leaky abstraction** — an abstraction that hides implementation detail most of the time but forces the detail to the surface in edge cases. Comlink's local-call feel leaks whenever you hit round-trip cost, deep property access, proxy() lifecycle, or DataCloneError.

---

## Going deeper

- **The Comlink README** is the definitive reference: [github.com/GoogleChromeLabs/comlink](https://github.com/googlechromelabs/comlink). Read the structured-clone table, the transferHandler examples, and the `releaseProxy` section carefully — they are the parts most tutorials skip.
- **Surma's original design post** ("Comlink: Making Web Workers fun again", available on web.dev and his personal blog) explains why ES Proxies were the right primitive for this problem and what alternatives were considered.
- **Measure before adopting.** Comlink is the right call when you have a stable, non-trivial worker API and developer ergonomics outweigh the marginal overhead of proxy machinery. For a single one-shot computation, a hand-rolled promise (as in Lesson 2) is less indirection. Run the workflow from Lesson 6's decision rubric against your actual workload before committing.
- **Next rung — Lesson 8: Worker Pools and Task Scheduling.** Comlink solved the ergonomics of a single worker call. The next problem is scale: what happens when you have many tasks, more tasks than threads, tasks that fail, and tasks that must be cancelled? Lesson 8 builds a pool that maps queued tasks onto a fixed set of long-lived threads sized to `navigator.hardwareConcurrency`, and handles backpressure, cancellation, and error propagation — turning the individual Comlink-style call you have now into a production-grade scheduling primitive.
