# Structured Clone and the Serialization Toll
> **The message border has a tax**: moving data across the worker boundary copies it — and that copy is never free.

**Tier:** Novice  ·  **Lesson handle:** Benchmark postMessage round-trips across payload sizes (small object vs multi-megabyte array), chart the clone cost, and trigger a DataCloneError by sending a function or DOM node.

---

## Intuition

Imagine two offices on different floors of a building. They cannot share a physical filing cabinet. When one office needs a document the other has, an assistant photocopies every page, walks the copy downstairs, and hands it over. The original stays upstairs. Both offices now have their own independent copy — changes in one do not affect the other. But there is always a cost: photocopying a one-page memo is instant; photocopying a thousand-page report takes time and paper.

`postMessage` between a main thread and a worker is that photocopier. The mechanism is called the **structured clone algorithm**, and it is the photocopy machine built into every browser. When you call `worker.postMessage(data)`, the engine does not hand the worker a pointer to your object. It walks your entire object graph, recursively copies every reachable value into a new object graph, and delivers that copy into the worker's private memory. Your original object is untouched. The worker's copy is independent.

The corollary is fundamental: **threads in JavaScript do not share heap memory by default**. Everything you send through `postMessage` is a value, not a reference. This is the price of the safety you got in rung 2 — no data races, no locks, no shared-state bugs — but it is a real price with a measurable cost in CPU time and memory allocation. Building the intuition for when that cost dominates the benefit of off-thread compute is this lesson's entire purpose.

---

## What's Actually Happening

### The Structured Clone Algorithm

The structured clone algorithm is a browser-specified procedure (defined in the HTML living standard, not ECMAScript) that serializes an object graph into a transferable representation and reconstructs it in the destination context. Unlike JSON serialization, it:

- **Does not produce a string.** The browser works directly in native code, building an internal representation without a text intermediate. This makes it meaningfully faster than `JSON.stringify` + `JSON.parse` for most types.
- **Handles cycles.** The algorithm maintains a visited-node map as it recurses, so circular references are reproduced correctly rather than causing infinite loops or errors.
- **Preserves type identity** for a well-defined set of built-in types. A `Date` arrives as a `Date`, a `Map` arrives as a `Map`, a `Set` arrives as a `Set`, a `TypedArray` arrives as the same `TypedArray` subclass.

The algorithm is invoked automatically by:
- `worker.postMessage(data)` and `self.postMessage(data)` inside workers
- `MessagePort.prototype.postMessage`
- `BroadcastChannel.prototype.postMessage`
- `window.postMessage` for cross-origin messaging
- `IDBObjectStore.put` / `IDBObjectStore.add` (IndexedDB uses the same algorithm)
- The global `structuredClone()` function (available since Chrome 98, Firefox 94, Safari 15.4), which lets you test cloning behavior in isolation without workers

### What the Algorithm Can Clone

The following types survive the boundary intact:

| Category | Types |
|---|---|
| Primitives | All except `Symbol` — booleans, numbers (including `±Infinity`, `NaN`), strings, `null`, `undefined`, `BigInt` |
| Structured objects | Plain objects (`{}`), `Array` |
| Collection types | `Map`, `Set` |
| Dates and patterns | `Date`, `RegExp` (note: `lastIndex` is not preserved) |
| Binary data | `ArrayBuffer`, all `TypedArray` subclasses (`Uint8Array`, `Float32Array`, etc.), `DataView`, `Blob`, `File` |
| Error types | `Error`, `EvalError`, `RangeError`, `ReferenceError`, `SyntaxError`, `TypeError`, `URIError` — the standard seven. Custom `Error` subclasses lose their prototype; only the core `name`/`message`/`stack`/`cause` properties survive |
| Web API types | `ImageData`, `ImageBitmap` (transferable, covered in L05), `CryptoKey`, `RTCCertificate` |

### What the Algorithm Cannot Clone — DataCloneError

Attempting to clone any of the following throws a `DataCloneError` (a `DOMException` with `name === "DataCloneError"`):

- **Functions** — including arrow functions, generator functions, async functions. There is no specification for what a function "means" in another execution context; its closure over variables in the originating scope cannot be reproduced.
- **DOM nodes** — `Element`, `Document`, `Event`, and all subclasses. Workers have no DOM, so a DOM node reference would be meaningless there anyway.
- **`WeakMap` and `WeakSet`** — the weak reference semantics (no enumerable keys, GC-transparent) make a defined clone impossible.
- **`Symbol` values** — Symbols are opaque unique identifiers; the receiving context cannot receive a "copy" that means the same thing. (Symbol *keys* on an object are silently dropped — the property disappears rather than throwing.)
- **Class instances with non-clonable properties** — if any reachable value in the graph is non-clonable, the whole `postMessage` call throws synchronously.
- **Proxy objects**
- **Getters, setters, and property descriptors** — the algorithm copies own enumerable *values*, not descriptors. A getter is silently evaluated and its return value is copied; the getter itself is lost.

### Prototype Loss

This is the subtlest "not an error but still wrong" behavior: the algorithm copies own enumerable properties but **does not preserve the prototype chain**. If you define:

```js
class Vec2 {
  constructor(x, y) { this.x = x; this.y = y; }
  length() { return Math.hypot(this.x, this.y); }
}
const v = new Vec2(3, 4);
worker.postMessage(v);
```

The worker receives an object with `x: 3` and `y: 4`, but `v instanceof Vec2` is `false` in the worker, and `v.length` is `undefined`. The instance is a plain object carrying the data but none of the behavior. This means any object whose utility depends on its methods must be reconstructed from its serialized data in the receiving context.

### The Copy Is Independent

Both sides now own separate copies. This is guaranteed:

```js
// main thread
const payload = { count: 0 };
worker.postMessage(payload);
payload.count = 99; // does NOT change what the worker received
```

The worker received `{ count: 0 }` at the moment `postMessage` was called. There is no shared reference, no reactive binding. If you need the worker to see the update, you must send another message.

### The Performance Model

Structured clone time scales with **payload size** and **graph complexity**. A rough mental model from benchmarks on desktop hardware (exact figures vary with browser, device, and payload shape — measure your own):

- Small plain objects (a few tens of properties) — sub-millisecond; effectively free.
- Objects with tens of thousands of properties — measurable cost, entering several milliseconds on slower hardware.
- Large `ArrayBuffer` / `TypedArray` clones — cost scales roughly linearly with byte count; a multi-megabyte binary array can cost tens of milliseconds.

The key insight: **serialization cost is paid twice** — once to encode leaving the sender, once to decode arriving at the receiver — plus the memory allocation for the copy. For large data moving back and forth on every call, this can easily exceed the cost of the computation you were trying to offload.

This is why rung 5 exists: **transferables** let you *hand ownership* of an `ArrayBuffer` from one thread to the other without copying any bytes. But the structured clone cost is the reason transferables matter at all — you need to feel the cost first.

---

## The Workflow (copy this)

You will build three things in sequence:
1. A helper to measure clone cost across payload sizes.
2. A worker that echoes messages back (so you can time a full round-trip).
3. A deliberate `DataCloneError` by sending a function.

**Prerequisites:** Any modern browser or Node.js 18+. The examples below use browser `Worker` syntax. In Node you can use `worker_threads` with equivalent semantics.

---

### Step 1 — Create the echo worker

Create `echo-worker.js`:

```js
// echo-worker.js
// Receives any message and immediately posts it back.
// Used only to measure round-trip time; does no computation.
self.onmessage = function (e) {
  self.postMessage(e.data);
};
```

This worker does nothing but reflect. The round-trip time you measure is entirely serialization + deserialization overhead.

---

### Step 2 — Write the benchmark harness

Create `benchmark.js` (or a `<script>` in an HTML page):

```js
// benchmark.js
const worker = new Worker('./echo-worker.js');

/**
 * Send a single payload, await the echo, return elapsed milliseconds.
 * Uses performance.now() for sub-millisecond precision.
 */
function roundTrip(payload) {
  return new Promise((resolve) => {
    const start = performance.now();
    worker.onmessage = () => resolve(performance.now() - start);
    worker.postMessage(payload);
  });
}

/**
 * Run N iterations, return { mean, min, max } in ms.
 */
async function bench(label, payload, iterations = 20) {
  // Warm-up run — discard; JIT and worker startup can distort first call.
  await roundTrip(payload);

  const times = [];
  for (let i = 0; i < iterations; i++) {
    times.push(await roundTrip(payload));
  }

  times.sort((a, b) => a - b);
  const mean = times.reduce((s, t) => s + t, 0) / times.length;
  const min  = times[0];
  const max  = times[times.length - 1];

  console.log(`[${label}] mean=${mean.toFixed(3)}ms  min=${min.toFixed(3)}ms  max=${max.toFixed(3)}ms`);
  return { label, mean, min, max };
}

(async () => {
  // --- Payload 1: tiny object ---
  await bench('tiny object (10 props)', { a: 1, b: 2, c: 3, d: 4, e: 5,
                                          f: 6, g: 7, h: 8, i: 9, j: 10 });

  // --- Payload 2: medium object ---
  const mediumObj = {};
  for (let i = 0; i < 10_000; i++) mediumObj[`key${i}`] = i;
  await bench('medium object (10k props)', mediumObj);

  // --- Payload 3: large object ---
  const largeObj = {};
  for (let i = 0; i < 100_000; i++) largeObj[`key${i}`] = i;
  await bench('large object (100k props)', largeObj);

  // --- Payload 4: 1 MB Float64Array (clone path, not transfer) ---
  // 1,048,576 bytes = 1 MB.  131,072 Float64 values × 8 bytes each.
  const oneMB = new Float64Array(131_072);
  oneMB.fill(Math.PI);
  await bench('Float64Array 1 MB (cloned)', oneMB);

  // --- Payload 5: 10 MB Float64Array (clone path) ---
  const tenMB = new Float64Array(1_310_720);
  tenMB.fill(Math.PI);
  await bench('Float64Array 10 MB (cloned)', tenMB);

  // --- Payload 6: 50 MB Float64Array (clone path) ---
  const fiftyMB = new Float64Array(6_553_600);
  fiftyMB.fill(Math.PI);
  await bench('Float64Array 50 MB (cloned)', fiftyMB);
})();
```

Run this in a browser (open the console) or in Node with `worker_threads`. Watch the numbers grow. The tiny object and the 1 MB array will likely look similar; the 10 MB and 50 MB cases will show clear linear growth.

---

### Step 3 — Plot the results

After collecting numbers, build a simple chart. If you are in a browser, paste this after your benchmark loop:

```js
function plotTextChart(results) {
  const maxMean = Math.max(...results.map(r => r.mean));
  const barWidth = 40;
  console.log('\n--- Clone cost chart ---');
  for (const { label, mean } of results) {
    const filled = Math.round((mean / maxMean) * barWidth);
    const bar = '█'.repeat(filled) + '░'.repeat(barWidth - filled);
    console.log(`${label.padEnd(32)} ${bar} ${mean.toFixed(2)}ms`);
  }
}
```

Collect the return values from `bench()` into an array and call `plotTextChart(results)`. You will see the step-change from "essentially free" to "clearly expensive."

---

### Step 4 — Hit DataCloneError deliberately

Add this block **after** the benchmarks so a thrown error does not abort everything:

```js
// Attempt 1: send a function
try {
  worker.postMessage({ fn: () => 42 });
  console.log('No error — unexpected');
} catch (e) {
  // Expected path
  console.error(`Caught: ${e.name}: ${e.message}`);
  // Prints: Caught: DataCloneError: ...
}

// Attempt 2: send a DOM node (browser only)
try {
  worker.postMessage(document.body);
} catch (e) {
  console.error(`Caught: ${e.name}: ${e.message}`);
}

// Attempt 3: verify via structuredClone() directly (no worker needed)
try {
  structuredClone({ x: () => 'hi' });
} catch (e) {
  console.error(`structuredClone also throws: ${e.name}`);
}
```

All three will throw `DataCloneError`. Note that the error is thrown **synchronously** at the call site of `postMessage` — not in a Promise rejection, not in an `onerror` callback. You must wrap `postMessage` in `try/catch` to catch it.

---

### Step 5 — Observe prototype loss

```js
class Point {
  constructor(x, y) { this.x = x; this.y = y; }
  distance() { return Math.hypot(this.x, this.y); }
}

const pt = new Point(3, 4);
console.log('before postMessage:', pt instanceof Point, pt.distance()); // true, 5

const cloned = structuredClone(pt);
console.log('after structuredClone:', cloned instanceof Point, typeof cloned.distance);
// false, "undefined"
```

The data is there; the behavior is gone. If you need the behavior in a worker, you must re-import the class definition there and reconstruct an instance from the received plain-object data.

---

## Produce the Artifact

Your completed artifact for this rung is a **self-contained benchmark page** that you can open in any browser and read at a glance. Here is the full skeleton with all five experiments wired together.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>L04 — Structured Clone Benchmark</title>
  <style>
    body { font-family: monospace; padding: 2rem; background: #111; color: #e0e0e0; }
    h1 { color: #7ec8e3; }
    .row { display: flex; align-items: center; gap: 1rem; margin: 0.4rem 0; }
    .label { width: 28rem; font-size: 0.85rem; }
    .bar-wrap { flex: 1; background: #222; border-radius: 4px; height: 18px; }
    .bar { background: #4caf50; height: 100%; border-radius: 4px; transition: width 0.3s; }
    .ms { width: 6rem; text-align: right; color: #aaa; font-size: 0.85rem; }
    .error { color: #f44; margin: 0.5rem 0; }
    .info  { color: #aaa; font-size: 0.85rem; }
  </style>
</head>
<body>
  <h1>L04: Structured Clone Benchmark</h1>
  <p class="info">Open DevTools console for raw numbers. Chart renders when done.</p>
  <div id="chart"></div>
  <div id="errors"></div>

  <script id="worker-src" type="javascript/worker">
    self.onmessage = function(e) { self.postMessage(e.data); };
  </script>

  <script>
    // Inline worker: avoids needing a separate file for the demo page.
    const blob   = new Blob([document.getElementById('worker-src').textContent],
                            { type: 'text/javascript' });
    const worker = new Worker(URL.createObjectURL(blob));

    function roundTrip(payload) {
      return new Promise(resolve => {
        const t = performance.now();
        worker.onmessage = () => resolve(performance.now() - t);
        worker.postMessage(payload);
      });
    }

    async function bench(label, buildPayload, iterations = 25) {
      const payload = buildPayload(); // build fresh each time to avoid reuse
      await roundTrip(payload);      // warm-up
      const times = [];
      for (let i = 0; i < iterations; i++) times.push(await roundTrip(buildPayload()));
      times.sort((a, b) => a - b);
      const mean = times.reduce((s, t) => s + t, 0) / times.length;
      console.log(`[${label}] mean=${mean.toFixed(3)}ms`);
      return { label, mean };
    }

    function addRow(chart, label, mean, maxMean) {
      const pct = maxMean > 0 ? (mean / maxMean) * 100 : 0;
      const row = document.createElement('div');
      row.className = 'row';
      row.innerHTML = `
        <span class="label">${label}</span>
        <div class="bar-wrap"><div class="bar" style="width:${pct}%"></div></div>
        <span class="ms">${mean.toFixed(2)} ms</span>`;
      chart.appendChild(row);
    }

    function addError(container, msg) {
      const el = document.createElement('p');
      el.className = 'error';
      el.textContent = msg;
      container.appendChild(el);
    }

    (async () => {
      const chart  = document.getElementById('chart');
      const errors = document.getElementById('errors');

      const suite = [
        ['Tiny object (10 props)',
          () => ({ a:1,b:2,c:3,d:4,e:5,f:6,g:7,h:8,i:9,j:10 })],
        ['Medium object (10k string props)',
          () => { const o = {}; for(let i=0;i<10_000;i++) o[`k${i}`]=i; return o; }],
        ['Large object (100k string props)',
          () => { const o = {}; for(let i=0;i<100_000;i++) o[`k${i}`]=i; return o; }],
        ['Float64Array 1 MB (clone)',
          () => { const a = new Float64Array(131_072); a.fill(1.5); return a; }],
        ['Float64Array 10 MB (clone)',
          () => { const a = new Float64Array(1_310_720); a.fill(1.5); return a; }],
        ['Float64Array 50 MB (clone)',
          () => { const a = new Float64Array(6_553_600); a.fill(1.5); return a; }],
      ];

      const results = [];
      for (const [label, build] of suite) {
        results.push(await bench(label, build));
      }

      const maxMean = Math.max(...results.map(r => r.mean));
      for (const r of results) addRow(chart, r.label, r.mean, maxMean);

      // --- DataCloneError experiments ---
      errors.innerHTML = '<h2 style="color:#7ec8e3">DataCloneError experiments</h2>';

      // Function
      try {
        worker.postMessage({ fn: () => 42 });
        addError(errors, 'UNEXPECTED: function posted without error');
      } catch(e) {
        addError(errors, `✓ Function -> ${e.name}: ${e.message}`);
      }

      // DOM node
      try {
        worker.postMessage(document.body);
        addError(errors, 'UNEXPECTED: DOM node posted without error');
      } catch(e) {
        addError(errors, `✓ DOM node -> ${e.name}: ${e.message}`);
      }

      // Symbol
      try {
        structuredClone(Symbol('hello'));
        addError(errors, 'UNEXPECTED: Symbol cloned without error');
      } catch(e) {
        addError(errors, `✓ Symbol -> ${e.name}: ${e.message}`);
      }

      // Prototype loss demonstration
      class Vec2 {
        constructor(x,y){this.x=x;this.y=y;}
        length(){return Math.hypot(this.x,this.y);}
      }
      const original = new Vec2(3,4);
      const clone     = structuredClone(original);
      addError(errors,
        `ℹ Prototype loss: instanceof Vec2 = ${clone instanceof Vec2},`+
        ` .length = ${typeof clone.length}  (data: x=${clone.x}, y=${clone.y})`);
    })();
  </script>
</body>
</html>
```

Save this as `l04-benchmark.html`, open it in any browser, and you have a visual proof artifact you can screenshot and keep. The bar chart makes the serialization cost visible. The error section makes DataCloneError unmistakable.

---

## Pitfalls

### Pitfall 1: Thinking postMessage is asynchronous because it is "slow"

`postMessage` itself returns synchronously and immediately. The data is cloned at call time, not lazily. This means:

```js
worker.postMessage(hugeArray); // clone happens HERE, synchronously
hugeArray[0] = 99;             // too late — clone already finished
```

The cloning does block. A 50 MB clone can hold the main thread for tens of milliseconds. If you are sending large data on the main thread, you feel that stall. The fix is to structure your data as `ArrayBuffer` and use transferables (rung 5) rather than clone.

### Pitfall 2: Wrapping non-clonable values inside objects and being surprised

A common mistake is something like:

```js
const result = someLibrary.computeThing(); // returns an object with methods
worker.postMessage(result); // DataCloneError if any method or DOM ref is present
```

The error message from browsers is often not specific about *which* property failed. To debug, use `structuredClone()` directly on the object — it throws the same error synchronously in your DevTools console, and you can narrow down which property by cloning sub-objects until you find the culprit.

### Pitfall 3: Expecting class instances to arrive as class instances

As shown in Step 5, prototype chains are not preserved. Sending `new MyClass(...)` delivers a plain object. If your worker code calls `instance.method()`, it will throw `TypeError: instance.method is not a function`. The fix: define a plain data interface (a "DTO" — Data Transfer Object) for your worker boundary. Reconstruct class instances from data on each side independently.

```js
// Instead of sending a class instance, send plain data:
worker.postMessage({ x: vec.x, y: vec.y });

// In the worker, if you need methods, reconstruct:
self.onmessage = (e) => {
  const vec = new Vec2(e.data.x, e.data.y); // worker imports Vec2 separately
  const result = vec.length();
  self.postMessage(result);
};
```

### Pitfall 4: Catching DataCloneError in the wrong place

`postMessage` throws `DataCloneError` **synchronously**, not as a rejected Promise. This code does not work:

```js
// WRONG — .catch() never fires for DataCloneError
worker.postMessage(badData).catch(err => console.error(err));
```

`postMessage` returns `undefined`, not a `Promise`. The correct pattern:

```js
try {
  worker.postMessage(data);
} catch (e) {
  if (e.name === 'DataCloneError') {
    // Handle it here
  } else {
    throw e;
  }
}
```

### Pitfall 5: Assuming "no DataCloneError" means the data arrived intact

Symbol-keyed properties are silently dropped. Getters are silently evaluated. Non-enumerable properties are silently omitted. The algorithm does not warn you about these losses; the clone simply has fewer properties than you expected. If your worker protocol depends on any of these features, you will get silent bugs. Use plain enumerable data properties at worker boundaries, and test with `structuredClone()` locally to verify the round-trip fidelity of your message shapes.

### Pitfall 6: Measuring the wrong thing

If you benchmark a worker task and it seems fast, but you did not instrument the postMessage calls separately, you may be attributing serialization cost to compute time or vice versa. Always time the postMessage boundary in isolation (as this lesson's benchmark does) before drawing conclusions about whether a given task benefits from being off-thread.

### Pitfall 7: Sending large data frequently in a tight loop

Each `postMessage` call clones immediately. If you have a render loop calling `worker.postMessage(frameData)` at 60 fps with a large payload, you are cloning that data 60 times per second. Even a moderate cost per clone (2–5 ms) can consume your entire frame budget. For high-frequency data exchange, design around transferables (rung 5) or shared memory (rung 9) from the start.

---

## Terms Used

- **Structured clone algorithm** — The browser-defined procedure for deep-copying a JavaScript value across a thread boundary (or into IndexedDB). Specified in the HTML living standard. Does not go through a text format; operates directly on the engine's internal object representation.

- **`structuredClone(value)`** — The global function that exposes the structured clone algorithm directly in JavaScript, returning the cloned value synchronously. Useful for testing message shapes without workers, and for deep-cloning data in general.

- **`DataCloneError`** — A `DOMException` (with `name === "DataCloneError"`) thrown synchronously by `postMessage` or `structuredClone()` when the algorithm encounters a value it cannot reproduce: functions, DOM nodes, `WeakMap`, `WeakSet`, `Symbol` values.

- **Prototype loss** — The behavior where `postMessage` / `structuredClone` copies an object's own enumerable data properties but does not preserve its `[[Prototype]]` link. Class instances arrive as plain objects; methods are absent; `instanceof` checks return `false`.

- **Copy-by-value semantics** — Each `postMessage` delivers an independent copy of the data. Mutations on either side after the call do not propagate to the other side, because no shared reference exists.

- **Round-trip time** — For benchmarking purposes: the elapsed time from calling `postMessage(data)` on the sender to receiving the echoed response, inclusive of two serialization passes (outbound and inbound). Used here to make serialization cost visible without requiring deep instrumentation.

- **DTO (Data Transfer Object)** — An informal architectural pattern: a plain, method-free data shape specifically designed for crossing a serialization boundary. Defines what a class exposes at its edges, separate from its internal API.

- **`performance.now()`** — A browser and Node.js API returning a high-resolution timestamp in milliseconds (with sub-millisecond precision). The right tool for benchmarking serialization costs, which are often measured in fractions of a millisecond for small payloads.

- **Own enumerable properties** — The properties that `Object.keys()` returns: own (not inherited), enumerable (not hidden with `{enumerable: false}`). Structured clone copies these values. Non-enumerable properties, Symbol keys, and inherited properties are not copied.

---

## Going Deeper

**Benchmark further:** Change your echo worker to actually process the data (e.g., sum an array) before echoing. Compare the round-trip time for a compute-heavy task against the pure-clone baseline. Does the compute cost dominate, or is the serialization overhead the majority of elapsed time? This is the exact calculation you must make before deciding whether a task belongs off-thread.

**Explore the spec:** The structured clone algorithm is defined in the [WHATWG HTML living standard](https://html.spec.whatwg.org/multipage/structured-data.html#structured-cloning). Sections 2.7.3–2.7.5 walk through the algorithm step by step. Reading it once demystifies every edge case: why cycles work, why Symbols fail, why `Error` subtypes are special-cased.

**Try the standalone `structuredClone()`:** Use it as a development tool at your worker boundaries. Before you send a message shape in production, call `structuredClone(shape)` and compare the result to the original. Automate this in tests for any type that crosses a worker boundary.

**Bridge to rung 5:** Now that you have measured the clone cost on a large `Float64Array`, the next lesson makes the answer obvious: rung 5 introduces **transferables**, which let you hand ownership of an `ArrayBuffer` to a worker in near-constant time — no copy, no clone — by zeroing out the sender's reference and moving the backing memory. The benchmark you just built is your before picture; rung 5 gives you the after.
