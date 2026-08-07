# Node.js — Reference

> Original reference written to mirror the scope of this skill's lesson ladder. Authoritative source: Node.js docs (https://nodejs.org/docs/latest/api/) and the learn guides (https://nodejs.org/en/learn).

## Runtime and first program

Node is a server-side JavaScript runtime built on V8 plus **libuv**, which provides the event loop and a thread pool for I/O. It gives JS access to the filesystem, network, processes, and OS — things browsers deny. A program runs to completion and then the event loop keeps the process alive as long as there are pending timers, I/O, or handles. `process` exposes argv, env, exit codes, and lifecycle events; `globalThis` replaces the browser's `window`.

## Modules: CJS and ESM

Two module systems coexist. **CommonJS** (`require`, `module.exports`) is synchronous, dynamic, and the historical default. **ES Modules** (`import`/`export`) are the standard — async, statically analyzable, strict by default. A package opts into ESM via `"type": "module"` in package.json or `.mjs` files; CJS uses `.cjs`. ESM can `import` CJS (default import of the `module.exports`), but CJS can't statically `require` ESM (use dynamic `import()`). `package.json` `exports` defines the public entry map and can serve different files per condition (import/require/node/browser).

## Async: callbacks, promises, async/await

Node's legacy style is error-first callbacks `(err, result) => …`. Modern Node exposes promise APIs (`node:fs/promises`, `util.promisify`) so you use `async/await` throughout. Never mix blocking sync APIs (`fs.readFileSync`) into request paths — they stall the single thread. Handle rejections; an unhandled rejection can crash the process.

## The event loop and its phases

libuv's loop runs ordered phases each tick: **timers** (`setTimeout`/`setInterval`), **pending callbacks**, **poll** (retrieve I/O, run I/O callbacks), **check** (`setImmediate`), and **close** callbacks. Two queues drain between phases: `process.nextTick` (highest priority, before promises) and the Promise microtask queue. Practical consequences: `setImmediate` fires after I/O in the same tick while `setTimeout(…,0)` waits for the timers phase; flooding `nextTick` can starve I/O.

```mermaid
flowchart TD
    T["timers — setTimeout / setInterval"] --> PC["pending callbacks"]
    PC --> POLL["poll — retrieve I/O, run I/O callbacks"]
    POLL --> CHK["check — setImmediate"]
    CHK --> CLS["close callbacks"]
    CLS --> T
    Q["between every phase:<br/>1. drain process.nextTick queue<br/>2. drain Promise microtask queue"] -.-> POLL
```

**Takeaway: the loop cycles timers → pending → poll → check → close, and the nextTick + microtask queues fully drain between every phase transition.**

## Core APIs

Use the `node:` prefix for built-ins. Essentials: `fs`/`fs/promises` (files), `path` (cross-platform paths), `http`/`https` (servers and clients), `url`, `crypto`, `os`, `events` (the `EventEmitter` base for much of Node), and `Buffer` (fixed-length binary outside V8's heap — for bytes, encodings, and streams).

## Streams and backpressure

Streams process data in chunks instead of buffering everything in memory: Readable, Writable, Duplex, Transform. The critical concept is **backpressure** — when a writable's internal buffer fills, `write()` returns `false` and you should pause until `drain`. `pipeline()` (from `node:stream/promises`) wires streams together with correct error propagation and cleanup; prefer it over manual `.pipe()` chains. Streams are how you handle large files, HTTP bodies, and compression without blowing the heap.

## Errors and resource lifecycle

Distinguish operational errors (a failed request — handle and recover) from programmer bugs (throw, crash, restart). Always attach `error` listeners to emitters/streams. Clean up with `finally`, `AbortController`/`AbortSignal` for cancellation, and `using`/`Symbol.dispose` where available. Let the process crash on truly unexpected state and rely on a supervisor (PM2, systemd, container orchestrator) to restart — `uncaughtException` is a last-resort logging hook, not a recovery mechanism.

## Concurrency: workers, cluster, child processes

Node is single-threaded for *your* JS, but you scale CPU work three ways. **Worker threads** run JS in parallel threads sharing memory via `SharedArrayBuffer`/`MessagePort` — for CPU-bound work (parsing, crypto, image processing). **Cluster** forks multiple processes sharing a server port for multi-core request throughput. **Child processes** (`spawn`/`exec`/`fork`) shell out to other programs. I/O concurrency, by contrast, needs none of these — the event loop already overlaps it.

## Memory, profiling, and performance

The heap is V8-managed with the same generational GC as the browser. Watch for leaks from growing global maps, uncleared timers, and listener accumulation (`EventEmitter` warns past 10 listeners). Tools: `--inspect` with Chrome DevTools, heap snapshots, `--prof`/`clinic`, and `process.memoryUsage()`. Offload CPU-bound work, stream large payloads, and cache hot computations.

## Production operability and security

Run with a process manager and health checks; handle `SIGTERM` for graceful shutdown (stop accepting connections, drain in-flight, close DB pools). Never trust input — validate and sanitize; avoid `eval`/dynamic `require`; keep dependencies patched (`npm audit`, lockfiles, minimal deps to shrink supply-chain surface). Store secrets in env/secret managers, not code. Set timeouts on outbound calls and limit request body sizes to resist abuse.
