# Node.js — Server-Side JavaScript: Exhaustive Dictionary

> Terms are alphabetically sorted. Each entry is 1–3 sentences with a brief example where it helps clarity. Version-specific limits and numbers are kept qualitative — verify current docs for precise figures.

---

## A

**AbortController** — A Web-standard API (available in Node.js without a polyfill since v15+) that lets you cancel one or more asynchronous operations by calling `.abort()` on the controller. You pass its `.signal` property to fetch calls, timers, or stream pipelines that accept an `AbortSignal`. When aborted, those operations reject with an `AbortError`.

**AbortSignal** — The read-only object exposed by `AbortController.signal`. Listeners register via `signal.addEventListener('abort', handler)`, and APIs like `fetch`, `fs.readFile`, and `setTimeout` check `signal.aborted` to decide whether to cancel. You can also create one-shot signals with `AbortSignal.timeout(ms)` without needing a controller.

**async/await** — Syntactic sugar over Promises that lets you write asynchronous code in a sequential style. `await` suspends the enclosing `async` function until the awaited Promise settles, then resumes with the resolved value (or throws on rejection). Under the hood, the runtime still uses the event loop and Promise microtask queue — no thread is blocked.

**async_hooks** — A core Node.js module that provides hooks (`init`, `before`, `after`, `destroy`, `promiseResolve`) fired at each stage of an asynchronous resource's lifecycle. Primarily used to implement context-propagation utilities like `AsyncLocalStorage`. Direct use is considered advanced and performance-sensitive.

**AsyncLocalStorage** — A higher-level API built on `async_hooks` that stores context (e.g., a request ID) and makes it automatically available anywhere in the async call tree that originates from a given entry point, without passing it explicitly. Call `store.run(value, fn)` to establish a context and `store.getStore()` to read it anywhere downstream. Essential for structured logging and request tracing.

**AsyncResource** — A class in `async_hooks` used to manually associate a callback with an existing async context, so that context propagation works correctly for callbacks scheduled outside normal async flows (e.g., in C++ add-ons or third-party event emitters). Call `asyncResource.runInAsyncScope(fn)` to execute `fn` in the resource's context.

**exponential backoff** — A retry strategy where the wait time between successive attempts grows exponentially (e.g., 1 s, 2 s, 4 s, 8 s) to reduce pressure on a failing downstream service. Adding random jitter (a small random offset) prevents multiple clients from thundering-herding at the same instant. Always cap the maximum delay and total retry count.

---

## B

**backpressure** — The mechanism by which a slow consumer signals a fast producer to pause, preventing unbounded memory growth. In Node.js streams, `writable.write()` returns `false` when the internal buffer exceeds the high-water mark; the producer should stop writing and wait for the `'drain'` event. Ignoring backpressure is a common cause of out-of-memory crashes in streaming pipelines.

**blocking I/O** — Any operation that halts the current thread until it completes — for example, `fs.readFileSync`. In Node.js's single-threaded model, blocking the main thread stalls all other work including incoming requests. The idiomatic alternative is always the async counterpart (`fs.readFile` or `fs.promises.readFile`).

**Buffer** — A fixed-length sequence of bytes living outside V8's managed heap, used to handle raw binary data (network packets, file bytes, image data). Created via `Buffer.alloc(size)`, `Buffer.from(string, encoding)`, or `Buffer.from(arrayBuffer)`. Since Node.js v4+, `Buffer` is a subclass of `Uint8Array`, so it interoperates with Web APIs.

---

## C

**callback** — A function passed as an argument to another function to be called when an asynchronous operation completes. Callbacks were Node.js's original async primitive before Promises existed. Heavy nesting of callbacks produces "callback hell," motivating the move to Promises and async/await.

**child_process** — A core module that spawns new OS-level processes. The four main methods are `exec` (shell string, buffers output), `execFile` (no shell, safer), `spawn` (streaming, no buffer limit), and `fork` (spawns another Node.js process with IPC). Choose `spawn` for large output and `fork` for CPU-heavy work you want isolated.

**circuit breaker** — A resilience pattern that wraps calls to an external service and automatically stops making those calls for a cooling-off period after a threshold of failures is reached, preventing cascading failures. The circuit has three states: closed (normal), open (failing fast), and half-open (testing recovery). Libraries like `opossum` implement this for Node.js.

**circular dependency** — When module A requires module B and module B (directly or transitively) requires module A. In CommonJS this produces a partially-evaluated export object at the point of the cycle, which can cause `undefined` values and subtle bugs. ESM handles cycles at the specification level but they still require careful module design.

**cluster** — A core module that forks multiple worker processes (one per CPU core is typical) sharing the same server port, allowing Node.js to take advantage of multi-core systems. The primary process accepts connections and distributes them to workers; if a worker crashes, the primary can fork a replacement. For modern workloads, consider PM2 or container-level orchestration instead.

**CommonJS (CJS)** — The original Node.js module system, using `require()` to load modules and `module.exports` / `exports` to expose values. Modules are loaded synchronously and cached after first load. CJS is still the default for `.js` files unless the nearest `package.json` sets `"type": "module"`.

**correlation ID** — A unique identifier (often a UUID) generated at the boundary of a system (e.g., per HTTP request) and threaded through every log line, downstream call, and response header so that all activity for one logical operation can be found in logs. Typically propagated via `AsyncLocalStorage` so it does not need to be passed explicitly through every function.

---

## D

**dead zone (temporal dead zone / TDZ)** — The period between the start of a block scope and the point where a `let` or `const` declaration is initialized, during which accessing the variable throws a `ReferenceError`. Not Node.js-specific but commonly encountered when refactoring callback-heavy code to modern syntax.

**drain event** — Emitted by a `Writable` stream when its internal buffer has been flushed and it is safe to resume writing after a `write()` call returned `false`. Listening for `'drain'` is the correct way to implement backpressure-aware producers.

**dynamic import** — The `import()` expression (as opposed to static `import` declarations) that loads an ES module at runtime and returns a Promise resolving to the module namespace. Works in both ESM and CJS files, making it the only way to load an ESM module from a CJS file. Useful for code-splitting and conditional loading.

**Duplex** — A stream that is both `Readable` and `Writable` simultaneously, where the two sides are independent. A TCP socket is a classic example: you can read data coming in while simultaneously writing data going out. Compare with `Transform`, where output is derived from input.

---

## E

**error-first callback** — The Node.js convention for asynchronous callbacks where the first argument is an error object (or `null`/`undefined` if no error) and subsequent arguments are result values. Example: `fs.readFile(path, (err, data) => { if (err) throw err; ... })`. This pattern is now largely superseded by Promises but remains ubiquitous in older code and the core API surface.

**ESM (ES Modules)** — The standardized JavaScript module system using static `import` and `export` declarations. In Node.js, ESM is enabled for `.mjs` files or `.js` files in a package with `"type": "module"` in `package.json`. ESM modules are loaded asynchronously, support top-level `await`, and have stricter semantics than CJS (no `__dirname`, no `require`).

**event loop** — The central scheduling mechanism in Node.js that continuously checks for pending work and dispatches it. It runs in a series of phases (timers, pending I/O callbacks, idle/prepare, poll, check, close callbacks), cycling until there is nothing left to do. Because JavaScript runs in a single thread, long synchronous work in any callback blocks the entire loop.

**event loop lag** — The delay between when a callback is scheduled and when it actually executes, caused by other synchronous work occupying the thread. High lag (measured with `perf_hooks` or a metrics library) indicates CPU-bound work, large synchronous loops, or excessive GC pressure that is degrading response times.

**EventEmitter** — The core Node.js class (from the `events` module) that implements the observer pattern: objects extend `EventEmitter`, emit named events with `.emit(name, ...args)`, and register listeners with `.on(name, handler)`. Most of Node's built-in objects (streams, HTTP server, child processes) are `EventEmitter`s. Use `.once()` for one-shot listeners and always handle the `'error'` event or the process will crash.

---

## F

**flame graph** — A visualization of call-stack samples over time, where each horizontal bar represents a function and its width represents the proportion of time spent in it (inclusive of callees). In Node.js, you generate the raw samples with `--prof` or `perf` and convert them with `node --prof-process` or tools like `0x`. Flame graphs are the primary tool for diagnosing CPU hotspots.

**fork** — In the context of `child_process.fork()`, spawning a new Node.js process that has a built-in IPC channel to its parent. Worker processes in the `cluster` module are created this way. Fork is heavier than a worker thread but provides full process isolation, so a crash in the child does not take down the parent.

**fs/promises** — The Promise-based version of Node's filesystem API, available as `require('fs/promises')` or `import { readFile } from 'fs/promises'`. It eliminates callback boilerplate and works naturally with async/await. Always prefer it over `fs.readFileSync` or the callback-based `fs.readFile` in server code.

---

## G

**garbage collection (GC)** — V8's automatic memory management process that reclaims heap memory no longer reachable from live references. Node.js uses a generational collector: most short-lived objects are collected in a fast "minor GC" (scavenge), while long-lived objects graduate to the old-generation heap and are collected less frequently in a "major GC" (mark-sweep-compact). Long GC pauses increase event loop lag.

**globalThis** — The standard, environment-agnostic way to refer to the global object, available in modern browsers, Node.js, and Deno. In Node.js the global object is also accessible as `global`, but `globalThis` is preferred in isomorphic code. Avoid polluting it; use module scope instead.

**graceful shutdown** — Closing a server cleanly when asked to stop: stop accepting new connections, finish in-flight requests, flush buffers, release database connections, then exit. Triggered by listening for `SIGTERM` or `SIGINT`. Failing to implement graceful shutdown causes dropped requests during deployments.

---

## H

**heap snapshot** — A serialized snapshot of V8's heap at a point in time, used to diagnose memory leaks. Generated via `v8.writeHeapSnapshot()`, the `--heapsnapshot-signal` flag, or the Chrome DevTools protocol on an `--inspect` session. Open in Chrome DevTools or the VS Code memory profiler to find objects that have accumulated unexpectedly.

**high-water mark** — The threshold (in bytes for binary streams, or object count for object-mode streams) at which a stream's internal buffer is considered full. When a `Writable`'s buffer exceeds this mark, `write()` returns `false` to signal backpressure. You set it when constructing a stream: `new Readable({ highWaterMark: 64 * 1024 })`.

**--inspect** — A Node.js CLI flag that activates the V8 Inspector Protocol, exposing a WebSocket endpoint that Chrome DevTools, VS Code, or any compatible debugger can attach to. Use `--inspect-brk` to pause execution before the first line so you can set breakpoints before anything runs. Essential for profiling CPU and memory in running processes.

**IPC (Inter-Process Communication)** — The message-passing channel between a parent process and a child process created with `child_process.fork()` or `cluster`. Messages are sent with `process.send(msg)` and received on the `'message'` event. Only serializable values (JSON-compatible plus transferable objects like `ArrayBuffer`) can be sent.

---

## L

**let it crash** — A fault-tolerance philosophy borrowed from Erlang/OTP: when a process encounters an unexpected error it cannot safely recover from, let it crash rather than continue in an undefined state. In Node.js this means catching only errors you can handle and letting the process manager (PM2, Kubernetes) restart crashed processes. Paired with health checks, this leads to more predictable systems than heroic error swallowing.

**libuv** — The C library underneath Node.js that provides the event loop, async I/O, thread pool, timers, and OS abstraction. Libuv uses OS-level async APIs (epoll, kqueue, IOCP) for network I/O and a fixed-size thread pool for operations that have no async OS API (e.g., file I/O, DNS lookup, crypto). The thread pool size is controlled by the `UV_THREADPOOL_SIZE` environment variable.

**liveness probe** — A health check (common in Kubernetes) that determines whether a running container should be killed and restarted. For a Node.js service, a failing liveness probe typically means the event loop is hung or the process is in an unrecoverable state. Distinguish from a readiness probe, which controls traffic routing.

---

## M

**macrotask** — Loosely, any callback that is queued into one of the event loop's phases rather than the microtask queue. Examples include `setTimeout` callbacks, `setInterval` callbacks, I/O callbacks, and `setImmediate` callbacks. The term is informal in the Node.js spec but useful for contrasting with microtasks. Between each macrotask, the microtask queue is drained completely.

**memory leak** — A condition where objects accumulate on the heap because references are retained longer than necessary, preventing garbage collection. Common causes in Node.js: forgetting to remove event listeners, caching without eviction, closures capturing large objects, and global variable accumulation. Detected with heap snapshots and allocation timelines.

**MessageChannel** — A Web-standard API (available in Node.js) for bidirectional communication between two endpoints via a pair of `MessagePort` objects. Ports can be transferred to worker threads so that the worker can communicate directly with the main thread (or another worker) without going through the parent. Use `port.postMessage(value, [transferList])` and `port.on('message', handler)`.

**microtask queue** — A high-priority queue processed after every synchronous task (and after `process.nextTick`) before the event loop advances to its next phase. Promise resolution callbacks (`.then`, `.catch`, `await` continuations) are microtasks. If microtasks keep enqueuing more microtasks, the event loop can be starved and I/O callbacks will never run.

**module resolution** — The algorithm Node.js uses to find the file that `require('some-identifier')` or `import 'some-identifier'` refers to. It checks: built-in modules first, then `node_modules` directories walking up the directory tree, respecting `package.json` `"main"`, `"exports"`, and (for ESM) `"imports"` fields. The exact algorithm differs between CJS and ESM.

---

## N

**non-blocking I/O** — I/O operations that return control to the caller immediately rather than waiting for the operation to complete. Node.js achieves this through libuv, which delegates the actual wait to the OS or the thread pool. When the operation finishes, a callback is placed on the event loop queue and invoked on the next appropriate cycle.

---

## O

**object mode** — A stream operating mode where chunks can be any JavaScript value (objects, arrays, primitives) rather than `Buffer`s or strings. Enabled by `new Readable({ objectMode: true })`. The high-water mark in object mode counts objects, not bytes. Useful for ETL pipelines that process rows of data rather than raw bytes.

**operational error** — An expected, recoverable error arising from the environment: network timeout, disk full, invalid user input, remote service down. Contrasted with programmer errors (bugs like `TypeError: Cannot read property of undefined`). Operational errors should be handled gracefully; programmer errors usually justify crashing the process.

---

## P

**package.json exports** — The `"exports"` field in `package.json` that precisely controls which files a package exposes and under which conditions (e.g., `"import"` vs `"require"`, `"development"` vs `"production"`). It replaces relying on `"main"` and prevents deep-import paths you didn't intend to expose. Example: `"exports": { ".": { "import": "./index.mjs", "require": "./index.cjs" } }`.

**perf_hooks** — The `node:perf_hooks` core module providing the Performance Timeline API (`performance.now()`, `performance.mark()`, `performance.measure()`) plus Node-specific utilities like `PerformanceObserver` and `monitorEventLoopDelay()`. Use `monitorEventLoopDelay()` to track event loop lag as a histogram in production.

**pipeline** — A utility function (`stream.pipeline(source, ...transforms, destination, callback)`) that chains streams together and handles backpressure and cleanup (including error propagation and stream destruction) automatically. Always prefer `pipeline` over manual `.pipe()` chains, which do not propagate errors from intermediate streams. The Promise version is available via `stream/promises`.

**process.env** — A plain object populated at startup with the process's environment variables. Conventionally used to pass configuration (database URLs, API keys, feature flags) into a Node.js application without hardcoding values. Values are always strings; parse numbers and booleans explicitly. Never commit sensitive values to source control.

**process.nextTick** — Schedules a callback to run after the current synchronous operation completes but before the event loop advances to its next phase, and before any Promise microtasks in older Node.js versions. In current Node.js, `nextTick` callbacks actually drain before Promise microtasks. Use sparingly; overuse can starve I/O. Prefer `queueMicrotask()` or `Promise.resolve().then()` for most deferred work.

**Promise** — An object representing the eventual completion or failure of an asynchronous operation, with a `.then(onFulfilled, onRejected)` interface for chaining. Promises are eagerly executed (the executor runs immediately), but callbacks passed to `.then` are always invoked asynchronously as microtasks. Promises replaced callbacks as the dominant async abstraction before async/await made them ergonomic.

**Promise.all** — Takes an iterable of Promises and returns a single Promise that resolves with an array of all results once every input resolves, or rejects immediately when any input rejects (fail-fast). Use `Promise.allSettled` when you want results for all inputs regardless of failure, and `Promise.race` when you want only the first to settle.

**prototype pollution** — A class of security vulnerability where an attacker supplies input that sets properties on `Object.prototype` (e.g., via `__proto__` or `constructor.prototype`) so that all plain objects in the process inherit attacker-controlled values. Common in JSON-merge and deep-clone utilities. Mitigate by using `Object.create(null)` for safe maps, validating input schemas, and using libraries that are hardened against the attack.

---

## R

**Readable** — A stream from which data can be read. Operates in two modes: paused (data accumulates in a buffer until you call `.read()`) and flowing (data is pushed to listeners on the `'data'` event). Prefer `for await...of` or `pipeline` over manual mode management.

**readiness probe** — A health check that indicates whether a service is ready to receive traffic. Unlike a liveness probe, a failing readiness probe removes the pod from the load balancer without restarting it — appropriate when the service is temporarily busy (e.g., warming a cache). In Node.js, implement as a lightweight HTTP endpoint that verifies DB connectivity and other dependencies.

**ReDoS (Regular Expression Denial of Service)** — An attack where a crafted input causes a backtracking regex engine to take exponential time, blocking the event loop. Even moderate input lengths can cause multi-second hangs on vulnerable patterns. Mitigate with linear-time regex engines (e.g., the `re2` package), input length limits, and a linter like `eslint-plugin-security`.

---

## S

**setImmediate** — Schedules a callback to run in the "check" phase of the event loop, after I/O callbacks but before timers in the next iteration. Use it to yield to I/O callbacks that are waiting, without the minimum delay that `setTimeout(fn, 0)` may incur. Inside an I/O callback, `setImmediate` always fires before `setTimeout(fn, 0)`.

**SharedArrayBuffer** — A fixed-length raw binary buffer that can be shared (not copied) between the main thread and worker threads. Requires `crossOriginIsolated` headers in browsers but works freely between `worker_threads` in Node.js. Mutations are not atomic by default — use `Atomics` operations to avoid data races.

**SIGTERM** — A Unix signal sent to a process requesting it to terminate gracefully. Process managers (systemd, Kubernetes, PM2) send `SIGTERM` before force-killing with `SIGKILL`. The correct Node.js response is to stop accepting connections, finish in-flight work, then call `process.exit(0)`. Register the handler with `process.on('SIGTERM', handler)`.

**stream** — An abstract interface for working with data in a series of chunks rather than buffering it all in memory at once. Node.js streams implement `EventEmitter` and come in four flavors: `Readable`, `Writable`, `Duplex`, and `Transform`. Streams are the idiomatic way to handle large files, HTTP bodies, and real-time data pipelines.

**structured logging** — Emitting log records as machine-parseable data (typically JSON objects) rather than free-form strings. Each record carries typed fields (timestamp, level, correlation ID, error code, duration) that log aggregation systems (Elasticsearch, Loki, CloudWatch) can index and query. Libraries like `pino` and `winston` support structured output; always prefer them over `console.log` in production.

**supply-chain security** — Practices that protect your application from malicious or compromised npm packages (transitive dependencies). Key mitigations: lock exact dependency versions with `package-lock.json` or `yarn.lock`, audit with `npm audit`, use `npm ci` in CI pipelines, restrict packages to known-safe registry mirrors, and consider tools like Socket.dev or Snyk for continuous monitoring.

---

## T

**top-level await** — The ability to use `await` outside of an `async` function, available only in ESM modules. Useful for performing async initialization (connecting to a database) before the module's exports become usable. CJS modules do not support top-level await.

**Transform** — A `Duplex` stream where the output is computed from the input. You implement `_transform(chunk, encoding, callback)` to process each chunk and optionally `_flush(callback)` to emit remaining data after the source ends. Examples: gzip compression (`zlib.createGzip()`), CSV parsing, encryption.

---

## U

**uncaughtException** — An event emitted on the `process` object when a thrown error is not caught anywhere in the synchronous call stack. Listening to it allows you to log the error before exiting. Node.js strongly advises against using it to "swallow" errors and continue running, because the process may be in a corrupt state. Best practice: log and exit, let the process manager restart.

**unhandled rejection** — A Promise that rejects without a `.catch()` handler or a `try/catch` around the corresponding `await`. In modern Node.js, unhandled rejections crash the process by default (exit code 1). Listen to `process.on('unhandledRejection', handler)` to add structured logging before the crash. The root fix is always to handle rejections in application code.

---

## V

**V8** — Google's open-source JavaScript and WebAssembly engine, written in C++, that powers both Chrome and Node.js. V8 compiles JavaScript to native machine code using a JIT compiler with multiple optimization tiers (Ignition interpreter → TurboFan compiler). It manages the heap (garbage collection, memory allocation) and exposes a C++ API that Node.js uses to embed it.

---

## W

**worker_threads** — A core module that runs JavaScript in parallel OS threads within the same process, sharing memory via `SharedArrayBuffer` and communicating via `MessageChannel`. Unlike `child_process.fork()`, worker threads do not have separate V8 heaps by default, making them more efficient for compute-heavy tasks. Best suited for CPU-bound work (image processing, cryptography, ML inference) that would otherwise block the event loop.

**Writable** — A stream to which data can be written. Consumers call `.write(chunk)` (which returns a boolean indicating whether the buffer has room) and `.end()` to signal that no more data will be written. The stream emits `'drain'` when space is available again and `'finish'` when all data has been flushed.

---

## Z

**zero-copy** — A technique where data is transferred between buffers, sockets, or processes without copying bytes through user-space. Node.js exposes this via `Buffer.from(arrayBuffer)` (shares underlying memory), transferable `ArrayBuffer` objects in `postMessage`, and internally in `net`/`http` where libuv may use `sendfile` or similar OS calls. Reducing copies improves throughput for large data transfers.

---

*Verify all API shapes, flag names, and version-specific behavior against the official [Node.js documentation](https://nodejs.org/en/docs/).*
