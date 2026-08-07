# Async Patterns: Callbacks, Promises, async/await
> **Async fluency**: Master the three generations of async control flow and compose concurrent work safely.

**Tier:** Novice  ·  **Lesson handle:** Refactor a deeply nested callback pipeline into async/await, then add bounded concurrency (e.g. process N items M-at-a-time) — measure that it's actually faster than the sequential version.

---

## Intuition

You're at a deli counter. You place an order and the cashier hands you a buzzer. You don't stand there frozen until your sandwich appears — you go sit down. When the buzzer vibrates, you walk back up and collect it.

That buzzer is the core idea behind every async pattern in Node. Your code places an order (starts some I/O — a file read, a network request, a database query), receives a placeholder back, and moves on. When the result is ready, Node wakes your code back up.

The browser has the same model but the stakes are low — a sluggish click handler at worst. Node is building a server, and a server that blocks on one user's database query turns every other request away at the door. So Node forces the deli-counter model into the open.

The three generations of async in Node are three ways of holding that buzzer:

- **Callbacks**: the original pattern. You hand the deli your phone number; they call you. Fine for simple cases; spaghetti when one order must trigger another, then another.
- **Promises**: a standardized buzzer object. You receive a box that will eventually contain your sandwich (or a note saying it's out of stock). Boxes chain: "when this one fills, start the next order."
- **async/await**: syntax over Promises that lets you write the dance as if you really did stand there waiting — readable top-to-bottom code — while the runtime still does the right thing underneath. You still get a buzzer; the syntax just hides it.

All three coexist in the ecosystem: legacy modules use callbacks, mid-era libraries use Promises, recent code uses async/await. You need to read and write all three, and know where each one stabs you.

---

## What's actually happening

### Why Node is single-threaded for your code

Node runs your JavaScript in one thread — one call stack at a time. Anything synchronous and expensive makes every other request wait. But I/O (file reads, network, timers) is handed off to libuv, which uses OS-level mechanisms (epoll, kqueue, IOCP) and a thread pool for operations with no async kernel API. When the OS signals completion, libuv places a callback on the event queue; the event loop runs it once the call stack is empty. Rung 4 goes deep on the loop itself; for now the key fact is: **your code never literally waits — it returns, and the loop calls it back later.**

```mermaid
sequenceDiagram
    participant JS as Your JS (one thread)
    participant libuv as libuv / OS
    participant Q as Event queue
    JS->>libuv: start I/O (readFile, fetch...)
    Note over JS: returns immediately,<br/>keeps running other code
    libuv-->>Q: I/O done → enqueue callback
    Note over JS: call stack empties
    Q->>JS: event loop runs your callback
```

**Takeaway: starting I/O returns immediately; your callback runs later, from the event queue, once the stack is empty.**

### The error-first callback convention

Before Promises existed, Node standardized callbacks with one rule: the first argument is always the error (or `null` if there was none), and subsequent arguments are the result values. This is the **error-first** (or Node-style) callback signature.

```js
fs.readFile('/etc/hosts', 'utf8', function(err, data) {
  if (err) {
    // handle it — do NOT ignore this
    console.error('Read failed:', err.message);
    return;
  }
  console.log(data);
});
```

The rule exists because there is no other way to signal failure from an async operation. You cannot throw across an asynchronous boundary — by the time the callback runs, the original call stack is gone. More on this in Pitfalls.

### Callback hell (and why it hurts)

Suppose you need to read a config file, use the config to fetch a remote URL, parse the response, and write results to disk. With raw callbacks:

```js
fs.readFile('config.json', 'utf8', function(err, raw) {
  if (err) return handleError(err);
  const config = JSON.parse(raw);

  https.get(config.url, function(res) {
    let body = '';
    res.on('data', chunk => body += chunk);
    res.on('end', function() {
      const result = transform(body);

      fs.writeFile('output.json', result, function(err) {
        if (err) return handleError(err);
        console.log('Done.');
      });
    });
    res.on('error', handleError);
  }).on('error', handleError);
});
```

Each async step nests inside the previous one. Error handling repeats at every level. The pyramid grows rightward. This is **callback hell** — a structural problem, not just an aesthetic one.

### Promises: a first-class async value

A **Promise** is an object representing the eventual completion (or failure) of an async operation. It is in one of three states:

- **pending** — not finished yet
- **fulfilled** — succeeded; the Promise holds a value
- **rejected** — failed; the Promise holds a reason (usually an Error)

Once a Promise leaves pending, its state is locked. You interact with it via `.then()` and `.catch()`:

```js
import { readFile } from 'fs/promises';

readFile('config.json', 'utf8')
  .then(raw => JSON.parse(raw))        // transform the value
  .then(config => fetch(config.url))   // start next async step
  .then(res => res.json())
  .then(data => writeFile('output.json', JSON.stringify(data)))
  .then(() => console.log('Done.'))
  .catch(err => console.error('Failed:', err.message))
  .finally(() => cleanup());
```

The chain is flat. Every `.then()` returns a new Promise. If any step throws or rejects, execution jumps to the nearest `.catch()`. `.finally()` runs regardless.

> **Common misconception:** Promises are *not* lazy. The async work starts the moment the Promise is created (when you call `fetch(...)`), not when you attach `.then()`. Attaching handlers only decides who observes the result.

**Creating a Promise manually:**

```js
function delay(ms) {
  return new Promise((resolve, reject) => {
    if (ms < 0) {
      reject(new Error('delay must be non-negative'));
      return;
    }
    setTimeout(resolve, ms);
  });
}
```

The executor function receives `resolve` and `reject`. Call exactly one, exactly once. Extra calls after the first are silently ignored — but they are a bug in your reasoning.

### util.promisify: bridging the gap

Node ships `util.promisify` to convert any error-first callback function into a Promise-returning one:

```js
import { promisify } from 'util';
import { readFile as readFileCb } from 'fs'; // old callback style

const readFile = promisify(readFileCb);

// Now returns a Promise:
readFile('config.json', 'utf8').then(console.log);
```

It wraps the function with an appended callback that resolves or rejects based on whether `err` is truthy. Functions with non-standard callback behavior (extra success arguments, unconventional error position) can define custom behavior via the `util.promisify.custom` symbol.

Note: for most built-in modules, `fs/promises`, `dns/promises`, and similar `/promises` sub-paths already exist and are preferred. Use `promisify` for third-party or legacy code.

### async/await: Promises in disguise

`async` and `await` are syntactic sugar over Promises. They change nothing about the runtime model — a Promise is still created and settled — but they let you write async code that reads like synchronous code.

```js
async function run() {
  const raw = await readFile('config.json', 'utf8');
  const config = JSON.parse(raw);
  const res = await fetch(config.url);
  const data = await res.json();
  await writeFile('output.json', JSON.stringify(data));
  console.log('Done.');
}

run().catch(console.error);
```

Rules:
- `async` before a function makes it return a Promise. Always.
- `await` can only appear inside an `async` function (or at the top level of an ES module).
- `await expr` suspends the current async function until `expr` settles. On fulfillment, it evaluates to the value. On rejection, it throws — which you catch with a regular `try/catch`.

> **Common misconception:** `await` does not block the thread. It suspends *only the current async function* and returns control to the event loop; every other callback and request keeps running. Only synchronous CPU work blocks Node.

```js
async function run() {
  try {
    const raw = await readFile('config.json', 'utf8');
    // ...
  } catch (err) {
    console.error('Failed:', err.message);
  }
}
```

`try/catch` around `await` is equivalent to `.catch()` on a Promise chain — same error-handling mental model, different syntax.

### Sequential vs parallel awaits

The single most common performance mistake in async/await code:

```js
// SEQUENTIAL — each await waits for the previous to finish
const a = await fetchA();  // starts, waits ~200ms
const b = await fetchB();  // only starts after a finishes, waits ~200ms
// total: ~400ms
```

```js
// PARALLEL — both start immediately
const [a, b] = await Promise.all([fetchA(), fetchB()]);
// total: ~200ms (whichever is slower)
```

If the operations don't depend on each other's results, there is no reason to serialize them. Sequential awaits are safe and correct — just slow when parallelism is available.

### The concurrency combinators

`Promise.all`, `Promise.allSettled`, `Promise.race`, and `Promise.any` cover the main patterns:

**`Promise.all(iterable)`**  
Waits for all Promises to fulfill. Rejects immediately if any one rejects (the "fail fast" combinator). Returns an array of results in input order.

```js
const [users, posts] = await Promise.all([getUsers(), getPosts()]);
```

Use when: you need all results and want to abort on first failure.

**`Promise.allSettled(iterable)`**  
Waits for all Promises to settle (fulfill or reject). Never rejects. Returns an array of `{status, value}` or `{status, reason}` objects.

```js
const results = await Promise.allSettled([fetchA(), fetchB(), fetchC()]);
for (const r of results) {
  if (r.status === 'fulfilled') process(r.value);
  else logError(r.reason);
}
```

Use when: you want all results regardless of partial failures — batch jobs, fan-out notifications.

**`Promise.race(iterable)`**  
Settles with the first Promise to settle (fulfill or reject). The others continue running in the background; you just stop observing them.

```js
const result = await Promise.race([
  fetch(primaryUrl),
  delay(3000).then(() => { throw new Error('timeout'); })
]);
```

Use when: implementing timeouts or hedged requests (send to two servers, take whichever responds first).

**`Promise.any(iterable)`**  
Fulfills with the first fulfilled Promise. Rejects only if all reject (with an `AggregateError`). Ignores individual rejections.

```js
const fastMirror = await Promise.any([fetchMirror1(), fetchMirror2(), fetchMirror3()]);
```

Use when: you want the first success and expect some sources to fail.

```mermaid
flowchart TD
    A[Multiple Promises to combine] --> B{Need every result?}
    B -- yes --> C{Abort on first failure?}
    C -- yes --> D[Promise.all]
    C -- no --> E[Promise.allSettled]
    B -- no, first one wins --> F{Count failures as a result?}
    F -- yes: first to settle either way --> G[Promise.race]
    F -- no: first SUCCESS only --> H[Promise.any]
```

**Takeaway: "need all?" then all/allSettled; "need first?" then race/any — split by how you treat failures.**

> **Common misconception:** `Promise.race` and `Promise.any` do not cancel the losers. The other operations keep running to completion; you just stop looking at them. Real cancellation needs `AbortController` or similar.

### Bounded parallelism

`Promise.all` with a large array launches everything simultaneously. Processing 10,000 files means 10,000 concurrent file handles or connections. You want a pool: "run at most M operations in parallel at a time."

The standard simple solution is a batching loop:

```js
async function processInBatches(items, batchSize, fn) {
  const results = [];
  for (let i = 0; i < items.length; i += batchSize) {
    const batch = items.slice(i, i + batchSize);
    const batchResults = await Promise.all(batch.map(fn));
    results.push(...batchResults);
  }
  return results;
}
```

This runs `batchSize` items concurrently, waits for the whole batch, then starts the next. Not perfectly efficient — the slowest item in a batch gates the next batch — but dramatically better than serial, and it avoids resource exhaustion.

For optimal throughput, a fixed-size pool picks up the next item the moment any slot frees. Libraries like `p-limit` implement this; the batch approach is good enough for most real-world needs.

---

## The workflow (copy this)

This procedure takes you from nested callbacks to clean async/await with bounded concurrency.

**1. Identify the async dependency graph.**  
Before writing code, map which operations must be sequential (B needs A's result) versus parallel (C and D are independent). Draw it out — even just in a comment.

**2. Gather your async functions.**  
Check whether the functions you need already return Promises (`fs/promises`, `fetch`, etc.). If they take error-first callbacks, wrap them with `util.promisify` or a thin Promise wrapper.

**3. Write the happy path first with async/await.**  
Ignore errors temporarily. Get the sequential logic working and readable.

```js
async function pipeline(configPath) {
  const raw = await readFile(configPath, 'utf8');
  const config = JSON.parse(raw);
  const res = await fetch(config.url);
  const data = await res.json();
  await writeFile(config.outputPath, JSON.stringify(data, null, 2));
}
```

**4. Add error handling.**  
Wrap the whole body in `try/catch`, or wrap only the parts with distinct recovery strategies. Ensure errors propagate upward — never swallow them silently.

**5. Identify parallelism opportunities.**  
Look for consecutive `await` calls whose inputs don't depend on each other. Collect them into `Promise.all`.

**6. Apply bounded concurrency if needed.**  
If you are processing a collection (URLs, file paths, IDs), pick a concurrency limit and use the batch pattern or a pool.

**7. Call the top-level async function and attach `.catch()`.**  
Never let a top-level async call float unobserved — an unhandled rejection is a silent, hard-to-debug crash.

```js
pipeline('./config.json').catch(err => {
  console.error('Pipeline failed:', err);
  process.exitCode = 1;
});
```

**8. Measure.**  
Add `console.time` / `console.timeEnd` around the sequential and parallel versions. This is not optional — intuition about async performance is consistently wrong until you measure.

---

## Produce the artifact

Below is the full artifact: a callback-based pipeline refactored step-by-step into async/await with bounded concurrency, plus a timing comparison.

### Step 0: The callback original

```js
// pipeline-cb.js  (CommonJS for legacy feel)
const https = require('https');
const fs = require('fs');

function fetchUrl(url, cb) {
  https.get(url, res => {
    let body = '';
    res.on('data', chunk => (body += chunk));
    res.on('end', () => cb(null, body));
    res.on('error', cb);
  }).on('error', cb);
}

function processItems(items, cb) {
  // Process three items sequentially via callbacks
  function next(i, acc) {
    if (i >= items.length) return cb(null, acc);
    fetchUrl(items[i].url, (err, body) => {
      if (err) return cb(err);
      acc.push({ id: items[i].id, length: body.length });
      next(i + 1, acc);
    });
  }
  next(0, []);
}

fs.readFile('items.json', 'utf8', (err, raw) => {
  if (err) { console.error(err); process.exit(1); }
  const items = JSON.parse(raw);
  processItems(items, (err, results) => {
    if (err) { console.error(err); process.exit(1); }
    fs.writeFile('results.json', JSON.stringify(results, null, 2), err => {
      if (err) { console.error(err); process.exit(1); }
      console.log('Done.', results.length, 'items processed.');
    });
  });
});
```

Notice: three levels of nesting, error handling repeated at every level, the sequential `next()` recursion to simulate a loop.

### Step 1: Promisify and flatten

```js
// pipeline-promise.mjs  (ESM)
import { readFile, writeFile } from 'fs/promises';
import https from 'https';
import { promisify } from 'util';

function fetchUrl(url) {
  return new Promise((resolve, reject) => {
    https.get(url, res => {
      let body = '';
      res.on('data', chunk => (body += chunk));
      res.on('end', () => resolve(body));
      res.on('error', reject);
    }).on('error', reject);
  });
}

async function processItems(items) {
  const results = [];
  for (const item of items) {
    const body = await fetchUrl(item.url);   // still sequential
    results.push({ id: item.id, length: body.length });
  }
  return results;
}

async function main() {
  const raw = await readFile('items.json', 'utf8');
  const items = JSON.parse(raw);

  console.time('sequential');
  const results = await processItems(items);
  console.timeEnd('sequential');

  await writeFile('results.json', JSON.stringify(results, null, 2));
  console.log('Done.', results.length, 'items processed.');
}

main().catch(err => {
  console.error('Pipeline failed:', err);
  process.exitCode = 1;
});
```

Already dramatically more readable. But `processItems` is still sequential — each fetch waits for the previous.

### Step 2: Add parallel processing

```js
// pipeline-parallel.mjs
import { readFile, writeFile } from 'fs/promises';
import https from 'https';

function fetchUrl(url) {
  return new Promise((resolve, reject) => {
    https.get(url, res => {
      let body = '';
      res.on('data', chunk => (body += chunk));
      res.on('end', () => resolve(body));
      res.on('error', reject);
    }).on('error', reject);
  });
}

async function processItem(item) {
  const body = await fetchUrl(item.url);
  return { id: item.id, length: body.length };
}

async function main() {
  const raw = await readFile('items.json', 'utf8');
  const items = JSON.parse(raw);

  console.time('parallel-all');
  // All items start simultaneously — fast but unbounded
  const results = await Promise.all(items.map(processItem));
  console.timeEnd('parallel-all');

  await writeFile('results.json', JSON.stringify(results, null, 2));
  console.log('Done.', results.length, 'items processed.');
}

main().catch(err => {
  console.error('Pipeline failed:', err);
  process.exitCode = 1;
});
```

With 10 items each taking ~300ms, sequential takes ~3000ms; parallel takes ~300ms. The measurement will show this directly.

### Step 3: Add bounded concurrency

```js
// pipeline-bounded.mjs  — the final production-ready version
import { readFile, writeFile } from 'fs/promises';
import https from 'https';

function fetchUrl(url) {
  return new Promise((resolve, reject) => {
    https.get(url, res => {
      let body = '';
      res.on('data', chunk => (body += chunk));
      res.on('end', () => resolve(body));
      res.on('error', reject);
    }).on('error', reject);
  });
}

async function processItem(item) {
  const body = await fetchUrl(item.url);
  return { id: item.id, length: body.length };
}

/**
 * Process items with a fixed concurrency limit.
 * Runs at most `concurrency` items in parallel at a time.
 */
async function processWithLimit(items, concurrency, fn) {
  const results = [];
  for (let i = 0; i < items.length; i += concurrency) {
    const batch = items.slice(i, i + concurrency);
    const batchResults = await Promise.all(batch.map(fn));
    results.push(...batchResults);
  }
  return results;
}

async function main() {
  const raw = await readFile('items.json', 'utf8');
  const items = JSON.parse(raw);

  const CONCURRENCY = 3; // tune based on target server/rate limits

  console.time('bounded');
  const results = await processWithLimit(items, CONCURRENCY, processItem);
  console.timeEnd('bounded');

  await writeFile('results.json', JSON.stringify(results, null, 2));
  console.log('Done.', results.length, 'items processed.');
}

main().catch(err => {
  console.error('Pipeline failed:', err);
  process.exitCode = 1;
});
```

### Step 4: The items.json fixture to test with

```json
[
  { "id": 1, "url": "https://httpbin.org/delay/0.3" },
  { "id": 2, "url": "https://httpbin.org/delay/0.3" },
  { "id": 3, "url": "https://httpbin.org/delay/0.3" },
  { "id": 4, "url": "https://httpbin.org/delay/0.3" },
  { "id": 5, "url": "https://httpbin.org/delay/0.3" },
  { "id": 6, "url": "https://httpbin.org/delay/0.3" }
]
```

(Use any endpoint that takes ~300ms to respond. httpbin's `/delay/:seconds` is convenient. Verify it's still available when you run this, or replace with a local mock.)

Run all three versions and compare the `console.time` output. Sequential should take roughly `N × delay`; fully parallel roughly `1 × delay`; bounded with concurrency 3 roughly `ceil(N/3) × delay`.

---

## Pitfalls

### 1. Throwing across an async boundary

**The bug:**
```js
// Does NOT work — the error disappears
function doThing(cb) {
  setTimeout(() => {
    throw new Error('oops');  // throws in the timer callback, not in doThing
  }, 100);
}

try {
  doThing(() => {});   // this try/catch catches nothing
} catch (e) {
  console.error('caught:', e); // never runs
}
```

By the time the timer fires, the original `try/catch` stack frame is gone. The error becomes an uncaught exception that can crash the process.

**The fix:** Pass errors through the callback (error-first pattern), or reject a Promise, or use `process.on('uncaughtException')` as a last-resort safety net (not as normal control flow).

---

### 2. Ignoring the error argument in a callback

**The bug:**
```js
fs.readFile('file.txt', 'utf8', (err, data) => {
  console.log(data.toUpperCase()); // TypeError if data is undefined because err is set
});
```

**The fix:** Always check `err` first, always return after handling it.

```js
fs.readFile('file.txt', 'utf8', (err, data) => {
  if (err) {
    console.error(err);
    return; // ← the return is load-bearing; without it, code falls through
  }
  console.log(data.toUpperCase());
});
```

---

### 3. Floating (unhandled) Promise

**The bug:**
```js
async function doWork() {
  throw new Error('something went wrong');
}

doWork(); // Promise returned and immediately discarded — the rejection is unobserved
```

Since Node 15, an unhandled Promise rejection terminates the process by default. Even in environments where it doesn't, you have a silent failure.

**The fix:** Always attach `.catch()` to a top-level async call, or `await` it inside another async function that has its own error handling.

```js
doWork().catch(err => {
  console.error(err);
  process.exitCode = 1;
});
```

Or via `process.on('unhandledRejection', ...)` as a process-level catch-all — but treat that as a safety net, not a substitute for local handling.

---

### 4. Accidental serialization (the await-in-loop trap)

**The bug:**
```js
async function fetchAll(urls) {
  const results = [];
  for (const url of urls) {
    results.push(await fetch(url)); // one at a time — you've serialized everything
  }
  return results;
}
```

**The fix:** If the operations are independent, use `Promise.all` with `.map()`:

```js
async function fetchAll(urls) {
  return Promise.all(urls.map(url => fetch(url)));
}
```

Or use the bounded batch approach if the number of items is large.

---

### 5. Mixing throw and reject carelessly in a Promise executor

**The bug:**
```js
function loadData() {
  return new Promise((resolve, reject) => {
    const config = JSON.parse(raw); // if this throws, does the Promise reject?
    // ...
  });
}
```

A synchronous `throw` inside a Promise executor is caught and converted to a rejection — so this specific case is safe. But a throw inside an async callback nested in the executor is not caught:

```js
function loadData() {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      throw new Error('not caught by executor'); // escapes the Promise entirely
    }, 100);
  });
}
```

**The fix:** Inside nested async callbacks within an executor, always use `reject(err)` explicitly, never `throw`:

```js
function loadData() {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      try {
        resolve(dangerousComputation());
      } catch (err) {
        reject(err);
      }
    }, 100);
  });
}
```

---

### 6. Forgetting that .then() returns a new Promise

**The bug:**
```js
const p = fetchData();
p.then(data => transform(data)); // discarded — nobody reads this Promise
p.then(data => save(data));      // runs on original data, not transformed
```

**The fix:** Chain `.then()` calls — each returns a new Promise carrying the previous step's result. Or use `async/await`, where the sequencing is obvious.

---

### 7. Promise.all failing on a single rejection

`Promise.all` rejects immediately if any Promise in the array rejects. If three out of four succeed, you see only the error, not the three results.

**The fix:** If you need partial results, use `Promise.allSettled`. If you want fail-fast behavior, `Promise.all` is correct — just handle the error at the call site.

---

### 8. Callback called multiple times

If you write a function that accepts an error-first callback, ensure the callback is called exactly once. Calling it twice (once synchronously on error, once in the async path) is a serious bug — the caller's code runs twice.

```js
// Bug: double-call
function doThing(cb) {
  if (!ready) {
    cb(new Error('not ready'));
    // missing return — falls through to the rest!
  }
  setTimeout(() => cb(null, 'result'), 100);
}
```

**The fix:** `return cb(new Error(...))` — the `return` stops execution.

---

## Terms used

**Callback** — A function passed as an argument to another function, to be called when an async operation completes. In Node's error-first convention, the first parameter is always an error or `null`.

**Error-first callback** — Node's standard callback signature: `(err, result) => {}`. The caller checks `err` before using `result`.

**Callback hell** — A nesting pattern where sequential async steps produce deeply indented, hard-to-maintain code.

**Promise** — A standard JS object representing the eventual result of an async operation. States: pending, fulfilled, rejected.

**Settled** — A Promise is settled when it is either fulfilled or rejected (i.e., no longer pending).

**`.then(onFulfilled, onRejected)`** — The primary method for attaching handlers to a Promise. Returns a new Promise.

**`.catch(onRejected)`** — Shorthand for `.then(undefined, onRejected)`. Handles rejection.

**`.finally(fn)`** — Runs `fn` when the Promise settles regardless of outcome. Does not change the resolved value.

**async function** — A function declared with the `async` keyword. Always returns a Promise. Enables `await` inside its body.

**await** — Keyword used inside an `async` function to suspend execution until a Promise settles. Throws on rejection, returns the fulfilled value on success.

**util.promisify** — Node built-in that converts an error-first callback function into a Promise-returning function.

**Promise.all** — Combinator that waits for all Promises to fulfill; rejects fast on any rejection.

**Promise.allSettled** — Combinator that waits for all Promises to settle; never rejects; gives you full visibility into partial failures.

**Promise.race** — Combinator that settles with whichever Promise settles first (fulfill or reject).

**Promise.any** — Combinator that fulfills with the first fulfilled Promise; rejects only if all reject.

**Bounded parallelism** — Running at most M async operations simultaneously to avoid overwhelming a resource (server, file system, rate limit).

**Unhandled rejection** — A rejected Promise with no `.catch()` handler observed by any code path. In modern Node (15+), terminates the process by default.

**Floating Promise** — A Promise that is neither awaited nor has a `.catch()` attached. Its outcome (including failures) is invisible to the program.

**Accidental serialization** — The bug of awaiting independent operations one at a time inside a loop, foregoing available parallelism.

**AggregateError** — An Error subclass that wraps multiple errors. `Promise.any` rejects with one if all its input Promises reject.

---

## Going deeper

### What to study next

- **The Node.js documentation for `fs/promises`** — Reading the API reference for the promises-based filesystem module gives you fluency in the actual tools, not just the patterns. Pay attention to the `FileHandle` class, which teaches resource ownership and explicit cleanup.

- **The WHATWG Streams spec and Node's stream chapter (Rung 6)** — Once you write async functions fluently, the next abstraction level is Streams, which compose async transformations over data that does not fit in memory. The Promise patterns from this rung are the foundation.

- **`p-limit` (npm)** — A small, well-maintained library implementing a true concurrency pool (not just batching). Worth reading the source — it is short and illustrative of how Promises can manage a queue.

- **The `AsyncLocalStorage` API** — Propagates context (like a request ID or user identity) through async call chains without passing it explicitly. Relevant once you build servers needing per-request context for logging and tracing (covered in Rung 7).

### Bridge to Rung 4

You have now internalized the *what* of async Node: how to express async work and compose results. Rung 4 explains the *when*: the event loop's phase-by-phase schedule that determines the precise order in which your callbacks and microtasks actually run. Once you understand execution order at the phase level, you can diagnose why a handler ran "later than expected," understand the priority difference between `process.nextTick` and `Promise.then`, and stop cargo-culting `setTimeout(fn, 0)`.

---

## Check yourself

1. Why can't you use `try/catch` around a function that reports its result via a callback?
2. What are the three states of a Promise, and which transitions are allowed?
3. Two `await`ed fetches each take 200ms and don't depend on each other. How long does the sequential version take, how long the `Promise.all` version, and why?
4. You fan out to four mirrors and want the first *successful* response, tolerating some failures. Which combinator? What if you wanted the first settlement of any kind?
5. What happens in Node 15+ if an async function's rejection is never observed, and what are the two correct fixes?

<details><summary>Answers</summary>

1. The callback runs later, after the original call stack (including the `try/catch` frame) is gone. Errors must travel through the callback itself (error-first) or a Promise rejection.
2. Pending → fulfilled, or pending → rejected. Once settled (fulfilled or rejected), the state is locked forever.
3. Sequential: ~400ms — the second fetch only starts after the first finishes. `Promise.all`: ~200ms — both start immediately, and you wait for the slower one.
4. `Promise.any` (first fulfillment; rejects with `AggregateError` only if all reject). First settlement of any kind — fulfill or reject — is `Promise.race`.
5. It becomes an unhandled rejection, which terminates the process by default. Fixes: attach `.catch()` at the top-level call site, or `await` it inside an async function whose own errors are handled.

</details>

---

## TL;DR

- Node's model: start I/O, return immediately, get called back from the event queue — your code never literally waits.
- **Callbacks**: error-first signature `(err, result)`; check `err` first and `return` after handling it. Nesting sequential steps produces callback hell.
- **Promises**: a first-class async value with states pending → fulfilled/rejected (locked once settled). `.then()` returns a *new* Promise; errors jump to the nearest `.catch()`.
- **async/await**: sugar over Promises — `async` functions always return a Promise; `await` suspends only that function (never the thread); `try/catch` ≡ `.catch()`.
- Bridge legacy code with `util.promisify`; prefer built-in `/promises` module variants where they exist.
- Independent operations: don't `await` them one-by-one — use `Promise.all`. Combinator rule: all results → `all`/`allSettled` (fail-fast vs collect-everything); first result → `race` (any settlement) / `any` (first success).
- Large collections: bound concurrency with a batch loop or a pool (`p-limit`) instead of unbounded `Promise.all`.
- Never float a Promise: unhandled rejections kill the process in Node 15+. Top-level calls get `.catch()`.
- Inside a Promise executor, sync throws become rejections, but throws in nested async callbacks escape — call `reject(err)` explicitly.
- Measure sequential vs parallel with `console.time` — async performance intuition is wrong until you measure.
